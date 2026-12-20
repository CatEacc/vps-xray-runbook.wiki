# Xray 一键搭建详细图文教程（从买 VPS 到全端导入）

> 官网完整图文版与更多三网线路实测：https://cateacc.github.io/posts/xray-beginner-guide/

本教程面向零基础新手，按步骤走完约 5 分钟即可完成一台生产级 Xray 节点部署，并避开 90% 新手会踩的防火墙、面板暴露和客户端断流坑。

## 一、准备工作：买 VPS 与三网选线避坑

1. **系统推荐**：优先选 **Debian 12** 或 **Ubuntu 22.04 / 24.04**（纯净最小化镜像，内存 512MB 起步，纯 JSON 版 256MB 也能跑）。
2. **三网线路速查**（完整实测见 [三网线路怎么选](https://cateacc.github.io/posts/three-network-routes/)）：
   - 电信用户：`CN2 GIA ≈ CTGNet > CN2 GT > 163`
   - 联通用户：`9929 > 4837`（本网 9929 性价比高于跨网 CN2 GIA）
   - 移动用户：`CMIN2 > CMI`（避开跨网走电信 163）
   - 长期自用稳定机房参考：[BandwagonHost 搬瓦工](https://bandwagonhost.com/aff.php?aff=86554)（KiwiVM 30 秒重装） / [DMIT](https://www.dmit.io/aff.php?aff=27495)（美西/亚太晚高峰低抖动）。
3. **拿到 3 项连接信息**：VPS 公网 IP、SSH 端口（默认 `22`）、`root` 密码或私钥。

## 二、SSH 登录服务器

- **Windows 10/11**：直接按 `Win + R` 输入 `cmd` 打开终端（无需安装臃肿第三方 SSH 工具）。
- **macOS / Linux**：打开系统自带「终端」。

输入命令登录（把 `1.2.3.4` 换成你的 VPS IP）：

```bash
ssh root@1.2.3.4
```

首次连接提示 `Are you sure you want to continue connecting?` 输入 `yes` 回车，然后粘贴密码回车（Linux 输入密码时屏幕不会显示星号，直接回车即可）。

## 三、执行一键安装脚本

### 路线 A：无面板纯 JSON 版（推荐，仅占 ~25MB 内存）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/pure.sh)
```

![Xray 纯净版交互菜单](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/xray_pure_menu.png)

运行后按数字菜单选择安装 VLESS-REALITY（推荐 443 端口），脚本会自动：
1. 开启 `BBRv1 + fq` 拥塞控制与防 OOM 缓冲；
2. 持久化封禁出站 `TCP 25` 防发信封机；
3. 从 48 站非 CF SNI 池里实测挑出当前机房延迟最低的伪装域名；
4. 输出可直接导入客户端的 `vless://` 链接与二维码。

### 路线 B：3x-ui 面板版（可视化多用户管理）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/setup.sh)
```

![3x-ui 交互菜单](https://raw.githubusercontent.com/CatEacc/vps-xray-runbook/main/docs/xray_menu.png)

为了防止面板被全网扫描器暴力破解，脚本默认把 3x-ui 锁死在 `127.0.0.1`。访问面板时在自己电脑终端开一条 SSH 隧道：

```bash
ssh -L 20530:127.0.0.1:<面板端口> root@你的VPS_IP -N
```

保持窗口不关，浏览器打开 `http://127.0.0.1:20530/<面板路径>` 即可安全进入后台。

## 四、全平台客户端导入与关键设置

复制脚本输出的 `vless://` 链接，按设备导入：

- **Windows**：推荐 [v2rayN](https://github.com/2dust/v2rayN/releases) 或 [FlClash](https://github.com/chen08209/FlClash/releases)（`Ctrl + V` 直接导入，日常选 **Rule 规则模式 + 开启 TUN**）。
- **macOS**：推荐 [FlClash](https://github.com/chen08209/FlClash/releases) 或 [Clash Party](https://github.com/mihomo-party-org/clash-party/releases)（桌面端务必在设置里开启 **「统一延迟」**）。
- **Android**：推荐 [v2rayNG](https://github.com/2dust/v2rayNG/releases) 或 FlClash。
- **iOS**：推荐 **Shadowrocket（小火箭）**，扫码或粘贴链接导入；自建直连节点测速请把测速方式设为 **TCP**（中转节点才用 Connect）。

## 五、防泄漏验收

节点连通后，打开 [CatEacc 100 分网络防泄漏在线自检](https://cateacc.github.io/check.html)，确认出口 IP、WebRTC、DNS、时区与语言全部通过。如果用于 Claude / ChatGPT 高风控账号，建议搭配 70KB 的 [ZeroLeak 隔离工作台](https://github.com/CatEacc/ZeroLeak) 或查看 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)。

---

遇到报错或需要套 Cloudflare 优选？继续阅读：[Cloudflare优选与实战排障手册](https://github.com/CatEacc/vps-xray-runbook/wiki/Cloudflare%E4%BC%98%E9%80%89%E4%B8%8E%E5%AE%9E%E6%88%98%E6%8E%92%E9%9A%9C%E6%89%8B%E5%86%8C)。