# Chapter 6: Expense Claim & Employee Advance

Welcome back! In [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md), Ravi's monthly salary was calculated and paid. Now Ravi has a different problem:

> "Priya, I need to travel to Bengaluru for a client meeting next week. Can the company give me money *before* I go? And after I return, how do I claim back what I spent?"

That is exactly this chapter. Think of it as **Ravi's company money wallet** with two pockets:

1. **Money given before spending** — Employee Advance
2. **Money claimed back after spending** — Expense Claim

> **Beginner words:** *Receivable* means "someone owes us money". *Payable* means "we owe someone money". *Reimburse* means "pay back what was spent".

## Our central story: Ravi's Bengaluru trip

Ravi's trip happens in three acts:

| Act | What happens | Amount |
|---|---|---|
| 1. Before trip | Company gives Ravi an advance | **10,000 paid upfront** |
| 2. During / after trip | Ravi spends and submits bills | Claimed 12,500, **sanctioned 12,000** |
| 3. Claim approved | Advance is used first, company pays the rest | Allocate 10,000, **payable 2,000** |

So the final maths is simple:

```text
Sanctioned 12,000 + Taxes 0 - Advance allocated 10,000 = Payable 2,000
```

Finance then pays Ravi 2,000. His claim becomes **Paid**.

If Ravi had spent *less* than the advance, the leftover would come back to the company. We will see that return path in Step 6.

```mermaid
flowchart LR
    A[Employee Advance<br/>cash upfront<br/>Receivable] --> B[Ravi spends]
    B --> C[Expense Claim<br/>bills submitted]
    C --> D[Allocate advance<br/>offset]
    D --> E[Payable<br/>company owes rest]
    E --> F[Payment Entry / Journal Entry<br/>reimburse]
```

**In plain words:** Advance is "take money first, prove later". Expense Claim is "here are bills, settle the difference".

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Employee Advance** | Cash in Ravi's pocket before trip | Company money given upfront, Ravi owes proof or return |
| **Expense Claim** | Envelope of bills after trip | Ravi claims back, approver sanctions, company books expense |
| **Expense Claim Type** | Category like Travel, Food, Hotel | Maps each category to an expense account |
| **Expense Claim Advance** | Small row inside the claim | "Use this much of that advance here" |
| **Payment Entry / Journal Entry** | Cashier paying Ravi | Pays the outstanding payable amount |

## Step 1: Employee Advance — money before the trip

Priya creates an **Employee Advance** for Ravi: Employee = Ravi, Purpose = "Bengaluru client visit", Advance Amount = 10,000.

In `hrms/hr/doctype/employee_advance/employee_advance.py`, saving it runs validations:

```python
def validate(self):
    validate_active_employee(self.employee)
    self.validate_advance_amount()
    self.validate_advance_account_type()
    self.set_pending_amount()
```

**In plain words:** Ravi must be an active employee, the amount must make sense, and the accounting account must be correct.

The amount check is tiny:

```python
if flt(self.advance_amount) <= 0:
    frappe.throw(_("Advance Amount must be greater than zero."))
```

**In plain words:** An advance of 0 or negative money is not an advance.

The account check is the important accounting idea:

```python
account_type = frappe.db.get_value("Account", self.advance_account, "account_type")
if account_type != "Receivable":
    frappe.throw(_("Employee advance account should be of type Receivable"))
```

**In plain words:** The advance account must be a **Receivable** account. Why? Because giving Ravi 10,000 is not an expense yet — Ravi still owes the company bills or a return. It is money the company expects to get back in proof form.

If Priya forgets the account, the system tries the company default before submitting:

```python
if not self.get("advance_account"):
    self.advance_account = frappe.db.get_value(
        "Company", self.company, "default_employee_advance_account")
```

**In plain words:** "Use the company's default advance account, or stop me and tell me to set it."

**Input:** Ravi, 10,000, purpose. **Output:** A submitted advance ready to be paid, with status **Unpaid** until cash actually goes out.

### Paying the advance

Finance pays Ravi. The helper `make_bank_entry()` creates a Journal Entry like this, simplified:

```python
je.append("accounts", {
    "account": doc.advance_account,
    "debit_in_account_currency": flt(advance_amount),
    "party_type": "Employee", "party": doc.employee,
    "reference_type": "Employee Advance", "reference_name": doc.name,
})
```

**In plain words:** Debit the Advance Receivable account, with Ravi as party. The other side credits Bank/Cash. Translation: "Ravi now owes us accountability for 10,000."

After payment, `paid_amount` is updated from the Advance Payment Ledger Entry — a money ledger, similar in spirit to the leave ledger you saw before. The system also guards against overpaying:

```python
if paid_amount > flt(self.advance_amount, precision):
    frappe.throw(_("Paid Amount cannot be greater than requested advance amount"))
```

