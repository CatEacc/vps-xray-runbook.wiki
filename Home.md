# vps-xray-runbook Wiki 导航

欢迎来到 **CatEacc/vps-xray-runbook** 官方 Wiki。本手册与一键脚本聚焦于 **Xray v26.11.9 + 3x-ui v3.11.0** 生产级部署、内核调优与海外家宽链式中转。

## 目录索引

1. [[客户端导入与避坑指南]] — v2rayN / v2rayNG / 小火箭 / Clash 导入方法、TUN 回环与测速误区
2. [Cloudflare CDN 优选 5 步教学](https://github.com/CatEacc/vps-xray-runbook/wiki/Cloudflare%E2%80%90CDN%E2%80%90%E4%BC%98%E9%80%895%E6%AD%A5%E6%95%99%E5%AD%A6) — 方案 2（VLESS + XHTTP + TLS）从 DNS 橙云到优选 IP 替换与 521/526 排错
3. [[家宽中转与云厂商排错FAQ]] — 中国大陆优化机对接海外双 ISP 家宽、甲骨文 ARM / AWS 放行端口、SSH 隧道访问面板

## 快速一键执行

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/setup.sh)
```

- 主仓库：https://github.com/CatEacc/vps-xray-runbook
- 无面板 ~20MB 内存同源版：https://github.com/CatEacc/vps-singbox-runbook
