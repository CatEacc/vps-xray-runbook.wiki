# Xray & 3x-ui 生产级一键脚本 Wiki

欢迎来到 [`CatEacc/vps-xray-runbook`](https://github.com/CatEacc/vps-xray-runbook) 官方 Wiki。本项目提供 **25MB 纯原生 JSON 无面板版 (`pure.sh`)** 与 **127.0.0.1 锁定 3x-ui 面板版 (`setup.sh`)** 双路线，原生支持 VLESS-REALITY、XHTTP、后量子 VLESS Encryption (`X25519 + ML-KEM-768`) 与 48 站非 CF 优选 SNI 自动测速。

## 目录导航

- **[Xray一键安装脚本与管理指南](https://github.com/CatEacc/vps-xray-runbook/wiki/Xray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC%E4%B8%8E%E7%AE%A1%E7%90%86%E6%8C%87%E5%8D%97)** — 核心特性、双路线安装命令、常用管理命令与 30 秒排障
- **[Xray一键搭建详细图文教程](https://github.com/CatEacc/vps-xray-runbook/wiki/Xray%E4%B8%80%E9%94%AE%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B)** — 从选 VPS、SSH 登录、一键搭建、SSH 隧道进面板到全端客户端导入
- **[Cloudflare优选与实战排障手册](https://github.com/CatEacc/vps-xray-runbook/wiki/Cloudflare%E4%BC%98%E9%80%89%E4%B8%8E%E5%AE%9E%E6%88%98%E6%8E%92%E9%9A%9C%E6%89%8B%E5%86%8C)** — CF XHTTP `packet-up`、REALITY `minClientVer` 报错、SNI 降级秒判、防 DMCA 与重启内核被覆盖等一线真实排障
- **[底层手动运维手册](https://github.com/CatEacc/vps-xray-runbook/blob/main/docs/MANUAL_RUNBOOK.md)** — 完整架构原理、SQLite WAL 防损库、后量子兼容与客户端防漏排障

## 相关工具与生态

- 30 秒四端极速上手页（自动识别设备照红框点）：https://cateacc.github.io/start.html
- 官方网站与完整知识库：https://cateacc.github.io/
- 100 分网络防泄漏在线自检：https://cateacc.github.io/check.html
- 48 站非 CF 优选 SNI 每日实时看板：[SNI_STATUS.md](https://github.com/CatEacc/vps-xray-runbook/blob/main/SNI_STATUS.md)
- 懒得折腾自建与中转？查看 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)（美国 AT&T / Verizon & 台湾 HiNet + DMIT CN2 GIA 双线主备，客服 [@yuanshenSHBot](https://t.me/yuanshenSHBot)）
