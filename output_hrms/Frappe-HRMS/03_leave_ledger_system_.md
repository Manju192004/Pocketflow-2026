# Chapter 3: Leave Ledger System

Welcome back! In [Employee Master & Approvers](02_employee_master___approvers_.md), Ravi got his official Employee card, and Priya set Alex as his leave approver. Now Ravi asks a simple question:

> "I want Friday afternoon to Monday off. How many leave days will be deducted, and how many do I have left?"

That sounds easy, but companies have holidays, half-days, carry-forward from last year, leaves expiring in March, and sometimes negative balances. If we just store one field called `balance = 12`, it will quickly become wrong.

Frappe HRMS solves this like a bank account. A deposit adds days, a withdrawal subtracts days, and every movement writes a permanent statement line. The balance is always recalculated from that statement.

> **Beginner word:** A **ledger** is a statement book. Each line says what happened, when, and how much changed.

## Our central story: Ravi's long weekend

Ravi joined on 1 January. Priya gives him **12 Casual Leaves** for the year. Ravi applies for Friday (half day) to Monday. Saturday and Sunday are holidays in his Holiday List, and Casual Leave does **not** include holidays.

So the deduction should be: Friday 0.5 + Monday 1 = **1.5 days**, leaving **10.5 days**.

By the end of this chapter, you will see exactly which records create that `+12` and `-1.5`, why the balance is never edited directly, and what happens with carry-forward, expiry, and encashment.

## The bank account analogy

```mermaid
flowchart LR
    A[Allocation +12] --> L[Leave Ledger]
    B[Application -1.5] --> L
    C[Expiry -2] --> L
    L --> D[Balance = sum of ledger]
```

Think of it this way:

| Bank idea | Leave idea |
|---|---|
| Account rules | **Leave Type** |
| Salary credit | **Leave Allocation** |
| ATM withdrawal | **Leave Application** |
| Bank statement line | **Leave Ledger Entry** |
| Closing unused money | Expiry / **Leave Encashment** |

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Leave Type** | Rulebook for one leave kind | Casual, Earned, Sick, LWP — each has different rules |
| **Leave Policy** | A bundle of leave kinds | e.g. Casual 12 + Earned 15 + Sick 6 |
| **Leave Policy Assignment** | Priya assigns the bundle to Ravi | Auto-creates allocations on submit |
| **Leave Allocation** | Deposit slip for a period | "Ravi gets 12 days from Jan to Dec" |
| **Leave Ledger Entry** | One immutable statement line | `+12`, `-1.5`, `-2 expired`, never edited |
| **Leave Application** | Withdrawal request | Ravi asks, Alex approves |
| **Leave Encashment** | Cash out unused days | Pays money instead of time off |

## Step 1: Leave Type — the rulebook

A Leave Type decides everything: can it be carried forward? Can balance go negative? Are holidays counted? Is it Leave Without Pay (LWP)? Is it earned slowly every month?

In `hrms/hr/doctype/leave_type/leave_type.py`, some combinations are forbidden:

```python
def validate_leave_types(self):
    if self.is_compensatory and self.is_earned_leave:
        frappe.throw(_("Leave Type can either be compensatory or earned leave."))
    if self.is_lwp and self.is_ppl:
        frappe.throw(_("Leave Type can either be without pay or partial pay"))
```

**In plain words:** A leave is either earned by working over time, or compensatory for working on an off-day — not both. LWP and Partial Pay are also mutually exclusive.

Other important switches on Leave Type you will meet below: `is_carry_forward`, `maximum_carry_forwarded_leaves`, `expire_carry_forwarded_leaves_after_days`, `include_holiday`, `allow_negative`, `max_leaves_allowed`, `allow_encashment`, and `is_earned_leave` with its frequency.

**Input:** Priya creates "Casual Leave" with 12 days in the policy. **Output:** A rulebook the rest of the system will obey.

## Step 2: Leave Policy Assignment — Priya gives Ravi his wallet

