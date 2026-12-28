<p align="center"><b>简体中文</b> &nbsp;·&nbsp; <a href="guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="guides/en.md">English</a> &nbsp;·&nbsp; <a href="guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="guides/es.md">Español</a> &nbsp;·&nbsp; <a href="guides/ru.md">Русский</a></p>

<img width="100%" src="media/zh-Hans/cover.png" alt="PanelPeak · Mac 多屏管理工具">

<p align="center"><a href="https://panelpeak.pages.dev/zh-cn/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ 下载通用版 ZIP</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/zh-cn/download/">安装说明</a> &nbsp;·&nbsp; <a href="#license">购买与激活</a></p>

# PanelPeak · Mac 多屏管理工具

在菜单栏分别调节内建屏和外接屏的亮度、字号与刷新率。换档先试 15 秒，看不清就自动恢复。

**公开测试版 0.9.1 (91)** · macOS 13.0+ · Apple 芯片及 Intel · 八种语言

**7 天免费试用 · 29 元买断 · 每台 Mac 一次付费**

> 本机签名，尚未公证。首次打开前请看安装说明。 [Apple 安全说明](https://support.apple.com/zh-cn/102445)
>
> 通用包面向 macOS 13 及以上。已在 Apple 芯片 Mac 上验证虚拟屏切档和恢复。Intel 仅验证构建。实体屏背光、DDC/CI、HDR 和转接器兼容性仍待实机测试。

## 0.9.1 · 安全启动可以直接恢复了

修复了正常退出后再次打开却进入「安全启动」的问题。异常退出后仍会暂停自动化和硬件控制。

从旧版升级后，如果仍看到提醒，在菜单栏打开「快调」，点击「恢复正常模式」。控制台顶部也有这个按钮。无需重启，当前虚拟屏和分辨率保持不变，手动暂停的规则不会自动开启。

> 远程使用 Mac mini 时，退出旧版会关闭它创建的虚拟屏。请先确认有备用连接或能在本机操作，再退出并覆盖安装。

## 看看实际界面

以下是原生应用截图，屏幕和读数采用示例数据。

<p align="center"><img width="45%" src="media/zh-Hans/home.png" alt="快调"> &nbsp; <img width="45%" src="media/zh-Hans/dark.png" alt="快调 ◐"></p>

**快调** · 按住菜单栏图标下拉，指向亮度条预览，松手提交。点数字还能精确输入。

**字号尺** · 先比较同一行字，再选字更大还是空间更多。收藏两档，就能在它们之间来回切换。

<img width="100%" src="media/zh-Hans/modes.gif" alt="快调 · 字号尺 · 保留这次调整？">

### 排列与镜像

拖动屏幕对齐边缘，先看鼠标能从哪儿跨过去。排列和镜像都可以限时试用。

<img width="100%" src="media/zh-Hans/layout.png" alt="排列与镜像">

### 工位与规则

为书房和办公室分别记住常用设置。再次接入时，先核对匹配的屏幕和将要改变的项目。

<img width="100%" src="media/zh-Hans/desks.png" alt="工位与规则">

### 虚拟屏

为演示或共享创建独立桌面。符合条件的外接副屏还能试用虚拟 HiDPI 镜像。

<img width="100%" src="media/zh-Hans/virtual.png" alt="虚拟屏">

## 使用指南

[外接屏调亮度](https://panelpeak.pages.dev/zh-cn/guides/brightness/) · [放大字号，保留清晰度](https://panelpeak.pages.dev/zh-cn/guides/hidpi/) · [创建虚拟桌面](https://panelpeak.pages.dev/zh-cn/guides/virtual/) · [切错档位怎么恢复](https://panelpeak.pages.dev/zh-cn/guides/recovery/)

**切错档位怎么恢复** · 试用显示模式时，按 Esc 或点「撤回」。如果看不到画面，保持线材连接，等待 15 秒倒计时结束。 仍有可见菜单栏时，右键图标，选「找回屏幕」。在「诊断与恢复」核对识别结果和恢复记录，确认目标后再操作。 按住 Shift 启动应用可暂停自动化和硬件通道。倒计时只保护指定的显示配置，无法撤销显示器断电、切换输入源或拔线。必要时使用显示器实体按键。 确认画面正常后，在「快调」中点「恢复正常模式」。如果设置无法读取，请先恢复备份或导入有效设置。

## 下载与安装 PanelPeak

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [版本说明](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

把 ZIP 和校验文件放在同一文件夹。在该文件夹打开终端，运行下方命令。文件名旁应显示 OK。校验失败请停止安装。

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. 先核对下载来源与 SHA-256。更新前，导出设置，退出旧版并留一份旧版备份。
2. 解压 ZIP，把 PanelPeak 拖到「应用程序」。此版本缺少 Developer ID 签名与 Apple 公证，macOS 可能阻止打开。请先阅读 Apple 的安全说明，无法确认来源时请勿运行。 [Apple 安全说明](https://support.apple.com/zh-cn/102445)
3. 在菜单栏点小屏幕图标。先核对屏幕和可用档位，再决定是否开启试用。

按需授权。画中画与转送可能需要屏幕录制权限，部分按键功能需要辅助功能权限。软件音频处理需要 macOS 14.2 及兼容输出，控制中心扩展需要 macOS 26。

实体屏可选档位取决于系统和连接。虚拟 HiDPI 可为部分副屏补充选择。当前版本不会覆盖系统 EDID、写入显示器固件、强制 RGB 或 VRR，也不提供超出系统限制的 XDR 增亮。

<a id="license"></a>

## 购买与激活

**29 元买断 · 每台 Mac 一次付费**

在「购买与激活」点「免费试用 7 天」才开始计时，连续 168 小时。无自动续费。

1. 先用自己的显示器、线材和扩展坞试用。确定适合后，点「写购买邮件」，核对设备码后发送。
2. 等邮件回复付款方式。人工确认到账后，激活码将发回原邮箱。已付款请勿重复支付。
3. 在应用中粘贴完整激活码，点「激活」。验证在本机离线完成。请保留购买邮件和订单号。

试用结束保留设置，仍可恢复屏幕和停止任务。同机丢码或更换 Mac，请从「找回或换机」联系，提供原订单号。换机要先停用旧机，再由人工补发。

## 隐私说明

屏幕设置、工位、试用和激活记录保存在这台 Mac。设备码是 PanelPeak 专用的设备摘要，购买邮件模板不包含原始序列号。

只有你发送邮件，卖家才会收到发件地址和邮件内容。订单与设备绑定记录用于确认付款、补发与换机。请在原邮件里提出数据或订单问题。

[隐私说明](https://panelpeak.pages.dev/zh-cn/privacy/)

## 反馈问题

GitHub 反馈公开可见。请移除邮箱、设备码、订单、激活码与未脱敏的日志和截图。

[反馈问题](https://github.com/yh3434/PanelPeak/issues/new/choose)
