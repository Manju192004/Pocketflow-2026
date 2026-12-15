# Chapter 8: Appraisal, KRAs & Goals

Welcome back! In [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md), Ravi was paid correctly for January. Now Priya asks a different question at year-end:

> "Ravi worked well this year. How do we *prove* it fairly — not just by memory or favour?"

Think of Appraisal as Ravi's **annual school report card**.

- The school year and exam rules are fixed first.
- Every subject has a fixed share of marks.
- Homework tasks during the year add up to subject marks.
- Ravi writes a self-assessment.
- Teachers and friends give remarks.
- All of it combines into one final score.

> **Beginner words:** A **KRA** is a Key Result Area — a subject on the report card, like "Delivery On Time". **Weightage** is that subject's share of marks, like 40%. **Goal** is a task inside a subject.

## Our central story: Ravi's year-end report card

Priya runs the **2024-25 Appraisal Cycle** for Software Engineers.

Ravi's template says:

| KRA (Subject) | Weightage |
|---|---:|
| Code Quality | 40% |
| Delivery On Time | 40% |
| Team Collaboration | 20% |
| **Total** | **100%** |

During the year Ravi created Goals under those KRAs. By year-end:

| KRA | Root Goal progress | KRA score |
|---|---|---:|
| Code Quality | 80% average | 80 × 40% = 32 |
| Delivery On Time | 80% average | 80 × 40% = 32 |
| Team Collaboration | 100% average | 100 × 20% = 20 |
| **Goal total** |  | **84% → 4.2 / 5** |

Then Ravi's self-rating is **3.9**, peer feedback average is **4.0**, and the final formula gives about **4.1**.

No one typed 4.1 by hand. Let us build the report card step by step.

```mermaid
flowchart LR
    CY[Appraisal Cycle<br/>school year + rules] --> AP[Appraisal<br/>Ravi's report card]
    TP[Appraisal Template<br/>subjects + weightage] --> AP
    GL[Goals<br/>homework tree] --> AP
    FB[Feedback<br/>teacher remarks] --> AP
    AP --> FS[Final Score]
```

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Appraisal Cycle** | School year + exam rules | Period, scoring method, final-score formula, list of students |
| **Appraisal Template** | Report card design for a class | KRAs and rating criteria, always totalling 100% |
| **Designation** | Class name, e.g. Software Engineer | Links a designation to its template |
| **Appraisal** | Ravi's filled report card | One per employee per cycle, pulls KRAs and calculates scores |
| **Goal** | Homework task, possibly with sub-tasks | Tree where child progress rolls up to parent |
| **Employee Performance Feedback** | Remark by a teacher/peer | Submitted feedback with its own total score |

## Step 1: Appraisal Cycle — the school year

Priya first creates a Cycle in `hrms/hr/doctype/appraisal_cycle/appraisal_cycle.py`: Company, Start Date, End Date, and **KRA Evaluation Method**.

There are two methods:

1. **Based on Goal Progress** — marks come automatically from Goal progress %.
2. **Manual Rating** — manager directly gives stars to each Goal/KRA.

```python
def validate(self):
    self.validate_from_to_dates("start_date", "end_date")
    self.validate_evaluation_method_change()
```

**In plain words:** Dates must make sense, and the scoring method gets locked once appraisals exist.

```python
if self.has_value_changed("kra_evaluation_method") and self.check_if_appraisals_exist():
    frappe.throw(_("Evaluation Method cannot be changed..."))
```

**In plain words:** You cannot change exam rules after students have started writing exams.

The Cycle also stores a **Final Score Formula** — we will use it in Step 8. And once a cycle is **Completed**, nothing can be created against it:

```python
if frappe.db.get_value("Appraisal Cycle", cycle, "status") == "Completed":
    frappe.throw(_("Cannot create or change transactions against...Completed"))
```

**In plain words:** Report cards are locked after results are declared. Set status back to In Progress only if you truly need to reopen.

**Input:** 1 Apr 2024 to 31 Mar 2025, method = Based on Goal Progress. **Output:** A year container that every Appraisal and Goal will point to.

## Step 2: Appraisal Template — subjects and weightage

Next Priya defines what a Software Engineer is judged on. In `hrms/hr/doctype/appraisal_template/appraisal_template.py`:

```python
def validate(self):
    self.validate_total_weightage("goals", "KRAs")
    self.validate_total_weightage("rating_criteria", "Criteria")
```

**In plain words:** Both lists — KRAs and self-rating criteria — are checked.

That check lives in a shared helper, `hrms/mixins/appraisal.py`:

```python
total = sum(flt(d.per_weightage) for d in self.get(table_name))
if flt(total, 2) != 100.0:
    frappe.throw(_("Total weightage ... must add up to 100%"))
```

**In plain words:** 40 + 40 + 20 must equal exactly 100. 90% means 10% of marks are missing. 110% means double-counting. The system stops Priya here, politely but firmly.

Ravi's template therefore has:

- **KRAs:** Code Quality 40%, Delivery 40%, Collaboration 20%
- **Rating Criteria (for self-rating):** Technical Skills 50%, Communication 30%, Ownership 20%

