# Rocky Linux｜11/26～12/2｜指令入門與例行巡檢

在自己的實驗 VM 練習。一般帳號可完成大部分查詢。本篇時間以台灣時間為準。

## 套件與檔案權限

**學習目的**　查套件、辨認檔案的擁有者與權限。回看《01 Linux.pdf》7–8、13–20、25–35 頁。

### rpm -q｜查本機裝好的套件

```bash
rpm -q epel-release htop
```

`-q` 是查詢，後面可以放多個套件名稱。看到版本表示本機有安裝。要查安裝交易時間，用 DNF 歷史。

### systemctl get-default｜查看開機目標

```bash
systemctl get-default
```

想知道 VM 預設進文字模式或圖形模式時，用 `get-default` 看目標名稱。查目前某個服務則用 `is-active`。

### cd "$HOME"｜進家目錄並確認位置

```bash
cd "$HOME"
pwd
```

`cd` 切換目錄，`$HOME` 指自己的家目錄。`pwd` 印出完整路徑。

### mktemp -d｜建立獨立練習目錄

```bash
mktemp -d "$HOME/rocky-perm.XXXXXX"
```

先單跑 `mktemp -d "$HOME/rocky-perm.XXXXXX"`，看它印出的路徑。 `-d` 建目錄，`XXXXXX` 會換成隨機字元。接著用 `lab="實際印出的路徑"` 存下來。

**選做｜合成一行。** 格式是 `變數名=$(指令 參數)`。Shell 先執行括號裡的指令，再把輸出存進 `lab`。`=` 左右不加空格。本例的一行寫法是 `lab=$(mktemp -d "$HOME/rocky-perm.XXXXXX")`。之後用 `"$lab"` 取出路徑，引號會把含空格的路徑保留成一個參數。兩種寫法擇一。

### printf '%s\n'｜建立練習檔

```bash
printf '%s\n' 'Rocky practice' > "$lab/demo.txt"
```

`printf` 按格式印出文字，`%s` 放字串，`\n` 換行。`>` 把輸出寫入檔案，現有同名檔會被覆寫，所以使用剛建立的練習目錄。

### ls -l｜改權限後用同一條指令重查

```bash
ls -l "$lab/demo.txt"
chmod u=rw,go=r "$lab/demo.txt"
ls -l "$lab/demo.txt"
```

`ls -l` 顯示權限與擁有者。`chmod` 的 `u`、`g`、`o` 分別是擁有者、群組和其他人。`u=rw,go=r` 讓擁有者讀寫，其餘只讀。最後應看到 `-rw-r--r--`。日常可寫 `chmod 644 "$lab/demo.txt"`，效果相同。三位數依序是擁有者、群組、其他人。`r=4`、`w=2`、`x=1`，每一位把要給的權限相加。`755` 是 `rwxr-xr-x`，常用於執行檔和允許其他人進入的目錄。只想增加擁有者的執行權、保留其餘權限，用 `chmod u+x 檔名`。共享目錄另外用 `ls -ld` 看目錄本身，用 `getfacl` 看額外的 ACL。

**當日紀錄**　11/26 的 DNF 交易記錄有 EPEL、升級和 htop 成功。帳號與 ACL 最終狀態待確認。

## 網路、SSH 與防火牆

**學習目的**　在更動設定前，先找介面、路由與服務狀態。回看 38–48 頁。

### ip -br｜查 IPv4 與下一跳

```bash
ip a
ip route
```

`ip a` 是 `ip addr` 的短寫。找實際網卡下的 `inet` 看 IPv4；`inet6` 是 IPv6。若預設沒有上色，用 `ip -c a`。**選做：** `ip -br -4 addr` 快覽各網卡的 IPv4。`route` 查路由表，找 `default` 的下一跳和介面。

### systemctl is-active｜查兩個服務現況

```bash
systemctl is-active sshd firewalld
```

依服務名稱順序印出狀態。`active` 表示正在運作。若要找啟動錯誤，改用 `systemctl status 服務名`。

### sshd -t｜檢查 SSH 設定

```bash
sudo sshd -t
sudo sshd -T
```

小寫 `-t` 測試設定和金鑰，大寫 `-T` 會額外顯示有效設定。要驗收某個帳號，從授權的用戶端實際登入。

**紀錄**　11/27 有 Codex 防火牆操作回傳成功。12/1 有 Codex 的 SSH 設定與服務查驗。遠端登入結果待確認。

**AI 輔助｜firewalld 基本規則**

