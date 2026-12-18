# 🧾 Supplier Invoice Check: PO vs Goods Received vs Invoice (Excel)

### 📖 Overview
A "three-way match" workbook for a (made-up) snack maker, *Annapurna Snacks*, that buys flour, sugar, oil, dairy and packaging from 6 suppliers. Every supplier invoice line is checked against the **purchase order** (was it ordered, at what rate?) and the **goods received note** (did the goods actually arrive, and how many were accepted?). Only invoices that pass are cleared to pay; the rest are put on hold with the reason and what to do next.
*All companies, numbers and invoices are made up (35 purchase orders, 46 goods-received lines, 49 invoice lines, Oct–Nov 2026), for demonstration only.*

### 🧩 How it works
1. **Masters**: suppliers with their credit days, and the items bought.
2. **PO** (Excel table): what was ordered, quantity and agreed rate. Grey columns show the quantity accepted so far, what is still pending and its value.
3. **GRN** (Excel table): what stores received and how much was rejected (damaged or below standard). **Issue** flags a GRN with no matching PO line, more rejected than received, or more received than ordered.
4. **Invoices** (Excel table): one row per item on each supplier invoice, plus the date it was paid. The grey columns do the check:
   - **PO rate** and **Accepted qty** looked up for the same PO and item (`SUMIFS`)
   - **Duplicate**: the same invoice, supplier and item entered again (a running `COUNTIFS`, so the first entry still counts and only the repeat is stopped)
   - **Billed to date**: a running total of what has been billed on that PO line
   - **Status**: Duplicate invoice · No matching PO · Goods not received · Billed more than received · Price above PO · Paid · Ready to pay
   - **Excess billed**: how much would have been overpaid (the duplicate amount, the extra quantity × rate, or the price difference × quantity)
   - **Due date** from the supplier's credit days
5. **Settings**: price tolerance (0% here) and "what to do" for each hold reason.
6. **Summary**: pick the payment run date and how many days ahead to pay:
   - Key numbers: invoices entered, already paid, ready to pay, on hold, overbilling caught, pay in this run (and how much is already overdue), orders not yet received
   - Why invoices are on hold, by reason
   - By supplier, with a chart of ready vs on hold
   - **Payment list** for the run, earliest due first, overdue in red
   - **Invoices on hold** with what to do for each
   - **Ordered but not yet received**, oldest first
   - **6 checks**: paid + ready + on hold = invoices · supplier table = invoices · hold reasons = on hold · payment list = pay in this run · no GRN problems · every invoice line has a status

### ✅ Result (payment run on 30 Nov 2026, paying invoices due within 7 days)
- ₹29,02,100 of invoices entered: ₹9,97,480 already paid, ₹15,22,620 ready to pay, **₹3,82,000 on hold** (6 lines)
- **Overbilling caught: ₹1,42,330**
  - The same packaging invoice entered twice (₹1,33,500)
  - Palm oil billed for 700 litres when 40 were rejected and only 660 accepted (₹4,480 extra)
  - Sugar billed at ₹48/kg against a PO rate of ₹45 (₹4,350 extra)
- Also held: a dairy invoice quoting another supplier's PO number, and a packaging invoice for goods that have not arrived yet
- Pay in this run ₹5,06,600, of which ₹3,30,400 is already past its due date
- ₹5,72,470 ordered but not yet received, including wheat flour short-delivered 55 days ago
- All 6 checks OK
- Tested on a copy: correcting the sugar price, a 10% price tolerance, a credit note for the palm oil, posting the missing GRN, fixing the PO number and deleting the duplicate each cleared that hold; a GRN with more rejected than received made a check say CHECK; changing the run date to 15 Dec grew the payment list; marking an invoice paid moved it out of "ready to pay"

### 🧪 Try it yourself
1. Download `purchase-invoice-match.xlsx`
2. On **Invoices**, find SST/0598 and change the rate from 48 to 45: it moves from "Price above PO" to "Ready to pay"
3. On **GRN**, add a row for PO-1032, item PK-01, 3,000 received: the "Goods not received" hold clears
4. On **Summary**, change the payment run date and watch the payment list change

### 💡 Skills Demonstrated
Excel Tables · SUMIFS / COUNTIFS (including running totals with `INDEX(col,1):[@col]`) · XLOOKUP · SWITCH · FILTER / SORTBY / SEQUENCE / LET · Spilled ranges · Named inputs · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Summary
![Summary](./Summary.png)

#### Invoices (latest lines)
![Invoices](./Invoices.png)

#### Goods received (latest lines)
![GRN](./GRN.png)

### 📁 Files
- [`purchase-invoice-match.xlsx`](./purchase-invoice-match.xlsx): sheets Summary, Invoices, GRN, PO, Masters, Settings
- Screenshots: Summary.png, Invoices.png, GRN.png
