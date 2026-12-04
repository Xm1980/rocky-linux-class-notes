# 01 UNIX 詳細筆記（ELI5）

依朱克剛《UNIX》76 頁講義整理。〔頁碼〕對應課堂講義 `01 UNIX.pdf`（未隨此筆記公開）。每節先用白話建立概念，再給實際指令或操作方式。指令以課程使用的 **Rocky Linux** 為主。從 Windows PowerShell 用 SSH 登入之後，這些 Linux 指令要在遠端的提示符號下輸入。只想快速查指令時，也可看 [Linux 指令速查](Linux_指令速查.md)。

## 1. UNIX、Linux 和 Rocky Linux〔第 1–12 頁〕

**白話理解**　Linux 核心像引擎。Rocky Linux 和 Ubuntu 都用 Linux 核心，但把不同的工具、安裝方式和預設設定一起交給你，這整套成品就是「發行版」。

- **UNIX** 是歷史上發展出來的作業系統家族。講義第 2 頁的家族圖可用來辨認 BSD、商用 UNIX、macOS 相關分支等。Linux 是獨立發展、採用許多類 UNIX 設計的核心。
- **UNIX 的工具風格**是每個小工具做好一件事，再組合起來。例如用 `ls` 列出檔案，用 `grep` 挑出要看的行。開源軟體仍有著作權，使用和散布的條件要看授權。

| 項目 | Ubuntu | Rocky Linux |
|---|---|---|
| 生態系 | Debian 系 | 與 RHEL 相容 |
| 套件格式 | `.deb` | `.rpm` |
| 常用安裝指令 | `sudo apt install apache2` | `sudo dnf install httpd` |
| 常見預設安全機制 | AppArmor | SELinux |

講義建議安裝 Server 版後，以 `ssh 使用者名稱@主機IP` 登入。`sudo dnf install epel-release` 是啟用額外套件庫 EPEL 的做法，`sudo dnf upgrade` 會安裝更新。若有啟用 **Cockpit**，管理介面通常使用 `https://主機IP:9090`。能否連到它取決於服務是否啟用、監聽位置及防火牆規則。

- **終端機**是你看見的文字輸入介面，**Shell** 是解讀你輸入的指令的程式。到圖形桌面也可以開終端機。Linux 指令和路徑通常區分大小寫。
- **GNOME、KDE Plasma** 是桌面環境。**X11、Wayland** 處理圖形程式如何顯示，以及怎麼接收鍵盤和滑鼠輸入。
- `systemctl get-default` 看預設開機目標。`sudo systemctl set-default multi-user.target` 設定下次開機進多使用者文字環境，`graphical.target` 則使用圖形目標。`systemctl isolate` 會立即切換，可能停止原本的圖形工作階段或其他服務。
- `sync` 將待寫入的資料同步到儲存裝置。`sudo poweroff` 關機，`sudo reboot` 重開機。`sudo shutdown -h now`、`sudo shutdown -r now` 分別是講義的關機與重開機例子。
- 查手冊可用 `man ls`、`man shutdown`。一般可按空白鍵往下翻頁，按 `/` 搜尋，按 `q` 離開。

## 2. 目錄、檔案、管道與連結〔第 10、13–24 頁〕

**白話理解**　把 `/` 想成整棟大樓的入口。`pwd` 告訴你現在站在哪一間房間，`cd` 讓你換房間。`/etc/hosts` 從大門開始找，`./notes.txt` 則從你目前所在的房間找。

| 路徑 | 常見用途 |
|---|---|
| `/`、`/home`、`/root` | 整個目錄樹的根、一般使用者家目錄所在位置、root 帳號的家目錄 |
| `/etc`、`/var/log` | 系統設定檔、日誌檔 |
| `/bin`、`/usr/bin`、`/usr/local/bin` | 指令程式與本機自行安裝的指令。部分發行版的 `/bin` 會連到 `/usr/bin` |
| `/dev`、`/proc`、`/sys` | 裝置介面、核心和行程資訊、裝置與核心資訊 |
| `/boot`、`/tmp`、`/run`、`/mnt` | 開機檔案、暫存檔、開機後的執行狀態資料、常用的臨時掛載位置 |

