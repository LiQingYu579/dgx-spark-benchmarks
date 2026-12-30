# DGX Spark 单机与双机实测

## [Qwen4 专题](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/)

单机篇测 Qwen4 的生成速度，双机篇对比多人共用时的部署方式，第三篇用 Qwen4 和 DeepSeek 实测 Agent 写代码的等待时间和验收结果。

**[在线阅读](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/)**　·　**[下载三篇完整图文包](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dgx-spark-qwen4.zip)**

### 01　[单台 DGX Spark 跑 Qwen4，从 48 到 200 token/s，我们到底改了什么？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/single/)

同一道 50K 追问，生成 512 个 token 的用时从 **11.06 秒降到 2.99 秒**。对比三套推理配置，再看并发请求和百万 token 长文里的表现。

[图文 Markdown](qwen4/single/README.md) · [可编辑表格版](qwen4/single/editable.md) · [HTML 源文件](qwen4/single/index.html) · [原图](qwen4/single/images/)

### 02　[两台 DGX Spark 跑 Qwen4，怎么部署才适合多人共用？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dual/)

同一批 50K 长文，单机同时读两份，双副本同时读四份，单条答完的中位数只差 **0.13 秒**。文中对比 TP2、PP2 和双副本，也模拟了 2、4、8 人共用时的代码查询。

[图文 Markdown](qwen4/dual/README.md) · [可编辑表格版](qwen4/dual/editable.md) · [HTML 源文件](qwen4/dual/index.html) · [原图](qwen4/dual/images/) · [测速明细与运行截图](qwen4/dual/measurements.md)

### 03　[两台 DGX Spark 跑 Qwen4 和 DeepSeek，几个人能同时用 Agent 写代码？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/agent/)

用 WorkBuddy 和 Claude Code 做 TinyDB 和 Bottle 的 24 项开发任务。四人共用两份 Qwen4，单项等待时间中位数分别为 **46 秒和 64 秒**。两人共用一份 DeepSeek V4 Flash，96 次尝试中有 **49 次**触及十分钟上限。

[图文 Markdown](qwen4/agent/README.md) · [HTML 源文件](qwen4/agent/index.html) · [原图](qwen4/agent/images/)

---

## 综合实测

### 单机｜128 GB 跑起 366 GB 的 DeepSeek

借 SSD 按需读取权重，DeepSeek V4.1 Flash 在半小时单路短题测试里，首字中位约 **5.6 秒**，答完约 **9.8 秒**。文中还测了 Qwen 的短问答、长文提取，以及本地生图、改图和带声视频。

[打开单机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/single/) · [图文版（.md）](single/128%20GB%20%E8%B7%91%E8%B5%B7%20366%20GB%20%E7%9A%84%20DeepSeek%EF%BC%8C%E4%B8%80%E5%8F%B0%20DGX%20Spark%20%E8%83%BD%E5%B9%B2%E5%A4%9A%E5%B0%91%E6%B4%BB%EF%BC%9F.md) · [可编辑表格版（.md）](single/editable.md)

### 双机｜两台 DGX Spark 跑大模型，合跑一份，还是各跑一份？

用 Qwen3.8-Flash-Next 生成 512 个 token，单机要 **11.91 秒**，两台用张量并行（TP2）合跑只要 **7.83 秒**。换成开发组共用，两台各跑一份模型（双副本）更快。

半小时内，TP2 和双副本都答完了 720 条请求。逐条对照其中的 648 条短问题，双副本平均每条少等 **31.35 秒**，其中 **22.22 秒**省在首字之后。

[打开双机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/dual/) · [图文版（.md）](dual/%E4%B8%A4%E5%8F%B0%20DGX%20Spark%20%E8%B7%91%E8%B5%B7%E4%BA%86%20320B%20%E6%A8%A1%E5%9E%8B%EF%BC%8C%E8%B0%81%E8%BF%98%E5%9C%A8%E6%8E%92%E9%98%9F%EF%BC%9F.md) · [可编辑表格版（.md）](dual/editable.md)
