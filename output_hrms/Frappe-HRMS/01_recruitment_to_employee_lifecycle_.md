# Chapter 1: Recruitment to Employee Lifecycle

Welcome! If you are new to Frappe HRMS, start here. This chapter follows one person from *“I want a job”* to *“I am now an employee”* — and later, to *“I am leaving the company”*.

Think of hiring like a **funnel on a conveyor belt**:

```mermaid
flowchart LR
    A[Staffing Plan] --> B[Job Opening]
    B --> C[Job Applicant]
    C --> D[Interview]
    D --> E[Job Offer]
    E --> F[Onboarding Project]
    F --> G[Employee]
```

Many people enter at the top. Only the right person reaches the bottom. Every stage leaves a record, so HR never has to guess: “Where did we stop with this candidate?”

## Our central story: Priya hires Ravi

Priya is HR at a software company. She needs one **Software Engineer**.

Ravi sees the job, applies, attends two interviews, gets an offer, completes joining formalities, and finally becomes an Employee.

We will follow Priya and Ravi through every step.

> **Beginner word:** A **DocType** is like a form/table in Frappe — for example, *Job Opening*, *Job Applicant*, *Interview*. Each submitted form is one record.

## The key characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Staffing Plan** | Approved seats in a bus | Says how many people we may hire |
| **Job Requisition** | A manager’s request slip | “Please hire for my team” |
| **Job Opening** | A “Help Wanted” poster | Advertises the vacancy, often on the website |
| **Job Applicant** | Ravi’s application form | Stores Ravi’s details and status |
| **Interview** | An exam with judges | Schedules rounds, collects feedback and ratings |
| **Job Offer** | Offer letter | Salary, designation, joining date |
| **Employee Onboarding** | Moving-house checklist | Creates a Project with tasks for HR/IT |
| **Employee** | Ravi’s official ID record | Created only after mandatory tasks are done |

## Step 1: From Staffing Plan to Job Opening

First, Priya checks the **Staffing Plan**. It might say: “Software Engineer, Pune — 3 vacancies this year.”

A **Job Requisition** from the manager can also start this process. Priya then creates a **Job Opening**. In `hrms/hr/doctype/job_opening/job_opening.py`, saving it prepares its website route and dates:

```python
def validate(self):
    if not self.route:
        self.route = f"jobs/{frappe.scrub(self.company)}/{frappe.scrub(self.job_title)}"
    self.update_closing_date()
    self.validate_dates()
    self.validate_current_vacancies()
```

**In plain words:** Give the opening a web address like `jobs/acme/software-engineer`, check the dates make sense, and check we still have vacancies.

The vacancy check is the guardrail. Simplified:

```python
# job_opening.py - simplified
if self.staffing_plan and self.planned_vacancies:
    counts = get_designation_counts(self.designation, self.company, self.name)
    current = counts["employee_count"] + counts["job_openings"]
    if number_of_positions <= current:
        frappe.throw(_("Vacancies fulfilled as per Staffing Plan"))
```

**In plain words:** If 3 people already work in that role and 2 more openings are open, Priya cannot open a 6th position. The bus is full.

**Input:** Designation = Software Engineer, Company, Department, Posted On, Closes On.  
**Output:** A published Job Opening page that candidates can see.

When the opening is closed, the linked Job Requisition is marked **Filled**. Expired openings are also closed automatically by `close_expired_job_openings()`.

## Step 2: Ravi applies — Job Applicant

Ravi applies. Frappe creates a **Job Applicant** record. Its name is usually Ravi’s email address, so duplicates are easy to spot.

But what if Ravi applies after Priya closes the job? The system stops him:

```python
def before_insert(self):
    if self.job_title:
        status = frappe.db.get_value("Job Opening", self.job_title, "status")
        if status == "Closed":
            frappe.throw(_("Cannot create applicant against closed opening"))
```

**In plain words:** “Sorry, this poster has expired. You cannot apply now.”

Ravi’s status starts as **Open**. Later it may become *Replied, Hold, Accepted,* or *Rejected*.

## Step 3: Interviews, feedback, and ratings

Now Ravi must prove himself. Priya uses an **Interview Round** template — for example, *Technical Round 1* or *HR Round*. It already knows which interviewers belong.

From the Job Applicant, Frappe can create the Interview for us:

```python
interview = frappe.new_doc("Interview")
interview.interview_round = interview_round
interview.job_applicant = doc.name
interview.designation = doc.designation
interview.resume_link = doc.resume_link
```

**In plain words:** Copy Ravi’s name, role, and resume into a new interview form, and add the interviewers from the round template.

After the interview, each interviewer submits **Interview Feedback**: skill-wise ratings (like Communication = 4/5), comments, and a result. Frappe averages the ratings and shows them as stars.

Only a finished interview can be submitted:

```python
def on_submit(self):
    if self.status not in ["Cleared", "Rejected"]:
        frappe.throw(_("Only Cleared or Rejected can be submitted"))
    self.show_job_applicant_update_dialog()
```

**In plain words:** If Ravi is *Cleared*, Priya gets a helpful popup: “Mark Ravi as Accepted?” If *Rejected*, “Mark Ravi as Rejected?” One click updates his application. No manual copy-paste.

Also, Ravi cannot appear twice in the same round. The system prevents duplicate interviews for the same applicant and round.

## Step 4: Job Offer

Ravi cleared the rounds. Priya creates a **Job Offer** — designation, salary, offer date, and joining details.

The system again checks vacancies using the Staffing Plan. It also prevents two offers for the same applicant.

When the offer status changes, the applicant follows automatically:

