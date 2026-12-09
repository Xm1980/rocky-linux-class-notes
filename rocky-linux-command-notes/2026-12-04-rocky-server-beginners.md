# Rocky Linux｜12/4｜Nginx、PHP-FPM、Apache、Samba 與 Squid

以下用自己已準備好站台的實驗 VM。從本機測試時，若站台設定了特定名稱或連接埠，請用該站台的網址。

## Nginx 與 PHP-FPM

**學習目的**　先驗靜態頁，再驗 Nginx 能透過 FastCGI 請 PHP-FPM 執行 PHP。回看《02 Server.pdf》6–9 頁。

### rpm -q｜查本機套件

```bash
rpm -q nginx php-fpm php-cli
```

`-q` 查已安裝的版本。Nginx 接 HTTP，PHP-FPM 執行網頁請求交來的 PHP，PHP CLI 供終端機執行 `php`。缺套件時用 DNF 安裝。

### systemctl is-active｜查兩個服務是否運作

```bash
systemctl is-active nginx php-fpm
```

`is-active` 依序列出兩個服務目前的狀態。若有 `failed`，用 `systemctl status 服務名` 看詳細原因。

### nginx -t｜測試站台設定

```bash
sudo nginx -t
```

`-t` 測語法並嘗試開啟設定引用的檔案。成功會看到 `test is successful`。想看完整載入設定與 `root`，用 `sudo nginx -T`。

### curl --noproxy｜請求本機靜態頁

```bash
curl --noproxy '*' -i --max-time 5 http://127.0.0.1/
```

`--noproxy '*'` 繞過代理，`-i` 同時印標頭和內容，`--max-time 5` 將整個請求限時五秒。首頁若由程式產生，改用已知的靜態 HTML 路徑。

### curl --noproxy｜從 HTTP 驗 PHP 執行結果

```bash
curl --noproxy '*' -i --max-time 5 http://127.0.0.1/rocky-php-check.php
```

先在站台的文件根目錄新增未用過的測試檔，內容為 `<?php echo "PHP-FPM OK\n";`。`echo` 在 PHP 中會輸出測試字串。用 curl 收到 `200` 且本文是 `PHP-FPM OK` 就過關。直接用 `php 檔名` 適合只測 PHP 本身。HTTP `404` 查站台和路徑，`502` 查 PHP-FPM 狀態，再核對 `fastcgi_pass` 與 FPM 的 `listen`。若收到 PHP 原始碼，先移除測試頁再查站台設定。

**紀錄**　課後確認 PHP-FPM 運作。12/4 在 Nginx 下執行 PHP 的實際輸出待確認。

## Apache

**學習目的**　切換 HTTP 服務前先找誰在監聽。回看 14–16 頁。

### systemctl is-active｜用狀態和監聽清單對照

```bash
systemctl is-active nginx httpd
sudo ss -ltnp '( sport = :80 )'
```

`systemctl` 查服務。日常可先用 `sudo ss -ltnp` 看完整清單。**選做：** 加上上面的 `sport` 條件，只顯示本機埠 80。`ss` 的 `-l` 看監聽、`-t` 看 TCP、`-n` 顯示數字、`-p` 顯示程序，篩選伺服端本機 80 埠。若兩個服務設定同一位址和埠，先決定讓哪一個接。

### apachectl configtest｜驗 Apache 設定

```bash
sudo apachectl configtest
```

`configtest` 預期顯示 `Syntax OK`。設定改好後，需要讓已執行的 Apache 重新讀設定時用 `systemctl reload httpd`。`restart` 會重新啟動服務。

### curl --noproxy｜確認切換後的 HTTP 回應

```bash
curl --noproxy '*' -i http://127.0.0.1/
```

在實驗 VM 確認要切換時，用 `systemctl stop nginx` 只停本次，`disable --now` 還會取消開機啟用。啟動 Apache 後重跑 `ss`，再用這條查已知頁面。Apache 常見文件根目錄是 `/var/www/html`，以站台設定為準。

**課後實測**　Apache 在 80 埠監聽，靜態頁回 HTTP 200。

## Samba 與 SELinux

**學習目的**　依序檢查 SMB 服務、TCP 445、正式帳號與分享讀寫。回看 43–45、49–54 頁。

### systemctl is-active｜查服務、設定與監聽

```bash
systemctl is-active smb
sudo testparm -s
sudo ss -ltnp '( sport = :445 )'
```

