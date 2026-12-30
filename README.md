# AI 应用开发作品集

**[3.4 · 排障中断后如何继续？](docs/checkpoint-v34.md)**　分批保存诊断任务，查看核验单还缺什么材料。

**[3.3 · 从执行计划到个人数据分析](docs/analysis-v33.md)**　查看分批排障、独立 MCP 工具和两套工作台的分组统计。

**[3.2 · 任务规划与经验记忆](docs/agent-memory.md)**　同一条历史经验如何改变下一次排查顺序？查看工作台截图、模型工具选择与模拟对照。

**[新版工作台 · 产品截图和验收范围](docs/workbenches.md)**　ClauseGuard 增加材料补交与复核。ServicePilot 增加双账号审批、诊断反馈和工单分析。新版源码私有，以下链接是保留的早期公开版本。

**[保险条款问答](https://github.com/longevitywxz/insurance-agentic-rag)** 关注回答依据，**[设备售后诊断](https://github.com/longevitywxz/aftercare-agent-harness)** 关注模型建议如何进入工单。两个项目均使用 Python、FastAPI 和 LangGraph，支持无密钥本地演示。

## [ClauseGuard · 保险条款问答](https://github.com/longevitywxz/insurance-agentic-rag)

同一款保险的新版增加了特定门诊保障，旧版保单该怎么答？

系统按保单版本检索条款，结合 BM25 和向量召回定位原文。遇到赔付条件和比例分散在两页的情况，系统将两段证据一起交给模型选择，回答可追溯到各自页码。

在两个构造版本的 **6 个 Qwen 测试用例**中，回答均通过对应的状态、来源和材料规则检查。个人理赔进度查询直接转人工核实。

[操作演示](https://github.com/longevitywxz/insurance-agentic-rag#操作演示) · [证据组织代码](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/app/business/insurance_evidence_structure.py) · [评测报告](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/evaluation.md)

## [Aftercare · 设备售后诊断](https://github.com/longevitywxz/aftercare-agent-harness)

后台还在分析打印机故障，客服刚补充了排查记录，旧建议还能写回吗？

受理 Agent 检查信息是否齐全，研判 Agent 根据设备手册提出建议。后台写回前核对工单版本，拦截过期结果。客服确认后才能采纳建议和派单。

在 MySQL 与 Kafka 的 **1 万张模拟工单**回放中，2,000 条重复消息未触发额外提取，500 条过期事件全部被拦截。该测试使用模拟提取器，验证消息处理逻辑。

[操作演示](https://github.com/longevitywxz/aftercare-agent-harness#操作演示) · [写回与恢复代码](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/backend/analysis/runtime.py) · [评测报告](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/evaluation.md)

---

[历史实验记录](docs/evaluation.md) · [资料来源与许可](SOURCES.md)
