# Linux 指令速查

這份筆記適合在 Linux 終端機練習，也適用於從 PowerShell 用 SSH 登入 Linux VM 後的遠端終端機。

## 1. 找位置、管理檔案

| 指令 | 用途 |
|---|---|
| `pwd` | 顯示目前目錄的完整路徑。 |
| `ls -la` | 列出檔案、隱藏檔和權限等詳細資訊。 |
| `cd 資料夾` | 進入指定目錄。`cd ..` 回上一層，`cd ~` 回家目錄。 |
| `mkdir practice` | 建立 `practice` 資料夾。 |
| `touch notes.txt` | 如果檔案不存在，就建立空檔。 |
| `cp notes.txt copy.txt` | 複製檔案。 |
| `mv copy.txt backup.txt` | 重新命名檔案，也可以用來移動檔案。 |
| `rm -i backup.txt` | 刪除檔案，並在刪除前詢問。 |

以 `/` 開頭的是**絕對路徑**，例如 `/etc/hosts`。`./notes.txt` 是**相對路徑**，指目前目錄裡的 `notes.txt`。

## 2. 查看、搜尋和編輯文字

| 指令 | 用途 |
|---|---|
| `cat notes.txt` | 把整個檔案印到終端機。 |
| `less notes.txt` | 分頁查看長檔案，按 `q` 離開。 |
| `head -n 5 notes.txt` | 看前 5 行。`tail -n 5 notes.txt` 看最後 5 行。 |
| `grep -n 'hello' notes.txt` | 找出含有 `hello` 的行，並顯示行號。 |
| `find . -name '*.txt'` | 從目前目錄往下找名稱以 `.txt` 結尾的項目。 |
| `vim notes.txt` | 按 `i` 輸入文字，按 `Esc` 後輸入 `:wq` 並按 Enter 儲存離開。`vi` 的基本操作相同。 |
| `pico notes.txt` 或 `nano notes.txt` | 開檔後直接輸入，按 `Ctrl+O` 再按 Enter 儲存，按 `Ctrl+X` 離開。 |

## 3. 查看系統和網路

| 指令 | 用途 |
|---|---|
| `whoami` | 顯示目前的使用者。 |
| `df -h` | 查看檔案系統的已用和可用空間。 |
| `top` | 即時看執行中的程序和資源使用狀況，按 `q` 離開。 |
| `ip addr` | 查看 Linux 網路介面及 IP 位址。 |
| `ip route` | 查看 IPv4 路由表，通常可從 `default` 那行找到預設閘道。 |
| `ss -ltn` | 列出正在監聽的 TCP 連接埠，例如 `127.0.0.1:8000`。 |
| `ping -c 4 8.8.8.8` | 送出 4 次 ICMP Echo Request，觀察是否收到回覆。 |
| `curl -I http://127.0.0.1:8000/` | 如果本機已啟動 HTTP 伺服器，就查看它的 HTTP 回應標頭。 |
| `man ls` | 開啟 `ls` 的手冊，按 `q` 離開。 |

## 4. 動手練習

在一個新建的暫存目錄內建立檔案、搜尋文字，再複製一份。

```bash
practice_dir=$(mktemp -d "${TMPDIR:-/tmp}/linux-practice.XXXXXX") && cd "$practice_dir"
pwd
printf 'hello Linux\n' > notes.txt
cat notes.txt
grep -n 'Linux' notes.txt
cp notes.txt backup.txt
ls -l
```

`>` 會把輸出寫入檔案，檔案已存在時會覆寫。`>>` 會追加在檔案末尾。`|` 則把左邊指令的輸出交給右邊，例如 `ls -la | less` 可以分頁查看檔案清單。

1. echo
2. history
3. ls (u) dir(w)
4.  >>  改變標準輸出 到某個位置
