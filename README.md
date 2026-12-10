# RAG 与 Agent 应用项目

**一个帮助用户读懂保险条款，一个帮助客服处理设备故障工单。两个独立的完整源码仓库现已公开。**

| 项目 | 它做什么 | 直接打开 |
| --- | --- | --- |
| ClauseGuard 保险顾问 Agentic RAG | 按产品版本查条款、保全条件、核验引用；没有依据或无法确认时说明边界 | [源码与运行方法](https://github.com/longevitywxz/insurance-agentic-rag) · [评测](https://github.com/longevitywxz/insurance-agentic-rag/blob/main/docs/evaluation.md) |
| Aftercare 售后工单 Agent Harness | 受理与研判协作、补问信息、异步写回建议、人工采纳；处理重复事件和不确定模型调用 | [源码与运行方法](https://github.com/longevitywxz/aftercare-agent-harness) · [评测](https://github.com/longevitywxz/aftercare-agent-harness/blob/main/docs/evaluation.md) |

## 先看什么

先在各仓库看运行截图和业务介绍，再读 `docs/quickstart.md` 启动；`docs/architecture.md` 按功能解释目录；`docs/evaluation.md` 列出前后结果、失败与限制。两个仓库分别提供前端、Python API、构造示例、测试、CI、部署文件与 MIT 许可。

公开版前端是独立 HTML/CSS/JavaScript；后端为 FastAPI，LangGraph 负责有状态执行。保险重点是来源和版本、必要证据完整性；工单重点是业务状态、角色交接和异常恢复。两者的区别不靠 Agent 数量。

## 本轮真实模型结果 2026 年 12 月 10 日

保险 6 个构造条款专项通过状态、版本来源和材料项检查；不代表独立长文档评测已全部解决。
工单固定 7 例真实 Qwen 回归从 1/7 到 5/7；修复角色输出约束、过度转人工说明及重复排查校验，仍保留账号转人工和驱动分类两个失败。
两项目共 78 次真实请求，保守预留 4.68 元；实际账单由供应商结算。每项口径和计数修正均在源码仓库说明。

## 开源与历史的边界

保险历史工程曾采用课程主干。课程没有独立开放许可，因此公开源码排除了课程包、目录、前端和原文，并替换为自写适配；示例均为构造条款。历史 42 份条款、990 页实验和十万向量实验不自动等于新公开树的成绩。
工单根据公开业务介绍独立实现，没有获得或复制课程源码。Memory Wiki 保留可选对照，早期扩样结果不足以作为默认优化。

本仓库保留先前介绍与实验汇总，涉及旧目录和 React 界面的内容属于历史记录；**最新代码、界面、启动命令和限制以两个源码仓库为准**。不会公开密钥、用户数据库、个人简历、商业 PDF 或未获许可的课程源码。
