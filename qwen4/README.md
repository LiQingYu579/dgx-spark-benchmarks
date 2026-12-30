# Qwen4 专题 · DGX Spark 单机与双机实测

两篇实测用的是同一款 Qwen4-35B-A3B。单机篇看一次回答能快多少，双机篇看几位工程师一起使用时，第二台机器能省下多少等待。

**[在线阅读](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/)**　·　**[下载两篇完整图文包](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dgx-spark-qwen4.zip)**

### 01　[单台 DGX Spark 跑 Qwen4，从 48 到 200 token/s，我们到底改了什么？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/single/)

同一道 50K 追问，生成 512 个 token 的用时从 **11.06 秒降到 2.99 秒**。对比三套推理配置，再看并发请求和百万 token 长文里的表现。

[图文 Markdown](single/README.md) · [可编辑表格版](single/editable.md) · [HTML 源文件](single/index.html) · [原图](single/images/)

### 02　[两台 DGX Spark 跑 Qwen4，怎么部署才适合多人共用？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dual/)

同一批 50K 长文，单机同时读两份，双副本同时读四份，单条答完的中位数只差 **0.13 秒**。文中对比 TP2、PP2 和双副本，也模拟了 2、4、8 人共用时的代码查询。

[图文 Markdown](dual/README.md) · [可编辑表格版](dual/editable.md) · [HTML 源文件](dual/index.html) · [原图](dual/images/) · [测速明细与运行截图](dual/measurements.md)

## 文件说明

解压后，单机篇在 `single/`，双机篇在 `dual/`。两篇的文件结构相同。

- `index.html` 可直接用浏览器离线打开。双机篇的[旧版互动图表](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dual/interactive.html)保存在 `dual/interactive.html`。
- `README.md` 是图文稿，`editable.md` 保留可编辑的数据表格。
- `images/` 存放配图。移动 Markdown 稿件时请保留同级图片目录。
- `dual/measurements.md` 补充双机篇第二章的测速数据和运行截图。
