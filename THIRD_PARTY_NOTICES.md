# 第三方组件声明 / Third-Party Notices

本仓库（3W Dataset 2.0.0 阅览看板）的 `index.html` 为单文件离线页面，以下第三方软件以**原样内联**方式打包，未修改其源代码。

## ECharts 5.6.1（含 zrender 5.6.1）

- 项目主页：<https://echarts.apache.org/>
- 源码仓库：<https://github.com/apache/echarts>
- 许可：Apache License 2.0（<https://www.apache.org/licenses/LICENSE-2.0>）
- 版权声明：

```text
Copyright 2013-2025 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (https://www.apache.org/).
```

zrender 为 ECharts 的底层渲染库：

- 项目主页：<https://github.com/ecomfe/zrender>
- 许可：Apache License 2.0
- 版权声明：

```text
Copyright (c) 2013-2025 Baidu Inc. and other contributors
```

ECharts 与 zrender 的 Apache-2.0 许可全文见本仓库 [`LICENSE-APACHE`](LICENSE-APACHE)，内联脚本开头亦保留了原始版权与许可头。

## 数据：3W Dataset 2.0.0

- 归档：[3W Dataset 2.0.0 · Figshare](https://doi.org/10.6084/m9.figshare.29205836.v1)
- 许可：[Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)
- 版权归 Petrobras 3W 项目作者所有（Ricardo Emanuel Vaz Vargas 等）。
- 本仓库不重新分发原始 Parquet 数据；页面内嵌的统计 JSON 与 22 条时序片段是对该数据集的复算结果与提取片段，属于衍生内容，仍按 CC BY 4.0 许可使用。

## 其他

页面未使用任何外链 CDN、网络字体或运行时网络请求；除上述组件与数据外，不包含其他第三方代码。
