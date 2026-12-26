本页汇总我们在数百台实机部署与维护中遇到的真实高频故障，以及 **Cloudflare 小黄云救砖（4 连拍）** 与 **自有域名 REALITY 偷自己（2 连拍）** 完整实拍步骤。更多原理科普见 https://cateacc.github.io/archives/ 。

---

## 一、IP 被墙 / 晚高峰卡顿：Cloudflare CDN 优选救砖（3 步逐屏实拍）

如果你的 VPS IP 不幸被墙了，或者廉价普通机房晚高峰丢包严重，只需要一个托管在 Cloudflare 的自有域名，照下面 3 步就能救活并跑出企业级优选速度（无域名请直接用免域名的 REALITY 或 Hysteria 2）。

### 1.1 Cloudflare 添加小黄云 DNS 解析
进 Cloudflare 后台 -> 选中域名 -> 左侧点 `DNS` -> 添加 `A` 记录：名称填 `cf`，IPv4 填你的 VPS 公网 IP，**代理状态必须点亮橙色小黄云（已代理）**，点保存：

![添加 A 记录并点亮橙色小黄云（已代理）](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_cf_dns.png)

### 1.2 SSL/TLS 加密模式选「完整（Full）」
左侧点 `SSL/TLS` -> `概述`，把加密模式改为 **「完整（Full）」** 并保存（切勿选「灵活」会重定向死循环，也别选「完整（严格）」自签证书必报 526）：

![SSL/TLS 加密模式选择「完整（Full）」并保存](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_cf_ssl_full.png)

### 1.3 VPS 跑脚本选模式 `[2]`（一次输出 3 条跨段优选链接）
运行 `setup.sh`（或 `pure.sh`）-> 选 **`[2]` Cloudflare CDN 优选** -> 回源端口回车默认 `2053` -> 输入 `cf.你的域名.com`。脚本已将优选入口错开到 4 个独立 CF 企业 IP 段（`104.18.*` / `172.64.*` / `162.159.*` / `104.16.*`，也支持填 CloudflareST 自测 IP），直接回车选 `[1]`：

![脚本选模式 [2]，4 个独立 CF IP 段优选入口任选](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_cf_opt_menu.png)

跑完不仅会打印主选优选二维码，还会自动附带 2 条跨 IP 段备用链接；全部导入客户端在本地一键测真连接延迟，哪个段在你家宽带快就切哪个：

![部署完成自动输出主选 + 2 条跨段备用链接](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_cf_opt_3links.png)

### Cloudflare 优选三条铁律（必看）
1. **端口白名单**：CF 免费版小黄云 HTTPS 只支持固定 6 个端口（`443 / 2053 / 2083 / 2087 / 2096 / 8443`）；
2. **换优选不改 Host / SNI**：以后在客户端手动换其他优选 IP 或优选域名时，**只改「服务器地址（Address）」**，Host 和 SNI 必须保持你自己的域名不变；
3. **XHTTP 模式防假死 + Origin Rule 443 回源**：
   - 使用 `VLESS + XHTTP + TLS` 时，服务端 `xhttpSettings.mode` **必须显式设为 `"packet-up"`**（留空或 `"auto"` 在小火箭过 CF 缓冲层时极易出现「能开 Google 首页，点搜索结果打不开 / 后台 0 流量」的假死），客户端链接务必带 `&fp=chrome`；
   - 如果 443 端口已留给 REALITY，让 CF-XHTTP/WS 监听在 `2053`，再到 Cloudflare 后台 `Rules -> Origin Rules` 把 `cf.你的域名` 的 `443` 回源到 `2053`，客户端就能继续走标准 `443` 端口穿透校园网和公司防火墙。

### Cloudflare 常见状态码速查
- **`521`**：云厂商安全组未放行 TCP 2053（或自定义端口），或 Xray 未运行；
- **`522`**：DNS A 记录 IP 填错，或源站端口不匹配；
- **`525` / `526`**：Cloudflare SSL/TLS 模式选错，改为 `Full`（完整）即可；
- **导入后不通**：检查是否误把 `Host` / `SNI` 改成了优选 IP。

---

## 二、进阶：有自有域名想「REALITY 偷自己」（零 ASN 差异，2 步实拍）

如果手里有闲置域名，想彻底消除机房 IP 与外部大厂 SNI 的 ASN 差异，只需 2 步：

### 2.1 Cloudflare 添加灰云 A 记录（务必关闭小黄云）
在 Cloudflare 添加一条指向本机 IP 的 `A` 记录（如 `self`），代理状态**必须关掉小黄云**，保持灰色「仅 DNS」：

![添加灰云（仅 DNS）A 记录，务必关闭小黄云](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_self_steal_dns.png)

