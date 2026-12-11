# 参考开源项目与采用建议（2026-10-04 查阅；集成前复核当前版本）

1. [OpenAI Codex](https://github.com/openai/codex) 与 [官方 Subagents 文档](https://developers.openai.com/codex/subagents)：提供项目级 `.codex/agents/*.toml`、分模型/effort、专业子线程，适合现阶段最小可落地模式；`AGENTS.md` 和文件工件分层上下文。不同 Codex 版本可能变化，先检验本机版本。
2. [OpenAI Cookbook: iterating development workflows](https://github.com/openai/openai-cookbook/blob/main/examples/codex/iterating-development-workflows-with-codex.md)：倡导根指令、阶段计划、构建日志及上下文文件等轻量持久交接，适合避免主 Agent 长期对话污染。
3. [LangGraph](https://github.com/langchain-ai/langgraph) 与 [持久化文档](https://docs.langchain.com/oss/python/langgraph/persistence)：短期 checkpoint、跨会话 store、人类审批和恢复；**只有**当单仓库 Codex 原生编排已经无法满足长时间自动恢复时再评估引入，否则多一层运维。
4. [Microsoft AutoGen](https://github.com/microsoft/autogen) [SelectorGroupChat](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/selector-group-chat.html)：动态选人的多 Agent 群聊参考；**不建议**默认使用所有人广播共享完整过程的模式，容易重复消耗上下文和相互影响科学结论。
5. [CrewAI](https://github.com/crewAIInc/crewAI)：角色与层级 manager 模式值得参考，但不需要为了角色分工另建复杂运行平台。

上述开源仓库是参考，并不保证自动实现本包的科学验收、主 Agent 只看结果或真实项目连接。这些治理规则来自本包的任务合同与审查标准。
