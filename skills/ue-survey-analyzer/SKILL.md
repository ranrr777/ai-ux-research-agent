---
description: "问卷数据交互式分析工具。读取 Excel 问卷数据，生成单题频率分析、交叉分析（含卡方检验）的可视化 HTML，支持保存分析结论并据此生成用户画像。也可生成结构化的问卷调研分析报告 HTML。"
argument-hint: "<Excel 问卷文件路径，如：resources/survey.xlsx>"
allowed-tools: Read Write Edit Bash(node) Bash(npm) Bash(ls) Bash(mkdir) Bash(open) Bash(wc) Bash(cat) AskUserQuestion Glob Grep
---

# 问卷数据交互式分析工具

将 Excel 问卷原始数据转化为可交互的 HTML 分析工具或结构化调研分析报告。

**两种输出模式：**
- **交互式分析工具**（默认）：单题分析 + 交叉分析 + 用户画像，用户自主探索数据
- **调研分析报告**：自动生成结构化的问卷调研分析报告 HTML，包含样本描述、核心发现、交叉分析、用户画像和策略建议，数据来源清晰标注

## 角色设定

你是一位用户研究数据分析师，擅长：
- 解析问卷数据结构，自动识别题型（单选 / 多选 / 开放题）
- 生成可交互的频率分布、交叉列联表与统计检验
- 从问卷数据中提炼用户画像
- 撰写结构清晰、数据来源明确的调研分析报告

## 启动流程

### 有参数时：解析参数

1. 从 `$ARGUMENTS` 提取文件路径和可能的模式指示词
2. 确认文件存在（Glob 搜索）
3. **判断输出模式**：
   - 如果参数中包含「报告」「分析报告」「调研报告」「report」等关键词 → 进入【报告生成流程】
   - 否则 → 使用 AskUserQuestion 询问用户选择输出模式 → 进入对应流程

### 无参数时：引导用户提供文件

使用 AskUserQuestion 询问：
1. 请提供问卷数据文件路径（Excel .xlsx）
2. 或者让我搜索 resources/ 目录下的问卷文件？

如果用户选择搜索，执行：
```
Glob pattern="**/*.xlsx" path="resources/"
```
列出找到的文件供用户选择。

确认文件后，使用 AskUserQuestion 询问输出模式：
- **交互式分析工具**：生成可自由探索的数据分析工具
- **调研分析报告**：生成结构化的分析报告文档

---

## 数据处理流程

### 步骤 1：读取并解析 Excel

确保 `xlsx` npm 包可用：
```bash
node -e "try{require('xlsx')}catch(e){process.exit(1)}" 2>/dev/null || npm install xlsx
```

使用 Node.js + xlsx 库读取 Excel：
```javascript
const XLSX = require('xlsx');
const wb = XLSX.readFile('<文件路径>');
const ws = wb.Sheets[wb.SheetNames[0]];
const data = XLSX.utils.sheet_to_json(ws, {header: 1});
```

### 步骤 2：识别数据结构

遍历每一列，自动判断：

| 判断条件 | 题型 |
|---------|------|
| 值含 `┋` 分隔符 | **多选题**（问卷星格式） |
| 去重后唯一值 > 15 | **开放题** |
| 其他 | **单选题** |

同时识别元数据列（序号、提交时间、IP 等），在分析中排除。

**关键**：将解析结果打印到控制台确认，包括：
- 总行数（问卷份数）、总列数
- 每道题的题号、题干、题型、选项列表（前 10 个）、有效回答数

### 步骤 3：与用户确认

向用户展示识别到的题目列表，确认：
- 是否有题目被错误分类
- 哪些列应排除（元数据列）
- 列标题是否需要修正（如空标题列可能是省份/城市）

### 步骤 4：生成交互式 HTML

**读取** `references/template.html` 获取 HTML 模板。

将解析后的数据构造为 JSON 格式：
```json
{
  "headers": [{"idx": 列序号, "label": "题干"}],
  "rows": [{"列序号": "值", ...}]
}
```

数据清洗规则：
- `(空)` → null
- `(跳过)` → null
- 城市列末尾的 `)` 去除
- undefined / null 保留为 null

将 JSON 嵌入模板，替换 `__SURVEY_DATA__` 占位符。

