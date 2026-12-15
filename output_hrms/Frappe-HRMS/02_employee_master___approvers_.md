# Chapter 2: Employee Master & Approvers

Welcome back! In [Recruitment to Employee Lifecycle](01_recruitment_to_employee_lifecycle_.md), Ravi cleared interviews, accepted the offer, and finished his onboarding tasks. Now Priya must create his official record.

Think of that record as Ravi's **company ID card**. Everything else in HRMS will point to this one card.

## Our central story: Ravi's first day

Priya creates Ravi's Employee record. Next week, Ravi wants 2 days of leave. He opens a Leave Application and sees a field: **Leave Approver**.

Who should approve? His team lead Priya? His manager Alex? The system must answer automatically, without Priya checking every form manually.

That is the problem this chapter solves: **one central Employee record that knows who Ravi is, where he works, and who approves his requests.**

> **Beginner word:** A **DocType** is a form/table, like *Employee* or *Leave Application*. One saved form is one record.

## Employee is the spine of HRMS

Almost every HR transaction starts with an Employee link:

```mermaid
flowchart LR
    E[Employee: Ravi] --> L[Leave Application]
    E --> X[Expense Claim]
    E --> H[Shift / Attendance]
    E --> P[Salary Slip]
```

If Ravi's Employee record is wrong, leave, salary, attendance, and expenses will all be wrong. That is why Employee is called the **spine**.

| Linked DocType | Chapter where you will meet it |
|---|---|
| Leave Application, Attendance | [Leave Ledger System](03_leave_ledger_system_.md) |
| Shift Assignment, Employee Checkin | [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md) |
| Salary Slip | [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) |
| Expense Claim, Employee Advance | [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md) |

## ERPNext gives the basic card, HRMS adds stickers

ERPNext already has an *Employee* DocType. HRMS does not rebuild it. In `hrms/setup.py`, it adds **Custom Fields** — extra stickers on the same card. You will see this mechanism again in [Setup, Custom Fields, Regionalisation & Patches](09_setup__custom_fields__regionalisation___patches_.md).

The main HRMS stickers on Employee are:

| Field | Plain meaning |
|---|---|
| `employment_type` | Full-time, Contract, Intern, Probation... |
| `default_shift` | Ravi's usual shift, e.g. Morning 9-5 |
| `payroll_cost_center` | Which cost center his salary is booked to |
| `health_insurance_provider` + number | Who insures Ravi |
| `leave_approver`, `expense_approver`, `shift_request_approver` | His personal approvers |

Simplified, they are just links to other masters:

```python
# hrms/setup.py - simplified
{"fieldname": "employment_type", "options": "Employment Type"}
{"fieldname": "default_shift", "options": "Shift Type"}
{"fieldname": "payroll_cost_center", "options": "Cost Center"}
```

**In plain words:** "Employment Type" and "Shift Type" already exist as lists. Employee just picks one from the list, like choosing a city from a dropdown.

Two stickers are smarter:

```python
{
    "fieldname": "payroll_cost_center",
    "fetch_from": "department.payroll_cost_center",
    "fetch_if_empty": 1,
}
```

**In plain words:** If Ravi's Department already has a payroll cost center, copy it to Ravi automatically. Priya can still change it for one person.

```python
{
    "fieldname": "health_insurance_no",
    "depends_on": "eval:doc.health_insurance_provider",
}
```

**In plain words:** Show the insurance number box *only after* a provider is selected. No provider, no number needed.

Priya also fills the basic ERPNext fields: name, email, department, designation, joining date, salary currency. The HRMS stickers sit beside them.

## Naming Ravi: `EmployeeMaster`

How does Ravi get his Employee ID — `EMP-001`, his employee number, or his full name?

In `hrms/overrides/employee_master.py`, HRMS **overrides** ERPNext's Employee class. An override means: "Use the original, but change this one behaviour."

> **Beginner word:** An **override** is a replacement part. We will study the full mechanism in [Hooks, DocEvents & Overrides](10_hooks__docevents___overrides_.md).

