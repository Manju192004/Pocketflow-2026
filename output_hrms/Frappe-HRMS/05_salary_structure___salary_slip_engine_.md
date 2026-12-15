# Chapter 5: Salary Structure & Salary Slip Engine

Welcome back! In [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md), the system finally knew whether Ravi was Present, Half Day, Absent, or On Leave. Now Priya must answer Ravi's next question:

> "Okay, I worked most of January. How much will I actually be paid?"

That sounds like simple maths, but payroll has to handle formulas, unpaid days, bonuses, tax, loans, and benefits — all at once. Most payroll bugs live here.

Frappe HRMS solves it like a **recipe plus a calculator**:

- A **Salary Component** is an ingredient: Basic, HRA, PF, Income Tax.
- A **Salary Structure** is the recipe combining those ingredients.
- A **Salary Structure Assignment** links that recipe to one employee from a date.
- A **Salary Slip** runs the calculator for one period.

> **Beginner words:** *Prorate* means "cut proportionally" — 18 days out of 20 means 90% pay. *Gross Pay* is earnings before deductions. *Net Pay* is the take-home amount after deductions and loans.

## Our central story: Ravi's January payslip

Priya gives Ravi this monthly recipe:

| Component | Type | Rule | Full-month amount |
|---|---|---|---|
| Basic Salary (`B`) | Earning | Fixed 50,000, depends on payment days | 50,000 |
| House Rent Allowance (`HRA`) | Earning | Formula: `B * 0.4` | 20,000 |
| Special Allowance (`SA`) | Earning | Fixed 10,000, depends on payment days | 10,000 |
| PF (`PF`) | Deduction | Formula: `B * 0.12` | 6,000 |
| Professional Tax (`PT`) | Deduction | Fixed 200 | 200 |
| Income Tax (`TAX`) | Deduction | Variable, based on taxable salary | Calculated yearly |

But January is not a perfect month for Ravi:

- Total working days, excluding holidays: **20**
- Payment days after Absent and Leave Without Pay days from [Leave Ledger System](03_leave_ledger_system_.md): **18**
- One-time bonus through **Additional Salary**: **5,000**
- Flexible meal benefit claimed: **1,500**
- Loan EMI to deduct: **2,000**

By the end of this chapter, his Salary Slip should show:

| Line | Amount |
|---|---|
| Basic prorated: 50,000 × 18/20 | 45,000 |
| HRA: 40% of prorated Basic | 18,000 |
| Special Allowance prorated | 9,000 |
| Bonus + Meal Benefit | 6,500 |
| **Gross Pay** | **78,500** |
| PF + Professional Tax + Income Tax | −8,600 |
| Loan repayment | −2,000 |
| **Net Pay** | **67,900** |

No HR person calculated that by hand. Let us build the calculator step by step.

```mermaid
flowchart LR
    C[Salary Component<br/>ingredient] --> S[Salary Structure<br/>recipe]
    S --> A[Salary Structure Assignment<br/>recipe for Ravi]
    A --> SL[Salary Slip<br/>calculator]
    ATT[Attendance / Leave<br/>payment days] --> SL
    ADD[Additional Salary + Benefits] --> SL
    SL --> NET[Gross - Deductions - Loans = Net Pay]
```

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Salary Component** | One ingredient | Basic, HRA, Tax — with abbreviation, formula, condition |
| **Salary Structure** | The recipe | Lists earning and deduction rows for a role/company |
| **Salary Structure Assignment** | Recipe assigned to Ravi | Links structure + tax slab + cost centers from a date |
| **Salary Slip** | Calculator output for one month | Prorates, adds extras, computes tax, loans, net pay |
| **Additional Salary** | Extra topping or correction | One-time bonus, recurring allowance, recovery, leave encashment |
| **Income Tax Slab** | Tax timetable | Percentage slabs used by the special tax component |

## Step 1: Salary Component — the ingredient

Priya first creates ingredients in `hrms/payroll/doctype/salary_component/salary_component.py`.

Every component has:

