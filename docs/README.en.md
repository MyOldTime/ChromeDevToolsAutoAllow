<p align="center"><img src="../assets/app-1024.png" width="96" alt="ChromeDevToolsAutoAllow icon"></p>

<h1 align="center">ChromeDevToolsAutoAllow</h1>

<p align="center">Event-driven Windows x64 tray helper for Chrome's native remote-debugging consent dialog · Observe-only by default</p>

<p align="center">
  <a href="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/releases/latest"><img src="https://img.shields.io/github/v/release/MyOldTime/ChromeDevToolsAutoAllow" alt="Release"></a>
  <a href="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/actions/workflows/ci.yml"><img src="https://github.com/MyOldTime/ChromeDevToolsAutoAllow/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6" alt="Windows x64">
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-512BD4" alt=".NET Framework 4.8">
  <a href="../LICENSE"><img src="https://img.shields.io/github/license/MyOldTime/ChromeDevToolsAutoAllow" alt="MIT License"></a>
</p>

<p align="center">
  <a href="../README.md">中文</a> ·
  <a href="USER_GUIDE.md">User Guide</a> ·
  <a href="DEVELOPMENT.md">Development</a> ·
  <a href="../SECURITY.md">Security</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

---

## Why it exists

When connecting to an existing browser session via Chrome DevTools MCP (`--autoConnect`), Chrome displays a native **"Allow remote debugging?"** security dialog (see [Chrome's session debugging guide](https://developer.chrome.com/blog/chrome-devtools-mcp-debug-your-browser-session)). During iterative debugging, repeatedly switching back to Chrome to click **Allow** interrupts your flow.

**ChromeDevToolsAutoAllow** is a small C# tray utility that detects and optionally invokes that native consent dialog once you explicitly enable automatic mode. It targets only Chrome's native debugging prompt (never webpage logins, cookie banners, or site permissions), and does not configure, start, or replace an MCP server.

## Quick start

1. Download the latest `ChromeDevToolsAutoAllow-v*-windows-x64.zip` from [Releases](https://github.com/MyOldTime/ChromeDevToolsAutoAllow/releases/latest).
2. Extract to a writable folder and run `ChromeDevToolsAutoAllow.exe` (Windows x64, .NET Framework 4.8; portable, no installer, no startup task, no elevation).
3. It starts in **observe-only** mode. Right-click the tray icon to arm **10-minute** or **persistent** auto-allow, inspect status/logs, or stop immediately.

> [!WARNING]
> Chrome's consent dialog does not reliably identify the requesting client. When automatic mode is enabled, matching debugging requests from other local processes may also be approved. **Use only in local development environments you control and trust.**

## Features

- **Event-driven & memory-safe**: Uses `SetWinEventHook` and a dedicated MTA thread backed by native COM UIA3 (`CUIAutomation` + `CacheRequest`) with deterministic COM cleanup—no periodic window polling and no native UIA heap growth.
- **Strict verification & webpage isolation**: Checks the target `chrome.exe` path, native window class, bilingual title/warning text, and paired `Allow` / `Cancel` buttons while pruning `Document` and renderer nodes to prevent webpage ARIA spoofing.
- **Three operating modes**: Observe-only by default; 10-minute temporary lease; or saved persistent preference (`settings.ini`, bound to the exact Chrome executable path).
- **Per-button dedup without input fallback**: Deduplicates by process and UIA `RuntimeId` with a single `InvokePattern` call—never retries or falls back to synthetic mouse/keyboard input.
- **Bounded post-invoke checks**: Runs read-only checks after invocation and disarms automatic mode for manual handling if the outcome is unconfirmed.
- **Standalone binary**: Embedded multi-resolution app/tray icons with zero NuGet dependencies.

![Icon preview](../assets/icon-preview.png)

## Build & test

From the repository root in Windows PowerShell (uses the built-in .NET Framework C# compiler; no .NET SDK required):

```powershell
.\scripts\build.ps1
.\scripts\test.ps1 -UnitOnly
.\scripts\test.ps1
.\scripts\release.ps1 -IncludeSource
```

- `v1.1.0` passed all **155** local checks, including **86** CI-safe unit checks and cross-process WinForms/WPF fixture tests (plus a 120-iteration COM UIA3 memory-stability check). Tests never interact with a real Chrome prompt.
- Previously, `v1.0.1` succeeded across 3 consecutive connections with Chrome 156.0.8078.80 and Chrome DevTools MCP 1.12.0 (`--autoConnect` / `list_pages`); live Chrome authorization was not re-run for `v1.1.0`.

## Security boundaries & limits

- `INVOKE_RETURNED` and `DIALOG_DISMISSED` only record that the API returned or the dialog disappeared; neither proves authorization success or MCP connectivity.
- A single run stops defensively after **256** distinct invocation attempts. Exiting the tray app does not revoke an active Chrome debugging session.
- Chrome UI/copy changes or an unresponsive UIA provider can prevent detection or require manual confirmation.
- Shares the legacy `Local\ChromeConsentGuard.Observer.v1` single-instance mutex; exit any running `ChromeConsentGuard` tray instance before launching.

## License

Released under the [MIT License](../LICENSE). See [v1.1.0 release notes](releases/v1.1.0.md) and [contributing guide](../CONTRIBUTING.md). Not affiliated with Google or Chrome DevTools MCP; icons are original artwork.
