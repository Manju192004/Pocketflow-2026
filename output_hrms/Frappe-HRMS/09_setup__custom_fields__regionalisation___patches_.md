# Chapter 9: Setup, Custom Fields, Regionalisation & Patches

Welcome back! In [Appraisal, KRAs & Goals](08_appraisal__kras___goals_.md), Ravi's report card was complete — goals, self-rating, feedback, and final score all explained.

But a curious question remains:

> Who created Ravi's Employee form in the first place? Why does it have `leave_approver` and `default_shift`? Why does an Indian company suddenly get PAN and HRA fields, while a UAE company gets different gratuity rules? And when HRMS upgrades, how does old data survive?

That foundation is this chapter.

Think of installing HRMS like **building a house**:

- **Setup / Install** = laying the foundation and wiring
- **Custom Fields** = extra stickers and switches added to ERPNext rooms
- **Fixtures** = furniture provided with the flat
- **Regionalisation** = local building codes — India and UAE build differently
- **Patches** = safe renovation work when you remodel an old house

> **Beginner words:** A **Custom Field** is an extra field added to an existing form without editing ERPNext's original code. A **fixture** is a ready-made record created during install. A **patch** is a one-time migration script that fixes old data after an upgrade.

## Our central story: Priya sets up Acme India

Priya is setting up a brand-new site for Acme.

1. She installs the HRMS app on top of ERPNext.
2. She creates a new Company: **Acme India**, country = India.
3. She opens the Employee form for Ravi and expects to see PAN, IFSC, approvers, and default shift — even though plain ERPNext never had them.
4. Ravi logs in himself and applies for leave. He should *not* get full HR Manager powers.
5. Six months later, HRMS releases an upgrade. Priya's old Salary Slips and Leave records must not break.

By the end of this chapter, every one of those expectations will make sense.

```mermaid
flowchart LR
    A[Install HRMS] --> B[Add Custom Fields<br/>to ERPNext masters]
    B --> C[Create Fixtures<br/>leave types, templates]
    C --> D[Create Company<br/>country = India]
    D --> E[Regional Setup<br/>PAN, HRA, gratuity]
    E --> F[Ravi works normally]
    F --> G[Upgrade<br/>Patches migrate old data]
```

## Meet the characters

| File / Thing | Real-life analogy | Its job |
|---|---|---|
| `hrms/install.py` | Foundation-laying button | Calls setup after install |
| `hrms/setup.py` | The main wiring diagram | Custom fields, fixtures, notifications, defaults, role profiles, ESS user type |
| `get_custom_fields()` | List of stickers | Fields for Company, Department, Designation, Employee, Project, Task, Timesheet |
| `hrms/regional/india/setup.py` | India building code | PAN/IFSC, HRA exemption, marginal relief, Indian gratuity rule |
| `hrms/overrides/company.py` | Trigger on Company creation | Runs regional setup when country changes |
| `patches/` | Renovation crew | One-time scripts that move/rename old data safely |

## Step 1: Install — pressing the foundation button

When Priya installs HRMS, Frappe calls `hrms/install.py`:

```python
# hrms/install.py - simplified
def after_install():
    setup()  # setup = hrms.setup.after_install
```

**In plain words:** "Install finished? Now run HRMS's own setup." If anything fails, install stops with a bug-report link instead of leaving a half-built house.

That setup does everything in one list, in `hrms/setup.py`:

```python
def after_install():
    create_custom_fields(get_custom_fields(), ignore_validate=True)
    make_fixtures()
    setup_notifications()
    update_hr_defaults()
    add_non_standard_user_types()
    create_default_role_profiles()
    run_post_install_patches()
```

**In plain words:** Add stickers, deliver furniture, set default switches, create keys for employees, create an HR key bundle, then run any old-data migration needed for sites coming from ERPNext's old HR module.

**Input:** A fresh ERPNext site with Company, Employee, Department already existing.
**Output:** The same site, now HR-ready. Priya did not click through 50 forms by hand.

## Step 2: Custom Fields — stickers on ERPNext masters

ERPNext already owns masters like *Company*, *Department*, and *Employee*. HRMS does not rebuild them. It adds **Custom Fields** — extra fields stored separately and shown inside those forms.

You already met the Employee stickers in [Employee Master & Approvers](02_employee_master___approvers_.md). Now you see where they came from:

```python
# hrms/setup.py - Employee stickers, simplified
{"fieldname": "employment_type", "fieldtype": "Link",
 "options": "Employment Type", "insert_after": "department"}
{"fieldname": "default_shift", "fieldtype": "Link",
 "options": "Shift Type", "insert_after": "holiday_list"}
```

**In plain words:** `insert_after` means "put this box right after that existing box on the form." `options` means "pick from this list."

Two smarter stickers you already know:

```python
{
    "fieldname": "payroll_cost_center",
    "fetch_from": "department.payroll_cost_center",
    "fetch_if_empty": 1,
}
```

**In plain words:** If Ravi's Department has a payroll cost center, copy it automatically. This is the same fallback used later in [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md).

And on Company, HRMS adds a whole new tab:

```python
{"fieldname": "hr_and_payroll_tab", "fieldtype": "Tab Break",
 "label": "HR & Payroll", "insert_after": "credit_limit"}
{"fieldname": "default_payroll_payable_account",
 "fieldtype": "Link", "options": "Account"}
```

**In plain words:** Company gets an "HR & Payroll" tab holding defaults like Default Payroll Payable Account, Default Employee Advance Account, and Default Expense Claim Payable Account — the accounts used in [Expense Claim & Employee Advance](06_expense_claim___employee_advance_.md) and payroll accounting.

Department and Designation get stickers too:

```python
{"fieldname": "leave_approvers", "fieldtype": "Table",
 "options": "Department Approver"}
{"fieldname": "payroll_cost_center", "fieldtype": "Link",
 "options": "Cost Center"}
```

**In plain words:** Department gets approver lists and its own payroll cost center. Designation gets `appraisal_template` — the link that made Ravi's report card possible in [Appraisal, KRAs & Goals](08_appraisal__kras___goals_.md) — plus a Skills table.

Project and Task get a read-only `total_expense_claim`, Timesheet gets `salary_slip`, and Terms and Conditions gets an `hr` checkbox. Same pattern everywhere: ERPNext master + HR sticker.

## Step 3: Fixtures, notifications, defaults, and keys

Stickers alone are empty boxes. Priya also needs ready-made values inside them.

### Fixtures — furniture provided with the flat

`make_fixtures()` creates starter records:

```python
# make_fixtures() - simplified
{"doctype": "Leave Type", "name": "Casual Leave",
 "is_carry_forward": 1, "allow_encashment": 1}
{"doctype": "Leave Type", "name": "Sick Leave"}
{"doctype": "Employment Type", "employee_type_name": "Full-time"}
```

**In plain words:** Casual Leave, Compensatory Off, Sick Leave, Privilege Leave, and Leave Without Pay already exist — the same leave types discussed in [Leave Ledger System](03_leave_ledger_system_.md). Also created: Expense Claim Types (Calls, Food, Medical, Others, Travel), Employment Types (Full-time, Part-time, Probation, Contract, Intern...), Job Applicant Sources, Offer Terms, and Vehicle Service Items.

### Notifications — pre-written letters

`setup_notifications()` reads HTML template files from the Doctypes and creates Email Templates: Leave Approval Notification, Leave Status Notification, Interview Reminder, Interview Feedback Reminder, and Exit Questionnaire Notification.

### Defaults — switches already turned on

`update_hr_defaults()` writes into HR Settings:

```python
hr_settings.emp_created_by = "Naming Series"
hr_settings.leave_approval_notification_template = "Leave Approval Notification"
hr_settings.send_interview_reminder = 1
hr_settings.remind_before = "00:15:00"
```

**In plain words:** New employees get `EMP-001` style names by default, leave emails use the templates just created, and interview reminders go out 15 minutes before. `set_single_defaults()` also applies DocField defaults to HR Settings and Payroll Settings.

### Role Profile — a bundle of keys

```python
DEFAULT_ROLE_PROFILES = {
    "HR": ["HR User", "HR Manager",
           "Leave Approver", "Expense Approver"],
}
```

**In plain words:** Instead of ticking four roles on every HR user, Priya assigns one profile called "HR" and gets all four.

### Employee Self Service — Ravi's limited key

Ravi should log in and apply for leave himself, but he must not approve his own salary. HRMS creates a special **User Type** for this:

```python
"Employee Self Service": {
    "role": "Employee Self Service",
    "apply_user_permission_on": "Employee",
    "user_id_field": "user_id",
}
```