| Field | Plain meaning |
|---|---|
| `type` | Earning or Deduction |
| `salary_component_abbr` | Short name for formulas, like `B`, `HRA`, `PF` |
| `amount`, `formula`, `condition` | Fixed amount, calculation, or "only if..." rule |
| `amount_based_on_formula` | Should the engine evaluate the formula? |
| `depends_on_payment_days` | Cut this amount if payment days are less? |
| `is_tax_applicable` | Does tax apply on this earning? |
| `variable_based_on_taxable_salary` | Special flag for Income Tax — no fixed amount |
| `is_flexible_benefit` | Employee chooses/claims this benefit |
| `statistical_component` | Only for calculations, never paid as a row |

If Priya forgets the abbreviation, the system invents one from the first letters:

```python
def validate_abbr(self):
    if not self.salary_component_abbr:
        words = self.salary_component.split()
        self.salary_component_abbr = "".join(c[0] for c in words).upper()
    self.salary_component_abbr = self.salary_component_abbr.strip()
```

**In plain words:** "House Rent Allowance" becomes `HRA`. "Basic Salary" becomes `BS` unless Priya types `B`. Abbreviations must be unique, because formulas use them like variable names.

**Input:** Component name = House Rent Allowance, Type = Earning.  
**Output:** An ingredient named `HRA` that formulas can call.

The component also warns if no accounting account is set, because later [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md) needs to book the expense. A statistical component is exempt from that warning.

## Step 2: Salary Structure — the recipe

Next Priya creates a **Salary Structure** in `hrms/payroll/doctype/salary_structure/salary_structure.py`. Its two lists, `earnings` and `deductions`, contain child rows called **Salary Detail**.

When Priya picks "Basic Salary" in a row, the structure copies the component's flags into that row:

```python
for table in ["earnings", "deductions"]:
    for d in self.get(table):
        defaults = frappe.db.get_value("Salary Component", d.salary_component, fields, as_dict=1)
        for fieldname in overwritten_fields:
            d.set(fieldname, defaults.get(fieldname))
```

**In plain words:** The recipe row inherits settings like `depends_on_payment_days` and `is_tax_applicable` from the master ingredient. Priya mainly adds the amount or formula for this company/role.

Two recipe rules matter a lot:

**Rule 1 — Tax ingredient has no amount of its own:**

```python
if row.variable_based_on_taxable_salary and (row.amount or row.formula):
    frappe.throw(_("Cannot set amount or formula for tax component"))
```

**In plain words:** Income Tax is not "3,000 fixed". The engine must calculate it from the tax slab later. Giving it a formula here would fight with the tax engine.

**Rule 2 — Flexible benefits need a budget:**

```python
if have_a_flexi and flt(self.max_benefits) == 0:
    frappe.throw(_("Max benefits should be greater than zero"))
if have_a_flexi and flexi_amount < flt(self.max_benefits):
    frappe.throw(_("Flexible component total should not be less than max benefits"))
```

**In plain words:** If Ravi can claim up to 2,000 in meal benefits, the recipe's flexible components must offer at least 2,000. Otherwise Priya promised a wallet bigger than the ingredients inside it.

There is also a famous double-counting guard. If HRA's formula already uses `B`, and `B` is already prorated to payment days, then HRA must **not** also have `depends_on_payment_days` ticked — or HRA gets cut twice. The structure validation throws an error explaining exactly that.

**Input:** Earnings = Basic 50,000 + HRA formula + Special Allowance; Deductions = PF formula + PT + TAX.  
**Output:** A reusable recipe named, say, "Software Engineer Salary Structure".

## Step 3: Salary Structure Assignment — Ravi gets the recipe

A recipe alone pays nobody. Priya must assign it to Ravi in `hrms/payroll/doctype/salary_structure_assignment/salary_structure_assignment.py`.

The assignment stores: employee, salary structure, company, currency, `from_date`, income tax slab, payroll payable account, and payroll cost centers. It can also carry `base`/`variable` amounts that formulas may reference.

First, dates must make sense against Ravi's Employee record from [Employee Master & Approvers](02_employee_master___approvers_.md):

```python
if joining_date and getdate(self.from_date) < joining_date:
    frappe.throw(_("From Date cannot be before joining Date"))
if frappe.db.exists("Salary Structure Assignment", {"employee": self.employee, "from_date": self.from_date, "docstatus": 1}):
    frappe.throw(_("Salary Structure Assignment already exists"), DuplicateAssignment)
```

