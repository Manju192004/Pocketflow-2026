# Chapter 4: Shift, Check-in & Auto-Attendance

Welcome back! In [Leave Ledger System](03_leave_ledger_system_.md), Ravi's leave was approved and his attendance was marked as **On Leave**. But that raises a new question:

> How does the system know Ravi was *present* on Monday, Tuesday and Wednesday? And what happens on Thursday when he forgets to punch?

Think of this chapter as a **timetable plus a turnstile**.

- The **timetable** says: “Morning shift is 9:00 to 17:00.”
- The **turnstile** records: “Ravi entered at 9:05 and left at 17:05.”
- A register keeper then writes the final result: **Present, Half Day, Absent, Late**.

That register keeper is the auto-attendance engine.

> **Beginner word:** A **DocType** is a form/table in Frappe, like *Shift Type* or *Attendance*. One saved form is one record.

## Our central story: Ravi's first week

Ravi works **Morning Shift, 9:00–17:00**.

Priya sets these rules for that shift:

| Rule | Value in our story |
|---|---|
| You may punch from | 30 minutes before start, to 30 minutes after end |
| Late grace period | 10 minutes — punch by 9:10 and you are not late |
| Absent threshold | Less than 2 working hours = Absent |
| Half Day threshold | Less than 4 working hours = Half Day |
| Office location radius | 500 metres |

By the end of the week, the system should produce:

| Day | Ravi's punches | Working hours | Final Attendance |
|---|---|---|---|
| Mon | 9:05 IN, 17:05 OUT | 8.0 | Present |
| Tue | 9:25 IN, 17:00 OUT | 7.58 | Present, but `late_entry = True` |
| Wed | 9:00 IN, 11:00 OUT | 2.0 | Half Day |
| Thu | No punch at all | 0 | Absent |
| Fri | Approved leave from Chapter 3 | — | On Leave |
| Sat | Holiday | — | No attendance needed |

No HR person calculated this by hand. Let us see how.

```mermaid
flowchart LR
    A[Shift Type<br/>timetable] --> B[Shift Assignment<br/>who + when]
    B --> C[Employee Checkin<br/>turnstile punch]
    C --> D[Auto Attendance<br/>engine]
    D --> E[Attendance<br/>final register]
```

## Meet the characters

| DocType | Real-life analogy | Its job |
|---|---|---|
| **Shift Type** | The timetable | Start/end time, grace periods, thresholds |
| **Shift Assignment** | Ravi's name on that timetable | Who works which shift, from which date to which date |
| **Shift Schedule Assignment** | A repeating roster | A pattern like “Mon–Fri Morning” expanded into daily assignments |
| **Employee Checkin** | One turnstile punch | Time, device, location, IN/OUT |
| **Attendance** | The final register | Present / Half Day / Absent / On Leave for one day |
| **Shift Request** | “Please change my timetable” | Temporary shift change, needs approval |
| **Attendance Request** | “Please correct the register” | Manual correction when a punch is missing |

## Step 1: Shift Type — the timetable

Priya first creates **Morning Shift** in `hrms/hr/doctype/shift_type/shift_type.py`.

Important fields on this timetable:

| Field | Plain meaning |
|---|---|
| `start_time`, `end_time` | 9:00 and 17:00 |
| `begin_check_in_before_shift_start_time` | How early a punch still belongs to this shift |
| `allow_check_out_after_shift_end_time` | How late a punch still belongs to this shift |
| `late_entry_grace_period` | Punches up to this many minutes after start are *not* late |
| `early_exit_grace_period` | Leaving this many minutes before end is *not* early exit |
| `working_hours_threshold_for_absent` | Below this = Absent |
| `working_hours_threshold_for_half_day` | Below this = Half Day |
| `determine_check_in_and_check_out` | Alternating punches, or trust IN/OUT log type? |
| `working_hours_calculation_based_on` | First/last punch, or every IN–OUT pair? |
| `enable_auto_attendance` | Should the engine run for this shift? |

First, the timetable itself must make sense:

```python
def validate(self):
    start = get_time(self.start_time)
    end = get_time(self.end_time)
    self.validate_same_start_and_end(start, end)
    self.validate_circular_shift(start, end)
```

