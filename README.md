# AI 应用开发作品集 · RAG 与 Agent

两个项目分别关注两个问题。**保险顾问**如何让每个结论都能回到正确版本的原文？**售后诊断**如何让模型给出建议，同时避免重复处理和过期写回？

两个项目均提供 Python 3.12 源码、独立前端、离线示例和自动化测试。点击下方项目名进入对应仓库，演示无需模型密钥。

## 01　[保险顾问 Agentic RAG](https://github.com/longevitywxz/insurance-agentic-rag)

用户确认产品版本后，顾问检索等待期、续保或理赔材料条款，核验角色检查条件与引用，页面展示答案和原文页码。

**Python · FastAPI · LangGraph · Milvus · PostgreSQL**

[操作演示](https://github.com/longevitywxz/insurance-agentic-rag#操作演示)　/　[本地运行](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/quickstart.md)　/　[证据处理代码](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/app/business/insurance_evidence_structure.py)　/　[公开版评测](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/evaluation.md)

- **条款核验**　两页原文都进入了候选，模型仍可能只引用赔付比例。选证前将前提与结论组合，保留各自页码。[查看跨页漏答与错流程复盘](docs/insurance-quality-20261203-r3.md)
- **检索性能**　独立使用 Amazon ESCI 的 10 万商品、512 条查询对照索引。单并发搜索 P95 从 25.71 降至 4.31 ms，近似结果与精确 Top 10 的 ID 平均重合率为 98.48%。[查看性能与召回取舍](docs/performance.md)

## 02　[多品类终端设备售后诊断 Agent](https://github.com/longevitywxz/aftercare-agent-harness)

用户提交学习机或联网打印机故障。受理角色检查缺项，研判角色查找适用手册和历史经验，系统将建议写回工单，客服确认后派单。

**Python · FastAPI · LangGraph · MCP · MySQL · Kafka · Milvus**

[操作演示](https://github.com/longevitywxz/aftercare-agent-harness#操作演示)　/　[本地运行](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/quickstart.md)　/　[MCP 与 Skills](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/mcp-skills.md)　/　[公开版评测](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/evaluation.md)

- **角色拆分**　同一本地 Qwen 和 24 张合成工单对照，整单通过数从 6 增至 19，Chat 调用从 21 增至 31 次。[查看历史对照](workorder/README.md)
- **故障恢复**　工单与待发事件在同一事务提交。Worker 失去租约后，恢复程序检查外部调用记录，避免在结果未知时自动重发。[执行代码](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/backend/analysis/runtime.py) · [恢复测试](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/tests/test_recovery.py)

## 实验与资料

上面的索引和角色对照来自历史独立实验。当前源码的离线回放、真实模型专项和基础设施测试各有不同的输入与判定条件，详见各项目评测页。

[保险语料与检索实验](docs/insurance-evaluation-20261203.md) · [历史实验索引](docs/evaluation.md) · [资料来源与许可](SOURCES.md)

本仓库保留早期界面、学习笔记和实验记录。最新界面、运行命令及依赖以两个源码仓库为准。保险公开版使用构造条款，未分发课程代码或商业 PDF。
