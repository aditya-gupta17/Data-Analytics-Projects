# 🏢 Society Maintenance-Dues Tracker with UTR Matching (Excel)

### 📖 Overview
A maintenance-dues tracker for a (made-up) housing society, *Lakeview Residency* (24 flats). Owners send payment screenshots, and the bank statement shows what actually arrived. The workbook matches the two by **UTR number**, works out what each flat has paid and still owes, builds a reminder list, and makes a to-do list of every mismatch.
*All data is made up (41 bank credits and 42 owner claims, October–December 2026), for demonstration only.*

### 🧩 How it works
1. **Settings**: months billed so far (3) and the monthly maintenance for each flat type (2BHK ₹3,000, 3BHK ₹4,000).
2. **Bank** (Excel table): the credits from the bank statement (Date, UTR, Narration, Credit).
   - **Flat** is taken from the owner claim with the same UTR: `XLOOKUP(UTR, Claims[UTR], Claims[Flat])`, but only when exactly **one** claim has that UTR
   - If nobody claimed a credit, the treasurer finds whose it is (the narration usually has the name) and types the flat in **Flat (manual)**
   - **Status**: Matched · Matched by hand · Not claimed · Claimed by 2 flats · Amount differs · UTR twice in bank
3. **Claims** (Excel table): one row per payment screenshot (Date, Flat, UTR, Amount).
   - **Status**: Received · Not in bank · Amount differs · UTR used twice · Unknown flat
4. **Flats** (Excel table): Monthly (looked up from Settings), Arrears, **Due** = arrears + monthly × months billed, **Paid** = `SUMIFS(Bank[Credit], Bank[Flat], this flat)`, **Pending** = due − paid, and **Status** (Paid / Part paid / Not paid / Advance).
   - Paid counts **only money that reached the bank**. A screenshot alone doesn't count as payment.
5. **Summary**:
   - Total due, collected, outstanding, advances, collection %, and flats by status (with a chart)
   - **Reminder list**: flats with pending dues, biggest first, which builds itself with `FILTER` + `SORTBY`
   - **To-do lists**: bank credits not matched, and owner claims the bank doesn't confirm
   - **Checks**: no credit given to an unknown flat · no UTR twice in the bank · no duplicate flats · no missing UTR or flat · flats' paid total = bank credits matched · collected + outstanding − advances = due

### ✅ Result (up to 9 Dec 2026)
- Due ₹2,60,500 · collected **₹1,99,500 (76.6%)** · outstanding ₹64,000 · advance ₹3,000 (B-202 paid 4 months)
- 13 flats fully paid, 9 part paid, 2 not paid
- ₹13,000 of bank credits not matched yet. The to-do list shows why:
  - ₹9,000 NEFT from "VIKRAM SINGH" that nobody claimed (A-301 didn't send a screenshot)
  - ₹4,000 claimed by two flats (B-304 sent B-303's screenshot by mistake)
  - B-203 claimed ₹4,000 but ₹3,000 arrived; B-301's ₹3,000 screenshot isn't in the bank at all
- All 6 checks OK.
- Tested: typing A-301 in Flat (manual) → A-301 becomes Paid; deleting B-304's wrong claim → B-303 becomes Paid; pasting a bank line twice → CHECK; a flat typed by hand that doesn't exist → CHECK; months billed 3 → 4 → every due updates (₹3,44,500).

### 🧪 Try it yourself
1. Download `society-dues-tracker.xlsx`
2. On **Bank**, find the "Not claimed" row and type **A-301** in Flat (manual). Watch A-301 turn Paid and the to-do list shrink
3. On **Claims**, delete B-304's 09-Dec claim and see B-303 become Paid
4. On **Settings**, change months billed to 4

### 💡 Skills Demonstrated
Excel Tables · XLOOKUP · SUMIFS · COUNTIF for matching and duplicate checks · FILTER, SORTBY, LET (dynamic arrays) · Data validation · Conditional formatting · Charts · Self-checks · Reconciliation logic · Indian ₹ format

### 🖼️ Project Preview
#### Summary: collection, reminder list, to-do lists and checks
![Summary](./Summary.png)

#### Flats
![Flats](./Flats.png)

#### Bank statement matched by UTR
![Bank](./Bank.png)

#### Owner claims
![Claims](./Claims.png)

### 📁 Files
- [`society-dues-tracker.xlsx`](./society-dues-tracker.xlsx): sheets Summary, Flats, Bank, Claims, Settings
- Screenshots: Summary.png, Flats.png, Bank.png, Claims.png
