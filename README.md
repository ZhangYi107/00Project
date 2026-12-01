# 00Project

四物种小脑颗粒细胞（GC）发育重分析。使用人、小鼠、负鼠、狨猴的原四物种参考，另纳入人类 Aldinger 2021 和 Tan 2023。沿已核准复用的共享拟时序，从全基因 RNA 表达重新计算通路活性。后续按对应状态和样本核对 ATAC 调控证据。

| 路径 | 用途 |
|---|---|
| `data/raw/` | 作者提供的 RNA、ATAC 数据及外部研究输入 |
| `data/reference/` | 同源映射、通路成员、基因组资源，以及按来源分开的冻结表达或轨迹输入 |
| `data/metadata/` | 样本、供体、发育阶段、候选通路清单 |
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
