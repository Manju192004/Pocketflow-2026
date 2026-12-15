# Chapter 7: Payroll Entry, Tax & Accounting

Welcome back! In [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md), Ravi's Bengaluru trip was fully settled — advance claimed, expense booked, 2,000 reimbursed. Now it is month-end.

Priya has 50 employees to pay. She cannot create 50 Salary Slips by hand, submit them one by one, type accounting entries in a spreadsheet, and then pay the bank file separately.

> "How do I run January payroll for *everyone* in one go — correctly, with tax, and with proper accounting?"

That is exactly this chapter.

Think of **Payroll Entry as a factory assembly line for a pay run**. Like an accountant batching a month's payslips:

1. Select employees
2. Create and submit many Salary Slips automatically
3. Post one accrual Journal Entry: debit earnings, credit deductions and Payroll Payable
4. Later, a Bank Entry pays the net cash

Taxation sits inside this flow via **Payroll Period, Income Tax Slab, exemptions and proofs** — annualising earnings, subtracting exemptions, applying slabs and other charges.

> **Beginner words:** *Accrual* means "book it now, pay cash later". *Payroll Payable* is the company's IOU notebook page: "we owe employees this much". *Annualise* means "estimate the full year's income from one month's salary".

## Our central story: Priya runs January payroll

Priya opens a new **Payroll Entry** for January:

| Input | Value |
|---|---|
| Company | Acme |
| Start / End | 1 Jan to 31 Jan |
| Payroll Payable Account | Salaries Payable |
| Payment Account (Bank) | HDFC Bank |
| Employees selected | Ravi + 49 others |

She clicks buttons in order:

```mermaid
flowchart LR
    A[Payroll Entry<br/>select employees] --> B[Create Salary Slips]
    B --> C[Submit Salary Slips]
    C --> D[Accrual Journal Entry<br/>we owe this]
    D --> E[Bank Entry<br/>cash actually paid]
```

By the end, Ravi's slip from [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) — Gross 78,500, Deductions 8,600, Net 67,900 — is not alone. It is batched with everyone else into one accounting entry, and tax for the full year has been estimated correctly.

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Payroll Entry** | Factory assembly line / batch sheet | Selects employees, creates slips, submits them, posts journals |
| **Payroll Period** | Tax year diary | e.g. 1 Apr 2024 to 31 Mar 2025 for the company |
| **Income Tax Slab** | Tax timetable | % slabs, standard exemption, other charges like cess |
| **Employee Tax Exemption Declaration** | Ravi's early estimate | "I expect to claim 80C, HRA this year" |
| **Employee Tax Exemption Proof Submission** | Ravi's actual bills | Proof wins over estimate |
| **Employee Other Income** | Income outside salary | Rent, interest — added to taxable income |
| **Salary Component Account** | Account label on an ingredient | Basic -> Salary Expense, PF -> PF Payable |
| **Journal Entry (Accrual)** | Booking the IOU | Debit expenses, credit deductions + Payroll Payable |
| **Journal Entry (Bank Entry)** | Paying the IOU | Debit Payroll Payable, credit Bank |

## Step 1: Payroll Period — the tax year diary

Tax is not monthly. It is yearly. So first Priya defines a **Payroll Period** in `hrms/payroll/doctype/payroll_period/payroll_period.py`.

Periods for the same company cannot overlap:

```python
def validate(self):
    self.validate_from_to_dates("start_date", "end_date")
    self.validate_overlap()
```

**In plain words:** Start must be before end, and no other period for Acme may cover the same dates. Two tax years cannot fight over January.

**Input:** Company = Acme, Start = 1 Apr, End = 31 Mar next year.  
**Output:** A diary page that every tax calculation in this chapter will refer to: "this is the year".

## Step 2: Income Tax Slab — the tax timetable

Next, the timetable itself. In `hrms/payroll/doctype/income_tax_slab/income_tax_slab.py`:

```python
class IncomeTaxSlab(Document):
    def validate(self):
        if self.company:
            self.currency = erpnext.get_company_currency(self.company)
```

**In plain words:** If Priya attaches the slab to Acme, its currency automatically becomes Acme's currency. No mismatched ₹ slab on a $ salary.