**In plain words:** Ravi cannot be paid by this recipe before he joined, and he cannot have two submitted assignments starting on the exact same date.

Second, if the recipe contains a tax component, a tax slab is mandatory:

```python
tax_component = get_tax_component(self.salary_structure)
if tax_component and not self.income_tax_slab:
    frappe.throw(_("Income Tax Slab is mandatory"))
```

**In plain words:** "Your recipe has Income Tax, but you did not say which tax timetable to use." The slab currency must also match the assignment currency.

Third, cost centers must add up:

```python
total_percentage = sum(flt(r.percentage) for r in self.payroll_cost_centers)
if total_percentage != 100:
    frappe.throw(_("Total percentage against cost centers should be 100"))
```

**In plain words:** Ravi's salary can be split 70% to Backend and 30% to a project, but never 110%. If Priya leaves it blank, the system suggests 100% from Ravi's `payroll_cost_center`, or his Department's.

Priya can also click **Assign Salary Structure** on the structure itself to assign many active employees at once, filtered by department, designation, grade, branch, or one employee. More than 20 people runs as a background job, and employees who already have the same assignment are skipped.

Later, when a slip is created, the system asks: "Which assignment applies on this date?" It picks the latest submitted `from_date` that is on or before the slip start:

```python
rows = frappe.db.sql("select salary_structure from `tabSalary Structure Assignment` where employee=%s and docstatus=1 and %s>=from_date order by from_date desc limit 1", (employee, on_date))
return rows[0][0] if rows else None
```

**In plain words:** Ravi got a raise on 1 April? January slips still find the old assignment, April slips find the new one. History is preserved.

## Step 4: Salary Slip — count payment days first

Priya now creates Ravi's January **Salary Slip** in `hrms/payroll/doctype/salary_slip/salary_slip.py`. Before any formula runs, the slip must answer: "How many days should Ravi be paid for?"

Payroll Settings decides the source:

- **Payroll based on Attendance:** read Absent, Half Day, and On Leave records from Chapter 4.
- **Payroll based on Leave Application:** read approved LWP/PPL leave records directly from Chapter 3.

Simplified, the counting is:

```python
working_days = date_diff(self.end_date, self.start_date) + 1
if not include_holidays:
    working_days -= len(holidays)
payment_days = working_days - lwp - absent
```

**In plain words:** January has 31 calendar days. Remove holidays if the setting says so → 20 working days. Remove 1 Absent day and 1 LWP day, including half-day fractions → **18 payment days**.

Paid Casual Leave does **not** reduce payment days. Only unpaid categories do: Absent, LWP, and the unpaid part of Partially Paid Leave. A Half Day marked Absent reduces pay by the configured fraction, usually 0.5.

The slip also protects itself: the employee must be Active, joining must be on or before the period end, relieving must not be before the period start, and a duplicate slip for the same employee and period is blocked.

**Input:** Employee = Ravi, Start = 1 Jan, End = 31 Jan.  
**Output:** `total_working_days = 20`, `payment_days = 18`, `leave_without_pay` and `absent_days` filled in.

## Step 5: The engine evaluates the recipe — order matters!

Now the calculator runs. This order is the heart of the chapter, in `calculate_net_pay()`:

```python
self.calculate_component_amounts("earnings")
self.gross_pay = self.get_component_totals("earnings", depends_on_payment_days=1)
self.calculate_component_amounts("deductions")
set_loan_repayment(self)
self.set_net_pay()
```

**In plain words:** Earnings first, so HRA can use Basic. Then gross total. Then deductions, so PF can use Basic too. Then loans. Finally net pay.

For every row, the engine builds one big dictionary called `data` — think of it as a notebook of named values that formulas can read:

```python
data.update(self._salary_structure_assignment)
data.update(self.as_dict())
data.update(employee.as_dict())
data.update(component_abbr_map)
```

**In plain words:** The notebook contains assignment fields like `base`, slip fields like `payment_days`, employee fields, and every component abbreviation starting at 0. As each row is calculated, its abbreviation is written into the notebook for the next row.

Then each row is evaluated:

```python
if condition and not _safe_eval(condition, self.whitelisted_globals, data):
    return None
if struct_row.amount_based_on_formula and formula:
    amount = flt(_safe_eval(formula, self.whitelisted_globals, data))
data[struct_row.abbr] = amount
```