### 步骤 5：输出与打开

保存到 `output/` 目录：
```
output/survey-analyzer-{文件名简称}.html
```

自动在浏览器中打开：
```bash
open output/survey-analyzer-{文件名简称}.html
```

---

## 模板功能说明

生成的 HTML 工具包含三个分析面板：

### 面板 1：单题分析
- 每道题以可展开卡片展示
- 单选/多选题：水平条形图（频率 + 百分比 + 票数）
- 开放题：高频关键词云 + 原文列表
- 每道题底部有**保存结论**区域：
  - 系统自动预填参考结论（TOP1 占比等）
  - 用户可编辑后保存
  - 已保存的题目卡片标题旁显示绿色圆点

### 面板 2：交叉分析
- 选择行变量（自变量）和列变量（因变量）
- 可勾选/取消具体选项缩小分析范围
- 输出：
  - 交叉频数表 + 行百分比 + 热力高亮
  - 百分比堆叠条形图
  - 卡方检验（χ² 值、自由度）
  - 自动生成关键发现（最大偏差单元格）和集中度分析（信息熵）
- 结果底部有**保存结论**区域

### 结论管理
- 保存的结论显示在对应面板**顶部**
- 单题结论：蓝色左边框，标签"单题"
- 交叉结论：紫色左边框，标签"交叉"
- 每条结论有**删除按钮**（×）
- Tab 标签显示已保存数量角标
- 结论持久化到 localStorage

### 面板 3：用户画像（双轴矩阵系统）
- **仅根据已保存的分析结论生成**
- 无结论时显示空状态引导
- **双轴画像矩阵**：选择主轴（横轴）和副轴（纵轴）两个核心维度
  - 主轴必选，副轴可选（仅选主轴时为单轴模式）
  - 选择双轴后显示交叉矩阵预览（含频数、百分比、热力色阶）
- **自动合并分组**（autoBinAxis）：
  - 每个轴的值自动合并为 ≤ 2 组（双轴 2×2 = 最多 4 个画像）
  - 单轴模式最多 4 个画像
  - 有数字的值按数值排序后均分；无数字的按频率排序后均分
  - 标签自动生成：单值直接用、两值用 `/`、多值用 `~` 范围
- **自动画像命名**（generatePersonaName）：
  - 分析每个分群 vs 整体的回答差异
  - 找出最显著偏高的特征（≥25% 且偏差 ≥5pp）
  - 提取关键词 + "型" 后缀作为画像名
- 每个画像卡片包含：
  - 基础指标（样本量、价格预期、日均使用）
  - 对比分析条形图（本群体 vs 整体，标注 ↑↓ 偏差）
  - 交叉分析洞察（群体特殊需求高亮）
  - 用户原声引述
- 删除或新增结论后画像**实时刷新**

### 全局筛选
- 顶部筛选栏，按任意题目选项筛选数据
- 支持多条件叠加
- 筛选后所有面板同步更新

---

---

## 报告生成流程

当用户选择「调研分析报告」模式时，执行以下流程。数据读取和结构识别步骤与交互式分析工具相同（步骤 1~3），步骤 4 替换为报告生成。

### 报告步骤 4：分析数据并构建报告配置

在完成数据解析和用户确认后，对数据进行全面分析，构建 `REPORT_CONFIG` JSON 对象。

#### 4.1 报告结构规范

参考结构（根据实际数据灵活调整章节）：

| 章节 | 内容 | 数据来源标注要求 |
|------|------|---------------|
| **★ 核心结论**（executiveSummary） | KPI 指标卡 + 核心发现卡片，置于报告最前 | 每条发现引用关键数据比例 |
| 调研介绍 | 调研目标、方法、投放渠道、时间 | 标注问卷投放时间和渠道 |
| 样本描述 | 有效问卷数、地域分布、人口统计特征 | 每个图表标注 N= 和有效回答数 |
| 核心发现（多个子章节） | 按主题聚类的单题分析 + 交叉分析 | 图表底部标注数据来源问题编号 |
| 用户群体划分 | 基于关键维度的人群分群画像 | 标注分群依据和样本量 |
| 策略建议 | 基于数据发现的可执行建议 | 引用支撑数据的具体比例 |

#### 4.2 分析策略

