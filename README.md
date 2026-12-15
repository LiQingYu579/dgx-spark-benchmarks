# DGX Spark 单机与双机实测

## [Qwen4 专题](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/)

两篇实测用的是同一款 Qwen4-35B-A3B。单机篇看一次回答能快多少，双机篇看几位工程师一起使用时，第二台机器能省下多少等待。

**[在线阅读](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/)**　·　**[下载两篇完整图文包](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dgx-spark-qwen4.zip)**

### 01　[单台 DGX Spark 跑 Qwen4，从 48 到 200 token/s，我们到底改了什么？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/single/)

同一道 50K 追问，生成 512 个 token 的用时从 **11.06 秒降到 2.99 秒**。对比三套推理配置，再看并发请求和百万 token 长文里的表现。

[图文 Markdown](qwen4/single/README.md) · [可编辑表格版](qwen4/single/editable.md) · [HTML 源文件](qwen4/single/index.html) · [原图](qwen4/single/images/)

### 02　[两台 DGX Spark 跑 Qwen4，怎么部署才适合多人共用？](https://liqingyu579.github.io/dgx-spark-benchmarks/qwen4/dual/)

同一批 50K 长文，单机同时读两份，双副本同时读四份，单条答完的中位数只差 **0.13 秒**。文中对比 TP2、PP2 和双副本，也模拟了 2、4、8 人共用时的代码查询。

[图文 Markdown](qwen4/dual/README.md) · [可编辑表格版](qwen4/dual/editable.md) · [HTML 源文件](qwen4/dual/index.html) · [原图](qwen4/dual/images/) · [测速明细与运行截图](qwen4/dual/measurements.md)

---

## 综合实测

### 单机｜128 GB 跑起 366 GB 的 DeepSeek

借 SSD 按需读取权重，DeepSeek V4.1 Flash 在半小时单路短题测试里，首字中位约 **5.6 秒**，答完约 **9.8 秒**。文中还测了 Qwen 的短问答、长文提取，以及本地生图、改图和带声视频。

[打开单机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/single/) · [读单机实测](single/128%20GB%20%E8%B7%91%E8%B5%B7%20366%20GB%20%E7%9A%84%20DeepSeek%EF%BC%8C%E4%B8%80%E5%8F%B0%20DGX%20Spark%20%E8%83%BD%E5%B9%B2%E5%A4%9A%E5%B0%91%E6%B4%BB%EF%BC%9F.md)

### 双机｜两台 DGX Spark，合跑还是分开跑？

两台 Spark 跑 Qwen3-30B-A3B，短题首字等待中位数从 **20.15 秒降到 0.42 秒**。同一批 720 条长短混合请求，两台合跑一份模型，**73 条达标**。两台各跑一份，**598 条达标**。文章也记录了单人生成长回答、320B GLM 检索和 235B 代码修复的结果。

[打开双机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/dual/) · [读双机实测](dual/%E4%B8%A4%E5%8F%B0%20DGX%20Spark%20%E8%B7%91%E8%B5%B7%E4%BA%86%20320B%20%E6%A8%A1%E5%9E%8B%EF%BC%8C%E8%B0%81%E8%BF%98%E5%9C%A8%E6%8E%92%E9%98%9F%EF%BC%9F.md)

![双机混合压测回放，TP2 和双副本的完整耗时 P95](dual/media/p95-replay.gif)
