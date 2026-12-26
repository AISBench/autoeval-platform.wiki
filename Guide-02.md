# 新建与维护自定义配置

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #2 · AutoEval v1.5.0

## 用 GPQA 保存一套可复查的参数

在 **测评配置 → 自定义配置** 中点 **新建配置**。如果只想修改已有配置，先选中该行的「配置版本」，再点「维护配置」。

![搜索 GPQA Lite 后，第一行可切换参数版本，也可以从右上角新建配置。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/configs.png)

*搜索 GPQA Lite 后，第一行可切换参数版本，也可以从右上角新建配置。*

## 保存一份 GPQA 参数

1. 在左侧选择 GPQA。需要其他数据集时点「添加数据集」，再逐项核对参数。
2. 把「输出长度上限」设为 `2048`，将「数据范围」切到 `Lite`。并发数量、采样温度和核采样概率按测试计划填写。如果从标准仓补全字段，先确认来源模型和基准，这会替换完整参数。
3. 在「保存设置」选择「新建配置」，输入自定义版本名称 `GPQA-Lite-2048-v1`。新建时该名称也用作配置名称。点 **保存配置**。

![新建表单示例。保存前同时核对右侧参数、底部保存方式和版本名。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/edit.png)

*新建表单示例。保存前同时核对右侧参数、底部保存方式和版本名。*

## 如何确认保存成功

刷新列表，按名称搜索，打开刚保存的版本，核对 `2048` 和 `Lite`。若要对比 `4096`，修改后把保存方式改为「保存到」原配置，另取版本名。切回旧版应仍显示 `2048`。

> 页面标注「未开放执行」时，保存只用于维护参数。要发起测评，请按 [执行配置指南](https://github.com/AISBench/autoeval-platform/wiki/Guide-09) 准备可用快照，逐项核对实际生效的参数。

---

截图来源为本地配置列表和未提交的编辑表单。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