Inside the slab are rows like:

| From | To | Tax % |
|---|---:|---:|
| 0 | 3,00,000 | 0% |
| 3,00,001 | 6,00,000 | 5% |
| 6,00,001 | 9,00,000 | 10% |

Plus: `standard_tax_exemption_amount` (a flat amount subtracted for everyone), `allow_tax_exemption` (should proofs count at all?), and a child table for **other taxes and charges** — for example cess = 4% on top of slab tax.

Remember from Chapter 5: if Ravi's Salary Structure has an Income Tax component, his Salary Structure Assignment *must* point to a slab. No slab, no tax calculation.

## Step 3: Exemptions and proofs — coupons that reduce tax

Ravi's annual income is not fully taxable. He gets coupons:

1. **Standard exemption** — flat, from the slab
2. **Non-taxable earnings** — components where `is_tax_applicable = 0`
3. **Exempted deductions** — components where `exempted_from_income_tax = 1`, like PF
4. **Declared / proved categories** — 80C, HRA, etc., each with a maximum in **Employee Tax Exemption Category**
5. **Other Income** — this one *adds* tax, it does not subtract

Early in the year Ravi submits a **Declaration**: "I will invest in 80C". Later he submits **Proofs**: actual bills. Proof wins:

```python
# income_tax_computation.py - simplified
if source == "Employee Tax Exemption Declaration" and employee in employees_with_proofs:
    continue  # proof already counted, skip declaration
```

**In plain words:** If Ravi already gave proof, do not count his old estimate again. One coupon, counted once, using the real value.

Every category also has a cap:

```python
max_eligible = max_exemptions.get(d.exemption_category)
if max_eligible and amount > max_eligible:
    amount = max_eligible
self.employees[employee]["total_exemption"] += amount
```

**In plain words:** Ravi claims 2,00,000 under a category capped at 1,50,000. Only 1,50,000 counts.

### Special case: HRA in India

HRA exemption is regional logic in `hrms/regional/india/utils.py` — you will see regionalisation fully in [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md). The rule is the minimum of three cases:

```python
exemptions.append(annual_hra)  # 1. actual HRA received
exemptions.append(annual_rent - annual_basic * 0.1)  # 2. rent minus 10% basic
exemptions.append(annual_basic * (0.5 if metro else 0.4))  # 3. 50% / 40% basic
return min(exemptions)
```

**In plain words:** The government gives you the *smallest* of what you received, what you actually paid minus 10% of basic, and 50% of basic in a metro (40% outside). Priya's company must also set Basic and HRA components on the Company record, or the calculation stops with a clear error.

**Input:** Ravi's rent, basic, HRA received. **Output:** One eligible HRA exemption amount added to his total exemptions.

## Step 4: Payroll Entry — Priya selects the batch

Now the factory starts. In `hrms/payroll/doctype/payroll_entry/payroll_entry.py`, Priya fills Company, currency, dates, Payroll Payable Account, and clicks **Get Employees**.

```python
@frappe.whitelist()
def fill_employee_details(self):
    filters = self.make_filters()
    employees = get_employee_list(filters=filters, as_dict=True)
    self.set("employees", employees)
    self.number_of_employees = len(employees)
```

**In plain words:** Build filters from the form, find matching employees, fill the child table, count them.

Who matches? Simplified idea from `get_filtered_employees()`:

- Employee is not Inactive, belongs to the company
- Joined on or before period end, not relieved before period start
- Has a submitted Salary Structure Assignment with an active structure for this company, currency and frequency
- Assignment's payroll payable account matches this Payroll Entry
- **Not already payrolled** for these exact dates — `remove_payrolled_employees()` removes anyone with a submitted slip already

Priya can narrow further by Branch, Department, Designation, or Grade.

Before she can submit the Payroll Entry itself, three guardrails run:

```python
def before_submit(self):
    self.validate_existing_salary_slips()
    self.validate_payroll_payable_account()
    if self.get_employees_with_unmarked_attendance():
        frappe.throw(_("Attendance is not marked for some employees."))
```

