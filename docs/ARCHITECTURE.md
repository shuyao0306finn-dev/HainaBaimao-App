# Architecture

## Current Status

当前处于 `V0.1 - Product Knowledge Initialization`。尚未正式冻结客户端、服务端、数据库、管理后台或 HarmonyOS 技术栈。

## Confirmed Engineering Principles

- 使用单一 Git 主仓库作为唯一正式工程来源。
- 多 Agent 在同一仓库协作。
- 使用 Shared Brain 维护产品事实、决策、未决问题与状态。
- 后续并行开发使用 Git branch / worktree。
- 业务能力优先采用数据驱动与后台配置，避免重复硬编码。
- 不向 Git 提交 API Key、Token、密码、验证码、隐私数据或其他 secrets。

## Candidate / TBD

当前未冻结任何技术组合。此前讨论过的语言、框架、数据库或供应商方案一律视为 Candidate / TBD，只有产品负责人后续正式确认后，才能转为 Confirmed Architecture。

待定技术问题统一维护在 [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)，不在本文件中提前作结论。
