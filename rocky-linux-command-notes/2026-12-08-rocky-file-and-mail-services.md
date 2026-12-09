# Rocky Linux｜12/8｜NFS、FTP／FTPS、SMTP 與 IMAPS

RockyA 提供服務，RockyB 是 Linux 測試用戶端。Windows 用於 FileZilla 和後續收件練習。以下 IP 為示意，請換成自己的隔離實驗 VM 位址。

## NFS

**學習目的**　從 RockyB 以唯讀方式讀到 RockyA 的同一份檔案。回看新版《02 Server.pdf》46–47 頁。

### systemctl is-active｜在 RockyA 查服務、匯出及監聽

```bash
systemctl is-active nfs-server
sudo exportfs -v
sudo ss -ltn 'sport = :2049'
```

`is-active` 看服務是否運作，`exportfs -v` 看匯出路徑、授權來源和 `ro` 選項。日常可用 `sudo ss -ltn` 看所有 TCP 監聽，再找 2049。**選做：** 加上 `'sport = :2049'`，請 `ss` 只列出本機埠為 2049 的項目。已設定好的服務若未啟動，用 `sudo systemctl start nfs-server`。

### server=192.0.2.10｜在 RockyB 建掛載點並掛載

```bash
server=192.0.2.10
sudo dnf install nfs-utils
sudo mkdir -p /mnt/rockya-www
sudo mount -t nfs -o vers=4.2,ro,nosuid,nodev,noexec "$server:/var/www/html" /mnt/rockya-www
```

先核對 RockyB 已獲授權。`dnf install` 準備 NFS 工具，`mkdir -p` 建本機掛載點，請用空目錄。`mount -t nfs` 指定檔案系統，`-o` 指版本與選項。`ro` 唯讀，`nosuid,nodev,noexec` 限制提權位元、裝置檔和直接執行程式。

### findmnt -M｜核對來源、唯讀狀態與內容

```bash
findmnt -M /mnt/rockya-www -o SOURCE,FSTYPE,OPTIONS
sha256sum /mnt/rockya-www/index.html
```

`findmnt -M` 按掛載點查，`-o` 顯示來源、類型和選項，預期看到指定來源與 `ro`。`sha256sum` 計算檔案雜湊。在 RockyA 用 `sha256sum /var/www/html/index.html`，兩台的雜湊應相同。

**Codex 代查**　RockyA 的 `/wwwroot` 自動掛載一度因 NFS 服務未啟動而逾時。啟動後本機掛載成功。另做跨機測試，RockyB 唯讀掛載且雜湊一致。跨機匯出及來源放行屬當時的臨時設定。

## FTP 與 FTPS

**學習目的**　分別驗匿名目錄與加密投遞帳號。回看新版 39–42 頁。

### systemctl status｜在 RockyA 檢查 FTP 服務

```bash
systemctl status vsftpd --no-pager
```

`status` 顯示詳細狀態，`--no-pager` 直接印出。想查匿名設定，核對服務實際讀取的 `vsftpd.conf`。

### curl.exe -q｜在 Windows 列匿名 FTP 清單

```powershell
curl.exe -q --noproxy "*" --list-only ftp://192.0.2.10/
```

`-q` 放第一個選項，略過 curl 預設設定檔。`--noproxy` 避開代理，`--list-only` 查名稱。看到 `pub` 等預期項目就完成匿名測試。

### FileZilla｜一步一步驗證加密投遞

1. **連線。** Windows 站台管理員選 FTP、TCP 21，以及「要求明確的 FTP over TLS」。與管理者核對憑證指紋後，用授權的測試帳號登入。
2. **進入投遞目錄。** 手動輸入遠端路徑 `/upload`，在日誌找切換目錄的成功回覆。投遞帳號的清單預期會被拒絕。
3. **驗上傳。** 使用全新檔名上傳一份無敏感內容的小檔。看到 `226` 或「成功傳輸」即通過。可請管理者另核對伺服器端檔名與大小。
4. **驗讀取限制。** 登入後分別測列清單與下載一個已知存在的測試檔，預期伺服器明確拒絕。逾時要回頭檢查連線。若需測明文登入拒絕，僅用隔離環境的專用測試帳號。

