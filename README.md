# yaya-build

只放构建工作流，源码在私有仓 `yaya-hud`，这里一行代码都没有。

## 用法

1. 这个仓 → Actions → 「出包」→ Run workflow
2. 等 10~20 分钟
3. 这次运行页面最下面 Artifacts 里下载 `Yaya-<版本号>`，解压里面是三个 deb
   （rootless / rootful / roothide，按自己的越狱挑一个装）

## 一次性设置

仓设置 → Secrets and variables → Actions → New repository secret

- 名字：`SRC_TOKEN`
- 值：能读 `yaya-hud` 的 GitHub token（fine-grained 的话勾上 `yaya-hud` 的
  Contents: Read-only 就够）

没有这个 secret，第一步「拉私有源码」就会失败。
