---
name: jetson-integrated-science-skill
description: 使用此技能把理科综合试卷（物理+化学+生物）的样卷 OCR 图片、扫描 PDF、OCR PDF 转成符合正规考试卷规范的 LaTeX 试卷项目，并编译成 PDF。当用户上传理科综合卷并要求复刻时触发，AI 自动识别每道题属于物理/化学/生物，自动匹配对应排版规则。
---

# Jetson Integrated Science Skill

## Overview

这个技能面向"理科综合试卷图片/PDF -> 标准化 LaTeX 试卷项目 -> PDF"的出卷流程。

**核心能力：AI 自动识别题目科目（物理/化学/生物），无需用户预先指定。**

继承并收敛了数学、物理、化学、生物试卷排版 skill 的通用规范。

## Use This Skill When

- 用户上传理科综合卷（物理+化学+生物），要求复刻成正式试卷 PDF
- 用户明确提到 `A3`、`大8开`、`装订线`、`横版`
- 用户没有指定科目，AI 自动判断
- 选择题、填空题、计算题、作图题、反应方程式题、读图题、遗传图解题混合出现

## How Subject Detection Works

AI 在转写过程中根据题目特征自动判断科目：

| 科目 | 识别特征 |
|------|---------|
| 物理 | 公式/力学/电磁/光路图、"如图所示" + 受力分析、电路图 |
| 化学 | 化学式/箭头(→/⇌)/有机结构式/实验装置图 |
| 生物 | 细胞/遗传/基因/蛋白质/流程图/"实验步骤" |

识别后自动应用对应排版规则，详见 [references/subject-detection.md](references/subject-detection.md)。

## Core Workflow

### 1. 判断输入类型

- **OCR PDF / 可搜索 PDF**：优先提取文字层，再人工校正公式与图形。
- **扫描 PDF / 图片**：先看版式，再逐题转写。
- **单页截图**：先识别它属于整卷中的哪个半页，再决定放位。

### 2. 自动识别版式骨架

必须先读：

- [references/layout-detection-rules.md](references/layout-detection-rules.md)
- [references/subject-detection.md](references/subject-detection.md)

识别目标包括：

1. 纸张更接近 `A3` 还是 `大8开`
2. 是否是 `横版双半页`
3. 每一页的左半页、右半页分别是什么题型块
4. **每道题属于哪个科目**

### 3. 先判断整卷结构，再写题目

1. 判断纸张基线：默认 `A3`
2. 判断总页数：按"横版一页 = 左半页 + 右半页"估算半页数量
3. 判断分区块：标题区、分值表、各科目区块分别作为块来排

然后把判断结果先写进 `pagination-plan.md`，再开始排 `main.tex`。

### 4. 初始化项目

优先运行：

```bash
bash /Users/jetson/.codex/skills/jetson-integrated-science-skill/scripts/new_exam_project.sh /path/to/project
```

这会创建：

- `main.tex`（包含物理+化学+生物全部宏包）
- `pagination-plan.md`
- `review.md`
- `source/`
- `build/`

模板来自 `assets/templates/exam-paper.tex`。

### 5. 按"半页块"填充内容，同时按科目路由

必须遵守：

- 先排 **块**，再调块内细节
- 题目应尽量整题落在同一个半页中
- 物理题 → 用物理规则（作图题保证图文同半页）
- 化学题 → 用化学规则（方程式居中，结构式不切断）
- 生物题 → 用生物规则（读图题图文不分离）

### 6. 编译 PDF

优先运行：

```bash
bash /Users/jetson/.codex/skills/jetson-integrated-science-skill/scripts/compile_exam_latex.sh /path/to/project/main.tex --engine xelatex --use-latexmk --preview
```

### 7. 输出与迭代

标准交付物：

1. `main.tex`
2. `main.pdf`
3. `pagination-plan.md`
4. `review.md`
5. `previews/`

## Subject-Specific Rules

开始排版前，按需阅读：

- [references/physics-rules.md](references/physics-rules.md) — 物理作图题、力学分析、光路图
- [references/chemistry-rules.md](references/chemistry-rules.md) — 化学方程式、结构式、装置图
- [references/biology-rules.md](references/biology-rules.md) — 生物读图、遗传系谱图、流程图

## Layout Standards

先读 [references/layout-standards.md](references/layout-standards.md)。

## Adaptive Rules

当题量或题型变化时，必须读 [references/adaptive-layout-rules.md](references/adaptive-layout-rules.md)。

关键原则：

- **先保完整，再保相似**
- **先保成卷标准，再做局部微调**
- **优先移动整块，不优先压字距和行距**
- **按科目分流，不混杂规则**

## Project Rules

- 默认把 `.tex` 视作主资产，`PDF` 是编译产物。
- 中文理科综合卷优先 `XeLaTeX`。
- 不要求用户手写 LaTeX。
- 开始排版前，优先先写 `pagination-plan.md`。
- 对 OCR 不确定项、科目归属存疑项、公式疑点、图形裁切来源，必须同步记录到 `review.md`。

## Quick Commands

```bash
# 1. 创建项目
bash /Users/jetson/.codex/skills/jetson-integrated-science-skill/scripts/new_exam_project.sh ~/Desktop/my-integrated-science-exam

# 2. 编译并生成预览
bash /Users/jetson/.codex/skills/jetson-integrated-science-skill/scripts/compile_exam_latex.sh ~/Desktop/my-integrated-science-exam/main.tex --engine xelatex --use-latexmk --preview
```
