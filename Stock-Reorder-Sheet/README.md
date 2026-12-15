# 📦 Stock Reorder Sheet with Supplier Order List (Excel)

### 📖 Overview
A stock sheet for a (made-up) grocery shop, *FreshMart General Store* (20 products from 4 suppliers). Purchases and daily sales are typed in; the workbook works out the stock left for every product, how many days it will last, which products need ordering, and builds an order list grouped by supplier.
*All products, suppliers and numbers are made up (11 purchase rows and 274 daily sales rows, 1–14 Dec 2026), for demonstration only.*

### 🧩 How it works
1. **Settings**: the sales period (start and end date). The number of days is used for the average daily sales.
2. **Purchases** (Excel table): Date, Bill No, Code and Qty are typed (Code has a dropdown); Product, Supplier and Unit cost are looked up with `XLOOKUP`, and Amount = Qty × Unit cost.
3. **Sales** (Excel table): one row per product per day from the billing counter; Product is looked up.
4. **Products** (Excel table), one row per product:
   - **Current stock** = opening stock + everything purchased − everything sold:
     `=[@[Opening stock]]+SUMIFS(tblPurchases[Qty],tblPurchases[Code],[@Code])-SUMIFS(tblSales[Qty],tblSales[Code],[@Code])`
   - **Avg daily sales** = units sold ÷ days in the period; **Days of cover** = stock ÷ avg daily sales (red when 3 days or less)
   - **Status**: Out of stock · Reorder (stock at or below the reorder level) · OK
   - **Order qty** = max stock − current stock (only when the product needs ordering), and **Order value** at unit cost
5. **Summary**:
   - Products OK / to reorder / out of stock, stock value, total order value, purchases this period
   - **To order** list that builds itself (`FILTER` + `SORTBY`), grouped by supplier, most urgent (fewest days of cover) first
   - Order value by supplier (`SUMIFS`) and a chart of stock value by category
   - **Checks**: stock filled for every product · opening + purchased − sold = current stock · no negative stock · no unknown codes in Purchases or Sales · no duplicate product codes

### ✅ Result
- 8 products OK, 9 to reorder, 3 out of stock (moong dal, groundnut oil, detergent powder)
- Order list: ₹39,535 across 4 suppliers (Coastal FMCG Agency the biggest at ₹12,790)
- Stock value now ₹37,295, more than half of it in Staples (₹19,760)
- All 5 checks OK
- Tested: a new sale of 5 biscuit packs → stock 90 → 85; a delivery of 40 moong dal → Out of stock turns OK and leaves the order list; a typo code P99 in Sales → shows "Unknown code" and the checks say CHECK; selling more than in stock → negative stock CHECK; reorder level for rice raised to 10 → rice joins the order list; a duplicate product code → CHECK

### 🧪 Try it yourself
1. Download `stock-reorder-sheet.xlsx`
2. On **Sales**, add a row for any product and watch its stock, days of cover and status change
3. On **Purchases**, add a delivery for an out-of-stock product and see it leave the order list
4. On **Products**, change a reorder level or max stock

### 💡 Skills Demonstrated
Excel Tables and structured references · SUMIFS · XLOOKUP · FILTER / SORTBY / INDEX / SEQUENCE / LET (dynamic arrays) · Named ranges · Data validation · Conditional formatting · Bar chart · Self-checks

### 🖼️ Project Preview
#### Summary: order list by supplier, totals and checks
![Summary](./Summary.png)

#### Products: stock, days of cover and reorder status
![Products](./Products.png)

#### Purchases (goods received)
![Purchases](./Purchases.png)

### 📁 Files
- [`stock-reorder-sheet.xlsx`](./stock-reorder-sheet.xlsx): sheets Summary, Products, Purchases, Sales, Settings
- Screenshots: Summary.png, Products.png, Purchases.png