| 操作 | 指令與效果 |
|---|---|
| 看路徑／清單 | `pwd` 看目前位置，`printf '%s\n' "$HOME"` 看自己的家目錄，`ls -la` 包含隱藏檔和詳細資料 |
| 換目錄 | `cd /etc` 用絕對路徑，`cd ..` 回上一層，`cd ~` 回家目錄。Bash 的 `pushd /etc` 會記住原位置，可用 `popd` 回去 |
| 建立／移除目錄 | `mkdir -p lab/logs` 一次建立多層，`rmdir lab/logs` 只移除空目錄。`rm -rf` 會遞迴刪除且不詢問，執行前要核對目標路徑 |
| 檔案 | `touch a.txt` 建立空檔或更新時間，`cp a.txt b.txt` 複製，`mv b.txt c.txt` 改名，`rm -i c.txt` 刪除前詢問 |
| 查看／過濾 | `cat a.txt` 顯示內容，`grep -n 'hello' a.txt` 顯示符合的行與行號，`ls -l \| more` 分頁顯示 |
| 找檔案或指令 | `find . -name '*.txt'` 從目前目錄向下找，`command -v curl` 看 Shell 會找到哪個指令。講義也介紹 `which curl` 和 `whereis curl`，後者可找程式、手冊等位置 |

**輸入輸出**　Shell 把程式的正常輸出和錯誤輸出分開，所以你可以指定不同去向。很適合用來做日誌或串接工具。

| 符號 | 例子 | 效果 |
|---|---|---|
| `>` | `echo hello > notes.txt` | 把標準輸出寫入檔案，已有檔案會覆寫 |
| `>>` | `echo world >> notes.txt` | 把標準輸出加在檔案末尾 |
| `<` | `wc -l < notes.txt` | 讓檔案內容成為程式的標準輸入 |
| `2>` | `ls missing-dir 2> errors.log` | 把錯誤訊息寫進檔案 |
| `\|` | `cat notes.txt \| grep hello` | 把左邊的標準輸出交給右邊當輸入 |

- **符號連結**像捷徑。`ln -s notes.txt shortcut` 儲存目標路徑，原檔案被移走後，捷徑可能失效。
- **硬連結**是同一份檔案的另一個名字。`ln notes.txt another-name` 建立第二個名稱，刪掉原名稱後仍能用第二個名稱讀內容。通常不能跨檔案系統建立硬連結。
- **具名管道**讓兩個行程透過一個路徑交換資料。先執行 `mkfifo demo.fifo`，在終端機 A 執行 `cat demo.fifo`，再在同一目錄的終端機 B 執行 `printf 'hello\n' > demo.fifo`。A 會先等寫入端，收到文字後印出來。
- **下載**可用 `wget URL`，或用 `curl -O URL` 依遠端名稱存檔。`curl -o 本機檔名 URL` 可以自己指定名稱。
- `printf 'hello\n' > "$(date +%Y%m%d_%H%M).txt"` 會用年月日、時分命名檔案。`$(...)` 會把裡面的指令輸出放到原本的位置。

## 3. vi／Vim 和 Windows 換行〔第 25–29 頁〕

**白話理解**　Vim 的 `i` 像切到打字鍵盤，`Esc` 像切回遙控器。在一般模式按 `dd` 會剪下一行，在插入模式按 `dd` 則會打出兩個字母。

1. 輸入 `vim notes.txt` 或 `vi notes.txt`，按 `i` 開始打字。
2. 按 `Esc` 回到一般模式。輸入半形 `:wq`，再按 Enter 儲存並離開。
3. 只想存檔可用 `:w`，另存可用 `:w 檔名`。`:q` 離開，`:q!` 會捨棄未儲存的變更。也可先用 `nano` 練習修改文字檔。

