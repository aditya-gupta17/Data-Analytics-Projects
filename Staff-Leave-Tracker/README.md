# 🗓️ Staff Leave Tracker with Balances, Clash Check and Calendar (Excel)

### 📖 Overview
A leave tracker for a (made-up) small company, *Brightway Traders* (12 staff in Sales, Accounts and Warehouse). Every leave request is one row. The workbook counts only working days, keeps each person's balance for casual, sick and earned leave, flags requests that break the rules, warns when too many people from one team are off together, and shows a month calendar of who is off.
*All names and leave records are made up (41 requests in 2026), for demonstration only.*

### 🧩 How it works
1. **Settings**: the leave policy (CL 8, SL 7, EL 15 days a year), the weekly off (Sunday), the holiday list, and the most staff allowed off on one day (2). Change a number here and every sheet updates.
2. **Leave** (Excel table): Req No, Emp ID, Type, From, To and Status are typed (with dropdowns and date limits); Name and Dept are looked up.
   - **Days** = `NETWORKDAYS.INTL(From, To, 11, Holidays)`: working days only. `11` means only Sunday is off, and holidays are skipped, so leave from 24 to 26 Dec counts as 2 days (25 Dec is a holiday), not 3
   - **Check** (in this order): Unknown staff · Dates wrong (To before From) · No working days · Overlaps own leave · Over balance · Team clash · OK. Rejected requests show "-"
   - **Over balance** adds up that person's leave of that type up to this request (`SUMIFS` with `From <= this From`), so only the request that goes over is flagged
   - **Team clash** uses `COUNTIFS` to find someone else from the same department whose dates overlap
3. **Staff** (Excel table): CL / SL / EL taken (`SUMIFS`, approved only), days left, pending days and a flag (OK · Low balance · Over limit).
4. **Calendar**: type a month (1–12) and see a grid of staff × days. CL / SL / EL = approved, CL? = pending, H = holiday, grey = Sunday. A "Staff off" row turns red on days above the limit.
5. **Summary**:
   - Requests, approved days, pending requests and days, rejected, requests with a problem, staff on low balance
   - Approved and pending days by leave type, and a stacked chart of approved days by month
   - **Waiting for approval** and **Problems to fix** lists that build themselves (`FILTER`)
   - **Checks**: no duplicate employee IDs · no blank cells · no unknown staff or leave type · Staff sheet totals = approved days · month totals = approved days

### ✅ Result
- 107 approved leave days (CL 18, SL 25, EL 64); 4 requests (9 days) waiting for approval; 1 rejected
- 5 requests with a problem: Manish's SL and CL overlap on 7 Oct; Priya's CL on 2 Oct falls on a holiday (0 working days); Sunita's pending EL would take her past 15 days; Farhan's dates are reversed
- 24 Dec: 3 Sales staff off (team clash), shown in red on the calendar
- All 5 checks OK
- Tested: approving Sameer's leave → his EL taken becomes 4; fixing Farhan's dates → 1 day, OK; deleting Manish's duplicate row → his other row turns OK; EL allowance 15 → 18 → Sunita's request turns OK; a duplicate Emp ID → CHECK; calendar month 10 → shows October

### 🧪 Try it yourself
1. Download `staff-leave-tracker.xlsx`
2. On **Leave**, change a Pending request to Approved and watch the Staff balance and the Summary update
3. On **Calendar**, type another month number
4. On **Settings**, change a yearly allowance or add a holiday

### 💡 Skills Demonstrated
Excel Tables · NETWORKDAYS.INTL with a holiday list · SUMIFS / COUNTIFS with date ranges · XLOOKUP · FILTER / INDEX / SEQUENCE (dynamic arrays) · EOMONTH · Named ranges · Data validation (lists and dates) · Conditional formatting · Stacked charts · Self-checks

### 🖼️ Project Preview
#### Summary: approvals, problems to fix, totals and checks
![Summary](./Summary.png)

#### Leave calendar (December)
![Calendar](./Calendar.png)

#### Leave register
![Leave](./Leave.png)

#### Staff balances
![Staff](./Staff.png)

### 📁 Files
- [`staff-leave-tracker.xlsx`](./staff-leave-tracker.xlsx): sheets Summary, Leave, Staff, Calendar, Settings
- Screenshots: Summary.png, Calendar.png, Leave.png, Staff.png
