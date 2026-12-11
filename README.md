# xsgg-build

构建流水线仓库。**这里没有源码**，只有一条 GitHub Actions workflow。

- 源码在私有仓库，通过只读 deploy key 拉取
- 每次构建产出 `Reader.ipa`（未签名），挂到 `latest` release 的资产上
- 安装：TrollStore 直接装 ipa

手动触发：Actions → `app` → Run workflow。
构建失败需要看日志时，把 `debug` 填 `true` 再跑一次（默认不在日志里输出编译细节）。