| 場景 | 講義中的按鍵 |
|---|---|
| 插入 | `i` 在游標前插入，`a` 在游標後插入，`o` 在下一行開新行 |
| 移動 | `h j k l` 左下上右，`0` 到行首，`^` 到第一個非空白字元，`$` 到行尾，`G` 到最後一行。Vim 用 `12gg` 跳到第 12 行，也可用 `12G` |
| 複製、剪下、貼上 | `yy` 複製整行，`dd` 剪下整行，`p` 貼上。前面加數字可處理多行，例如 `2dd` |
| 修改 | `x` 刪除字元，`rA` 把游標下的字元改成 `A`，`dw` 依單字移動範圍刪除，`D` 刪到行尾，`J` 合併下一行 |
| 搜尋、取代 | `/hello` 加 Enter 開始搜尋，`n` 到下一筆。`:%s/hello/hi/gc` 在整份檔案找 `hello`，逐筆確認是否替換成 `hi` |
| 其他 Vim 操作 | `u` 復原，`Ctrl+R` 重做，`.` 重複上一次修改，`>>`／`<<` 增減縮排，`v`／`V` 分別開始字元／整行選取 |

講義的 `~/.vimrc` 可以設定 `set tabstop=4`（Tab 顯示寬度）、`set expandtab`（插入 Tab 時用空格）、`set shiftwidth=4`（縮排幅度）、`set number`（行號）以及 `syntax on`（語法上色）。每項設定各放一行。

**CRLF 和 LF**　Windows 常用 `\r\n` 換行，Linux 腳本通常用 `\n`。若腳本第一行變成 `#!/bin/sh\r`，Linux 可能找不到這個解譯器，並出現 `bad interpreter`。正常開啟 CRLF 檔案時，Vim 通常會自動辨認。要轉成 LF，在 Vim 按 `Esc`，輸入 `:set fileformat=unix` 再 `:w`。講義的 `:e ++ff=unix` 是強制按 LF 重讀，讓多出的 `\r` 以 `^M` 顯示，適合觀察差異。

## 4. 權限、使用者和群組〔第 30–33 頁〕

**白話理解**　每個檔案有三張通行證，分別發給擁有者、所屬群組和其他人。每張可以允許讀、寫、執行中的幾種。

拿 `ls -l` 顯示的 `-rw-r--r--` 當例子。第一個 `-` 表示一般檔案，`d` 則表示目錄。後面每三個字元一組，依序是**擁有者、群組、其他人**。`r=4`、`w=2`、`x=1`，所以這組是 `644`，擁有者可讀寫，其餘兩組可讀。

- 對一般檔案，`r` 可讀、`w` 可寫、`x` 可執行。對目錄，`r` 可讀取名稱列表，`x` 可穿越或進入目錄。修改目錄內的項目通常需要目錄的 `w` 和 `x`。
- `chmod 644 notes.txt` 設定上述權限，`chmod u+x hello.sh` 替擁有者加上執行權限，`chmod o+x` 則替其他人加執行權限。`777` 會讓三組都能讀、寫、執行，一般檔案很少需要這麼多權限。
- `chown` 改擁有者，`chgrp` 改群組。`whoami` 看當前身分，`id` 可看帳號與群組。`/etc/passwd` 列帳號資料，`/etc/group` 列群組。`passwd` 能修改自己的密碼。
- `sudo 指令` 依系統授權，以較高權限或其他身分執行指定指令。`sudo -iu 帳號` 可開始該帳號的登入 Shell。能否使用 `sudo` 取決於群組與 sudoers 設定。

**講義練習**　在測試 VM 上可用 `sudo useradd -m -s /bin/bash sonia` 建立練習帳號，再以 `sudo passwd sonia` 設初始密碼。用 `chmod 644` 設一份練習檔，切換身分後驗證能否讀或寫。若檔案放在家目錄，還要確認練習帳號能穿越上層目錄。`userdel -r` 會一起刪家目錄，先查看裡面需要保留的檔案。

## 5. 系統管理和網路診斷〔第 34–38 頁〕

**白話理解**　遇到問題先從症狀選工具。磁碟快滿先查 `df`，服務連不上先看它有沒有在跑，再看 IP、路由和實際回覆。

