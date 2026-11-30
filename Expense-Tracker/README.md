# 💸 Monthly Expense Tracker with Budget Alerts (Excel)

### 📖 Overview
A simple expense tracker for a (made-up) small shop, *Sharma Stationery*. Every expense goes into one table with dropdowns. A Summary sheet shows the chosen month's spending by category against the budget, turns a row red when a category goes over budget, and keeps a month-by-month total.
*All data is made up (55 expenses, September–November 2026), for demonstration only.*

### 🧩 How it works
1. **Expenses** (table): Date, Category, Description, Payment Mode, Amount. Category and Payment Mode use dropdowns, so spelling can't drift. A helper column makes the Month (`TEXT([@Date],"mmm-yyyy")`).
2. **Categories** (table): 8 categories with a monthly budget each. Change a budget here and the Summary updates.
3. **Summary**: pick a month from the dropdown, and for every category:
   - Budget with `XLOOKUP`
   - Spent with `SUMIFS(Amount, Category, Month)`
   - Remaining and % used (with data bars)
   - **Red row** when Spent > Budget (conditional formatting)
4. A **chart** of Spent vs Budget for the chosen month, a **month-by-month** table, and a **Checks** section.

### ✅ Result (November 2026)
- Spent ₹85,330 of an ₹89,200 budget (96%)
- **2 categories over budget:** Transport (₹3,160 of ₹3,000) and Repairs (₹3,850 of ₹2,000, after a ₹3,200 fridge repair)
- By month: Sep ₹90,330 (₹1,130 over budget) · Oct ₹88,110 · Nov ₹85,330
- Checks: summary total = this month's expenses ✅ · 3 months total = all expenses (₹2,63,770) ✅ · 0 unknown categories ✅

### 🧪 Try it yourself
1. Download `expense-tracker.xlsx`
2. On **Expenses**, add a row at the bottom (pick a category from the dropdown)
3. On **Summary**, change the month in the yellow cell and watch the table, chart and checks update

### 💡 Skills Demonstrated
Excel Tables · Data validation (dropdowns) · SUMIFS · XLOOKUP · TEXT for months · Conditional formatting (red rows, data bars) · Charts · Indian number format (₹2,63,770) · Self-checks

### 🖼️ Project Preview
#### Summary (November)
![Summary](./Summary.png)

#### Expenses table
![Expenses](./Expenses.png)

#### Categories and budgets
![Categories](./Categories.png)

### 📁 Files
- [`expense-tracker.xlsx`](./expense-tracker.xlsx): sheets Summary, Expenses, Categories
- Screenshots: Summary.png, Expenses.png, Categories.png
