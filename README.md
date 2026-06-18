# SciPy Stats Learning Project

## 1. 项目背景

本项目是一个面向 Python 数据分析、商业化分析、产品分析、游戏数据分析、A/B Test 和计量经济学基础衔接的统计学习项目。

项目核心围绕 `scipy.stats` 展开，目标不是零散记录函数用法，而是用项目化方式系统学习概率分布、描述统计、抽样分布、置信区间、假设检验、转化率检验、非参数检验、Bootstrap、置换检验和 A/B Test 综合分析。

本项目希望体现以下能力：

1. 使用 Python 进行统计分析；
2. 使用 `scipy.stats` 解决常见概率统计问题；
3. 用模拟数据解释统计学概念；
4. 将统计推断方法应用到 A/B Test 和业务分析场景；
5. 将学习过程整理成可展示的 GitHub / 作品集项目。

------

## 2. 项目目标

本项目的主要目标包括：

1. 系统学习 `scipy.stats` 的核心概率统计功能；
2. 理解常见概率分布及其业务含义；
3. 掌握描述统计、标准误、抽样分布和中心极限定理；
4. 掌握置信区间和假设检验的基本逻辑；
5. 能够分析均值类指标和转化率类指标；
6. 能够解释 t 检验、卡方检验、Fisher 精确检验、非参数检验、Bootstrap 和置换检验；
7. 构建一个完整的 A/B Test 分析案例；
8. 为后续学习 `statsmodels`、回归分析、计量经济学和因果推断打基础。

------

## 3. 技术栈

本项目主要使用：

```python
import numpy as np
import pandas as pd
import scipy.stats as stats
import matplotlib.pyplot as plt
```

核心工具说明：

| 工具             | 作用                                     |
| ---------------- | ---------------------------------------- |
| NumPy            | 数组计算、随机数生成、模拟数据           |
| pandas           | 表格数据处理、分组聚合、指标计算         |
| scipy.stats      | 概率分布、统计检验、置信区间、重抽样方法 |
| matplotlib       | 数据可视化                               |
| Jupyter Notebook | 展示学习过程、代码和分析结论             |

------

## 4. 项目结构

```text
SciPy_Stats_Learning_Project
│
├─README.md
├─pyproject.toml
├─requirements.txt
├─.gitignore
│
├─notebooks
│  ├─01_distribution_basics.ipynb
│  ├─02_descriptive_statistics.ipynb
│  ├─03_clt_simulation.ipynb
│  ├─04_confidence_interval.ipynb
│  ├─05_t_test.ipynb
│  ├─06_conversion_rate_test.ipynb
│  ├─07_correlation_nonparametric.ipynb
│  ├─08_resampling_methods.ipynb
│  └─09_ab_test_case.ipynb
│
├─scripts
│  ├─simulate_data.py
│  ├─plot_utils.py
│  └─stats_utils.py
│
├─data
│  ├─raw
│  └─processed
│
├─figures
│
├─outputs
│  ├─tables
│  └─reports
│
└─docs
   ├─scipy_stats_function_map.md
   ├─statistical_test_notes.md
   └─ab_test_method_notes.md
```

------

## 5. 学习路线

### 01. Probability Distribution Basics

对应文件：

```text
notebooks/01_distribution_basics.ipynb
```

主要内容：

- 正态分布、t 分布、卡方分布、F 分布；
- 二项分布、伯努利分布、泊松分布、指数分布、Beta 分布；
- `pdf`、`pmf`、`cdf`、`sf`、`ppf`、`rvs`、`mean`、`var`；
- 用图形展示不同分布的形状；
- 解释概率分布在业务分析中的含义。

------

### 02. Descriptive Statistics

对应文件：

```text
notebooks/02_descriptive_statistics.ipynb
```

主要内容：

- 均值、方差、标准差、标准误；
- 偏度、峰度、分位数；
- `stats.describe`、`stats.sem`、`stats.skew`、`stats.kurtosis`；
- 模拟用户消费、订单金额、游戏时长等偏态数据；
- 解释标准差和标准误的区别。

------

### 03. Sampling Distribution and CLT

对应文件：

```text
notebooks/03_clt_simulation.ipynb
```

主要内容：

