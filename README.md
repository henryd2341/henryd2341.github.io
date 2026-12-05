# 个人ST作品集
[点兔](https://henryd2341.github.io/gochiusa-sim/dist/角色卡/前端界面/index.html)


## 自动同步作品

[Sync submodules](.github/workflows/sync-submodules.yml) 每 15 分钟检查一次 `gochiusa-sim` 和 `dlnm` 的上游默认分支。只有引用的提交发生变化，才会把新指针提交到本站的 `main` 并请求 GitHub Pages 重新构建。子模块仓库本身不会被写入。

要更新点兔前端，先把生成的 `dist/gochiusa-ui.mjs` 提交并推送到 `gochiusa-sim` 的默认分支；只保存在本地或只推到 `hotfix` 不会更新网站。

需要立即同步或重试 Pages 构建时，在 **Actions → Sync submodules → Run workflow** 选择 `main`。手动运行即使没有新提交也会请求重建。沿用本站现有的分支发布，无需个人 Token；仓库规则须允许 Actions 写入 `main`。
