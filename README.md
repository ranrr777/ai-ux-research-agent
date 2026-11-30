# AI UX Research Agent

将研究经验整理为可复用的工作方法：9 个模块，覆盖研究准备、资料分析与体验沉淀。

![模块与文件结构](images/overview.png)

## 模块

| 模块 | 用途 |
| --- | --- |
| [ue-ra](skills/ue-ra/SKILL.md) | 研究规划与方法选择 |
| [ue-survey-design](skills/ue-survey-design/SKILL.md) | 问卷设计与导出 |
| [ue-focus-group](skills/ue-focus-group/SKILL.md) | 焦点小组与讨论提纲 |
| [ue-interview](skills/ue-interview/SKILL.md) | 访谈编码与主题提炼 |
| [ue-survey-analyzer](skills/ue-survey-analyzer/SKILL.md) | 问卷统计与交叉分析 |
| [ue-segmentation](skills/ue-segmentation/SKILL.md) | 用户分群与画像 |
| [ue-journey-map](skills/ue-journey-map/SKILL.md) | 用户旅程与机会点 |
| [ue-walkthrough-check](skills/ue-walkthrough-check/SKILL.md) | 可用性走查与改进建议 |
| [ue-interview-write](skills/ue-interview-write/SKILL.md) | 访谈记录与研究报告 |

## 文件结构

- `SKILL.md`：任务触发条件、输入、流程和输出约定。
- `references/`：按需读取的方法框架与 HTML / Markdown 模板，并非每个模块都有此目录。
- `requirements.txt`：部分工具的依赖说明。

将需要的模块目录放入支持 SKILL.md 的工具所使用的 skills 目录，按其要求提供研究目标与材料。HTML 中 `__SURVEY_DATA__` 等变量是待填充占位符，模板不是现成的分析结果。

## 展示版范围

保留方法与通用模板，不包含原始项目 PDF、问卷数据 Excel 或已填入实际研究结论的示例报告。访谈批量分析的示例已替换为空白模板。项目报告应由使用者基于获准使用的资料生成；研究判断仍需结合证据复核。
