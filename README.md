# Amazon India sales dashboard

**Student:** Tabish Shamim | **Tools used:** Excel

## 1. Project overview
The dashboard is prepared from Amazon sales data for Ravi who comes from non-technical background.

## 2. Dataset
The workbook covers 10,000 orders from 1 January 2024 through 30 August 2026. All money amounts are in Indian rupees.

## 3. Data preparation

 - The source was Sheet1 in Amazon Sales Data India.xlsx. I checked all 13 columns for missing values, compared entire rows for duplicates and counted distinct Order_ID values. There were no missing values, no duplicate rows and 10,000 unique IDs. I kept every record without filling or deleting values.

 - I converted ISO date text to Excel dates. Order IDs, category, product, payment method, fulfillment, status and shipping state remain text. Quantity is a whole number. Prices, sales and profit are numeric INR amounts. Discount_Pct is a decimal formatted as a percentage.

 - Total_Sales_INR already includes the discount. Quantity × Unit_Price_INR × (1 − Discount_Pct) agrees with the supplied amount to within ₹0.005 per row, allowing for rounding. I used the supplied amount to preserve its precision.

 - Delivered and Shipped orders count toward financial results and units sold. Shipped sales are provisional. Returned and Cancelled orders contribute zero to those measures and remain in all order counts. The source already records zero profit for both excluded statuses.

## 4. KPI definitions
  - Total Sales = =SUMIFS(OrderData[Total_Sales_INR],OrderData[Order_Status],"Delivered")
+SUMIFS(OrderData[Total_Sales_INR],OrderData[Order_Status],"Shipped")

  - Profit Margin % = =IFERROR(
(SUMIFS(OrderData[Profit_INR],OrderData[Order_Status],"Delivered")
+SUMIFS(OrderData[Profit_INR],OrderData[Order_Status],"Shipped"))
/
(SUMIFS(OrderData[Total_Sales_INR],OrderData[Order_Status],"Delivered")
+SUMIFS(OrderData[Total_Sales_INR],OrderData[Order_Status],"Shipped")),0)

  - Return Rate % = =IFERROR(COUNTIF(OrderData[Order_Status],"Returned")
/COUNTA(OrderData[Order_ID]),0)

## 5. Dashboard preview

<img width="871" height="652" alt="dashboard1" src="https://github.com/user-attachments/assets/2cc2dc92-a8d8-409e-89fc-1b3cc3880ce7" />
<img width="873" height="501" alt="dashboard2" src="https://github.com/user-attachments/assets/4e553b8f-7b34-4a5e-897b-5aec7af61f63" />
<img width="870" height="477" alt="dashboard3" src="https://github.com/user-attachments/assets/f40a6388-5a88-480f-be1d-5f19d0b3bd68" />
<img width="870" height="465" alt="dashboard4" src="https://github.com/user-attachments/assets/b6c9b278-6f95-4cac-84b5-d8e43b0fb806" />

## 6. Key findings

1. **Electronics & Mobiles generated 79.3% of net sales** (₹111.15 million) from 30.4% of units sold (6,813 of 22,436). Revenue is more concentrated in this category than sales volume.
2. **Laptop Backpack ranked first** at ₹24.08 million, ahead of Power Bank 20000mAh at ₹22.89 million. The backpack alone contributed 17.2% of net sales. Check the underlying unit prices before using this ranking for purchasing decisions.
3. **Apparel & Fashion had the most cancellations** at 148 out of 2,580 orders. Its 5.74% cancellation rate exceeded the overall 5.00% by 0.74 percentage points.

## 7. Recommendations

### 1. Prioritize stock checks for Electronics & Mobiles

**Supporting finding.** Electronics & Mobiles accounted for 79.3% of net sales but only 30.4% of units sold. Tracking unit volume alone can understate the sales at risk if these products sell out.

**Action.** Review stock levels for the highest-revenue electronics products each week. Set a reorder alert when available stock falls below expected demand during the supplier’s delivery time. Track days out of stock by product to see whether the alerts help.

### 2. Investigate and reduce Apparel & Fashion cancellations

**Supporting finding.** Of 2,580 Apparel & Fashion orders, 148 were cancelled. The cancellation rate was 5.74%, compared with 5.00% across all categories.

**Action.** Start recording cancellation reasons and review them monthly by product. Test a fix for the most common reason. For example, if unavailable sizes drive cancellations, sync size availability with inventory before checkout. Track whether the category’s cancellation rate falls to 5.00% or lower. 

## 8. How to use the dashboard

Use the navigation buttons at the top of the dashboard to access different sections and analyse sales, profit, product performance, order status, payment methods, fulfilment methods and state-wise performance.

## 9. Limitations

- The dataset ends on 30 August 2026. Compare matching months across years. August 2026 and the year are incomplete.
- The dashboard uses order dates and the status shown in the extract. It cannot identify when a return occurred or whether shipped orders were later delivered. Excluding shipped orders would reduce sales by ₹14,246,941.40.
- Profit comes from Profit_INR. The source does not separately identify return costs, fees or tax adjustments. The figures describe this dataset only.
