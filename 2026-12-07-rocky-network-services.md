# Rocky Linux 課堂筆記｜DHCP、內網 DNS、Squid 與 Avahi

**日期：2026-12-07（台灣時間）**

這堂課可以用一句話串起來：**先讓客戶端取得 IP，再確認路由、名稱解析和代理各自是否正常。** IP 拿到了，不代表 DNS 或上網一定正常；名稱找不到，也不代表伺服器離線。

以下使用 `server`、`client` 作為練習名稱。範例位址 `192.0.2.100`、`198.51.100.1` 屬於文件用網段，請換成自己隔離實驗環境的實際位址。命令是複習用範例，並非原始終端機逐字紀錄。

## 1. VMware：先接對虛擬網段

| 在哪裡操作 | 做什麼 |
| --- | --- |
| VMware 主機 | 第一輪使用 NAT 網段；第二輪另建隔離虛擬網段，將伺服器的第二張網卡和客戶端接上。這是 VMware 介面的操作，不是 Linux 指令。 |
| Rocky64 伺服器 | 保留原有上游網卡與預設路由；第二張網卡負責實驗內網。 |
| Rocky67 客戶端 | 切換到與伺服器內網網卡相同的虛擬網段，透過 DHCP 自動取址。 |

**排錯經過：** 客戶端一開始仍接在原本的 NAT 網段，DHCP 請求到達的是伺服器上游網卡，而不是提供第二輪 DHCP 的內網網卡。接到正確網段後，才看到伺服器完成配發。遇到這種情況，先核對兩端接在哪個虛擬網段，不要一直重啟 DHCP。

## 2. DHCP：從拿到 IP 到確認是誰發的

第一輪在 NAT 網段停用 VMware 內建 DHCP，由 Rocky64 的獨立 `dnsmasq` 配發位址，但保留 VMware NAT 網關。設定中的 `port=0` 是停用 dnsmasq 的 DNS 功能，不是停用 DHCP。

第二輪改由 Rocky64 內網連線的 NetworkManager `ipv4.method=shared` 模式啟動自己的 dnsmasq。即使獨立的 `dnsmasq.service` 已停止，共享連線仍可能正在提供 DHCP 和 DNS。不要在同一介面上再啟動第二套 DHCP 服務。

**在 Rocky64 看介面、服務和配發日誌：**

```bash
ip -br -4 addr
ip -4 route
systemctl is-active dnsmasq
sudo ss -lunp | grep ':67 '
sudo journalctl -b --no-pager | grep -E 'DHCP(DISCOVER|OFFER|REQUEST|ACK)'
```

初次配發通常是 DISCOVER（找伺服器）→ OFFER（提供位址）→ REQUEST（選擇位址）→ ACK（確認租約）；續租不一定會重跑全部四步。查固定配址時，區分「設定裡有保留位址」與「客戶端已拿到該位址」，後者看最新的租約與 ACK。

**在 Rocky67 看自己拿到了什麼：**

```bash
ip -br -4 addr
ip -4 route
nmcli -f GENERAL.DEVICE,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,DHCP4 device show
```

依序看：有沒有 IP、預設路由指向誰、用哪台 DNS，最後找 DHCP 選項中的 `dhcp_server_identifier`。這幾個欄位回答的是不同問題。

**已驗證：** Rocky67 接對網段後，Rocky64 看到了 DHCPACK。其後比對 Rocky67 的 NetworkManager 日誌與 Rocky64 的配發紀錄，兩次租約事件在客戶端和伺服器都對得上。

## 3. 內網 DNS：A 紀錄與 CNAME

下午在內網 DNS 練習了兩種紀錄：**A 紀錄**把名稱指向 IPv4；**CNAME**把別名指向另一個名稱。課堂設定用 dnsmasq 服務內網客戶端，Squid 也改用該內網解析服務。這不是 Avahi 的 `.local` 機制。