Priya does not create 12 separate allocations by hand. She creates one **Leave Policy Assignment** for Ravi and submits it. In `hrms/hr/doctype/leave_policy_assignment/leave_policy_assignment.py`:

```python
def on_submit(self):
    self.grant_leave_alloc_for_employee()
# inside grant_leave_alloc_for_employee() - simplified
for detail in leave_policy.leave_policy_details:
    if not leave_details.is_lwp:
        self.create_leave_allocation(detail.annual_allocation, ...)
```

**In plain words:** For every leave in the policy, create an allocation — except LWP, which by definition has no balance to allocate.

If Ravi joined mid-year, the allocation is pro-rated. Joining 1 July for a Jan–Dec period gives roughly half the leaves:

```python
def calculate_pro_rated_leaves(leaves, doj, start, end):
    if not leaves or getdate(doj) <= getdate(start):
        return leaves
    actual = date_diff(end, doj) + 1
    complete = date_diff(end, start) + 1
    return rounded(leaves * actual / complete)
```

**In plain words:** `20 days * days you were present / total days in period`. Joined on day 1? Full amount. Joined halfway? Half amount.

## Step 3: Leave Allocation — the deposit slip

Submitting a Leave Allocation writes ledger entries. In `hrms/hr/doctype/leave_allocation/leave_allocation.py`, there can be **two** deposits on the same day: last year's carry-forward (expires early) and this year's new leaves (full year):

```python
# carry-forward part: expires early
args = {"leaves": self.unused_leaves, "is_carry_forward": 1, "to_date": cf_expiry}
create_leave_ledger_entry(self, args, submit)
# new part: full period
args = {"leaves": self.new_leaves_allocated, "is_carry_forward": 0, "to_date": self.to_date}
create_leave_ledger_entry(self, args, submit)
```

**In plain words:** Two separate statement lines, because they expire on different dates. The system must never mix them.

When a new carry-forward allocation is submitted, the previous allocation is expired:

```python
def on_submit(self):
    self.create_leave_ledger_entry()
    prev = get_previous_allocation(self.from_date, self.leave_type, self.employee)
    if self.carry_forward and prev:
        expire_allocation(prev)
```

**In plain words:** "Old year is closed, new year is open." Allocation also validates overlap with other allocations, maximum leaves allowed, and refuses to allocate LWP.

Ravi's ledger now looks like a bank statement:

| Date | Source | Leaves | Balance after |
|---|---|---|---|
| 1 Jan | Leave Allocation (new) | +12 | 12 |
| ... | ... | ... | ... |

## Step 4: Leave Application — the withdrawal

Ravi applies Fri–Mon, half-day on Friday. First the system counts days correctly. In `hrms/hr/doctype/leave_application/leave_application.py`, `get_number_of_leave_days()` handles half-days and holidays:

```python
days = date_diff(to_date, from_date) + 1
if cint(half_day):
    days -= 0.5   # one half-day in the range
if not include_holiday:
    days -= get_holidays(employee, from_date, to_date)
return flt(days)
```

**In plain words:** Fri–Mon is 4 calendar days, minus 2 holidays, minus 0.5 for the half-day = **1.5**. If the Leave Type had `include_holiday`, holidays would be counted as leave days too.

Before approval, the application also checks: dates are valid, no overlap with another Open/Approved application, not on blocked dates, attendance not already marked Present, maximum continuous days not exceeded, and sufficient balance. The balance check has one friendly exception:

```python
if balance < self.total_leave_days:
    if leave_type.allow_negative:
        frappe.msgprint(_("Warning: Insufficient leave balance"))
    else:
        frappe.throw(_("Insufficient leave balance for Leave Type"))
```

**In plain words:** If the company allows negative balance for this leave type, Ravi gets a warning and can still apply — next year's allocation will compensate. Otherwise, the system stops him here.

Only on **submit with status Approved** does money actually leave the account:

