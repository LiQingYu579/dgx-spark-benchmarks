# DGX Spark 单机与双机实测

一台能跑多大的模型？第二台是该合跑一个模型，还是各接各的请求？两篇文章分别测了单机日常使用和双机部署时真正要等多久。

[打开网页版首页](https://liqingyu579.github.io/dgx-spark-benchmarks/)

## 单机｜128 GB 跑起 366 GB 的 DeepSeek

借 SSD 按需读取权重，DeepSeek V4.1 Flash 在半小时单路短题测试里，首字中位约 **5.6 秒**，答完约 **9.8 秒**。文中还测了 Qwen 的短问答、长文提取，以及本地生图、改图和带声视频。

[打开单机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/single/128%20GB%20%E8%B7%91%E8%B5%B7%20366%20GB%20%E7%9A%84%20DeepSeek%EF%BC%8C%E4%B8%80%E5%8F%B0%20DGX%20Spark%20%E8%83%BD%E5%B9%B2%E5%A4%9A%E5%B0%91%E6%B4%BB%EF%BC%9F%EF%BC%88%E4%BA%92%E5%8A%A8%E7%BD%91%E9%A1%B5%E7%89%88%EF%BC%89.html) · [读单机实测](single/128%20GB%20%E8%B7%91%E8%B5%B7%20366%20GB%20%E7%9A%84%20DeepSeek%EF%BC%8C%E4%B8%80%E5%8F%B0%20DGX%20Spark%20%E8%83%BD%E5%B9%B2%E5%A4%9A%E5%B0%91%E6%B4%BB%EF%BC%9F.md)

## 双机｜两台跑起了 320B 模型，谁还在排队？

同一个 Qwen 模型，各发 720 条长短混合请求。两台合跑一份模型，**73 条达标**。两台各跑一份，**598 条达标**。文章也记录了单人生成长回答、320B GLM 检索和 235B 代码修复的结果。

[打开双机互动版](https://liqingyu579.github.io/dgx-spark-benchmarks/dual/%E4%B8%A4%E5%8F%B0%20DGX%20Spark%20%E8%B7%91%E8%B5%B7%E4%BA%86%20320B%20%E6%A8%A1%E5%9E%8B%EF%BC%8C%E8%B0%81%E8%BF%98%E5%9C%A8%E6%8E%92%E9%98%9F%EF%BC%9F%EF%BC%88%E4%BA%92%E5%8A%A8%E7%BD%91%E9%A1%B5%E7%89%88%EF%BC%89.html) · [读双机实测](dual/%E4%B8%A4%E5%8F%B0%20DGX%20Spark%20%E8%B7%91%E8%B5%B7%E4%BA%86%20320B%20%E6%A8%A1%E5%9E%8B%EF%BC%8C%E8%B0%81%E8%BF%98%E5%9C%A8%E6%8E%92%E9%98%9F%EF%BC%9F.md)

![双机混合压测回放，TP2 和双副本的完整耗时 P95](dual/media/p95-replay.gif)
