# 🏠 Short-Term Rental Profit by Property, with Payouts Matched to the Bank (Excel)

### 📖 Overview
A company rents flats and lets them out by the night. The owner wants to know three things: **what did each property really make, did all the money arrive, and are we on plan?** This workbook answers them from two lists: bookings and bank lines. The example is a (made-up) company, *Kestrel Bay Stays*, with 6 flats, 2 bank accounts and 11 months of data.
*The company, the bookings, the platform fees and all the numbers are made up, for demonstration only. This is a reporting tool, not tax or accounting advice.*

### 🧩 How it works
1. **Bookings**: one line per stay, with the payout ref it was paid in. No guest names needed.
2. **Bank**: one line per bank line, both accounts, with a category and a property.
3. **Payouts**: one platform payment can cover several stays. Each payout is compared with all the bookings that carry its ref, so a short or missing payout shows up with the exact amount.
4. **Income counts on the nights stayed.** A stay from 29 October to 3 November counts 3 nights in October and 2 in November. Costs count in the month they were paid.
5. **Summary**: pick a month and read the answer in one line. Below it: the plan next to the actual, profit for each property, what explains the gap to the plan, and why the bank balance moved differently from the profit.
6. **Property**: one flat, month by month, with occupancy and the **nights needed to break even**.
7. **Bank check**: the closing balance of each statement against the list, every month, both accounts.
8. **To ask**: everything unclear, with the question to ask and who to ask. While an open question can change a profit, the Summary says **Not final**.

Costs shared by all flats (software, insurance, accountant, bank fees) stay on their own lines. They are not split between the properties.

### ✅ Result
- 11 months: income €155,499, profit €41,621, only **€9 below plan**
- **But two of the six flats are €8,382 below plan together.** Better results at the other four hide it
- **Harbour Loft brings in the second most money and makes the least profit**: €35,181 of income, €117 of profit. Rent takes 67% of its income, and it lost money in 5 of 11 months
- **239 of 241 payouts match their bookings to the cent**, and 57 payouts covered more than one stay. One payout of €944.35 never reached the bank, and one came in €86.50 short
- The bank grew by €17,555, not €41,621: the owner took out €18,200, and €5,000 went into furniture and a deposit for a new flat
- 8 questions on the To ask list. Two checks say CHECK on purpose: the two payouts, and a card line of €18.59 that is on the statement but missing from the list

### 🧪 Tested on copies
- A separate night-by-night recount from the raw lists matched all 720 monthly figures, each to within 1 cent
- Correcting the problems one by one emptied the list, turned *Not final* into *Final* and all 8 checks to OK. The year's profit moved from €41,621 to €41,474
- A new flat with a 6-night stay from 29 November counted exactly 2 nights and €200 in November
- A payout with an unknown ref and a misspelt category were each caught
- Testing found a weakness: opening December before its bank lines were in made the profit look too good, and nothing said why. Now a month without its statement balance goes on the To ask list

### ⚠️ Limits
- One calendar year, up to 8 properties and 2 bank accounts
- The data is typed or pasted in. There is no direct link to a booking platform or a bank
- Every export looks different, so the columns must be matched once at the start
- One currency. Refunds and damage claims need their own category
- It needs Excel 2021 or Microsoft 365. I have not tested it in Google Sheets

### 🧪 Try it yourself
1. Download `rental-profit-by-property.xlsx` and click *Enable Editing*
2. On **Summary**, change the yellow month to Aug 2026 and read the answer again
3. On **Property**, change *Harbour Loft* to *Hill House*
4. On **Bookings**, find *Staton Flat* (booking 5296), change it to *Station Flat* and look at **To ask**

### 💡 Skills Demonstrated
Payout and bank reconciliation · P&L by property · Budget vs actual · Break-even · Excel Tables · XLOOKUP · SUMIFS / COUNTIFS · LET · FILTER / UNIQUE / SORTBY / SEQUENCE · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Summary
![Summary](./Summary.png)

#### Payouts matched to bookings (first lines)
![Payouts](./Payouts.png)

#### One property, month by month
![Property](./Property.png)

#### Profit and loss by month
![Profit and loss](./Profit-and-loss.png)

#### To ask
![To ask](./To-ask.png)

### 📁 Files
- [`rental-profit-by-property.xlsx`](./rental-profit-by-property.xlsx): sheets Summary, Property, Profit and loss, Payouts, To ask, Bank check, Bookings, Bank, Projections, Actuals, Settings