# Architecture

## Current Stage

V0 - Repository & Shared Brain

## Confirmed Architecture

目前尚未正式冻结技术架构。

TBD

## Engineering Principles

- 使用单一 Git 主仓库。
- 后续多 Agent 使用 branch / worktree 协作。
- 产品规则不得硬编码在多个地方形成重复事实来源。
- 未来业务配置应尽可能通过后台或数据驱动，而不是每次修改客户端代码。
- 密钥与环境变量不得进入 Git。

## Planned Components

以下仅为规划类别，并不代表已经创建：

- Mobile
- HarmonyOS
- Backend API
- Admin CMS
- Database
- Media
- AI Gateway

具体技术方案：

TBD

## Architecture Decisions Pending

见：

docs/OPEN_QUESTIONS.md
