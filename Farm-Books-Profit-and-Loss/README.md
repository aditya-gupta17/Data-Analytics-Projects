# 🌾 Farm Books: Bank Records to Profit & Loss and a 12-Month Plan (Excel)

### 📖 Overview
A bookkeeping workbook for a small (made-up) farm, *Cedar Fork Farm*, that sells vegetables, eggs and hay. A year of bank entries goes in; a monthly **profit and loss statement**, a bank reconciliation and a **12-month plan** come out. It also answers the question owners ask most: **"If the farm made a profit, why is there less money in the bank?"**
*The farm, the shops and all 278 entries are made up, for demonstration only. This is a record-keeping tool, not tax or accounting advice.*

### 🧩 How it works
1. **Settings**: first month, opening bank balance, the lowest balance the owner is comfortable with, and the size from which a receipt is needed. The category list says what each category is: **Income**, **Expense** or **Not profit** (equipment, loan principal, the owner's own money). It also holds the plan's % change for each category and next year's one-off items.
2. **Transactions** (Excel table): date, description, money in, money out, category, part of the farm, receipt. Grey columns work out the month, the type and a **status**:
   - *Entered twice - left out*: same date, description and amount as an earlier row
   - *Keep both?* = Yes: for two real sales that look the same (two egg deliveries on one day)
   - *Needs a category* / *Category not in list*
   - *No receipt*: a cost at or above the limit marked as having no receipt
3. **Bank**: type the closing balance from each month's statement; the sheet shows which month does not match and by how much.
4. **Profit & loss**: 12 months, 5 income and 13 expense lines. Equipment, loan principal and owner money are shown **below** the profit, so the sheet runs from profit all the way to the bank balance.
5. **Plan**: next 12 months = same month last year × (1 + the change in Settings) + one-off items, with a status for each month (OK · Tight · Overdrawn).
6. **Summary**:
   - Pick any range of months
   - **Why the bank did not move like the profit**, line by line
   - **Which part of the farm makes the money**: income less its own costs, with shared costs shown separately, not split by guesswork
   - Biggest costs, entries the owner should look at, and 7 checks
   - A note next to the profit when it is **not final** because entries still need a category

### ✅ Result (Dec 2025 to Nov 2026)
- Income **$85,559**, expenses **$70,038**, profit **$15,522** (18.1%), before depreciation and tax
- The bank balance still **fell by $9,355**: owner withdrawals $12,000, equipment $10,750 and loan principal $5,183 are not costs in the P&L, but they do leave the bank (the owner also put in $4,000, and $944 of entries have no category yet)
- The profit is marked **not final**: 4 entries need a category
- Vegetables leave $31,478 after their own costs, hay $4,330 and eggs $3,288; shared costs are $23,840
- 6 of 12 months run at a loss (December to May); June to November make up for it
- **Plan:** profit $18,523, but the bank is overdrawn in May and June 2027 (lowest **-$2,844**), because spring costs come before the sales
- Caught: a diesel delivery typed twice ($587.83), 3 entries with no category, 1 mistyped category, and 4 costs with no receipt
- All 7 checks OK, and all 12 months match the bank statement
- Tested on a copy:
  - Filling the 4 categories moved the profit to $14,577; the bank balance did not change
  - Counting the double diesel entry made the bank check fail in July, by exactly $587.83
  - Typing $1,480 instead of $1,840 in April made the bank check fail from April, by $360
  - Leaving out one of the two real egg deliveries made the bank check fail in June, by $285
  - Choosing June to August gave a profit of $18,677, and the checks stayed OK
  - Putting the equipment under repairs cut the profit by $6,800; the bank balance did not change
  - Moving the irrigation pump from May to August raised the lowest planned balance to -$444; adding $6,000 of owner money in April as well kept every month above $5,000
  - Raising the receipt limit to $1,000 shortened the list from 9 entries to 7
  - A cost with no part of the farm, and an entry dated outside the year, each made a check say CHECK

### 🧪 Try it yourself
1. Download `farm-books-profit-loss.xlsx`
2. On **Transactions**, give *Check 1187* a category and watch the profit and the "not final" note change
3. On **Summary**, change *From month* and *To month*
4. On **Settings**, move the irrigation pump to August and look at the plan chart

### 💡 Skills Demonstrated
Excel Tables · Named inputs · SUMIFS / COUNTIFS (including a running duplicate check) · XLOOKUP · LET · FILTER / SORTBY / SEQUENCE · MMULT · Bank reconciliation · Profit-to-cash bridge · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Summary
![Summary](./Summary.png)

#### Profit and loss by month
![Profit and loss](./Profit-and-loss.png)

#### Plan for the next 12 months
![Plan](./Plan.png)

#### Transactions (15 June to 21 July)
![Transactions](./Transactions.png)

### 📁 Files
- [`farm-books-profit-loss.xlsx`](./farm-books-profit-loss.xlsx): sheets Summary, Profit & loss, Transactions, Plan, Bank, Settings
