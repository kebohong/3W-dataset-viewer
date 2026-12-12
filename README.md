# 3W Dataset 2.0.0 可视化看板

离线单页看板，浏览 3W 油井数据集的规模、事件分布、变量质量、油井差异与时序样本。数据内嵌于 HTML，无后端、无网络请求，打开 `index.html` 即用。

## 数据集

- 归档：[3W Dataset 2.0.0 · Figshare](https://doi.org/10.6084/m9.figshare.29205836.v1)，CC BY 4.0
- 数据论文：[Scientific Data, 2026, 13(1): 949](https://doi.org/10.1038/s41597-026-07225-z)
- 项目主页：[petrobras/3W](https://github.com/petrobras/3W)

本仓库不分发原始 Parquet 文件；页面内的统计数字与 22 条时序片段由归档复算、提取而来，属原数据集的衍生内容，仍按 CC BY 4.0 使用。

## 规模

| 项目 | 数值 |
|---|---|
| 归档规模 | 2,228 个 Parquet 文件，1.67 GiB |
| 观测行 | 76,587,318 |
| 变量 | 27 个 |
| 真实井号 | 40 |
| 来源构成 | 真实 1,119 文件；仿真 1,089；手绘 20 |
| 目录构成 | 正常 594；异常 1,634 |

## 页面

- **总览**：规模指标、异常类别分布、样例时序
- **事件与状态**：9 类不良事件、7 类过渡标签、9 种作业状态
- **变量质量**：27 个变量的缺失与恒定情况
- **油井对比**：40 口真实井的记录量排行
- **时序样本**：22 条片段，三图共享时间轴，附 class 色带
- **文件明细**：2,228 行明细表，支持筛选与导出 CSV
- **统计口径与来源**：指标定义、核验结果与引用链接

## 引用

```bibtex
@article{vazvargas2026_3w,
  title   = {3W Dataset 2.0.0: a realistic and public dataset with rare undesirable real events in oil wells},
  author  = {Vaz Vargas, Ricardo Emanuel and de Melo Junior, Afrânio José and de Campos Lima, Cláudio Benevenuto and others},
  journal = {Scientific Data},
  volume  = {13},
  number  = {1},
  pages   = {949},
  year    = {2026},
  doi     = {10.1038/s41597-026-07225-z}
}
```

## 许可

- **数据**：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)，版权归 Petrobras 3W 项目作者。
- **图表库**：ECharts 5.6.1（含 zrender），Apache-2.0，声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，全文见 [LICENSE-APACHE](LICENSE-APACHE)。
- **本仓库代码**：保留所有权利。
