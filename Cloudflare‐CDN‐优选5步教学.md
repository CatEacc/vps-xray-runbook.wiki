# 方案 2：Cloudflare CDN 优选 5 步教学（VLESS + XHTTP + TLS）

当机房直连晚高峰丢包严重，或需要隐藏源站真实 IP 作为保底复活甲时，推荐使用脚本中的 **方案 2（默认端口 2053）**。

## 5 步完成配置

1. **添加 DNS 解析并打开橙色云朵（Proxied）**
   - 登录 Cloudflare 后台 -> DNS -> Records -> Add record
   - Type 选 `A`，Name 填子域名（如 `cf`），IPv4 address 填 VPS 真实 IP
   - **Proxy status 必须开启橙色云朵（Proxied）**
2. **设置 SSL/TLS 加密模式（最容易踩坑）**
   - 进入 SSL/TLS -> Overview，将加密模式设为 **`Full`（完全）**
   - 脚本默认签发 10 年期自签证书，**不要选 `Flexible`**（会连不上），也**不要选 `Full (Strict)`**（会报 526），除非你自行替换为 acme.sh 或 Cloudflare Origin 证书
3. **确认回源端口放行**
   - Cloudflare 免费版支持的 HTTPS 代理端口：`443`、`2053`（默认）、`2083`、`2087`、`2096`、`8443`
   - 云厂商安全组（AWS / 甲骨文 / 阿里云等）必须放行对应 TCP 端口
4. **客户端导入与替换优选 IP / 优选域名**
   - 直接导入脚本输出的 `vless://` 链接即可使用默认 Cloudflare 节点
   - 如需优选提速：**只把客户端节点里的「地址 (Address / server)」改成优选 IP 或优选域名**，**`Host` 和 `SNI` 必须保持你的 CF 域名不变**
5. **常见报错速查**
   - **`521`**：云厂商安全组未放行 TCP 2053（或自定义端口），或 Xray 未运行
   - **`522`**：DNS A 记录 IP 填错，或源站端口不匹配
   - **`525` / `526`**：Cloudflare SSL/TLS 模式选错，改为 `Full` 即可
   - **导入后不通**：检查是否误把 `Host` / `SNI` 改成了优选 IP