### 2.2 脚本 SNI 菜单选 `[5]` 偷自己域名（Caddy 自动建站）
跑 `setup.sh` 选模式 `[1]` -> 到 SNI 菜单时选 **`[5]` 偷自己域名** 并输入域名。脚本会自动装 Caddy、签发 Let's Encrypt TLS 1.3 证书、把回落指向 `127.0.0.1:8443` 并用独立 nftables 规则封锁外网直连 8443；部署完浏览器直接打开 `https://你的域名` 看到正常网页即验收通过：

![REALITY SNI 菜单选 [5] 偷自己域名全自动部署](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/images/guide_self_steal_menu.png)

---

## 三、一线高频真实报错 1 分钟定位

### 1. `REALITY: received real certificate`（客户端拿到了伪装站真证书被拒连）
- **根因**：自 Xray `v26.7.11+` 起，若 `realitySettings.minClientVer` 留空 `""`，服务端默认强制客户端版本 `>= 26.3.27`，导致 Mihomo / sing-box 及部分旧版小火箭握手直接失败。
- **解法**：在服务端 `realitySettings` 显式写入 `"minClientVer": "1.0.0"` 后重启 Xray（我们的脚本已默认修复）。

### 2. VPS 上 Xray 进程 `active` 零报错，但三网全员突然连不上
- **根因**：你选的 REALITY 伪装站后台维护，偷偷关闭了 `TLS 1.3` 或 `ALPN h2`（常见于部分政府 `.gov` 或企业官网）。
- **秒判命令**（在 VPS 上执行）：
  ```bash
  openssl s_client -connect 你的SNI域名:443 -servername 你的SNI域名 -tls1_3 -alpn h2 </dev/null
  ```
  如果输出里没有 `TLSv1.3` 或 `ALPN protocol: h2`，立刻换一个健康的非 CF 海外站（参考 [48 站实时巡检看板](https://github.com/CatEacc/vps-xray-runbook/blob/main/SNI_STATUS.md)）。
- **选站铁律**：避开微软、苹果（有国内 CDN）、避开套 Cloudflare 的站、避开 `.gov` 后缀。

### 3. 家宽落地或机房因 BT 下载吃 DMCA 警告 / 路由分流失效
- **根因**：Xray 路由的 `"protocol": ["bittorrent"]` 100% 依赖入站开启 **Sniffing（协议嗅探）**；如果没开，客户挂着节点开迅雷下盗版，家宽运营商会直接收到 DMCA 投诉甚至销户。
- **铁律**：开启 Sniffing 时务必同时勾选 **`routeOnly: true`**（仅用于路由判断，不篡改客户端原本连接的目标 IP，避免破坏 CF 优选 IP 和游戏直连）。

### 4. 服务器重启后 `BBR` / `tcp_fastopen` 被系统打回默认值
- **根因**：Debian / Ubuntu 云镜像自带 `/usr/lib/sysctl.d/99-sysctl.conf`，按 ASCII 字典序 `s > p`，如果把调优文件叫 `99-proxy-tuning.conf`，重启时会被系统文件覆盖！
- **解法**：调优文件名必须用 **`99-zzz-proxy-tuning.conf`**（字典序垫底），并写入 `/etc/modules-load.d/99-proxy.conf` 预加载 `tcp_bbr` 与 `nf_conntrack`。

### 5. 为什么默认封禁出站 `TCP 25`（SMTP）？
- 防止节点被误用或恶意滥用发送垃圾邮件，导致机房发 Abuse 罚款（单次常见 20U 起）或住宅家宽 IP 直接进黑名单。封禁 `25` 端口不影响正常加密邮件客户端（`465` / `587` / `993` 全部放行）。

### 6. 拥塞控制怎么选：`BBRv1 + fq` 还是 `BBRv3`？
- **实测结论**：在晚高峰丢包 5%~10% 的跨境公网 VPS 上，Linux 主线自带的 **`BBRv1 + fq`** 重传积极、实际单流吞吐更高；BBRv3 为了强调与 CUBIC 公平共存，遇丢包更保守，反而压低跨境吞吐，不建议盲目换内核装 BBRv3。

---

## 四、客户端排障速查

- **测速虚高或显示 20ms 到美国**：中转节点用 **Connect / URL Test**，自建直连节点用 **TCPing / RTT**；FlClash / Clash Party 桌面端务必开启 **「统一延迟」**（详见 [测速与延迟真相](https://cateacc.github.io/posts/latency-and-speedtest/)）。
- **开代理后淘宝/微信变慢**：切回 **Rule 规则模式**，配置国内 DNS `223.5.5.5` / `119.29.29.29` + 海外远端解析（详见 [DNS 分流解析](https://cateacc.github.io/posts/dns-split-and-leak/)）。
- **Telegram 图片发不出、一直转圈**：在设置里关闭群组/频道的「自动下载媒体」，并用 `downdetector.com` 确认不是 TG 官方宕机。
