<p align="center">
  <a href="https://nearwork.regaing.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
      <img alt="NearWork" src="./assets/logo-light.png" width="380">
    </picture>
  </a>
</p>

<h3 align="center">事归其位，人得其所</h3>

<p align="center">
  <a href="https://nearwork.regaing.com"><img alt="下载" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Windows%20%7C%20macOS%20%7C%20Linux-5A1EF0?style=flat-square"></a>
  <img alt="版本" src="https://img.shields.io/badge/version-1.4.102-06B6D4?style=flat-square">
  <img alt="许可" src="https://img.shields.io/badge/license-proprietary-9B98A8?style=flat-square">
</p>

---

**NearWork 是一个在你的整台电脑上工作的桌面 AI 智能体。** 它对话、读写本地文件、执行命令、抓取网页、操作你已经在用的应用——而不是被关在一个窗口里。

> 本仓库是 NearWork 的公开主页：下载入口、更新日志与问题反馈。**不含产品源代码。**

<p align="center">
  <img alt="NearWork 桌面端界面" src="./assets/desktop_cn.png" width="880">
</p>

## 为什么是 NearWork

- **跑在你的机器上，不是浏览器标签页里。** 会话、技能、配置与知识库都保存在本机。离开电脑的网络流量只有下面「关于数据」一节列出的那几项。
- **模型自带。** 开箱支持 16 家供应商，也可为 OpenAI / Anthropic / Gemini 三种协议自定义 base URL。
- **78 个内置工具。** 文件读写、终端命令、网页抓取、浏览器自动化、OCR、图像生成、电脑操作——全部在同一个对话里调用。
- **用 MCP 扩展。** 任何 Model Context Protocol 服务都能接进来当工具源。
- **智能体不会下班。** 可以派出一支协作的团队，也可以把任务挂上定时，让它自己跑。
- **记忆留得住。** 项目级记忆与本地知识库跨会话保留。

## 开始使用

**桌面端**

在 **[nearwork.regaing.com](https://nearwork.regaing.com)** 下载，或从 **[Releases](https://github.com/regaing/nearwork/releases)** 直接取安装包——Windows 安装程序、macOS 版（Apple Silicon，.dmg / .zip）、以及 Linux 安装包（.deb）。

**命令行**

```bash
npm install -g @lingxi-agent/core
lingxi
```

## 相关链接

| 资源 | 链接 |
|---|---|
| 官网与下载 | [nearwork.regaing.com](https://nearwork.regaing.com) |
| 安装包 | [GitHub Releases](https://github.com/regaing/nearwork/releases) |
| 更新日志 | [CHANGELOG.md](./CHANGELOG.md) |
| 问题反馈与功能建议 | [Issues](https://github.com/regaing/nearwork/issues) |
| 安全策略 | [SECURITY.md](./SECURITY.md) |

## 关于数据

NearWork 把会话、技能、设置与知识库都存在你自己的磁盘上。网络访问只发生在这些场景：

- 请求**你**配置的模型供应商（用**你的** API Key，或用平台的计量中继）；
- 你主动触发的云端工具——网页搜索、网页抓取与 OCR 在开启时经由 NearWork 中继；
- 针对 `nearwork.regaing.com` 的账号与更新检查。

应用内没有接入第三方统计或崩溃上报 SDK。计量只发生在产生费用的地方：中继会记录它实际服务的 token、页数与音频秒数。

## 许可

专有软件，详见 [LICENSE](./LICENSE)。

<p align="center"><a href="./README.md">English →</a></p>