**In plain words:** Start and end cannot be the same, and the shift cannot overlap with itself.

```python
if start_time == end_time:
    frappe.throw(_("Start time and end time cannot be same."))
if total_duration_in_minutes >= 1440:
    frappe.throw(_("Reduce buffer to avoid shift overlapping itself"))
```

**In plain words:** A shift plus its early/late buffers must stay under 24 hours. A night shift like 22:00–06:00 is allowed — it simply ends the next day. A 9:00–9:00 shift is not.

**Input:** Start 9:00, End 17:00, buffers 30 minutes.  
**Output:** An *actual window* of 8:30–17:30 in which a punch belongs to this shift.

That actual window is calculated in `shift_assignment.py`:

```python
actual_start = start_datetime - timedelta(
    minutes=shift_type.begin_check_in_before_shift_start_time)
actual_end = end_datetime + timedelta(
    minutes=shift_type.allow_check_out_after_shift_end_time)
```

**In plain words:** Notice the difference between two ideas beginners often mix up:

- **Buffer** = “Your punch will still be *accepted* for this shift.”
- **Grace period** = “Your punch will not be marked *late*.”

Ravi can punch at 8:45 (inside buffer, not late) or at 9:05 (inside grace, not late). At 9:25 he is inside the shift, but late.

## Step 2: Shift Assignment — who works which shift, when?

A timetable alone does nothing. Ravi must be assigned to it.

Ravi's Employee record already has a `default_shift` from [Employee Master & Approvers](02_employee_master___approvers_.md). That is his usual shift. A **Shift Assignment** overrides it for a period: “Ravi, Morning Shift from 1 Jan to 31 Jan.”

Priya cannot assign two overlapping shifts to Ravi:

```python
def validate_overlapping_shifts(self):
    if self.status == "Inactive":
        return
    for d in self.get_overlapping_dates():
        if has_overlapping_timings(self.shift_type, d.shift_type):
            self.throw_overlap_error(d)
```

**In plain words:** Check every other active assignment for Ravi. If dates overlap *and* timings overlap, stop.

The timing check itself is small:

```python
def has_overlapping_timings(shift_1, shift_2):
    s1 = frappe.db.get_value("Shift Type", shift_1, ["start_time", "end_time"], as_dict=True)
    s2 = frappe.db.get_value("Shift Type", shift_2, ["start_time", "end_time"], as_dict=True)
    return s1.end_time > s2.start_time and s1.start_time < s2.end_time
```

**In plain words:** Morning 9–17 and Evening 17–21 do not overlap. Morning 9–17 and “Long Day” 8–18 do.

There is a safety lock in the other direction too: a Shift Assignment **cannot be cancelled** if Employee Checkins or Attendance already link to it. History must not disappear quietly.

For rotating rosters, **Shift Schedule Assignment** expresses a repeating pattern once, instead of Priya creating a new assignment every week. Under the hood, the system still resolves “which shift is Ravi on at this timestamp?” through Shift Assignments, falling back to `default_shift` when none exists.

## Step 3: Employee Checkin — the turnstile punch

Now Ravi walks in and punches. That punch becomes an **Employee Checkin** in `hrms/hr/doctype/employee_checkin/employee_checkin.py`.

Punches can come from:

1. A biometric device at the office gate
2. The mobile app, with latitude/longitude
3. An integration that calls a helper function

For devices, the helper looks up the employee by a device ID stored on the Employee record:

```python
doc = frappe.new_doc("Employee Checkin")
doc.employee = employee.name
doc.time = timestamp
doc.device_id = device_id
doc.log_type = log_type
doc.insert()
```

**In plain words:** “Device 3 says employee `attendance_device_id = 42` punched at 9:05.” The system finds Ravi and creates his punch. No HR typing needed.

### Which shift does this punch belong to?

On save, `fetch_shift()` asks: “Ravi, at 9:05, which shift window are you in?”

```python
timings = get_actual_start_end_datetime_of_shift(
    self.employee, get_datetime(self.time), True)
if not timings:
    self.shift, self.offshift = None, 1
    return
self.shift = timings.shift_type.name
self.shift_start = timings.start_datetime
```

