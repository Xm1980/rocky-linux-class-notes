# Rocky Linux 課堂筆記｜2026-12-03｜初學者版

> 這份筆記對照講義、Bash 歷史及 Rocky 上的 Codex 工具紀錄，時間以台灣時間（Asia/Taipei）為準。Bash 歷史不含終端輸出；有配對工具結果的 Codex 查驗會另外註明，不當成學員手動完成。文中的「過關」是複習時要自行確認的檢查點。

| 當日紀錄 | 複習主題 | 回看講義（PDF 頁碼） |
| --- | --- | --- |
| 10:17–11:23 | 下載、編譯及執行 GNU Hello | `01 Linux.pdf`，第 78–79 頁 |
| 13:34–14:10 | XFS 專案配額 | `01 Linux.pdf`，第 80–85 頁 |
| 14:50–15:46 | 網路連線、路由與 DNS | `02 Server.pdf`，第 2–4 頁 |
| 15:52–16:27 | 安裝 Nginx、確認服務與靜態網頁 | `02 Server.pdf`，第 5–7 頁 |

**開始前：** 以下指令在 Rocky Linux VM 輸入，不在 Mac 終端直接執行。先用一般帳號；看到 `sudo` 才需要提升權限。每個區塊做完先看檢查點，不要整頁貼進終端機。會改開機、網路或服務的步驟，只在可還原的實驗 VM 練習。

## 1. GNU Hello：從下載到第一次執行

**目標：** 知道 `configure`、`make`、`make install` 各做什麼，並能判斷自己跑到哪一份程式。

### 步驟 1｜下載，先確認壓縮檔能被讀取

在家目錄或自己的練習目錄執行：

```bash
pwd
curl -O https://ftp.gnu.org/gnu/hello/hello-2.12.tar.gz
ls -lh hello-2.12.tar.gz
tar -tf hello-2.12.tar.gz | head
```

`pwd` 告訴你檔案會存在哪裡，`curl -O` 沿用遠端檔名。課堂先試過小寫 `-o` 卻只給網址；小寫的寫法要先給輸出檔名，再給網址。**過關：** 能找到壓縮檔，且 `tar -tf` 列得出內容；若無法讀取，先別解壓。

### 步驟 2｜解壓，進到有建置腳本的目錄

```bash
tar -xf hello-2.12.tar.gz
cd hello-2.12
pwd
ls
```

`tar -xf` 才會把內容解出來，`cd` 改變目前工作目錄。**過關：** 路徑最後是 `hello-2.12`，且列表中看得到 `configure`。可先用 `less README` 看專案說明，按 `q` 離開。

### 步驟 3｜準備工具，再設定建置

```bash
dnf group info "Development Tools"
```

`Development Tools` 是套件群組，所以用 `dnf group info`。如果 VM 還沒裝這組工具，可用 `sudo dnf group install "Development Tools"`；先看 DNF 列出的安裝項目再確認。

```bash
./configure
ls -l Makefile
```

`./` 表示執行目前目錄的檔案；`configure` 會檢查環境並產生建置用的檔案。**過關：** 這次 `configure` 沒有報錯，並找到 `Makefile`。若是在舊目錄重做，只看到已有的 `Makefile` 不能證明這次成功。

### 步驟 4｜先跑剛編譯的檔案，再決定要不要安裝

```bash
make
./src/hello
```

`make` 按照 `Makefile` 的規則建置；`./src/hello` 指定執行這份原始碼目錄裡的成品。如果只想練習，到這裡就夠了。若要在課堂 VM 重做安裝，再執行：

```bash
sudo make install
command -v hello
hello --version
LANGUAGE=zh_TW hello
```

`make install` 把成品放到安裝位置；只打 `hello` 時，Shell 會依自己的命令搜尋規則選擇程式。最後一行只為這次執行指定 gettext 的語言偏好，是講義的單次中文測試，不會永久改系統。若沒有顯示中文，先用 `locale` 看語系，再確認翻譯資源是否已安裝。

**課堂排錯：** `make clear` 改成 `make clean`，`./configre` 改成 `./configure`。清除建置產物後重跑 `make`，不會自動更新先前安裝的那份程式。講義還提到反安裝，但當日歷史未見該步驟，未列入本次操作。