**In plain words:** You cannot pay 12,000 against a 10,000 advance.

Advance status then tells the story at a glance:

```python
if flt(self.claimed_amount) > 0 and flt(self.claimed_amount) == flt(self.paid_amount):
    status = "Claimed"
elif flt(self.paid_amount) > 0 and flt(self.advance_amount) == flt(self.paid_amount):
    status = "Paid"
else:
    status = "Unpaid"
```

**In plain words:** Paid = cash went out. Claimed = Ravi has fully used it in approved claims. There are also `Returned` and `Partly Claimed and Returned` statuses for Step 6.

## Step 2: Expense Claim — bills after the trip

Ravi returns with bills:

| Expense row | Claimed by Ravi | Sanctioned by approver |
|---|---|---|
| Travel | 6,000 | 6,000 |
| Hotel | 4,000 | 4,000 |
| Food | 2,500 | 2,000 |
| **Total** | **12,500** | **12,000** |

Who sanctions? Ravi's `expense_approver` from [Employee Master & Approvers](02_employee_master___approvers_.md) — say Priya. Different person, different approver, same Employee card.

Priya cannot approve more than Ravi claimed:

```python
for d in self.expenses:
    if flt(d.sanctioned_amount) > flt(d.amount):
        frappe.throw(_("Sanctioned Amount cannot be greater than Claim Amount"))
```

**In plain words:** Ravi claimed 2,500 for food, Priya can cut it to 2,000, but never raise it to 3,000 herself.

Each row also needs an expense account. It comes from the Expense Claim Type mapping:

```python
account = frappe.db.get_value("Expense Claim Account",
    {"parent": expense_claim_type, "company": company}, "default_account")
if not account:
    frappe.throw(_("Set the default account for the Expense Claim Type"))
```

**In plain words:** "Travel" type knows its account is Travel Expense. If nobody configured it, the system stops instead of guessing.

One fairness rule: Ravi cannot approve his own claim if HR Settings enables it:

```python
if self_expense_approval_not_allowed and employee_user == frappe.session.user:
    frappe.throw(_("Self-approval for Expense Claims is not allowed"))
```

**In plain words:** The person who spent the money cannot be the person who approves it.

### The grand total formula

This is the heart of the claim, in `hrms/hr/doctype/expense_claim/expense_claim.py`:

```python
self.grand_total = (
    flt(self.total_sanctioned_amount)
    + flt(self.total_taxes_and_charges)
    - flt(self.total_advance_amount)
)
```

**In plain words:** Payable = approved spending + taxes − advance already given. For Ravi: `12,000 + 0 − 10,000 = 2,000`.

## Step 3: Allocating the advance — using pocket money first

Inside Ravi's claim, Priya adds one **Expense Claim Advance** row: Advance = the 10,000 advance, Allocated = 10,000.

Only usable advances are offered. The helper `get_advances()` filters them:

```python
query = query.where(
    (advance.docstatus == 1) & (advance.employee == employee)
    & (advance.paid_amount > 0)
    & (advance.status.notin(["Claimed", "Returned"]))
)
```

**In plain words:** Submitted, paid, belongs to Ravi, and not already fully used or returned.

Then allocation is validated:

```python
d.unclaimed_amount = flt(ref_doc.paid_amount) - flt(ref_doc.claimed_amount)
if d.allocated_amount > d.unclaimed_amount - flt(d.return_amount):
    frappe.throw(_("Allocated amount cannot be greater than unclaimed amount"))
```

**In plain words:** Ravi can allocate only the unclaimed part. Paid 10,000 − already claimed 0 = 10,000 available, so allocating 10,000 is allowed.

The system also checks the advance belongs to the same employee and that total advance does not exceed sanctioned + taxes. No double-using the same wallet money in two claims.

## Step 4: Submit — the accounting magic

On submit, three things happen in order:

```python
def on_submit(self):
    self.update_task_and_project()
    self.make_gl_entries()
    update_reimbursed_amount(self)
    self.update_claimed_amount_in_employee_advance()
```

**In plain words:** Update linked project/task totals, book accounting entries, recalculate reimbursement, and tell the advance "this much was claimed".

Approval Status must be Approved or Rejected before submit — Draft cannot be submitted.

### The three GL lines for Ravi

GL means General Ledger — the company's accounting book. For Ravi's claim it books:

| Account | Debit | Credit | Meaning in plain words |
|---|---:|---:|---|
| Travel / Hotel / Food Expense | 12,000 | — | Company spent this on Ravi's trip |
| Employee Advance (Receivable) | — | 10,000 | Ravi's debt to company is reduced |
| Expense Claim Payable | — | 2,000 | Company now owes Ravi 2,000 |

