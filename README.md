<img src="https://raw.githubusercontent.com/h1-web/h1-web/main/header.svg?v=2" width="100%" alt="Haisheng · h1-web · Java 后端与 AI 辅助全栈开发">

我是一名 **Java 后端工程师**，用 Spring Boot 和 MySQL 处理权限、并发与事务，也用 React 和 TypeScript 构建工作台。我用 Codex 辅助拆解需求、写代码和设计测试，再对照浏览器请求与数据库记录验收结果。

## [CloudOps Hub](https://github.com/h1-web/cloudops-hub)　多租户云资源管理

[工作台截图](https://github.com/h1-web/cloudops-hub#demo)　/　[系统架构](https://github.com/h1-web/cloudops-hub#design)　/　[本地运行](https://github.com/h1-web/cloudops-hub#run)　/　[本机验收记录](https://github.com/h1-web/cloudops-hub#tests)

两家企业都有一台 `vm-001`，同一个用户在甲是管理员，在乙是普通成员。切换企业后，能看到的资源和可执行的操作都会变化。云资源来自**模拟数据**，登录认证、任务调度和操作审计由 Spring Boot 和 MySQL 实现。

<a href="https://github.com/h1-web/cloudops-hub#tests"><img src="https://raw.githubusercontent.com/h1-web/h1-web/main/verification.svg" width="100%" alt="CloudOps Hub 本机验收记录：MySQL 集成测试 58/58，浏览器检查 10/10，六类审计事件"></a>

### 一次重试，为什么同时出现「成功」和「失败」？

任务 #3 首次执行失败后，另一位管理员手动重试。**成功**表示系统受理了重试，**失败**表示第二轮仍未读到云资源。审计记录把两件事分开，保留原发起人、重试人和执行轮次。

| 源码 | 场景与处理方式 |
| :--- | :--- |
| [React](https://github.com/h1-web/cloudops-hub/blob/0535f59dd59cbf679b422837e720d2de966b19f2/frontend/src/SyncJobsPanel.tsx#L52-L90) | 重试请求超过 10 秒未响应时，先刷新任务状态，避免重复提交。 |
| [Java](https://github.com/h1-web/cloudops-hub/blob/0535f59dd59cbf679b422837e720d2de966b19f2/src/main/java/com/cloudopshub/sync/service/SyncJobRunner.java#L45-L80) | 写入时校验执行编号和租约。如果旧轮次的结果迟到，无法更新任务终态，就回滚本次资源写入。 |
| [MySQL](https://github.com/h1-web/cloudops-hub/blob/0535f59dd59cbf679b422837e720d2de966b19f2/src/test/java/com/cloudopshub/sync/controller/SyncJobIntegrationTest.java#L424-L466) | 用两个会话同时重试，验证任务只重新排队一次，旧轮次和越权请求都无法改写结果。 |

<details>
<summary><b>查看任务 #3 的工作台截图与审计时间线</b></summary>

用户 #1 创建任务，用户 #2 发起重试。按时间从下往上读，可以看到第一次失败、手动重试成功、第二次失败。

[![CloudOps Hub 同步任务及操作审计](https://raw.githubusercontent.com/h1-web/cloudops-hub/main/docs/showcase/sync-results.png)](https://github.com/h1-web/cloudops-hub#demo)

</details>

[数据模型](https://github.com/h1-web/cloudops-hub/blob/main/docs/PROJECT_CONTEXT.md) · [技术决策](https://github.com/h1-web/cloudops-hub/blob/main/docs/DECISIONS.md) · [测试复现](https://github.com/h1-web/cloudops-hub/blob/main/docs/ACCEPTANCE.md)
