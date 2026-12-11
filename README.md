<p align="center">
  <a href="https://nearwork.regaing.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
      <img alt="NearWork" src="./assets/logo-light.png" width="380">
    </picture>
  </a>
</p>

<h3 align="center">Every task in its place. You in yours.</h3>

<p align="center">
  <a href="https://nearwork.regaing.com"><img alt="Download" src="https://img.shields.io/badge/download-Windows%20%7C%20macOS%20%7C%20Linux-5A1EF0?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.102-06B6D4?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-proprietary-9B98A8?style=flat-square">
</p>

---

**NearWork is a desktop AI agent that works across your whole computer.** It chats, reads and writes your files, runs commands, browses the web and drives the apps you already use — instead of being boxed into a single window.

> This repository is the public home of NearWork: downloads, release notes and issue tracking. It does **not** contain the product source code.

<p align="center">
  <img alt="NearWork desktop app" src="./assets/desktop_en.png" width="880">
</p>

## Why NearWork

- **Runs on your machine, not in a browser tab.** Sessions, skills, configuration and the knowledge base are stored locally. The only traffic that leaves your computer is listed under [A note on data](#a-note-on-data).
- **Bring your own model.** 16 providers out of the box, plus custom base URLs for OpenAI-, Anthropic- and Gemini-compatible endpoints.
- **78 built-in tools.** File read/write, shell, web fetch, browser automation, OCR, image generation and computer use — all callable from a single conversation.
- **Extend it with MCP.** Any Model Context Protocol server can be plugged in as a tool source.
- **Agents that keep working.** Run coordinated teams of agents, or schedule a task and let it fire on its own.
- **Memory that persists.** Project-scoped memory and a local knowledge base survive across sessions.

## Get started

**Desktop**

Download at **[nearwork.regaing.com](https://nearwork.regaing.com)**, or grab the installers from **[Releases](https://github.com/regaing/nearwork/releases)** — Windows installer, macOS build (Apple Silicon, .dmg or .zip), and Linux package (.deb).

**CLI**

```bash
npm install -g @lingxi-agent/core
lingxi
```

## Resources

| Resource | Link |
|---|---|
| Website & download | [nearwork.regaing.com](https://nearwork.regaing.com) |
| Installers | [GitHub Releases](https://github.com/regaing/nearwork/releases) |
| Release notes | [CHANGELOG.md](./CHANGELOG.md) |
| Bug reports & feature requests | [Issues](https://github.com/regaing/nearwork/issues) |
| Security policy | [SECURITY.md](./SECURITY.md) |

## A note on data

NearWork stores your sessions, skills, settings and knowledge base on your own disk. Network traffic is limited to:

- requests to the model provider **you** configure (with **your** API key, or the platform's metered relay),
- optional cloud tools that you trigger explicitly — web search, web fetch and OCR go through the NearWork relay when enabled,
- account and update checks against `nearwork.regaing.com`.

We don't run third-party analytics or crash-reporting SDKs in the app. Metering exists only where it bills: the relay records the tokens, pages and audio seconds it actually serves.

## License

Proprietary. See [LICENSE](./LICENSE).

<p align="center"><a href="./README.zh-CN.md">中文说明 →</a></p>
