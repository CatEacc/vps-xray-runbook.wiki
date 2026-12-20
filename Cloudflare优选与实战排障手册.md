# Cloudflare 优选与实战排障手册（一线真实踩坑汇总）

本页汇总我们在数百台实机部署与维护中遇到的真实高频故障，每一条都有精确根因与一步到位的解法。更多原理科普见 https://cateacc.github.io/archives/ 。

## 一、Cloudflare CDN 优选（XHTTP + TLS / WS + TLS）防断流配置

当机房直连晚高峰丢包严重或 IP 被墙需要救活时，套 Cloudflare CDN 是最稳的方案：

1. **优先选 `VLESS + XHTTP + TLS`**（v2rayN / v2rayNG / 新版 Shadowrocket 全支持）：
   - 服务端 `xhttpSettings` 设 `path: "/vless-xhttp"`，**必须把 `mode` 设为 `"packet-up"`**；
   - **真实踩坑**：如果留空或设成 `mode: "auto"`，Shadowrocket 过 Cloudflare 缓冲层时极易出现「能开 Google 首页，但点搜索结果外链打不开 / 后台 0 流量」的假死现象；
   - 客户端链接务必带上 `&fp=chrome`。
2. **用 Origin Rule 把 443 回源到非 443 端口**：
   - 如果 443 端口已经留给了 REALITY，可以让 CF-XHTTP/WS 监听在 `2053` 或 `2083`，在 Cloudflare 后台 `Rules -> Origin Rules` 配置把 `cf.你的域名` 的 `443` 回源到 `2053`，客户端就能继续走标准 443 端口（轻松穿透校园网和公司防火墙）。

## 二、常见真实报错一分钟定位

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
- **根因**：Debian / Ubuntu 云镜像自带 `/usr/lib/sysctl.d/99-sysctl.conf`，按 ASCII 字典序 `s > p`，如果你把调优文件叫 `99-proxy-tuning.conf`，重启时会被系统文件覆盖！
- **解法**：调优文件名必须用 **`99-zzz-proxy-tuning.conf`**（字典序垫底），并写入 `/etc/modules-load.d/99-proxy.conf` 预加载 `tcp_bbr` 与 `nf_conntrack`。

### 5. 为什么默认封禁出站 `TCP 25`（SMTP）？
- 防止节点被误用或恶意滥用发送垃圾邮件，导致机房发 Abuse 罚款（单次常见 20U 起）或住宅家宽 IP 直接进黑名单。封禁 `25` 端口不影响正常加密邮件客户端（`465` / `587` / `993` 全部放行）。

### 6. 拥塞控制怎么选：`BBRv1 + fq` 还是 `BBRv3`？
- **实测结论**：在晚高峰丢包 5%~10% 的跨境公网 VPS 上，Linux 主线自带的 **`BBRv1 + fq`** 重传积极、实际单流吞吐更高；BBRv3 为了强调与 CUBIC 公平共存，遇丢包更保守，反而压低跨境吞吐，不建议盲目换内核装 BBRv3。

## 三、客户端排障速查

- **测速虚高或显示 20ms 到美国**：中转节点用 **Connect / URL Test**，自建直连节点用 **TCPing / RTT**；FlClash / Clash Party 桌面端务必开启 **「统一延迟」**（详见 [测速与延迟真相](https://cateacc.github.io/posts/latency-and-speedtest/)）。
- **开代理后淘宝/微信变慢**：切回 **Rule 规则模式**，配置国内 DNS `223.5.5.5` / `119.29.29.29` + 海外远端解析（详见 [DNS 分流解析](https://cateacc.github.io/posts/dns-split-and-leak/)）。
- **Telegram 图片发不出、一直转圈**：在设置里关闭群组/频道的「自动下载媒体」，并用 `downdetector.com` 确认不是 TG 官方宕机。