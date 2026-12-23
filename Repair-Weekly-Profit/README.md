# 🔧 Weekly Profit Report for a Repair Business, by Job and by Technician (Excel)

### 📖 Overview
The owner of a small repair business asks one question every Monday: **did we make money last week, and who made it?** This workbook answers it on one page, from three simple lists: jobs, parts bills and payments. The example is a (made-up) appliance repair company in the US, *Harbor Street Appliance Repair*, with 3 technicians, 3 areas and 13 weeks of jobs.
*The company, the people and all the numbers are made up, for demonstration only. This is a reporting tool, not tax or accounting advice.*

### 🧩 How it works
1. **Jobs, Parts, Payments**: one line per job, supplier bill and payment. The grey columns work out the rest.
2. **Every job gets its own profit**: what the customer paid (before sales tax) - technician pay - parts - card fee.
   - Pay can be a % of labor or an hourly rate, set for each technician
   - Card fees are taken only from payment methods that have a fee (Card yes; Zelle, cash and check no)
3. **Callbacks**: a free return visit costs pay and parts but earns nothing. It counts against the technician who did the **first** job, not the one who went back to fix it.
4. **This week**: pick a week and read the answer in one line, then why the profit changed from the week before (number of jobs, profit on each job, overheads), how many jobs were needed to break even, and which jobs lost money.
5. **Technician**: pick a name to see 13 weeks of sales, pay, parts, profit and **profit per hour** next to the company's.
6. **Weekly P&L**: income, cost of the jobs, overheads and profit for all 13 weeks.
7. **New technician**: how many jobs a week a new person must do to cover the new van, fuel, insurance and ads.
8. **To fix**: names typed wrong, parts charged with no supplier bill, wrong job numbers, jobs entered twice, double payments and unpaid jobs. If something in the chosen week can change the profit, the page says **Not final**.

### ✅ Result
- 13 weeks: 361 jobs, sales $88,613, profit $14,005 (15.8%), before the owner's own pay and income tax
- **The last week (Thanksgiving) lost $110**: 13 jobs done, 14 needed to break even. It is marked *Not final*, because one job has no parts bill yet
- **The technician who sells the most earns the least per hour.** Alex: $33,552 of sales, $37 profit an hour. Bea: $29,518 of sales, $59 an hour
- Alex has 14 of the 20 callbacks and does most of the jobs in Lakeside, the far area. That explains only part of it: in the two near areas Alex still earns $42 an hour, against $60 and $58 for the others
- Callbacks cost $1,303 in 13 weeks
- 11 lines on the To fix list, 4 of them unpaid jobs worth $1,287. One of the 4 did pay, but the payment has a wrong job number

### 🧪 Tested on copies
- Sales and profit for each week, and profit for each technician and area, match a separate recount from the raw lists
- Adding a $150 bill for the job with no parts bill changed the week from -$110 to -$260, and *Not final* to *Final*
- Correcting the misspelt name moved that job to the right technician and added the missing pay
- Fixing all 11 lines one by one emptied the list ("Nothing to fix"), with all 8 checks OK at every step
- A 4th technician with one job showed up on the page, with the profit I had worked out by hand ($142.80)
- An area typed wrong, a date outside the 13 weeks and an overhead with an unknown group were each caught by a check
- All 13 weeks open without an error
- Testing found a mistake in my layout: a list sat right under the technician table, so there was no room to add a name safely. I moved it and ran the tests again

### ⚠️ Limits
- It covers 13 weeks at a time. For the next 13 weeks, start a new copy and change *First Monday*
- Up to 5 technicians and 4 areas fit on the page. If there are more, a check says CHECK
- Hours must be recorded for each job. Without them there is no profit per hour
- Overheads are shown for the whole business. They are not split between technicians
- It needs Excel 2021 or Microsoft 365. I have not tested it in Google Sheets

### 🧪 Try it yourself
1. Download `repair-weekly-profit.xlsx` and click *Enable Editing*
2. On **This week**, change the yellow date to 22 Nov 2026 and read the answer again
3. On **Technician**, change *Alex R.* to *Bea M.*
4. On **Jobs**, find *Bea N.* (job 2736), change it to *Bea M.* and look at **To fix**

### 💡 Skills Demonstrated
Job costing · Weekly P&L · Break-even · Excel Tables · XLOOKUP · SUMIFS / COUNTIFS · LET · FILTER / SORT / SORTBY / SEQUENCE · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### This week
![This week](./This-week.png)

#### One technician
![Technician](./Technician.png)

#### Weekly profit and loss
![Weekly profit and loss](./Weekly-profit-and-loss.png)

#### To fix
![To fix](./To-fix.png)

#### Can we afford another technician?
![New technician](./New-technician.png)

#### Jobs (first 30 lines)
![Jobs](./Jobs.png)

### 📁 Files
- [`repair-weekly-profit.xlsx`](./repair-weekly-profit.xlsx): sheets This week, Weekly P&L, Technician, New technician, To fix, Jobs, Parts, Payments, Overheads, Settings