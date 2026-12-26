# 生成与查看精度测评报告

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #15 · AutoEval v1.5.0

## 找到任务归档后的报告并判断能否与基线比较

精度任务执行并归档后，平台自动生成报告。在 **任务管理** 找到目标任务，点「查看报告」。也可以从 **报告管理** 将「任务类型」设为「精度」，按模型、创建人或分析状态缩小范围。

![报告列表同时显示报告 ID 和任务 ID。示例任务 bc84f47a 对应报告 17d2571d。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/reports.png)

*报告列表同时显示报告 ID 和任务 ID。示例任务 bc84f47a 对应报告 17d2571d。*

## 核对报告总览

打开报告后，先核对模型、生成时间、运行方式和数据集。查看「成功 / 清单样本」「范围」「证据」。列表中的「证据待校验」会在打开详情时触发检查，实际以详情结果为准。

![示例为 Lite 范围，成功 1/1、准确率 100.00%、证据已校验。智能分析未启用，仍可查看精度报告。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/report.png)

*示例为 Lite 范围，成功 1/1、准确率 100.00%、证据已校验。智能分析未启用，仍可查看精度报告。*

## 判断能否比较

切到 **数据集结果**，查看覆盖、准确率、基线和百分点差值。点「查看详情」核对该数据集结果。需要追溯单例时，通过「查看任务」返回 [样本执行记录](https://github.com/AISBench/autoeval-platform/wiki/Guide-12)。

![本次准确率为 100.00%，基线为 60.50%，页面标明「不可直接比较」。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/dataset.png)

*本次准确率为 100.00%，基线为 60.50%，页面标明「不可直接比较」。*

本例只测了 1 个样本，不能据此宣称比基线提升 39.5 个百分点。「所选清单完整」只说明所选范围完整，「有效历史」需单独核对。

若没有报告入口，检查结果归档是否完成和 [本轮日志](https://github.com/AISBench/autoeval-platform/wiki/Guide-05)。续跑后用「查看本轮报告」核对版本，记录报告 ID，保留旧版以便复查。

---

截图来源为本地报告目录及已有报告详情。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
