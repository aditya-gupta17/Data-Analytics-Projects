# 🗓️ Monthly Attendance Tracker with 75% Alerts (Excel)

### 📖 Overview
A monthly attendance sheet for a (made-up) tuition centre, *Bright Minds Tuition*: 12 students, November 2026. Each day gets P, A or L from a dropdown, Sundays grey out by themselves, and every student's row turns red when attendance drops below 75%. A Summary sheet shows the class picture and a set of checks so nothing is left unmarked.
*All data is made up, for demonstration only.*

### 🧩 How it works
1. **Attendance**: one row per student, one column per day.
   - The dates and weekday names come from one cell (*Month starts on*), so the sheet works for any month
   - P / A / L dropdown (data validation); Sundays are greyed by conditional formatting
   - **Working days** = days that aren't Sunday: `COUNTIF(weekdays, "<>Sun")` → 25
   - Present, Absent, Leave with `COUNTIF`; **Unmarked** = working days − (P + A + L)
   - **% Present** = Present ÷ working days (`$B$3`, fixed with $ so every row uses the same cell)
   - **Status**: `IF(% < 75%, "Below 75%", "OK")`, and the whole row turns red
   - Bottom row: students present each day
2. **Summary**: students, working days, average attendance, students below 75%, total absences and leaves, lowest attendance (`XLOOKUP` of the minimum), a chart of students present each day, and **Checks**.

### ✅ Result (November 2026)
- 25 working days, average attendance **87.0%**
- **2 students below 75%**: Sourav Paul (68%) and Imran Ali (72%)
- 28 absences and 11 leaves in total
- Checks: 0 unmarked working days ✅ · present + absent + leave = 12 × 25 = 300 ✅ · 0 marks on Sundays ✅
- Tested: clearing one mark → *Unmarked* shows CHECK; typing a mark on a Sunday → *Marks on Sundays* shows CHECK

### 🧪 Try it yourself
1. Download `attendance-tracker.xlsx`
2. Change a student's P to A and watch their % and status update
3. Change *Month starts on* to another month: the dates, weekdays and grey Sundays move by themselves (clear the old marks first)

### 💡 Skills Demonstrated
Data validation (dropdowns) · COUNTIF · IF · XLOOKUP · SUMPRODUCT · TEXT for weekday names · Absolute references ($) · Conditional formatting (grey Sundays, red rows) · Charts · Self-checks

### 🖼️ Project Preview
#### Attendance sheet
![Attendance](./Attendance.png)

#### Summary and checks
![Summary](./Summary.png)

### 📁 Files
- [`attendance-tracker.xlsx`](./attendance-tracker.xlsx): sheets Attendance, Summary
- Screenshots: Attendance.png, Summary.png
