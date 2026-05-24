# 教师命题助手 / Teacher Item Writer

[English](#english) | [中文](#中文)

## 中文

教师命题助手是一个面向中国中小学 K-12 一线教师、教研组和命题组的 Codex Skill，用于辅助完成学科命题、出题、审题、编试卷和评分标准设计。

它强调依据课程标准与教材，生成有真实情境、考核核心素养、答案与评分标准严谨、经过科学性与合规审校的高质量试题。

### 适用场景

- 随堂练习、课后作业、单元测、期中期末、模考和专题训练
- 选择题、填空题、简答题、实验探究题、材料分析题、作文题等
- 双向细目表、完整试题、参考答案、评分标准、命题说明和审校报告
- 语文、数学、英语、物理、化学、生物、政治/道法、历史、地理、科学等学科

### 核心工作流

Skill 严格按 5 个阶段推进，并要求每阶段输出结果供教师确认：

1. 需求解析：确认学段年级、学科教材、课标要求、知识点、考查目标、题型、题量、分值、难度和使用场景。
2. 真实情境材料搜集：标注来源、出处、知识点关联、题型改编方向和核实状态。
3. 综合题设计：体现情境化、综合性、素养立意，并标注课标、素养、认知层级、难度、分值和用时。
4. 参考答案与评分标准：提供标准答案、分步赋分、采意点、关键得分词、分层评分量规和常见失分点。
5. 科学性与合规审校：检查科学性、答案唯一性、课标符合度、表述规范、政治性与价值观、公平性、版权与隐私。

### 项目结构

```text
teacher-item-writer/
├── SKILL.md
├── templates/
│   ├── blueprint-table.md
│   ├── item-template.md
│   ├── review-report.md
│   └── scoring-rubric.md
├── rules/
│   ├── common.md
│   ├── chinese.md
│   ├── math.md
│   ├── english.md
│   ├── physics.md
│   ├── chemistry.md
│   ├── biology.md
│   ├── politics-morality-law.md
│   ├── history.md
│   ├── geography.md
│   └── science.md
└── TEST_REPORT.md
```

### 使用方式

将本目录作为 Codex Skill 使用，或复制到 Codex 的 skills 目录中。触发语示例：

```text
帮我给八年级物理浮力单元设计一套单元测。
请为高一化学必修第一册氧化还原反应设计 3 道材料题，并给评分标准。
帮我审一下这道历史材料分析题是否超纲，答案和评分标准是否严谨。
```

### 测试

本项目已通过 Skill 结构校验和自定义内容验收。详见 [TEST_REPORT.md](TEST_REPORT.md)。

### 开源协议

本项目采用 [Apache License 2.0](LICENSE) 开源协议。

## English

Teacher Item Writer is a Codex Skill for K-12 teachers, teaching research groups, and assessment teams in China. It helps create curriculum-aligned subject assessments, exam items, rubrics, review reports, and test blueprints.

The skill focuses on standards-based item writing with authentic contexts, competency-oriented assessment, rigorous answers and scoring rules, and mandatory scientific, compliance, fairness, and values review.

### Use Cases

- Classroom exercises, homework, unit tests, midterm and final exams, mock exams, and topic-based practice
- Multiple-choice, fill-in-the-blank, short-answer, experimental inquiry, source analysis, essay, and other item types
- Test blueprints, complete items, reference answers, scoring standards, item-writing rationales, and review reports
- Chinese, mathematics, English, physics, chemistry, biology, politics/morality/law, history, geography, science, and other K-12 subjects

### Core Workflow

The skill follows a strict 5-step workflow and asks the teacher to confirm the output of each step before moving on:

1. Requirement analysis: grade level, subject, textbook version, curriculum standards, knowledge points, assessment goals, item types, quantity, scores, difficulty, and use scenario.
2. Authentic context collection: source, provenance, knowledge-point linkage, possible item formats, and verification status.
3. Integrated item design: context-rich, interdisciplinary when appropriate, competency-oriented, and annotated with standards, competencies, cognitive level, difficulty, score, and estimated time.
4. Answers and scoring standards: reference answers, stepwise scoring, acceptable key points, keywords, rubrics, and common pitfalls.
5. Scientific and compliance review: scientific accuracy, answer uniqueness, standards alignment, wording, political and value orientation, fairness, copyright, and privacy.

### Repository Structure

```text
teacher-item-writer/
├── SKILL.md
├── templates/
│   ├── blueprint-table.md
│   ├── item-template.md
│   ├── review-report.md
│   └── scoring-rubric.md
├── rules/
│   ├── common.md
│   ├── chinese.md
│   ├── math.md
│   ├── english.md
│   ├── physics.md
│   ├── chemistry.md
│   ├── biology.md
│   ├── politics-morality-law.md
│   ├── history.md
│   ├── geography.md
│   └── science.md
└── TEST_REPORT.md
```

### Usage

Use this directory as a Codex Skill, or copy it into your Codex skills directory. Example prompts:

```text
Design a unit test for Grade 8 physics on buoyancy.
Create three contextual chemistry items on redox reactions for Grade 10 and include scoring rubrics.
Review this history source-analysis item for standards alignment, answer rigor, and scoring quality.
```

### Testing

This project has passed Skill structure validation and custom content checks. See [TEST_REPORT.md](TEST_REPORT.md).

### License

This project is licensed under the [Apache License 2.0](LICENSE).
