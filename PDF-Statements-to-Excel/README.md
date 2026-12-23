# 📄 PDF Bank Statements to Excel: Two Years, Sorted and Checked (Power Query)

### 📖 Overview
A folder of PDF statements goes in; one clean Excel table and a two-year income and cost report come out. The example is a small (made-up) print shop, *Juniper Print Studio*, with one checking account and one business card, 2023 and 2024. No accounting software needed.
The point is not only to copy the numbers out of the PDFs, but to **prove that nothing was lost on the way**, and to ask the owner about anything the statements can't answer.
*The shop, the banks and all 49 PDFs are made up, for demonstration only. This is a record-keeping tool, not tax or accounting advice.*

### 🧩 How it works
1. **Power Query reads every PDF in the `statements` folder.** The two layouts are different, and each has its own steps:
   - *Checking account*: separate withdrawal and deposit columns, descriptions over two lines, tables that run on to a second page
   - *Business card*: one amount column where `CR` means money back, two date columns, a period from the 18th to the 17th
2. **Statement lines have no year** (`04/15`, `Jul 18`). The year comes from the statement period, so a card statement from 18 December to 17 January is dated correctly.
3. **Statements** sheet, one line per PDF:
   - *Adds up?* opening balance + money in - money out = closing balance
   - *Same as printed?* the lines read = the totals printed on the statement
   - *Follows the one before?* starts at the balance where the last one ended, so a missing statement shows up
   - The same statement saved twice is counted once
4. **Scanned PDF?** A scan is a photo with no text inside, so Excel can't read it. The workbook says so. Type it once on the **Typed** sheet and it gets the same checks as the rest.
5. **Rules** sheet: keyword → payee and category. Change a rule and every line follows.
6. **Regular payments**: found from the pattern of payments (same amount, price changed, once a year, every 3 months).
7. **Questions**: missing statements, the same charge twice on one day, and payments the statement doesn't explain. Nothing is guessed, and the report says **Not final** until they are answered.
8. Card payments and owner withdrawals are kept out of the costs, so card purchases are not counted twice.

### ✅ Result
- 49 PDFs read: 48 statements counted, 1 extra copy left out, 1 scan typed by hand
- **894 lines in one table. I compared every line with the data the PDFs were made from: date, description and amount, 894 of 894 match**
- 2023: income $224,918, costs $159,153. 2024: income $239,992, costs $162,873
- Marked **Not final**: 1 card statement (Aug 2024) is missing, and 35 lines need the owner's answer
- From the balances around the gap, the workbook works out that about $840.94 of card purchases are missing. The missing statement does say $840.94
- 5 of 7 checks are OK. The other 2 say CHECK, both because of the missing statement
- Price changes found: rent $2,850 to $2,965, internet $89 to $94, design software $54.99 to $64.99, web hosting $189 to $219 a year
- Tested on copies:
  - Adding the missing statement and refreshing turned all 7 checks to OK (907 lines)
  - Answering every question as well changed the banner to "Complete"
  - Typing one rent payment as $2,580 instead of $2,850 made that statement say CHECK, by $270
  - A PDF from an unknown bank and a broken file were both listed as "Not read", and the other statements still loaded
  - Taking the typed lines away listed the scan as "Scanned: type it on Typed"
  - A category typed wrong in a rule was caught by the checks
  - All 46 yearly category totals match a separate recount from the original data
  - Starting the report in July instead of January showed a mistake in my yearly totals. I fixed it and ran every test again

### ⚠️ Limits
- It reads these two layouts. Another bank's PDF needs its own steps in Power Query (the workbook lists it as "Layout not known" until then).
- It reads PDFs downloaded from a bank, not scans.
- Loan payments are not split into interest and principal, because the bank statement doesn't show the split.

### 🧪 Try it yourself
You need Excel for Windows with *Data > Get Data > From File > From PDF*.
1. Download `pdf-statements-to-excel.xlsx` and `statements.zip`. Unzip it so that the `statements` folder sits next to the workbook
2. Open the workbook and click *Enable Editing* and *Enable Content*, then **Data > Refresh All** (about a minute). If Excel asks about privacy levels, choose to ignore them for this file: it only reads your own folder
3. On **Rules**, change *FITLIFE GYM* from "Ask the owner" to "Owner withdrawals" and watch the Questions sheet

### 💡 Skills Demonstrated
Power Query (PDF and folder import, custom functions in M, error handling) · Data cleaning · Bank reconciliation · XLOOKUP / SEARCH keyword rules · LET · FILTER / UNIQUE / SORTBY / SEQUENCE · SUMIFS / COUNTIFS · Conditional formatting · Self-checks

### 🖼️ Project Preview
#### Summary
![Summary](./Summary.png)

#### Transactions (first 40 lines)
![Transactions](./Transactions.png)

#### Statements (part of the list)
![Statements](./Statements.png)

#### Questions for the owner
![Questions](./Questions.png)

#### Regular payments
![Regular payments](./Regular-payments.png)

#### By month
![By month](./By-month.png)

### 📁 Files
- [`pdf-statements-to-excel.xlsx`](./pdf-statements-to-excel.xlsx): sheets Summary, By month, Transactions, Statements, Questions, Recurring, Rules, Typed, Settings
- [`statements.zip`](./statements.zip): the 49 made-up PDF statements
- [Sample checking statement](./Sample-checking-statement.pdf) and [sample card statement](./Sample-card-statement.pdf): two of the PDFs, to see the layouts