**In plain words:** If the punch falls inside Morning Shift's actual window, stamp the check-in with that shift. If Ravi punches at 2 a.m. on a Sunday with no shift, mark it `offshift = 1` — the auto-attendance engine will ignore it.

### Two guardrails on punches

**Guardrail 1 — No duplicate or edited history:**

```python
if self.attendance and self.has_value_changed("time"):
    frappe.throw(_("Attendance is linked. Cancel it before modifying time."))
```

**In plain words:** Once a punch is linked to a final Attendance record, you cannot quietly change its time. Cancel the Attendance first, then fix the punch. The same file also blocks two identical punches at the exact same timestamp.

**Guardrail 2 — Geolocation:**

If HR Settings enables geolocation tracking and the Shift Assignment has a **Shift Location** (office coordinates + `checkin_radius`), mobile punches are checked:

```python
distance = get_distance_between_coordinates(
    shift_lat, shift_lng, self.latitude, self.longitude)
if distance > checkin_radius:
    frappe.throw(_("You must be within {0} meters of your shift location."))
```

**In plain words:** Ravi tries to check in from home, 1,800 metres away. The office radius is 500 metres. The punch is rejected with a clear message. At the office gate, distance is 40 metres — punch accepted, and latitude/longitude are stored on the check-in for audit.

## Step 4: The auto-attendance engine — the register keeper

Punches alone are not attendance. Somebody must group them, calculate hours, and decide Present/Half Day/Absent.

That somebody is `process_auto_attendance()` in `shift_type.py`. It runs from a scheduler job, or when Priya clicks the button manually on the Shift Type.

```python
def process_auto_attendance_for_all_shifts():
    shifts = frappe.get_all("Shift Type", filters={"enable_auto_attendance": 1})
    for shift in shifts:
        frappe.get_cached_doc("Shift Type", shift).process_auto_attendance()
```

**In plain words:** “For every shift where auto-attendance is on, run the engine.” The engine only processes shifts that have already ended — it waits for `last_sync_of_checkin` to pass the shift end, so a half-finished day is never marked.

### Step 4a: Group punches per employee, per shift

The engine fetches unlinked, non-offshift check-ins and groups them:

```python
group_key = lambda x: (x["employee"], x["shift_start"])
for key, group in groupby(sorted(logs, key=group_key), key=group_key):
    one_day_logs = list(group)
    attendance_date = key[1].date()
```

**In plain words:** “All of Ravi's punches for Morning Shift starting Monday” is one group. “Ravi on Tuesday” is another group. Each group becomes at most one Attendance record.

### Step 4b: Calculate working hours

Two settings control the maths:

| Setting | Option A | Option B |
|---|---|---|
| `determine_check_in_and_check_out` | Alternating entries as IN and OUT | Strictly based on Log Type in Employee Checkin |
| `working_hours_calculation_based_on` | First Check-in and Last Check-out | Every Valid Check-in and Check-out |

Simplified, for alternating punches:

```python
# Alternating: first punch = IN, last punch = OUT
total_hours = time_diff_in_hours(logs[0].time, logs[-1].time)
# Every Valid pair: sum IN->OUT, IN->OUT (lunch break excluded)
```

**In plain words:** Ravi punches 9, 13, 14, 17.

- *First/Last* mode: 17 − 9 = **8 hours** (lunch counted as work)
- *Every Valid pair* mode: (13−9) + (17−14) = **7 hours** (lunch excluded)

In *Strictly based on Log Type* mode, the device itself must send IN and OUT. A missing log type inside a shift is rejected at punch time.

### Step 4c: Late, early, and the Present/Half Day/Absent decision

Now the engine applies Priya's thresholds from Step 1:

```python
if in_time > shift_start + timedelta(minutes=self.late_entry_grace_period):
    late_entry = True
if total_hours < self.working_hours_threshold_for_absent:
    return "Absent", total_hours, late_entry, early_exit, in_time, out_time
if total_hours < self.working_hours_threshold_for_half_day:
    return "Half Day", total_hours, late_entry, early_exit, in_time, out_time
return "Present", total_hours, late_entry, early_exit, in_time, out_time
```

**In plain words:** First set the late/early flags. Then apply thresholds from worst to best: below 2 hours = Absent, below 4 hours = Half Day, otherwise Present.

