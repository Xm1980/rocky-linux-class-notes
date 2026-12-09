# Rocky Linux｜12/3｜GNU Hello、XFS、網路與 Nginx

在 Rocky Linux 實驗 VM 練習。一般帳號可以下載與編譯，需要管理權限的步驟會標 `sudo`。

## GNU Hello

**學習目的**　把原始碼建置成程式，確認現在執行的是哪一份。回看《01 Linux.pdf》78–79 頁。

### pwd｜確認下載位置

```bash
pwd
```

`pwd` 印目前目錄的絕對路徑。從新的練習目錄開始。想查看這裡有哪些檔案，用 `ls`。

### curl -fLO｜下載原始碼

```bash
curl -fLO https://ftp.gnu.org/gnu/hello/hello-2.12.tar.gz
```

`-f` 遇到 HTTP 錯誤回報失敗，`-L` 跟隨重新導向，`-O` 沿用遠端檔名。自己取名時用小寫 `-o` 再接檔名。

### ls -lh｜查下載檔和大小

```bash
ls -lh hello-2.12.tar.gz
```

`-l` 顯示詳細清單，`-h` 用易讀單位。要看封存檔裡面有哪些項目，用下一條 `tar -tf`。

### tar -tf｜先看內容再解開

```bash
tar -tf hello-2.12.tar.gz
tar -xf hello-2.12.tar.gz
```

`-t` 列清單，`-x` 解開，`-f` 指定封存檔。先看到封存清單，再解到目前練習目錄。

### cd hello-2.12｜進入專案並找建置腳本

```bash
cd hello-2.12
ls
```

`cd` 切換目錄，`ls` 應列出 `configure` 和 `README`。想讀說明，用 `less README`，按 `q` 離開。

### dnf group｜查編譯工具群組

```bash
dnf group info "Development Tools"
```

`group info` 查群組資訊。缺工具時，在實驗 VM 用 `sudo dnf group install "Development Tools"`。引號保留名稱中的空格。

### ./configure &&｜產生建置規則

```bash
./configure && ls -l Makefile
```

`./` 指目前目錄，`configure` 檢查環境並產生建置檔。可以先執行 `./configure`，成功後再打 `ls -l Makefile`。**選做：** `指令 A && 指令 B` 只在 A 成功時執行 B，用 `ls -l` 確認看到 `Makefile`。若找不到腳本，先核對目錄和 `configure` 的拼字。

### make &&｜執行剛編譯的成品

```bash
make && ./src/hello
```

先單跑 `make`，成功後再執行 `./src/hello`。熟悉後可用 `&&` 合成上面一行。`make` 按 `Makefile` 的規則建置。成功後從 `src` 路徑執行，應印出 `Hello, world!`。要清掉建置產物再重編，用 `make clean`，再跑 `make`。

### make install｜選做安裝，核對路徑與版本

```bash
sudo make install
command -v hello
hello --version
```

`make install` 把成品放到設定的安裝位置。`command -v` 查 Shell 會選到哪一個命令，`--version` 顯示該份程式的版本。若只要練建置，直接執行 `./src/hello` 就完成。

### LANGUAGE=zh_TW hello｜選做單次繁體中文測試

```bash
LANGUAGE=zh_TW hello
```

`LANGUAGE=zh_TW` 為這次執行指定翻譯偏好。仍顯示英文時，用 `locale` 查語系，並核對翻譯資源。

**當日紀錄**　歷史有下載、編譯和安裝指令。實際輸出與中文顯示待確認。

## XFS 專案配額

**學習目的**　找到目錄所在的 XFS，並會看計量、強制限制和報表。回看《01 Linux.pdf》80–85 頁。

### findmnt -T｜找出掛載點與容量

```bash
findmnt -T "$HOME" -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h "$HOME"
```

`findmnt -T` 按路徑找掛載。`-o` 選欄位，`TARGET` 是掛載點，`FSTYPE` 是類型。`df -h` 看該檔案系統容量。以下 `/` 應換成練習目錄實際所在的 XFS 掛載點。

### xfs_quota -x｜查專案配額狀態

```bash
sudo xfs_quota -x -c 'state -p' /
```

`-x` 開管理模式，`-c` 執行引號內的子指令，`-p` 查專案配額。看 `Accounting` 和 `Enforcement` 是否都開啟。第 82 頁的 `rootflags=prjquota` 適用根檔案系統情境，根掛載變更依講義並在可還原 VM 操作。

### xfs_quota -x｜為練習目錄初始化專案

```bash
sudo xfs_quota -x -c 'project -s 10000' /
```

