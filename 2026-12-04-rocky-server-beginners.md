# Rocky Linux 課堂筆記｜2026-12-04｜Server 入門

這份筆記依當日 Bash 歷史、Rocky 上的 Codex 整理報告、當日的課程問答、實測紀錄與《02 Server.pdf》撰寫，時間以台灣時間為準。**歷史只能證明指令曾輸入。** 下文另標示課後實測，以及哪些是給初學者跟做的步驟，不把 Codex 代查或個人排錯算成手動成果。

| 複習主題 | PDF 頁碼 | 練習重點 |
| --- | --- | --- |
| Nginx 與 PHP-FPM | 6–9 | 確認看到的是 PHP 執行結果，不只是 HTTP 200 |
| Apache 與連接埠 | 14–16 | 看誰真正監聽 HTTP，分清啟用服務、重載與重啟 |
| Samba 與 SELinux | 43–45、49–54 | 分開檢查 TCP、登入、分享權限與 SELinux |
| Squid 正向代理（延伸） | 35–37 | 分清能開網頁和確認有走代理 |

以下步驟以自己的實驗 VM 為準。先查再改；有遠端連線或正在使用的服務時，不要為了複習直接停服務或改防火牆。

## 1. Nginx 與 PHP-FPM：先驗靜態頁，再驗 PHP

**目標：** 知道 Nginx 接 HTTP 請求，而 PHP-FPM 執行 PHP，兩者之間用 FastCGI 溝通。

1. 先用 `rpm -q nginx php-fpm php-cli` 查套件。若是空白的實驗 VM，按講義準備 `nginx`、`php-fpm` 與用來做 CLI 檢查的 `php-cli`。不要在 Apache 已使用同一個位址與埠時啟動同樣監聽的 Nginx。
2. 用下列指令看狀態；`-t` 是語法檢查，不代表 FastCGI 已連上。

   ```bash
   systemctl is-active nginx php-fpm
   sudo nginx -t
   curl --noproxy '*' -i --max-time 5 http://127.0.0.1/
   ```

3. 確認該站台的文件根目錄後，新增一個未被使用的 `rocky-php-check.php`，不要覆寫首頁。內容只需一個測試標記，不用 `phpinfo()` 暴露環境設定。

   ```php
   <?php echo "PHP-FPM OK\n";
   ```

   ```bash
   curl --noproxy '*' -i --max-time 5 http://127.0.0.1/rocky-php-check.php
   ```

   **過關：** 回應本文是執行後的 `PHP-FPM OK`，而非 PHP 原始碼。若回 `404`，先核對站台、路徑與檔名；若回 `502`，先查 PHP-FPM 狀態，再對照 Nginx 的 `fastcgi_pass` 和 PHP-FPM 的監聽端點。只更改頁面內容通常不用重啟 Nginx。

**紀錄與結果：** 上午有安裝、啟用 PHP-FPM 與編修 PHP 測試頁的紀錄；下午也有請求 PHP 頁面的指令，但那時已出現 Apache 切換操作，不能把它當成 Nginx 成功執行 PHP 的證據。課後確認 PHP-FPM 在跑；當日 PHP 頁面的實際輸出未確認。

## 2. 換到 Apache：先看誰占著 HTTP 埠

**目標：** 分辨「服務是 active」和「實際由誰回應 HTTP」。

1. 先看現況：

   ```bash
   systemctl is-active nginx httpd
   sudo ss -ltnp '( sport = :80 )'
   ```

   若兩套服務都設定要用相同位址的 80 埠，通常只能一套成功監聽。先決定當下要讓哪套服務負責，不要只靠反覆重啟排錯。

2. 確認要切到 Apache 時，在實驗 VM 先停止占用相同埠的服務。歷史中的 `disable --now nginx` 同時停止服務並取消開機啟用；如果只想停這次，`stop` 就夠，不必改開機行為。
3. 用 `sudo apachectl configtest` 做語法檢查。需要調整 Apache 時，在語法通過後再重載已啟動的服務。預設網站目錄通常是 `/var/www/html`，有虛擬主機時以實際設定為準。
4. 再查 `ss`，並用 `curl --noproxy '*' -i http://127.0.0.1/` 或已知的靜態測試頁核對回應。先確認服務和靜態頁，才測 PHP。