**In plain words:** No duplicate slips for these dates. Payable account must be valid. And if Payroll Settings says "validate attendance", every working day minus holidays must have an Attendance record from [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md) — otherwise January pay would be guessed.

The payable account check is small but important:

```python
def validate_payroll_payable_account(self):
    if frappe.db.get_value("Account", self.payroll_payable_account, "account_type"):
        frappe.throw(_("Account type cannot be set for payroll payable account"))
```

**In plain words:** Payroll Payable is a plain IOU account you create yourself. If you pick an account already typed as Receivable/Payable by ERPNext, stop and fix it.

On submit, Payroll Entry does *not* yet create slips. It just becomes the batch header. The work happens via buttons.

## Step 5: Create Salary Slips — the conveyor belt starts

Priya clicks **Create Salary Slips**. For Ravi and 49 others:

```python
if len(employees) > 30 or frappe.flags.enqueue_payroll_entry:
    frappe.enqueue(create_salary_slips_for_employees, employees=employees, args=args)
else:
    create_salary_slips_for_employees(employees, args)
```

**In plain words:** More than 30 people? Run in background and show "Queued". Small batch? Run now. Either way, one Salary Slip per employee is inserted with `payroll_entry = this batch`, same start/end dates, posting date, exchange rate, and tax flags.

Those tax flags matter: `deduct_tax_for_unclaimed_employee_benefits` and `deduct_tax_for_unsubmitted_tax_exemption_proof` are passed to every slip. In the last period of the year, unclaimed benefits or missing proofs can be taxed automatically.

Each slip now runs the full engine from Chapter 5: payment days from Attendance or [Leave Ledger System](03_leave_ledger_system_.md), prorating, formulas, Additional Salary, loans — and tax, which we will zoom into in Step 8.

If a slip already exists for an employee, it is skipped with a warning, not duplicated.

## Step 6: Submit Salary Slips — and post the accrual

Priya clicks **Submit Salary Slips**:

```python
for entry in salary_slips:
    salary_slip = frappe.get_doc("Salary Slip", entry[0])
    if salary_slip.net_pay >= 0:
        salary_slip.submit()
        submitted.append(salary_slip)
```

**In plain words:** Submit each draft slip, unless Net Pay is negative — those stay unsubmitted and are reported by name. No silent failures.

Then, immediately after:

```python
if submitted:
    payroll_entry.make_accrual_jv_entry(submitted)
    payroll_entry.email_salary_slip(submitted)
```

**In plain words:** All submitted slips together -> one accrual Journal Entry. Then email slips to employees if Payroll Settings enables it.

### The accrual Journal Entry — booking the IOU

This is the accounting heart. For the whole batch, system totals by component and cost center:

```python
earnings = self.get_salary_component_total(component_type="earnings")
deductions = self.get_salary_component_total(component_type="deductions")
# payable = earnings - deductions
```

**In plain words:** Add up all earnings across all slips. Add up all deductions. The difference is what we owe employees.

Aggregation happens per account + cost center:

```python
key = (item.salary_component, cost_center)
component_dict[key] = component_dict.get(key, 0) + amount_against_cost_center
```

**In plain words:** Ravi's Basic 45,000 and Priya's Basic 90,000 do not stay as two lines. If both are 100% Backend cost center, they become one Basic Expense debit of 1,35,000 for Backend. Clean books, less noise.

But the system must know *which account* Basic maps to:

```python
account = frappe.db.get_value("Salary Component Account",
    {"parent": salary_component, "company": self.company}, "account")
if not account:
    frappe.throw(_("Please set account in Salary Component {0}"))
return account
```

**In plain words:** Every Salary Component needs an account per company. Missing account = clear error naming the component. No guessing.

Cost center for each employee falls back in a chain you already know from [Employee Master & Approvers](02_employee_master___approvers_.md):

```python
if not cost_centers:
    default_cost_center = employee.payroll_cost_center
    if not default_cost_center and department:
        default_cost_center = department.payroll_cost_center
    cost_centers = {default_cost_center or self.cost_center: 100}
```

**In plain words:** Assignment split first, then employee's `payroll_cost_center`, then department's, then the Payroll Entry's cost center. Always 100% total.

