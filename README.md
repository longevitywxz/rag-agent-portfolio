# AI 应用项目集

**保险顾问查资料、解释条款；电商售后 Agent 查订单、补信息、保存草稿。**

围绕两类客户服务场景的全栈应用实践，重点展示 Python 后端、RAG、工具调用、业务检查与结果保存。

[保险顾问](project-one/README.md) · [电商售后](project-two/README.md) · [技术架构](docs/architecture.md) · [验证摘要](docs/evaluation.md) · [性能实测](docs/performance.md) · [资料与来源](SOURCES.md)

<p align="center">
  <img src="assets/portfolio-cover.svg" alt="AI应用项目集：保险条款检索与解释、电商售后工具执行" width="100%">
</p>

## 两个项目，一眼看懂

| 项目 | 业务场景 | 关键实践 |
| --- | --- | --- |
| [保险顾问 Agent](project-one/README.md) | 查询产品，确认资料版本，解释条款并展示原文依据；支持文本 PDF 导入 | 父子分块、混合检索、重排、版本隔离、证据核验、SSE 与检查点 |
| [电商售后处理 Agent](project-two/README.md) | 根据问题追问缺项，查询本人订单与规则，生成待审核工单草稿 | 单 Agent 工具选择、业务校验、原子保存、请求幂等、并发与中断保护 |

## 技术分工

| 层次 | 技术与职责 |
| --- | --- |
| 交互与 API | React、TypeScript、Ant Design；FastAPI、Pydantic 提供接口与字段校验 |
| 模型与工具 | LangGraph 组织有界工具循环，百炼 Qwen 负责理解、选择工具与生成结果 |
| 资料检索 | 项目一使用 Milvus、BM25、RRF、Embedding 与 Reranker，子块召回后还原父章节 |
| 状态与业务 | SQLAlchemy、PostgreSQL / SQLite；账号归属、版本检查、事务保存与故障处理 |

## 建议阅读顺序

1. 看两份项目介绍，了解用户场景、当前能力和真实问题。
2. 看[技术架构](docs/architecture.md)，了解模型、工具和程序分别负责什么。
3. 看[验证摘要](docs/evaluation.md)，区分真实生成、专项修复、程序回归和保留响应回放。

本仓库提供项目介绍、架构与验证摘要。项目一基于提供的保险顾问课程主干适配，完整实现包含课程代码，未在此分发；课程采用与工程加固范围见[资料与来源](SOURCES.md)。

[GitHub 主页](https://github.com/longevitywxz)
