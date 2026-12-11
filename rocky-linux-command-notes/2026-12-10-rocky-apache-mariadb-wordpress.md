# Rocky Linux｜12/10｜Apache、SELinux、MariaDB、PHP-FPM 與 WordPress

**學習目的**　在 RockyA 把靜態網頁、PHP 執行、MariaDB 登入和 WordPress 安裝分開驗收。RockyA 是主機／伺服器，RockyB 是測試用戶端。下列命令是隔離實驗 VM 的重練示範。網站路徑、資料庫及帳號均為示意值。預設站台用本機網址測試，若你使用其他站台，請對照實際的文件根目錄與網址。

## 當日紀錄

| 台灣時間 | RockyA 的當日命令紀錄 |
| --- | --- |
| 09:29–10:37 | 查 Apache 位置、啟動 Apache，並查服務狀態。 |
| 10:49–10:56 | 查 SELinux 布林值，歷史有調整 `httpd_can_network_connect` 的指令。 |
| 13:52–13:58 | 安裝 MariaDB 伺服器與用戶端、啟用服務，並執行 sudo mariadb。 |
| 14:21–14:22 | 安裝 php-mysqlnd 等擴充、重啟 PHP-FPM，歷史有調整 `httpd_can_network_connect_db` 的指令。 |
| 14:25–14:30 | 取得 WordPress、執行 restorecon 與 php -l。 |

**待確認**　這次讀到的是命令整理。當日兩個布林值的最終狀態、MariaDB 登入及 WordPress 的 HTTP 結果沒有重測。RockyB 的快照比 12/8 多 194 行，增量無時間戳，歸屬日期待確認。

## Apache｜先確認本機 HTTP

**學習目的**　依序找程式、測設定、啟動服務、取得網頁回應。以下在 RockyA 執行。

```bash
whereis httpd
```

whereis 尋找程式、原始碼和手冊的常見位置。只想找執行檔，可加 -b。想查套件是否安裝，用 rpm -q httpd。若實驗 VM 缺套件，用 sudo dnf install httpd 安裝。

```bash
sudo apachectl configtest
```

configtest 檢查設定，預期看到 Syntax OK。若報錯，先看訊息指出哪個檔案和哪一行。若啟動時遇到埠被占用，可用 sudo ss -ltnp 查 TCP 監聽程序。

```bash
sudo systemctl start httpd
systemctl status httpd
```

start 啟動本次服務。status 看目前狀態和近期訊息，按 q 離開。只想看一行結果，用 systemctl is-active httpd，預期看到 active。

```bash
curl -i http://localhost/
```

