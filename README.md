# ThunderVPN

ThunderVPN 是一款跨平台的网络加速客户端，支持安卓、Windows 和 Mac，iPhone 版即将上线。适合跨境办公、外贸沟通、留学、海外游戏、查阅学术资料和出差旅行。

- **注册就送免费线路**，不用先付钱，觉得合适再选购套餐。
- **一次性付费，到期不自动扣款**；首次购买 7 天内可申请退款。
- **一个账号，多台设备**：安卓、Windows、Mac 登录同一个账号，套餐各平台通用。

本仓库由 ThunderVPN 团队维护，提供各平台安装包、校验值和安装教程。

[English](#english)

---

## 下载

<!-- REPLACEABLE-LINKS:BEGIN 安装包下载链接只写在这一段。换镜像或换域名时，只改这里。 -->

**首选：GitHub Releases** — 打开 [Releases 页面](https://github.com/ThunderVPN/ThunderVPN/releases/latest)，在 Assets 里下载对应平台的文件：

| 平台 | 文件 | 系统要求 |
|---|---|---|
| Windows | [ThunderVPN-Windows-x64-setup.exe](https://github.com/ThunderVPN/ThunderVPN/releases/latest/download/ThunderVPN-Windows-x64-setup.exe) | Windows 64 位 |
| 安卓 | [ThunderVPN-Android.apk](https://github.com/ThunderVPN/ThunderVPN/releases/latest/download/ThunderVPN-Android.apk) | Android 5.0 及以上 |
| Mac | [ThunderVPN-macOS.pkg](https://github.com/ThunderVPN/ThunderVPN/releases/latest/download/ThunderVPN-macOS.pkg) | macOS 13 及以上；是否支持 Intel 芯片见 Releases 页面说明 |
| iPhone | 即将上线 App Store | — |

<!-- 镜像上线后恢复这一行：**备用镜像**：GitHub 下载慢或打不开时，使用 [下载镜像]({{MIRROR_URL}})。 -->

<!-- REPLACEABLE-LINKS:END -->

每个版本的 Releases 页面都附有 `SHA256SUMS.txt`，列出各安装包的 SHA256 校验值。

## 校验安装包

下载后建议核对 SHA256，确认文件完整、没有被改动。把算出来的值和本版本 Releases 页面里 `SHA256SUMS.txt` 中对应的一行比对，**完全一致**才是官方安装包。

**Windows**（在下载文件夹里打开 PowerShell）：

```powershell
Get-FileHash .\ThunderVPN-Windows-x64-setup.exe -Algorithm SHA256
```

**Mac**（打开“终端”）：

```bash
shasum -a 256 ~/Downloads/ThunderVPN-macOS.pkg
```

**安卓**：手机上不方便算校验值时，可以先把 APK 下载到电脑上，按上面的方法核对，再传到手机安装。

<!-- 镜像上线后恢复这一行：从镜像下载的文件名可能带版本号（例如 `ThunderAcc-6.2.1-windows-x64-setup.exe`），校验值与 Releases 中同平台的文件相同。 -->

## 安装教程

- [Windows 安装与首次连接](docs/install-windows.md)
- [安卓安装与首次连接](docs/install-android.md)
- [Mac 安装与首次连接](docs/install-mac.md)

## 三步开始使用

1. **下载并安装**对应平台的客户端（见上方“下载”）。
2. **在客户端里注册账号**。用邮箱注册即可，手机和电脑可以用同一个账号。
3. **选一条免费线路，点击连接。**

## 免费线路

- 新注册的账号会自动分配免费线路，不需要付款，也不需要绑定支付方式。
- 免费线路是多人共享带宽，速度会随使用人数变化，适合先试用。
- 需要更快、更稳定的线路，或者想多台设备同时使用时，再选购套餐。

## 选购套餐与优惠码

1. 先在客户端里**连上免费线路**。
2. 打开官网的 [套餐价格](https://www.thundervpn.com/zh/pricing?utm_source=github&utm_medium=readme)，登录同一个账号，选择套餐。也可以在客户端里点击“续费会员”或“官网 / 购买续费”。
3. 在购买页的“输入优惠码”框里填入朋友给你的码，点击“使用”，即可享受折扣（折扣以页面显示为准）。
4. 付款完成后回到客户端刷新线路即可。

官网套餐一次性付费，到期不自动扣款；首次购买 7 天内可申请退款。年付套餐支持 3 台设备同时在线，价格以官网为准。

## 常见问题

**GitHub 下载很慢或下载失败？**
发任意内容到 get@thundervpn.com，会自动回复当前可用的下载和官网地址。

**Windows 提示“Windows 已保护你的电脑”？**
这是 Windows 对新发布程序的常见提示。先按上面的方法核对校验值，然后点击“更多信息”→“仍要运行”。

**安卓提示“禁止安装未知应用”？**
按系统提示，只为你用来打开 APK 的浏览器或文件管理器开启“允许安装”。

**已连接，但网页打不开？**
先确认设备本身能上网，再换一条线路试试，并检查账号套餐是否有效。

## 联系我们

- **获取最新地址**：发任意内容到 get@thundervpn.com，会自动回复当前可用的下载和官网地址。
- **人工客服**：退款、订单、账号等问题请写信到 info@thundervpn.com，我们会人工回复。
<!-- 频道建好后恢复这一行：- **Telegram 频道**：{{TELEGRAM_URL}}。版本更新和当前可用的下载方式会发在这里。 -->

问题反馈请写明设备型号、系统版本、客户端版本、发生时间和错误提示。不要发送密码、支付凭据或含有个人隐私的截图。

---

<a id="english"></a>

## English

ThunderVPN is a cross-platform network accelerator for Android, Windows and Mac, with iPhone coming soon. It is made for remote work across borders, international trade, studying abroad, online gaming, academic research and business travel. This repository is maintained by the ThunderVPN Team.

- **Free routes for every new account.** No payment needed to try it.
- **One-time payment, no automatic renewal.** Your first purchase can be refunded within 7 days.
- **One account on every device.**

**Download:** see the [Download](#下载) table above. Files are published on GitHub Releases. Each release includes `SHA256SUMS.txt`; check your file with `Get-FileHash <file> -Algorithm SHA256` (Windows PowerShell) or `shasum -a 256 <file>` (macOS) and compare it with the matching line.

**Get started:** install the app, sign up in the app with your email, then pick a free route and connect.

**Plans and coupons:** once connected, open [Pricing](https://www.thundervpn.com/en/pricing?utm_source=github&utm_medium=readme), sign in with the same account and choose a plan. Type a friend's code into the **Enter Coupon Code** box at checkout and apply it to get a discount.

**Contact:** email get@thundervpn.com (anything will do) for an automatic reply with the current download and website addresses. For refunds, orders or account questions, write to info@thundervpn.com and a person will reply.
