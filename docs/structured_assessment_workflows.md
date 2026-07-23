# Structured Assessment Workflows for Recovery Time and Vulnerability

These workflows operationalize the two assessment prompts described in the
paper appendices. They are domain-specific, auditable assessment procedures,
not requests to disclose unrestricted model-internal reasoning. An evaluator
must return structured evidence, assumptions, calculations, checks, and concise
engineering justifications only.

## Shared rules

### Evidence discipline

1. Use only the project information, retrieved knowledge-graph content, and
   reference cases supplied with the assessment request.
2. Assign every input item an evidence ID (`E01`, `E02`, ...). For each item,
   record its value, unit, source, and status:
   - `Observed`: directly reported or measured.
   - `Derived`: calculated from observed data.
   - `Assumed`: introduced because required information is missing.
   - `Unknown`: unavailable and not safely inferable.
3. Never convert `Unknown` into a point estimate without an explicit,
   engineering-bounded assumption. If no defensible bound can be established,
   mark the affected output `Not assessable`.
4. Keep retrieved rules separate from project facts. A rule defines how to
   assess a case; it is not evidence that a case condition occurred.
5. Reference cases may calibrate or bound an estimate only after similarity and
   difference factors are stated. They must not replace project-specific
   evidence.

### Interval and representative-value rules

1. Use a point value only when the supporting inputs are sufficiently complete
   and deterministic. Otherwise, use a closed interval `[lower, upper]`.
2. Lower and upper bounds must describe two internally consistent scenarios,
   not unrelated combinations of convenient minima and maxima.
3. Carry intervals through all calculations. Do not round intermediate values.
4. Report both the interval and its representative value. Unless another
   project rule is supplied, use the midpoint:

   `representative = (lower + upper) / 2`

5. Use the representative value only when a downstream algorithm requires a
   single sample. Preserve the original interval in the audit record.
6. Report time in months using `1 month = 30 days = 720 hours`, unless the
   project supplies another convention.
7. Report direct economic loss in `10,000 RMB`.

### Confidence rules

Assign confidence separately to each major output and then assign an overall
confidence no higher than the lowest confidence of any dominant component.

- `High`: all decision-critical inputs are observed or reliably derived; no
  material assumption controls the result.
- `Medium`: one or two decision-critical inputs require bounded assumptions,
  but the level is stable across the plausible interval.
- `Low`: three or more decision-critical inputs are missing, a dominant
  component is assumption-driven, or the level changes across the plausible
  interval.
- `Not assessable`: a defensible numerical bound cannot be established.

### Mandatory audit checks

Before returning a result, verify:

- every numerical output has a unit;
- every assumption identifies the missing input it replaces;
- all lower bounds are less than or equal to their upper bounds;
- all values satisfy physical and project constraints;
- the representative value lies within its interval;
- arithmetic can be reproduced from the reported inputs;
- no retrieved rule or reference case has been presented as an observed fact;
- unresolved validation failures are explicitly flagged.

---

# Appendix A. Recovery-time assessment workflow

## A1. Objective and scope

Estimate the elapsed time from the water/mud-inrush event until normal
construction can safely resume. Decompose the recovery process into:

- `A`: emergency response and personnel risk elimination;
- `B`: drainage and water/mud/debris removal;
- `C`: equipment and system recovery;
- `D`: restoration of construction conditions, organizational
  reconfiguration, verification, and resumption approval.

The final recovery time must satisfy:

`Time = A_net + B_net + C_net + D_net`

where each net duration excludes work already counted in another stage. Total
time is bounded to `[0, 24]` months for model input. If the physical estimate
exceeds 24 months, retain the uncapped estimate in the audit record, output 24
months to the model, and set `upper_bound_truncated = true`.

## A2. Step 0 — Extract and classify inputs

Create an evidence table covering at least:

