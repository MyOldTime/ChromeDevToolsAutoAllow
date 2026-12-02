<p align="center"><img src="assets/app-1024.png" width="96" alt="ChromeDevToolsAutoAllow icon"></p>

<h1 align="center">ChromeDevToolsAutoAllow</h1>

<p align="center">Windows 上的 Chrome 远程调试授权辅助工具 · 事件驱动 · 托盘常驻 · 默认仅检测</p>

<p align="center">
  <a href="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/releases/latest"><img src="https://img.shields.io/github/v/release/MyOldTime/ChromeDevToolsAutoAllow" alt="Release"></a>
  <a href="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/actions/workflows/ci.yml"><img src="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6" alt="Windows x64">
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-512BD4" alt=".NET Framework 4.8">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/MyOldTime/ChromeDevToolsAutoAllow" alt="MIT License"></a>
</p>

<p align="center">
  <a href="docs/README.en.md">English</a> ·
  <a href="docs/USER_GUIDE.md">使用说明</a> ·
  <a href="docs/DEVELOPMENT.md">构建与测试</a> ·
  <a href="SECURITY.md">安全边界</a> ·
  <a href="CHANGELOG.md">更新记录</a>
</p>

---

## 背景与用途

使用 Chrome DevTools MCP 通过 `--autoConnect` 连接已打开的浏览器会话时，Chrome 会弹出原生的“要允许远程调试吗？ / Allow remote debugging?”安全确认框（详见 [Chrome 官方说明](https://developer.chrome.com/blog/chrome-devtools-mcp-debug-your-browser-session)）。反复重连或连续调试时，每次都要切回 Chrome 手动点击“允许”容易打断工作流。

**ChromeDevToolsAutoAllow** 是一个轻量的 C# 托盘小工具，用于在用户显式开启自动模式后识别并点击这一原生授权框。它仅面向 Chrome 原生远程调试弹窗（不处理网页内的登录、Cookie 或权限提示），也不会配置、启动或替代 MCP 服务。

## 快速开始

1. 从 [Releases](https://github.com/MyOldTime/ChromeDevToolsAutoAllow/releases/latest) 下载最新的 `ChromeDevToolsAutoAllow-v*-windows-x64.zip`。
2. 解压到有写权限的目录，直接运行 `ChromeDevToolsAutoAllow.exe`（Windows x64 / .NET Framework 4.8，免安装、无开机自启、无需提权）。
3. 程序默认**仅检测、不点击**；右键系统托盘图标可按需开启 **10 分钟临时自动允许** 或 **永久自动允许**，也可随时停止或查看状态与日志。

> [!WARNING]
> Chrome 授权弹窗本身不提供可验证的请求者身份，开启自动模式后，其他本机程序发起的同类远程调试请求也可能被允许。**请仅在你完全控制且信任的本机开发环境中使用。**

## 主要特性

- **低开销事件驱动**：基于 `SetWinEventHook` 监听窗口事件，后台专用 MTA 线程通过原生 COM UIA3（`CUIAutomation` + `CacheRequest`）读取授权框并确定性释放 COM 引用，无后台定时轮询、无原生内存持续累积。
- **严格校验与网页隔离**：校验目标 `chrome.exe` 路径、原生窗口类名、中英文完整标题与警示文案，以及成对的 `允许 / 取消`（`Allow / Cancel`）按钮；遇到网页 `Document` 或渲染宿主节点立即剪枝，防范网页 ARIA 伪造弹窗。
- **三种运行模式**：默认仅检测；可选 10 分钟临时模式（到期自动失效）或永久模式（写入同目录 `settings.ini`，重启后仅针对同一 Chrome 路径恢复）。
- **单按钮去重与无兜底点击**：同一弹窗按进程与 UIA `RuntimeId` 去重，绝不重复触发，也不使用鼠标移动或模拟按键兜底。
- **调用后只读核验**：触发按钮后执行有限只读检查；若弹窗未按预期消失或无法读取状态，立即停止自动模式并提示手动处理。
- **绿色单文件运行**：内嵌原创多尺寸 EXE 与透明托盘图标，零 NuGet 外部依赖。

![图标预览](assets/icon-preview.png)

## 从源码构建与测试

在 Windows PowerShell 中进入仓库根目录即可使用系统自带的 .NET Framework 编译器直接构建（无需安装 .NET SDK）：

```powershell
.\scripts\build.ps1
.\scripts\test.ps1 -UnitOnly
.\scripts\test.ps1
```

- 编译产物位于 `outputs/build/`；IDE 开发可打开 `ChromeDevToolsAutoAllow.sln`。
- `v1.1.0` 本地通过全部 **155 项**检查（包含 **86 项** CI 非交互单元测试，以及跨进程模拟窗体集成测试与 120 次 COM UIA3 内存稳定性回归检查）；测试全程仅操作本地模拟窗体，**不触碰真实 Chrome 授权**。
- 此前 `v1.0.1` 已在独立 Chrome 156.0.8078.80 测试配置下通过 Chrome DevTools MCP 1.12.0（`--autoConnect`）连续 3 次连接验证；`v1.1.0` 本轮未在真实 Chrome 环境中重复联调。

## 安全边界与已知限制

- 日志或状态中的 `INVOKE_RETURNED` 与 `DIALOG_DISMISSED` 仅表示接口已返回或原弹窗已消失，**不代表授权一定成功或 MCP 已连接**。
- 为防止异常死循环，单次运行最多尝试 **256 个**不同按钮，达到上限后自动保护性暂停；退出程序不会撤销 Chrome 已建立的调试连接。
- Chrome 原生弹窗文案、UI 结构或语言变化，以及外部 UIA 提供方响应卡顿，均可能导致识别失败或有限等待后转入手动处理。
- 与前身 `ChromeConsentGuard` 共用单实例互斥锁（`Local\ChromeConsentGuard.Observer.v1`）；若旧版正在运行，请先从托盘退出后再启动新版。

## 仓库结构

```text
src/ChromeDevToolsAutoAllow/          应用源码与项目配置
tests/ChromeDevToolsAutoAllow.Tests/  独立测试程序与跨进程模拟窗体
assets/                               应用图标、托盘图标与预览图
tools/                                原创图标生成工具
scripts/                              构建、测试、图标与发布打包脚本
docs/                                 使用说明、开发文档、发布说明
.github/                              CI 与标签自动发布工作流
```

## 发布与协议

推送与 `VERSION` 一致的 `v*` 标签会自动触发 GitHub Release 发布流程，也可本地执行 `.\scripts\release.ps1 -IncludeSource` 生成 Windows 运行包、干净源码包与 SHA-256 校验清单（详见 [发布流程](docs/RELEASING.md)）。

本项目基于 [MIT](LICENSE) 协议开源，不隶属于 Google 或 Chrome DevTools MCP；仓库内图标为项目原创资源。
