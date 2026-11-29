# 鸭鸭 · 出包仓

这里不放源码。源码在私有仓 `yaya-hud`，本仓只借 GitHub 的 macOS 机器出包。

- 手动跑：Actions → 「出包(鸭鸭)」 → Run workflow（可填版本号）
- 产物：该次运行的 Artifacts 里，`.deb` 三个（rootless / rootful / roothide）+ roothide arm64
- 前置：本仓 Settings → Secrets → Actions 里要有一条 `HUD_TOKEN`（能读 `yaya-hud` 的令牌）