`is-active` 查 Samba 服務，`testparm -s` 檢查並列出 Samba 設定，`ss` 核對 TCP 445 是否由預期程序監聽。

### getenforce｜查 SELinux 模式、開關和標籤

```bash
getenforce
getsebool samba_enable_home_dirs
ls -ldZ /path/to/share
```

`getenforce` 查看目前模式。`getsebool` 查指定開關，家目錄分享才查這個項目。`ls -ldZ` 查目錄本身的權限與 SELinux 標籤，先換成實際路徑。

### Test-NetConnection -ComputerName｜從 Windows 測 TCP 445

```powershell
Test-NetConnection -ComputerName 192.0.2.10 -Port 445
```

在 PowerShell 執行，`-ComputerName` 換成 RockyA 的實際位址，`-Port` 指定 TCP 埠。看到 `TcpTestSucceeded : True` 後，用正式測試帳號登入指定分享，開啟或寫入授權的小檔案。Mac 可用 Finder 的 `smb://伺服器IP/分享名稱`。

**助理實測**　Windows TCP 445 可達。Mac 經短暫通道收到 SMB 回應。正式帳號和讀寫待確認。遇到拒絕，依序查帳號、分享設定、Linux 權限和 SELinux 標籤。

### Samba 分享｜從登入到讀寫驗收

1. RockyA 先用已教過的 `ip a` 確認 VM 位址。Windows 再用上面的 `Test-NetConnection` 查這個位址的 TCP 445。
2. Windows 檔案總管的位址列輸入 `\\\\伺服器IP\\分享名稱`，用授權的測試帳號登入。先開一個已知測試檔確認讀取權。
3. 如果分享設計為可寫，再建立一個全新小檔，關掉後重新開啟，確認內容正確。若是唯讀分享，預期可以開檔、寫入會遭拒。

**當日排錯**　最初測到的是 Windows 實體網卡位址。改核對 VM 位址、虛擬網卡與服務監聽後，發現 RockyA 的防火牆未允許測試來源。助理依實際來源做臨時放行後，Windows 才測通 445。正式帳號登入與分享讀寫仍待確認。

## Squid 正向代理

**學習目的**　對同一 HTTP 頁比較直連與代理，從日誌確認路徑。回看 35–37 頁。

### url='http://192.0.2.10/rocky-squid-probe.html'｜用同一個網址比較兩條路

```bash
url='http://192.0.2.10/rocky-squid-probe.html'
curl --noproxy '*' -sS -D - -o /dev/null "$url"
curl --noproxy '' --proxy http://127.0.0.1:3128 -sS -D - -o /dev/null "$url"
```

`url` 先換成自己的實驗頁。第一條 curl 直連，第二條明確指定本機 Squid。空的 `--noproxy` 讓環境裡的例外清單不影響此次代理測試。`-sS` 靜音但保留錯誤，`-D -` 印標頭，`-o /dev/null` 捨棄本文。

### tail -f｜即時核對代理日誌

```bash
sudo tail -f /var/log/squid/access.log
```

`-f` 持續看新行，按 Ctrl+C 結束。按請求時間和頁面路徑比對。`TCP_MISS/200` 是代理取回回應，`TCP_DENIED/403` 是代理拒絕。

**助理實測**　Rocky 上直連與指定代理皆回 200，代理的 `Via` 和日誌可對上。Windows 瀏覽器顯示的是直連測試頁，Windows 經代理和 HTTPS 待確認。

**Windows 排錯實錄**　Chrome 最初開的是 RockyA 的 3128，該埠是代理入口。練習時請在瀏覽器的代理設定填入入口，網址列則填 Apache 提供的測試頁。代理測試用同一路徑和時間核對 Squid 日誌。若畫面正常但日誌沒對到，先查 Windows 的代理設定，以及 RockyA 看到的是哪張虛擬網卡的來源位址。

**AI 輔助｜Samba／Squid 連線**

> 我在 Rocky Linux 實驗 VM 測試 Samba 或 Squid。請先給唯讀指令查服務監聽、firewalld zone、介面和已放行項目。先向我確認來源 IP／網段、目的服務及埠，再示範只對指定來源的最小暫時放行。請解釋每個參數、預期結果、永久規則的差異、驗證和撤回方式。
Squid 正向代理由客戶端使用，Nginx 反向代理由網站端轉送到後端。

[原始課堂筆記](https://github.com/Xm1980/rocky-linux-class-notes/blob/main/2026-12-04-rocky-server-beginners.md)