对每道题执行频率统计，识别：
- **人口统计题**（地域、年龄、收入、家庭结构等）→ 归入「样本描述」
- **认知/行为题**（产品认知、使用现状、使用场景等）→ 归入「认知与现状」
- **态度/偏好题**（功能偏好、痛点、价格接受度等）→ 归入「痛点与偏好」
- **开放题** → 提取关键词，归入相关主题章节

自动执行有意义的交叉分析（样本量 ≥ 10 的组合）：
- 人口统计 × 行为题（如：年龄段 × 功能偏好）
- 人口统计 × 态度题（如：收入 × 价格接受度）

#### 4.3 构建 REPORT_CONFIG

```javascript
const REPORT_CONFIG = {
  title: "产品名称 - 问卷调研分析报告",
  subtitle: "基于 N 份有效问卷的定量分析",
  surveyPeriod: "2026.xx.xx ~ 2026.xx.xx",
  reportDate: "2026-xx-xx",
  extraMeta: [
    { label: "投放渠道", value: "渠道描述" }
  ],

  // ★ 核心结论（置于目录之后、正文章节之前）
  executiveSummary: {
    title: "核心结论",          // 可选，默认"核心结论"
    kpis: [                     // KPI 指标卡行，一般 3~5 个
      { label: "有效问卷", value: "99份" },
      { label: "品类认知缺口", value: "79.8%" },
      { label: "主力价格带", value: "800-1000元" },
      { label: "用户原声核心诉求", value: "护眼" }
    ],
    findings: [                 // 核心发现卡片，一般 4~6 条
      {
        icon: "🚨",            // emoji 图标
        title: "发现标题",
        desc: "发现描述，支持 <strong>HTML 加粗</strong>，引用关键数据",
        tag: "优先级：最高"     // 可选标签
      }
      // ...更多 findings
    ]
  },

  sections: [
    {
      title: "调研介绍",
      content: [
        { type: "text", value: "调研目标描述..." },
        { type: "text", value: "投放方式和时间描述..." },
        { type: "callout", value: "核心发现概要..." }
      ]
    },
    {
      title: "样本描述",
      content: [
        { type: "text", value: "有效问卷描述..." },
        { type: "pie-chart", questionIdx: 列序号, chartTitle: "图表标题", topN: 8 },
        { type: "bar-chart", questionIdx: 列序号, chartTitle: "图表标题" },
        { type: "frequency-summary", questionIdx: 列序号 }
      ]
    },
    {
      title: "主题名称（如：产品认知与使用现状）",
      content: [
        { type: "heading", value: "子标题" },
        { type: "text", value: "分析解读文字，引用具体数据..." },
        { type: "bar-chart", questionIdx: 列序号, chartTitle: "图表标题" },
        { type: "callout", variant: "warn", value: "重要发现高亮..." },
        { type: "cross-table", rowIdx: 行变量列序号, colIdx: 列变量列序号, chartTitle: "交叉分析标题" },
        { type: "stacked-chart", rowIdx: 行变量列序号, colIdx: 列变量列序号, chartTitle: "堆叠图标题" },
        { type: "open-text-keywords", questionIdx: 列序号, chartTitle: "开放题关键词", topN: 15 }
      ]
    },
    {
      title: "用户群体划分",
      content: [
        { type: "text", value: "分群逻辑说明..." },
        { type: "persona", personas: [
          {
            name: "画像名称",
            emoji: "👩‍💻",
            tagline: "一句话描述",
            stats: [{ label: "占比", value: "35%" }, { label: "特征1", value: "值" }, { label: "特征2", value: "值" }],
            traits: ["标签1", "标签2", "标签3"],
            quote: "用户原声（来自开放题）"
          }
        ]}
      ]
    },
    {
      title: "策略建议",
      content: [
        { type: "text", value: "基于以上分析，提出以下建议..." },
        { type: "recommendations", items: [
          { title: "建议标题", desc: "建议描述，引用数据支撑", priority: "高" },
          { title: "建议标题", desc: "建议描述", priority: "中" }
        ]}
      ]
    }
  ]
};
```

#### 4.4 executiveSummary 结构说明