| 想知道什麼 | 常用指令 |
|---|---|
| CPU、行程和負載 | `top`、`htop`、`uptime`。`htop` 可能需要另裝。`nice`／`renice` 調整行程的排程優先程度 |
| 記憶體與 swap | `free -h`。判斷 RAM 還有多少可用空間時，可以先看 `available` |
| 磁碟 | `df -h` 看各檔案系統剩餘容量，`df -i` 看 inode 數量，`du -sh /var/log` 看指定目錄占用多少空間 |
| 服務或日誌 | `systemctl status sshd` 看 SSH 服務，`systemctl --failed` 看失敗單元，`sudo journalctl -p err -b` 查本次開機的錯誤 |
| 更新或登入 | `dnf check-update` 查可用更新，`sudo dnf upgrade` 安裝，`who`／`w` 看目前登入，`last` 查歷史 |
| IP 或路由 | `ip addr` 看網卡位址，`ip -4 -c -br addr` 看彩色 IPv4 簡表，`ip route` 看路由，`traceroute 主機` 追蹤經過的路由設備 |
| 能否通訊 | `ping -c 4 8.8.8.8` 測 ICMP 回應，`ss -ltn` 查本機監聽的 TCP 埠，`curl -I http://127.0.0.1:8000/` 測本機 HTTP 回應 |

`/etc/hostname` 儲存本機的主機名稱。`/etc/hosts` 可建立本機使用的名稱對應，例如 `192.0.2.20 lab.test`。這和前面在 Windows 編輯 `hosts` 是同一個概念。

## 6. firewalld 和 HTTP 練習〔第 39–42 頁〕

**白話理解**　防火牆像檢查站。它可以分辨連線是**外面主動連進來**，還是**這台主機主動連出去**，兩個方向能有不同規則。

- Rocky 的課程環境使用 `firewalld`。**zone** 可把網卡或來源分組，**policy** 可描述不同 zone 或主機之間的流量。講義中的 `ANY → HOST` 是往主機的流量，`HOST → ANY` 是主機發出的流量。
- 第 40 頁的策略示範採預設阻擋，入站例外放行 SSH、Cockpit、DHCPv6 用戶端相關流量和 TCP `8000`。出站例外示範 TCP `80`、`443` 和需要的 DNS。這是課堂練習規則。若要讓機器正常續租、校時或做網路診斷，也要確認各項流量是否允許。
- 可先用 `sudo firewall-cmd --state`、`sudo firewall-cmd --get-active-zones` 和 `sudo firewall-cmd --list-all` 查看狀態。要查看特定 zone，可以把它代入 `sudo firewall-cmd --zone=public --list-all`。`runtime` 設定立即生效，`permanent` 設定用於重啟或重載後。
- 第 41 頁用 AI 讀取並協助設計規則，也示範給指定指令暫時的免密碼 `sudo`。理解規則時，先看實際設定與變更清單即可。從 SSH 修改入站規則前，確認 SSH 的放行方式和可用的 VM 主控台，避免把自己鎖在外面。講義也要求練習後移除臨時授權。[Red Hat firewalld 文件](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld)

**練習**　若 HTTP 服務在另一台電腦，Rocky 當用戶端，在 Rocky 執行 `curl -v --connect-timeout 5 http://192.0.2.20:8000/`，IP 換成實際伺服器的區網位址。伺服器應監聽該位址，並允許 TCP `8000` 連入。若限制 Rocky 的出站流量，也要允許這次出站連線。可先在伺服器用 `ss -ltn` 確認監聽，再從 Rocky 測試。

## 7. 行程、背景工作、服務與 SSH〔第 43–48 頁〕

**白話理解**　行程是「正在跑的程式」。你在終端機直接跑 `sleep`，通常是前景工作。`sshd` 則像一直值班的服務，在背景等別人登入。

| 操作 | 作用 |
|---|---|
| `Ctrl+Z` | 暫停目前的前景工作 |
| `bg` ／ `fg` | `bg` 讓暫停的工作在背景繼續，`fg` 把它帶回前景 |
| `sleep 60 &` ／ `jobs` | 在背景啟動工作／列出目前 Shell 的工作 |
| `ps` ／ `kill PID` | 查看行程／向指定行程送出訊號，預設為 `TERM` |
| `pkill 程式名` | 依名稱比對並發送訊號，可能同時影響多個行程 |