| Group | Required items |
| --- | --- |
| Project | tunnel type, excavation method, cross-section, overburden, working faces/adits, access distance, location |
| Geology and hydrogeology | surrounding-rock grade, faults, fractures, karst, groundwater level, water richness, advance-prediction results, secondary-collapse risk |
| Event | onset time, peak and continuing inflow, water/mud volume, inundation length/depth, collapse or burial extent, face accessibility |
| People and systems | trapped personnel, evacuation status, power, ventilation, drainage, communications |
| Resources | installed and available pumping capacity, pump count, backup power, removal equipment, transport capacity, shifts, spare parts, repair capability |
| Management and external conditions | emergency plan, drills, external support and arrival time, traffic/access constraints, disposal and environmental requirements, verification/approval requirements |
| Reference cases | case duration, geology, event scale, damage, resources, and response conditions |

Create a missing-items list. At minimum, explicitly check:

- whether the inflow is continuing and at what rate;
- whether water and mud/debris volumes are known;
- whether the damaged-equipment list and system status are known;
- whether the availability and arrival time of external support are known;
- whether reinforcement, verification, and approval requirements are known.

## A3. Step 1 — Establish the recovery scenario

Classify each factor as `Low`, `Medium`, or `High`, with evidence IDs:

1. hazard persistence and secondary-disaster potential;
2. accessibility of the affected work face;
3. extent of power, ventilation, drainage, and equipment failure;
4. adequacy of on-site pumping, removal, transport, repair, and spare capacity;
5. dependence on external support;
6. geological-treatment and resumption-approval complexity.

Return one concise scenario statement, for example:

> Hazard control difficulty is high; face access is blocked; on-site pumping is
> insufficient for the continuing inflow; external pumping and geological
> treatment are required.

Do not assign stage durations until this scenario classification is complete.

## A4. Step 2 — Estimate Stage A

Stage A includes warning, evacuation, rescue, isolation, sealing, temporary
support, emergency power/ventilation measures, and control of immediate
personnel hazards.

Consider:

- warning time and alarm availability;
- number and location of affected workers;
- evacuation-route condition;
- trapped, injured, or buried personnel;
- power, ventilation, communications, and lighting status;
- collapse/burial and ongoing inflow;
- emergency-plan maturity and drill experience;
- time required to reach a condition in which recovery work can safely begin.

Set `A = [A_low, A_high]` and cite the controlling evidence. If personnel
status, warning conditions, or access conditions are unknown, a point estimate
is prohibited.

Define the Stage-A completion gate explicitly:

`A_gate = personnel accounted for + immediate hazard isolated + controlled access authorized`

## A5. Step 3 — Estimate Stage B

Stage B includes pumping, drainage, water control, mud/debris removal, loading,
transport, and compliant disposal required to restore access.

### A5.1 Water removal

When data are available, calculate effective pumping capacity:

`Q_eff = Q_installed × availability × operating_efficiency`

where all factors must be project-specific or explicitly bounded. If continuous
inflow `q_in` persists:

`Q_net = Q_eff - q_in`

- If `Q_net > 0`, estimate drainage time as:

  `T_water_hours = V_water / Q_net`

- If `Q_net ≤ 0`, drainage is infeasible with the stated resources. Do not
  produce an arbitrary completion time. Add a resource-mobilization assumption
  or return `Not assessable`.

Convert hours to months using `T_water_months = T_water_hours / 720`.

### A5.2 Mud and debris removal

When volume and effective removal capacity are available:

`T_mud_days = V_mud / R_mud`

`T_mud_months = T_mud_days / 30`

Include access restrictions, loading rate, haul distance, shift pattern,
equipment availability, treatment/disposal constraints, and rehandling. If
capacity is stated in trips/day, convert it using vehicle payload and
utilization.

### A5.3 Combine water and mud-removal activities

- If removal is sequential, add the non-overlapping durations.
- If activities can proceed in parallel, use the relevant critical-path
  duration and state the operational basis.