**當日結果：** Bash 歷史支持曾輸入下載、建置及安裝指令，但沒有可用輸出確認成品和語言結果。多語言循環是個人試驗，不列為課程內容。

## 2. XFS 專案配額：先找掛載點，再限制目錄用量

**目標：** 分清檔案系統的容量和某個目錄樹的額度。軟上限可以暫時超過，在寬限期過後就會限制繼續寫入；硬上限是寫入不能超過的門檻。

### 步驟 1｜查練習目錄在哪個檔案系統

```bash
findmnt -T "$HOME" -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h "$HOME"
```

`TARGET` 是掛載點，`FSTYPE` 是檔案系統類型。**過關：** 確定要限制的目錄位於 XFS 上，記下它的掛載點。下列配額範例假設家目錄所在的掛載點是 `/`；若結果是 `/home`，不要照抄根檔案系統的啟用方式。

### 步驟 2｜先檢查是否已啟用專案配額

```bash
sudo xfs_quota -x -c 'state -p' /
```

用實際掛載點取代範例的 `/`。`-x` 進入管理模式，`-c` 交給工具一條子指令，`state -p` 查專案配額狀態。**過關：** 確認 `Accounting`（計量）及 `Enforcement`（強制限制）都已開啟。

講義第 82 頁和歷史都出現用 `grubby` 加入 `rootflags=prjquota` 後重開機的方式。若根檔案系統上的配額尚未啟用，這一步請在有快照、能用 VM 主控台復原，且老師確認的環境下依講義操作。**不要拿根檔案系統的開機參數去套獨立掛載的 `/home`。**

### 步驟 3｜把專案 ID 配給一個練習目錄

依講義編輯 `/etc/projects`；每行使用「數字 ID:絕對路徑」。選一個尚未使用的 ID，路徑指向你在該 XFS 上建立的測試目錄。比方說，`10000:/home/student/quota-practice` 是示意，不要直接貼成你的實際路徑，也不要重複使用別人的 ID。

```bash
sudo xfs_quota -x -c 'project -s 10000' /
```

同樣要換成自己的 ID 和掛載點。`project -s` 會初始化該目錄樹的專案標記；當天先試了複數 `projects -s`，後來改為單數。**過關：** 確認映射路徑正確，沒有把整個家目錄或其他人的檔案誤標。

### 步驟 4｜設限，從報表確認

```bash
sudo xfs_quota -x -c 'limit -p bsoft=8g bhard=10g 10000' /
sudo xfs_quota -x -c 'report -p -b -h -n' /
```

第一行設定專案 10000 的區塊軟上限 `8g` 和硬上限 `10g`，第二行列出各專案的用量與上限。**過關：** 報表找得到自己的專案 ID，軟硬上限和設定一致。講義的 `timer -p -b 3d` 用來設定檔案系統上的專案區塊配額寬限時間，不是只改某個 ID；個人複習可略過，無須寫入大量檔案測試。

**Codex 代查與調整：** 13:57 一筆對根掛載點 `/` 的專案配額查詢顯示 `Accounting: ON`、`Enforcement: OFF`。同一段紀錄有 Codex 執行 `grubby` 更新開機參數並成功回傳；13:59 起有另幾次查驗顯示 `/` 的兩項皆為 `ON`。這是不同時間的查詢結果，不能單憑時間前後斷定是哪一步使它生效，也不能套用到獨立掛載的 `/home`。專案 ID 是否綁到預期目錄、指定上限是否真的限制寫入，仍待確認。[Red Hat：XFS 配額](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/assembly_limiting-storage-space-usage-on-xfs-with-quotas_managing-file-systems)

## 3. 網路：先看位址，再看路由和 DNS

**目標：** 不把「有 IP」「能找到路由」「能解析網域」當成同一件事。

### 步驟 1｜先做只讀檢查

```bash
ip addr
ip route
cat /etc/resolv.conf
```

1. `ip addr`：找出 VM 接網路的介面和它的位址。只有 `lo` 上的迴環位址，不代表已連上區域網路。
2. `ip route`：找 `default` 路由。它提供前往沒有更精確路由的目的地時的預設方向。
3. `/etc/resolv.conf`：看有沒有 `nameserver`。看見一筆設定並不等於解析已成功；教學補充：用 `getent hosts example.com` 確認能否解析，再將結果和路由分開判讀。