The template is linked from **Designation**. Software Engineer → this template. That link is how the system later knows which report card Ravi gets.

## Step 3: Create Appraisals in bulk — one report card per student

Priya clicks **Set Employees** on the Cycle. It pulls active employees by company, and optionally department, branch, or designation:

```python
filters = {"status": "Active", "company": self.company}
if self.designation:
    filters["designation"] = self.designation
employees = frappe.db.get_all("Employee", filters=filters, fields=["name", "designation"])
```

**In plain words:** "Find all active employees of Acme, filtered if Priya asked." Each row gets its template from its Designation. If a designation has no template, Priya gets a yellow warning with a link to fix Designation.

Then **Create Appraisals**:

```python
if len(self.appraisees) > 30:
    frappe.enqueue(create_appraisals_for_cycle, queue="long", timeout=600, appraisal_cycle=self)
else:
    create_appraisals_for_cycle(self, publish_progress=True)
```

**In plain words:** More than 30 students? Create report cards in background. Small class? Create now with a progress bar. Either way, duplicates are skipped silently.

Each new **Appraisal** in `hrms/hr/doctype/appraisal/appraisal.py` validates itself:

```python
validate_active_employee(self.employee)
validate_active_appraisal_cycle(self.appraisal_cycle)
self.validate_duplicate()
self.validate_total_weightage("appraisal_kra", "KRAs")
```

**In plain words:** Ravi must be active, the cycle must be open, there must not already be a report card for Ravi in this cycle or overlapping period, and weightages must again total 100%.

## Step 4: Goals — the homework tree

During the year, Ravi creates **Goals** in `hrms/hr/doctype/goal/goal.py`. A Goal has employee, KRA, appraisal cycle, start/end dates, and progress %.

Goals form a **tree** — like folders inside folders. Ravi's Delivery goal looks like this:

```mermaid
flowchart TD
    P[Ship Feature X<br/>parent goal] --> A[Backend API: 80%]
    P --> B[Frontend UI: 60%]
    P --> C[Tests: 100%]
    A --> R[Parent progress = average = 80%]
    B --> R
    C --> R
```

A parent is a **group goal** (`is_group = 1`). Its own progress is not typed — it is calculated from children:

```python
avg = Avg(Goal.progress) where parent_goal == parent and status != "Archived"
parent.progress = flt(avg)
parent.save()
```

**In plain words:** (80 + 60 + 100) / 3 = **80%**. Update a child, and the parent updates automatically. Archived goals are ignored — like a cancelled homework question.

Two guardrails keep the tree honest. A child must belong to the same person, KRA, and cycle as its parent:

```python
if self.employee != parent.employee:
    frappe.throw(_("Goal should be owned by the same employee as its parent"))
if self.kra != parent.kra:
    frappe.throw(_("Goal should be aligned with the same KRA as its parent"))
```

**In plain words:** Ravi cannot hide his Backend task under Priya's goal, or under a different subject.

Progress itself is capped, and status follows it:

```python
if flt(self.progress) > 100:
    frappe.throw(_("Goal progress percentage cannot be more than 100."))
# 0 = Pending, 100 = Completed, otherwise In Progress
```

**In plain words:** 0% Pending, 50% In Progress, 100% Completed. A group goal starts at 0% on insert, then children fill it.

When a Goal is saved, `on_update()` does two things: update its parent's progress, then tell the Appraisal "recalculate me". If Ravi moves a goal to a different parent, the old parent is also recalculated. If a parent's KRA changes, all children follow it.

**Input:** Child progress 60%. **Output:** Parent progress changes, Appraisal KRA score changes — Ravi did not touch the Appraisal form at all.

## Step 5: Appraisal pulls KRAs and calculates the Goal Score

When Ravi's Appraisal is created, it copies subjects from the template:

```python
for entry in template.goals:
    table = "goals" if self.rate_goals_manually else "appraisal_kra"
    self.append(table, {"kra": entry.key_result_area, "per_weightage": entry.per_weightage})
```

**In plain words:** Same template, two destinations. Auto mode → rows go to `appraisal_kra` and scores come from Goals. Manual mode → rows go to `goals` and a manager types stars. The choice comes from the Cycle method in Step 1.

In auto mode, `set_goal_score()` runs on every save:

```python
avg_completion = Avg(Goal.progress) where kra == kra.kra and parent_goal is empty
kra.goal_completion = flt(avg_completion)
kra.goal_score = flt(kra.goal_completion * kra.per_weightage / 100)
```

**In plain words:** For each KRA, average only the **root** goals (no parent) for Ravi in this cycle, excluding Archived. Children already rolled into roots, so counting them again would double-count.

For Ravi: Code Quality root goals 90% and 70% → 80% completion → 80 × 40/100 = **32**.

Then the total converts percentage to a 5-star score:

```python
goal_score_percentage = sum(entry.goal_score for entry in self.appraisal_kra)
total = flt(goal_score_percentage) / 20  # 100% becomes 5 stars
```

**In plain words:** 32 + 32 + 20 = 84%. 84 / 20 = **4.2**. That is Ravi's `total_score` — the Goal Score.