- Include mobilization time only once.

Set `B = [B_low, B_high]` and identify the controlling sub-activity.

## A6. Step 4 — Estimate Stage C

Stage C includes inspection, drying, cleaning, repair, replacement,
commissioning, and safety verification of:

- power distribution and backup power;
- ventilation;
- permanent and emergency drainage;
- communications and monitoring;
- drilling, excavation, loading, transport, and support equipment;
- other systems required for normal construction.

For each critical system, record:

`damage state → access prerequisite → repair/replace action → resource source → duration → verification`

Procurement, external mobilization, and workshop repair may overlap with Stage
B. Report their gross durations, then remove overlap when deriving `C_net`.
Physical repair that cannot start before drainage/access restoration remains
dependent on the Stage-B completion gate.

Set `C = [C_low, C_high]`, identify the critical system, and state whether repair
or replacement controls the upper bound.

## A7. Step 5 — Estimate Stage D

Stage D includes permanent geological treatment and the closed loop required to
resume construction safely:

`investigation → design/adjustment → reinforcement/water control → verification → acceptance → restart`

Consider:

- faults, karst, fractured or Grade IV/V rock, high groundwater pressure, and
  abnormal geological predictions;
- collapse cavity, disturbed-zone extent, and recurrence potential;
- grouting, drainage improvement, cutoff, support, monitoring, and excavation
  method changes;
- material and specialist mobilization;
- environmental compliance;
- testing, monitoring stabilization, technical review, and formal approval.

Set `D = [D_low, D_high]`. The lower bound must still include every mandatory
verification and approval activity. D is often the critical stage in
water-rich, faulted, karstic, or collapsed ground.

## A8. Step 6 — Apply case-based calibration

If a reference case is supplied:

1. compare geology, inflow/mud scale, burial/collapse, damaged systems,
   accessibility, pumping/removal capacity, and external support;
2. classify similarity as `High`, `Medium`, or `Low`;
3. identify every upward and downward adjustment factor;
4. adjust only the affected stage interval;
5. preserve both the pre-calibration and post-calibration values.

Low-similarity cases may be used as qualitative checks, not numerical anchors.

## A9. Step 7 — Resolve overlap and construct the critical path

Create an overlap ledger:

| Activity | Gross interval | Dependency | Parallel with | Counted in net stage |
| --- | --- | --- | --- | --- |

Apply one of two methods:

1. `Critical-path method` (preferred): count overlapping calendar time once and
   assign it to the stage containing the controlling activity.
2. `No-overlap method`: sum all gross stage durations as a conservative upper
   scenario and state that parallel execution was ignored.

After overlap removal, verify:

`Time_low = A_net_low + B_net_low + C_net_low + D_net_low`

`Time_high = A_net_high + B_net_high + C_net_high + D_net_high`

No net duration may be negative.

## A10. Step 8 — Map recovery time to a level

Use the representative time for single-level input:

| Recovery-time interval (months) | Level |
| --- | --- |
| `[0, 0.33)` | 1 |
| `[0.33, 1)` | 2 |
| `[1, 3)` | 3 |
| `[3, 9)` | 4 |
| `[9, 24]` | 5 |

Also report `level_range` when the recovery-time interval crosses one or more
level boundaries. A boundary-crossing interval cannot receive `High`
confidence.

## A11. Step 9 — Validate the result

Mandatory checks:

- Stage A ends only after the personnel-safety gate is met.
- Stage B is not declared feasible when continuing inflow equals or exceeds
  effective pumping capacity.
- Stage C does not begin physical repair before required access is restored.
- Stage D includes mandatory verification and approval.
- Mobilization, waiting, drainage, and delay are not counted twice.
- The overlap ledger reproduces the reported net-stage sum.
- Total time lies within `[0, 24]` after model-input truncation.
- Evidence, assumptions, and confidence are internally consistent.

## A12. Required output

