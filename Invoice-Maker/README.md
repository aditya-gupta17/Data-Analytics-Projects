# 🧾 Invoice Maker with Dropdowns and Self-Checks (Excel)

### 📖 Overview
A simple invoice template for a (made-up) shop, *Kolkata Kitchenware Traders*. Pick a customer and product codes from dropdowns, type the quantities, and the invoice fills in names, prices, discount and totals by itself. A small Checks panel flags mistakes before the invoice is sent, and an Invoice Log shows how much each customer has been billed.
*All data is made up, for demonstration only.*

### 🧩 How it works
1. **Products** (table): code, product, unit, price. Change a price here and every new invoice uses it.
2. **Customers** (table): name, city, phone, and a discount % for regular customers.
3. **Invoice**:
   - **Bill to** dropdown → city, phone and discount filled in with `XLOOKUP`
   - **Product Code** dropdown → product name and unit price with `XLOOKUP`; Amount = Qty × Price
   - Empty rows stay blank thanks to `IF(code="","", …)`
   - Subtotal → customer discount → **Grand Total**
   - Yellow cells are the only ones you type in; everything else is a formula
4. **Checks** (next to the invoice, outside the print area): codes not found, lines with a code but no quantity, customer not in the list → **OK / CHECK**
5. **Invoice Log**: 12 past invoices, with invoices and total billed per customer (`COUNTIFS`, `SUMIFS`) and a check that the summary matches the log.

### ✅ Result (sample invoice INV-2026-013)
- Hotel Sunrise, 4 items: subtotal ₹13,940 − 5% discount ₹697 = **₹13,243**
- Tested: a code with no quantity → Status shows **CHECK**; switching the customer to Annapurna Caterers picks up their 10% discount (₹12,546)
- Invoice Log: 12 invoices, ₹75,230 in total; per-customer summary matches ✅

### 🧪 Try it yourself
1. Download `invoice-maker.xlsx`
2. On **Invoice**, pick another customer in **Bill to**
3. Add a line: pick a product code and type a quantity, then watch the totals and the Checks panel

### 💡 Skills Demonstrated
Excel Tables · Data validation (dropdowns, whole-number rule) · XLOOKUP · IF for clean empty rows · COUNTIF / COUNTIFS · SUMIFS · Conditional formatting · Print area set to one page · Indian number format (₹13,243) · Self-checks

### 🖼️ Project Preview
#### Invoice with the Checks panel
![Invoice](./Invoice.png)

#### Invoice Log and total billed per customer
![Invoice Log](./Invoice-Log.png)

#### Products and Customers lists
![Products](./Products.png)
![Customers](./Customers.png)

### 📁 Files
- [`invoice-maker.xlsx`](./invoice-maker.xlsx): sheets Invoice, Products, Customers, Invoice Log
- Screenshots: Invoice.png, Invoice-Log.png, Products.png, Customers.png