**In plain words:** `apply_user_permission_on = Employee` means "Ravi only sees records where Employee = Ravi." His permissions include read/write/create on Leave Application, Expense Claim, Employee Advance, Attendance Request, and his own Employee record — but only *read* on Salary Slip and Holiday List.

That is why Ravi can do everything in earlier chapters himself, safely.

> **Note:** Loan fields on Salary Slip are conditional. If the separate Lending app is installed later, `after_app_install()` in `setup.py` adds those stickers and ESS permissions then — and removes them cleanly on uninstall. Same idea as regionalisation: only add what the site actually uses.

## Step 4: Regionalisation — local building codes

A house in India needs different wiring than a house in the UAE. Payroll law is the same story.

When Priya creates Acme India, a hook in `hrms/overrides/company.py` fires:

```python
def make_company_fixtures(doc, method=None):
    if not frappe.flags.country_change:
        return
    run_regional_setup(doc.country)
    make_salary_components(doc.country)
```

**In plain words:** "Country just changed? Run that country's setup, then create its salary components." No country change, no re-running.

The country folder is found by naming convention:

```python
module_name = f"hrms.regional.{frappe.scrub(country)}.setup.setup"
frappe.get_attr(module_name)()
# ImportError -> pass (no regional folder = no-op)
```

**In plain words:** India → `hrms.regional.india.setup.setup`. UAE → `hrms.regional.uae.setup.setup`. If a country has no folder, nothing happens — no error. That is the whole regionalisation mechanism: one folder per country, same function name.

### India building code

`hrms/regional/india/setup.py` does three jobs:

```python
def setup():
    make_custom_fields()
    add_custom_roles_for_reports()
    create_gratuity_rule_for_india()
```

**In plain words:** Add India-only stickers, allow HR roles to see India tax reports, and create the Indian gratuity rule.

The stickers are India-only versions of the same pattern from Step 2:

```python
{"fieldname": "pan_number", "label": "PAN Number",
 "insert_after": "payroll_cost_center"}
{"fieldname": "ifsc_code", "label": "IFSC Code",
 "depends_on": 'eval:doc.salary_mode == "Bank"'}
```

**In plain words:** Ravi's Employee form now also shows PAN Number always, and IFSC/MICR only when salary mode is Bank. Also added: Provident Fund Account on Employee, and `component_type` on Salary Component (Provident Fund, Additional PF, PF Loan, Professional Tax — only for Deduction components).

On Company, India adds HRA settings:

```python
{"fieldname": "basic_component", "fieldtype": "Link",
 "options": "Salary Component"}
{"fieldname": "hra_component", "fieldtype": "Link",
 "options": "Salary Component"}
```

**In plain words:** Priya must tell the system which component is "Basic" and which is "HRA". Without that, the HRA exemption calculation from [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md) cannot run. The same file adds HRA fields to Employee Tax Exemption Declaration and Proof Submission — monthly rent, metro city yes/no, eligible exemption — all shown only after rent is entered (`depends_on`).

One more India-only field, on Income Tax Slab:

```python
{"fieldname": "marginal_relief_limit",
 "label": "Marginal Relief Threshold Limit",
 "depends_on": "eval:doc.tax_relief_limit > 0 && doc.currency == 'INR'"}
```

**In plain words:** Show the marginal relief limit only for Indian slabs that have a tax relief limit. This is the field behind the "no cliff-edge tax" rule you saw in Chapter 7.

Finally, the gratuity rule:

```python
rule.minimum_year_for_gratuity = 5
rule.calculate_gratuity_amount_based_on = "Current Slab"
# slab: fraction_of_applicable_earnings = 15/26
```

**In plain words:** Indian gratuity normally needs 5 years of service, then pays 15 days' wages per year of service — written as the fraction `15/26`. The UAE regional folder follows the exact same pattern with its own gratuity slabs, created the moment a UAE company is made. Different country, same trigger.

`make_salary_components()` in `company.py` also loads JSON files: default components like Basic for everyone, plus country-specific components from `hrms/regional/<country>/data/salary_components.json`, inserted with `ignore_if_duplicate=True` so re-saving a company never duplicates them.

## Step 5: Patches — safe renovation of old houses

Priya's site is new. But imagine upgrading a site that ran ERPNext's old HR module three years ago. Fields were renamed, Payroll Settings split away from HR Settings, tax slabs moved from Payroll Period to their own DocType. Old records still use old shapes.

Deleting and recreating data would be dangerous. Instead, HRMS ships **patches**: small, one-time `execute()` functions in `patches/`, run once during install/migrate and recorded so they never run twice.

