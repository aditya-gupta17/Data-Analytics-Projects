# 🩺 Clinic Appointment & Revenue Dashboard with Month Picker (Excel)

### 📖 Overview
A monthly dashboard for a (made-up) 3-doctor family clinic, *CareWell Family Clinic*. The front desk types one row per appointment; the owner picks a month and sees how it compares with the month before: bookings, visits, no-show rate, revenue, revenue by doctor and service, payment modes, the busiest hours, and a list of no-show patients to call back.
*All patients, doctors and numbers are made up (471 appointments, October–November 2026), for demonstration only. Patient IDs are codes, with no names or phone numbers.*

### 🧩 How it works
1. **Settings**: doctors, services and fees (Excel tables), and the list of months. Change a fee and every amount updates.
2. **Appointments** (Excel table): Appt ID, Date, Time, Patient ID, Visit (New / Repeat), Doctor, Service, Status (Completed / No-show / Cancelled), Payment mode and Discount are typed, with dropdowns. The grey columns fill in by themselves:
   - **Fee** = `XLOOKUP` from the services table; **Collected** = fee − discount, only for completed visits
   - **Month**, **Day** and **Hour** for the dashboard
   - **Issue** flags rows to fix: duplicate ID · unknown service or doctor · payment mode missing on a completed visit · payment recorded on a visit that didn't happen · discount above the fee
3. **Dashboard**: pick a month in the yellow cell (dropdown):
   - **Key numbers** for this month and last month with the change (▲ / ▼). For the no-show rate the change is in percentage points, and a rise shows red
   - **Revenue by doctor** and **by payment mode** (with "Not recorded", so missing entries are visible instead of silently lost)
   - **Services ranked by revenue** (`SORTBY` + `CHOOSE`, builds itself)
   - **Busy hours** heatmap: day × hour (`COUNTIFS` with a colour scale)
   - **No-shows to call back** and **Rows to fix** lists (`FILTER`)
   - **Daily revenue** chart for the selected month
   - **Checks**: no duplicate IDs · no unknown doctor or service · doctors total = revenue · payment modes total = revenue · heatmap total = visits booked · every date belongs to a listed month

### ✅ Result (November 2026 vs October)
- 239 appointments (▲ 3%), 201 visits completed, no-show rate 8.8% (▲ 0.6 pts)
- Revenue ₹1,43,650 (▲ 16%) while visits grew only 3%: average per visit rose from ₹633 to ₹715, led by health check-ups (₹30,500) and vaccinations (₹27,600)
- Dr. A. Mehra brings 54% of revenue; UPI is 62% of payments
- Busiest slots: Monday and Wednesday evenings, Friday 7–8 PM. Quietest: Tuesday and Friday 9 AM (good for follow-ups or promotions)
- 21 no-show patients listed to call back
- 2 rows to fix: a completed visit with no payment mode (₹1,800 shows as "Not recorded") and a no-show marked as paid by UPI
- All 6 checks OK
- Tested: month switched to October → compares with September and shows "-" (no data); consultation fee 500 → 600 → revenue +₹3,200 (32 visits); payment mode filled → "Not recorded" ₹0 and the row leaves the fix list; a completed visit changed to No-show → revenue down, call-back list +1; a typo service "Xray" → Unknown service, CHECK; a duplicate Appt ID → CHECK

### 🧪 Try it yourself
1. Download `clinic-appointment-dashboard.xlsx`
2. On **Dashboard**, pick Oct-2026 in the yellow cell
3. On **Appointments**, fill the missing payment mode for A1281 and watch "Not recorded" drop to ₹0
4. On **Settings**, change a fee

### 💡 Skills Demonstrated
Excel Tables · XLOOKUP · SUMIFS / COUNTIFS with a month picker · Month-on-month comparison with custom ▲▼ number formats · FILTER / SORTBY / CHOOSE / LET / SEQUENCE · Colour-scale heatmap · Data bars · Data validation · Named ranges (SelMonth, PrevMonth) · Charts · Self-checks

### 🖼️ Project Preview
#### Dashboard (November 2026)
![Dashboard](./Dashboard.png)

#### Appointments register
![Appointments](./Appointments.png)

#### Settings: doctors, services and fees
![Settings](./Settings.png)

### 📁 Files
- [`clinic-appointment-dashboard.xlsx`](./clinic-appointment-dashboard.xlsx): sheets Dashboard, Appointments, Settings, Calc
- Screenshots: Dashboard.png, Appointments.png, Settings.png
