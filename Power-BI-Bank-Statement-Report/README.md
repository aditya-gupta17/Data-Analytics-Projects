# 📊 Bank Statement Report in Power BI (Power Query + DAX)

> **All data is made up**, for demonstration only. "Sharma Electricals" is not a real business.

The same messy bank-statement CSVs as the [Excel version](../Bank-Statement-Report), rebuilt in **Power BI Desktop**: one model, a month slicer, time-intelligence measures, and a page that proves every statement ties to the bank.

## 🧩 How it works
**Power Query** (same cleaning as the Excel version):
- `DataFolder` parameter → reads every CSV in `statements\`, skips the bank header lines, keeps file name and line number
- Removes blank, TOTAL and footer lines; turns `"2,64,469.00"` text and `dd/mm/yyyy` dates into numbers and dates
- Removes rows repeated in overlapping downloads (same Ref No, date, amount and running balance; the balance keeps two genuine same-day, same-amount payments apart when the bank leaves the Ref No blank, except in the rare case where the same amount also goes out in between and the balance matches again)
- Pulls out payee and payment mode from the narration; gives each row a category from `rules.csv` (keyword → category, editable)
- `StatementCheck` table: per file, opening + money in − money out vs the closing balance the bank printed

**Model:** `Transactions` (many) → `Calendar` (one) on Date. Calendar is built from the data's first and last month.

**DAX measures (examples):**
```DAX
Money In = CALCULATE ( SUM ( Transactions[Amount] ), Transactions[Direction] = "In" )
Money In Last Month = CALCULATE ( [Money In], PREVIOUSMONTH ( 'Calendar'[Date] ), REMOVEFILTERS ( 'Calendar' ) )
Money In vs Last Month = DIVIDE ( [Money In] - [Money In Last Month], [Money In Last Month] )
Rows to Review = CALCULATE ( COUNTROWS ( Transactions ), Transactions[Category] = "Uncategorised" ) + 0
Money In (all months) = CALCULATE ( [Money In], REMOVEFILTERS ( 'Calendar' ) )   -- trend chart ignores the month slicer
Statements Tie = VAR ok = COUNTROWS ( FILTER ( StatementCheck, StatementCheck[Status] = "OK" ) )
                 RETURN ok & " of " & COUNTROWS ( StatementCheck )
```

**Pages:**
1. **Monthly report:** month slicer · money in / out / net / transactions / rows to review / statements tie · change vs last month · spend by category · money in vs out by month · top payees · rows to review
2. **Statement checks:** the tie-out table per file + all clean transactions

## 📊 Results (November 2026), checked against the Excel version
| | Power BI | Excel version |
|---|---|---|
| Money in | ₹2,89,327 | ₹2,89,327 |
| Money out | ₹2,02,898 | ₹2,02,898 |
| Net | ₹86,429 | ₹86,429 |
| Transactions | 85 | 85 |
| Change vs October | in −2.1%, out +13.7% | in ▼2%, out ▲14% |
| Rows to review | 2 | 2 |
| Statements that tie | 3 of 3 (difference 0.00) | 3 of 3 |

## 🧪 Try it
1. Download `Bank-Statement-Report.pbix`, the [statements](../Bank-Statement-Report/statements) and `rules.csv` into one folder (`statements\` + `rules.csv`)
2. In Power BI Desktop: Transform data → Edit parameters → set **DataFolder** to that folder → Refresh
3. Pick a month; add a keyword to `rules.csv` and refresh to clear the review list

## 💡 Skills
Power BI Desktop · Power Query (folder import, custom function, parameters, de-duplication, group-by, keyword rules) · Data modelling (star schema, date table) · DAX (CALCULATE, time intelligence, DIVIDE, REMOVEFILTERS, VAR) · Report design · Reconciliation checks

## 🖼️ Screenshots
**Monthly report**
![Report](Report.png)

**Statement checks**
![Statement checks](Statement-checks.png)

---
👤 Aditya Kumar Gupta
