# 墨堤版本与社区发布规则

本文只描述公开应用源码和 GitHub 社区版 Release 的稳定规则。官方发行版的更新源、凭据和操作步骤不在公开文档中维护。

## 唯一版本源

应用仓库根目录的 `version.json` 是产品版本和 Build 的唯一人工来源：

```json
{
  "schemaVersion": 2,
  "version": "1.0.6",
  "build": 18
}
```

示例值会随开发推进；实际版本始终以对应 Commit 中的文件内容为准。普通 Debug 构建不会自动递增 Build。

在应用仓库根目录可使用统一脚本查看和修改版本：

```powershell
pwsh ./scripts/version.ps1 show
pwsh ./scripts/version.ps1 set-version 1.1.0-beta.1
pwsh ./scripts/version.ps1 bump-build
pwsh ./scripts/version.ps1 verify -RequireGit
```

正式发布前应先提交版本变更，并确保 Build 单调递增且工作树干净。

## ProductVersion、Build 与 Commit

- ProductVersion：面向用户和 Release 的 SemVer，例如 `1.1.0`、`1.2.0-beta.1` 或 `1.2.0-rc.1`。
- Build：单调递增整数，用于平台升级判断和内部追踪；不作为普通用户界面的产品版本后缀。
- Commit：构建时从 Git 注入，用于把产物追溯到准确源码状态。非 Git 环境可退化为 `unknown`，正式发布必须能取得有效 Commit。

Android 将 ProductVersion 映射到 `versionName`，将 Build 映射到 `versionCode`。Windows 使用合法的数值程序集版本，同时把完整 SemVer、Build 和 Commit 写入 informational version 元数据。

## SemVer 与渠道

支持三段式正式版本以及 `beta.N`、`rc.N` 预发布版本，可解析可选的 `v` Tag 前缀。比较必须遵守 SemVer 数值顺序，不能使用普通字符串比较。例如：

```text
1.9.0 < 1.10.0
1.1.0-beta.9 < 1.1.0-beta.10
1.1.0-beta.10 < 1.1.0-rc.1 < 1.1.0
```

版本身份由 ProductVersion 决定：无预发布段的是 Stable，`beta.N` 和 `rc.N` 是 Pre-release。更新偏好不能改变已安装包的版本身份，任何候选都必须严格高于当前版本，禁止自动降级。

## GitHub 社区版 Release

正式版使用 `v{ProductVersion}` Tag 并发布为普通 Release；Beta 或 RC 使用相同 Tag 规则并标记为 Pre-release。社区 Release 的机器可识别 Asset 角色保持稳定：

```text
MoDi-Windows-x64-{ProductVersion}.exe
MoDi-Android-{ProductVersion}.apk
```

每个安装包同时发布对应的 `.sha256` 文件。Tag、双端 ProductVersion 和 Asset 文件名中的版本必须一致。GitHub 自动生成的 Source code 压缩包不是 Windows 或 Android 安装包。

社区版不包含官方自动更新入口；使用者通过 GitHub Releases 获取新版。官方发行服务与社区源码同源，但其打包、更新和支持流程由独立的私有运维文档管理。