```python
def on_change(self):
    update_job_applicant(self.status, self.job_applicant)

def update_job_applicant(status, job_applicant):
    if status in ("Accepted", "Rejected"):
        frappe.set_value("Job Applicant", job_applicant, "status", status)
```

**In plain words:** Ravi accepts the offer → his Job Applicant status automatically becomes **Accepted**. If he declines, it becomes **Rejected**.

This chain is the heart of the funnel: Interview result updates Applicant, Offer result updates Applicant.

## Step 5: Employee Onboarding — the Project gate

Ravi accepted, but he is **not an employee yet**. First, HR and IT must prepare:

- Create his email account
- Give him a laptop
- Arrange his desk and access cards
- Add him to payroll and groups

This checklist lives in **Employee Onboarding**. Under the hood, it uses a shared parent class called `EmployeeBoardingController` in `hrms/controllers/employee_boarding_controller.py`.

When Priya submits the Onboarding form, the system creates a **Project** and one **Task** per activity:

```python
def on_submit(self):  # EmployeeBoardingController
    project = frappe.get_doc({
        "doctype": "Project",
        "project_name": _(self.doctype) + " : " + self.job_applicant,
        "company": self.company,
    }).insert(ignore_permissions=True, ignore_mandatory=True)
    self.db_set("project", project.name)
    self.create_task_and_notify_user()
```

**In plain words:** Submitting Onboarding is like pressing “Start moving-house checklist.” A project appears, tasks are assigned to the right user or role, and people get notified. Task dates even skip holidays.

Now the important gate in `employee_onboarding.py`:

```python
def validate_employee_creation(self):
    if self.docstatus != 1:
        frappe.throw(_("Submit this to create the Employee record"))
    for activity in self.activities:
        if activity.required_for_employee_creation:
            task_status = frappe.db.get_value("Task", activity.task, "status")
            if task_status not in ["Completed", "Cancelled"]:
                frappe.throw(_("Mandatory tasks not completed yet"))
```

**In plain words:** Ravi’s Employee record cannot be created until the Onboarding form is submitted **and** every task marked “required for employee creation” is Completed or Cancelled.

Think of a school gate: you cannot enter the classroom until your documents and uniform check are done.

## Step 6: Ravi becomes an Employee

IT gave the laptop. HR created the email. Now Priya clicks **Create Employee**.

Frappe copies Ravi’s details automatically:

```python
# job_applicant.py -> make_employee()
target.employee_name = source.applicant_name
target.personal_email = source.email_id
target.cell_number = source.phone_number
target.salary_currency = source.currency
```

**In plain words:** Name, email, phone, and currency travel from Applicant → Employee. Priya only fills the missing joining details.

Creating the Employee completes the funnel: the applicant and offer are accepted, and Ravi now has an official Employee record. We will explore that record deeply in [Employee Master & Approvers](02_employee_master___approvers_.md).

## The other side of the belt: leaving, moving, and final settlement

The same boarding controller is reused for the exit journey. **Employee Separation** also creates a Project with tasks — return laptop, close accounts, handover documents. The same pattern supports Transfer and Promotion activities: a template becomes tasks, tasks get owners, and progress updates the parent record.

On exit, finance prepares a **Full and Final Statement (FnF)** in `hrms/hr/doctype/full_and_final_statement/full_and_final_statement.py`. Think of it as the final hostel bill when you leave:

| Type | Meaning | Examples |
|---|---|---|
| **Payables** | Company owes the employee | Gratuity, [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md), Leave Encashment, withheld salary from [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) |
| **Receivables** | Employee owes the company | Employee Advance, Loan, asset recovery cost |

```python
def validate(self):
    self.validate_relieving_date()
    self.get_assets_statements()
    self.set_totals()

def set_totals(self):
    self.total_payable_amount = sum(flt(r.amount) for r in self.payables)
    self.total_receivable_amount = sum(flt(r.amount) for r in self.receivables)
```

**In plain words:** First confirm the relieving date. Then list assets still with the employee — Ravi must return his laptop or pay its recovery cost. Finally, total both sides.

FnF cannot be submitted until every payable and receivable is settled. On submission, loan accrual is processed, and a Journal Entry can be created for the net payment — the accounting side covered in [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md).

## Under the hood: what happens step by step?

1. Priya saves a Job Opening → `validate()` checks dates and Staffing Plan vacancies.
2. Ravi applies → `before_insert()` blocks applications to closed openings.
3. Interview is submitted as Cleared → dialog offers to update the Applicant.
4. Job Offer is Accepted → `on_change()` updates the Applicant to Accepted.
5. Onboarding is submitted → a Project and Tasks are created and assigned.
6. Mandatory tasks finish → `validate_employee_creation()` allows Employee creation.

Here is the onboarding gate as a conversation:

```mermaid
sequenceDiagram
    participant HR as HR User
    participant S as System
    participant T as Task Team
    HR->>S: Submit Onboarding
    S->>T: Create Project + Tasks
    T->>S: Complete laptop task
    S-->>HR: Employee can be created
```

## Recap

- **Staffing Plan / Job Requisition** approve the need.
- **Job Opening** advertises it.
- **Job Applicant** tracks each candidate.
- **Interview** rounds collect feedback and star ratings.
- **Job Offer** records acceptance and updates the applicant.
- **Employee Onboarding** creates a Project of HR/IT tasks and blocks Employee creation until mandatory tasks are done.
- The same boarding idea handles **Separation**, and **Full and Final Statement** settles money and assets on exit.

100 people may apply. 10 reach interviews. 1 accepts the offer. 1 becomes an Employee. That is the funnel — clear, trackable, and fair.

Next, we zoom into the final record created at the end of this journey in [Employee Master & Approvers](02_employee_master___approvers_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)