Debit equals credit: 12,000 = 10,000 + 2,000. Balanced.

The payable line looks like this in code:

```python
gl_entry.append(self.get_gl_dict({
    "account": self.payable_account,
    "credit": self.grand_total,
    "party_type": "Employee", "party": self.employee,
    "against_voucher_type": self.doctype, "against_voucher": self.name,
}))
```

**In plain words:** Credit the payable account for the grand total, tagged to Ravi and this claim. This is the company's IOU notebook page for Ravi.

Each expense row is debited:

```python
for data in self.expenses:
    gl_entry.append(self.get_gl_dict({
        "account": data.default_account,
        "debit": data.sanctioned_amount,
        "against": self.employee,
    }))
```

**In plain words:** Travel Expense debited 6,000, Hotel 4,000, Food 2,000.

Each allocated advance is credited:

```python
for data in self.advances:
    gl_entry.append(self.get_gl_dict({
        "account": data.advance_account,
        "credit": data.allocated_amount,
        "party_type": "Employee", "party": self.employee,
        "against_voucher": data.employee_advance,
    }))
```

**In plain words:** Credit the Advance Receivable 10,000, linked back to the original advance. Ravi's receivable debt shrinks.

Tax rows, if any, get their own debit GL entries and are added into grand total above. In our story taxes are 0 to keep the maths clean.

Note a safety rule in `validate()`: if advance is used and money is still payable, `is_paid` is forced to 0. **In plain words:** "Don't also pay cash at submit time — we still owe a separate reimbursement step."

### Status after submit

```python
if self.approval_status == "Approved":
    if self.is_paid or flt(self.grand_total) == 0:
        status = "Paid"
    elif flt(self.total_sanctioned_amount) > 0:
        status = "Unpaid"
```

**In plain words:** Approved + nothing left to pay = **Paid**. Approved + money still owed = **Unpaid**. Ravi's claim is now **Unpaid** for 2,000.

At the same time, the advance is updated:

```python
claimed = frappe.db.sql("""
    SELECT sum(allocated_amount) FROM `tabExpense Claim Advance` eca
    JOIN `tabExpense Claim` ec ON ec.name = eca.parent
    WHERE eca.employee_advance = %s AND ec.approval_status = 'Approved'
""", self.name)[0][0] or 0
```

**In plain words:** Sum all approved, submitted claims using this advance. Now Ravi's advance shows `claimed_amount = 10,000`, so its status becomes **Claimed**.

## Step 5: Reimburse the outstanding 2,000

Finance now pays Ravi the remaining 2,000. There are two payment paths, and both work.

### Path A: Journal Entry

`make_bank_entry()` on the claim creates a Journal Entry: debit Payable Account, credit Bank/Cash, outstanding amount only.

A guardrail prevents overpaying through a Journal Entry:

```python
if d.debit > outstanding_amt:
    frappe.throw(_("Amount cannot be greater than Outstanding Amount"))
```

**In plain words:** You cannot journal-pay 5,000 against a 2,000 outstanding claim.

### Path B: Payment Entry — the special override

ERPNext's Payment Entry normally expects customers or suppliers. HRMS overrides it in `hrms/overrides/employee_payment_entry.py` so employees can be paid too:

```python
elif self.party_type == "Employee":
    return ("Expense Claim", "Journal Entry", "Employee Advance",
            "Leave Encashment", "Gratuity")
```

**In plain words:** "If party type is Employee, these HR documents are valid references I can pay against." This is an override — we will study the mechanism fully in [Hooks, DocEvents & Overrides](10_hooks__docevents___overrides_.md).

The helper that builds the payment picks the right account:

```python
if doc.doctype == "Employee Advance":
    party_account = doc.advance_account
elif doc.doctype in ("Expense Claim", "Gratuity", "Leave Encashment"):
    party_account = doc.payable_account
```

**In plain words:** Paying an advance goes *to* the advance account. Paying a claim goes *from* the payable account — clearing the IOU.

### Outstanding amount is always recomputed

```python
outstanding = (
    flt(claim.total_sanctioned_amount) + flt(claim.total_taxes_and_charges)
    - flt(claim.total_amount_reimbursed) - flt(claim.total_advance_amount)
)
return flt(outstanding, precision)
```

**In plain words:** Outstanding = approved total − already reimbursed − advance used. For Ravi before payment: `12,000 − 0 − 10,000 = 2,000`.

### The hook that flips status to Paid

When a Payment Entry or Journal Entry is submitted or cancelled, a hook runs — `update_payment_for_expense_claim()`:

```python
for d in doc.get(payment_table):
    if d.get(doctype_field) == "Expense Claim" and d.reference_name:
        expense_claim = frappe.get_doc("Expense Claim", d.reference_name)
        update_reimbursed_amount(expense_claim)
```

