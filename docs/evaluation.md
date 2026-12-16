# 实验索引

[返回作品集](../README.md)

## 保险顾问 Agentic RAG

[公开源码的验证范围与真实模型专项](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/evaluation.md)

历史条款实验按问题类型组织。不同阶段使用的题目、模型和评分规则有变化，不能将多次重跑合并为独立题数。

- [语料来源、检索与问答评测](insurance-evaluation-20261203.md)
- [对比召回策略](insurance-retrieval-results-20261203.md)
- [第一轮回答质量复验](insurance-quality-20261203.md)
- [第二轮修复与新题复验](insurance-quality-20261203-r2.md)
- [跨页赔付、材料流程与独立新题](insurance-quality-20261203-r3.md)
- [独立向量索引实验](performance.md) · [可公开的评测摘要](evidence/)

## 多品类终端设备售后诊断 Agent

[公开源码的评测与失败样例](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/evaluation.md) · [MCP 与 Skills 五组回放](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/mcp-skills.md)

以下四项分别验证诊断效果、资料适用性、消息处理和故障恢复。

| 实验 | 具体问题与做法 | 验收口径 |
| --- | --- | --- |
| 多角色研判 | 用 LangGraph 编排受理与研判，按设备规则补问，用错误码约束分类 | 24 张合成工单使用同一本地模型和预算，整单通过由单角色 **6/24** 到双角色 **19/24**，Chat 调用 21 → 31 次。按类别、引用、处置、必填信息和版本评分 |
| 检索范围约束 | 按型号和连接方式筛选手册后排序 | 在同一批 11 条资料摘要的 20 条标注查询上，Recall@3 从 **82.5%** 到 **95.0%**，超出适用范围的候选从 **22 条** 到 **0 条** |
| 异步与幂等 | 工单与待发事件同事务保存，经 Kafka 异步处理，按事件去重和工单版本校验 | 1 万张模拟工单中，**2,000 条重复投递未触发额外提取**，**500 条旧事件全部失效** |
| Agent 执行层（Harness）与故障恢复 | 统一持久调用预算、结果校验与人工确认 | 用本地 HTTP 替身在请求发出后、响应收到未保存时分别中断 Worker，恢复后均未自动重发 |

[补充实验 · 历史经验卡片](paper-memory-20261204.md)仅保留作探索记录。