**當日結果**　Rick 回報加密上傳新檔成功。列清單與下載已知檔名各有終端 `550`，明文登入有 `530`。首次同名重傳未完成，伺服器原檔仍為 18 位元組。Codex 代查確認匿名目錄可列出。

## SMTP 與 IMAPS

**學習目的**　先驗 SMTP 交握，再用同一封信驗入列、本機投遞與 Windows 收件。回看新版 51–55 頁。

### ss -ltn｜在 RockyA 查監聽、郵件設定與防火牆區域

```bash
sudo ss -ltn 'sport = :25'
sudo postconf inet_interfaces mydestination
sudo firewall-cmd --get-active-zones
```

`ss` 查 TCP 25，`postconf` 顯示監聽介面設定與本機目的網域，`--get-active-zones` 查目前使用的防火牆區域。

### tcpdump -ni｜在 RockyA 觀察連線到了哪一步

```bash
sudo tcpdump -ni any 'tcp port 25'
```

`-n` 用數字顯示，`-i any` 在全部介面觀察，篩選式只留 TCP 25。對照 RockyB 測試的時間與連線方向，按 Ctrl+C 結束。

### server=192.0.2.10｜在 RockyB 查路由並讀 SMTP 回覆

```bash
server=192.0.2.10
ip route get "$server"
curl -v --connect-timeout 3 --max-time 5 "smtp://$server:25"
```

`ip route get` 看去指定目的地用哪個介面和來源位址。`curl -v` 印協定交流，兩個 timeout 分別限制連線和整體時間。收到 `220` 問候及 `EHLO` 的 `250`，這一步就驗完 SMTP 交握。

### journalctl -t｜寄出測試信後追本機投遞

```bash
sudo journalctl -t postfix/local --since '10 minutes ago' --no-pager
```

`-t` 按日誌識別名稱篩選，`--since` 指時間窗。寄一封有唯一主旨的測試信，記錄 `DATA` 結束後成功回覆的佇列 ID。用同一 ID 查本機投遞，再用 Windows 郵件程式透過 IMAPS 993 查唯一主旨。

**當日排錯**　RockyA 的 25 埠在監聽，抓包看到 RockyB 的 SYN 進來，當時尚未看到 SYN-ACK。先比對進入介面、zone 和來源網段，發現實際來源和原先放行的網段不同。後續重測收到 `220` 和 `EHLO` 的 `250`。若同次測試最後看到 `500`，當時被拒的是 `HELP`。

### 用同一封測試信驗收三階段

使用講義或管理者核准的本機測試帳號，為郵件取一個唯一主旨，三個階段都追同一封信。

| 階段 | 做什麼 | 看到什麼才過關 |
| --- | --- | --- |
| SMTP 接受 | 從 RockyB 用講義的寄信方式送出完整信件。 | `DATA` 後收到 `354`，信件內容結束後收到接受郵件的 `250`。記下 RockyA 回覆的佇列 ID。 |
| 本機投遞 | 回 RockyA 用上一節的 `journalctl` 查該佇列 ID。 | 日誌顯示同一封已成功投遞至目標本機信箱。 |
| Windows 讀信 | 用郵件程式透過 IMAPS 連 RockyA 的 TCP 993，核對憑證並以測試帳號登入。 | 收件匣出現那封唯一主旨的測試信。 |

`EHLO` 的 `250` 表示伺服器完成問候後的能力回覆。寄信驗收要看郵件內容送完後的回覆。

**當日結果**　RockyB 到 RockyA 已驗 TCP／SMTP 交握。Postfix 入列、本機投遞與 Windows 收信均待確認。個人對外寄信測試不計入課堂成果。

**AI 輔助｜NFS／SMTP 的來源限制**

> 我在 Rocky Linux 實驗 VM 測試 NFS 或 SMTP。請先給唯讀指令查服務監聽、firewalld zone、介面和已放行項目。先向我確認來源 IP／網段、目的服務及埠，再示範只對指定來源的最小暫時放行。請解釋每個參數、預期結果、永久規則的差異、驗證和撤回方式。

[原始課堂筆記](https://github.com/Xm1980/rocky-linux-class-notes/blob/main/2026-12-08-rocky-file-and-mail-services.md)