講義第 44 頁的工作控制指令需要修正。可用 `sleep 60` 練習，按 `Ctrl+Z` 後用 `jobs` 看暫停狀態，輸入 `bg` 讓它背景繼續，再用 `fg` 拉回前景，按 `Ctrl+C` 結束。[Bash 工作控制手冊](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html)

- **Daemon** 是長時間在背景工作的程式，例如 `sshd`、`httpd`。`systemctl list-units --type=service` 列出服務，`systemctl status sshd` 看狀態。`start`／`stop`／`restart` 改變當下的執行狀態，`enable` 則設定將來開機時是否自動啟動。
- 講義提到 `/etc/rc.local` 可做開機後的一次性動作，是否執行取決於系統是否啟用並支援相容機制。要讓背景程式開機啟動、當掉可重啟，可以用 systemd 服務並設定 `Restart=on-failure`。
- 停掉 `sshd` 後，有些系統上的既有連線仍會繼續，因為目前登入由另一個工作行程處理。實際行為取決於服務如何停止其行程。若要觀察，可先用 `systemctl cat sshd` 檢查服務單元，再在測試 VM 開第二個終端機驗證新連線。

**SSH 用戶端和伺服器是兩個角色。** `/etc/ssh/ssh_config` 設定你這台機器「連出去」的 SSH 用戶端。`/etc/ssh/sshd_config` 設定伺服器「接受連入」的方式。講義第 48 頁表格的 `Port`、`MaxAuthTries`、`PerSourcePenalties`、`PerSourcePenaltyExemptList` 都應從伺服器端確認。其用途依序是監聽埠、每條連線可嘗試的驗證次數、對來源暫時施加的限制，以及豁免這種限制的來源。後兩個選項依 OpenSSH 版本而定。`sudo sshd -T` 可看有效設定，`sudo sshd -t` 可在修改後檢查語法。[OpenSSH 伺服器設定手冊](https://man.openbsd.org/sshd_config.5)

## 8. 新硬碟、格式化與掛載〔第 49–53 頁〕

**白話理解**　把硬碟想成空櫃子。先切成幾格（**分割**），再決定每格如何擺放和尋找資料（**格式化**），最後把它接到一扇現有的門（**掛載點**）。掛載到 `/hd1` 後，進 `/hd1` 就能使用那個檔案系統。

1. **辨認新增的空白磁碟。** 用 `lsblk -f` 或 `sudo fdisk -l` 看容量、裝置名稱、檔案系統與既有掛載點。講義的 `/dev/nvme0n2` 是範例名稱。分割和格式化只用在已確認的練習磁碟上。
2. **分割。** 在 `fdisk` 裡，`p` 看分割表，`n` 新增分割區，`d` 刪除，`t` 改類型，`l` 列類型，`w` 寫入變更，`q` 放棄未寫入的變更。講義要求第一區 500 MiB，其餘分給第二區。
3. **決定檔案系統建在哪裡。** 如果直接使用一般分割區，可用 `mkfs.xfs` 建立 XFS，或用 `mkfs.ext4` 建立 ext4。若要練 **LVM**，則先以分割區建立 PV（實體卷），加入 VG（卷組），從 VG 切出 LV（邏輯卷），最後在 **LV** 上建立檔案系統。第 51 頁把分割區標成 LVM，再直接格式化分割區，混合了兩種流程。
4. **手動掛載。** 建立空目錄，例如 `sudo mkdir -p /hd1`。如果已確認 `/dev/nvme0n2p1` 是這次已格式化的練習分割區，可用 `sudo mount /dev/nvme0n2p1 /hd1`，再用 `findmnt /hd1` 確認。`sudo umount /hd1` 解除掛載。把新檔案系統掛到已有檔案的目錄時，該目錄原有內容會暫時被遮住。
5. **自動掛載。** `sudo blkid` 可查 UUID 和檔案系統類型。把實際值寫入 `/etc/fstab`，在 systemd 系統可用 `sudo systemctl daemon-reload` 重新讀取設定。用 `sudo findmnt --verify` 檢查，再於 `/hd1` 未掛載時以 `sudo mount /hd1` 測試這筆設定。

```fstab
UUID=替換成實際檔案系統UUID /hd1 xfs defaults 0 0
```

六欄依序是裝置識別、掛載點、檔案系統類型、掛載選項、`dump` 備份欄位、開機 `fsck` 順序。這裡的 `defaults` 表示使用預設掛載選項，第一個 `0` 不交給 `dump`，第二個 `0` 不列入開機的 `fsck` 檢查順序。範例用 **XFS**，若實際建立的是 ext4，第三欄需改成 `ext4`，檢查欄則按該檔案系統的需求設定。[Red Hat 檔案系統與掛載文件](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/htmlsingle/managing_file_systems/index)

## 9. Shell Script、環境變數與排程〔第 54–62 頁〕

**白話理解**　Shell Script 像把一串指令寫成食譜，Shell 負責照著做。cron 像鬧鐘，anacron 則會看看今天的工作是不是還沒做、到期時再補做。

```sh
#!/bin/sh
echo 'Hello, Linux!'
date
```

- `chmod u+x hello.sh` 後執行 `./hello.sh`，系統會依第一行 `#!/bin/sh` 選擇解譯器。`./` 是目前目錄。也可以用 `sh hello.sh` 直接請 `sh` 讀檔。
- Bash 的 `source hello.sh`（也可用 `. ./hello.sh`）會在**目前 Shell** 執行，檔案中的 `cd`、變數和 `export` 會影響這個終端機工作階段。適合重新載入自己寫的設定檔。
- `PATH` 是 Shell 搜尋指令的目錄清單。`export PATH="$HOME/bin:$PATH"` 把 `~/bin` 加進搜尋範圍。若希望之後開 Bash 也套用，可加入 `~/.bashrc`，再用 `source ~/.bashrc` 立即載入。`echo "$SHELL"` 通常顯示預設登入 Shell，現在正在執行的 Shell 可能不同。

### 每日系統檢查腳本〔第 58 頁〕

可先把下面存成 `~/bin/everydaycheck.sh`，第一次用個人目錄測試。執行 `mkdir -p ~/bin` 可先建立腳本的存放目錄。課堂要求的 `/var/log/everydaycheck` 需要事前建立，且執行腳本的帳號要有寫入權限。

```sh
#!/bin/sh
set -e
log_dir="${1:-$HOME/everydaycheck}"
mkdir -p "$log_dir"
log_file="$log_dir/$(date +%Y%m%d_%H%M).log"
{
    printf '%s\n' '=== 主機名稱 ==='
    hostname
    printf '\n%s\n' '=== CPU 負載 ==='
    uptime
    printf '\n%s\n' '=== 記憶體和 swap ==='
    free -h
    printf '\n%s\n' '=== 檔案系統用量 ==='
    df -h
} > "$log_file"
printf '已寫入 %s\n' "$log_file"
```

先執行 `sh "$HOME/bin/everydaycheck.sh"` 並檢查產生的日誌。要改用課堂路徑，可把 `/var/log/everydaycheck` 當第一個參數傳入。檔名精確到分鐘，同一分鐘重跑會覆寫同名日誌。`uptime` 的 load average 是系統負載，不是 CPU 使用百分比。

### cron 與 anacron〔第 59–62 頁〕

| 工具 | 用途 | 範例 |
|---|---|---|
| `crontab -e` | 編輯自己的排程。五欄依序是分、時、日、月、星期 | `0 7 * * * /bin/sh /home/sonia/bin/everydaycheck.sh` 每天早上 7 點執行。把路徑換成自己的帳號 |
| `/etc/crontab` 或 `/etc/cron.d/` | 系統排程，時間欄位後還有執行帳號 | `0 8,16 * * * sonia /bin/echo hello` 每天 08:00、16:00 各執行一次 |
| `/etc/anacrontab` | 設定每隔幾天執行，錯過時在下一次符合條件的檢查補做 | `1 5 cron.daily nice run-parts /etc/cron.daily` 間隔一日，基本延遲 5 分鐘，識別名稱是 `cron.daily` |

Rocky 使用 `crond` 提供 cron 排程，可用 `systemctl status crond` 看狀態，用 `crontab -l` 看個人排程。排程環境和互動終端機可能不同，指令或腳本路徑用絕對路徑較容易排查。[Rocky Linux cron 文件](https://docs.rockylinux.org/guides/automation/cronie/)

第 61–62 頁的圖示是 `crond` 定時觸發 anacron，anacron 比對上次執行日期，再依 `START_HOURS_RANGE` 和 `RANDOM_DELAY` 決定何時跑到期工作。按講義設定，若到期工作在 09:01 被觸發，基本等候 5 分鐘，再加最多 45 分鐘，約 09:06–09:51 執行。假如 `cron.daily` 今天已跑過，這時才放入的新腳本通常要等下一次符合日期條件的 `cron.daily` 一起跑。[Rocky Linux anacron 文件](https://docs.rockylinux.org/guides/automation/anacron/)

## 10. 正規表示式與只印 IPv4〔第 63–66 頁〕

**白話理解**　正規表示式（Regex）是在描述「你找的文字長什麼樣」。例如「這整行從頭到尾都是數字」就可以寫成 `^[0-9]+$`。

| 符號 | 例子 | 解讀 |
|---|---|---|
| `.`、`\.` | `a.c`、`a\.c` | 任意一個字元、字面上的句點 |
| `^`、`$` | `^Hello`、`end$` | 從行首比對、在行尾結束 |
| `*`、`+`、`?` | `ab*`、`ab+`、`colou?r` | 前項出現 0 次以上、1 次以上、0 或 1 次 |
| `{n}`、`{n,}`、`{n,m}` | `[0-9]{3}`、`a{2,}`、`a{2,4}` | 恰好 n 次、至少 n 次、n 到 m 次 |
| `[abc]`、`[^abc]`、`[a-z]` | `[aeiou]`、`[^0-9]`、`[a-z]` | 從集合挑一個、排除集合、在指定範圍挑一個 |
| `()`、`\|` | `(ab)+`、`cat\|dog` | 將文字分組、二選一 |

```sh
printf '%s\n' 123 abc 456 A12 789 hello | grep -E '^[0-9]+$'
```

這會印出 `123`、`456`、`789` 三行。講義用了 `grep -oP`，上例用 `-E` 的延伸正規表示式就能處理。`-o` 表示只印相符的部分，`-P` 使用 Perl 相容語法。

**只顯示 IPv4 的練習**　`ip` 已經負責解析合法位址，腳本只需要取出位址欄位並移除最後的 `/前綴長度`。

```sh
#!/bin/sh
ip -4 -o addr show scope global | awk '{ sub(/\/[0-9]+$/, "", $4); print $4 }'
```

`scope global` 會略過 `127.0.0.1` 等僅限本機的位址。這裡的 `global` 是 Linux 的位址範圍分類，不是「可從網際網路連到」的意思，因此也可能列出私有網段的位址。有多張網卡或多個位址時，可能印出多行。存成 `my-ip` 並加執行權限後，可放到 `~/bin` 供自己使用，或按講義裝到 `/usr/local/bin` 供這台主機上的使用者呼叫。

## 11. 打包、壓縮和備份〔第 67–69 頁〕

**白話理解**　`tar` 像把很多檔案裝進一個箱子。`gzip` 像把箱子縮小。`.tar.gz` 或 `.tgz` 表示兩個步驟都做了。`zip` 和 `unzip` 則處理 ZIP 格式。

| 指令 | 用途 |
|---|---|
| `tar -czf backup.tgz folder_name` | 將指定目錄打包並用 gzip 壓縮。`c` 建立，`z` 用 gzip，`f` 指定檔名 |
| `tar -tzf backup.tgz` | 列出備份檔裡有哪些項目 |
| `tar -xzf backup.tgz` | 解壓並解包到目前目錄。`x` 是解包，加入 `v` 可印出處理的檔名 |

講義讓你把家目錄備份到另一台電腦，並用 `yyyyMM` 命名。可以先在家目錄外建立備份檔，避免把正在產生的備份一起包進去。下列指令會把家目錄打包到 `/tmp` 的新目錄，再列出檔案清單。確定備份來源和目的地主機後，可把該檔傳到另一台有權限的主機。

```sh
backup_dir=$(mktemp -d /tmp/home-backup.XXXXXX) &&
backup_file="$backup_dir/$(date +%Y%m).tgz" &&
tar -czf "$backup_file" -C "$HOME" . &&
tar -tzf "$backup_file"
```

例如，可用 `scp "$backup_file" 帳號@備份主機:目的目錄/` 傳輸。日後可先在空目錄試解包，再確認重要檔案能正常讀回。

## 12. 自由軟體、開源授權與 GNU〔第 70–74 頁〕

**白話理解**　軟體授權像借用別人作品時附的使用條件。免費是在說價格，自由軟體是在說你能不能使用、研究、修改和分享。

| 名稱 | 怎麼理解 |
|---|---|
| Freeware（免費軟體） | 使用價格可能為零，修改和重新散布仍依授權 |
| Shareware（共享軟體） | 常可先試用，之後可能付費繼續使用或解鎖功能 |
| Free Software（自由軟體） | 保障使用、研究、修改及散布的自由，可以商業使用或收費 |
| MIT／BSD／Apache 2.0 | 寬鬆型授權，散布時仍需遵守聲明等要求。BSD 3-Clause 有背書限制，Apache 2.0 有明文專利授權條款 |
| GPL／LGPL／MPL 2.0 | 都有 Copyleft 條款，但範圍不同。GPL 涉及受其涵蓋的作品，LGPL 常見於函式庫，MPL 主要以受涵蓋的原始碼檔案為範圍 |

第 73 頁提醒你，對外提供軟體之前要確認義務。**GPL 的義務取決於交付方式、授權版本，以及哪些程式碼屬於受條款涵蓋的作品。** 散布受涵蓋的二進位檔時，通常需要依授權條款向相應的收件人提供對應原始碼或其取得方式。在伺服器上執行與向客戶交付程式副本是兩種情境。AGPL 對透過網路與其修改版互動的使用者另有原始碼提供條款。[GNU GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html) · [AGPLv3 條文](https://www.gnu.org/licenses/agpl-3.0.html)

**GNU** 專案開發了 `bash`、`gcc`、`gzip`、`tar` 和 GNU Coreutils，例如這堂課用到的 `ls`、`cp`、`df`、`cat`。許多 Linux 發行版把 Linux 核心和這些工具一起提供給使用者。

## 13. 從原始碼編譯 GNU Hello〔第 75–76 頁〕

**白話理解**　原始碼像食譜，編譯是照食譜做出成品，安裝則是把成品放到你日後找得到的位置。

先從 GNU 官方下載 Hello 的原始碼發行包，解開後進入該目錄，閱讀隨附的 `README`／`INSTALL`。若 VM 尚無 C 編譯器和 `make`，可安裝所需工具。以下把程式裝到自己的 `~/.local`，適合練習：

```sh
./configure --prefix="$HOME/.local"
make
make check
make install
"$HOME/.local/bin/hello"
```

`configure` 檢查環境並產生 `Makefile`。`make` 根據規則編譯，`make check` 執行測試，`make install` 複製成品。講義的 `LANGUAGE=zh_TW hello` 示範選擇翻譯語言，顯示結果取決於可用的翻譯、locale 和環境設定。練完若要移除，可在同一個建置目錄依原始碼套件文件執行 `make uninstall`。[GNU Hello 專案](https://www.gnu.org/software/hello/)

## 自我檢查

1. **`pwd` 和 `$HOME` 有什麼不同？** `pwd` 是現在的位置，`$HOME` 是帳號的家目錄。
2. **為什麼 `Ctrl+Z` 之後程式不再輸出？** 因為行程被暫停。要讓它繼續，用 `bg` 或 `fg`。
3. **有 IP，也 ping 得通，為什麼 HTTP `8000` 仍可能連不上？** ping 用 ICMP。還要檢查 HTTP 程式是否監聽 TCP `8000`、監聽哪個 IP，以及防火牆是否允許。
4. **備份每天 07:00 一定要執行，該用什麼？** 開機的機器可用 cron 指定時間。若重點是電腦關機錯過後也要補跑，可考慮 anacron。
5. **`/dev/nvme0n2p1`、`xfs`、`/hd1` 各是什麼？** 依序是分割區裝置、檔案系統類型、你在目錄樹中使用它的位置。
