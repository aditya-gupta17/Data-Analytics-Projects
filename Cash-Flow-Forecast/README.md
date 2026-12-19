# 💰 13-Week Cash Flow Forecast with Scenarios (Excel)

### 📖 Overview
A week-by-week bank balance forecast for the next 13 weeks for a (made-up) small factory, *Neelgiri Packaging Works*. It answers the owner's real question: **"Will we have enough money in the bank every week, and if not, when and how much short?"** Money in comes from customer invoices already raised (paid on the customer's usual timing, not just the due date) and expected new orders; money out comes from supplier bills, planned purchases, salaries, rent, the loan EMI, utilities and one-off payments. A scenario picker shows what happens if customers pay late.
*All companies, numbers and invoices are made up (10 customers, 6 suppliers, 18 open invoices, 41 expected orders, 10 open bills, 25 planned purchases), for demonstration only.*

### 🧩 How it works
1. **Settings**: start date (a Monday), opening bank balance, minimum cash buffer, how overdue and doubtful invoices are treated, and the scenarios (extra days customers take to pay, share of new orders lost). Customer and supplier lists with credit days and each customer's **usual delay** (how many days after the due date they normally pay).
2. **Receivables** (Excel table): open customer invoices. Grey columns work out:
   - **Expected receipt**: due date + the customer's usual delay + the scenario's extra delay; an invoice already later than usual is expected 14 days after the start, after a follow-up
   - **Status**: In forecast · After week 13 · Doubtful (over 90 days overdue, left out) · Duplicate (left out)
   - **Week** (1–13) and an **Issue** flag for a customer name that is not in the list
3. **New orders**: sales expected in the coming weeks; the scenario can cut them and delay the payment.
4. **Payables** and **Planned purchases**: supplier bills already received and bills expected, paid on their due date. Mark a bill **Pay later = Yes** if the supplier agrees to wait (15 days by default). Duplicate bills are left out.
5. **Fixed costs**: monthly costs paid on a set day (salaries on the 1st, rent on the 5th, EMI on the 10th...). One `LET` formula finds which week each payment day falls in, including weeks that cross into the next month.
6. **One-offs**: machine advances, insurance, bonus, scrap sale.
7. **Forecast**: 13 weekly columns: opening balance, money in, money out, net cash flow, closing balance, and a status for each week (OK · Below buffer · Overdrawn).
8. **Summary**:
   - Pick a scenario (Base · Slow collections · Worst case)
   - Key numbers: closing balance after 13 weeks, the lowest balance and its week, weeks below the buffer, extra cash needed
   - Chart of the weekly bank balance against the buffer
   - **All three scenarios side by side**, using an Excel what-if **data table**, so the comparison is always live
   - **Chase these overdue invoices first**, biggest first
   - **Entries to check**: doubtful invoices, unknown customer names, duplicate invoices and bills
   - **7 checks**: every invoice, order, bill and planned purchase is either in the forecast or explained; closing = opening + in − out; each week opens with last week's closing; no fixed cost with an unknown category

### ✅ Result (forecast from 21 Dec 2026 to 21 Mar 2027)
- **Base case:** opening ₹3,40,000, closing ₹15,48,800 after 13 weeks (money in ₹52,09,600, money out ₹40,00,800)
- **But one tight week:** the week of 11 Jan drops to **₹1,44,600**, below the ₹2,00,000 buffer (₹55,400 short), because a ₹3,20,000 film bill, a ₹1,50,000 machine-parts advance and a ₹60,000 bonus fall in the same week
- **If customers pay 15 days later than usual:** the account is **overdrawn by up to ₹6,05,200** and below the buffer in 12 of 13 weeks
- **Worst case** (30 days later and 20% fewer new orders): lowest −₹11,42,700
- ₹9,85,300 of overdue invoices are in the forecast; the chase list puts the biggest first
- Left out and listed for checking: a ₹1,85,000 invoice 100 days overdue (doubtful), a duplicate customer invoice (₹56,000), a supplier bill entered twice (₹52,600), and a customer name typed differently
- All 7 checks OK
- Tested on a copy:
  - Marking the big film bill "Pay later" moved it to 1 Feb, and no week fell below the buffer
  - "Slow collections" made the balance go below zero
  - Fixing the customer name cleared the issue; deleting the duplicate invoice changed no totals (it was already left out)
  - Adding ₹1,00,000 to the opening balance moved every week by ₹1,00,000
  - A ₹2,00,000 advance on 12 Jan fixed the tight week
  - A fixed cost with an unknown category made a check say CHECK
  - Raising the doubtful limit to 200 days brought the old invoice back into week 3
  - A late new order went to "After week 13" and the checks stayed OK

### 🧪 Try it yourself
1. Download `cash-flow-forecast.xlsx`
2. On **Summary**, change the scenario to *Slow collections* and watch the chart and the weekly status
3. On **Payables**, set **Pay later?** to *Yes* for VP/0981: the week of 11 Jan goes back above the buffer
4. On **Settings**, change the opening balance or the buffer

### 💡 Skills Demonstrated
Excel Tables · Named inputs · XLOOKUP · SUMIFS / COUNTIFS (including a running duplicate check) · LET with array maths · FILTER / SORTBY / SEQUENCE / CHOOSE · What-if data table for scenarios · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Summary
![Summary](./Summary.png)

#### 13-week forecast
![Forecast](./Forecast.png)

#### Open customer invoices
![Receivables](./Receivables.png)

### 📁 Files
- [`cash-flow-forecast.xlsx`](./cash-flow-forecast.xlsx): sheets Summary, Forecast, Receivables, New orders, Payables, Planned purchases, Fixed costs, One-offs, Settings