**In plain words:** "Hey, a payment referenced this claim. Go recalculate how much has been reimbursed."

That recalculation sums submitted payments, never a hand-typed field:

```python
amount_via_jv = frappe.db.get_value("Journal Entry Account",
    {"reference_name": doc.name, "docstatus": 1},
    "sum(debit_in_account_currency - credit_in_account_currency)")
amount_via_pe = frappe.db.get_value("Payment Entry Reference",
    {"reference_name": doc.name, "docstatus": 1}, "sum(allocated_amount)")
return flt(amount_via_jv) + flt(amount_via_pe)
```

**In plain words:** Total reimbursed = money via Journal Entries + money via Payment Entries. If Finance pays 2,000, `total_amount_reimbursed` becomes 2,000, outstanding becomes 0, and status flips from **Unpaid** to **Paid** automatically.

If Finance paid only 1,000 first, reimbursed would be 1,000, outstanding 1,000, status stays Unpaid. Partial payment works naturally.

## Step 6: Returning unused advance — the other branch

Imagine Ravi spent only 9,000 sanctioned instead of 12,000. Then 1,000 of the advance is unused. Two return options exist:

**Option 1: Return through Journal Entry** — `make_return_entry()` credits the advance account and debits Bank/Cash:

```python
je.append("accounts", {
    "account": advance_account,
    "credit_in_account_currency": advance_account_amount,
    "party_type": "Employee", "party": employee,
    "reference_type": "Employee Advance", "reference_name": employee_advance_name,
})
```

**In plain words:** Credit Receivable 1,000 — Ravi's debt to the company is reduced because he gave cash back. Advance status can become `Partly Claimed and Returned`.

**Option 2: Return through Additional Salary** — deduct from Ravi's next salary slip from [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md):

```python
additional_salary.amount = doc.paid_amount - doc.claimed_amount
additional_salary.ref_doctype = doc.doctype
additional_salary.ref_docname = doc.name
return additional_salary
```

**In plain words:** "Deduct paid minus claimed from salary." The slip engine from the previous chapter will pick this up as a deduction.

## Step 7: Cancelling safely

Cancelling a claim reverses its GL entries, then recomputes both sides:

```python
def on_cancel(self):
    if self.payable_account:
        self.make_gl_entries(cancel=True)
    update_reimbursed_amount(self)
    self.update_claimed_amount_in_employee_advance()
```

**In plain words:** Undo the accounting, reset reimbursed amount, and reduce the advance's claimed amount. History is reversed, not erased.

For advances, cancelling can also unlink linked payments if HR Settings allows it, so money records stay consistent.

## Under the hood: step by step

1. Priya submits Employee Advance → Receivable account validated, status Unpaid.
2. Finance pays via Journal Entry / Payment Entry → Advance Receivable debited, `paid_amount` updated, status Paid.
3. Ravi submits Expense Claim → sanctioned ≤ claimed, approver checked, advance allocation validated.
4. Priya approves and submits → GL debits Expense 12,000, credits Advance 10,000 and Payable 2,000. Advance claimed amount updated.
5. Finance pays outstanding 2,000 via Payment Entry / Journal Entry → hook recomputes `total_amount_reimbursed`, status becomes Paid.

```mermaid
sequenceDiagram
    participant R as Ravi
    participant EA as Employee Advance
    participant EC as Expense Claim
    participant PE as Payment Entry
    participant GL as GL Accounts
    R->>EA: Request 10000 advance
    EA->>GL: Debit Advance Receivable, Credit Bank
    R->>EC: Submit bills, sanctioned 12000
    EC->>GL: Debit Expense, Credit Advance 10000, Credit Payable 2000
    PE->>EC: Pay 2000, hook updates reimbursed
    EC-->>R: Status Paid
```

## Recap

- **Employee Advance is the wallet before the trip:** cash upfront, booked as **Receivable**, account must be Receivable type, status Paid / Claimed / Returned tracks its life.
- **Expense Claim is the bill envelope after the trip:** claimed vs sanctioned, approver from the Employee card, expense debit and payable credit on submit.
- **Allocation offsets payable:** `grand_total = sanctioned + taxes − advance allocated`. Ravi: 12,000 − 10,000 = 2,000 owed.
- **Reimbursement is recomputed, not typed:** Payment Entry (with the Employee override) or Journal Entry pays the outstanding amount, hooks update `total_amount_reimbursed` and flip status Unpaid → Paid.
- **Unused advance returns** via Journal Entry or Additional Salary deduction from the next slip.

Ravi's trip is fully settled — advance claimed, expense booked, 2,000 reimbursed, wallet empty and clean. But when *all* employees are paid together at month-end, Finance needs a bulk engine for salary, tax, and accounting entries. That is where we go next, in [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)