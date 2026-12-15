# Chapter 10: Hooks, DocEvents & Overrides

Welcome back! In [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md), Priya built Acme India's house: foundation, stickers, furniture, and Indian building codes. Ravi got his limited ESS key and could finally work safely.

But one mystery remains from every earlier chapter:

> Ravi's [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md) suddenly became **Paid**. Nobody opened it. Leaves expired overnight. Attendance appeared without anyone clicking a button. How does the system know to do all this by itself?

The answer is one file: `hrms/hooks.py`.

Think of it like an **electrical panel** in a house. The panel itself does almost no work. It just connects switches to lights, fans, and the geyser timer. Flip the right switch, and the right appliance runs — even in another room.

> **Beginner words:** A **hook** is a connection point where your app says "when X happens, run Y". A **DocEvent** is X happening to a document, like a Journal Entry being submitted. An **override** is a replacement part that swaps ERPNext's original code. A **dotted path** is an address like `hrms.hr.doctype.expense_claim.expense_claim.update_payment_for_expense_claim` — folder, file, then function.

## Our central story: Ravi's claim flips to Paid by itself

Friday afternoon, Finance pays Ravi the outstanding 2,000 from his Bengaluru trip. Priya refreshes Ravi's Expense Claim — she never opened the payment — and sees:

**Input:** A submitted Payment Entry / Journal Entry of 2,000 referencing Ravi's claim.  
**Output:** Ravi's claim shows `total_amount_reimbursed = 2,000`, outstanding = 0, status = **Paid**.

Priya asks: "Who updated Ravi's claim?"

Nobody did, manually. A hook did. By the end of this chapter you will be able to trace *any* such mystery in four steps, starting from `hooks.py`.

```mermaid
flowchart LR
    A[hooks.py<br/>wiring diagram] --> B[doc_events<br/>document changed]
    A --> C[scheduler_events<br/>clock ticks]
    A --> D[override_doctype_class<br/>swap ERPNext class]
    A --> E[regional_overrides<br/>swap by country]
```

## Meet the characters

| Hook in `hooks.py` | Real-life analogy | Its job |
|---|---|---|
| `doc_events` | Doorbell sensor | "When this document is saved/submitted/cancelled, run that function" |
| `scheduler_events` | Alarm clock / timer switch | "Run this function hourly/daily, no user needed" |
| `override_doctype_class` | Replacement engine part | "Use HRMS's class instead of ERPNext's class for this DocType" |
| `regional_overrides` | Country socket adapter | "In India, use the India version of this function" |
| Small hooks | Labels on the panel | Install steps, extra JavaScript, dashboards, accounting lists |

## Step 1: `hooks.py` is a wiring diagram, not a worker

Open `hrms/hooks.py` and you will mostly see names and strings, not big calculations:

```python
app_name = "hrms"
required_apps = ["frappe/erpnext"]
after_install = "hrms.install.after_install"
before_uninstall = "hrms.uninstall.before_uninstall"
```

**In plain words:** "I am HRMS, I need ERPNext installed first. After install, run `hrms.install.after_install` — the setup from [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md). Before uninstall, clean up."

That is the whole trick. `hooks.py` does not *do* the work. It *points* to functions elsewhere. Frappe reads this file when the site starts and remembers every connection.

Without hooks, HRMS would have to edit ERPNext's own code every time Ravi's claim needed updating. With hooks, ERPNext fires a generic event — "a Journal Entry was just submitted" — and HRMS listens from its own app. ERPNext stays untouched. That separation is why HRMS can sit on top of ERPNext at all.

## Step 2: `doc_events` — "when this happens, run that"

A DocEvent is a moment in a document's life. The most useful moments are:

| Moment | Plain meaning |
|---|---|
| `validate` | Before saving — check or fix values, stop if wrong |
| `after_insert` | Just created for the first time |
| `on_update` | Saved again |
| `on_submit` | Submitted (locked, official) |
| `on_update_after_submit` | Changed after submission |
| `on_cancel` | Cancelled — undo side-effects |
| `on_trash` | About to be deleted |

You already met these without knowing their wiring. Ravi's Employee record, from [Employee Master & Approvers](02_employee_master___approvers_.md), is connected like this:

