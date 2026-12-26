# 为模型服务选择自定义执行配置

[转测使用指南](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides) · 需求 #9 · AutoEval v1.5.0

## 让指定模型和数据集使用选定的执行快照

打开 **控制台 → 精度测评**，先选模型服务，再打开「执行配置列表」。核对目标数据集、配置名称和标识。同名配置可能用于不同数据集，点「查看详情」可核对模型服务、工具版本和可选清单。

![同一服务下的 GPQA、MMMU-Pro、DeepSWE 和 AutomationBench 各有独立配置标识。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/bind.png)

*同一服务下的 GPQA、MMMU-Pro、DeepSWE 和 AutomationBench 各有独立配置标识。*

## 有可用配置时直接复制

在 GPQA 行点 **复制并修改**，填写新配置名称，如 `GPQA-Docker-单并发`。核对执行环境、源码目录和数据集目录，把默认并发改为 `1`，点「保存为新配置」。目录必须在所选执行环境中可访问。

![复制已有配置时可调整环境、目录和并发。图中目录只适用于对应示例环境。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/copy.png)

*复制已有配置时可调整环境、目录和并发。图中目录只适用于对应示例环境。*

## 没有合适的快照时新增

1. 点「新增执行配置」，找到目标模型和基准对应的标准仓输入，点「查看输入详情 → 补全启动参数与模型映射」。
2. 按需点「从标准仓读取配置」，确认平台模型、模型服务、执行环境及目录。只在「高级参数调整」填写允许调整的参数，保留锁定字段。
3. 点 **校验并保存输入快照**。若显示「输入待补全」，按提示修正后再次保存，直到出现「输入字段校验通过」。

![模拟表单展示模型映射和可调参数。实际提交前还需补齐主机和目录。](https://raw.githubusercontent.com/wiki/AISBench/autoeval-platform/assets/transfer/route.png)

*模拟表单展示模型映射和可调参数。实际提交前还需补齐主机和目录。*

## 确认任务使用了指定配置

回到控制台，选相同服务和候选主机，勾选目标数据集。在「执行配置」选择刚保存的快照，核对名称及短 ID，选兼容的样本范围。行状态应为「已配置」。通过环境检查并提交后，从任务的「配置快照」核对实际绑定。

若看不到快照，检查服务、数据集及输入完整性。[自定义配置页](https://github.com/AISBench/autoeval-platform/wiki/Guide-02) 保存的参数版本不会自动成为执行快照。「重新生成全部」会对勾选行应用最新标准，操作后需重新确认选择。

---

截图来源为本地执行配置列表和复制表单，新增输入表单使用模拟接口。　 [返回目录](https://github.com/AISBench/autoeval-platform/wiki/Transfer-Guides)
