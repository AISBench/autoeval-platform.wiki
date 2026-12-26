# 从汇总指标追溯样本结果

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #12 · AutoEval v1.5.0

## 核对一份报告中的分数来自哪些样本

从 **任务管理 → 查看 → 运行概览** 进入已完成的任务。以 AutomationBench 任务 `bc84f47a` 为例，先核对计划样本、执行成功、执行异常和缺测样本，再看判分准确率和报告有效性。

![示例的计划样本和执行成功均为 1，执行异常和缺测均为 0。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/automation.png)

*示例的计划样本和执行成功均为 1，执行异常和缺测均为 0。*

## 定位到单个样本

1. 在「指标概览」选定数据集。多次测评还要核对测评序号。比较用量时统一选择「本版选中用量」或「截至本版累计用量」，避免混用。
2. 从准确率卡片点「查看已评分样本」，或从执行失败率卡片点「查看执行失败样本」。检查覆盖数和筛选条件。
3. 在「样本执行记录」输入样本 ID，选择执行状态，点 **筛选**。核对尝试序号、执行状态、得分和耗时，再点「查看证据」。只读检查时无需点击「重试此 Case」。

![图中准确率卡片为正确 1/1，样本行第 1 次尝试的得分为 1.00。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/cases.png)

*图中准确率卡片为正确 1/1，样本行第 1 次尝试的得分为 1.00。*

## 指标对不上时

| 现象 | 先核对什么 |
| --- | --- |
| 执行成功但得分为 0 | 查看原生判分结果。合法零分需要保留。 |
| 未显示得分或 Token | 检查覆盖数、判分状态和证据。缺失值不能手动补零。 |
| 样本行比清单多 | 检查测评序号、重试历史以及是否选择了「全部尝试」。 |
| 与报告不同 | 核对 [报告 ID](https://github.com/AISBench/autoeval-platform/wiki/Guide-15)、数据集、清单范围与报告版本。 |

---

截图来源为本地已归档任务及样本记录。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
