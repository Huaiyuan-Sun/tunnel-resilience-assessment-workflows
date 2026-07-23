# Tunnel Resilience Assessment Workflows

[中文](#中文) | [English](#english)

![Recovery-time and vulnerability assessment workflows](assets/assessment_workflows.png)

## 中文

本仓库提供面向隧道施工突泥涌水灾害的两套结构化评估流程：

1. **恢复时间评估流程**：将灾后恢复过程划分为应急响应与人员风险消除、排水清淤、设备与系统恢复、施工条件恢复与复工四个阶段。
2. **脆弱性评估流程**：从人员伤亡、直接经济损失和环境影响三个方面量化灾害后果。

两套流程用于约束大语言模型和工程专家的评估任务，使输入证据、缺失信息、工程假设、计算过程、区间结果、置信度和一致性检查能够被追踪和复核。这里的“思维链”指预先定义的领域评估步骤及结构化中间结果，不要求输出模型不受约束的内部推理过程。

### 核心特点

- 仅使用给定工程资料、知识图谱检索结果和明确提供的参考案例。
- 将输入区分为观测值、推导值、假设值和未知值。
- 信息不足时使用有工程依据的区间；无法形成合理边界时返回 `Not assessable`。
- 恢复时间评估包含持续涌水条件下的有效排水能力检查和阶段重叠台账。
- 脆弱性评估包含人员伤亡上界、经济损失分类去重及环境影响等级映射。
- 同时保留区间结果和供后续云模型使用的代表值。
- 每项结果均包含证据、假设、置信度和强制一致性校验。

### 仓库内容

- [`docs/structured_assessment_workflows.md`](docs/structured_assessment_workflows.md)：两套评估流程的完整规范。
- [`assets/assessment_workflows.png`](assets/assessment_workflows.png)：恢复时间与脆弱性评估流程图。

### 与知识图谱联合使用

典型工作流为：

1. 从隧道施工场景中提取工程信息并生成缺失项清单。
2. 从知识图谱检索恢复时间规则、脆弱性规则和相似工程案例。
3. 将检索结果与场景信息分别输入恢复时间和脆弱性评估流程。
4. 对多模型及工程专家的结构化结果进行检查与置信度加权融合。
5. 将代表性恢复时间和脆弱性样本输入二维云模型，完成韧性等级判定。

知识图谱代码位于：[tunnel-water-mud-inrush-resilience-kg](https://github.com/Huaiyuan-Sun/tunnel-water-mud-inrush-resilience-kg)。

## English

This repository provides two structured assessment workflows for water and mud
inrush disasters during tunnel construction:

1. **Recovery-time assessment**, decomposed into emergency response and
   personnel risk elimination, drainage and mud/debris removal, equipment and
   system recovery, and restoration of construction conditions and resumption.
2. **Vulnerability assessment**, covering casualties, direct economic losses,
   and environmental impacts.

The workflows constrain assessment tasks performed by large language models and
engineering experts so that evidence, missing information, assumptions,
calculations, intervals, confidence, and consistency checks remain traceable and
auditable. “Chain of thought” here denotes a predefined domain assessment
procedure with structured intermediate outputs; it does not require disclosure
of unrestricted model-internal reasoning.

### Key features

- Uses only supplied engineering records, knowledge-graph retrieval results, and
  explicitly provided reference cases.
- Distinguishes observed, derived, assumed, and unknown inputs.
- Uses engineering-bounded intervals when information is incomplete and returns
  `Not assessable` when no defensible bound can be established.
- Checks effective pumping capacity under continuing inflow and records overlap
  among recovery stages.
- Enforces casualty bounds, mutually exclusive economic-loss categories, and
  exact environmental-level mapping.
- Preserves assessment intervals while providing representative values for
  downstream cloud-model calculations.
- Associates every result with evidence, assumptions, confidence, and mandatory
  validation checks.

### Repository contents

- [`docs/structured_assessment_workflows.md`](docs/structured_assessment_workflows.md):
  complete specification of both workflows.
- [`assets/assessment_workflows.png`](assets/assessment_workflows.png):
  workflow diagram.

### Suggested integration

1. Extract engineering information and compile a missing-items list.
2. Retrieve recovery, vulnerability, and reference-case knowledge from the
   knowledge graph.
3. Run the two structured assessment workflows independently.
4. Validate and confidence-weight the outputs of multiple LLMs and engineering
   experts.
5. Pass representative recovery-time and vulnerability samples to the
   two-dimensional cloud model for resilience-level determination.

The companion knowledge-graph repository is available at
[tunnel-water-mud-inrush-resilience-kg](https://github.com/Huaiyuan-Sun/tunnel-water-mud-inrush-resilience-kg).
