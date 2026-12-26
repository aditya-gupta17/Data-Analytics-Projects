# 🛍️ Orders & Customers Dashboard for a Small Shop (Google Sheets)

### 📖 Overview
A small online shop keeps every order in one Google Sheet, but the owner can't see at a glance how the month went, who the best customers are, or which regulars have stopped buying. This sheet answers those questions from the order list, and says so when the numbers can't be trusted yet. The example is a (made-up) candle and gift shop, *Maple Wick*, with 621 order lines over 12 months.
*The shop, the people and all the numbers are made up, for demonstration only.*

### 🧩 How it works
1. **Orders**: type or paste one line per product sold. The grey columns fill themselves in for new rows, so there is nothing to drag down.
2. **Dashboard**: choose the dates and the channel (website, marketplace, craft fair). One line tells you how sales did against the same number of days before. Below it: orders, average order, what is left after product cost, returning customers, sales by month, top 10 customers, best sellers and channels.
3. **Customer**: pick a name to see everything they bought, their last order and what they buy most.
4. **Gone quiet**: regulars with 3 or more orders who have bought nothing for 90 days. Both numbers can be changed.
5. **To fix**: orders typed twice, misspelt names and products, missing quantities, wrong dates and unusual prices, each with its row number and what to do. Extra spaces and capitals in names clean themselves.
6. **Final or not final**: while a line in the chosen dates still needs fixing, the dashboard says **Not final**. It also warns you if the *earlier* period has lines to fix, because then the comparison can change.

### ✅ Result
- November: $1,656 in sales from 52 orders, 12% more than the 30 days before. 31 of the 36 customers had bought before
- 8 regulars have gone quiet
- 10 lines to fix in the year. After fixing them, November is 8% up, not 12%, because the missing quantity and the wrong date were both in October

### 🧪 Tested in Google Sheets, on copies
- Sales, cost, orders, customers and returning customers for November, the 30 days before, the website only and the whole year match a separate count from the raw list
- I planted 12 mistakes in the data. 10 appeared on the To fix list, and the other 2 (extra spaces and capitals) cleaned themselves
- Correcting all 10 emptied the list and gave exactly the sales total from before I planted the mistakes: $16,589.40
- A new order filled in its grey columns by itself. The same order typed twice was counted once, and a cancelled order dropped to $0
- An order with no date, dates with no sales, a From date later than the To date, and a customer with no orders each showed a clear message
- Testing found things I then fixed: error codes when there were no sales, "0% returning" when there was nothing earlier to compare with, and no warning about mistakes in the earlier period

### ⚠️ Limits
- The formulas cover 2,000 rows of orders
- The sales-by-month table covers 12 months. For a new year, change *Year starts* and *Year ends* on Setup
- *Left after product cost* is not the full profit: fees, postage and other costs are not in it
- Two customers with the same name are counted as one. A real shop should use an email address or a customer number
- It does not connect to a shop platform. Orders are typed, or pasted from an export

### 🧪 Try it yourself
1. Download `orders-dashboard-for-google-sheets.xlsx`, upload it to your Google Drive and open it with Google Sheets. (It is made for Google Sheets. In Excel, some of the formulas stay empty.)
2. On **Dashboard**, change the channel to *Website*
3. On **To fix**, read the first line, correct that row on **Orders**, and watch the line leave the list
4. Add a new order in the first empty row of **Orders**

### 💡 Skills Demonstrated
Google Sheets · QUERY · ARRAYFORMULA · FILTER / SORT / UNIQUE · COUNTUNIQUEIFS · SPARKLINE · LET · SUMIFS · Named ranges · Dropdowns · Conditional formatting · Charts · Self-checks

### 🖼️ Project Preview
#### Dashboard
![Dashboard](./Dashboard.png)

#### One customer
![Customer](./Customer.png)

#### Regulars who have gone quiet
![Gone quiet](./Gone-quiet.png)

#### To fix
![To fix](./To-fix.png)

#### Orders (first lines; the grey columns fill themselves)
![Orders](./Orders.png)

### 📁 Files
- [`orders-dashboard-for-google-sheets.xlsx`](./orders-dashboard-for-google-sheets.xlsx): upload to Google Drive and open with Google Sheets. Sheets: Dashboard, Customer, Gone quiet, To fix, Orders, Lists, Setup