**In plain words:** If the condition is false, skip this ingredient completely. If it's formula-based, safely evaluate the formula using the notebook. Then store the result under its abbreviation.

So for Ravi:

1. `B` = 50,000 fixed, then prorated because `depends_on_payment_days` is ticked → notebook `B = 45,000`.
2. `HRA` formula `B * 0.4` reads the notebook → 18,000. HRA's own payment-days flag is off, because `B` was already prorated.
3. `SA` = 10,000 prorated → 9,000.
4. `PF` formula `B * 0.12` → 5,400.

The prorating itself is one line of maths:

```python
if row.depends_on_payment_days and self.total_working_days:
    amount = flt(row.default_amount * self.payment_days / self.total_working_days)
```

**In plain words:** `default_amount × payment_days ÷ total_working_days`. That is the whole secret behind 50,000 becoming 45,000.

A **statistical component** is calculated into the notebook but never added as a paid row — useful when a formula needs a total that nobody receives directly. And if a component evaluates to zero, it is normally removed from the slip unless "remove if zero valued" is unticked on the component.

## Step 6: Additional Salary and flexible benefits — the extras

The recipe is not the whole salary. Real life adds extras through **Additional Salary** in `hrms/payroll/doctype/additional_salary/additional_salary.py`.

Priya creates a one-time bonus for Ravi: Earning, Bonus component, 5,000, Payroll Date in January, overwrite = No. The engine adds it **on top** of the recipe. If overwrite were ticked, it would **replace** the recipe amount for that component instead.

Additional Salary comes in two flavours:

| Flavour | Meaning | Example |
|---|---|---|
| Non-recurring | One payroll date | January bonus, leave encashment payout |
| Recurring | From-date to to-date | Travel allowance for Jan–Mar |

Recurring amounts are prorated if the slip period only partly overlaps:

```python
amount_per_day = self.amount / total_days
start = max(sal_start, self.from_date)
end = min(sal_end, self.to_date)
return amount_per_day * (date_diff(end, start) + 1)
```

**In plain words:** "5,000 for the whole period, but the slip only covers part of it — pay only the overlapping days."

This is also how [Leave Ledger System](03_leave_ledger_system_.md) pays encashment: it creates an Additional Salary, and the next slip picks it up. On slip submission, linked Gratuity/Leave Encashment records are marked Paid.

Flexible benefits work differently. Ravi's meal benefit is not a formula on the recipe row. He applies/claims, and the engine asks the benefit system for the actual amount:

```python
if struct_row.is_flexible_benefit:
    amount = get_benefit_claim_amount(...) or get_benefit_component_amount(...)
    self.update_component_row(struct_row, amount, "earnings")
```

**In plain words:** "Recipe says meal benefit exists up to 2,000. Ravi claimed 1,500, so put 1,500 on the slip." In the last payroll period of the year, unclaimed taxable benefits can be adjusted and taxed — the detailed tax year-end logic lives in the next payroll chapters.

**Input:** Bonus Additional Salary 5,000 + Meal claim 1,500.  
**Output:** Gross Pay rises from 72,000 to **78,500**.

## Step 7: Income Tax — estimate the year, spread over months

Income Tax is the trickiest ingredient, because it is not monthly maths. The engine estimates Ravi's **whole year**, computes tax on that year, subtracts tax already paid, and spreads the remainder over the remaining months:

```python
total_tax = calculate_tax_by_tax_slab(total_taxable_earnings, self.tax_slab)
current_tax = (total_tax - tax_paid_till_date) / remaining_sub_periods
```

**In plain words:** Annual tax 36,000, already paid 0, remaining periods 12 → January tax 3,000. Next month it recomputes with actual paid tax, so errors correct themselves over the year.

To estimate the year, the engine adds together:

- Taxable earnings from submitted slips earlier in the payroll period, plus opening `taxable_earnings_till_date` if Ravi joined mid-year from another system
- Current month's taxable earnings based on payment days
- Future months at full structured amount × remaining periods
- Additional earnings and other declared income
- Minus exemptions: standard exemption, declarations, and submitted proofs

Then `calculate_tax_by_tax_slab()` walks the slab percentages, applies marginal relief if crossing a slab would cause a sudden tax jump, and adds other taxes/charges like cess.

