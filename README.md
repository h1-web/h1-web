<img src="https://raw.githubusercontent.com/h1-web/h1-web/main/header.svg" width="100%" alt="h1-web · Java Backend Engineer · Spring Boot / React / TypeScript">

## 你好，我是 h1-web

我是一名 Java 后端工程师，正在把工作范围扩展到 React 前端和自动化测试。我喜欢从用户操作追到数据库里看结果，尤其关注两个问题。请求超时后，用户怎么知道操作是否生效？同一名用户切换企业后，系统怎么保证数据不会串到一起？

我用 AI 辅助拆解需求、编写代码和设计测试，再结合源码、浏览器操作和数据库记录核对结果。

## 代表项目 · [CloudOps Hub](https://github.com/h1-web/cloudops-hub)

**多租户云资源管理工作台**　[查看演示](https://github.com/h1-web/cloudops-hub#demo) · [架构与源码](https://github.com/h1-web/cloudops-hub#design) · [本地运行](https://github.com/h1-web/cloudops-hub#run)

两家企业都拥有编号为 `vm-001` 的虚拟机。管理员可以同步各自的资源，普通成员只能读取所属企业内获准查看的数据。项目用模拟云适配器复现正常和故障场景，认证、后台调度、事务及审计均在 Spring Boot 和 MySQL 中执行。

[![CloudOps Hub 工作台 · 同步任务和操作审计](https://raw.githubusercontent.com/h1-web/cloudops-hub/main/docs/showcase/sync-results.png)](https://github.com/h1-web/cloudops-hub#demo)

### 一次重试，为什么既显示成功又显示失败？

图中的任务 #3 由用户 #1 发起。用户 #2 点击重试后，系统成功将任务重新排队，但第 2 次读取模拟云资源仍然失败。把**操作是否受理**和**任务执行结果**分开记录，排查时就能看清是谁做了什么、在哪一步失败。

| 设计问题 | 实现与源码 |
| --- | --- |
| 重试请求超时，能否再点一次？ | [React 面板](https://github.com/h1-web/cloudops-hub/blob/main/frontend/src/SyncJobsPanel.tsx)先刷新状态，再根据最新执行编号决定是否显示重试入口。 |
| 旧任务在新一轮执行后才返回怎么办？ | [Java 执行器](https://github.com/h1-web/cloudops-hub/blob/main/src/main/java/com/cloudopshub/sync/service/SyncJobRunner.java)核对执行编号和租约，过期写入随事务回滚。 |
| 如何证明并发提交只创建一条记录？ | [MySQL 集成测试](https://github.com/h1-web/cloudops-hub/blob/main/src/test/java/com/cloudopshub/sync/controller/SyncJobIntegrationTest.java)覆盖并发提交、竞争领取、迟到执行和回滚。 |

[查看验收记录](https://github.com/h1-web/cloudops-hub/blob/main/docs/PROGRESS.md) · [阅读架构决策](https://github.com/h1-web/cloudops-hub/blob/main/docs/DECISIONS.md)