```text
Assessment status: {Assessable / Not assessable}

Evidence summary:
- E01: [value, unit, source, status]

Missing critical inputs:
- [item and affected stage]

Assumptions:
- A01: [bounded assumption, basis, affected output]

Scenario classification:
- Hazard persistence: {Low/Medium/High} — [evidence IDs]
- Access difficulty: {Low/Medium/High} — [evidence IDs]
- System damage: {Low/Medium/High} — [evidence IDs]
- Resource adequacy: {Low/Medium/High} — [evidence IDs]
- Treatment/approval complexity: {Low/Medium/High} — [evidence IDs]

Stage durations (months):
- A emergency response and risk elimination: [low, high]; representative = x
- B drainage and debris/mud removal: [low, high]; representative = x
- C equipment and system recovery: [low, high]; representative = x
- D construction restoration and resumption: [low, high]; representative = x

Overlap and critical path:
- [activities, dependencies, overlap treatment, controlling path]

Recovery result:
- Time interval (months): [low, high]
- Representative Time (months): x
- Time Level: n
- Level range: [n_low, n_high]
- Upper-bound truncated: {true/false}
- Confidence: {High/Medium/Low/Not assessable}

Validation:
- [check]: {Pass/Fail} — [concise explanation]

Machine-readable final fields:
Time (months): x
Time Level: n
Stage-wise Duration (months): A=x; B=x; C=x; D=x
```

---

# Appendix B. Vulnerability assessment workflow

## B1. Objective and scope

Estimate:

- `LP1`: fatalities;
- `LP2`: serious injuries;
- `LP3`: minor injuries;
- `LC1`: drainage and mud/debris-removal cost;
- `LC2`: equipment damage cost;
- `LC3`: construction-material and damaged-work cost;
- `LC4`: schedule-delay loss;
- `LE`: environmental-impact equivalent.

Calculate:

`Loss = LP1 + LP2/3 + LP3/60 + (LC1 + LC2 + LC3 + LC4)/400 + LE`

Casualties are persons, direct economic losses are in `10,000 RMB`, and `LE`
must use the specified mapping.

## B2. Step 0 — Extract and classify inputs

Create an evidence table covering at least:

| Group | Required items |
| --- | --- |
| Exposure | total workers on shift, workers in the affected zone, locations, warning time, evacuation routes |
| Event severity | inflow/mud scale, onset speed, collapse/burial, inundation extent, face damage |
| Protection and response | early warning, PPE/protection, emergency plan, drills, rescue access |
| System and equipment | power/ventilation interruption, flooded equipment, equipment inventory, repair/replacement status |
| Economic inputs | water/mud volume, pumping/removal resources, labor and equipment rates, damaged materials/works, downtime, daily delay basis |
| Environment | containment, discharge pathway, receiving environment, affected area, duration, sensitive receptors, remediation |
| Reference cases | casualty, cost, and environmental-loss structure plus comparability factors |

Create a missing-items list. Explicitly distinguish:

- total workers on site;
- workers on shift;
- workers inside the physically affected zone.

Only the last quantity is the casualty hard-bound basis.

## B3. Step 1 — Establish severity, exposure, and consequence pathways

Classify, with evidence IDs:

1. event severity (`Low/Medium/High`);
2. personnel exposure (`Low/Medium/High`);
3. evacuability (`High/Medium/Low`);
4. equipment/material exposure (`Low/Medium/High`);
5. environmental-release potential (`Low/Medium/High`);
6. duration and organizational disruption (`Low/Medium/High`).

Construct a concise consequence-pathway statement:

`hazard → exposed receptors/assets → protective barriers → consequence`

Do not estimate losses before identifying this pathway.

## B4. Step 2 — Estimate casualties

### B4.1 Establish the hard bound

Let `N_affected` be the number of workers in the physically affected zone:

`LP1 + LP2 + LP3 ≤ N_affected`