### 步驟 2｜需要修改才開 NetworkManager

```bash
nmcli connection show
sudo nmtui
```

先看連線設定檔的 **NAME** 和綁定裝置的 **DEVICE**，兩者不一定同名。`nmtui` 是文字介面，進去後再依講義和老師提供的網段，確認是自動取得位址（DHCP）還是手動設定。用 SSH 連線時不要直接套用改動；先到 VM 主控台，以免斷線後回不去。重新啟用連線後，再回到步驟 1 重查。

**當日結果：** Bash 歷史有查詢與重新啟用連線的嘗試。Codex 也另外做過網路查詢與防火牆排錯；不把那些操作算成手動完成，也不能據此確認手動練習的 IP、路由或 DNS 結果。

## 4. Nginx：先確認服務，再測一個自己的網頁

**目標：** 知道服務啟動、設定正確、能回應 HTTP 是三項檢查。

### 步驟 1｜安裝、啟動、查狀態

```bash
sudo dnf install nginx
sudo systemctl enable --now nginx
systemctl is-active nginx
```

`enable --now` 同時設定開機啟動和立即啟動。**過關：** `is-active` 顯示 `active`。若不是，先用 `systemctl status nginx --no-pager` 看原因，不要猜是哪個服務佔了連接埠。當天有停止另一個 HTTP 服務的紀錄，但沒有輸出證明發生衝突。

### 步驟 2｜確認設定和本機回應

```bash
sudo nginx -t
curl -I http://localhost/
```

`nginx -t` 檢查設定是否可讀及語法是否正確，`curl -I` 看 HTTP 回應標頭。**過關：** 設定檢查成功，並收到本機 HTTP 回應。若設定不是監聽預設的 80 埠，請把網址改成實際埠號。這是 VM 本機測試，不需要為複習開防火牆或把服務對外公開。

### 步驟 3｜加一頁測試，不覆寫首頁（教學補充）

在 `/etc/nginx/nginx.conf` 及其載入的站台設定裡，找到這個站台的 `root`。講義的例子是 `/usr/share/nginx/html`；只有確認你的站台也用這個目錄，才照下列範例。若同名檔案已存在，請改個新檔名，避免覆寫。

```bash
docroot=/usr/share/nginx/html
printf '%s\n' '<h1>Rocky Linux practice</h1>' | sudo tee "$docroot/rocky-practice.html"
curl -fsS http://localhost/rocky-practice.html
```

`tee` 會把文字存成檔案；最後一行應能讀回剛寫的內容。如果只加靜態檔、沒有動 Nginx 設定，通常不用重啟。若出現 `404`，先核對網址、檔名、站台與文件根目錄；若是 `403`，再查檔案權限和 SELinux 標籤，不要為排錯關閉 SELinux。

**當日結果：** 一般帳號記錄有安裝、啟動及切換身分，較晚的 `root` 歷史有編輯 `index.html`。沒有足夠證據確認 12/3 當天的網頁內容、檔案所在目錄或 HTTP 結果。12/4 有 Codex 額外做 Nginx 的設定語法與服務檢查；是隔日排錯證據，不回填成 12/3 的成果。PHP 與反向代理雖然也在講義，未列入這次的複習範圍。[Nginx：命令列選項](https://nginx.org/en/docs/switches.html)

## 課後自查：值得保留的三組輸出

1. **Hello：** `./src/hello`、`command -v hello`、`hello --version`。分辨剛編譯的版本與裝到系統的版本。
2. **XFS：** 目標目錄的 `findmnt`、對應掛載點的 `state -p` 和 `report -p`。核對掛載點、是否真的啟用，以及自己的 ID 和上限。
3. **Nginx：** `nginx -t`、`systemctl is-active nginx` 和本機請求的 HTTP 結果。三樣都要看，才能區分設定、服務與網頁的問題。

只收錄可公開的教學整理與示意值。課堂講義原檔、個人測試、原始 Bash／Codex 對話與私人環境資料均不附上。
