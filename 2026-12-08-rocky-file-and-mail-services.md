# Rocky Linux 課堂筆記｜2026-12-08｜NFS、FTP／FTPS、郵件伺服器

今天做了三種不同的事：把遠端資料夾掛到 Linux（NFS）、從 Windows 加密投遞檔案（FTPS），以及確認兩台 VM 之間的 SMTP 連線。每段都附一個過關檢查。**能連上服務，不等於檔案已傳好或信件已入匣。**

**本篇的兩台 Rocky Linux 虛擬機：**

- **RockyA（主機／伺服器）**：提供 NFS、FTP／FTPS 和郵件服務。
- **RockyB（測試機／用戶端）**：用來測試 RockyA 的 NFS 掛載和 SMTP 連線。Windows 則用來驗證 FTPS，後續也可用來測試 IMAPS 收件。

| 練習 | 回看新版 `02 Server.pdf`（PDF 頁碼） | 當日結果 |
| --- | --- | --- |
| NFS 唯讀掛載 | 46–47 | RockyA 本機與 RockyB 跨機掛載都查驗成功；跨機設定是臨時的 |
| 匿名 FTP、FTPS 投遞 | 39–42 | 匿名目錄可列出；Windows 成功加密登入、投遞新檔，列目錄及下載被拒絕 |
| Postfix、Dovecot、SMTP／IMAPS | 51–55；防火牆可回看 48–50 | 對外寄信測試有收件證據；RockyB 到 RockyA 只確認 SMTP 交握，內網投遞及 Windows 收件待驗證 |

> 以下適用於自己的隔離實驗 VM。伺服器與帳號名稱採示意；`192.0.2.10` 是文件用範例位址，跟做時要換成你自己的伺服器 IP。不要把課堂服務直接開放到公網。指令分為回顧與建議重練；助理代查的結果不算成學員手動操作。

## 1. NFS：讓 RockyB 唯讀取用 RockyA 的網站目錄

**目標：** RockyA 分享 `/var/www/html`，RockyB 在自己的目錄下讀到同一份 `index.html`。NFS 的「匯出」是伺服器允許誰讀取；「掛載」是客戶端將這份資料接到哪個本機路徑。

### 步驟 1｜先看伺服器有沒有在提供服務

在 **RockyA** 查：

```bash
systemctl is-active nfs-server
sudo exportfs -v
sudo ss -ltn 'sport = :2049'
```

**怎麼判讀：** `active` 加上 TCP 2049 在監聽，只證明 NFS 服務活著；還要在 `exportfs -v` 看見指定路徑，並確認 RockyB 的來源位址符合允許範圍、匯出是 `ro`。若服務未啟動，可以在實驗 VM 用 `sudo systemctl start nfs-server`，再重查。這條只啟動當次服務，不設定開機啟動。

### 步驟 2｜在客戶端掛載並核對檔案

在 **RockyB**，先確認伺服器已授權此 VM；把範例位址換成 RockyB 能到達的 RockyA 位址。

```bash
server=192.0.2.10
sudo dnf install nfs-utils
sudo mkdir -p /mnt/rockya-www
sudo mount -t nfs -o vers=4.2,ro,nosuid,nodev,noexec \
  "$server:/var/www/html" /mnt/rockya-www
findmnt -M /mnt/rockya-www -o SOURCE,FSTYPE,OPTIONS
sha256sum /mnt/rockya-www/index.html
```

**過關：** `findmnt` 顯示正確來源、NFS 和 `ro`。在 RockyA 用 `sha256sum /var/www/html/index.html`，兩邊雜湊相同才證明讀到的內容一致。不用故意寫入共享目錄。

**當日排錯（助理代查）：** RockyA 原有的 `/etc/fstab` 條目會在存取 `/wwwroot` 時觸發自動掛載，但 NFS 服務沒啟動，於是存取等到逾時。啟動服務後，RockyA 本機掛載成功。跨機另針對 RockyB 加了臨時唯讀匯出和限來源的 TCP 2049 放行，並實測兩邊雜湊一致。臨時設定不能當成重開後仍有效；RockyB 沒有因此變成 NFS 伺服器。

## 2. FTP／FTPS：匿名下載和投遞帳號分開驗收

### 步驟 1｜先用匿名 FTP 確認基本服務

在 **RockyA** 查看 `systemctl status vsftpd --no-pager`，並核對實際使用的 `/etc/vsftpd/vsftpd.conf`。在隔離 VM 從 **Windows** 查：

```powershell
curl.exe -q --noproxy "*" --list-only ftp://192.0.2.10/
```

**過關：** 能列出伺服器準備的測試目錄，例如 `pub`。匿名 FTP 不需要拿自己的密碼測試，也不等於下一步的加密投遞帳號已設定好。

**當日排錯（助理代查）：** 一開始匿名登入被拒絕。看時間發現服務先啟動，`anonymous_enable=YES` 後來才寫入；磁碟上有新設定，執行中的服務不見得已載入。確認當下沒有 FTP 連線後，重啟 `vsftpd`，匿名目錄便可列出，沒有修改帳號或放寬防火牆。Windows 一度連不到則是另一層問題：VMnet8 曾和 VM 使用同一個 IP；Windows 改回同網段未被占用的位址後，路由指向 VMnet8，直連才恢復。不用把修網路和修登入混為一談。

### 步驟 2｜從 Windows 用 FileZilla 加密投遞

