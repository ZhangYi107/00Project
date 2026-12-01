# 00Project

四物种小脑颗粒细胞（GC）发育重分析。使用人、小鼠、负鼠、狨猴的原四物种参考，另纳入人类 Aldinger 2021 和 Tan 2023。本轮复用已冻结的共享拟时序，从全基因 RNA 表达重新计算通路活性。后续按对应状态和样本核对 ATAC 调控证据。

| 路径 | 用途 |
|---|---|
| `data/raw/` | 作者提供的 RNA、ATAC 数据及外部研究输入 |
| `data/reference/` | 同源映射、通路成员、基因组资源，以及按来源分开的冻结表达或轨迹输入 |
| `data/metadata/` | 样本、供体、发育阶段和原 93 项通路清单 |
| `data/manifests/` | 集群输入文件的来源、目标和核验记录 |
| `scripts/` | 分析与绘图脚本 |
| `pbs/` | PBS 作业提交脚本 |
| `envs/` | 此项目安装的软件环境 |
| `logs/` | 作业标准输出、错误及运行日志 |
| `results/data/` | 每步计算结果和重绘图件所需的底表 |
| `results/figures/` | 图件 |

Git 同步说明、分析脚本和 PBS 脚本。科学数据、供体信息、作业输出和安装环境在集群内管理。新克隆到本地后可执行以下命令建立空的运行目录。

```sh
mkdir -p data/{raw,reference,metadata,manifests} results/{data,figures} logs envs
```

## 重分析输入入口

| 内容 | 集群项目内路径 |
|---|---|
| 四物种作者 RNA、ATAC 对象 | `data/raw/rna/four_species/`、`data/raw/atac/atlas/` |
| Aldinger 和 Tan 的作者 RNA、GC 全基因表达、供体映射 | `data/raw/rna/` 下各研究目录、`data/reference/expression/`、`data/metadata/refine/` |
| 原四物种 DPT、含人类外部投射的冻结逐细胞表 | `data/reference/trajectory/A12/`、`data/reference/trajectory/A19_r9/joint_umap_cells.csv.gz`，使用投射表时检查 `pseudotime_supported` |
| 3,792 项候选与人源 Hallmark 成员 | `data/reference/pathways/refine_sources/` |
| 原生基因注释和四物种同源关系 | `data/reference/pathways/`、`data/reference/orthology/` |
| ATAC 状态片段及索引、物种原生峰、参考组装、chain 与 motif | `data/reference/atac/` |

`data/reference/legacy_source_data` 保留旧项目共享数据的原链接目标，供核对原始归档。实际选入的数据以新项目 `data/manifests/` 下的逐文件清单为准。候选通路表用于后续过滤，正式分析尚待运行。

## 本地与集群同步

在集群登录后的 `~/00Project` 或本地克隆目录执行 `git pull --ff-only`。修改脚本或 PBS 后，使用 `git add` 指定相应文件，提交后执行 `git push`，另一端再次拉取即可取得同一版本。
