<div align="center">

# Shicyu

**Agent 工程化 / 大模型应用开发**

Beijing University of Technology 
北京工业大学计算机技术硕士在读，研二，研究方向是药物推荐。

[项目](#ai-agent-projects) · [开源贡献](#开源贡献)

我主要使用 Python 构建智能体系统和检索增强应用，也为相关开源项目贡献代码。

目前的实践重点是开发通用 Agent 框架，让不同应用可以共用一套任务执行和评测工具。

</div>

---

## 关于我

我关注 AI 应用真正落地时背后的基础设施问题：数据怎么接入、清洗、索引、检索、治理，Agent 怎么调用工具、编排任务、管理上下文，系统怎么稳定运行并持续迭代。

相比单点 Demo，我更倾向于做端到端系统：从数据处理管道、模型服务接入、向量检索、任务调度，到前后端联调和可视化原型，尽量把想法做成能跑、能复用、能解释的工程实现。

## 关注方向

- **Agent Orchestration**　任务分解与编排、MCP 工具接入、多智能体协作与任务交接
- **Agent Runtime**　工具权限控制、沙盒隔离、状态持久化与断点恢复
- **Context & Memory**　上下文选择与压缩、跨会话记忆检索、记忆更新与冲突处理
- **Search & RAG**　文档分块与索引、关键词与向量混合检索、结果重排与来源追溯
- **Agent Evaluation**　任务结果验证、工具调用轨迹评测、自动化回归测试
- **Observability**　模型与工具调用追踪、失败原因分析、延迟与推理成本监测

## AI Agent Projects

| 项目 | 方向 | 简介 |
| --- | --- | --- |
| [Teloop](https://github.com/Wrestle7/teloop) | 通用 Agent 框架 | 基于 Python 和 asyncio 构建。智能体根据任务目标和工具反馈决定下一步操作，框架负责权限控制、断点恢复和结果验证。[Coding Agent 评测报告](https://github.com/Wrestle7/teloop/blob/main/benchmarks_real/results/20261214/REPORT.md) |

## 开源贡献

| 项目 | Stars | 我的贡献 | 已合并 PR |
| --- | :---: | --- | --- |
| [DeerFlow](https://github.com/bytedance/deer-flow) | [![DeerFlow Stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=social)](https://github.com/bytedance/deer-flow/stargazers) | 为多智能体任务交接设计对照评测，比较保留完整历史和压缩上下文两种情况下，子智能体能否读取用户最后指定的文件。 | [#9541](https://github.com/bytedance/deer-flow/pull/9541) |
| [MemPalace](https://github.com/MemPalace/mempalace) | [![MemPalace Stars](https://img.shields.io/github/stars/MemPalace/mempalace?style=social)](https://github.com/MemPalace/mempalace/stargazers) | 修复时序知识图谱误合并历史事实与当前事实的问题，使历史查询结果不再受数据导入顺序影响。 | [#3249](https://github.com/MemPalace/mempalace/pull/3249) |
| [claude-mem](https://github.com/thedotmack/claude-mem) | [![claude-mem Stars](https://img.shields.io/github/stars/thedotmack/claude-mem?style=social)](https://github.com/thedotmack/claude-mem/stargazers) | 修复秒级与毫秒级时间戳混用导致的记忆排序错误，以及 Windows 路径中非 ASCII 字母大小写变化导致的漏检。 | [#7484](https://github.com/thedotmack/claude-mem/pull/7484) · [#7719](https://github.com/thedotmack/claude-mem/pull/7719) |
| [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) | [![OpenEvolve Stars](https://img.shields.io/github/stars/algorithmicsuperintelligence/openevolve?style=social)](https://github.com/algorithmicsuperintelligence/openevolve/stargazers) | 从检查点恢复并增加子种群时，保留已有种群的演化进度和最优程序。初始程序或检查点已达目标分数时，跳过后续生成。 | [#685](https://github.com/algorithmicsuperintelligence/openevolve/pull/685) · [#701](https://github.com/algorithmicsuperintelligence/openevolve/pull/701) |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | [![PraisonAI Stars](https://img.shields.io/github/stars/MervinPraison/PraisonAI?style=social)](https://github.com/MervinPraison/PraisonAI/stargazers) | 修复跨库迁移会话时工具调用与结果的关联丢失问题。迁移测试覆盖 200 个会话，1,531 次工具调用均能匹配原始结果。 | [#7866](https://github.com/MervinPraison/PraisonAI/pull/7866) |
| [CowAgent](https://github.com/zhayujie/CowAgent) | [![CowAgent Stars](https://img.shields.io/github/stars/zhayujie/CowAgent?style=social)](https://github.com/zhayujie/CowAgent/stargazers) | 修复记忆检索从指定日期范围回退到全量搜索时重复记录命中的问题，避免重复计数干扰排序。 | [#4454](https://github.com/zhayujie/CowAgent/pull/4454) |

[查看全部 18 个已合并的公开 PR](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AWrestle7+is%3Apublic&type=pullrequests)

## 常用技术

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![asyncio](https://img.shields.io/badge/asyncio-276079?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-282828?style=flat-square&logo=modelcontextprotocol&logoColor=white)

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-1679C5?style=flat-square&logo=docker&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A6EBA?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

```text
Python / asyncio / FastAPI / PyTorch / LangGraph / MCP
SQLite / PostgreSQL / Elasticsearch / Linux / Docker / pytest / Git
```

---

> 这里主要记录我写的 Agent 工具、评测实验和参与开源项目时遇到的问题。