```python
"Employee": {
    "validate": "hrms.overrides.employee_master.validate_onboarding_process",
    "after_insert": "hrms.overrides.employee_master.update_job_applicant_and_offer",
    "on_update": "hrms.overrides.employee_master.update_approver_role",
},
```

**In plain words:** On validate, re-check Ravi's onboarding gate. After insert, mark his Job Applicant and Offer as Accepted. On update, give his approvers their roles automatically. Three switches, one Employee form.

Other DocEvents you have already seen in action:

| Trigger document | Hook runs | Chapter where you saw the effect |
|---|---|---|
| `Company` on_update | `make_company_fixtures` — runs regional setup | [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md) |
| `User` validate | `update_approver_user_roles` | [Employee Master & Approvers](02_employee_master___approvers_.md) |
| `Task` on_update | `update_task` in onboarding controller | [Recruitment to Employee Lifecycle](01_recruitment_to_employee_lifecycle_.md) |
| `Timesheet` validate | `validate_active_employee` | [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) |
| `Loan` validate | `validate_loan_repay_from_salary` | [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) |

Notice the pattern: the trigger is often an *ERPNext* document (Company, User, Project, Task) that HRMS does not own. The hook lets HRMS react to it without editing ERPNext.

## Step 3: Trace the mystery — Journal Entry updates Ravi's claim

Now back to Priya's question. Finance submitted a Journal Entry. Which switch connects that to Ravi's claim? Search `hooks.py` for `"Journal Entry"`:

```python
"Journal Entry": {
    "on_submit": [
        "...expense_claim.update_payment_for_expense_claim",
        "...full_and_final_statement.update_full_and_final_statement_status",
        "...salary_withholding.update_salary_withholding_payment_status",
    ],
},
```

**In plain words:** "When a Journal Entry is submitted, run these three functions." One switch, three lights: Expense Claim gets recalculated, Full and Final Statement status updates, and Salary Withholding payment status updates. That is why Priya also saw a Salary Withholding change after a Journal Entry in [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md) — same panel, different switch on the same row.

Now decode the first dotted path, piece by piece:

`hrms.hr.doctype.expense_claim.expense_claim.update_payment_for_expense_claim`

- `hrms/hr/doctype/expense_claim/expense_claim.py` — the file
- `update_payment_for_expense_claim` — the function inside it

Simplified, that function is:

```python
def update_payment_for_expense_claim(doc, method=None):
    for d in doc.get("accounts"):
        if d.reference_name:
            claim = frappe.get_doc("Expense Claim", d.reference_name)
            update_reimbursed_amount(claim)
```

**In plain words:** `doc` is the Journal Entry just submitted. Look at each row. If a row references Ravi's claim, open that claim and recalculate how much was reimbursed. Recalculation flips the status to Paid — exactly the effect from [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md).

The same function is also wired to Payment Entry `on_submit`, `on_cancel`, and `on_update_after_submit`, and to Journal Entry `on_cancel`. **In plain words:** whether Finance pays by Payment Entry or Journal Entry, and even if they cancel it, Ravi's claim is recalculated. One function, many switches — no duplicated logic.

**Input:** Journal Entry submitted, row references `EXP-CLAIM-001` for 2,000.  
**Output:** `EXP-CLAIM-001` reimbursed amount rises, status becomes Paid. Priya did nothing.

## Step 4: `scheduler_events` — the alarm-clock hooks

DocEvents need a document. But some jobs must run just because *time passed*: expire old leave, mark absent attendance, close expired job openings. Nobody clicks a button for those.

That is `scheduler_events` — a timer switch:

```python
# scheduler_events - simplified
"hourly_long": ["...process_auto_attendance_for_all_shifts"],
"daily_long": ["...process_expired_allocation", "...allocate_earned_leaves"],
"daily": ["...close_expired_job_openings", "...send_birthday_reminders"],
```

**In plain words:** Every hour in the background queue, process auto-attendance. Every day in the background queue, expire leave allocations and credit earned leaves. Every day, close expired job openings and send birthday reminders.