If `N_affected` is unknown, estimate a bounded interval only when the work-face
layout, shift staffing, and damage extent provide a defensible basis. Otherwise,
casualties are `Not assessable`.

### B4.2 Build lower and upper scenarios

Tie casualty bounds to:

- onset speed and warning time;
- distance to safe refuge/exit;
- route blockage;
- collapse or burial;
- power, ventilation, communications, and lighting;
- plan/drill effectiveness;
- rescue access and response time.

The lower scenario may reflect effective warning and evacuation; the upper
scenario may reflect impaired evacuation or partial burial. Do not apply an
unsupported generic casualty percentage.

### B4.3 Enforce casualty constraints

- `LP1`, `LP2`, and `LP3` must be non-negative integers at each interval bound.
- Severity classes must be mutually exclusive; the same person cannot be
  counted in more than one class.
- The sum must not exceed `N_affected`.
- If the input explicitly reports casualties, use those observations instead
  of re-estimating them.

## B5. Step 3 — Estimate direct economic losses

First create an item ledger. Each cost item must have exactly one owner:

| Item | Quantity/duration | Unit rate | Cost category | Evidence/assumption ID |
| --- | --- | --- | --- | --- |

### B5.1 LC1 — Drainage and mud/debris removal

Include temporary pumps/pipelines, power/fuel, labor, loading, haulage,
treatment, and disposal used specifically for water and mud/debris removal.
Base the estimate on quantities, effective capacities, duration, and unit rates
where available.

Exclude:

- permanent repaired/replaced equipment (`LC2`);
- damaged construction materials or installed works (`LC3`);
- time-driven overhead or contractual delay loss (`LC4`).

### B5.2 LC2 — Equipment damage

For each affected asset, distinguish:

`clean/dry/inspect`, `repair`, or `replace`

Use the applicable cost net of recoverable/salvage value if supplied. Include
power, ventilation, drainage, excavation, loading, transport, monitoring, and
other construction equipment only when exposure or damage is supported by
evidence.

Do not include equipment rental or standby cost caused solely by delay; assign
that to `LC4`.

### B5.3 LC3 — Construction materials and damaged works

Include destroyed or unusable materials and damaged installed works, such as
support, lining-related work, reinforcement, pipes, cables, and stored
materials, when supported by the event footprint.

Exclude mechanical equipment (`LC2`) and geological treatment newly required
to prevent recurrence unless the project's loss-accounting rule explicitly
classifies it as restoration of damaged works.

### B5.4 LC4 — Schedule-delay loss

Calculate from a documented or explicitly assumed downtime interval and a
project-specific daily loss basis. State what the daily rate contains.

`LC4 = non-overlapping delay duration × eligible daily delay rate`

Remove all direct recovery costs already assigned to `LC1–LC3`. If the reported
daily rate includes labor, equipment standby, site overhead, or contractual
costs already itemized elsewhere, deduct the overlap or use a net rate.

## B6. Step 4 — Determine environmental impact and LE

Determine the environmental level from observed or bounded consequence
triggers:

| Level | Consequence description | LE |
| --- | --- | --- |
| 1 | essentially contained; no material ecological disturbance | 0 |
| 2 | minor, controllable, short-term disturbance within the construction area | 0.5 |
| 3 | limited pollution or ecological damage in adjacent areas | 1 |
| 4 | significant pollution or damage over a large area or involving sensitive receptors | 3 |
| 5 | extensive, severe, or long-term ecosystem pollution or damage | 10 |

Use, where available:

- whether water/mud left the construction area;
- discharge volume, duration, and contaminant characteristics;
- affected area and persistence;
- entry into rivers, groundwater, farmland, residential areas, protected areas,
  or water-source protection zones;
- containment, treatment, remediation, and observed recovery.

If release pathways, receptors, or affected extent are missing, return an
environmental-level interval and the corresponding `LE` interval. Because the
mapping is nonlinear, map each endpoint first; do not average level numbers
before converting to `LE`.

