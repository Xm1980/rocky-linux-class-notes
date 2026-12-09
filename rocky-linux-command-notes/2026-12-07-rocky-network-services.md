# Rocky Linux｜12/7｜DHCP、DNS、Squid 與 Avahi

RockyA 提供服務，RockyB 用來測試。範例位址屬於文件網段，請換成自己的實驗 VM 位址。

## 虛擬網段與 DHCP

**學習目的**　讓 RockyB 接對 VMware 網段，取得位址並找出配發者。

### VMware｜先把兩端接到同一個練習網段

| 操作位置 | 本節怎麼接 |
| --- | --- |
| VMware | 第一輪用 NAT 網段，保留 NAT 網關，讓 RockyA 的獨立 dnsmasq 負責發 IP。第二輪另建隔離虛擬網段。 |
| RockyA | 保留原本的上游網卡與預設路由，把第二張網卡接到隔離網段，用 NetworkManager 共享模式提供該段服務。 |
| RockyB | 把測試網卡接到 RockyA 第二張網卡所在的隔離網段，設定為 DHCP 自動取址。 |

**當日排錯**　RockyB 起初留在 NAT 網段，請求到了 RockyA 的上游網卡。改接隔離網段後，再用 `ip a` 查位址，並在 RockyA 日誌找對應介面的 DHCPACK。這兩項一起核對才算確認接線與配址。

### ip a｜在兩台 VM 核對位址和路由

```bash
ip a
ip -4 route
```

`ip a` 是 `ip addr` 的短寫。找實際網卡下的 `inet` 看 IPv4；`inet6` 是 IPv6。若預設沒有上色，用 `ip -c a`。**選做：** `ip -br -4 addr` 快覽各網卡的 IPv4。先在 VMware 確認兩端接上同一實驗網段，再用 `addr` 找實際網卡、`route` 找預設路由。

### systemctl is-active｜在 RockyA 找 DHCP 程序

```bash
systemctl is-active dnsmasq
sudo ss -lunp
```

`is-active` 查獨立服務。`ss` 的 `-l` 查監聽、`-u` 查 UDP、`-n` 用數字、`-p` 查程序，在本機位址欄找 UDP 67。**選做：** `sudo ss -lunp | grep ':67 '`。`|` 把 `ss` 的輸出交給 `grep`，只留下包含 `:67 ` 的行。NetworkManager 的共享模式可能另外啟動自己的 dnsmasq，兩條要一起看。

### journalctl -b｜看當次開機的配發日誌

```bash
sudo journalctl -b --no-pager | grep -E 'DHCP(DISCOVER|OFFER|REQUEST|ACK)'
```

先用 `sudo journalctl -b --no-pager` 看日誌。**選做：** 日誌太多時，用上面這行交給 `grep` 篩選。`-b` 限當次開機，`--no-pager` 直接印出。`grep -E` 篩選探索、提供、請求和確認四類事件。驗最新租約時，找對應介面與用戶端的 ACK。

### nmcli -f｜在 RockyB 查租約與 DNS

```bash
nmcli -f GENERAL.DEVICE,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,DHCP4 device show
```

`-f` 指定要看的欄位。比對網卡、位址、網關、DNS 及 DHCP 選項中的 `dhcp_server_identifier`。

**當日實測**　RockyB 改接實驗網段後，兩端比對到兩次租約事件。第一輪由獨立 dnsmasq 配發，`port=0` 關閉其 DNS 功能。第二輪用 NetworkManager 的 `ipv4.method=shared`。

## 內網 DNS

**學習目的**　查 A 紀錄與別名，並比較指定 DNS 和平常使用的 DNS。

### DNS_IP=198.51.100.1｜逐次比較解析來源

```bash
DNS_IP=198.51.100.1
nslookup app.lab.example "$DNS_IP"
nslookup www.app.lab.example "$DNS_IP"
nslookup www.app.lab.example
```

先換成實際名稱與 DNS 位址。A 紀錄對應 IPv4，CNAME 指向另一個名稱。第二個位置參數指定 DNS，省略時用預設 DNS。指定成功而預設失敗，就用 `nmcli device show` 查 RockyB 收到的 DNS。Rocky 缺 `nslookup` 時可安裝 `bind-utils`。

**已驗證**　指定內網 dnsmasq 能查到 A 與 CNAME。

## Squid

**學習目的**　用代理存取日誌核對 HTTP 請求或 HTTPS 隧道。

### curl --noproxy｜在測試端發出兩種請求

```bash
curl --noproxy '*' -I http://example.com/
curl --noproxy '*' -I https://example.com/
```

`--noproxy '*'` 略過 curl 的明確代理設定，用於測試實驗網路的導流。`-I` 以 HEAD 請求看標頭。

### tail -f｜在 RockyA 核對對應請求

```bash
sudo tail -f /var/log/squid/access.log
```

`-f` 持續列新行。對照時間和目的地。HTTP 找請求，HTTPS 若有對應 `CONNECT` 或 `TCP_TUNNEL/200` 即看到了隧道。

**已驗證**　隔離測試端有代理證據。RockyB 是否命中導流待確認。

**AI 輔助｜Squid 流量與現有規則**

> 我在隔離 VM 測 Squid。請先根據我填的來源網段、介面、目的與埠畫出流量路徑。請提供唯讀查詢和日誌驗證方法，幫我找當前規則在哪一步生效，並保留 TLS。


## Avahi 與 mDNS

**學習目的**　先定位 IP 通訊，再查同鏈路 `.local` 名稱。

### systemctl status｜在 RockyA 看服務與公告

```bash
systemctl status avahi-daemon
avahi-browse -a -t
```

`status` 看服務詳細狀態。`avahi-browse -a` 列所有公告服務，`-t` 掃描後退出。

### ping -c｜在 RockyB 依次測 IP、mDNS 與系統解析

```bash
ping -c 3 198.51.100.1
avahi-resolve-host-name -4 server.local
ping -c 3 server.local
```

`ping -c 3` 送三次 ICMP，先換成實際位址。Avahi 的 `-4` 查 IPv4，最後用名稱跑 ping，可順便驗系統名稱解析。IP 通而名稱失敗時，查公告、用戶端 mDNS 與同鏈路 UDP 5353。

**課堂紀錄**　伺服器可列出 mDNS 服務，Windows 能 ping 伺服器 IP。RockyB 成功解析並 ping `.local` 待確認。

[原始課堂筆記](https://github.com/Xm1980/rocky-linux-class-notes/blob/main/2026-12-07-rocky-network-services.md)