**紀錄與結果：** 歷史有停用 Nginx、啟用 Apache 並嘗試重載。課後實測 `httpd` 在跑、`nginx` 未啟動，80 埠由 Apache 監聽，靜態測試頁回 HTTP 200。這證明課後的服務狀態，不是每次重載都成功的證據。

## 3. Samba：能連到 445，不代表能登入或寫檔

**目標：** 照「服務 → TCP → 登入 → 分享權限」的順序檢查，不把四件事混在一起。

1. **看伺服器。** Rocky 的 Samba 服務是 `smb`。下列查詢不改設定。

   ```bash
   systemctl is-active smb
   sudo testparm -s
   sudo ss -ltnp '( sport = :445 )'
   getenforce
   getsebool samba_enable_home_dirs
   ```

   `testparm` 檢查 Samba 設定能否讀取，不會驗證密碼或檔案權限。若練習的是一般共用目錄，不要為了排錯就開啟家目錄分享；講義的 `samba_enable_home_dirs` 專用於家目錄情境，`-P` 會讓改動在重開機後保留。

2. **從用戶端測 TCP。** 先確認 VMware 的主機與 VM 有不同位址；把下列範例值換成自己 VM 的實際位址。Windows PowerShell：

   ```powershell
   Test-NetConnection -ComputerName 192.0.2.10 -Port 445
   ```

   `TcpTestSucceeded : True` 表示到得了 445，但不代表有權列出分享。若 TCP 不通，先核對目標位址、網路模式、服務監聽和防火牆，不要先改密碼。

3. **登入並檢查單一測試分享。** 在 Windows 檔案總管使用 `\\\\伺服器IP\\分享名稱`，或在 Mac 的 Finder 使用 `smb://伺服器IP/分享名稱`。用授權的測試帳號登入，登入後再用無敏感資料的小檔案測讀寫。連得上卻遭拒時，依序核對 Samba 帳號、分享設定、Linux 檔案權限和 SELinux 標籤（`ls -ldZ`）；別用停用 SELinux 或把資料夾改成人人可寫當解法。

**紀錄與結果：** 歷史有 Samba 啟用、`smbpasswd` 與家目錄 SELinux 設定；沒有將實際帳號寫進筆記。課後查到 SELinux 仍是 `Enforcing`，家目錄分享的 boolean 為 `on`。另外由助理做的連線測試中，Windows 可以連到 TCP 445，Mac 經臨時 SSH 通道也收到 SMB 回應；既有登入身分或訪客測試被拒，**尚未驗證正式帳號及分享讀寫**。

## 4. Squid：用同一頁比較直連與代理（延伸實作）

**目標：** 知道 Squid 是用戶端選用的**正向代理**，和講義第 10–11 頁由網站管理者部署的 Nginx **反向代理**不同。

1. 先準備自己的 HTTP 測試頁。網址指向網站；Squid 的 3128 是給客戶端設定代理用，不是這個網頁的埠。
2. 如果 Squid 就跑在實驗 VM 本機，可以從同一台 VM 比較兩個 HTTP 請求。以下網站位址是示意，使用時換成自己的實驗網站：

   ```bash
   url='http://192.0.2.10/rocky-squid-probe.html'
   curl --noproxy '*' -sS -D - -o /dev/null "$url"
   curl --noproxy '' --proxy http://127.0.0.1:3128 -sS -D - -o /dev/null "$url"
   ```

3. **過關：** 兩個請求都可能回 `200`。判斷有沒有走 Squid，要看代理回應的 `Via`，並用時間和路徑對照 `/var/log/squid/access.log`。例如 `TCP_MISS/200` 代表請求經 Squid 取得回應；`TCP_DENIED/403` 則是代理收到請求但規則拒絕。測試時不需要把 3128 開給整個網段。HTTP 成功不等於 HTTPS 成功。

**助理延伸實測：** 在 Apache 新增一個靜態測試頁，未更改 Squid 或 Windows 的代理設定。Rocky 上直連與經 Squid 都是 HTTP 200；後者另有 `Via` 和 `TCP_MISS/200`。Windows Chrome 已確實顯示頁面，但尚未證明 Windows 是經代理開啟。課後日誌確認這台 Squid 會略去 URL 的查詢參數，所以示範以時間與路徑比對。


## 5. 排錯實錄：兩次容易看錯的連線

### Samba｜打到主機，不代表打到 VM

