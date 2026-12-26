# AutoEval 转测使用指南

适用版本为 **v1.5.0**。按原需求编号查阅，或沿着「准备执行配置 → 发起测评 → 查任务与日志 → 核对样本与报告」操作。

| 原编号 | 需求名称及使用指南 |
| --- | --- |
| 2 | [自定义配置功能开发](https://github.com/AISBench/autoeval-platform/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E5%8A%9F%E8%83%BD%E5%BC%80%E5%8F%91) |
| 5 | [任务过程及结果日志优化呈现](https://github.com/AISBench/autoeval-platform/wiki/%E4%BB%BB%E5%8A%A1%E8%BF%87%E7%A8%8B%E5%8F%8A%E7%BB%93%E6%9E%9C%E6%97%A5%E5%BF%97%E4%BC%98%E5%8C%96%E5%91%88%E7%8E%B0) |
| 6 | [全量任务管理及筛选模块](https://github.com/AISBench/autoeval-platform/wiki/%E5%85%A8%E9%87%8F%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%90%86%E5%8F%8A%E7%AD%9B%E9%80%89%E6%A8%A1%E5%9D%97) |
| 7 | [多任务编排（单数据集测多次）](https://github.com/AISBench/autoeval-platform/wiki/%E5%A4%9A%E4%BB%BB%E5%8A%A1%E7%BC%96%E6%8E%92%EF%BC%88%E5%8D%95%E6%95%B0%E6%8D%AE%E9%9B%86%E6%B5%8B%E5%A4%9A%E6%AC%A1%EF%BC%89) |
| 9 | [自定义配置路由接入](https://github.com/AISBench/autoeval-platform/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E8%B7%AF%E7%94%B1%E6%8E%A5%E5%85%A5) |
| 11 | [Agent类数据集](https://github.com/AISBench/autoeval-platform/wiki/Agent%E7%B1%BB%E6%95%B0%E6%8D%AE%E9%9B%86) |
| 12 | [结果采集及分析](https://github.com/AISBench/autoeval-platform/wiki/%E7%BB%93%E6%9E%9C%E9%87%87%E9%9B%86%E5%8F%8A%E5%88%86%E6%9E%90) |
| 15 | [测评报告生成](https://github.com/AISBench/autoeval-platform/wiki/%E6%B5%8B%E8%AF%84%E6%8A%A5%E5%91%8A%E7%94%9F%E6%88%90) |

## 从哪里开始

- **准备参数**　[维护自定义配置](https://github.com/AISBench/autoeval-platform/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E5%8A%9F%E8%83%BD%E5%BC%80%E5%8F%91) 用于保存和对比参数。需要实际执行时，先核对 [模型服务和执行快照](https://github.com/AISBench/autoeval-platform/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E8%B7%AF%E7%94%B1%E6%8E%A5%E5%85%A5)。
- **发起测评**　按场景选择 [同一清单测三次](https://github.com/AISBench/autoeval-platform/wiki/%E5%A4%9A%E4%BB%BB%E5%8A%A1%E7%BC%96%E6%8E%92%EF%BC%88%E5%8D%95%E6%95%B0%E6%8D%AE%E9%9B%86%E6%B5%8B%E5%A4%9A%E6%AC%A1%EF%BC%89) 或 [Agent 数据集验证](https://github.com/AISBench/autoeval-platform/wiki/Agent%E7%B1%BB%E6%95%B0%E6%8D%AE%E9%9B%86)。提交、环境检查和重试可能占用资源，请在获准的测试环境及预算内操作。
- **只读回查**　按 [筛选任务](https://github.com/AISBench/autoeval-platform/wiki/%E5%85%A8%E9%87%8F%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%90%86%E5%8F%8A%E7%AD%9B%E9%80%89%E6%A8%A1%E5%9D%97) → [查看日志](https://github.com/AISBench/autoeval-platform/wiki/%E4%BB%BB%E5%8A%A1%E8%BF%87%E7%A8%8B%E5%8F%8A%E7%BB%93%E6%9E%9C%E6%97%A5%E5%BF%97%E4%BC%98%E5%8C%96%E5%91%88%E7%8E%B0) → [核对样本](https://github.com/AISBench/autoeval-platform/wiki/%E7%BB%93%E6%9E%9C%E9%87%87%E9%9B%86%E5%8F%8A%E5%88%86%E6%9E%90) → [查看报告](https://github.com/AISBench/autoeval-platform/wiki/%E6%B5%8B%E8%AF%84%E6%8A%A5%E5%91%8A%E7%94%9F%E6%88%90) 追溯同一条 AutomationBench 记录。示例任务为 `bc84f47a`，报告为 `17d2571d`，其他环境请替换为自己的记录。

页面截图来自本地浏览器。模拟接口和未提交表单均在对应篇目标注。示例用于说明操作，实际转测结论以目标环境的执行记录为准。
