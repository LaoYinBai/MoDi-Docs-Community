# 桌面端社区移植参考（以官方 `windows/` 为基准 → macOS / Linux）

本文面向希望将 **墨堤（MoDi）NextCore 2.0** 移植至 **macOS（Apple Silicon / Intel）** 或 **Linux（x64 / arm64）** 的社区开发者，以官方主线 [`windows/`](https://github.com/LaoYinBai/MoDi-Connect/tree/main/windows) 为架构基准，明确哪些 `.NET 10 + Avalonia 12` 模块可直接跨平台复用，哪些 Windows 专属层需要按平台替换。

---

## 1. 架构复用策略：优先复用 `.NET 10` 共享核心与 Avalonia UI

官方桌面端基于 **.NET 10** 与 **Avalonia 12** 构建，已通过 `MoDi.Architecture.Tests` 将**纯平台无关核心**与 **Windows 平台实现**物理拆分为独立 `.csproj`：

- **推荐路径**：在遵循依赖隔离红线的前提下，直接复用 `windows/` 中全部 `net10.0` 纯托管工程（与 `MoDi.Presentation` Avalonia 界面），仅为 macOS / Linux 补充对等的平台实现工程（如 `*.MacOS` / `*.Linux`）与桌面入口；若采用原生技术栈（如 macOS Swift / Linux Rust+GTK），也可在应用仓顶层建立平级目录 `macos/` 或 `linux/`，共享根目录 `third_party/modi-protocol/`、`scripts/architecture/` 与 `version.json`。

---

## 2. `windows/MoDi.slnx` 模块复用与平台替换对照表

### A. 零 Windows API、可直接跨平台复用的核心模块（`TargetFramework = net10.0`）

| 现有工程 | 职责 | macOS / Linux 复用度 |
| :--- | :--- | :--- |
| `MoDi.App.Contracts` | 公共插件 SDK（`0.1.30`）、连接/状态/业务契约 | **100% 直接复用** |
| `MoDi.Runtime` & `MoDi.Plugin.Hosting` | NextCore 2.0 微内核、资源作用域、可回收 `AssemblyLoadContext` 宿主与包校验 | **100% 直接复用** |
| `MoDi.Peers` / `MoDi.Sessions` / `MoDi.State` | 发现事实、会话状态机与原子状态持久化（含损坏隔离重置） | **100% 直接复用** |
| `MoDi.Protocol.Adapter` | 预编译协议二进制的托管封装与状态驱动 | **托管逻辑直接复用**（需配对对应 OS 原生协议库） |
| `MoDi.Transports.{Lan,P2p,Bluetooth,Usb}` | 四条链路的平台无关契约与通用协议适配 | **100% 直接复用** |
| `MoDi.Plugins.Audio` & `MoDi.Plugins.Audio.Business` | Opus 解码、JitterBuffer、FEC 与音频业务编排 | **100% 直接复用** |
| `MoDi.Ui.Avalonia.Contracts` & `MoDi.Presentation` | Avalonia 12 UI 契约与跨平台界面层 | **直接复用**（仅需微调字体回退与系统窗口修饰） |
| `MoDi.Architecture.Tests` 及各核心 `*.Tests` | 依赖隔离红线与核心行为回归测试 | **直接复用** |

### B. 必须按平台替换的 Windows 专属适配层（`net10.0-windows10.0.19041.0`）

| Windows 专属工程 / 能力 | Windows 当前实现 | macOS 移植目标 | Linux 移植目标 |
| :--- | :--- | :--- | :--- |
| `MoDi.Plugins.Audio.Windows` | `NAudio` / WASAPI 音频播放与虚拟麦克风（可选 VB-CABLE） | CoreAudio (`AudioQueue` / `AudioUnit`) + 可选虚拟音频驱动（如 BlackHole，由用户自行安装） | PipeWire / PulseAudio 输出 + 原生 `pw-loopback` / `module-null-sink` 虚拟麦克风源 |
| `MoDi.Transports.Lan.Windows` | Windows 网卡枚举与 mDNS（`Makaretu.Dns`） | `nw_browser` / Bonjour（或跨平台 mDNS + `NetworkInterface` 网卡过滤） | Avahi / D-Bus（或跨平台 mDNS + 多网卡过滤） |
| `MoDi.Transports.Bluetooth.Windows` | `InTheHand.Net.Bluetooth` / WinRT 蓝牙栈 | `IOBluetooth` RFCOMM 通道适配 | BlueZ（D-Bus / RFCOMM Socket） |
| `MoDi.Transports.P2p.Windows` | Windows Wi-Fi Direct WinRT API | macOS 无公开通用 Wi-Fi Direct 对等 API 时，按正交能力**显式申报不可用** | `wpa_supplicant` P2P D-Bus（若目标发行版不可用则显式申报不可用） |
| `MoDi.Transports.Usb.Windows` | 仅调用应用安装目录私有的 `tools/adb/adb.exe`（禁污染系统 `PATH`） | 应用包内私有 `tools/adb/adb`（macOS platform-tools），同隔离策略 | 应用目录私有 `tools/adb/adb`（Linux platform-tools）+ `udev` 规则说明 |
| 本地密钥保护与数据目录 | `System.Security.Cryptography.ProtectedData`（DPAPI）+ `%LocalAppData%\MoDi` | macOS Keychain Services + `~/Library/Application Support/MoDi` | `libsecret` / Secret Service（无桌面密钥环时降级为 `0600` 受限权限文件并明示）+ `$XDG_DATA_HOME/modi` |
| `MoDi.Desktop` 宿主入口与打包 | 自包含 `win-x64` + 社区打包脚本 | `.app` Bundle / `.dmg`（签名与公证按社区自行配置） | `AppImage` / `.tar.gz` / `.deb`（不硬编码本机路径） |

---

## 3. 协议二进制、插件宿主与运行时红线

1. **协议原生二进制前置边界**：
   - 应用仓不内嵌协议核心源码。当前公开仓 `third_party/modi-protocol/` 锁定的是已获准分发的 `0.1.1` 制品；macOS（`osx-arm64` / `osx-x64` `.dylib`）与 Linux（`linux-x64` / `linux-arm64` `.so`）原生协议二进制需以协议项目正式签发的批准制品为准，严禁私造明文协议回退。
2. **可回收插件加载器（`AssemblyLoadContext`）与安全边界**：
   - 保持外部托管插件在独立可回收 `AssemblyLoadContext` 中运行，热停用后释放全部宿主强引用并可通过 GC 物理回收回归测试（参考 `MoDi.Runtime.Tests` 现有回收用例）。
   - 严禁向用户宣称托管 `AssemblyLoadContext` 构成针对恶意原生代码的操作系统级安全沙箱。
3. **四链路正交与进程隔离**：
   - `Lan`、`P2p`、`Bluetooth`、`Usb` 禁止互相引用；除 `Usb` 平台适配层调用应用私有 `adb` 外，其他传输层禁止拉起外部进程。
   - 生产路径禁止 `async void`（UI 事件处理除外）与丢弃生命周期的 `_ = SomeAsync()`。
4. **受控 `stop → start` 传输切换**：
   - 链路或音频设备切换必须先停止并释放旧资源作用域，再启动新链路；严禁私自做无协议验证的并行预连接。

---

## 4. 移植验收门禁

1. **架构红线全绿**：运行 `dotnet test windows/MoDi.Architecture.Tests/MoDi.Architecture.Tests.csproj -c Release`（或对等平台边界测试），确保跨层与四链路正交规则 0 违规。
2. **共享向量一致性**：运行 `pwsh -NoProfile -File scripts/architecture/Test-ConnectivityModelVectors.ps1`，确保连接状态机与版本范围解析同双端基线 100% 一致。
3. **捆绑私有 ADB 隔离**：USB 链路仅调用应用私有 `tools/adb/adb`，不得修改系统 `PATH` 或依赖宿主全局安装。
4. **许可证与仓库卫生**：运行 `scripts/license/Verify-RepositoryLicenses.ps1`、`scripts/repository/Test-RepositoryBinaryHygiene.ps1` 与 `scripts/repository/Test-CommunityNegativeTraces.ps1` 全部通过（0 违规、0 未映射）。
