# Linux 常用指令

在 Rocky Linux 終端機或 SSH 連線中使用。指令和檔名區分大小寫，路徑有空格時用引號括起來，例如 `cd "我的資料夾"`。

## 資料夾與檔案

| 指令 | 用途 |
| --- | --- |
| `pwd` | 顯示目前所在的路徑。 |
| `ls -lah` | 列出檔案、隱藏檔、權限與易讀的檔案大小。 |
| `cd ~/my-project` | 進入家目錄下的 `my-project`。 |
| `cd ..` | 回上一層目錄。 `cd ~` 回家目錄。 |
| `mkdir my-project` | 在目前目錄建立資料夾。 |
| `mkdir -p ~/my-project/docs` | 建立多層目錄，並補建缺少的上層目錄。 |
| `touch notes.txt` | 建立空檔。若檔案已存在，則更新時間戳記。 |
| `cp -i notes.txt copy.txt` | 複製檔案，覆寫前先詢問。複製整個目錄可用 `cp -ri`。 |
| `mv -i copy.txt backup.txt` | 重新命名或移動檔案，覆寫前先詢問。 |
| `rm -i backup.txt` | 詢問後刪除檔案。 `rmdir docs` 可刪除空目錄。 |

`/etc/hosts` 從根目錄 `/` 開始，是絕對路徑。`./notes.txt` 指目前目錄中的檔案，是相對路徑。

## 查看、搜尋與編輯

| 指令 | 用途 |
| --- | --- |
| `cat notes.txt` | 顯示短檔案的全部內容。 |
| `less notes.txt` | 分頁查看檔案，按 `q` 離開。 |
| `head -n 5 notes.txt` | 查看前 5 行。 `tail -n 5 notes.txt` 查看最後 5 行。 |
| `grep -n 'Linux' notes.txt` | 找出含有 `Linux` 的行，並顯示行號。 |
| `find . -type f -name '*.txt'` | 從目前目錄往下搜尋 `.txt` 檔案。 |
| `vi notes.txt` | 按 `i` 開始輸入，按 `Esc` 後輸入 `:wq` 並按 Enter 儲存離開。 |
| `man ls` | 查閱 `ls` 的手冊，按 `q` 離開。 |
| `history` | 查看輸入過的指令。 |

`>` 將輸出寫入檔案，檔案已存在時會覆寫。`>>` 把輸出加到檔案末尾。`|` 將左邊指令的輸出交給右邊，例如 `ls -lah | less`。

## 系統、網路與 Rocky Linux 套件

| 指令 | 用途 |
| --- | --- |
| `whoami` | 顯示目前使用者。 |
| `cat /etc/os-release` | 查看發行版名稱和版本。 |
| `df -h` | 查看各檔案系統的磁碟用量。 `du -sh .` 查看目前目錄的用量。 |
| `free -h` | 查看記憶體與交換空間用量。 |
| `top` | 即時查看程序及資源用量，按 `q` 離開。 |
| `ip -br addr` | 簡要列出網路介面及 IP 位址。 |
| `ip route` | 查看 IPv4 路由，`default` 那行通常會顯示預設閘道。 |
| `ss -ltn` | 列出正在監聽的 TCP 連接埠。 |
| `ping -c 4 example.com` | 傳送 4 次測試封包，觀察是否收到回覆。 |
| `dnf search tree` | 搜尋與 `tree` 相關的套件。 |
| `sudo dnf install tree` | 以管理員權限安裝 `tree`，可用它查看目錄結構。 |
| `systemctl status sshd` | 查看 SSH 服務狀態。 |
| `journalctl -u sshd -n 20` | 查看 SSH 服務最近 20 筆可讀取的日誌。 |

## 動手練習

在新的暫存目錄中建立資料夾、寫入文字、搜尋內容，再複製檔案。

```bash
practice_dir=$(mktemp -d) && cd "$practice_dir" && {
  mkdir -p my-project/docs
  cd my-project
  pwd
  echo 'Hello, Linux!' > docs/notes.txt
  grep -n 'Linux' docs/notes.txt
  cp docs/notes.txt docs/backup.txt
  ls -lah docs
}
```

如果已安裝 Codex CLI，可以在練習目錄中執行 `codex`，請它解釋 `docs` 裡的檔案。