- 使用非正态分布生成总体数据；
- 重复抽样并观察样本均值分布；
- 比较样本量 n=10、n=30、n=100 时抽样分布的变化；
- 解释中心极限定理；
- 解释为什么 A/B Test 中经常使用正态近似。

------

### 04. Confidence Interval

对应文件：

```text
notebooks/04_confidence_interval.ipynb
```

主要内容：

- 点估计；
- 标准误；
- 置信区间；
- `stats.t.interval`；
- `stats.norm.interval`；
- 手动计算置信区间并和 SciPy 结果对比；
- 将置信区间解释为业务不确定性范围。

------

### 05. T Test

对应文件：

```text
notebooks/05_t_test.ipynb
```

主要内容：

- 单样本 t 检验；
- 双样本 t 检验；
- 配对样本 t 检验；
- `stats.ttest_1samp`；
- `stats.ttest_ind`；
- `stats.ttest_rel`；
- 解释 t statistic、p-value、`equal_var=False`；
- 用收入、订单金额、游戏时长等指标做案例。

------

### 06. Conversion Rate Test

对应文件：

```text
notebooks/06_conversion_rate_test.ipynb
```

主要内容：

- 二项检验；
- 卡方独立性检验；
- Fisher 精确检验；
- `stats.binomtest`；
- `stats.chi2_contingency`；
- `stats.fisher_exact`；
- 解释转化率为什么可以理解为 0/1 变量的均值；
- 用 A/B Test 转化率案例解释统计结论。

------

### 07. Correlation and Nonparametric Tests

对应文件：

```text
notebooks/07_correlation_nonparametric.ipynb
```

主要内容：

- Pearson 相关；
- Spearman 相关；
- Kendall 相关；
- 正态性检验；
- 方差齐性检验；
- Mann-Whitney U 检验；
- Wilcoxon 检验；
- Kruskal-Wallis 检验；
- 解释什么时候不应机械依赖 t 检验。

------

### 08. Resampling Methods

对应文件：

```text
notebooks/08_resampling_methods.ipynb
```

主要内容：

- Bootstrap 置信区间；
- permutation test；
- `stats.bootstrap`；
- `stats.permutation_test`；
- 比较 t 检验、非参数检验、Bootstrap 和置换检验的区别。

------

### 09. A/B Test Case

对应文件：

```text
notebooks/09_ab_test_case.ipynb
```

主要内容：

- 构造完整 A/B Test 模拟数据集；
- 包含用户 ID、实验组、是否点击、是否转化、收入、游戏时长等字段；
- 分析转化率、收入均值、游戏时长的组间差异；
- 使用 t 检验、卡方检验、Bootstrap 和 permutation test；
- 输出完整业务结论。

------

## 6. 统计检验解释模板

每次进行统计检验时，都按照以下模板解释：

```text
1. 原假设 H0：
2. 备择假设 H1：
3. 使用的检验方法：
4. 检验统计量：
5. p-value：
6. 显著性水平：
7. 是否拒绝原假设：
8. 统计解释：
9. 业务解释：
10. 注意事项：
```

------

## 7. 项目当前进度

| Stage | Topic                           | Status      | Output                                 |
| ----- | ------------------------------- | ----------- | -------------------------------------- |
| 01    | Project Setup & README          | Completed   | README.md, pyproject.toml              |
| 02    | Probability Distribution Basics | In Progress | notebooks/01_distribution_basics.ipynb |



------

## 8. 项目收获

通过本项目，希望最终能够形成以下能力：

1. 能够解释常见概率分布的含义；
2. 能够使用模拟方法理解抽样分布和中心极限定理；
3. 能够计算和解释置信区间；
4. 能够根据业务问题选择合适的统计检验；
5. 能够分析 A/B Test 中的均值指标和转化率指标；
6. 能够用 Python 输出清晰的统计分析结论；
7. 能够将统计学、A/B Test 和计量经济学基础联系起来。

------

## 9. 后续扩展方向

本项目完成后，可以继续扩展到：

1. `statsmodels` 回归分析；
2. 线性回归和广义线性模型；
3. 计量经济学中的 OLS、固定效应、DID、IV；
4. 因果推断基础；
5. 更完整的实验分析框架；
6. 真实业务数据集上的 A/B Test 分析。