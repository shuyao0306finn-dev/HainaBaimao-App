# HainaBaimao Agent Rules

本仓库是“海纳百喵 App”唯一正式主仓库。

## 开工规则

任何 Agent 开始工作前：

1. 阅读本文件。
2. 阅读 docs/STATUS.md。
3. 根据当前任务按需读取其他文档。

不要机械读取所有项目文档全文。

## 按需阅读

涉及产品行为：
读取 docs/PRODUCT.md 中相关章节。

涉及技术架构：
读取 docs/ARCHITECTURE.md 中相关章节。

涉及以前为什么做出某项决定：
读取 docs/DECISIONS.md 中相关条目。

涉及尚未确定的问题：
读取 docs/OPEN_QUESTIONS.md 中相关条目。

## Single Source of Truth

PRODUCT.md
= 产品规则、产品范围、世界观与核心体验。

ARCHITECTURE.md
= 已确认技术架构和工程约束。

DECISIONS.md
= 重要决策以及做出该决策的原因。

OPEN_QUESTIONS.md
= 尚未确定、需要产品负责人决定的问题。

STATUS.md
= 当前阶段、正在做什么以及下一步。

## 工作原则

- 不自行修改已经确认的产品规则。
- 不把推测写成正式需求。
- 不确定的信息标记 TBD。
- 遇到未决策问题时优先记录到 OPEN_QUESTIONS.md。
- 不修改与当前任务无关的文件。
- 开工前运行 git status。
- 完成重要任务后更新 STATUS.md。
- 新的长期正式决策才写入 DECISIONS.md。
- 不在多个文档中重复维护同一信息。
- 后续多 Agent 使用同一个 Git 仓库。
- 并行开发优先使用 branch / worktree。
- 不建立互不关联的项目副本。
- 不提交 API Key、Token、密码、验证码或隐私数据。
- 不自行添加未要求的产品功能。
