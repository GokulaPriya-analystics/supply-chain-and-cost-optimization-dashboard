# Supply Chain Operations & Cost Optimization Dashboard

![Dashboard Preview](Dashboard_preview.png)

## Why I Created This Project
I am preparing for a role as a **Supply Chain & Logistics Business Analyst**. Instead of just learning formulas, I wanted to work with real-looking supply chain data to solve common business problems. 

Using a dataset of 100 products (SKUs), I built this interactive dashboard in **Google Sheets** to answer three simple questions:
1. Which suppliers are causing quality issues?
2. Where are we spending the most on shipping and transport?
3. Which products are about to run out of stock?

🔗 **[Click here to view the Live Dashboard in Google Sheets]([YOUR_GOOGLE_SHEETS_VIEW_LINK_HERE](https://docs.google.com/spreadsheets/d/1GhPzm9Cl6r5HMIIkWZO0820-Csv8o0yXx_mUmqvUnKE/edit?usp=sharing))**  
*(Note: The file is set to View-Only. If you want to test the filter buttons at the top, just click **File > Make a copy** in your own Google Drive.)*

---

## Key Findings & My Recommendations

### 1. Supplier 5 Has the Most Quality Issues
* **What I found:** **Supplier 5** has the highest defect rate (**2.67%**) among all suppliers, which is a big reason why **36.0%** of all quality checks are failing.
* **What to do:** Check Supplier 5's factory process to fix the defects, and move urgent orders to **Supplier 1**, who has the lowest defect rate.

### 2. Rail and Road Transport Cost the Most
* **What I found:** **Rail (₹15,169)** and **Road (₹15,048)** are our most expensive transport methods, costing more than Air (₹14,605) and Sea (₹7,103).
* **What to do:** Combine smaller shipments into full loads on busy Road and Rail routes to lower shipping costs.

### 3. Some Products Are About to Run Out of Stock
* **What I found:** Products like **SKU68 (0 left)**, **SKU2 (1 left)**, and **SKU34 (1 left)** are almost empty, even though suppliers take an average of **15.96 days** to deliver new stock.
* **What to do:** Set up early reorder alerts based on the 16-day delivery time so new stock arrives before shelves run out.

### 4. Data Entry Errors Need Checking
* **What I found:** While cleaning the data, I noticed a few mistakes—for example, **SKU2** showed ₹9,578 in sales revenue even though only 8 units were sold at ₹11.32 each.
* **What to do:** Add simple system checks during data entry so wrong prices or sales numbers get caught early.

---

## Tools & Steps I Used
* **Tool:** Google Sheets
* **Data Cleaning:** Checked for missing numbers, separated factory lead times from supplier delivery times, spotted data mistakes, and built Pivot Tables to summarize the numbers.
* **Dashboard Design:** Kept the layout clean and easy to read. I added interactive filters (**Product Type**, **Location**, and **Transportation Mode**) and used red highlights only for problem areas so managers can spot issues fast.

---

## Next Steps
This is my first portfolio project using Google Sheets. Next, I am moving on to a **new, larger supply chain dataset** to build two more projects:
1. **SQL Project:** Writing queries to clean raw data, analyze warehouse delays, and rank carrier performance.
2. **Power BI Project:** Building an automated, multi-page executive dashboard using DAX formulas and dynamic KPIs.

---

## Connect With Me
I am currently preparing for entry-level **Supply Chain / Logistics Business Analyst** roles and would love your feedback on this dashboard!
* **Email:** gokulapriya.analytics@gmail.com

