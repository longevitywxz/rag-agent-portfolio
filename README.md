# RAG 与 Agent 应用项目

**一个帮助用户看懂保险条款，一个帮助客服处理学习机和联网打印机的故障工单。**

两个项目都采用 Python 后端与 React 前端分离。模型负责理解问题、选择工具和提出建议，程序负责访问范围、版本、调用预算和保存；需要确认的业务动作交给人。

[架构与分工](docs/architecture.md) · [验证结果与边界](docs/evaluation.md) · [学习计划](learning/plan.md) · [面试口述](learning/interview/workorder.md) · [资料来源](SOURCES.md)

## 两个项目分别解决什么问题

| 项目 | 用户输入与系统输出 | 重点能力 |
|---|---|---|
| **[保险顾问 Agentic RAG](project-one/README.md)** | 面向等待期、续保和理赔材料咨询，按产品和条款版本检索、核验并展示原文依据。 | 按需检索、跨页证据保全、流程与引文校验 |
| **[多品类终端设备售后诊断 Agent](workorder/README.md)** | 面向学习机与联网打印机，建单后异步检索手册并写回建议和依据，客服确认后派单。 | 双角色研判、检索范围约束、Kafka 异步处理与故障恢复 |

保险顾问关注“解释有没有依据、条件有没有漏”；工单项目关注“建议怎样可靠进入业务流程、重复和迟到结果怎样处理”。两者的区别不靠 Agent 数量。

## 先看一条最容易理解的业务链

```mermaid
flowchart LR
    A[客服录入故障] --> B[立即保存工单]
    B --> C[后台提取信息并诊断]
    C --> D[建议与来源写回工单]
    D --> E[客服确认后程序派单]
    E --> F[人工关单 经验待审核]
```

这是业务流程示意，不是生产运行截图。模型不能自己派单、关单或退款。

## 当前技术分工

| 层次 | 保险顾问 | 设备售后诊断 |
|---|---|---|
| 前端与接口 | React、TypeScript、Ant Design；FastAPI、Pydantic | React、TypeScript、Ant Design；FastAPI、Pydantic |
| Agent | LangGraph 顾问与独立核验；持久 Checkpointer、SSE | LangGraph 内容提取与诊断；诊断自主使用只读工具和固定版本 SOP |
| 检索 | Milvus、BM25、RRF、父子块、Reranker | Milvus 检索已审核经验，Embedding/Reranker 真实适配与独立预算 |
| 数据与执行 | SQLAlchemy、PostgreSQL；请求幂等与版本检查 | SQLAlchemy、MySQL；事务 outbox、Kafka、执行租约和结果版本检查 |

当前新工单实测基础设施为 MySQL 8.0.46、Kafka 4.1.2、Milvus Standalone 2.6.9。Redis 已做连接检查，尚未参与业务；未使用 A2A。角色间通过 LangGraph 状态交接，Kafka 负责业务事件的异步投递。

## 验证怎样读

- **项目二对照。** 24 张合成工单中，整单通过从单角色 6/24 到双角色 19/24。20 条标注查询中，按型号和连接方式过滤后，手册 Recall@3 从 82.5% 到 95.0%。[工单评测口径](workorder/README.md#和简历对应的验收结果)
- **程序验证。** 保险顾问有 404 项通过、13 项跳过、152 个子测试通过。工单早期 v3 有 109 项程序检查通过。[验证摘要](docs/evaluation.md)
- **真实组件：** 工单已连接实际 MySQL、Kafka 与 Milvus，检查重复消费、旧版本、晚返回、审核和索引隔离，不能据此写成真实诊断准确率。
- **真实语义：** 保险顾问首批T010三次2/3→3/3、R002三次0/3→3/3，但新4题前后均1/4；最后3项业务2/3，其中N004需要后处理、T008协作失败。三批共140次真实请求，保守预留8.40元、账本全部关闭，旧失败保留。[完整结果与未解决项](docs/insurance-quality-20261203-r3.md)。工单仍有归因、错引与额外推断问题，见[独立验证](docs/evaluation.md)。

旧电商售后成绩和十万商品向量实验都有自己的数据与范围，不能算作新工单的质量或最大承载量。[验证口径](docs/evaluation.md) · [历史记录](records/history-20261201.md) · [历史组件性能实验](docs/performance.md)

本仓库只公开自写介绍、图示和可公开的验证摘要；不分发实现源码、课程正文、原始日志或运行凭据。项目一采用课程主干并适配扩展；工单参考公开文章的业务思想，从头实现一条受控闭环。[来源与公开范围](SOURCES.md)
