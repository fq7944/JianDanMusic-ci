# JianDanMusic-ci

一个只放 CI 配置的公开仓库：用来编译另一个私有 iOS 工程的**未签名** IPA。

- 没有任何应用源码；源码通过仓库 Secret 里的只读 token 拉取，只在 runner 内存中短暂存在。
- 公开仓库的标准 runner（含 macOS）构建不消耗账号的私有仓 Actions 额度。
- 产物是未签名 IPA，需要自行用 Sideloadly / AltStore 之类签名安装。

触发方式：Actions → build-ios → Run workflow；或每天定时巡检（源码无新提交则跳过编译）。