```bash
# 先改成你自己的 DNS 伺服器與紀錄名稱
DNS_IP=198.51.100.1
nslookup app.lab.example "$DNS_IP"
nslookup www.app.lab.example "$DNS_IP"

# 不指定伺服器，再確認客戶端平常使用的 DNS 也查得到
nslookup www.app.lab.example
```

指定 DNS 查得到、不指定卻查不到，就回頭檢查客戶端的 DNS 設定。若 Rocky 沒有 `nslookup`，可在自己的實驗機安裝 `bind-utils`。**已驗證：** 內網 A 與 CNAME 可由指定的 dnsmasq 解析。

## 4. Squid：有收到網頁，不等於有經過代理

課堂練習保留原有的明確代理入口，再針對內網介面導轉 HTTP／HTTPS 流量。HTTPS 測試採保留 TLS 加密的透傳，不是解密網頁內容。不要把導流規則直接照搬到正式網路。

```bash
# 客戶端：刻意不使用 curl 的明確代理設定
curl --noproxy '*' -I http://example.com/
curl --noproxy '*' -I https://example.com/

# 伺服器：另開終端，比對同一時間的存取日誌
sudo tail -f /var/log/squid/access.log
```

HTTP 要看到對應請求；HTTPS 若看到對應的 `CONNECT`／`TCP_TUNNEL/200`，代表代理建立了隧道。只看瀏覽器有畫面或 curl 有狀態碼，無法證明流量有經過 Squid。**已驗證的是隔離測試端**；現有紀錄不足以確認 Rocky67 的實際流量也命中透明代理。

## 5. Avahi：先 ping IP，再測 .local

Avahi 用 mDNS 在同一鏈路公告 `server.local`，通常不會穿過路由器或 VMware NAT。它也不會自動讓沒有後綴的 `server` 可解析。伺服器需運行 Avahi，客戶端要支援 mDNS，對應網段的防火牆要允許 UDP 5353。mDNS 放行只應用在自己的實驗網段。

```bash
# 伺服器：檢查 daemon 與公告名稱
systemctl status avahi-daemon
avahi-browse -a -t

# 同一虛擬網段的客戶端：換成伺服器的實際內網 IP 和名稱
ping -c 3 198.51.100.1
avahi-resolve-host-name -4 server.local
ping -c 3 server.local
```

| 現象 | 先檢查什麼 |
| --- | --- |
| 直接 ping IP 逾時 | 虛擬網卡、路由與來回的 ICMP 規則。課堂上曾有伺服器輸出規則丟掉 ICMP，移除後 Windows 主機已能經虛擬介面 ping 到伺服器。 |
| IP 通、名稱找不到 | mDNS 公告、客戶端解析方式和 UDP 5353。Windows 主機當時能 ping IP，但短名稱及 `.local` 都未解析成功。 |
| Mac 只能透過 SSH 轉送登入 | TCP 轉送成功不代表 Mac 有直達 VM 的 IP 路徑。在 Mac 加 hosts 也不能補路由。 |
| Avahi 查得到、ping 卻說名稱不存在 | 檢查作業系統的名稱解析是否有把 mDNS 納入。Avahi 工具的查詢與 ping 使用的系統解析不一定相同。 |

**待驗證：** Rocky64 已有 Avahi 服務，伺服器端可列出 mDNS 服務；沒有足夠證據把 Rocky67 成功解析並 ping 通 `.local` 寫成完成。

## 快速複習與紀錄界線

1. 接對虛擬網段 → 看 IP 和路由 → 比對 DHCPACK。
2. 先測 IP，再測一般 DNS 或 mDNS；這是不同測試。
3. 最後從 Squid 日誌確認代理，別只看網頁狀態碼。

Rocky67 已存的 Bash 歷史中有 `ip addr`、`ip route`、`nmcli`、`nmtui`、`ping`、`curl` 與 `nslookup` 類型的操作，但沒有可靠的時間戳，也不含測試輸出。上面標為「已驗證」的結果來自對應日誌或實測，其餘命令是複習範例。
