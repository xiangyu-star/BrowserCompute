# BrowserCompute

面向**终端免安装、未发表生信数据零上传**的浏览器本地计算需求而设计的 **9 角色自主多智能体协同框架**，并包含基于该框架在 Chromium / WebR 环境下跑通的 PBMC3K 单细胞分析全链阶段成果与独立核验报告。

## 核心架构：9 角色多智能体协同

框架定义位于 [`.codex/config.toml`](.codex/config.toml)、[`.codex/agents/`](.codex/agents/) 与 [`AGENTS.md`](AGENTS.md)，将复杂跨端生信移植任务拆分为**实现、独立审查、反方否证与状态交接**四类职责：

| 角色 | 配置文件 | 职责边界 |
| :--- | :--- | :--- |
| `repo_mapper` | `.codex/agents/repo_mapper.toml` | 只读仓库分析与依赖索引 |
| `webr_port` | `.codex/agents/webr_port.toml` | WebR / R WASM 路线移植与实现 |
| `pyodide_port` | `.codex/agents/pyodide_port.toml` | Pyodide / Python WASM 路线探索 |
| `native_wasm_port` | `.codex/agents/native_wasm_port.toml` | 原生 C/C++ 算法（如 igraph/Leiden）编译至 WASM |
| `scientific_qa` | `.codex/agents/scientific_qa.toml` | 独立科学数值一致性核验（对照官方 Native R / Seurat） |
| `code_reviewer` | `.codex/agents/code_reviewer.toml` | 独立代码质量、接口与回归审查 |
| `security_qa` | `.codex/agents/security_qa.toml` | 零上传边界与前端资源安全审查 |
| `skeptic` | `.codex/agents/skeptic.toml` | 反方否证角色，专门寻找漏洞、边界失效与伪通过 |
| `writer` | `.codex/agents/writer.toml` | 交接文档与上下文压缩 |

### 协同治理机制

- **上下文隔离与持久化状态**：主智能体负责规划与调度，子智能体不共享冗长对话历史，通过 [`docs/STATE.md`](docs/STATE.md)、[`docs/DECISIONS.md`](docs/DECISIONS.md) 等外部持久化文档完成跨轮次接力。
- **并发与线程回收**：遵循严格并发配额，每次子任务交接前显式确认结束并回收线程，防止会话线程耗尽。
- **开发者不自签通过**：任何实现角色均不能自签 `PASS`，必须由独立审查角色与反方 `skeptic` 基于冻结数值契约与原始证据放行，历史 `FAIL` 完整保留。

## 浏览器本地单细胞分析实证结果（PBMC3K）

在真实 Chromium + WebR 环境下，从本地原始 10x 计数文件（`matrix.mtx` + `genes.tsv` + `barcodes.tsv`，原始 `32,738 × 2,700`）本地跑通：

`raw counts → QC → LogNormalize → VST / HVG → Scaling & PCA → KNN / SNN → Leiden 聚类 → UMAP → Marker 绘图`

### 与官方 Native R / Seurat 5.3.1 同次对照（节选自 [`results/w8_pbmc3k/REPORT.md`](results/w8_pbmc3k/REPORT.md)）

| 对照指标（vs. Native R / Seurat 5.3.1） | WebR 路径 | JS 候选路径 |
| :--- | ---: | ---: |
| 归一化最大误差 | `8.88e-16` | `6.22e-15` |
| Top 2000 高变基因（HVG）重合数 | **2000 / 2000** | **2000 / 2000** |
| PCA Top 10 最小余弦相似度 | `0.999263` | `0.999966` |
| KNN 平均 Jaccard | `0.988154` | `0.979880` |
| 聚类 ARI | **0.975533** | **0.987797** |
| Top 20 Marker Jaccard | `0.90476 – 1.0` | `0.90476 – 1.0` |

### 真实浏览器本地出图（W8 阶段成品）

| QC | PCA |
| :---: | :---: |
| ![W8 QC](results/w8_pbmc3k/W8_QC.png) | ![W8 PCA](results/w8_pbmc3k/W8_PCA.png) |

| UMAP | Marker DotPlot |
| :---: | :---: |
| ![W8 UMAP](results/w8_pbmc3k/W8_UMAP.png) | ![W8 Marker DotPlot](results/w8_pbmc3k/W8_marker_dotplot.png) |

> **诚实边界说明**（详见 [`docs/JS_WEBR_SEURAT_COVERAGE.md`](docs/JS_WEBR_SEURAT_COVERAGE.md)）：上述验证针对固定公开 PBMC3K 连续链条，不声称完整 `Seurat` 全量 API 迁移、任意数据自动注释或 SCTransform / batch integration / spatial 支持。

## 目录结构

```text
BrowserCompute/
├── AGENTS.md                        # 主/子智能体分工、线程回收与证据纪律
├── .codex/
│   ├── config.toml                  # 多智能体注册与并发配置
│   └── agents/                      # 9 个专家角色定义（*.toml）
├── docs/                            # 运行模型、自治边界、覆盖口径与状态记录
├── prompts/                         # 各阶段启动与续跑提示词
└── results/w8_pbmc3k/               # Chromium/WebR 真实出图、溯源清单与对照报告
```
