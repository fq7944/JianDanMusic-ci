# JianDanMusic-ci

构建配置仓库。为 iOS 工程生成未签名的 `.ipa` 构建产物，方便在真机上侧载测试。

- 本仓库只承载构建流程（GitHub Actions 工作流），不包含应用源码。
- 源码在构建时通过仓库 Secret 中的只读凭据检出，仅在 runner 会话内使用，不写入产物。
- 产物为未签名 IPA，安装时需自行签名（Sideloadly、AltStore 等）。

## 触发

- 手动：Actions → build-ios → Run workflow
- 定时：每周一次巡检，源码无新提交时自动跳过

## 产物

Actions 页面中的 `built-<提交短哈希>`，保留 30 天。