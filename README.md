# 墨堤社区文档

这是墨堤面向社区公开的文档仓库，服务于使用者、贡献者和自行构建社区版的开发者。

- [公开架构概览](architecture/ARCHITECTURE.md)：双端模块、职责边界和贡献约束。
- [插件架构与本地 SDK 预览](plugins/README.md)：NextCore 2.0 微内核插件宿主能力、本地样例与预览期边界说明。
- [移动端社区移植参考（iOS / HarmonyOS）](porting/MOBILE-PORTING.md)：以官方 `android/` 为基准的移动端分层映射与验收规范。
- [桌面端社区移植参考（macOS / Linux）](porting/DESKTOP-PORTING.md)：以官方 `windows/` 为基准的跨平台模块复用与平台适配规范。
- [版本与社区发布规则](release/VERSIONING.md)：统一版本源、SemVer、Build 映射和 GitHub Release 约定。
- [安全策略](SECURITY.md)：漏洞私密披露通道与插件隔离边界声明。
- [应用源码](https://github.com/LaoYinBai/MoDi-Connect)：Windows 与 Android 应用的公开开发真源。

## 公开边界

本仓库只记录理解、构建和维护公开应用源码所必需的稳定事实。以下内容不在这里公开：

- 官方发行版的凭据、私有更新源和发布操作；
- 开发者本机路径、工具安装位置和环境变量；
- 未发布路线图、内部技术债、迁移台账和验收证据；
- 商业运营资料、专利材料和内部恢复资产；
- 协议核心源码及其内部演进设计。

社区文档与私密开发文档不是互相复制的镜像。这里负责社区可依赖的公开契约；私密文档负责内部开发、运维与发布现场。一个事实需要同时面向两类受众时，必须分别按边界改写，不能把私密内容原样同步到本仓库。

## 事实优先级

若文档与实现不一致，以应用仓库对应分支或 Tag 中的源码、构建配置和自动化测试为准，并通过 Issue 或 Pull Request 修正文档。历史 Release 的行为以对应 Tag 为准。
