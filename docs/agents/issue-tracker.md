# Issue Tracker：GitHub

本仓库的 Issue 和 PRD 通过 GitHub Issues 管理，所有操作使用 `gh` CLI。

## 操作约定

- **创建 issue**：`gh issue create --title "..." --body "..."`，多行内容使用 heredoc。
- **查看 issue**：`gh issue view <number> --comments`，配合 `jq` 过滤评论，同时获取标签。
- **列出 issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，按需加 `--label` 和 `--state` 过滤。
- **评论**：`gh issue comment <number> --body "..."`
- **添加/移除标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭**：`gh issue close <number> --comment "..."`

仓库地址通过 `git remote -v` 自动推断——在 clone 目录内运行 `gh` 即可。

## 当技能要求"发布到 issue tracker"

创建一个 GitHub issue。

## 当技能要求"获取相关工单"

运行 `gh issue view <number> --comments`。
