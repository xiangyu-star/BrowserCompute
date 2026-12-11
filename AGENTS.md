# AGENTS.md — brower_compute 接入 FigFlow 前的自主多 Agent 研发

- **入口**：先读 `docs/STATE.md`、`docs/BOUNDARIES.md`、`docs/AUTONOMOUS_MODE.md` 和当前任务。主提示词：`prompts/START_HERE_AUTONOMOUS.md`。
- **工作目录**：`<WORKSPACE>/browser_compute`（预期部署路径，运行时应核验）；旧验证项目 `<SERVER_PATH>` **只读**，禁止编辑、运行会修改数据的脚本、重置、清理或向其写入缓存。必要时复制经允许的源码/公开测试资源到新工作区。不得进入/修改老师的 FigFlow，暂不动 6455。
- 终端用户要求：免安装、浏览器本地计算、原始数据不上传；不假定完整 Seurat/Scanpy 已兼容。研发服务器可安装构建依赖，**最终用户不安装**。
- **授权自主推进**：按 `docs/AUTONOMOUS_MODE.md`，T00 盘点完成后不等待人类确认，独立核验 Gate 通过即可顺序解锁 T01→T02→T05/T06/T07；支持不同研究方向并行推进。审查失败先修复后重验。仅越过不可变需求/原科研阈值、敏感数据外传、涉及原仓库写入或破坏性操作等，才必须停止请求人类许可。
- 主 Agent：`gpt-6.1-sol` High，负责任务和计划，不写实现也不直接审查代码，只看独立结果摘要、原始证据索引与反方意见；子 Agent `gpt-6.1-sol` Medium，**同一时刻最多 1 个在执行**，任务和目录独立；并发额度为 3（`max_concurrent_threads_per_session`），多出的 1 个额度只用于容纳已完成未回收的线程。
- **线程回收**：每次任务交接前，主 Agent 必须先 `wait_agent` 确认子 Agent 已结束、再用 `close_agent` 关闭其线程释放额度，之后才能派发下一位。已完成的线程不会自动让出额度（openai/codex#22779），这是 `agent thread limit reached` 的成因。
- **科学证据**：开发者不签发自己的 PASS；scientific_qa+code_reviewer+适用时 security_qa 独立审查；Skeptic 专门找反证。既有 PASS/FAIL 不覆盖，预设指标/阈值不得结果出来后修改。
- **状态持久化**：任务前后更新 `docs/STATE.md`、`docs/TASKBOARD.md`、`docs/DECISIONS.md`、`docs/EVIDENCE_INDEX.json`，详尽日志写 `runtime/` 或 `experiments/`；主上下文仅读一页摘要、必要索引，子 Agent 不共享聊天历史。
- **持续工作终点**：当前阶段完成，或所有可继续线路确实阻断，或发生必须人类决策的越界事项，或运行时/资源预算中断；先完成另一可行分支，再输出一次总结和明确续跑入口。不得假装可永久后台运行。
