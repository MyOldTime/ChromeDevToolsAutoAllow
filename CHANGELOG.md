# Changelog

## [1.1.0] - 2026-12-02

- 彻底修复长期运行后 Windows 原生 `UIAutomationCore.dll` 堆内存持续增长的问题：将托管 `.NET Framework` `UIAutomationClient`（`System.Windows.Automation`）替换为原生 COM UIA3（`CUIAutomation` / `IUIAutomation`），配合 `IUIAutomationCacheRequest` 批量缓存属性与 `Marshal.FinalReleaseComObject` 确定性释放所有 COM 元素，移除生产程序对 `UIAutomationClient`、`UIAutomationTypes` 与 `WindowsBase` 的依赖。
- 优化事件过滤与进程校验：对 `EVENT_OBJECT_NAMECHANGE`（`0x800C`）先通过顶层窗口标题匹配筛选，避免日常切换 Chrome 标签页或网页标题变动触发全树 UIA 扫描；前台切换（`0x0003`）改为单次检查；进程路径校验改用 `QueryFullProcessImageNameW` 替代 `Process.MainModule` 全模块枚举。
- 新增零旧版 UIA/WPF 程序集依赖检查、事件过滤单元测试及 120 次跨进程 UIA 内存稳定性回归测试（Windows x64 完整 suite **155/155**，其中单元测试 **86/86**）。

## [1.0.1] - 2026-11-04

- 2026-11-05 修订后重新发布。托盘状态标题、启动提示和重复启动提示统一从应用程序集读取版本号。
- 修复 Chrome 远程调试弹窗已被识别、“允许”按钮已启用，但过早调用被 Chrome 忽略的问题。
- 自动模式会等待 Windows 双击间隔加 250 毫秒，再次核对进程、弹窗和按钮，然后调用一次。`WAIT_BEFORE_INVOKE` 日志记录本次等待时长。

## [1.0.0] - 2026-10-16

首次以 **ChromeDevToolsAutoAllow** 名称发布，来源为 ChromeConsentGuard v1.2.1。

### Included

- 事件式 Chrome 原生远程调试弹窗识别、专用 UIA 工作线程与托盘界面。
- 默认仅检测、临时和持久化模式、去重与保护性停止。
- 有限结果校验，明确区分接口返回、弹窗消失和未确认结果。
- 原创海军蓝 / 薄荷青应用图标，以及透明底小尺寸托盘图标。

### Repository and release engineering

- 统一项目、命名空间、EXE、资源及版本元数据。
- 生产程序和测试程序分离；生产 EXE 不包含模拟窗体及测试专用入口。
- 提供解决方案、项目文件、构建与打包脚本、CI 和标签发布工作流。
- 添加中文 / 英文文档、MIT 许可证、贡献指南和安全说明。
- 忽略个人设置、日志、凭证、构建产物及历史开发材料。
- 保留旧版单实例互斥锁兼容，避免新旧程序同时监听并操作。

### Known limitations

真实授权行为受 Chrome / Windows UIA 影响；不保证所有版本可用。
现有一次真实连接记录不等于长期自动授权可靠性验证。
