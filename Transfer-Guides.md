# AutoEval 转测使用指南

适用版本为 **v1.5.0**。按原需求编号查阅，或沿着「准备执行配置 → 发起测评 → 查任务与日志 → 核对样本与报告」操作。

| 原编号 | 需求 | 操作指南 |
| --- | --- | --- |
| 2 | 自定义配置功能开发 | [新建与维护自定义配置](https://github.com/AISBench/autoeval-platform/wiki/Guide-02) |
| 5 | 任务过程及结果日志优化呈现 | [按轮次与作业查看执行日志](https://github.com/AISBench/autoeval-platform/wiki/Guide-05) |
| 6 | 全量任务管理及筛选模块 | [筛选与定位测评任务](https://github.com/AISBench/autoeval-platform/wiki/Guide-06) |
| 7 | 多任务编排（单数据集测多次） | [同一数据集串行测评多次](https://github.com/AISBench/autoeval-platform/wiki/Guide-07) |
| 9 | 自定义配置路由接入 | [为模型服务选择自定义执行配置](https://github.com/AISBench/autoeval-platform/wiki/Guide-09) |
| 11 | Agent 类数据集接入 | [使用 DeepSWE 和 AutomationBench](https://github.com/AISBench/autoeval-platform/wiki/Guide-11) |
| 12 | 结果采集及分析 | [从汇总指标追溯样本结果](https://github.com/AISBench/autoeval-platform/wiki/Guide-12) |
| 15 | 测评报告生成 | [生成与查看精度测评报告](https://github.com/AISBench/autoeval-platform/wiki/Guide-15) |

## 从哪里开始

- **准备参数**　[维护自定义配置](https://github.com/AISBench/autoeval-platform/wiki/Guide-02) 用于保存和对比参数。需要实际执行时，先核对 [模型服务和执行快照](https://github.com/AISBench/autoeval-platform/wiki/Guide-09)。
- **发起测评**　按场景选择 [同一清单测三次](https://github.com/AISBench/autoeval-platform/wiki/Guide-07) 或 [Agent 数据集验证](https://github.com/AISBench/autoeval-platform/wiki/Guide-11)。提交、环境检查和重试可能占用资源，请在获准的测试环境及预算内操作。
- **只读回查**　按 [筛选任务](https://github.com/AISBench/autoeval-platform/wiki/Guide-06) → [查看日志](https://github.com/AISBench/autoeval-platform/wiki/Guide-05) → [核对样本](https://github.com/AISBench/autoeval-platform/wiki/Guide-12) → [查看报告](https://github.com/AISBench/autoeval-platform/wiki/Guide-15) 追溯同一条 AutomationBench 记录。示例任务为 `bc84f47a`，报告为 `17d2571d`，其他环境请替换为自己的记录。

页面截图来自本地浏览器。模拟接口和未提交表单均在对应篇目标注。示例用于说明操作，实际转测结论以目标环境的执行记录为准。
