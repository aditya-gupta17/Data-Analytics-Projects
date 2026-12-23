# 🏦 Bank Statement to Monthly Expense Report with Power Query (Excel)

> **All data is made up**, for demonstration only. "Sharma Electricals" is not a real business.

## 📖 The problem
A small shop owner downloads the bank statement as a CSV every month. The files are messy:
- Bank header lines (account name, period) sit above the real columns
- An OPENING BALANCE line at the top, a blank line, a TOTAL line and a "computer generated" footer at the bottom
- Amounts are text with Indian commas (`"2,64,469.00"`), dates are `dd/mm/yyyy` text
- Narrations like `UPI/DR/412559/sri sai TEA stall/SBI/srisai@oksbi/Payment` hide the payee and have extra spaces
- Downloads overlap: the November file repeats 29–31 October, so a simple copy-paste double counts those days

The owner wants to know every month: **how much came in, how much went out, on what, and to whom**, without retyping anything.

## ✅ The solution
Save each statement CSV in one folder → **Data > Refresh All**. Power Query does the rest:

| Step (Power Query) | What it does |
|---|---|
| **Raw** | Reads every CSV in the folder, skips the bank header lines, keeps the file name and line number |
| **Parsed** | Removes blank, TOTAL and footer lines; turns text amounts and `dd/mm/yyyy` dates into real numbers and dates |
| **StatementCheck** | For each file: opening balance + money in − money out must equal the closing balance the bank printed |
| **Transactions** | Removes the overlap rows (same Ref No, date, amounts **and running balance**, so two genuine same-day, same-amount payments stay separate. One exception to check by eye: with **no** Ref No, if the same amount also goes out in between, the balance can match again), pulls out the payee and payment mode (UPI, NEFT, IMPS, card, ATM…), and gives each row a category from a **rules table the owner can edit** |

The **Report** sheet (formulas) has a month picker and compares the month with the one before it:
- Money in, money out, net, number of transactions, rows to review (▲ ▼ changes)
- Money in by type (UPI customers, card settlement, cash deposits)
- Spend by category, with data bars and change vs last month
- Top 8 payees
- A "to review" list of rows no rule could categorise. Add a keyword on **Rules** and refresh, and they're sorted.
- A money in vs money out chart by month
- **6 checks** (all OK)

## 📊 Results (November 2026 vs October)
- **220** statement rows read from 3 files → **7 overlap rows removed** → **213** clean transactions
- All **3 statements tie** to the bank's closing balance
- Money in **₹2,89,327** (▼ 2%), money out **₹2,02,898** (▲ 14%), net **₹86,429** (▼ ₹30,522)
- Biggest spend: stock purchase **₹94,000** (▲ 15%), then salaries ₹37,000 and rent ₹28,000
- **2** November rows to review (a personal UPI payment and a new trader), **4** across all months

## 🧪 Tests (on a copy)
| Test | Result |
|---|---|
| Drop a new download (16–18 Dec) in the folder + Refresh | 218 rows, all 4 files tie, December updates |
| Save the December file twice by mistake + Refresh | Still 213 rows: 58 overlap rows removed, nothing double counted |
| Add rules `MOHAN DAS` → Staff advance, `BRIGHT LED` → Stock purchase + Refresh | Review list drops to 1 row |
| Edit one October deposit so the file no longer ties | Statement check shows **CHECK** for that file |
| Pick October (no September data) | Change column shows "-", checks OK |
| Two genuine same-day, same-vendor, same-amount payments (different Ref No) + two same-day ₹1,200 cash deposits with **no** Ref No, and the November file saved twice (added 22 Dec, from a LinkedIn question) | All 4 kept, the repeated file's copies removed. Before the fix the no-Ref-No pair was merged into 1, so the repeat check now also compares the running balance |

## 💡 Skills
Power Query (From Folder, custom function per file, skip header rows, text-to-number with culture, de-duplication, group-by, keyword rules lookup) · Excel Tables · SUMIFS / COUNTIFS · FILTER / SORTBY / UNIQUE / LET · Month picker with data validation · Conditional formatting · Charts with dynamic ranges · Self-checks

## 📁 Files
- `bank-statement-report.xlsx`: the report
- `statements/`: the 3 sample statement CSVs
- To try it: put the CSVs in a folder, change the folder path on the **Settings** sheet, then Data > Refresh All

## 🖼️ Screenshots
**Report**
![Report](Report.png)

**Raw lines from the bank (before cleaning)**
![Raw statement lines](Raw-statement-lines.png)

**Clean transactions (after Power Query)**
![Clean transactions](Clean-transactions.png)

**Does each statement tie?**
![Statement checks](Statement-checks.png)

**Category rules the owner can edit**
![Rules](Rules.png)

---
👤 Aditya Kumar Gupta
