# 🎯 Sales Target vs Achievement MIS with Incentive Slabs (Excel)

### 📖 Overview
A monthly sales MIS for a (made-up) appliance distributor, *Sunrise Home Appliances*, with 12 salespeople in 3 regions. Targets and sales invoices (with returns) are typed in; the owner picks a month and sees each salesperson's net sales against target, their achievement %, last month's %, the incentive slab they reached and the incentive earned, plus a region summary and the data problems to fix before incentives are paid.
*All people, customers and numbers are made up (465 invoices, 4 returns, September–November 2026), for demonstration only. The incentive policy is a made-up example.*

### 🧩 How it works
1. **Settings**: incentive slabs (below 80% = 0, 80–99% = 0.5%, 100–119% = 1%, 120%+ = 1.5% of net sales) and the list of months. Change a slab and every incentive updates.
2. **Team** (Excel table): salesperson, region and the month they started.
3. **Targets** (Excel table): one row per salesperson per month. **Issue** flags duplicate targets, unknown names and missing amounts.
4. **Sales** (Excel table): Doc No, Date, Salesperson, Customer, Category, Type (Sale / Return), Amount and, for returns, the invoice it reverses. The grey columns fill in by themselves: **Month**, **Region** (`XLOOKUP`), **Net amount** (returns count as minus) and **Issue** (duplicate doc number · unknown salesperson · amount missing · return without an invoice number · return invoice not found).
5. **MIS**: pick a month in the yellow cell:
   - **Key numbers** this month vs last month: team target, net sales, achievement %, returns, how many people hit 100% and how many are below 80%, incentive payout
   - **By region**, with a **Not assigned** line so sales with a wrong salesperson name are visible, not lost
   - **Salesperson performance**: ranked by achievement (`SORTBY` inside `LET`), with last month's %, the slab (`XLOOKUP` approximate match) and the incentive. A new joiner with no target shows **No target** and gets no incentive until a target is added
   - **Target vs net sales** chart
   - **Checks** (totals tie): salesperson table + not assigned = net sales · regions = net sales · salesperson targets = team target · no sale outside the month list · no incentive on rows without a target
   - **Data problems** to fix before paying incentives, with the **rows to fix** list (`FILTER`)

### ✅ Result (November 2026 vs October)
- Net sales ₹62,65,020 against a target of ₹58,50,000: **107%** (October: 113%). Returns ₹1,15,570
- 6 of 11 salespeople reached 100%; 2 are below 80%. Incentive payout ₹54,184
- Top: Divya Menon 145%. But that total includes an invoice typed twice: deleting the duplicate brings Divya to 139% and cuts the incentive from ₹11,993 to ₹11,491
- ₹56,000 of sales sits in **Not assigned** because the salesperson was typed as "Rahul S". Fixing the name lifts Rahul Shetty from 102% to 111%
- New joiner Kiran Patil has ₹2,17,660 of sales but no target, so no incentive yet; with a ₹4,00,000 target Kiran is at 54%
- 1 return has no invoice number
- All 5 checks OK; 4 data problems listed to fix
- Tested: the name typo fixed → Not assigned ₹0; the duplicate deleted → Divya's numbers drop; Kiran's target added → "No target" problem clears; the same target typed twice → flagged; the 120%+ rate changed to 2% → payout ₹61,140; October picked → compares with September

### 🧪 Try it yourself
1. Download `sales-target-mis.xlsx`
2. On **Sales**, find SI-5354 and change "Rahul S" to "Rahul Shetty"
3. On **Targets**, add a November row for Kiran Patil
4. On **Settings**, change a slab rate and watch the payout change

### 💡 Skills Demonstrated
Excel Tables · SUMIFS / COUNTIFS · XLOOKUP (exact and approximate match for slabs) · FILTER / SORTBY / SEQUENCE / LET · Spilled ranges · Month-on-month comparison · Data validation · Conditional formatting and data bars · Named ranges · Charts · Self-checks

### 🖼️ Project Preview
#### MIS (November 2026)
![MIS](./MIS.png)

#### Sales register
![Sales](./Sales.png)

#### Settings: incentive slabs
![Settings](./Settings.png)

### 📁 Files
- [`sales-target-mis.xlsx`](./sales-target-mis.xlsx): sheets MIS, Sales, Targets, Team, Settings
- Screenshots: MIS.png, Sales.png, Settings.png