```python
def on_submit(self):
    if self.status != "Approved":
        return
    self.update_attendance()
    args = dict(leaves=self.total_leave_days * -1, from_date=self.from_date, to_date=self.to_date)
    create_leave_ledger_entry(self, args, submit=True)
```

**In plain words:** Mark attendance as On Leave / Half Day (you will see this fully in [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md)), then write a `-1.5` ledger entry.

If Ravi later cancels the application, the system calls the same function with `submit=False`. The ledger entry is removed, and — because balance is recomputed — his balance automatically goes back up. No manual correction needed.

## Step 5: Balance is never stored — it is recomputed

This is the most important idea in the chapter. There is no trusted `balance` field to edit. Functions like `get_leave_balance_on()` in `leave_application.py` sum the ledger every time:

```python
allocation = get_leave_allocation_records(employee, date, leave_type)
taken = get_leaves_for_period(employee, leave_type, allocation.from_date, end_date)
remaining = allocation.total_leaves_allocated + taken
# taken is already negative, e.g. 12 + (-1.5) = 10.5
```

**In plain words:** Total allocated (`+12`) plus everything taken (`-1.5`) equals remaining (`10.5`). Expired leaves are handled the same way, as negative entries.

```mermaid
flowchart TD
    A[Read allocation entries] --> B[Add new + carry-forward]
    B --> C[Add leaves taken negative]
    C --> D[Subtract expired]
    D --> E[Remaining balance]
```

There is one subtlety: `leave_balance` vs `leave_balance_for_consumption`. If Ravi has 10 days but 8 of them expire tomorrow, he can only consume about 1 day before expiry. The system shows the true balance for display, and the consumable balance for validation.

## Step 6: Carry-forward and expiry — use it or lose it (partly)

At year-end Ravi has 4 Casual Leaves unused. His Leave Type allows carry-forward up to 5, expiring after 90 days. Next year's allocation therefore gets:

- `+4` with `is_carry_forward = 1`, expiring 31 March
- `+12` new leaves, expiring 31 December

If Ravi does not use those 4 by March, a scheduler job expires them. In `hrms/hr/doctype/leave_ledger_entry/leave_ledger_entry.py`, `process_expired_allocation()` finds old allocations and `expire_allocation()` writes the reversal:

```python
def expire_allocation(allocation):
    leaves = get_remaining_leaves(allocation)
    if leaves:
        args = dict(leaves=flt(leaves) * -1, is_expired=1,
                    from_date=allocation.to_date, to_date=allocation.to_date)
        create_leave_ledger_entry(allocation, args)
```

**In plain words:** Whatever is left (`+4`) gets a matching `-4` expired entry. Sum of the ledger is now zero for that old money. The scheduler runs automatically in the background — no user clicks "expire".

This is also why backdated applications are blocked once a future carry-forward allocation exists: you cannot rewrite history after the new year's statement has started.

## Step 7: Earned leaves — salary-like monthly deposits

Some leaves are not deposited all at once. **Earned Leaves** arrive slowly: 15 days a year, credited monthly (1.25/month), quarterly, half-yearly, or yearly, on the first day, last day, or joining date depending on the Leave Type.

The Policy Assignment initially gives only the periods already passed. After that, a scheduler adds each period's leaves automatically. That is why earned allocations cannot be edited by hand after submission:

```python
def validate_earned_leave_update(self):
    if self.leave_policy_assignment and is_earned_leave(self.leave_type):
        frappe.throw(_("Cannot update allocation for Earned Leaves"))
    # scheduler will add earned leaves automatically
```

**In plain words:** "Don't touch this — the automatic credit job is in charge." Compensatory leaves are the opposite: their allocation is created when a Compensatory Leave Request is approved.

## Step 8: Leave Encashment — cash out unused days

At year-end Ravi has 6 Earned Leaves he wants to encash instead of taking time off. Priya creates a **Leave Encashment**. In `hrms/hr/doctype/leave_encashment/leave_encashment.py`, the rulebook decides how many are really encashable:

