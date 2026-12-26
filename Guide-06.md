# 筛选与定位测评任务

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #6 · AutoEval v1.5.0

## 从全部任务找到一次指定测评

打开侧栏 **任务管理**。顶部卡片统计全部符合筛选条件的任务，表格只展示当前页。图中共有 58 条，翻页时不需要把各页数量再相加。

![默认列表可按状态、资源、创建人及关键词缩小范围。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/all.png)

*默认列表可按状态、资源、创建人及关键词缩小范围。*

## 按任务 ID 或模型查找

1. 已知任务 ID 时，在「搜索任务 ID 或模型」输入短 ID，如 `bc84f47a`，等待「任务加载中」消失。只知道模型时输入模型名，再按数据集和创建时间区分同名任务。
2. 按需选择「状态」「资源」和「创建人」。排查遗漏时同时检查「已完成（含异常 Case）」和「执行失败」。查找验证任务时勾选「包含验证任务」。
3. 对照样本数、模型、数据集和时间。点 **查看** 进入 [任务详情](https://github.com/AISBench/autoeval-platform/wiki/Guide-05)，已有报告的行可直接点 [查看报告](https://github.com/AISBench/autoeval-platform/wiki/Guide-15)。

![示例命中 1 条 AutomationBench 任务，样本数为 1。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/tasks.png)

*示例命中 1 条 AutomationBench 任务，样本数为 1。*

## 没找到任务时

清空关键词，恢复「全部状态」「全部资源」「所有人」，再检查是否要包含验证任务。确认筛选结果总数后，用页底的每页条数和翻页按钮继续查找。

---

截图来源为本地任务列表及筛选结果。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
