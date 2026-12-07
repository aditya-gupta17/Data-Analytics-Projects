# 🎓 Student Marks Report with Grades, Pass/Fail and Rank (Excel)

### 📖 Overview
A marks report for a (made-up) coaching centre, *Sunrise Coaching Centre*: 20 students, 5 subjects, half-yearly exam. Type the marks and the sheet works out each student's total, percentage, grade, pass/fail result and class rank. A Summary sheet shows the pass rate, the top 3, a subject-by-subject analysis, the grade spread and a chart.
*All names and marks are made up, for demonstration only.*

### 🧩 How it works
1. **Grades**: a small table of grade cut-offs (0% = E, 33% = D, 45% = C, 60% = B, 75% = A, 90% = A+) and the **pass mark** for each subject (33). Change them here and every grade and result updates.
2. **Marks**: one row per student, marks out of 100 in the yellow cells (data validation allows only whole numbers 0–100).
   - **Total** = `SUM` of the 5 subjects, **%** = Total / 500
   - **Grade**: `XLOOKUP(%, cut-offs, grades, , -1)`. The `-1` means "exact match or the next smaller one", so 82.6% falls in the 75% band = A
   - **Result**: `IF(COUNTIF(subjects, "<"&pass mark)=0, "Pass", "Fail")`, so a student must pass **every** subject, not just the average
   - **Rank**: `RANK.EQ(Total, all totals)`; equal totals share a rank
   - Marks below the pass mark turn red (conditional formatting)
3. **Summary**:
   - Students, passed, failed, pass rate, class average and highest % (`COUNTIF`, `AVERAGE`, `MAX`)
   - **Top 3**: `LARGE` finds the 1st, 2nd and 3rd highest totals, and `XLOOKUP` finds the name
   - **By subject**: average, highest, lowest, how many are below the pass mark, and the top scorer
   - **Grades** count with `COUNTIF`, and a chart of subject averages
   - **Checks** section

### ✅ Result
- 18 of 20 passed (**90%**); class average **72.3%**
- Top 3: Ananya Das 459 (91.8%), Diya Banerjee 455, Tanvi Kulkarni 454
- Weakest subject: English (average 70.1); Maths and Science each have 1 mark below 33
- Kabir Singh has 41.2% (grade D) but **fails**, because Maths is 29. The result checks every subject, not only the total.
- Checks: passed + failed = students ✅ · grade counts = students ✅ · 0 blank or invalid marks ✅ · 0 duplicate roll numbers ✅ · no tie in the Top 3 ✅
- Tested: a blank mark → CHECK; Rohan's Maths 38 → 30 → he fails and "failed" becomes 3; pass mark 33 → 40 → pass rate drops to 85%; a tie for 2nd place → the Top 3 shows the same name twice and the tie check shows CHECK

### 🧪 Try it yourself
1. Download `student-marks-report.xlsx`
2. On **Marks**, change a few marks and watch the total, grade, result and rank update
3. On **Grades**, change the pass mark or a cut-off and see the results and the Summary change
4. Try typing 105 or a letter in a mark cell: the sheet won't accept it

### 💡 Skills Demonstrated
SUM · AVERAGE / MAX / MIN · XLOOKUP with approximate match (grade bands) · COUNTIF · IF · RANK.EQ · LARGE · Data validation · Conditional formatting · Charts · Frozen panes · Self-checks

### 🖼️ Project Preview
#### Marks
![Marks](./Marks.png)

#### Summary
![Summary](./Summary.png)

#### Grade table
![Grades](./Grades.png)

### 📁 Files
- [`student-marks-report.xlsx`](./student-marks-report.xlsx): sheets Marks, Summary, Grades
- Screenshots: Marks.png, Summary.png, Grades.png
