# Eyo

[English](README.md) · **简体中文**

**Eyo 是一款能在手机和平板上帮你完成任务的 AI 助手。**

Agent 和本机工具在你的设备上运行，模型由你选择，可以用本地模型，也可以接在线服务。让 Eyo 查资料、处理文件或运行脚本，你可以在同一个对话里看进度、打开产物。

[下载 Android 版](https://github.com/ririv/Eyo/releases/latest)

![iPhone 上的 ECharts 交互图表和数学公式](demos/media/eyo-iphone.png)

![iPad 上带任务侧栏和 SVG 图解的宽屏工作台](demos/media/eyo-ipad.png)

## 可以拿它做什么

- **看懂一组数据。**「把这七天的电表读数画出来，哪天用电量异常？」在对话里探索 ECharts 交互图表，也可以让 Eyo 用 SVG 画一张图解。
- **算出一个实际结果。**「算一下这台取暖器一个月要花多少电费，写出公式。」公式会正常排版，需要时可以复制 LaTeX 源码。
- **处理自己的文件。**「按月份汇总这个 CSV，另存一份结果。」Eyo 可以运行脚本，再把生成的文件交给你。

## 开始使用

1. 从 [Releases](https://github.com/ririv/Eyo/releases/latest) 下载并安装 `Eyo-arm64-v8a.apk`，需要 ARM64 设备和 Android 8.0 或更高版本。
2. 打开**设置 → 模型**，登录 ChatGPT 或配置 API 服务商。Eyo 不内置模型，使用你选择的模型服务。
3. 新建任务，试着附上一份有日期列和数值列的 CSV，然后说：

   > 把这份 CSV 按月份汇总，画一张图，再把汇总结果保存成新的 CSV。

   图表和新文件都能在对话里打开。这个任务不需要开启手机操控，也不需要配置 Termux。

## Android

- **手机操控。** 完成设置并授予相应权限后，Eyo 可以读取屏幕、点按控件和输入文字。只用工作台时可以不开启。
- **Termux 集成。** 连接另行安装的 Termux 后，可以在 Eyo 的任务中运行以下软件：
  - **Termux 软件。** 运行 Termux 中安装的命令行工具和脚本。
  - **通过 Wine 运行 Windows 软件。** 在 Termux 中配置兼容的 Wine 环境后，可以运行受支持的 Windows 程序。Eyo 不内置 Wine。
  - **Linux 图形软件。** 配置 Termux 的图形环境后，可以在 Eyo 副屏打开和操作 Linux 桌面应用。
- **在手机上运行 Godot 工程。** 打开兼容的 Godot 4 项目，在 Eyo 里启动预览并试玩。比如让 Eyo 调整操作手感，然后重新运行看效果。
- **操作内置浏览器。** 让 Eyo 打开网页、阅读内容或操作页面控件。例如，给它三个产品链接，让它做一份附来源的对比。

## iOS 与 iPadOS

Eyo 支持 iPhone 和 iPad，iPad 上有宽屏工作台。iOS 和 iPadOS 版暂未公开发布，计划在未来几天通过 TestFlight 开启测试，敬请期待！

## 隐私与风险提示

Eyo 在设备上运行。使用在线模型或联网工具时，相关请求会发送给对应服务。

AI 可能出错，命令和手机操控可能影响真实文件和账号。请先核对再批准敏感操作，并备份重要文件。担保和责任限制见 [LICENSE](LICENSE) 第 7、8 条。

## 开源计划

我们正在整理代码，接下来会陆续开源 Eyo 的各个组件。

## 基于 Codex 构建

Eyo 基于 [OpenAI Codex 开源项目](https://github.com/openai/codex)独立开发，不是官方 Codex 应用，不隶属于 OpenAI，也未获得其背书。