```mermaid
flowchart TD
    A[Group punches per shift] --> B[Calculate hours]
    B --> C{Hours < absent threshold?}
    C -- Yes --> D[Absent]
    C -- No --> E{Hours < half-day threshold?}
    E -- Yes --> F[Half Day]
    E -- No --> G[Present]
```

This is exactly Ravi's week: Monday 8.0h Present, Tuesday 7.58h Present-but-late, Wednesday 2.0h Half Day.

### Step 4d: Create Attendance and link the punches

Finally, the engine writes the register and stamps each punch with the Attendance name:

```python
attendance = frappe.new_doc("Attendance")
attendance.update({"employee": employee, "status": status,
    "attendance_date": date, "working_hours": working_hours})
attendance.submit()
update_attendance_in_checkins(log_names, attendance.name)
```

**In plain words:** Create the final record with hours, late/early flags, in-time and out-time — then link every punch in the group to it. Now the punch is locked (remember Guardrail 1).

If creation fails — say a duplicate Attendance already exists — the engine does not crash. It rolls back that one group, marks those logs `skip_auto_attendance = 1`, and adds a comment on each check-in explaining why. HR can see the reason instead of guessing.

## Step 5: Absent where no punch exists

Thursday: Ravi never punched. There is no group to process, so Step 4 produces nothing. The engine has a second pass for exactly this:

```python
dates = self.get_dates_for_attendance(employee)
# dates = working days - holidays - already marked days
for date in dates:
    mark_attendance(employee, date, "Absent", self.name)
```

**In plain words:** For each assigned employee, list every date from `process_attendance_after` (or joining date, whichever is later) up to the last completed shift. Remove holidays. Remove dates that already have Attendance. Everything left gets **Absent**, with a comment: “Employee was marked Absent due to missing Employee Checkins.”

Two thoughtful details:

- It waits about a day after the shift before marking absent, giving HR a chance to enter a manual correction first.
- A **Half Day leave** record gets special handling: the leave half stays, and the other half is marked Absent if no punch appears for it.

Saturday is a holiday, so it is removed from the list. Friday already has On Leave attendance from Chapter 3, so it is removed too. Only Thursday becomes Absent. 

## Step 6: Attendance — the final register

**Attendance** in `hrms/hr/doctype/attendance/attendance.py` is the official one-day result: Present, Absent, Half Day, On Leave, or Work From Home.

It validates itself like a careful register keeper:

- Attendance date cannot be before Ravi's joining date
- No duplicate Attendance for the same employee, date and shift
- No Attendance for an overlapping shift on the same day
- Employee must be Active

Most importantly, it respects leave from the previous chapter:

```python
if leave_record:
    self.leave_type = leave_record.leave_type
    self.status = "Half Day" if is_half_day_date else "On Leave"
```

**In plain words:** If Ravi has an approved Leave Application covering this date, Attendance becomes On Leave (or Half Day on the half-day date) — even if someone tries to mark Present. Leave always wins.

And cancelling works in reverse:

```python
def on_cancel(self):
    self.unlink_attendance_from_checkins()
    # linked Employee Checkins get attendance = "" again
```

**In plain words:** Cancel the register entry, and its punches become unlinked and free for the engine to process again. Nothing is deleted; the link is simply removed.

## Step 7: Manual corrections — when real life does not fit

Devices fail. People forget. Managers approve exceptions. Two request DocTypes handle this fairly, with approval and audit — instead of HR editing records directly.

### 7a. Shift Request — “Please change my timetable”

Next week Ravi must support a product release at night. He raises a **Shift Request** for Night Shift, 22:00–06:00.

First, a simple rule from `shift_request.py`:

```python
default_shift = frappe.get_value("Employee", self.employee, "default_shift")
if self.shift_type == default_shift:
    frappe.throw(_("You can not request for your Default Shift: {0}"))
```

**In plain words:** “You already have this shift by default — there is nothing to request.”

The approver must be a real shift approver — Ravi's own `shift_request_approver` from Chapter 2, or a Department approver. Overlapping requests with overlapping timings are blocked, just like Shift Assignments.

On approval, the request creates the assignment automatically:

```python
if self.status == "Approved":
    doc = frappe.new_doc("Shift Assignment")
    doc.employee, doc.shift_type = self.employee, self.shift_type
    doc.start_date, doc.end_date = self.from_date, self.to_date
    doc.shift_request = self.name
    doc.submit()
```

**In plain words:** Approved request → real Shift Assignment appears, linked back to the request. If the request is later cancelled, its assignment is cancelled too. One source of truth, no duplicate entry by HR.

### 7b. Attendance Request — “Please correct the register”

Thursday comes back: Ravi actually worked from home but forgot to punch. He raises an **Attendance Request** in `attendance_request.py`.

Before submitting, the system shows a warnings table. It will:

- **Skip** holidays (unless “include holidays” is ticked)
- **Skip** dates already On Leave
- **Skip** dates where the status would not change
- **Overwrite** dates where Attendance already exists — with a comment explaining the change

```python
if not self.include_holidays and is_holiday(self.employee, date):
    return False
if self.has_leave_record(date):
    return False
return True
```

**In plain words:** “Should we mark attendance on this date?” Holiday? No. On leave? No. Otherwise, yes.

On submit, each date is created or updated:

```python
doc = self.get_attendance_doc(date)
status = self.get_attendance_status(date)
if doc:
    doc.db_set("status", status)
else:
    new = frappe.new_doc("Attendance")
    new.employee, new.attendance_date = self.employee, date
    new.status = status
    new.submit()
```

**In plain words:** Thursday's auto-Absent becomes Present (or Work From Home, if that was the reason), with an audit comment: “Changed status from Absent to Present via Attendance Request.” Cancelling the request cancels the Attendance records it created.

The request also validates its shift: it must be a shift actually assigned to Ravi in that period (or his default shift). If only one shift applies, it fills itself in; if several apply, Ravi must choose.

## Under the hood: step by step

1. Priya defines **Shift Type**: timings, buffers, grace periods, thresholds.
2. **Shift Assignment** (or Ravi's `default_shift`) says Morning Shift applies to Ravi.
3. Ravi punches at the gate or on mobile → **Employee Checkin** is created, `fetch_shift()` stamps it, geolocation is checked.
4. After the shift ends, the scheduler runs the engine for that Shift Type.
5. The engine groups unlinked punches by employee + shift start, calculates hours, sets late/early flags, and decides Present/Half Day/Absent.
6. It creates **Attendance** and links the punches to it.
7. For assigned employees, dates with no Attendance and no holiday are marked Absent.
8. Exceptions go through **Shift Request** (change the timetable) or **Attendance Request** (correct the register).

```mermaid
sequenceDiagram
    participant R as Ravi
    participant D as Device
    participant C as Employee Checkin
    participant E as Auto Engine
    participant A as Attendance
    R->>D: Punch 9:05 IN
    D->>C: Create check-in log
    C->>C: fetch_shift + geolocation check
    R->>D: Punch 17:05 OUT
    E->>C: Fetch unlinked logs for shift
    E->>E: Group + calculate hours
    E->>A: Create Present + link logs
```

## Recap

- **Shift Type is the timetable:** start/end, punch buffers, late/early grace periods, and Absent/Half Day thresholds. Night shifts crossing midnight are supported.
- **Shift Assignment says who + when**, with overlap protection, and falls back to the Employee's `default_shift`.
- **Employee Checkin is the turnstile punch:** from devices or mobile, stamped with its shift, blocked if duplicated, edited after linking, or too far from the shift location.
- **Auto-attendance groups punches per shift**, calculates hours (first/last or every valid pair), flags late/early, creates Attendance, links the logs, and marks Absent for working dates with no punch — skipping holidays and leave.
- **Attendance is the final register**, respecting approved leave and preventing duplicates.
- **Shift Request and Attendance Request** handle corrections fairly: approved shift changes create assignments, and attendance corrections overwrite with an audit trail.

Ravi's week is now perfectly recorded — Present, Present-but-late, Half Day, Absent-corrected, On Leave, Holiday. But payroll will ask one more question: “How much should Ravi be paid for a Half Day, and what happens for Absent or late days?” That is exactly where we go next, in [Salary Structure & Salary Slip Engine](05_salary_structure___salary_slip_engine_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)