Result for January (simplified, 3 employees):

| Account | Debit | Credit | Meaning |
|---|---:|---:|---|
| Basic Salary Expense | 1,35,000 | — | Company spent this |
| HRA Expense | 54,000 | — | Company spent this |
| PF Payable | — | 16,200 | We must remit PF |
| Income Tax Payable | — | 9,000 | We must remit tax |
| **Payroll Payable** | — | **1,63,800** | **We owe employees net pay** |

Debit = Credit. Balanced. This is **accrual**: expense is booked in January even though cash leaves in February.

Two refinements beginners should know:

- **Employee-wise accounting:** If Payroll Settings enables `process_payroll_accounting_entry_based_on_employee`, the Payroll Payable credit is split per employee with `party_type = Employee`. Then Finance can see Ravi's IOU separately from Priya's. Otherwise it is one lump sum.
- **Advance recovery:** If an Additional Salary deduction recovers an Employee Advance from Chapter 6, that amount credits the Advance Receivable account instead of a normal deduction account, linked back to the advance. Ravi's debt shrinks inside payroll itself.

Statistical components and flexible-benefit components flagged `only_tax_impact` are excluded from this journal — they were only for calculation, never cash.

## Step 7: Bank Entry — cash actually leaves

Accrual booked the IOU. Now Finance pays it. Priya clicks **Make Bank Entry** on the same Payroll Entry:

```python
voucher_type = "Cash Entry" if account_type == "Cash" else "Bank Entry"
# Debit Payroll Payable, Credit Bank/Cash payment_account
```

**In plain words:** If the payment account is a Cash account, voucher is Cash Entry, otherwise Bank Entry. Either way: debit the IOU we created, credit the bank.

```mermaid
flowchart TD
    A[Accrual JV<br/>Debit Expense 189000<br/>Credit Deductions 25200<br/>Credit Payroll Payable 163800] --> B[Bank Entry later<br/>Debit Payroll Payable 163800<br/>Credit Bank 163800]
    B --> C[Payroll Payable = 0<br/>IOU cleared]
```

Net paid = earnings − deductions − loan repayments. Loan repayment is subtracted here because the loan entry already reduced the employee's loan balance when the slip was submitted.

The button checks `has_bank_entries()` first — if a Bank/Cash Journal Entry already references this Payroll Entry, Priya is not offered to pay twice. Withheld salaries are handled separately: employees marked `is_salary_withheld` (from a Salary Withholding Cycle) are excluded from the normal bank entry and paid via a separate withheld-salaries bank entry later.

**Input:** Payroll Payable 1,63,800, Bank account HDFC. **Output:** Submitted Journal Entry, Payable cleared, employees actually paid.

## Step 8: Tax inside the slip — annualise, subtract, apply slab

Now zoom back into one slip's tax component. The engine does not tax January alone. It estimates the *whole Payroll Period*:

```mermaid
flowchart LR
    A[Gross earnings<br/>opening + past slips<br/>+ future preview] --> B[Minus exemptions<br/>standard, proofs, HRA]
    B --> C[Plus other income]
    C --> D[Total taxable]
    D --> E[Apply slab<br/>+ other charges]
    E --> F[Minus tax already deducted<br/>spread over remaining months]
```

The **Income Tax Computation** report in `hrms/payroll/report/income_tax_computation/income_tax_computation.py` shows this exact pipeline as a spreadsheet before year-end:

```python
def get_data(self):
    self.get_employee_details()
    self.get_future_salary_slips()
    self.get_gross_earnings()
    self.get_tax_exemptions()  # proofs / declarations / HRA
    self.get_total_taxable_amount()
    self.get_applicable_tax()
```

**In plain words:** Find employees with active assignments and slabs. Preview future months. Add up gross. Subtract exemptions. Compute taxable. Apply slab.

Future preview is clever: if it is April and no future slips exist, the report creates dummy slips for May to March with `process_salary_structure(for_preview=1)` and sums their gross pay. That is annualising.

Opening entries matter only if Ravi joined from another system mid-year:

```python
opening_applicable = getdate(d.from_date) >= getdate(period_start)
taxable_till_date = d.taxable_earnings_till_date if opening_applicable else 0
```

