# 按轮次与作业查看执行日志

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #5 · AutoEval v1.5.0

## 找出哪个作业在哪个阶段出现异常

先从 [任务管理](https://github.com/AISBench/autoeval-platform/wiki/Guide-06) 打开目标任务。记下任务 ID 和数据集。示例为 `bc84f47a` 的 AutomationBench 作业。

## 先确定执行阶段

在 **运行概览** 查看「执行摘要」，依次检查环境准备、测评执行和结果归档。推理、判分各有完成数和失败数。若推理成功但判分失败，优先查判分时间附近的日志。

![此任务推理和判分均完成 1/1，结果已归档。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/automation.png)

*此任务推理和判分均完成 1/1，结果已归档。*

## 再查看对应日志

1. 切到 **执行日志**，在「执行轮次」确认首次执行或续跑轮次。
2. 展开「执行作业」，按轮次、数据集和作业短 ID 选择记录。运行中可点右侧刷新图标。归档后核对日志上方的校验信息和字节范围。
3. 找到异常时间前后的上下文。要核查这一轮的得分，点「查看本轮报告」。需要文件时切到「测评产物」。

![第 1 轮的作业 41198be7。日志显示远端价格表读取失败后使用本地备份。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/logs.png)

*第 1 轮的作业 41198be7。日志显示远端价格表读取失败后使用本地备份。*

图中的 `WARNING` 没有阻止本次任务完成。判断是否影响结果，还要核对 [样本执行记录](https://github.com/AISBench/autoeval-platform/wiki/Guide-12) 的执行状态、得分和证据。反馈问题时附任务 ID、轮次、作业 ID 和脱敏后的相关日志。

---

截图来源为本地已归档任务。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
