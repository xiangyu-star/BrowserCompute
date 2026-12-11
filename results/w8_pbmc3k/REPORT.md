# 官方 PBMC3K：原始文件到浏览器全流程阶段报告
2026-10-10。固定公开PBMC的连续浏览器链与限定科学比较完成；长期Goal ACTIVE，原包兼容升级继续。旧报告/FAIL保留。

本地未压缩matrix.mtx+genes.tsv/features.tsv+barcodes.tsv→parser Worker→QC→LogNormalize→HVG→scaling/PCA→邻域/图→聚类→UMAP→marker→4真实R图与下载。原32738×2700/2286884非零，QC后13714×2638/2238732非零，2000HVG/50PC；只支持冻结公开PBMC，非任意数据。

Chromium153.0.8010.12，WebR0.6.0/R4.6.0，baseR sparse QC/归一化、Seurat5.3.1 VST源码+adapter、prcomp/DGESDD、scran.js4.0.9 KNN/UMAP+canonicalSNN、原igraph0.10.15 WASM Leiden、原R4.4.3 Wilcoxon源码在WebR执行。此验收链未加载Matrix/SeuratObject/Seurat包，不能称完整Seurat迁移。官方参照NativeR4.4.3/Seurat5.3.1/SeuratObject5.4.0/Matrix1.7.6/Presto1.0.0/irlba2.3.7/uwot0.2.5；JS为冻结同次scran4.0.9完整浏览器候选。

独立rawfile全链172.757秒，61科学导出+4PNG逐字节等于已验W8，输入/显示/下载/网络/清理通过。import取消旧FAIL保留，首修后15checks0FAIL，无R误启动/同页重试正常。91科学资产/25科学调用plot定义/parser独立不变，继承全链不重复science。

| 对官方Native | WebR | JS |
|---|---:|---:|
| normalization最大误差 | 8.88e-16 | 6.22e-15 |
| 同次Top2000 HVG重合 | 2000 | 2000 |
| PCA Top10最小cos | .999263 | .999966 |
| KNN平均Jaccard | .988154 | .979880 |
| 聚类ARI | .975533 | .987797 |
| UMAP到Native k30邻域Jaccard | .66790–.69179 | .65495–.68235 |
| Top20marker Jaccard | .90476–1 | .90476–1 |
| Top50marker Jaccard | .88679–1 | .96078–1 |
| 9组one-vs-rest返回markers | 11670 | 11595 |

三方独立364checks0FAIL，SCI_PASS_NARROW；JS partition/Top50更近，WebRgraph/UMAP邻域更近，无总体优胜/biology真值结论。同次JS2000一致，旧组件1999边界差异另存。Native科学输出可信，末metadata CLIexit1/nnz误读保留METADATA_GLUE_FAIL；实际retainednnz2238732有勘误。

JS52.813秒与WebR历史独立171.865秒、本次172.757秒非公平速度比：初始化、scaling范围、算法/seed、图和marker语义不同。本次不含parser/download，memory采样非真实峰值/直接heap；低内存未验。

四图原字节来自本次独立Chromium rawfile全链真实R绘图，UMAP计算为hybrid。来源hash见FIGURE_PROVENANCE.json。

![真实R QC](W8_QC.png)

![真实R PCA](W8_PCA.png)

![hybrid UMAP / R图](W8_UMAP.png)

![真实R marker图](W8_marker_dotplot.png)

已验：固定PBMC连续链、本地原文件浏览器入口、组件窄数值/结构、Native/JS/WebR同次终点比较。未验：完整原Seurat包、官方默认完全等价、自动PC选择/独立annotation/biology泛化、gzip/tar/任意输入、公平性能/真正heap峰值、发布许可证门禁。

下一阶段已派原Matrix真实Chromium Worker加载及同PBMC稀疏调用，先官方WebR/rwasm兼容包，缺包再定向构建；随后SeuratObject真实依赖、PC/marker解释、公平benchmark。可用hybrid链继续保留。

证据：../../runtime/webr_raw10x_20261009/reviews/code/repair1/RESULT_CARD.md；../../runtime/official_pbmc3k_qa_20261009/threeway/REPORT.md；../../runtime/official_native_pbmc3k_20261009/reviews/code/RESULT_CARD.md。运行入口：../../runtime/webr_raw10x_20261009/COMMANDS.txt。
