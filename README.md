# agent-skills

集中维护可跨项目使用的开发技能。当前目录：

| Skill | 用途 |
| --- | --- |
| [git-commit-conventions](skills/git-commit-conventions/SKILL.md) | 根据当前工作项目的暂存内容生成消息并提交；也支持只拟稿或校验。 |
| [generate-drawio](skills/generate-drawio/SKILL.md) | 使用 diagram-design 和 draw.io MCP 制作可编辑图表；嵌入时适配当前站点。 |
| [interview-answer-writer](skills/interview-answer-writer/SKILL.md) | 将草稿整理为有依据的中文面试口述稿，或修订指定问答。 |

在已加载提交规范 skill 的项目中，`$git-commit-conventions` 默认提交已有暂存内容；`$git-commit-conventions 只给 msg` 或「给个 msg，我自己提交」只返回消息。操作的是当前工作项目，不是这个集合仓库。

新增技能时，在 `skills/<skill-name>/` 下添加独立的 `SKILL.md`，并把入口加入上表。技能自己的参考资料跟随其目录保存，便于单独分发和更新。

## 设计参考

提交信息技能借鉴了 [Ant Design 的 commit-msg](https://github.com/ant-design/ant-design/blob/master/.agents/skills/commit-msg/SKILL.md)：从暂存补丁提炼意图，并参考目标仓库的历史风格。这里保留可选的列表正文，不限定为单行提交。
