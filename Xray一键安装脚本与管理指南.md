# Xray 一键安装脚本与管理指南

> 完整官网文档与在线防漏自检：https://cateacc.github.io/posts/xray-script/

## 一、核心特点

- **双路线任选**：提供 ~25MB 极简纯 JSON 无面板版 (`pure.sh`) 与安全加固 3x-ui 面板版 (`setup.sh`)，全部纯明文 Shell + Python 可审计。
- **前沿协议全支持**：默认部署 VLESS-REALITY（Vision / XHTTP），原生支持 Xray v26 **VLESS Encryption 后量子零 TLS 加密 (`X25519 + ML-KEM-768`)**、Shadowsocks 2022 与 Hysteria 2 端口跳跃。
- **48 站非 CF 优选 SNI 池**：自动实测 `TLS 1.3 + H2 + 非 CF + 无国内 CDN + 最低 RTT`，杜绝选到微软/苹果国内 CDN 或已降级 TLS 1.2 的死站（[每日巡检看板](https://github.com/CatEacc/vps-xray-runbook/blob/main/SNI_STATUS.md)）。
- **出厂安全加固**：3x-ui 面板默认锁死 `127.0.0.1`（仅允许 SSH 隧道访问）；双层默认封禁出站 `TCP 25`（防垃圾邮件投诉拖黑 IP）；自签证书全量采用 ECDSA P-384；支持住宅家宽链式分流与 Argo 救活。
- **内核优化与防 OOM**：一键启用跨境抗丢包表现更强的 `BBRv1 + fq`，按物理内存自动分档配置缓冲区与 1GB Swap。

> **免折腾提示**：如果只是为了稳用 Claude / ChatGPT / TikTok，不想自己买机房 + 搭中转 + 维护，可直接看 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)（美国 AT&T / Verizon & 台湾 HiNet + DMIT CN2 GIA 双线主备），私信 [@yuanshenSHBot](https://t.me/yuanshenSHBot) 看实时体检截图。

## 二、一键安装命令

无面板纯 JSON 版（推荐，常驻仅 ~25MB，支持无交互一行模式）：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/pure.sh)
```

3x-ui 面板版（面板锁死 `127.0.0.1`，通过 SSH 隧道本地安全管理）：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/setup.sh)
```

## 三、常用管理命令与核心目录

| 用途 | 命令 / 路径 |
| --- | --- |
| 再次呼出管理菜单 | 重新执行上方一键命令即可（幂等不覆盖已有节点） |
| 查看服务状态 | `systemctl status xray`（3x-ui 版：`systemctl status x-ui`） |
| 查看实时报错日志 | `journalctl -u xray -f -n 50` |
| 重启内核 | `systemctl restart xray` |
| 核心配置路径 | 无面板版：`/usr/local/etc/xray/config.json`；3x-ui 版：`/etc/x-ui/x-ui.db` |
| 内核调优文件 | `/etc/sysctl.d/99-zzz-proxy-tuning.conf`（`zzz` 字典序垫底，防止重启被系统覆盖） |

## 四、装完连不上？30 秒快速自查

1. **云厂商外部安全组**：甲骨文、AWS、阿里云、腾讯云后台默认拦截非常用端口，务必先放行你选的 TCP/UDP 端口。
2. **用 `tcp.ping.pe` 测端口**：打开 `https://tcp.ping.pe/` 输入 `你的IP:端口`。海外全绿、国内全红说明端口被拦，换端口重跑即可。
3. **检查客户端内核版本**：脚本默认安装 Xray-core v26，请将 v2rayN / FlClash / Clash Party / Shadowrocket 更新到最新版。
4. **验证 REALITY 兼容性**：如遇 `REALITY: received real certificate`，请确认服务端 `minClientVer` 已设为 `"1.0.0"`（详见 [Cloudflare优选与实战排障手册](https://github.com/CatEacc/vps-xray-runbook/wiki/Cloudflare%E4%BC%98%E9%80%89%E4%B8%8E%E5%AE%9E%E6%88%98%E6%8E%92%E9%9A%9C%E6%89%8B%E5%86%8C)）。
5. **100 分防漏验收**：连上后打开 https://cateacc.github.io/check.html 跑一遍，确认出口 IP、DNS、WebRTC 与时区无泄露。