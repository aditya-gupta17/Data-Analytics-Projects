# 📊 Budget vs Actual Report with Year-to-Date (Excel)

### 📖 Overview
A monthly budget vs actual report for a (made-up) small café, *Green Leaf Cafe*. Income and expenses come in as a list of transactions; the Report compares each line with its budget for the chosen month and for the year to date, and marks every line **Favourable** or **Unfavourable**. A profit-by-month table and chart show where the year went off track.
*All data is made up (144 transactions, April–September 2026), for demonstration only.*

### 🧩 How it works
1. **Budget**: 11 lines (3 income, 8 expenses) with a budget for each month, April to September. Change a figure here and the Report updates.
2. **Transactions** (table): Date, Line, Description, Amount. The Line uses a dropdown from the Budget sheet, and **Type** (Income / Expense) is looked up with `XLOOKUP` (it shows *Unknown* if a line isn't in the budget).
3. **Report**: pick a month in the yellow cell, and for every line:
   - **Budget** for that month: `XLOOKUP` inside `XLOOKUP` (find the month's column, then the line's row)
   - **Actual**: `SUMIFS(Amount, Line, this line, Date, ">="&month start, Date, "<="&EOMONTH(month, 0))`
   - **Variance** = Actual − Budget, and **Var %**
   - **Result**: for income, at or above budget is *Favourable*; for expenses, at or below budget is *Favourable*
   - The same again for the **year to date** (April up to the chosen month), with `SUMPRODUCT` for the budget
   - Totals for income, expenses, **net profit** and **profit margin**
4. **Profit by month**: budget vs actual profit for each month, a column chart, and a **Checks** section.

### ✅ Result (September 2026)
- Net profit **₹49,540** against a budget of ₹1,03,000 (**−51.9%**); margin 10.2% vs 20.4% planned
- Main reasons: food sales ₹21,700 below budget (−7%) and ingredients ₹18,600 over budget (+12%)
- Bright spot: catering orders ₹9,000 above budget (+15%)
- Year to date (Apr–Sep): profit ₹4,46,180 vs ₹5,24,000 budget (−₹77,820). April and May beat the budget; June to September fell short.
- Checks: YTD actual = transactions up to September ✅ · 0 unknown lines ✅ · month budget = Budget sheet ✅ · profit by month = all income − all expenses ✅
- Tested: switching to April → profit ₹1,10,880 vs ₹97,000, *Favourable*; adding a transaction with a line that isn't in the budget → *Unknown line* shows CHECK

### 🧪 Try it yourself
1. Download `budget-vs-actual.xlsx`
2. On **Report**, change the month in the yellow cell and watch both sections, the totals and the checks update
3. On **Transactions**, add a row at the bottom (pick the Line from the dropdown) and see it appear in the Report
4. On **Budget**, change a figure and see the variance change

### 💡 Skills Demonstrated
Excel Tables · SUMIFS with date ranges · EOMONTH · XLOOKUP (nested) · SUMPRODUCT · IF logic for favourable / unfavourable · Data validation (dropdowns) · Conditional formatting · Charts · Indian number format (₹4,46,180) · Self-checks

### 🖼️ Project Preview
#### Report (September)
![Report](./Report.png)

#### Transactions table
![Transactions](./Transactions.png)

#### Budget
![Budget](./Budget.png)

### 📁 Files
- [`budget-vs-actual.xlsx`](./budget-vs-actual.xlsx): sheets Report, Transactions, Budget
- Screenshots: Report.png, Transactions.png, Budget.png