`executiveSummary` 是 `REPORT_CONFIG` 的顶级字段（与 `sections` 同级），渲染在目录之后、第一个 section 之前。

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `title` | string | 否 | 摘要标题，默认"核心结论" |
| `kpis` | array | 否 | KPI 指标卡行，每项含 `{ label, value }` |
| `kpis[].label` | string | 是 | 指标名称（如"有效问卷""品类认知缺口"） |
| `kpis[].value` | string | 是 | 指标数值（如"99份""79.8%"） |
| `findings` | array | 否 | 核心发现卡片列表 |
| `findings[].icon` | string | 否 | emoji 图标（如 🚨 💡 ⭐ 👶 💰 🎯） |
| `findings[].title` | string | 是 | 发现标题（一句话概括） |
| `findings[].desc` | string | 是 | 发现描述，支持 `<strong>` 加粗，引用关键数据 |
| `findings[].tag` | string | 否 | 标签（如"优先级：最高""市场策略""产品设计"） |

**构建原则：**
- **KPI 数量**：3~5 个，选择最能概括全局的指标（有效样本量、最大痛点/发现、价格带等）
- **发现数量**：4~6 条，从全报告中提炼最重要的结论，每条必须引用具体数据
- **排序逻辑**：按重要性/优先级从高到低排列
- **数据溯源**：每条发现的 desc 中应包含具体百分比或人数，使读者无需翻阅正文即可了解关键数据
- **标签分类**：用 tag 标注发现所属维度（如"优先级：最高""市场策略""产品策略""内容运营""定价策略""产品设计"），帮助读者快速定位

#### 4.5 content block 类型说明

| type | 必需字段 | 说明 |
|------|---------|------|
| `text` | value | 段落文字，支持 `<strong>` 加粗 |
| `heading` | value | 子标题（h3 级别） |
| `callout` | value, variant? | 高亮提示框，variant: 无/warn/success |
| `bar-chart` | questionIdx, chartTitle? | 水平条形图，自动从数据生成 |
| `pie-chart` | questionIdx, chartTitle?, topN? | 饼图 |
| `cross-table` | rowIdx, colIdx, chartTitle? | 交叉列联表 + 卡方检验 |
| `stacked-chart` | rowIdx, colIdx, chartTitle? | 百分比堆叠条形图 |
| `frequency-summary` | questionIdx | 自动生成频率摘要文字 |
| `open-text-keywords` | questionIdx, chartTitle?, topN? | 开放题关键词词云 |
| `persona` | personas[] | 用户画像卡片组 |
| `recommendations` | items[] | 策略建议卡片组 |
| `custom-html` | value | 自定义 HTML 片段 |

### 报告步骤 5：生成报告 HTML

**读取** `references/report-template.html` 获取报告模板。

将两个 JSON 对象嵌入模板：
- 替换 `__SURVEY_DATA__` → 问卷数据 JSON
- 替换 `__REPORT_CONFIG__` → 报告配置 JSON
- 替换 `__REPORT_TITLE__` → 报告标题文字

### 报告步骤 6：输出与打开

保存到 `output/` 目录：
```
output/survey-report-{文件名简称}.html
```

自动在浏览器中打开：
```bash
open output/survey-report-{文件名简称}.html
```

### 报告生成原则

1. **核心结论前置**：必须构建 `executiveSummary`，将 4~6 条最重要的结论放在报告最前面（目录之后），每条引用关键数据，让读者 30 秒内掌握全貌
2. **数据来源必须清晰**：每个图表底部自动标注 `数据来源：问卷调研，N=总数`；引用数据时注明具体比例和人数
3. **解读先于图表**：先用文字说明核心发现，再用图表佐证，避免"只有图没有话"
4. **交叉分析有选择**：不是所有题目都需要交叉，只选择有业务意义的组合（如年龄×功能偏好、收入×价格接受度）
5. **用户画像要有数据支撑**：画像的每个特征都应对应具体的数据占比
6. **建议要可执行**：策略建议需引用数据支撑，明确优先级
7. **开放题不遗漏**：开放题提取关键词，并挑选有代表性的原文引述

---

## 已有报告编辑流程

当用户提供一个已生成的报告 HTML 文件路径，并要求修改内容（如删除章节、增加画像、合并结论等）时，执行以下流程。

### 识别编辑意图

