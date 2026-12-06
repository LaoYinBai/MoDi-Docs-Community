# 插件 SDK 开发入口（本地候选，未发布）

这是公开开发入口的本地候选稿。当前正式版没有因此获得插件安装 UI，SDK/模板尚未公开发布；不要从正式 main 猜测候选文件已经存在。
取得获准的候选源码或 SDK 后，使用应用仓库 `examples/plugins/README.md` 中的完整构建、离线打包与实际测试宿主步骤。
该入口不需要开发者机器的私有路径、凭据、发布工具或协议核心源码。

## 身份与支持范围

- 应用 Version/Build：`version.json`。插件 API/SDK：独立的 `plugin-api.props`；双方都从此派生包元数据。
- Windows：`MoDi.Plugin.Sdk`，程序集技术身份仍为 `MoDi.App.Contracts`，当前候选框架 net10.0。
- Android：`com.modi.connect:modi-plugin-sdk`，JVM17/Kotlin2.1.0，插件载荷是独立 DEX JAR；宿主提供唯一 SDK/Kotlin/协程运行时。
- API、包版本、ABI epoch、manifest schema、App 与协议版本互不等同。兼容表达式按有界 NPM-style 范围处理；预发布不被普通 `*` 自动接受。
- 只承诺经过实际验证的候选面。其他框架、R8/原生库和 Android 版本组合未验即不承诺；稳定承诺必须等待后续消费者与兼容验收。

## 三类样例

1. **local**：本地业务无需 Peer/Session；每个实例通过 `IResourceScope` 登记工作与清理，不接触共享连接所有权。
2. **provider**：按清单声明 `providedServices`，用 `IServicePublisher` 提供服务，消费者只拿自己的 `IServiceLease`。角色声明不能自封官方核心。
3. **peer**：可编译和打包的多端业务骨架（支持 `IChannelFactory` 通用通道与可选 `allowedProviders` 受限链路策略）；在协议准入前明确拒绝 Start，不虚构认证、Channel 或报文，不向未知设备发连接请求。

`deployment` 单/多端声明与运行 local/peer scope 正交。依赖/权限/远端要求是声明，不是自动取得授权或替用户同意安装。
已验证同步控制服务；异步/流式任意服务契约不是当前支持面。插件的异步业务工作通过 owner scope 管理。

## 运行与失败

保持 Stop → 等待自有资源实际清理 → Start。StopFailed/清理不明时不得重载或启动替代者。
释放自己的 lease 不等于关闭共享物理连接。过期 load/owner 的服务句柄必须被拒绝。
传输插件实现变更需要重启；不能按普通业务插件热卸载。官方核心的保护由受信产品组成控制，不是 UI 开关或 manifest 自报。

离线 ZIP 必须包含准确的清单、大小和 SHA256；安全的 GitHub/npm 来源解析不等于执行 npm scripts 或任意安装程序。
安装库存、持久数据、资源所有权和生命周期隔离始终保留，不会因为审查“未发现已知风险”就关闭。
风险检查只表达实际覆盖范围，**不证明绝对安全**。同进程 ALC/Dex 不是恶意代码安全沙箱，也不保证任意原生崩溃不影响宿主。

包内遵循现有仓库 LICENSE，不在此改变授权或承诺任意第三方许可兼容。
远端 SDK/文档公开、社区从零获取以及任意插件的产品 UI 安装是独立准入事项；本地自编样例通过不替代这些证据。