On install, `setup.py` runs a curated post-install list:

```python
"erpnext.patches.v13_0.move_tax_slabs_from_payroll_period_to_income_tax_slab",
"erpnext.patches.v13_0.move_payroll_setting_separately_from_hr_settings",
"hrms post_install: create_country_fixtures",
```

**In plain words:** The names tell the story — *move* tax slabs, *move* payroll settings, *create* country fixtures for companies that already existed before regionalisation. HRMS's own entries at the end include `update_allocate_on_in_leave_type` and `update_performance_module_changes`.

The runner is tiny:

```python
for patch in POST_INSTALL_PATCHES:
    patch_name = patch.split(".")[-1]
    frappe.get_attr(f"hrms.patches.post_install.{patch_name}.execute")()
```

**In plain words:** For each name, load that patch file and call its `execute()`. The whole loop runs with `frappe.flags.in_patch = True` so patches can safely do things normal validation would block.

**Analogy:** Renovation crew comes once, moves the pipes to the new wall, writes "done" on the checklist, and never comes back. Next upgrade, a new crew with a new checklist item arrives.

Regular versioned patches in `patches/` work the same way on every `migrate`: field renamed? Patch copies old value to new field. DocType moved to another module? Patch updates references. Your historical Salary Slips from [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md) keep working.

## Step 6: Uninstall — removing the stickers cleanly

Install adds; uninstall must subtract. `hrms/uninstall.py` calls the reverse of setup:

```python
def before_uninstall():
    remove_custom_fields()  # delete_custom_fields(...)
    delete_company_fixtures()
```

**In plain words:** Delete every Custom Field HRMS added, then for each country present on the site, try that country's `uninstall()` — e.g. India's deletes its PAN/IFSC/HRA stickers. If a country has no regional file, it is silently skipped. The house returns to plain ERPNext without dangling HR fields.

## Under the hood: step by step

1. Priya installs HRMS → `install.py` calls `setup.after_install()`.
2. Setup adds Custom Fields to Company, Department, Designation, Employee, and more.
3. Setup creates fixtures, email templates, HR defaults, the HR role profile, and the Employee Self Service user type.
4. Priya creates Acme India → Company hook detects country change → India's regional `setup()` runs: PAN/IFSC stickers, HRA company settings, tax reports access, gratuity rule, salary components.
5. Ravi logs in as ESS, sees only his own records, and works through all previous chapters.
6. On upgrade, patches run once and migrate old data to the new shape.

```mermaid
sequenceDiagram
    participant P as Priya
    participant I as Installer
    participant S as HRMS Setup
    participant C as Company
    participant R as India Setup
    P->>I: Install HRMS app
    I->>S: after_install()
    S->>S: Custom fields + fixtures + ESS
    P->>C: Create Acme, country India
    C->>R: run_regional_setup(india)
    R-->>P: PAN, HRA, gratuity ready
```

## Recap

- **Install is the foundation:** `hrms/install.py` → `hrms/setup.py:after_install()` adds everything in one automated pass.
- **Custom Fields are stickers:** HRMS never edits ERPNext masters; it adds fields like Employee approvers, Department approver lists, Designation's `appraisal_template`, and Company's HR & Payroll tab.
- **Fixtures and defaults are furniture and pre-set switches:** starter Leave Types, Employment Types, Expense Claim Types, email templates, HR Settings defaults, the "HR" role profile, and the Employee Self Service user type that lets Ravi act safely on his own records.
- **Regionalisation is local building code:** creating a Company triggers `hrms.regional.<country>.setup.setup()` by naming convention. India adds PAN/IFSC/PF fields, HRA exemption fields and company settings, marginal relief limit, PF/PT component types, report roles, and the 15/26 gratuity rule. UAE follows the identical pattern with its own gratuity rules. No folder means no-op.
- **Patches are one-time renovations:** versioned `execute()` scripts migrate old data when fields are renamed or DocTypes move, run once, and recorded — so upgrades never break history.
- **Uninstall reverses install:** custom fields and per-country fixtures are deleted cleanly.

Priya's new Acme India site is now fully built — foundation laid, stickers placed, furniture delivered, Indian building codes applied, and Ravi holding his limited ESS key.

But how does code *react* when documents are saved, without hard-coding everything into each DocType? That wiring is next, in [Hooks, DocEvents & Overrides](10_hooks__docevents___overrides_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)