先在 `/etc/projects` 用 `ID:絕對路徑` 登記自己新建的練習目錄，選未使用的 ID。`project -s` 初始化該目錄樹的專案標記。檢查 ID、路徑和掛載點再執行。

### xfs_quota -x｜設定上限並核對報表

```bash
sudo xfs_quota -x -c 'limit -p bsoft=8g bhard=10g 10000' /
sudo xfs_quota -x -c 'report -p -b -h -n' /
```

`bsoft` 是軟上限，超過後進入寬限期。`bhard` 是硬上限。`report` 查看用量和上限，`-b` 查區塊、`-h` 易讀單位、`-n` 顯示數字 ID。報表應出現自己的 ID 和兩個上限。

**Codex 代查**　13:57 查到 `/` 計量開、強制限制關。13:59 起查到兩者皆開。指定目錄與實際寫入限制待確認。

## 網路與 DNS

**學習目的**　分別找本機位址、預設路由和網域解析結果。回看《02 Server.pdf》2–4 頁。

### ip a｜查位址和路由

```bash
ip a
ip route
```

`ip a` 是 `ip addr` 的短寫。找實際網卡下的 `inet` 看 IPv4；`inet6` 是 IPv6。若預設沒有上色，用 `ip -c a`。**選做：** `ip -br -4 addr` 快覽各網卡的 IPv4。`ip route` 查路由，`default` 是沒有更精確路由時的預設方向。

### cat /etc/resolv.conf｜看解析設定並實際查名字

```bash
cat /etc/resolv.conf
getent hosts example.com
```

`cat` 印檔案，找 `nameserver`。`getent hosts` 透過系統設定解析指定名稱，回傳位址就是這次解析成功。

### nmcli connection｜先找連線，再視需要編輯

```bash
nmcli connection show
sudo nmtui
```

`nmcli` 列出連線設定檔和裝置。`nmtui` 是互動設定介面。要改 DHCP 或固定 IP 時，到 VM 主控台操作，套用後重查位址、路由和名稱。

**當日紀錄**　歷史有查詢與重新啟用連線。手動練習的位址、路由及解析結果待確認。

## Nginx

**學習目的**　用本機 HTTP 讀回自己的靜態測試頁。回看《02 Server.pdf》5–7 頁。

### dnf install｜安裝、啟動並查狀態

```bash
sudo dnf install nginx
sudo systemctl enable --now nginx
systemctl is-active nginx
```

`dnf install` 裝套件，`enable --now` 設為開機啟動並立即啟動，只要啟動這次就用 `start`。`is-active` 預期顯示 `active`。

### nginx -t｜查設定和 HTTP 標頭

```bash
sudo nginx -t
curl -I http://localhost/
```

`nginx -t` 測設定，`curl -I` 送 HEAD 請求看狀態碼及標頭。想讀頁面內容，用一般 GET。

### nginx -T、printf、tee｜建立一個獨立的靜態測試頁

先用 `sudo nginx -T` 看實際站台的 `root`。大寫 `-T` 會測試並列出載入的設定。下面假設 localhost 對應到 `/usr/share/nginx/html`，請換成你的實際路徑。

```bash
docroot=/usr/share/nginx/html
sudo ls -l "$docroot"
```

先確認清單裡沒有 `rocky-practice.html`。若已有同名檔，換一個新檔名，下一步的網址也一起更換。

```bash
printf '%s\n' '<h1>Rocky Linux practice</h1>' | sudo tee "$docroot/rocky-practice.html"
```

先單跑 `printf '%s\n' '<h1>Rocky Linux practice</h1>'`，會看到一行 HTML。`%s` 是字串，`\n` 是換行。整行用 `|` 把文字交給 `tee`，由 `sudo tee 檔名` 寫入站台目錄並印回終端機。只加靜態檔時，可以直接用下一條 `curl` 驗收。

### curl -fsS｜讀回自己寫的測試頁

```bash
curl -fsS http://localhost/rocky-practice.html
```

請求上一步建立的測試頁。`-f` 遇 HTTP 錯誤回報失敗，`-s` 隱藏進度，`-S` 保留錯誤訊息。看到自己的文字就過關。`404` 先查站台和路徑，`403` 查存取權與 SELinux 標籤。

**教學補充**　測試頁是複習驗收。12/3 有安裝、啟動和編輯首頁紀錄，當天的 HTTP 結果待確認。12/4 Codex 的語法及服務檢查另計。

[原始課堂筆記](https://github.com/Xm1980/rocky-linux-class-notes/blob/main/2026-12-03-rocky-linux-beginners.md)
