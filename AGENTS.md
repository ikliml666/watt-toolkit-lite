# AGENTS.md

## 本地修改版本：只推送到自己的仓库

- 本仓库是本地修改版本，当前本地主分支为 `main`（由原 `lite` 分支重命名而来）。
- **允许**向自己的仓库 `mine`（`https://github.com/ikliml666/watt-toolkit-lite.git`）推送本地 `main` 及提交。
- **不要改动官方仓库**：禁止向 `origin`（`https://github.com/BeyondDimension/SteamTools.git`）推送分支或标签，禁止修改其 GitHub 仓库设置或默认分支。`origin` 当前账号只有只读权限（`push=false`、`admin=false`），远端默认分支为 `develop`。
- 本地 `main` 与官方仓库 2022 年的旧 `main`（`0286ed1e`）没有共同提交历史。不要把两者混淆或合并，也不要为本地 `main` 设置跟踪 `origin/main` 的上游；推送到 `mine` 时可用 `git push -u mine main`。
- 需要官方仓库信息时只做只读查询（`git ls-remote`、`gh api`）。