```python
class EmployeeMaster(Employee):
    def autoname(self):
        method = frappe.db.get_value("HR Settings", None, "emp_created_by")
        if method == "Naming Series":
            set_name_by_naming_series(self)
        elif method == "Employee Number":
            self.name = self.employee_number
        elif method == "Full Name":
            self.name = self.employee_name
```

**In plain words:** Look at HR Settings. If the company chose "Naming Series", generate `EMP-001`. If they chose "Employee Number", use the number Priya typed. If "Full Name", use "Ravi Sharma" as the ID.

**Input:** HR Settings + Ravi's details. **Output:** Ravi's unique Employee name, used everywhere else.

A small helper in the same file calculates retirement date from date of birth:

```python
retirement_age = cint(frappe.db.get_single_value("HR Settings", "retirement_age") or 60)
return add_years(getdate(date_of_birth), retirement_age)
```

**In plain words:** Retirement age is 60 unless HR Settings says otherwise. Add that many years to the birthday.

## Closing the loop from Chapter 1

Creating the Employee also finishes the hiring funnel.

First, it re-checks onboarding:

```python
def validate_onboarding_process(doc, method=None):
    if not doc.job_applicant:
        return
    onboarding = frappe.get_all("Employee Onboarding",
        filters={"job_applicant": doc.job_applicant, "docstatus": 1})
    if onboarding:
        frappe.get_doc("Employee Onboarding", onboarding[0].name).validate_employee_creation()
```

**In plain words:** If Ravi came from a Job Applicant, find his submitted Onboarding and run the same gate from Chapter 1: mandatory tasks must be done.

Second, it updates the old records automatically:

```python
def update_job_applicant_and_offer(doc, method=None):
    if not doc.job_applicant:
        return
    frappe.db.set_value("Job Applicant", doc.job_applicant, "status", "Accepted")
    # ... also mark linked Job Offer as Accepted
```

**In plain words:** Once Ravi is an Employee, his Applicant and Offer can no longer be "pending". They become **Accepted**. No one has to remember to update them.

## The three personal approvers

On Ravi's card, Priya can set three people:

| Field on Employee | Used for |
|---|---|
| `leave_approver` | [Leave Ledger System](03_leave_ledger_system_.md) |
| `expense_approver` | [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md) |
| `shift_request_approver` | [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md) |

Example: Ravi's leave approver is Alex (his skip-level manager), but his expense approver is Priya. Different requests, different approvers — all stored in one place.

But what if Priya leaves these blank? The system does not break. It falls back to the Department.

## Department Approvers: the backup team

HRMS also adds three lists to the **Department** form. Each list is a **child table** — small rows inside the Department form, like names on a class list.

```python
# Department gets 3 lists (child tables)
{"fieldname": "leave_approvers", "options": "Department Approver"}
{"fieldname": "expense_approvers", "options": "Department Approver"}
{"fieldname": "shift_request_approver", "options": "Department Approver"}
```

**In plain words:** Engineering department can list: "Leave approvers = [Priya, Sam]". Each row is just a User.

Departments form a tree, like folders inside folders:

`Company > Engineering > Backend Team`

Ravi is in Backend Team. If Backend has no approver, check Engineering. If Engineering has none, check Company. This parent walk uses two numbers, `lft` and `rgt`, which mark the start and end of each folder — like opening and closing brackets.

```mermaid
flowchart TD
    A[Ravi applies] --> B{Own approver set?}
    B -- Yes --> C[Use own approver]
    B -- No --> D{Department approver set?}
    D -- Yes --> E[Use department approver]
    D -- No --> F{Parent department?}
    F -- Yes --> D
    F -- No --> G[Show error message]
```

## Under the hood: who approves Ravi's leave?

Step by step, without code:

1. Ravi submits a Leave Application.
2. The system asks: "Does Ravi's Employee record have a `leave_approver`?"
3. If yes, offer that person first.
4. If no, find Ravi's department and walk up to parent departments.
5. Collect approvers from those departments for this request type.
6. If nobody is found anywhere, show a clear error with links to fix Employee or Department.

```mermaid
sequenceDiagram
    participant R as Ravi
    participant S as System
    participant A as Approver Lookup
    R->>S: Apply for leave
    S->>A: Who approves Ravi?
    A-->>S: Employee? No. Department? Priya
    S-->>R: Sent to Priya
```

Now the same idea in code, from `hrms/hr/doctype/department_approver/department_approver.py`. The function `get_approvers()` is called when Ravi opens the approver dropdown.

**Step 1 — Employee first:**

```python
# Step 1: employee's own approver wins
if doctype == "Leave Application" and employee.leave_approver:
    approvers.append(employee.leave_approver)
if doctype == "Expense Claim" and employee.expense_approver:
    approvers.append(employee.expense_approver)
```

**In plain words:** For leave, check `leave_approver`. For expense, check `expense_approver`. Same pattern, different field. Shift works the same way.

**Step 2 — Walk up the department tree:**

```python
# Step 2: walk up the department tree
details = frappe.db.get_value("Department", dept, ["lft", "rgt"], as_dict=True)
department_list = frappe.db.sql(
    "select name from tabDepartment where lft <= %s and rgt >= %s order by lft desc",
    (details.lft, details.rgt), as_list=True)
```

**In plain words:** Find every department that contains Ravi's department, starting from the closest one. Backend first, then Engineering, then Company.

**Step 3 — Collect department approvers:**

```python
# Step 3: collect approvers from each department
for d in department_list:
    approvers += frappe.db.sql(
        "select user.name from tabUser user, tabDepartment Approver a "
        "where a.parent=%s and a.parentfield=%s and a.approver=user.name",
        (d, parentfield), as_list=True)
```

**In plain words:** `parentfield` is chosen by request type: Leave Application uses `leave_approvers`, Expense Claim uses `expense_approvers`, Shift Request uses `shift_request_approver`. Collect matching users from each department.

**Example input/output:** Ravi, department = Backend, own `leave_approver` blank, Backend `leave_approvers` = [Priya]. **Output:** The dropdown shows Priya. If Ravi later gets `leave_approver` = Alex, Alex is added first.

**Step 4 — Helpful error if nobody exists:**

```python
if len(approvers) == 0:
    frappe.throw(_("Please set {0} for the Employee: {1}").format(field_name, employee_name))
```

**In plain words:** Instead of a confusing blank dropdown, the system says exactly what to fix and links to Ravi's Employee form.

## Auto-giving the approver role

Being named an approver is not enough — that user also needs permission to approve. `EmployeeMaster` handles this:

```python
def update_approver_role(doc, method=None):
    if doc.leave_approver:
        frappe.get_doc("User", doc.leave_approver).add_roles("Leave Approver")
    if doc.expense_approver:
        frappe.get_doc("User", doc.expense_approver).add_roles("Expense Approver")
```

**In plain words:** When Priya sets Alex as Ravi's leave approver, Alex automatically gets the **Leave Approver** role. No separate manual step.

## Recap

- **Employee is the spine:** Leave, Expense, Shift, Attendance, and Salary all link to it.
- ERPNext provides the basic Employee card; HRMS adds stickers in `hrms/setup.py` — `employment_type`, `default_shift`, `payroll_cost_center`, health insurance, and three approvers.
- **`EmployeeMaster`** overrides naming, re-checks onboarding, marks Applicant/Offer as Accepted, and auto-gives approver roles.
- **Approvers fall back:** Employee's own approver first, then Department approvers, then parent departments. The same `get_approvers()` pattern is reused for Leave, Expense, and Shift.

Ravi now has his ID card, and the system knows exactly who should approve his first leave request. But how many leave days does Ravi actually have? That is the next question, in [Leave Ledger System](03_leave_ledger_system_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)