# AGENTS.md

## 本地修改版本：不要改动远端

- 本仓库是本地修改版本，所有开发与提交只在本地进行。
- 禁止任何远端写操作：不要 `git push`（分支、标签），不要修改 GitHub 仓库设置或默认分支。
- `origin` 指向官方仓库 `https://github.com/BeyondDimension/SteamTools.git`，当前账号只有只读权限（`push=false`、`admin=false`），远端默认分支为 `develop`。
- 当前本地主分支 `main` 由原 `lite` 分支重命名而来，与远端 2022 年的旧 `main`（`0286ed1e`）没有共同提交历史。不要把两者混淆或合并，也不要给本地 `main` 设置上游跟踪。
- 需要远端信息时只做只读查询（`git ls-remote`、`gh api`）。
