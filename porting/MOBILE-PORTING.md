# 移动端社区移植参考（以官方 `android/` 为基准 → iOS / HarmonyOS）

本文面向希望将 **墨堤（MoDi）NextCore 2.0** 移植至 **iOS（Swift / SwiftUI）** 或 **HarmonyOS（ArkTS / N-API）** 的社区开发者，以官方主线 [`android/`](https://github.com/LaoYinBai/MoDi-Connect/tree/main/android) 为架构基准，给出目录落位、分层边界、协议与链路约束及验收标准。

---

## 1. 仓库目录落位约定

应用仓 [`LaoYinBai/MoDi-Connect`](https://github.com/LaoYinBai/MoDi-Connect) 采用**按平台顶层平铺的 Monorepo 结构**：

- 新增移动平台时，在仓库根目录与 `android/`、`windows/` 平级建立 `harmonyos/` 或 `ios/` 目录，无需另起一套协议绑定或连通性测试向量。
- 所有端共享根目录：
  - `version.json`（唯一产品版本与 Build 源，`schemaVersion: 2`）；
  - `plugin-api.props`（插件 SDK 版本与 ABI Epoch）；
  - `third_party/modi-protocol/`（获准再分发的预编译协议制品与法律声明）；
  - `scripts/architecture/`（跨端共享连通性状态与版本范围测试向量）。

---

## 2. 对照 `android/` 的核心分层映射

移植时须保持与 `android/` 一致的单向依赖方向：**`UI 壳` → `契约与状态` → `微内核 Runtime` → `Protocol Adapter` → `四链路独立传输` → `系统 API`**。

| 官方 `android/` 模块 | 职责与隔离红线 | iOS（Swift）映射建议 | HarmonyOS（ArkTS / N-API）映射建议 |
| :--- | :--- | :--- | :--- |
| `core-contracts` | 纯领域契约（`PeerId`、`SessionId`、`ChannelId`、`PluginManifest`、`IResourceScope`），零平台/UI 依赖 | 纯 Swift Package（无 UIKit / SwiftUI / Network 导入） | 纯 ArkTS / TypeScript 契约 HAR（无 `@kit.ArkUI` / 系统网络导入） |
| `core-runtime` | 最小微内核：插件生命周期、确定性子作用域资源清理、受控服务租约 | 独立 Runtime Package（Structured Concurrency + `TaskGroup`/确定性释放） | 独立 Runtime HAR（显式作用域清理与服务注册表） |
| `plugin-hosting` | 静态包清单解析、SHA-256 校验、版本范围兼容（`PluginVersionRange`） | 仅做包清单与内置/静态插件准入（遵守 iOS 禁动态下载可执行代码政策） | 清单校验与模块准入；动态扩展须遵守平台安全与签名规范 |
| `core-peers` / `core-sessions` / `core-state` | 发现事实、会话拓扑状态机、原子状态存储与损坏/断代目录隔离（`nextcore2.abandoned-*`） | 原子写入（`Data.write(.atomic)`）+ 独立子目录存储，隔离损坏文件 | `@kit.CoreFileKit` 临时文件替换落盘 + 独立状态目录 |
| `protocol-adapter` | 封装预编译 Sans-I/O 协议二进制，不向业务层泄漏原始报文/字节偏移 | C FFI / XCFramework 适配模块（仅此层接触协议 ABI） | N-API C++ 桥接模块（仅此层接触协议 C ABI） |
| `transport-{lan,p2p,bluetooth,usb}*` | **四链路严格正交**，禁止跨链路相互引用 | `NWBrowser` / Bonjour（LAN）、Multipeer/受限 P2P、ExternalAccessory/BLE 边界、USB 桥接 | `@kit.NetworkKit` mDNS（LAN）、Wi-Fi P2P、Bluetooth RFCOMM、HDC/Loopback USB |
| `audio-pipeline` / `audio-plugin` / `audio-platform-android` | 算法编码与平台采集解耦（Opus 纯编码层无平台依赖） | 纯音频管线 + `AVAudioEngine` / ReplayKit Broadcast Extension | 纯音频管线 + `@kit.AudioKit`（`AudioCapturer` / `OHAudio`） |
| `ui-client-contracts` → `ui-android-contracts` → `ui-official` / `app` | UI 仅经只读状态快照与命令契约访问后端，禁止直接操作 Socket 或协议 | SwiftUI View 层仅绑定 `ClientUiBackend` 协议 | ArkUI 页面仅订阅状态快照与命令接口 |

---

## 3. 协议二进制与连接语义红线

1. **禁止自行重造线协议或私加明文回退**：
   - 协议核心以预编译 Sans-I/O 二进制形式交付，客户端适配层只能调用获准协议制品，严禁自行实现旧版 `HELLO` 明文兼容或私有报文格式。
   - **前置条件说明**：当前公开仓 `third_party/modi-protocol/` 仅包含已获准分发的 JVM / .NET 目标制品（基线 `0.1.1`）。iOS（`arm64` XCFramework）与 HarmonyOS（`arm64-v8a` / `x86_64` N-API `.so`）原生协议二进制需待对应目标平台的获准预编译制品发布后再行接入；社区可先基于 `core-contracts` / `core-runtime` / 传输抽象与模拟测试向量推进上层结构搭建。
2. **发现 ≠ 信任**：
   - 局域网 mDNS 发现候选设备不得触发自动建链或试连探针；所有连接必须由用户显式点选、扫码确认或已确认的可信重连目标触发。
3. **四链路平台差异与诚实降级**：
   - 目标平台若因系统沙箱限制不支持某条物理链路（例如 iOS 无法直接使用标准 Android Wi-Fi Direct 或经典 Bluetooth RFCOMM），应按正交能力模型**显式声明该链路不可用**，不得静默伪造连接状态。
4. **受控切换语义（`stop → start`）**：
   - 切换传输链路或音频路由时，必须先完整停止当前资源作用域并确认释放，再启动新链路，不得在无协议验证的情况下私自做并行预连接或声称“零中断热切”。

---

## 4. 音频采集与后台生命周期红线

对照 `android/app/.../NextCoreCaptureService.kt` 的设计原则：

- **禁止违规保活**：严禁使用无声音频循环播放、1 像素隐形窗口、互拉守护进程或无限后台唤醒保活。
- **租约绑定前台生命周期**：后台音频采集必须绑定到当前活跃业务实例的 `IResourceScope` 租约（对应 iOS Audio Background Mode / Broadcast Extension，或 HarmonyOS 声明式长时任务 `AUDIO_RECORDING`），业务停止时立即归还系统资源并停止后台任务。
- **不阻塞 UI 主线程**：严禁在主线程同步阻塞等待网络 I/O、文件锁或清理流程。

---

## 5. 移植验收清单

提交社区移植 PR 前，建议至少通过以下核验：

- [ ] **身份与状态语义对齐**：完整实现 `PeerId` / `SessionId` / `ChannelId` / `TransportId` 分离与 `Discovered → TargetConfirmed → Connecting → TransportConnected → Authenticated → Ready → ChannelActive → Closing / Recovering / Closed / Failed` 状态迁移。
- [ ] **共享测试向量 100% 通过**：复用应用仓 `scripts/architecture/` 中的连通性模型向量与 `nextcore2-version-range-vectors.tsv`（版本范围兼容向量）。
- [ ] **四链路零交叉依赖**：`Lan`、`P2p`、`Bluetooth`、`Usb` 各自独立模块，互相无导入；UI 层零直接 Socket / 协议二进制引用。
- [ ] **损坏与断代状态自愈**：状态文件损坏或半初始化目录存在时，自动隔离归档并安全重建，启动零崩溃。
- [ ] **合规与仓库卫生**：遵循应用仓 `LICENSE`（GPL-3.0-or-later），不在 Git 历史中提交编译产物或超大二进制文件，新增源码纳入 `license-map.v1.json` 校验。