1. **最初的現象：** Mac 可以用已設定的 SSH 轉送進 Rocky，但 Windows 和 Mac 用同一個位址測 SMB 卻沒通。
2. **定位問題：** 那個位址其實屬於 Windows 的實體網卡，只有既有 SSH 轉送會把指定連線交給 VM。Windows 用那個位址測 445 時等於在測自己。改查 Rocky 的實際位址、Windows 的 VMware 虛擬網卡和 Rocky 的 445 監聽後，又發現 Rocky 防火牆沒有放行該來源。
3. **處理與驗證：** 經確認後，只在 Rocky 新增一條允許 Windows 虛擬網卡來源連入 TCP 445 的現行規則，沒開給整個網段。這不是永久規則，防火牆重載或 VM 重開機後會消失。重測 Windows 的 TCP 445 已通，但列分享仍被拒。Mac 另用既有 SSH 建立短暫測試通道，收到 Samba 的驗證回應，訪客登入被拒後即關閉通道。
4. **下次怎麼查：** 先確認測到的主機，再依序查 TCP、登入和分享權限。不要因為 Windows「網路」頁面沒列出設備，就認定 Samba 不通；設備探索和在檔案總管位址列直接連分享是兩回事。

### Squid｜打開網頁，不代表有走代理

1. **最初的現象：** Windows Chrome 開 Rocky 的 `:3128` 等到逾時。那是**代理入口**，測試網頁由 Apache 的 HTTP 埠提供；不應把代理埠直接填到網頁網址。
2. **對照兩條路：** 助理用同一份頁面比較直連與指定代理。Rocky 上兩次都是 HTTP 200，但只有經代理的回應有 Squid 的 `Via`，也能在 Squid 日誌對到 `TCP_MISS/200`。日誌保留頁面路徑，省略查詢參數；用時間和路徑交叉核對。
3. **Windows 驗到哪裡：** 改用 HTTP 頁面網址後，Windows Chrome 確認顯示頁面。當時 Rocky 的 3128 入站規則和 Squid 的來源規則允許的是 Windows 的實體網卡位址；Windows 從 VMware NAT 網段直連 Rocky 時，來源則是虛擬網卡位址。這次沒修改代理規則，也沒驗證 Windows 經代理或 HTTPS 成功。

## 課堂問答：看懂三個相似的名詞

- **Apache UserDir 和 Samba 家目錄是一樣的嗎？** 不一樣。Apache UserDir 把管理者指定的子目錄（如 `public_html`）透過 HTTP 發布，典型網址是 `/~student/`；它不是把整個家目錄變成網路磁碟。Samba 則用 SMB 提供共享檔案，是否能列出或讀寫仍由帳號和權限決定。這是問答概念，不代表 VM 已成功啟用 UserDir。
- **網路芳鄰、SMB 和 NFS mount 差在哪？** 「網路芳鄰」是 Windows 探索附近設備的介面，SMB 才是存取分享內容的協定，Samba 是 Linux 上提供這種服務的軟體。NFS mount 是用另一種協定把遠端分享掛成 Linux 本機的一個目錄；檔案仍在遠端。NFS 在這裡只作概念對照，未列為當日實作。
- **只有 `history` 能不能知道操作成功？** 不能。它回答的是 Shell 記了哪些指令；還要搭配服務狀態、終端輸出、HTTP 回應或日誌，才能判斷執行結果。反向代理與負載平衡也有在 Codex 討論，前者轉送到後端，後者可分流到多個後端；沒有把設計提示詞算成已部署結果。

## 小抄：排錯時先做哪個檢查？

- **連不上：** 先核對目標 IP 和埠，再看 `systemctl is-active`、`ss -ltnp`，最後查防火牆。
- **網頁能開但 PHP 沒跑：** 查回應本文，不只看狀態碼；再查 PHP-FPM 和 FastCGI。
- **SMB 通但進不了分享：** 查帳號、分享與檔案權限，不把 TCP 成功當成登入成功。
- **容量還有卻不能建檔：** 歷史曾用 `df -i` 排查 inode；用 `df -h` 查容量、`df -i` 查檔案系統可用的 inode，兩者不是同一回事。Codex 報告另記錄曾輸入臨時 Python HTTP 服務指令；沒有證據顯示它成功收到請求，且不必以 root 啟動來做個人複習。

教材裡也有 DNS/DHCP、FTP、NAT 等章節，但這次回收的紀錄不足以認定當天有實作，未列為本日成果。本文只含整理後的教學內容；未附原始 Bash 歷史、Codex 對話、私人位址、帳號或講義檔。