## B7. Step 5 — Apply knowledge-graph rules and case calibration

Record:

- query terms;
- retrieved rule/case node identifiers;
- relevant returned properties;
- how each retrieved item was used.

If retrieval fails, set `knowledge_retrieval = unavailable` and continue only
with rules explicitly supplied in the assessment request. Do not imply that the
graph validated the result.

For reference cases, compare event severity, exposure, asset concentration,
resource capacity, environmental setting, and price/time basis. Adjust only the
relevant component interval, and preserve pre- and post-calibration estimates.

## B8. Step 6 — Calculate the vulnerability interval

For monotonic, non-negative inputs:

`Loss_low = LP1_low + LP2_low/3 + LP3_low/60 + (LC1_low + LC2_low + LC3_low + LC4_low)/400 + LE_low`

`Loss_high = LP1_high + LP2_high/3 + LP3_high/60 + (LC1_high + LC2_high + LC3_high + LC4_high)/400 + LE_high`

`Loss_representative = (Loss_low + Loss_high) / 2`

If the assessment request provides component representative values produced by
validated evaluator-specific scenarios, also calculate Loss from those values
and report any material difference from the interval midpoint.

Map the representative Loss to the vulnerability level:

| Vulnerability interval | Level |
| --- | --- |
| `[0, 1)` | 1 |
| `[1, 3)` | 2 |
| `[3, 10)` | 3 |
| `[10, 30)` | 4 |
| `[30, 100]` | 5 |

Report `level_range` when `[Loss_low, Loss_high]` crosses a boundary. If
`Loss_high > 100`, preserve the physical estimate, flag it as outside the
reference domain, and use the project's specified downstream truncation rule;
do not silently cap it.

## B9. Step 7 — Validate the result

Mandatory checks:

- casualties are non-negative integers and do not exceed affected workers;
- observed casualties are not overwritten by model estimates;
- all `LC` values use `10,000 RMB`;
- every economic item appears in one category only;
- `LC4` uses a net delay rate without duplicated direct recovery costs;
- environmental level and `LE` mapping agree exactly;
- lower/upper scenario assumptions are internally consistent;
- the Loss arithmetic reproduces the reported interval and representative;
- any boundary crossing or outside-domain result is flagged;
- confidence matches missingness and sensitivity.

## B10. Required output

```text
Assessment status: {Assessable / Not assessable}

Evidence summary:
- E01: [value, unit, source, status]

Missing critical inputs:
- [item and affected component]

Assumptions:
- A01: [bounded assumption, basis, affected output]

Consequence-pathway classification:
- Event severity: {Low/Medium/High} — [evidence IDs]
- Personnel exposure: {Low/Medium/High} — [evidence IDs]
- Evacuability: {High/Medium/Low} — [evidence IDs]
- Asset exposure: {Low/Medium/High} — [evidence IDs]
- Environmental-release potential: {Low/Medium/High} — [evidence IDs]

Component results:
- LP (persons): LP1=[low,high]; LP2=[low,high]; LP3=[low,high]
- LC (10,000 RMB): LC1=[low,high]; LC2=[low,high]; LC3=[low,high]; LC4=[low,high]
- Environmental impact: Level=[low,high]; LE=[low,high]

Vulnerability result:
- Loss interval: [low, high]
- Representative Loss: x
- Vulnerability Level: n
- Level range: [n_low, n_high]
- Outside reference domain: {true/false}
- Confidence: {High/Medium/Low/Not assessable}

Knowledge-graph use:
- Retrieval status: {available/unavailable}
- Rules/cases used: [identifiers and purpose]

Validation:
- [check]: {Pass/Fail} — [concise explanation]

Machine-readable final fields:
LP (persons): LP1=x; LP2=x; LP3=x
LC (10,000 RMB): LC1=x; LC2=x; LC3=x; LC4=x
Environmental impact: LE=x
Loss: x
```