```python
if not settings.allow_encashment:
    frappe.throw(_("Leave Type is not encashable"))
days = self.leave_balance - settings.non_encashable_leaves
self.actual_encashable_days = max(min(days, settings.max_encashable_leaves or days), 0)
```

**In plain words:** Some leaves are never encashable, some are excluded, and there may be a maximum per year. Only the remainder can be cashed out.

Amount is simple: `encashment_days * leave_encashment_amount_per_day`, where the per-day rate comes from Ravi's Salary Structure Assignment. On submit, there are two payment paths:

```python
def on_submit(self):
    if self.pay_via_payment_entry:
        self.create_gl_entries()
    else:
        self.create_additional_salary()
    self.create_leave_ledger_entry()
```

**In plain words:** Either create an **Additional Salary** so the amount appears in Ravi's next Salary Slip (see [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md)), or create GL entries and pay directly via a Payment Entry (see [Payroll Entry, Tax & Accounting](07_payroll_entry__tax___accounting_.md)). Either way, a `-6` ledger entry is written and `total_leaves_encashed` increases on the allocation, so Ravi cannot encash the same days twice. Cancelling the encashment reverses the salary/GL side and the ledger entry.

## Under the hood: step by step

1. Priya submits Leave Policy Assignment → allocations are created for Ravi.
2. Each allocation submits → `+` ledger entries are written.
3. Ravi submits Leave Application → days are counted minus holidays, plus half-day logic.
4. Alex approves and the application is submitted → attendance is marked and a `-` ledger entry is written.
5. Anyone asks "what is Ravi's balance?" → the system sums the ledger for that period.
6. Scheduler runs → expired carry-forward leaves get `-` expiry entries; earned leaves get fresh `+` entries.

```mermaid
sequenceDiagram
    participant R as Ravi
    participant LA as Leave Application
    participant L as Leave Ledger
    R->>LA: Apply Fri-Mon, half day Fri
    LA->>LA: Count = 1.5 days
    LA->>L: Approved: write -1.5
    L-->>R: Balance 10.5
```

The single function behind almost every movement above lives in `leave_ledger_entry.py`:

```python
def create_leave_ledger_entry(ref_doc, args, submit=True):
    ledger = frappe._dict(doctype="Leave Ledger Entry", employee=ref_doc.employee,
        leave_type=ref_doc.leave_type, transaction_type=ref_doc.doctype,
        transaction_name=ref_doc.name, is_carry_forward=0, is_expired=0)
    ledger.update(args)
    doc = frappe.get_doc(ledger)
    doc.submit() if submit else delete_ledger_entry(ledger)
```

**In plain words:** Whatever document caused the movement — Allocation, Application, or Encashment — becomes the `transaction_type` and `transaction_name` on the statement line. Submit means "add this line"; cancel means "remove this line". Ledger entries themselves are immutable: you never edit history, you cancel the parent document that created it.

## Recap

- **Leave works like a bank account:** Allocation deposits (`+`), Application and Encashment withdraw (`-`), Expiry reverses unused days (`-`).
- **Leave Type is the rulebook:** carry-forward, expiry days, holidays included or not, negative allowed or not, LWP, earned, compensatory, encashable.
- **Leave Policy Assignment auto-creates allocations**, pro-rated if Ravi joined mid-period, and skips LWP.
- **Balance is recomputed from the ledger** every time — handling carry-forward with early expiry, half-days, holidays, and negative balances.
- **Earned leaves accrue via the scheduler** instead of one big deposit.
- **Leave Encashment cashes out** unused days through Additional Salary in the next slip, or through GL/Payment Entry.

Ravi's leave is approved, his attendance is marked, and his statement is perfect. But how does the system know he was present on all the other days? That is the next question, in [Shift, Check-in & Auto-Attendance](04_shift__check_in___auto_attendance_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)