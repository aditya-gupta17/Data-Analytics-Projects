# 💵 Petty Cash Book with Running Balance and Cash Count (Excel)

### 📖 Overview
A petty cash book for a (made-up) small office, *Greenfield Interiors*. Every voucher goes in as one row. The sheet keeps a running balance, warns when cash is running low, and gives a monthly summary by category. A cash-count box checks that the cash in the box matches the book.
*All data is made up (38 vouchers, November–December 2026), for demonstration only.*

### 🧩 How it works
1. **Cash Book** (Excel table): Date, Voucher, Description, Category (dropdown), Cash In, Cash Out, Balance.
   - **Balance** is a running total from the top of the table down to this row:
     `= Opening + SUM(Cash In from the header to this row) − SUM(Cash Out from the header to this row)`
     Because the range always runs down to the current row, the formula works for every new row added to the table.
   - The balance turns **amber** below the alert level (₹2,000) and **red** below zero.
   - Data validation: categories come from a list, and amounts can't be negative.
2. **Summary**: pick a month from the dropdown:
   - **Opening balance** for the month = opening + all cash in before the month − all cash out before the month (`SUMIFS` with `"<"&month`)
   - **Cash in**, **total spent** and **vouchers** for the month (`SUMIFS` / `COUNTIFS` between the month start and `EOMONTH`)
   - **Closing balance** = opening + cash in − spent
   - **Spent by category** with share %, and a bar chart
3. **Cash count**: type how many ₹500, ₹200, ₹100… notes are in the box. The sheet compares the counted cash with the book balance.
4. **Checks**: cash count = book balance · no unknown category · no row with both Cash In and Cash Out · no missing date, category or amount · balance never below zero · no duplicate voucher numbers · category total = total spent.

### ✅ Result
- **November**: opening ₹7,000, spent ₹7,795, topped up ₹5,565 on 20 Nov, closing **₹4,770**. Biggest spend: Tea & Snacks ₹2,440 (31%), Stationery ₹1,940 (25%).
- The top-up equals what had been spent (₹5,565), so the box went back to its ₹7,000 float. This is how an *imprest* petty cash system works.
- The balance went amber (below ₹2,000) on 18 Nov, two days before the top-up.
- **December (to 8 Dec)**: spent ₹2,460, closing **₹2,310**, and the cash count matches (difference ₹0).
- All 7 checks OK.
- Tested: one ₹10 coin missing from the count → CHECK; a row with category "Snacks" (not in the list) → CHECK; a row with both cash in and cash out → CHECK; a ₹3,000 spend → balance −₹690 in red and CHECK.

### 🧪 Try it yourself
1. Download `petty-cash-book.xlsx`
2. On **Cash Book**, add a voucher at the bottom of the table and watch the balance and the Summary update
3. On **Summary**, switch the month between Nov and Dec
4. Change a note count in the cash count box and see the check turn red

### 💡 Skills Demonstrated
Excel Tables · Running balance with an expanding range · SUMIFS / COUNTIFS with date ranges · EOMONTH · Data validation · Conditional formatting · Charts · Self-checks · Indian ₹ format

### 🖼️ Project Preview
#### Cash Book
![Cash Book](./CashBook.png)

#### Summary, cash count and checks
![Summary](./Summary.png)

### 📁 Files
- [`petty-cash-book.xlsx`](./petty-cash-book.xlsx): sheets Cash Book, Summary, Lists
- Screenshots: CashBook.png, Summary.png
