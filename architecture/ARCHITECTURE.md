# 墨堤公开架构概览

本文描述公开应用仓库中已经存在的主要结构，不承诺尚未交付的功能，也不公开内部发布和协议演进细节。

## 仓库职责

[MoDi-Connect](https://github.com/LaoYinBai/MoDi-Connect) 是 Windows 与 Android 应用源码的开发真源，包含应用代码、公开构建脚本、版本配置和架构门禁。社区版由该仓库的 GitHub Releases 发布，不包含官方自动更新服务。

协议核心、官网、驱动和官方发行工具各自独立维护。应用仓库只引用允许再分发且经过校验的协议制品；贡献不得把协议核心源码、私有凭据或官方发布实现提交到公开仓库。

## 双端结构

### Windows

- `windows/MoDi.App.Contracts/`：平台无关契约、状态与连接抽象。
- `windows/MoDi.Presentation/`：Avalonia 界面和交互状态。
- `windows/MoDi.Desktop/`：桌面组合根、平台服务、网络、音频和生命周期。
- `windows/*Tests/`：行为测试和架构边界测试。

### Android

- `android/app/src/main/java/com/modi/connect/core/`：核心契约与协议适配。
- `android/app/src/main/java/com/modi/connect/links/`：各传输链路实现。
- `android/app/src/main/java/com/modi/connect/ui/`：Compose 界面和面向 UI 的运行时入口。
- `android/app/src/test/`、`android/app/src/androidTest/`：本地与设备测试。

### 双端共享资源

- `content/`：双端共享的公开内容资源。
- `third_party/`、`LICENSES/`：允许随应用分发的第三方制品与许可证。
- `scripts/`：版本、校验、仓库边界和构建辅助脚本。

## 连接职责边界

双端使用一致的 Transport、Session 和 Channel 概念组织连接能力。当前正式产品仍以单个活动目标和音频主通道为主要行为；抽象存在不等于多设备、多会话能力已经对外开放。

设备发现与主动连接必须分离：发现候选设备可以是自动且无侵入的；只有用户明确选择、扫码确认或已确认的可信重连目标才能进入主动连接。不得通过逐个试连附近设备来判断其是否属于墨堤。

LAN 和 Wi-Fi Direct 是主要链路，Bluetooth 与 USB 用于补充场景。修改某条链路时，应保持公共状态语义和其他链路行为不变，并为连接、断开和重连路径提供回归证据。

## 贡献边界

- UI 不应直接承担协议或传输实现。
- 平台服务通过现有契约接入，不跨层读取另一个平台的内部状态。
- 版本信息从应用仓库根目录的 `version.json` 派生，不在页面或打包脚本中另设人工版本号。
- 不把生成的 APK、EXE、ZIP、日志或本机凭据提交到源码历史。
- 涉及协议语义的修改必须先在协议项目中形成明确版本和兼容决定，再更新应用侧适配；应用仓库内不得自行改写协议核心。

内部路线图、运维手册和发布凭据不属于本公开架构文档的范围。
