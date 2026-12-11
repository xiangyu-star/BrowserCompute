> v3 自主模式已取代这里的每 Gate 用户批准要求；以 `docs/AUTONOMOUS_MODE.md` 为准。本页只保留协作模式参考。

# Agent 运行制度 — 独立分工，不是所有 Agent 一起聊天

## 为什么用这一模式
参考 Codex 项目级 `.codex/agents/*.toml` + `AGENTS.md`、Git worktree 隔离；借鉴分层管理、独立 QA、文件化状态与 checkpoint，但不引入额外分布式编排平台。首次只允许 `T00` 只读审计。主 Agent 不看代码，只看专门审查者报告与证据路径，并可以对未证明结论退回。未接入真实 Codex 时，配置文件是可供使用的提案，不是已启动的多 Agent。

## 模型等级（人类指定）
- 主调度（父会话）：GPT-6.1 Sol / `gpt-6.1-sol` **high**，负责规划、冲突合并、资源与决定建议，不编码、不查 PR 代码、不签科学 PASS。
- 全部子 Agent：`gpt-6.1-sol` **medium**；非常复杂的科学矛盾升级给人类批准再单次提升，不自行加大预算。
- **同一时刻最多 1 个子 Agent 在执行**。9 个角色是角色池，非每轮全部运行，每阶段只唤起真正需要的人。并发额度 `max_concurrent_threads_per_session = 3`：另 1 个额度专门容纳「已完成但未回收」的线程（上游已知缺陷 openai/codex#22779 / #39694），**不代表可以并行执行两个**。
- **交接前必须回收线程**：主 Agent 在派发下一位之前，必须 `wait_agent` 确认上一位已结束、`close_agent` 显式关闭其线程，并确认额度释放；否则会得到 `agent thread limit reached`。

## 生产节拍
1. 人类设定本轮目标和预算；父 Agent 读取 STATE+DECISIONS+任务板，生成可验证且文件边界明确的 Task Brief。
2. 仓库盘点只读；在确认工作区后，父 Agent 将互不写同一文件的任务并行委派，各 Worker 保留独立对话/分支/worktree，最长 2 次自行修复后升级。
3. Worker 提交证据及简短总结，不向父 Agent 广播过程日志。独立 Code Reviewer 检查 diff/构建；Scientific QA 不信任作者自证，复跑独立验证；Security QA 审核网络行为。
4. Skeptic 用与实现者**不同的新对话**看冻结 Task Brief、证据以及反例，提出反证。父 Agent 只接收标准结果摘要/否决结果和索引。
5. 有互相冲突的报告：自动标记 `DISPUTED`，父 Agent 不投票选赢家，不直接改指标；创建定向复现实验或上报人类。
6. 只有门槛达到、独立审查者签名（含证据路径）、人类批准适用方向后，writer 才更新 STATE+DECISIONS+下轮任务。

## 防主 Agent 失去判断力
- **主Agent不得看大段生成代码**不代表盲信：审查者是另一独立 agent，执行命令的机器证据和外部参考都是独立来源。
- 两份都写 PASS 不是科学成功，须对应独立参考、同版算法参数和浏览器真实环境记录。
- 指定 Skeptic 在架构选择前给出三类证据：反例、替代解释、什么现象会推翻当前假设。
- 若连续两轮都卡在同一类底层依赖：STOP，做成本/替代路线 RFC，而不是无限烧 Token。
- 每次调整方案先填写 `templates/CHANGE_REQUEST.md`、比较影响、保留失败证据；科研阈值/外传规则必须获人类批准。

## 上下文与 Token
**不共享聊天历史、只共享经过审核的工件**：主 Agent 默认只读 1 页 STATE、任务板、各 Worker 的 1 页报告；科学 QA 按需读冻结 reference/合同和指定输出；Coder 仅读相关源码及自己的 Task Brief。每人最少上下文，做完释放子对话。
- 长文首次处理建 `docs/SOURCE_MAP.md`，记录章节/页、版本/哈希、相关结论索引；后续只读索引和相关片段，不重复喂整本报告。
- 源码变化则按 Git SHA 和 `git diff` 更新受影响模块，不要重读全仓库。模块版本或验证合同 hash 变化时必须重新读相应原文，不得为了节约 Token 使用过期结论。
- 新对话启动只加载：AGENTS.md → STATE.md → DECISIONS.md 最近事项 → 本轮 TASK → 上轮 HANDOFF；如为独立审查者，再读相应不可压缩的冻结原始参考和测试数据哈希。
- `writer` 只能根据已经证实的报告更新 STATE；未获批准的内容放 `UNKNOWN/PROPOSED`，不得污染事实页。

## 具体沟通流
父→工人：目标/边界/文件所有权/参考位置/验收/截止/停止条件。工人→Reviewer：diff/可重现命令/结果原始证据。Reviewer→父：PASS/FAIL/INFRA/INVALID/PENDING + 阻断/证据路径。科学 QA 和安全 QA 各有独立否决权。父→人类：经过核验的结果、争议、花费、二选一及自己推荐的下一试验。

## 并行规则
只读 repo_mapping 与公开文档研究可并行；依赖仓库盘点与固定版本的真正编译实验不可抢跑；审查依赖作者工件；对同一个公用 contract 的修改必须先串行冻结后再并行。每个 worker 专属 worktree，公用参考和冻结数据只读，禁止在同一目录同时修改文件。

## 2026-10-11 最新用户调度修订
用户明确取消六轮硬阻断：方向/进度正确就持续到成功。与本文件旧数字上限冲突时，以WEBR_FIRST_GOAL.md v1.1 §8 Level D和ACTIVE_GOAL.md为准；保留历史累计轮次与FAIL，不清零，不因第6轮自动park或禁止第7。既有真实blocker仍需新技术方案，不能无依据重复同失败；科学阈值/独立QA/单专业working不变。当前无需逐项性能benchmark。