> 我在 Rocky Linux 實驗 VM 測試。請先給唯讀指令查服務監聽、firewalld zone、介面和已放行項目。先向我確認來源 IP／網段、目的服務及埠，再示範只對指定來源的最小暫時放行。請解釋每個參數、預期結果、永久規則的差異、驗證和撤回方式。


## 磁碟與掛載

**學習目的**　認出磁碟、檔案系統、掛載點與剩餘容量。回看 49–53 頁。

### lsblk -f｜看磁碟與分割區

```bash
lsblk -f
```

`-f` 會列出檔案系統資訊。查 UUID 也可用 `blkid`，想看裝置階層則先用 `lsblk`。

### findmnt -T｜找到目錄所在的掛載點

```bash
findmnt -T /home -o TARGET,FSTYPE
```

`-T` 按路徑查。`-o` 選輸出欄位。`TARGET` 是掛載點，`FSTYPE` 是類型。

### df -h｜查該檔案系統用了多少容量

```bash
df -h /home
```

`-h` 用易讀單位顯示。想看某個資料夾的磁碟使用量，改用 `du -sh 目錄`。

**查驗結果**　盤點時看到 `/home` 是獨立 XFS 掛載，12/2 有 Codex 掛載查詢紀錄。12/1 到 12/2 的完整遷移順序待確認。

### 教學補充｜新增一顆空白 VM 資料碟

**學習目的**　把新硬碟分成一個 GPT 分割區，格式化為 XFS，掛到 `/data`，並驗證開機自動掛載。以下把整顆新碟寫成 `/dev/sdb`、分割區寫成 `/dev/sdb1`，請換成自己的裝置。NVMe 的分割區可能叫 `/dev/nvme1n1p1`。

#### 1. lsblk｜先認出新硬碟

```bash
lsblk
```

用 `SIZE` 對照 VM 新增的容量，從樹狀清單找 `TYPE` 為 `disk` 的新裝置。包含 `/`、`/boot` 或 swap 的磁碟保留。若容量相同，先比對加碟前後的清單。**確認是可清空的新碟後才進行下一步。**

#### 2. parted｜建立 GPT 與資料分割區

```bash
sudo parted /dev/sdb
```

進入 `(parted)` 介面後先打 `print`，核對裝置和原有分割區。只在確定可清空時，逐條輸入：

```text
mklabel gpt
mkpart data xfs 1MiB 100%
print
quit
```

- `mklabel gpt` 改寫整顆磁碟的分割表，原有分割區會受影響。
- `mkpart data xfs 1MiB 100%` 建立名為 `data` 的分割區，從 1 MiB 延伸到磁碟末端。這裡的 `xfs` 是用途提示，下一步才建立檔案系統。
- `print` 核對分割區編號和大小，`quit` 回到 Bash。跑 `lsblk` 應看到 `sdb1`。若裝置節點還沒出現，先用 `sudo udevadm settle` 等裝置事件處理完再查。

#### 3. mkfs.xfs｜格式化分割區並查 UUID

```bash
sudo mkfs.xfs /dev/sdb1
lsblk -f
```

`mkfs.xfs` 在**分割區**建立 XFS。若提示已有檔案系統，先停下來確認資料。用 `lsblk -f` 確認 `FSTYPE` 是 `xfs`，抄下同列的 `UUID`。要單查該分割區，也可用 `sudo blkid /dev/sdb1`。

#### 4. mount｜手動掛載並驗收

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
findmnt -M /data
df -h /data
```

`mkdir -p` 準備掛載目錄。選用空目錄，掛載期間會遮住目錄原有的內容。`mount 裝置 掛載點` 把分割區接到目錄。`findmnt -M` 精確查這個掛載點，應看到預期裝置和 XFS。`df -h` 用易讀單位顯示容量。

#### 5. /etc/fstab｜設定開機掛載

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
sudoedit /etc/fstab
```

`cp -a` 保留檔案屬性。若備份檔名已使用，先另取名稱。`sudoedit` 用編輯器修改設定。新增一行，換成第 3 步取得的檔案系統 UUID：

```fstab
UUID=你的UUID  /data  xfs  defaults  0  0
```

六欄依序是裝置識別碼、掛載點、檔案系統、掛載選項、dump 備份欄和開機檢查順序。UUID 可在裝置名稱變動時識別同一個檔案系統。`defaults` 包含開機掛載。若講義指定 ext4，第 3 步改用 `mkfs.ext4`，此行改成 `ext4 defaults 0 2`。

