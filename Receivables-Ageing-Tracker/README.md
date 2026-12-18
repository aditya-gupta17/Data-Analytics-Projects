# 🧾 Receivables Ageing Tracker: who owes us, and for how long (Excel)

### 📖 Overview
A customer dues tracker for a (made-up) hardware distributor, *Patel Hardware Distributors*, that sells on credit to 15 shops. Invoices and receipts are typed in; the workbook works out what each invoice still owes, how many days it is overdue, which age bucket it falls in, and who to call first. A statement sheet builds a ready-to-send payment reminder for any customer.
*All customers, invoices and amounts are made up (111 invoices and 63 receipts, August–December 2026), for demonstration only.*

### 🧩 How it works
1. **Customers** (Excel table): credit days and credit limit for each customer. Change them here and everything updates.
2. **Invoices** (Excel table): Invoice No, Date, Customer and Amount are typed. The grey columns fill in by themselves:
   - **Due date** = invoice date + the customer's credit days (`XLOOKUP`)
   - **Received** and **Credit notes** = `SUMIFS` on the receipts, matched by invoice number *and* customer, up to the report date
   - **Outstanding**, **Excess received**, **Days overdue**, **Age bucket** (Not due · 1-30 · 31-60 · 61-90 · 90+ days) and **Status**
   - **Issue** flags: duplicate invoice number · unknown customer · amount missing · received more than the invoice
3. **Receipts** (Excel table): payments and credit notes, each with the invoice number the customer quoted. **Matched** checks that the invoice exists *for that customer*; **Issue** explains anything that doesn't match (no invoice number, an invoice that belongs to another customer, an invoice number that doesn't exist).
4. **Summary**: pick a **report date** (for example a month end) and everything is recalculated as of that day:
   - **Key numbers**: total outstanding, not yet due, overdue, overdue share, overdue more than 60 days, collected this month, receipts not matched, days sales outstanding
   - **Ageing by customer**: one row per customer, biggest balance first (`SORTBY`), with the credit limit and an **Over limit** flag
   - **Who to call first**: overdue customers, oldest first, with the last payment date and an action (Call today · Call this week · Send reminder)
   - **Receipts to fix** and **Invoices to fix** lists (`FILTER`)
   - **Outstanding by age** chart
   - **Checks**: no duplicate numbers · no unknown customers · invoiced − matched receipts = outstanding · ageing table total = outstanding · every open invoice has an age bucket · no receipt dated before its invoice
5. **Statement**: pick a customer to see their open invoices and a **reminder message** built with `LET` + `TEXT`, ready to copy into WhatsApp or email.

### ✅ Result (as of 18-Dec-2026)
- ₹16,36,740 outstanding: ₹11,98,980 not yet due and ₹4,37,760 overdue (27%) across 15 invoices
- ₹66,050 overdue more than 60 days, all from one customer, Mahadev Enterprises: 105 days on its oldest invoice and no payment recorded at all. It is first on the call list and over its credit limit (₹2,51,960 against ₹1,50,000)
- Kaveri Building Supplies and Om Shakthi Hardware are also over their credit limits
- ₹6,64,130 collected so far in December; days sales outstanding 53
- 3 items to fix: a ₹29,630 payment quoting another customer's invoice, a ₹15,000 payment with no invoice number, and an invoice paid ₹500 more than its amount
- All 6 checks OK
- Tested: correcting the wrong invoice number → the customer's overdue drops and the receipt leaves the fix list; report date set to 30-Nov → everything recalculates as of the month end; a payment on the oldest invoice → the 90+ bucket goes to ₹0; a typo in a customer name → Unknown customer, CHECK; a duplicate invoice number → CHECK; a higher credit limit → Over limit becomes Within limit; a customer with nothing overdue → "No reminder needed"

### 🧪 Try it yourself
1. Download `receivables-ageing-tracker.xlsx`
2. On **Summary**, change the report date to 30-Nov-2026
3. On **Receipts**, change RCPT-2031's invoice number to INV-1029 and watch it leave the fix list
4. On **Statement**, pick another customer and read the reminder

### 💡 Skills Demonstrated
Excel Tables · XLOOKUP · SUMIFS / COUNTIFS / MAXIFS with a report date · Ageing buckets · FILTER / SORTBY / CHOOSE / LET / SEQUENCE · Spilled ranges (`A19#`) · Text built with TEXT and LET · Credit-limit flags · Data validation · Conditional formatting · Named ranges · Charts · Self-checks

### 🖼️ Project Preview
#### Summary (as of 18-Dec-2026)
![Summary](./Summary.png)

#### Customer statement and reminder message
![Statement](./Statement.png)

#### Invoices register
![Invoices](./Invoices.png)

#### Receipts register
![Receipts](./Receipts.png)

### 📁 Files
- [`receivables-ageing-tracker.xlsx`](./receivables-ageing-tracker.xlsx): sheets Summary, Statement, Invoices, Receipts, Customers
- Screenshots: Summary.png, Statement.png, Invoices.png, Receipts.png