1. 在站台管理員選 **FTP**、TCP **21**、**要求明確的 FTP over TLS（Explicit FTPS）**，用指定的投遞帳號登入。這不是 SFTP；自簽憑證先與伺服器管理者核對指紋，再接受。
2. 在遠端路徑手動輸入 `/upload`。投遞帳號本來就不准看清單，出現「無法取得目錄列表」不代表沒登入。先看日誌是否已切到正確路徑。
3. 用全新名稱上傳一個小檔。看到 `226` 完成回覆或「成功傳輸」才算過關；管理者可另在伺服器查檔名和大小。
4. 反向驗收：明文登入應被拒絕；加密登入後，列清單和要求下載一個已知存在的測試檔，都應遭伺服器明確拒絕。**逾時不算權限測試通過。**

**當日排錯（Codex 調整、助理複查及學員測試）：** Codex 對投遞帳號啟用 FTP 根目錄隔離（登入看到的 `/` 是帳號自己的 FTP 根目錄），關閉列目錄，並由 SSH 明確拒絕這個帳號。被動資料埠也確認在實驗防火牆目前及永久設定內。Windows 另確認明文會回 `530`；加密登入後列目錄、下載已知檔名各回 `550`。FileZilla 首次重傳同名檔時，日誌顯示傳輸未完成且為 0 位元組；伺服器原有檔案仍為 18 位元組。學員改用新檔名後回報上傳成功。這只驗到這次同名檔未被覆寫，不推論所有追加、改名、刪除情境都測過。

## 3. 郵件：先驗 SMTP 連通，再驗 Maildir 與 IMAPS

**目標：** 把「SMTP 接電話」「Postfix 收進佇列」「寫到本機信箱」「Windows 登入讀到信」分成四道檢查。Postfix 負責收送郵件，Dovecot 提供 IMAP 讀信；Maildir 是伺服器上的郵件儲存方式。課堂內網由 RockyB 連伺服器的 **TCP 25**；講義另列用戶端寄信 **587** 與加密收信 **993**，用途不同。

### 步驟 1｜先定位連不上的那一層

在 **RockyA**：

```bash
sudo ss -ltn 'sport = :25'
sudo postconf inet_interfaces mydestination
sudo firewall-cmd --get-active-zones
sudo tcpdump -ni any 'tcp port 25'
```

在 **RockyB**（換成實際 IP）：

```bash
server=192.0.2.10
ip route get "$server"
curl -v --connect-timeout 3 --max-time 5 "smtp://$server:25"
```

**當日判讀：** RockyA 確實在監聽 TCP 25，抓包也看到 RockyB 的 SYN 進來，但當時沒看到 SYN-ACK。實際來源和原本防火牆放行的網段不同，所以先對照封包進入的介面、所屬 zone 與來源，不必先改 Postfix 的監聽設定。隨後的重測有 `220` 問候與 `EHLO` 的 `250` 回覆。測試最後的 `500` 是伺服器拒絕了 `HELP`，不是一封信投遞失敗。另有 `mydestination` 重複定義的警告；它影響 Postfix 判斷哪些收件人屬於本機，不能解釋還沒建立的 TCP 連線。

### 步驟 2｜真正寄出一封，再追同一封的證據

這是**下一次重練的驗收流程**，不回填成當日已完成。用唯一的測試主旨，收件地址請用講義或管理者確認為本機信箱的地址，別用同學的真實信箱測試。

| 階段 | 在哪裡看 | 過關證據 |
| --- | --- | --- |
| 接受郵件 | RockyB 寄完完整郵件內容 | `DATA` 後先收到 `354`，內容結束後再收到成功的 `250`；記下佇列 ID。不是看 `EHLO` 的 `250`。 |
| 本機投遞 | RockyA 的 Postfix 日誌，例如 `sudo journalctl -t postfix/local --since '10 minutes ago' --no-pager` | 找到同一佇列 ID 的本機投遞成功，並確認信箱內是同一封測試信。 |
| 加密收件 | Windows 郵件用戶端，以 IMAPS 連 RockyA（TCP 993） | 驗證伺服器憑證、用授權帳號登入，收件匣出現該唯一主旨。 |

**當日證據範圍：** 另一次對外寄信的自測已在外部信箱看到；它跟 RockyB → RockyA → Windows 是不同路徑。這條內網路徑目前只驗到 TCP 與 SMTP 交握，仍缺郵件佇列、本機投遞和 Windows IMAPS 的成功證據。

## 下次複習，留什麼輸出？

- **NFS：** `findmnt` 一行加兩端雜湊，證明掛對、也讀對。
- **FTPS：** 一個新檔的成功傳輸，與兩項讀取遭拒的結果。若看到 `550`，記清楚是哪一個操作被拒絕。
- **郵件：** 同一封測試信的佇列 ID、本機投遞結果、Windows 收件結果。少一段就標待驗證。

資料來自講義、已保留的終端輸出與課中排錯紀錄。教室機器暫時離線，未重新逐條比對已備份的完整歷史；沒有可用證據的操作不標為已完成。不附講義原檔、原始歷史、私有連線資料或帳密。

延伸參考：[Red Hat：NFS 伺服器](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_using_network_file_services/deploying-an-nfs-server_configuring-and-using-network-file-services)、[curl 選項](https://curl.se/docs/manpage.html)、[Postfix 設定參數](https://www.postfix.org/postconf.5.html)、[SMTP 標準 RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-6.1)。