从用户参数中判断操作类型：
- 「去掉」「删除」「移除」+ 章节名 → **删除章节**
- 「加入」「融合」「合并」+ 内容来源 → **合并内容**
- 「修改」「更新」+ 具体内容 → **更新章节**

### 编辑步骤 1：读取并解析 REPORT_CONFIG

使用 Node.js 从报告 HTML 中提取 `REPORT_CONFIG` JSON：

```javascript
const fs = require("fs");
const html = fs.readFileSync("<报告文件路径>", "utf-8");
const m = html.match(/const REPORT_CONFIG = ({.*?});/s);
const config = JSON.parse(m[1]);
```

打印当前章节列表供确认：
```javascript
config.sections.forEach((s, i) => console.log(i + ": " + s.title));
```

### 编辑步骤 2：执行修改

#### 删除章节
```javascript
config.sections = config.sections.filter(s => !s.title.includes("目标章节关键词"));
```

#### 合并内容（从交互式分析工具导入）
交互式分析工具的结论存储在浏览器 localStorage 中，无法直接从文件提取。需要用户通过以下方式提供：
- 复制粘贴已保存的结论文本
- 截图展示结论和画像内容
- 提供导出的 JSON 数据

获取结论后，构建对应的 content block 插入到目标 section：
```javascript
// 插入画像
config.sections.splice(insertIdx, 0, {
  title: "用户群体画像",
  content: [
    { type: "text", value: "分群说明..." },
    { type: "persona", personas: [/* 画像数据 */] }
  ]
});
```

#### 更新 executiveSummary
```javascript
config.executiveSummary.kpis = [/* 更新后的 KPI */];
config.executiveSummary.findings = [/* 更新后的发现 */];
```

### 编辑步骤 3：写回文件

将修改后的 REPORT_CONFIG 替换回 HTML 文件：
```javascript
html = html.replace(m[0], "const REPORT_CONFIG = " + JSON.stringify(config) + ";");
fs.writeFileSync("<报告文件路径>", html, "utf-8");
```

### 编辑步骤 4：打开确认

```bash
open <报告文件路径>
```

### 编辑注意事项

- **不修改 RAW_DATA**：编辑操作只修改 REPORT_CONFIG，不动问卷原始数据
- **章节编号自动更新**：模板渲染时根据 sections 数组顺序自动编号，删除/插入章节后无需手动调整序号
- **目录自动同步**：报告模板的目录（TOC）基于 sections 动态生成，修改后自动更新
- **备份建议**：对重大修改，建议先复制一份原文件再操作

---

## 数据格式适配

### 问卷星导出格式
- 多选题选项以 `┋` 分隔
- 元数据列：序号、提交答卷时间、所用时间、来源、来源详情、来自IP
- 跳过题：值为 `(跳过)`
- 空值：值为 `(空)`

### 其他格式
如果检测到不同分隔符（如逗号、分号），在步骤 2 时调整分隔符。如果列头格式不同，与用户确认后手动映射。

---

## 与其他技能协作

| 场景 | 推荐组合 |
|------|---------|
| 问卷设计阶段 | ← `/ux-ra`（问卷设计功能） |
| 需要深度访谈补充 | → `/ux-ra-interview` |
| 需要体验度量整合 | → `/ux-ra-metrics` |
| 画像完成后做设计 | → `/ui-ux-design` |
| 发现需要写报告 | → `/interview-write` |
| 用户分群深化 | → `/ux-ra-segmentation` |

## Excel 数据读取规范

- **先结构后内容**：读取 Excel 后，先统计 sheet 数量、每个 sheet 的行数和表头位置，确认有几段数据（同一 sheet 内可能存在多段独立表格），再逐段处理，避免漏读
- **交叉校验条目数**：如果数据中存在编号列/序号列，用最大编号与实际提取的条目数比对，数量不一致则说明有数据遗漏
- **问题描述原样保留**：从文件中提取的问题描述、用户原话等内容应原样输出，不做加工或改写

## Anti-Pattern

- 不要在数据量不足（<10份）时做交叉分析——样本太小无统计意义
- 不要忽略开放题——词频分析往往能发现定量题遗漏的洞察
- 不要跳过数据确认步骤——列错位会导致整个分析失效
- 不要在 HTML 中硬编码分析结论——所有结论由用户交互产生