**In plain words:** If Ravi's assignment started inside this tax year, trust the opening taxable earnings Priya typed. If it started earlier, past slips already tell the story — do not double count.

Then slab tax:

```python
tax_amount, other_charges = calculate_tax_by_tax_slab(
    emp_details["total_taxable_amount"], tax_slab)
emp_details["applicable_tax"] = tax_amount
```

**In plain words:** Walk the slab rows, add percentages, then add other taxes/charges like cess. That function also applies marginal relief in India:

```python
if tax_relief_limit < annual_taxable_earning < marginal_relief_limit:
    excess = annual_taxable_earning - tax_relief_limit
    if excess < tax_amount:
        tax_amount = excess  # cap tax to excess income
```

**In plain words:** If earning just 1,000 above a tax-free limit suddenly creates 20,000 tax, cap tax to that 1,000 excess. No cliff-edge punishment.

Finally:

```python
payable_tax = applicable_tax - total_tax_deducted
if payable_tax < 0:
    payable_tax = 0.0
```

**In plain words:** Annual tax minus tax already deducted in earlier slips = still payable. Never negative in this report. The slip then spreads this payable over remaining sub-periods in the year — that is why January tax for Ravi was 3,000 in Chapter 5, and why it self-corrects each month.

## Under the hood: step by step

1. Priya creates Payroll Entry, clicks Get Employees → filtered, not-yet-payrolled employees fill the table.
2. Before submit → duplicate slips, payable account, and unmarked attendance are checked.
3. Create Salary Slips → background job if >30, one draft slip per employee with tax flags.
4. Submit Salary Slips → each slip validates, creates loan repayment, emails later; negative net slips are held back.
5. Accrual JV → totals by Salary Component Account + cost center, debit earnings, credit deductions and Payroll Payable, link JV back to slips.
6. Bank Entry later → debit Payroll Payable, credit Bank/Cash, once only.

```mermaid
sequenceDiagram
    participant HR as Priya HR
    participant PE as Payroll Entry
    participant SS as Salary Slip
    participant JE as Journal Entry
    participant BK as Bank Account
    HR->>PE: Get Employees, Create Slips
    PE->>SS: Create 50 draft slips
    HR->>PE: Submit Slips
    PE->>SS: Submit each slip, calculate tax
    PE->>JE: Accrual JV debit expense, credit payable
    HR->>JE: Make Bank Entry
    JE->>BK: Credit bank, debit payable
```

Cancelling reverses safely, in order:

```python
def on_cancel(self):
    self.delete_linked_salary_slips()
    self.cancel_linked_journal_entries()
    self.db_set("salary_slips_created", 0)
```

**In plain words:** Cancel slips, cancel linked journals including payment ledger entries, reset flags. If more than 50 slips are linked, cancellation is queued in background with a warning — it may take minutes, and errors are logged as comments on the Payroll Entry.

## Recap

- **Payroll Entry is the factory line:** select employees → create slips → submit slips → accrual JV → bank entry. Queued automatically for large batches.
- **Payroll Period** defines the tax year and cannot overlap. **Income Tax Slab** defines percentages, standard exemption, and other charges, with currency from the company.
- **Tax = annualise** (opening + past slips + future preview + other income) **minus exemptions** (standard, non-taxable components, capped declaration/proof categories, HRA minimum-of-three) **then apply slab + charges + marginal relief**, minus tax already deducted, spread over remaining months.
- **Proof beats declaration**, categories are capped, and the Income Tax Computation report previews the full year.
- **Accrual JV** debits earning accounts, credits deduction accounts and Payroll Payable, aggregated by account + cost center from Salary Component Account mapping. **Bank Entry** later debits Payroll Payable and credits Bank/Cash to pay net pay — once only.

Ravi's January salary is now calculated, taxed for the full year, booked in accounts, and paid from the bank — for all 50 employees in a few clicks.

But salary is only half of Ravi's story at work. How is his performance judged, and how do goals become reviews? That is next, in [Appraisal, KRAs & Goals](08_appraisal__kras___goals_.md).


---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)