| Frequency | Meaning | Real example from earlier chapters |
|---|---|---|
| `all` | Very often, throughout the day | `send_interview_reminder` — [Recruitment to Employee Lifecycle](01_recruitment_to_employee_lifecycle_.md) |
| `hourly` | Every hour | Daily work summary emails |
| `hourly_long` | Every hour, heavy/background | Auto-attendance engine — [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md) |
| `daily` | Once a day | Close expired openings, birthday reminders |
| `daily_long` | Once a day, heavy/background | Expire leave, allocate earned leaves — [Leave Ledger System](03_leave_ledger_system_.md) |
| `weekly` / `monthly` | Advance reminders | Work anniversary reminders in advance |

The `_long` versions run in a separate background queue. **In plain words:** marking attendance for 500 employees should not freeze Priya's screen — the timer switch runs it quietly in the background.

**Input:** Clock reaches the scheduled time, no user action.  
**Output:** The function runs; Ravi's expired carry-forward leave gets its `-` ledger entry while everyone sleeps.

## Step 5: `override_doctype_class` — replacement parts

DocEvents *add* behaviour. Overrides *replace* behaviour. ERPNext ships a standard class for Employee, Payment Entry, Timesheet, and Project. HRMS swaps in its own subclass:

```python
override_doctype_class = {
    "Employee": "hrms.overrides.employee_master.EmployeeMaster",
    "Payment Entry": "hrms.overrides.employee_payment_entry.EmployeePaymentEntry",
    "Timesheet": "hrms.overrides.employee_timesheet.EmployeeTimesheet",
    "Project": "hrms.overrides.employee_project.EmployeeProject",
}
```

**In plain words:** "Whenever any code uses Employee, use `EmployeeMaster` instead. Whenever it uses Payment Entry, use `EmployeePaymentEntry`."

A subclass inherits everything from the original, then changes only what it lists. From [Employee Master & Approvers](02_employee_master___approvers_.md):

```python
class EmployeeMaster(Employee):
    def autoname(self):
        # HR Settings decides the naming style
        ...
```

**In plain words:** `EmployeeMaster` *is* an Employee — same fields, same form — but its `autoname` method is HRMS's version: Naming Series, Employee Number, or Full Name from HR Settings.

The Payment Entry override is the one from [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md): ERPNext's Payment Entry normally only pays customers/suppliers. HRMS's version also allows party type **Employee**, so Finance can pay Ravi's claim through a normal Payment Entry.

**Beginner distinction:** DocEvent = doorbell camera added to the existing door. Override = replace the doorbell itself with a smarter model, same wiring. Both avoid editing ERPNext's original file.

## Step 6: `regional_overrides` — swap by country

Some logic is genuinely different per country. HRA exemption and marginal relief in India should not run for a UAE company. Instead of `if country == "India"` scattered everywhere, generic code always calls one address — and India swaps the destination:

```python
regional_overrides = {
    "India": {
        "hrms.hr.utils.calculate_tax_with_marginal_relief":
            "hrms.regional.india.utils.calculate_tax_with_marginal_relief",
    },
}
```

**In plain words:** "Code asks `hrms.hr.utils.calculate_tax_with_marginal_relief`. If the company is in India, quietly send it to the India file instead."

The same swap covers `calculate_annual_eligible_hra_exemption` and `calculate_hra_exemption_for_period` — the minimum-of-three HRA rule from [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md). For a non-India company there is no entry, so the generic function runs. No folder, no swap — the same naming-convention idea as the regional setup in [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md), but for *functions* instead of fields.

**Input:** Company country = India, tax calculation requested.  
**Output:** India's HRA and marginal-relief functions run. Country = UAE: generic functions run.

## Step 7: The small hooks — labels on the panel

The rest of `hooks.py` is smaller switches, each one line of wiring:

```python
doctype_js = {
    "Employee": "public/js/erpnext/employee.js",
    "Company": "public/js/erpnext/company.js",
    "Payment Entry": "public/js/erpnext/payment_entry.js",
}
```

**In plain words:** "When someone opens ERPNext's Employee form, also load HRMS's JavaScript." This is how HRMS adds buttons and behaviour to forms it does not own — the browser-side cousin of `doc_events`.

```python
advance_payment_doctypes = ["Leave Encashment", "Gratuity", "Employee Advance"]
invoice_doctypes = ["Expense Claim"]
audit_trail_doctypes = ["Expense Claim", "Payroll Entry", "Salary Slip"]
```

