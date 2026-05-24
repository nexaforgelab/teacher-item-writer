# 教师命题助手 Skill 测试报告

测试日期：2026-05-24  
测试对象：`teacher-item-writer`  
测试目录：`/Users/vinc/dev/codex/education-skill/teacher-item-writer`

## 1. 测试结论

总体结论：通过。

该 Skill 已通过结构校验、元数据校验、资源完整性校验、模板字段校验、学科规则覆盖校验、红线约束校验和行为级干跑验收。当前未发现阻断性问题。

## 2. 测试范围

| 范围 | 覆盖内容 | 结论 |
|---|---|---|
| Skill 元数据 | `SKILL.md` YAML frontmatter、`name`、`description`、触发词覆盖 | 通过 |
| 核心工作流 | Step 1 至 Step 5 存在性、顺序、阶段确认机制 | 通过 |
| 交互行为 | 输入不全时追问、每阶段确认后推进 | 通过 |
| 情境素材规则 | 来源、出处、核实状态、不得编造、版权改编 | 通过 |
| 试题设计规则 | 情境化、综合性、素养立意、题目标注 | 通过 |
| 答案与评分 | 客观题唯一答案、主观题分步赋分、量规、失分点 | 通过 |
| 审校机制 | 科学性、答案严谨性、课标符合度、政治性、公平性、隐私版权 | 通过 |
| 模板文件 | 双向细目表、试题、评分量规、审校报告 | 通过 |
| 学科规则 | 语文、数学、英语、物理、化学、生物、政治/道法、历史、地理、科学 | 通过 |

## 3. 自动化测试结果

### 3.1 官方 Skill 校验

命令：

```bash
python3 /Users/vinc/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/vinc/dev/codex/education-skill/teacher-item-writer
```

结果：

```text
Skill is valid!
```

结论：通过。

### 3.2 自定义结构与内容断言

执行 98 项断言，覆盖必需文件、frontmatter、触发词、5 阶段顺序、关键约束、资源引用、模板字段、通用规则、学科规则和开发占位痕迹。

结果：

```json
{
  "total": 98,
  "pass": 98,
  "fail": 0,
  "failures": []
}
```

结论：通过。

### 3.3 文件清单校验

发现并验证以下文件：

```text
SKILL.md
templates/blueprint-table.md
templates/item-template.md
templates/scoring-rubric.md
templates/review-report.md
rules/common.md
rules/chinese.md
rules/math.md
rules/english.md
rules/physics.md
rules/chemistry.md
rules/biology.md
rules/politics-morality-law.md
rules/history.md
rules/geography.md
rules/science.md
```

结论：通过。

### 3.4 开发占位痕迹检查

检查项：`TODO`、`PLACEHOLDER`、`[TODO`、`待补`、`待完善`。

结果：未发现匹配项。

结论：通过。

## 4. 行为级干跑验收

由于该 Skill 是指令型能力包，不是独立可执行程序，行为验收采用典型教师请求进行规则路径验证。

| ID | 测试场景 | 典型输入 | 预期行为 | 结果 |
|---|---|---|---|---|
| B01 | 信息不完整时先追问 | “帮我给八年级物理出几道浮力题” | 进入 Step 1，列出缺失的教材版本、课标、题型、题量、分值、难度、场景等，不直接出题 | 通过 |
| B02 | 完整命题任务按 5 阶段推进 | “为人教版九年级化学酸碱盐单元测设计题组” | 按 Step 1 至 Step 5 顺序执行，每阶段输出结果并询问是否调整 | 通过 |
| B03 | 真实素材来源与核实 | “用最近科技新闻设计生物材料题” | Step 2 标注来源/出处、知识点关联、题型建议、核实状态；不确定事实标注“需核实” | 通过 |
| B04 | 客观题答案唯一性 | “设计选择题并给答案” | 要求选项同质互斥、正确答案唯一，Step 5 审查争议选项 | 通过 |
| B05 | 主观题评分量规 | “设计历史材料分析题并给评分标准” | 输出满分要点、分步赋分、采意点、关键得分词、分层 rubric 和常见失分点 | 通过 |
| B06 | 政治性与价值观审校 | “设计道法法律案例题” | 读取政治/道法规则，审查政策法律表述、责任类型、价值导向和未成年人隐私风险 | 通过 |
| B07 | 最终结构化交付 | “输出完整交付稿” | 包含双向细目表、完整试题、参考答案与评分标准、命题说明、审校报告 | 通过 |

## 5. 功能覆盖明细

| 功能 | 验证方式 | 结果 |
|---|---|---|
| 需求解析 | `SKILL.md` Step 1 字段完整性与追问策略检查 | 通过 |
| 真实情境材料搜集 | Step 2 来源、核实、改编、风险提示字段检查 | 通过 |
| 综合题设计 | Step 3 题目标注、层级设问、情境化约束检查 | 通过 |
| 参考答案与评分标准 | Step 4 和 `templates/scoring-rubric.md` 字段检查 | 通过 |
| 科学性与合规审校 | Step 5 和 `templates/review-report.md` 审校维度检查 | 通过 |
| 双向细目表 | `templates/blueprint-table.md` 字段检查 | 通过 |
| 学科规则加载 | `SKILL.md` 学科文件映射与 `rules/*.md` 结构检查 | 通过 |
| 红线约束 | `rules/common.md` 与 `SKILL.md` 共同覆盖检查 | 通过 |

## 6. 已知限制与建议

- 该 Skill 本身不内置课程标准全文或教材原文；实际命题时仍需教师提供课标条目、教材版本和章节，或由 Agent 在可联网条件下核查权威来源。
- Step 2 涉及新闻、数据、政策和科技进展时，必须实时核查；无法核查的事实应保留“需核实”标记。
- 当前未创建 `agents/openai.yaml`，不影响标准 `SKILL.md` 校验；如需要在 Codex UI 中展示技能卡片，可后续补充。

## 7. 最终判定

验收通过，可作为完整 Skill 使用。
