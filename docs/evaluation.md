# 实验索引

[返回作品集](../README.md)

## 保险顾问 Agentic RAG

[公开源码的验证范围与真实模型专项](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/evaluation.md)

历史条款实验按问题类型组织。不同阶段使用的题目、模型和评分规则有变化，不能将多次重跑合并为独立题数。

历史数据共 42 份官方条款、990 页。问题依据公开条款构造，采用非专家标注。检索实验统计上下文是否包含必要证据，问答实验另行检查最终结论。

| 阶段 | 观察 | 结果明细 |
| --- | --- | --- |
| 检索 | 42 道有答案题中，BM25 子块完整覆盖 32 题，混合召回后回取父段覆盖 31 题。T002 受益于跨页召回，T007 在重排后丢失必要条件。 | [检索对照](insurance-retrieval-results-20261203.md) |
| 生成 | 即使候选中已有原文，模型仍可能漏掉前提或混淆材料办理流程。 | [模型结果](evidence/insurance-20261203/model-summary.json) · [首轮复验](evidence/insurance-quality-20261203/summary.json) · [第二轮复验](evidence/insurance-quality-20261203-r2/summary.json) |
| 证据组织 | 合并跨页条件后，已知题有改善，另有一题因引用编号出错而回退。 | [案例与独立新题](insurance-quality-20261203-r3.md) |

## 多品类终端设备售后诊断 Agent

[公开源码的评测与失败样例](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/evaluation.md) · [MCP 与 Skills 五组回放](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/mcp-skills.md)

以下四项分别验证诊断效果、资料适用性、消息处理和故障恢复。

| 实验 | 具体问题与做法 | 验收口径 |
| --- | --- | --- |
| 多角色研判 | 用 LangGraph 编排受理与研判，按设备规则补问，用错误码约束分类 | 24 张合成工单使用同一本地模型和预算，整单通过由单角色 **6/24** 到双角色 **19/24**，Chat 调用 21 → 31 次。按类别、引用、处置、必填信息和版本评分 |
| 检索范围约束 | 按型号和连接方式筛选手册后排序 | 在同一批 11 条资料摘要的 20 条标注查询上，Recall@3 从 **82.5%** 到 **95.0%**，超出适用范围的候选从 **22 条** 到 **0 条** |
| 异步与幂等 | 工单与待发事件同事务保存，经 Kafka 异步处理，按事件去重和工单版本校验 | 1 万张模拟工单中，**2,000 条重复投递未触发额外提取**，**500 条旧事件全部失效**。使用模拟提取器，仅检验消息处理 |
| Agent 执行层（Harness）与故障恢复 | 统一持久调用预算、结果校验与人工确认 | 用本地 HTTP 替身在请求发出后、响应收到未保存时分别中断 Worker，恢复后均未自动重发 |