**In plain words:** These lists tell ERPNext "treat these HR documents like advance payments / invoices / audited documents." ERPNext reads the list; HRMS writes no extra code for it.

Other small hooks worth recognising: `calendars = ["Leave Application"]`, `website_generators = ["Job Opening"]` (each opening gets a web page, from [Recruitment to Employee Lifecycle](01_recruitment_to_employee_lifecycle_.md)), `jinja` methods like `get_country`, `override_doctype_dashboards` (extra charts on Employee/Project/Timesheet), and lifecycle hooks `after_install`, `after_migrate`, `before_uninstall` from [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md).

## Step 8: The detective method — trace any side-effect

Whenever something changes "by itself", do this:

1. **Name the trigger.** What was just saved, submitted, cancelled, or what time passed?
2. **Find the trigger in `hooks.py`.** Search for that DocType name, or the frequency in `scheduler_events`.
3. **Follow the dotted path.** Convert dots to folders, last part is the function.
4. **Read that function.** Follow its calls one level deeper.

Try it on a holiday edit. Priya adds a holiday in [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md), and attendance counts change immediately. Why?

```python
"Holiday List": {
    "on_update": "hrms.utils.holiday_list.invalidate_cache",
    "on_trash": "hrms.utils.holiday_list.invalidate_cache",
},
```

**In plain words:** On update or delete, clear the remembered holiday list (the *cache*). Next calculation reloads fresh holidays instead of yesterday's memory.

Same method explains `Project` validate and `Task` on_update both pointing into `employee_boarding_controller` — the onboarding wiring from [Recruitment to Employee Lifecycle](01_recruitment_to_employee_lifecycle_.md). You never need to guess; the panel is always the map.

## Under the hood: Ravi's payment, step by step

1. Finance submits the Journal Entry paying Ravi 2,000.
2. Frappe fires the `on_submit` event for Journal Entry.
3. Frappe looks up `doc_events["Journal Entry"]["on_submit"]` in `hooks.py`.
4. It calls each dotted path in order, passing the Journal Entry as `doc`.
5. `update_payment_for_expense_claim` finds Ravi's claim in the rows and recalculates it.
6. Ravi's claim status flips to Paid — no human opened the claim.

```mermaid
sequenceDiagram
    participant F as Finance
    participant JE as Journal Entry
    participant U as update_payment_function
    participant EC as Expense Claim
    F->>JE: Submit payment 2000 for Ravi
    JE->>U: hooks.py fires on_submit, calls this function
    U->>EC: Recalculate reimbursed amount
    EC-->>F: Status becomes Paid
```

That is the entire mechanism. `hooks.py` is read once, events are matched by name, and plain Python functions run. There is no magic — just a well-labelled panel you can now read yourself.

## Recap

- **`hrms/hooks.py` is the wiring diagram.** It does little work itself; it points to functions elsewhere via dotted paths, keeping ERPNext untouched.
- **`doc_events`** run code when a document is validated, inserted, updated, submitted, cancelled, or trashed — e.g. Journal Entry `on_submit` updating Expense Claims, Salary Withholding, and Full and Final Statement in one list.
- **`scheduler_events`** run code by the clock — `hourly_long` auto-attendance, `daily_long` leave expiry and earned-leave allocation, `daily` closing expired job openings.
- **`override_doctype_class`** replaces ERPNext classes — `EmployeeMaster`, `EmployeePaymentEntry`, `EmployeeTimesheet`, `EmployeeProject` — inheriting everything and changing only HRMS behaviour.
- **`regional_overrides`** swap functions by country — India gets its HRA and marginal-relief implementations, other countries keep the generic ones.
- **Small hooks** add JavaScript to ERPNext forms, lifecycle steps, dashboards, calendars, and accounting lists.
- **To trace any mystery:** find the trigger, search `hooks.py`, follow the dotted path, read the function.

## Congratulations — you finished the tour

You followed Ravi from applicant to employee, through leave ledgers, shifts, salary slips, expense claims, payroll accounting, appraisals, and setup — and now you hold the wiring diagram that connects it all.

From now on, whenever HRMS surprises you with a helpful side-effect, you know exactly where to look first: open `hrms/hooks.py`, find the switch, and follow the wire.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)