-i 同時顯示 HTTP 標頭和頁面內容。**過關**　請求一個已知的靜態頁，看到 HTTP 200 與預期內容。若預設首頁出現 403，先核對實際站台和文件根目錄，也可依 [12/3 靜態頁練習](./2026-12-03-rocky-linux-beginners.md#nginx) 建一個獨立測試頁。

## SELinux｜依症狀選擇布林值或文件標籤

**學習目的**　分辨「服務要向外連線」與「網站檔案要能讀取」兩類問題。回看《02 Server.pdf》56–63 頁。以下在 RockyA 執行。

```bash
getenforce
getsebool httpd_can_network_connect
getsebool httpd_can_network_connect_db
```

getenforce 回報目前模式。getsebool 查指定開關，輸出 on 或 off。`httpd_can_network_connect` 涵蓋較廣的對外網路連線，`httpd_can_network_connect_db` 對應資料庫網路連線。下面的 WordPress 練習採同機 localhost，先按原設定測試。若架構改成 TCP 資料庫且確認是 SELinux 阻擋，再依需求選較窄的開關。

```bash
sudo ausearch -m AVC -ts recent
```

**選做｜查拒絕紀錄。** 在重現問題後執行。-m AVC 篩出 AVC 類型，-ts recent 查近期事件。對照失敗時間、程序與目標，判斷卡在文件標籤或連線權限。

```bash
sudo setsebool httpd_can_network_connect_db on
getsebool httpd_can_network_connect_db
```

**條件式練習。** 確認需要放行資料庫網路連線才調整。先記下原值，setsebool 省略 -P 時修改目前狀態。重做同一個失敗操作驗收。如果原值是 off，測完可用同一條命令把 on 改成 off 還原。-P 用於確定要永久保留的設定。

> **AI 輔助**　我在 RockyA 的隔離 VM 測 Apache、PHP-FPM 和 MariaDB。請根據我貼的去識別錯誤訊息，先提供唯讀指令查服務、資料庫連線方式、AVC、文件標籤和布林值。請逐條解釋結果，再建議最小調整與複驗方式。若需要暫時變更，請列出如何回復原值。

## MariaDB｜先測服務，再測 WordPress 專用帳號

**學習目的**　在 RockyA 建立一個獨立的實驗資料庫，讓 WordPress 只用該資料庫的權限。

```bash
rpm -q mariadb-server mariadb
sudo dnf install mariadb-server mariadb
```

rpm -q 查已安裝套件。缺套件再執行 dnf install，mariadb-server 是伺服器套件，mariadb 提供用戶端。

```bash
sudo systemctl enable --now mariadb
systemctl is-active mariadb
sudo mariadb
```

enable --now 同時設定開機啟動和立即啟動。is-active 預期回 active。sudo mariadb 在採預設本機管理驗證的實驗 VM 進入 SQL 介面。看到 MariaDB 提示字元後，才在裡面逐條輸入以下 SQL。若你的 VM 已改用其他管理驗證，請用講義指定的方法登入。

```sql
CREATE DATABASE wp_lab CHARACTER SET utf8mb4;
CREATE USER 'wp_lab_user'@'localhost' IDENTIFIED BY '請換成自行產生的測試密碼';
GRANT ALL PRIVILEGES ON wp_lab.* TO 'wp_lab_user'@'localhost';
EXIT;
```

CREATE DATABASE 建立專用資料庫。CREATE USER 建立本機測試帳號，請先換掉密碼佔位文字。GRANT 的 wp_lab.* 將權限限於這個資料庫，以便安裝程式建表及更新內容。EXIT 回到 Bash。若同名資料庫或帳號已存在，先選新的練習名稱。

```bash
mariadb -u wp_lab_user -p wp_lab
```

-u 指定帳號，-p 讓程式互動詢問密碼，最後的 wp_lab 是要開啟的資料庫。**過關**　在 SQL 介面執行 SELECT DATABASE(); 看見 wp_lab，再用 EXIT; 離開。

## PHP-FPM 與 WordPress｜從語法檢查走到網頁驗收

**學習目的**　在 RockyA 依序準備 PHP 擴充、放置網站檔案、核對標籤及設定，最後從瀏覽器完成安裝。先核對你要下載的 WordPress 版本與 VM 的 PHP、MariaDB 相容性。[WordPress 安裝手冊](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)

```bash
sudo dnf install php php-fpm php-mysqlnd
sudo systemctl enable --now php-fpm
systemctl is-active php-fpm
```

php-mysqlnd 提供 PHP 用來連 MySQL／MariaDB 的驅動。enable --now 適合第一次啟用。若服務已在運作後才加擴充，用 sudo systemctl restart php-fpm 讓它重新載入。is-active 預期回 active。若想檢查 PHP 命令列載入的模組，可用 php -m 找 mysqli 與 pdo_mysql；網頁執行結果留到瀏覽器驗收。

```bash
curl -fLO https://wordpress.org/latest.tar.gz
tar -tzf latest.tar.gz
tar -xzf latest.tar.gz
```

在一般帳號的空白練習目錄執行。curl 的 -f 回報 HTTP 錯誤、-L 跟隨重新導向、-O 沿用檔名。tar 的 -t 列內容、-x 解開、-z 處理 gzip、-f 指定檔名。先看到 wordpress/ 清單，再解開。

```bash
sudo ls -l /var/www/html
sudo cp -r wordpress /var/www/html/wp-lab
```

先確認這是 Apache 站台實際使用的 `DocumentRoot`，且目的地 wp-lab 尚未存在。若已存在，換新目錄，後續路徑和網址一併更換。cp -r 會連同所有子目錄一起複製。

```bash
sudo cp /var/www/html/wp-lab/wp-config-sample.php /var/www/html/wp-lab/wp-config.php
sudoedit /var/www/html/wp-lab/wp-config.php
```

先確認 wp-config.php 尚未存在。cp 從範本建立設定檔。sudoedit 開啟編輯器。把 `DB_NAME`、`DB_USER`、`DB_PASSWORD` 分別填入剛才驗收的資料庫、帳號和自行產生的密碼。`DB_HOST` 在本例填 localhost。安裝前依 WordPress 官方說明替換驗證金鑰與 salts，設定檔留在實驗 VM。

```bash
sudo restorecon -Rv /var/www/html/wp-lab
sudo php -l /var/www/html/wp-lab/wp-config.php
```

restorecon 依 SELinux 政策恢復預設檔案標籤。-R 遞迴處理目錄，-v 顯示變動。想先預覽，可加 -n；想看標籤，可用 ls -ldZ /var/www/html/wp-lab。php -l 只做語法檢查，預期看到 No syntax errors detected。

1. **先看 HTTP。** 在 RockyA 執行 curl -i http://localhost/wp-lab/，確認回應來自預期站台。安裝前轉向安裝頁屬預期情況。
2. **完成安裝。** 在授權的瀏覽器開啟該站台的 /wp-lab/，看到安裝畫面後，輸入實驗站名並建立專用管理帳號。
3. **驗收。** 開啟網站首頁，看到剛設定的站名，再登入 WordPress 後台。若顯示資料庫連線錯誤，先重跑 mariadb -u wp_lab_user -p wp_lab，比對設定檔的四個 DB 欄位，再查 PHP-FPM、Apache 日誌及對應 AVC。若回 404，先查站台與文件路徑。

**當日對話補充**　Windows 的 phpMyAdmin 經資料庫 SSH 隧道連到 RockyA。Windows 開啟 WordPress 走另一條 HTTP 隧道，WordPress 本身跑在 RockyA。本次未重測這兩條路徑的登入或 HTTP。

## 額外實作｜GitHub Actions Runner

**日誌已驗證**　15:40 的日誌顯示 site 任務 `Succeeded`。**待確認**　網站是否已更新。驗收時從測試用戶端請求目標頁，確認 HTTP 200 並讀到只出現在新版的內容。
