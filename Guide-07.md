# 同一数据集串行测评多次

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #7 · AutoEval v1.5.0

## 用 5 个样本连续测 3 次

进入 **控制台 → 精度测评**，选择已登记的模型服务和候选 SSH 主机。准备一份与执行配置匹配的 GPQA Lite 清单。

## 设置次数

1. 在「数据集与样本范围」只勾选 GPQA。选定 [执行配置](https://github.com/AISBench/autoeval-platform/wiki/Guide-09) 和 `Lite · 5 个样本`。
2. 在 GPQA 行把「测评次数」从 `1` 改为 `3`，允许范围为 1 至 10 的整数。
3. 核对右侧摘要显示 **1 个数据集、3 个作业、15 个样本**。同一份 5 样本清单会执行 3 遍，独立样本仍为 5 个。

![模拟示例停在环境检查前。测评次数在数据集行，作业总数见右侧摘要。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/repeat.png)

*模拟示例停在环境检查前。测评次数在数据集行，作业总数见右侧摘要。*

## 指定作业顺序

在「执行策略 → 测评作业之间」选择 **串行执行**，确认同时运行的作业上限为 1。下方的样本并发控制单个作业内部的处理方式，不能用于设置测评次数。

![3 个作业按顺序执行，每次运行 1 个。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/serial.png)

*3 个作业按顺序执行，每次运行 1 个。*

执行「环境检查」，通过后再次核对配置、样本量和资源预算，再点「提交测评」。进入任务的「指标概览」，切换「数据集与测评序号」到第 2 次并查看样本，确认只显示该次记录。按相同方式核对第 1、3 次。续跑轮次与这里的测评序号分别记录。

---

截图来源为当前前端与浏览器回归用例的模拟接口。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
