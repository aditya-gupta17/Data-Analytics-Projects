# 💪 Coach Pay and Revenue Share, with Corrections and a What-If Page (Excel)

### 📖 Overview
A fitness studio pays its coaches a share of the training they give. The owner wants to know: **what do we owe each coach this month, is it right, and what would a different deal cost?** This workbook answers that from three lists: packages sold, sessions given and group classes. The example is a (made-up) studio, *Blue Kite Fitness*, with 7 coaches and its first 6 months of data, in AED.
*The studio, the coaches, the rates and all the numbers are made up, for demonstration only. This is a reporting tool, not payroll, tax or legal advice.*

### 🧩 How it works
1. **Packages**: one line per package sold, with a client number instead of a name.
2. **Sessions**: one line per personal training session: Done, No-show or Cancelled.
3. **Classes**: one line per group class, with the number of people and the income.
4. **Rules**: the pay rules sit in small tables with a start date. A higher share is paid only on the part above each line. When a rule changes, you add a line, and the months before that date keep the old rule.
5. **Pay run**: pick a month and see what each coach earned, any correction from earlier months and the amount to pay.
6. **Coach statement**: one page per coach that shows every step, with the sessions behind it.
7. **What if**: type a new deal, and every closed month is paid again with it, for each coach.
8. **Studio**: money received next to sessions used, what is still owed to clients, and what each type of class leaves.
9. **To ask**: everything unclear, with the question to ask. While an open question can change the pay, the month says **Not final**.

**A paid month can still change.** If a session is typed late, the difference between what the month comes to now and what was paid goes into the next pay run by itself.

### ✅ Result
- November: **AED 62,114 for 7 coaches**. They brought in AED 148,123, and the studio keeps 58% of it, before rent and other costs
- **Two corrections from paid months**: Lena gets AED 270 more (two September sessions were typed late), and Tariq AED 120 less (one October session was typed twice)
- **Clients have paid AED 755,455, but AED 132,261 of it is not income yet.** The studio still owes them 517 sessions
- **"One flat 45% for everybody" sounds simpler, but it would have cost AED 7,559 more over 6 months.** The three coaches who bring in the most would gain almost nothing (0.0% to 0.5%). The other four would gain 3.4% to 6.3%
- The new shares that started in October cost AED 4,668 more in two months than the June shares would have
- 13 of the 78 Mobility classes brought in less than the coach was paid
- 8 lines on the To ask list, and 7 of them can still change November's pay

### 🧪 Tested on copies
- A separate recount from the raw lists matched all 126 monthly figures (7 coaches, 6 months, 3 figures each) to within 1 cent, and every amount to pay
- The coach statement and the pay run gave the same amount for 7 coaches in 4 different months
- Answering every question turned *Not final* into *Final* and emptied the list
- After November was marked as paid, December opened with nothing left over
- A higher class rate from 1 November changed November only. October stayed the same
- Testing today's own rules on the What if page gave a difference of exactly 0
- An eighth coach, a package with no price, a refund that was too high, a class with no people and four other planted mistakes were all handled or caught

### ⚠️ Limits
- 12 months, up to 8 coaches and 4 share steps on the What if page
- The data is typed or pasted in. There is no direct link to a booking app or a bank
- Packages have no end date. If yours expire, that rule has to be added
- The What if page assumes the coaches give the same sessions and classes under the new deal
- Two clients in one session at the same time show up as a question, because small-group sessions are not set up
- It needs Excel 2021 or Microsoft 365. I have not tested it in Google Sheets

### 🧪 Try it yourself
1. Download `coach-pay-revenue-share.xlsx` and click *Enable Editing*
2. On **Pay run**, change the yellow month to Oct 2026 and read the answer again
3. On **Coach statement**, change *Lena* to *Mira* and follow the steps down to the amount
4. On **What if**, change 45% to 44% and see what the deal costs now
5. On **Sessions**, find *Omer* (6 November), change it to *Omar* and look at **To ask**

### 💡 Skills Demonstrated
Revenue share and commission steps · Rules with start dates · Corrections for paid periods · What-if comparison · Prepaid sessions · Excel Tables · XLOOKUP · SUMIFS / COUNTIFS / MAXIFS · LET · FILTER / SORT / SEQUENCE · Data validation · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Pay run
![Pay run](./Pay-run.png)

#### Coach statement (first lines)
![Coach statement](./Coach-statement.png)

#### What would a new deal cost?
![What if](./What-if.png)

#### The studio, month by month
![Studio](./Studio.png)

#### To ask
![To ask](./To-ask.png)

### 📁 Files
- [`coach-pay-revenue-share.xlsx`](./coach-pay-revenue-share.xlsx): sheets Pay run, Coach statement, What if, Studio, To ask, Sessions, Classes, Packages, Paid, Rules, Working