#### 6. findmnt --verify｜重開前先測 fstab

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
```

`daemon-reload` 讓 systemd 重新載入掛載設定。`findmnt --verify` 檢查 `fstab`，有錯先修。確認你和其他程式已離開 `/data`，再逐條測試：

```bash
sudo umount /data
sudo mount /data
findmnt -M /data
```

`umount` 卸載剛才手動掛上的資料碟。只給 `mount` 掛載點時，系統會依 `fstab` 找 UUID 和選項。看到來源和類型正確就可以重開 VM。開機後再跑 `findmnt -M /data`，確認自動掛載成功。

[Red Hat：分割、格式化與持續掛載](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/htmlsingle/managing_file_systems/index)

## 巡檢與排程

**學習目的**　先在終端做出巡檢輸出，再看 cron 怎麼叫用。回看 54–64 頁。

### date -Is｜逐項查看巡檢資料

```bash
date -Is
uptime
free -h
df -h "$HOME"
```

`date -Is` 印含時間與時區的日期，`uptime` 看開機多久與負載，`free -h` 看記憶體，`df -h` 查家目錄所在檔案系統容量。需要保留結果時把這組指令用大括號括起來，再用 `>` 寫到自己的新日誌檔。

### mkdir、date、less｜做一份可讀回的巡檢日誌

先用 `mkdir -p "$HOME/rocky-review-logs"` 建目錄。`-p` 讓目錄已存在時也能繼續。初學時可先用文字當檔名，例如 `log="$HOME/rocky-review-logs/第一次巡檢.log"`，重做時換新檔名。

**選做｜用當下時間命名。** 先單跑 `date +%Y%m%d_%H%M%S` 看輸出，依序是年月日、時分秒。再用 `$(指令)` 取回輸出，放進檔名。要用這種方式時，先執行 `log="$HOME/rocky-review-logs/$(date +%Y%m%d_%H%M%S).log"`。兩種命名選一種，再執行下面的巡檢。

```bash
{
  date -Is
  uptime
  free -h
  df -h "$HOME"
} > "$log"
less "$log"
```

大括號把四條查詢合成一組，`>` 把整組輸出寫進同一個檔案。請確認檔名還沒使用，因為 `>` 會覆寫同名檔。`less` 用來讀回結果，按 `q` 離開。

**過關**　日誌裡看得到日期、開機時間與負載、記憶體、磁碟容量。接著再查排程。

### crontab -l｜查看目前帳號的排程

```bash
crontab -l
```

`-l` 列出，`-e` 開編輯器。系統排程另看 `/etc/crontab`，其中多一欄執行帳號。cron 按設定時段執行，anacron 適合補跑錯過的定期工作。

**查驗結果**　12/2 有巡檢產物及同時段 cron 呼叫紀錄。anacron 補跑結果待確認。

## 文字篩選與備份

**學習目的**　用假資料驗正規表示式，再比較備份還原的內容。回看 66–72 頁。

### printf '%s\n'｜挑出整行都是數字的項目

```bash
printf '%s\n' 123 abc 456 A12 789 | grep -E '^[0-9]+$'
```

先單跑 `printf` 看原始資料。**選做：** `指令 A | 指令 B` 把 A 的標準輸出交給 B，這裡用 `grep` 從資料挑出符合條件的行。`-E` 使用延伸正規表示式。`^`、`$` 限定行首行尾，`+` 代表至少一個。預期輸出 `123`、`456`、`789`。篩選 IP 前可先用 `ip a` 看實際介面與前綴。

### lab=$(mktemp -d｜打包、查看、解開並比對

```bash
lab=$(mktemp -d "$HOME/rocky-tar.XXXXXX")
mkdir -p "$lab/source" "$lab/restored"
printf '%s\n' 'backup test' > "$lab/source/demo.txt"
tar -czf "$lab/demo.tgz" -C "$lab" source
tar -tzf "$lab/demo.tgz"
tar -xzf "$lab/demo.tgz" -C "$lab/restored"
cmp "$lab/source/demo.txt" "$lab/restored/source/demo.txt"
```

第一行的 `$(...)` 沿用權限練習的寫法。也可以先跑 `mktemp -d "$HOME/rocky-tar.XXXXXX"`，再用 `lab="實際印出的路徑"`。`mkdir -p` 準備目錄。`tar` 的 `-c` 建立、`-t` 列出、`-x` 解開、`-z` 用 gzip、`-f` 指定封存檔，`-C` 切換打包或解開的位置。`cmp` 逐位元組比對，兩份相同時安靜結束。

**查驗結果**　12/2 有封存檔及目錄。逐檔一致是上面練習的驗收。11/30 為自習。

[原始課堂筆記](https://github.com/Xm1980/rocky-linux-class-notes/blob/main/2026-11-26-to-12-02-rocky-course-reconstruction.md)