In **Manual Rating** mode the maths is simpler:

```python
entry.score_earned = flt(entry.score) * flt(entry.per_weightage) / 100
total += flt(entry.score_earned)
```

**In plain words:** Manager gives 4 stars on a 40% goal → 4 × 40/100 = 1.6 earned. Stars above 5 are rejected. Total weightage must still be 100%.

## Step 6: Self Ratings — Ravi marks himself

Ravi now fills `self_ratings`, copied from the template's rating criteria. He gives Technical Skills 4, Communication 3, Ownership 5.

```python
for entry in self.self_ratings:
    score = flt(entry.rating) * flt(number_of_stars) * flt(entry.per_weightage / 100)
    total += flt(score)
self.self_score = flt(total)
```

**In plain words:** Each criterion is weighted. Technical 50% matters more than Ownership 20%. Ravi's weighted self-score comes to about **3.9**. The system reads the star scale (default 5) from the DocType, so companies can change it in one place.

## Step 7: Peer Feedback — teacher remarks

Priya and Alex submit **Employee Performance Feedback** against Ravi's Appraisal. A feedback can be added directly from the Appraisal:

```python
feedback = frappe.get_doc({"doctype": "Employee Performance Feedback",
    "appraisal": self.name, "employee": self.employee, "reviewer": reviewer})
feedback.submit()
```

**In plain words:** Create a remark doc, attach ratings per criteria, submit it. Only submitted feedback counts.

The Appraisal averages all of them:

```python
avg = frappe.qb.avg("Employee Performance Feedback", "total_score",
    {"employee": self.employee, "appraisal": self.name, "docstatus": 1})
self.avg_feedback_score = flt(avg)
```

**In plain words:** Priya 4.5 and Alex 3.5 → average **4.0**. When a new feedback arrives, the Appraisal recalculates and saves its final score again automatically.

## Step 8: Final Score — combining everything

Now the Cycle's rule decides. In `calculate_final_score()`:

```python
if based_on_formula:
    final_score = frappe.safe_eval(sanitized_formula, data)
else:
    final_score = (flt(self.total_score) + flt(self.avg_feedback_score) + flt(self.self_score)) / 3
```

**In plain words:** Either use Priya's custom formula, or simply average the three scores.

The formula notebook `data` contains `goal_score` (4.2), `average_feedback_score` (4.0), `self_appraisal_score` (3.9), plus employee and cycle fields. The formula is sanitized first for safety.

Priya's company chose: `goal_score * 0.6 + average_feedback_score * 0.3 + self_appraisal_score * 0.1`

Result: 2.52 + 1.20 + 0.39 = **4.11 final_score**. Goals matter most, feedback next, self-rating least — exactly what Priya intended. With the simple average it would have been (4.2 + 4.0 + 3.9) / 3 = 4.03.

Finally, Priya completes the cycle — but only if every Appraisal is submitted:

```python
draft = count of Appraisals with docstatus = 0 in this cycle
if draft:
    frappe.throw(_("Please submit the Appraisals before marking the cycle as Completed"))
self.status = "Completed"
```

**In plain words:** No draft report cards left behind. Results day is clean.

## Under the hood: step by step

1. Priya creates Cycle (period + method + formula) and Template (KRAs totalling 100%).
2. Cycle pulls employees, maps each Designation to its template, creates one Appraisal per employee.
3. Appraisal copies KRAs and rating criteria from the template.
4. Ravi updates Goal progress → parent goals roll up → Appraisal KRA scores recalculate.
5. Ravi submits self-ratings, peers submit feedback → averages update.
6. Appraisal combines goal, self, and feedback scores with the Cycle formula → final score. Cycle completes only when all Appraisals are submitted.

```mermaid
sequenceDiagram
    participant HR as Priya HR
    participant CY as Appraisal Cycle
    participant AP as Appraisal
    participant GL as Goal Tree
    participant FB as Feedback
    HR->>CY: Create cycle and template
    CY->>AP: Create Ravi's appraisal
    HR->>GL: Ravi updates child progress 60%
    GL->>AP: Roll up parent, recalculate KRA score
    FB->>AP: Submit feedback, update average
    AP-->>HR: Final score 4.11
```

## Recap

- **Appraisal Cycle** is the school year: period, evaluation method (auto from Goals or manual stars), and final-score formula. Its method locks once appraisals exist, and a Completed cycle blocks changes.
- **Appraisal Template** is the report-card design per Designation: KRAs and rating criteria, each list validated to total **100%** by `AppraisalMixin`.
- **Appraisal** is one employee's report card. It pulls KRAs from the template, blocks duplicates, and calculates four scores: goal score, self score, average feedback score, and final score.
- **Goals form a tree:** child progress averages into parents, parents are the root goals averaged per KRA, archived goals never count, and every Goal update flows back into the Appraisal automatically.
- **Final score** is either the simple average of the three scores or the Cycle's own formula, safely evaluated.

Ravi's report card is complete — goals proven by progress, self-rating weighted, peer feedback averaged, final score explained line by line.

But who sets up these templates, designations, and company rules in the first place? That foundation is next, in [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)