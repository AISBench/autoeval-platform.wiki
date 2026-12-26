[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/00-%E8%BD%AC%E6%B5%8B%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97) · 需求 #11 · AutoEval v1.5.0

## 分别完成两个 Agent 数据集的小规模验证

准备好支持目标数据集的模型服务、SSH 主机、任务目录和已绑定的样本清单。首次验证建议分两次提交，每次只选一个数据集，便于定位环境或判分差异。

## 选择 Agent 数据集

1. 在 **控制台 → 精度测评** 选择服务和主机，勾选 DeepSWE 或 AutomationBench。下图展示勾选前的入口。
2. 选择对应的 [执行配置](https://github.com/AISBench/autoeval-platform/wiki/05-%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E8%B7%AF%E7%94%B1%E6%8E%A5%E5%85%A5)，在「查看详情」核对任务目录和可选清单。从「样本范围」选择已绑定的 Lite 清单，例如 1 个样本，测评次数保持 `1`。
3. 关闭「在线 badcase 检测」，该选项只支持 GPQA 和 MMMU-Pro。进行「环境检查」，通过后核对任务摘要并提交。换另一个数据集时重新检查配置和清单。

![DeepSWE 与 AutomationBench 各占一行，可分别选择执行配置、范围和次数。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/agents.png)

*DeepSWE 与 AutomationBench 各占一行，可分别选择执行配置、范围和次数。*

## 分别核对推理与判分

**DeepSWE** 打开任务详情，在「运行概览」核对数据集、计划样本数和推理、判分的完成数。若进度停滞，按作业查看 [执行日志](https://github.com/AISBench/autoeval-platform/wiki/02-%E4%BB%BB%E5%8A%A1%E8%BF%87%E7%A8%8B%E5%8F%8A%E7%BB%93%E6%9E%9C%E6%97%A5%E5%BF%97%E4%BC%98%E5%8C%96%E5%91%88%E7%8E%B0)。

![DeepSWE 示例任务 e317b897 的单样本运行概览。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/deep.png)

*DeepSWE 示例任务 e317b897 的单样本运行概览。*

**AutomationBench** 在「指标概览」选择对应数据集，向下找到「样本执行记录」。按样本 ID 打开「查看证据」，检查得分和尝试次数。

![AutomationBench 示例中，1 个样本执行成功，得分为 1.00。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/cases.png)

*AutomationBench 示例中，1 个样本执行成功，得分为 1.00。*

这些结果仅覆盖选中的清单。若显示执行成功但没有得分，请核对判分阶段和归档证据，勿将空值记为零分。

---

截图来源为本地控制台及两个已有 Agent 任务。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/00-%E8%BD%AC%E6%B5%8B%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)