This is why Step 3 warned about missing opening entries. If Ravi transferred from another payroll system in June and Priya enters no opening taxable earnings or tax deducted, July's tax will be wrong — the engine simply does not know about January–June.

A special case: an Additional Salary can be flagged `deduct_full_tax_on_selected_payroll_date`. Then its full tax impact is deducted in that one month instead of being spread.

## Step 8: Loans and Net Pay — the final line

After deductions, the engine attaches loan repayments:

```python
set_loan_repayment(self)
self.net_pay = flt(self.gross_pay) - flt(self.total_deduction) - flt(self.total_loan_repayment)
self.rounded_total = rounded(self.net_pay)
```

**In plain words:** Gross 78,500 − deductions 8,600 − loan 2,000 = **Net Pay 67,900**. The slip also converts amounts to company currency using the exchange rate, rounds the total if required, and writes the amount in words.

On **submit**, three things happen automatically:

```python
make_loan_repayment_entry(self)
self.update_payment_status_for_gratuity_and_leave_encashment()
if email_setting:
    self.email_salary_slip()
```

**In plain words:** Create the loan repayment entry, mark linked encashment/gratuity as Paid, and email Ravi his slip if Payroll Settings enables it. Net Pay below zero is blocked on submit. On cancel, the loan repayment entry is cancelled and unsent slip emails are deleted.

One alternative mode exists for hourly workers: if the structure is `salary_slip_based_on_timesheet`, the main earning component is overwritten by `hour_rate × total_working_hours` from Timesheets. Ravi is monthly, so we ignore that path — but it is a common source of "why is my Basic different?" surprises.

## Under the hood: step by step

1. Priya creates the slip for Ravi and January.
2. The slip finds Ravi's active Salary Structure Assignment for that date.
3. It pulls the submitted Salary Structure and counts working/payment days from Attendance or Leave.
4. It evaluates earnings in recipe order, prorating payment-days components.
5. It adds Additional Salaries and flexible benefit amounts.
6. It evaluates deductions, computes variable Income Tax, attaches loan repayments, and calculates Net Pay.
7. Priya submits — loan entry is created and Ravi is emailed.

```mermaid
sequenceDiagram
    participant HR as HR User
    participant SL as Salary Slip
    participant SSA as Salary Structure Assignment
    participant SS as Salary Structure
    participant ATT as Attendance and Leave
    HR->>SL: Create slip for Jan
    SL->>SSA: Find active assignment
    SL->>SS: Pull components
    SL->>ATT: Count working / payment days
    SL->>SL: Eval formulas, tax, loans
    SL-->>HR: Draft slip: Net 67,900
```

## Why most payroll bugs live here

| Symptom | Likely cause |
|---|---|
| HRA is zero or wrong | Condition false, or HRA row placed before Basic row |
| Salary cut twice | Formula uses prorated `B` **and** `depends_on_payment_days` is ticked |
| Tax is wildly wrong | Missing tax slab, wrong slab currency, or missing opening entries |
| Bonus missing from slip | Additional Salary not submitted, disabled, or payroll date outside slip period |
| Meal benefit differs | Claim amount used instead of recipe amount; last-period adjustment applied |
| "Slip already created" error | Duplicate slip for same employee and period |
| Amount changed after joining mid-month | Payment days correctly prorated — check `total_working_days` vs holidays setting |

When something looks wrong, open the slip and check in this order: assignment `from_date` → payment days → component order and abbreviations → Additional Salary dates → tax slab and opening entries.

## Recap

- **Salary Component** is the ingredient: abbreviation, formula, condition, payment-days and tax flags.
- **Salary Structure** is the recipe: earning and deduction rows, copying defaults from components.
- **Salary Structure Assignment** links the recipe to an employee from a date, with tax slab and cost centers.
- **Salary Slip** is the calculator: it counts payment days, prorates dependent components, evaluates formulas in order, adds Additional Salaries and flexible benefits, computes variable tax by annualizing income, deducts loans, and produces Net Pay.
- Order, abbreviations, and payment-days flags are where most bugs hide.

Ravi's first salary is calculated — 67,900 take-home, with bonus, meal benefit, tax, and loan all explained. Next, Ravi travels for work and needs money before the trip, which brings us to [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)