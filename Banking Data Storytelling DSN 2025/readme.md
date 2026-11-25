# 🏦 Banking Data Storytelling: Customer, Loan, & Transaction Insights

## 📌 Project Overview
A comprehensive analysis of a banking dataset comprising **2,939 customers**, focusing on demographics, loan risk profiling, transaction behaviors, and account performance. The goal was to uncover patterns in customer churn, loan default risks, and operational bottlenecks using **Power BI**.

The final report includes four interactive dashboards that allow stakeholders to drill down into customer segments, identifying key opportunities for targeted marketing and risk mitigation.

## 📂 File Structure
* **`Banking_Analytics_Dashboard.pbix`**: The interactive Power BI source file containing 4 dashboard pages.
* **`Banking_Insights_Report.pdf`**: A detailed executive report summarizing findings and strategic recommendations.
* **`Bank customer details.xlsx`**: Raw dataset files (Cleaned and processed).
* **`Images/`**: High-resolution screenshots of the dashboard pages.

## 🛠️ Tools & Technologies
* **Visualization:** Microsoft Power BI (Interactive Dashboards, KPI Cards).
* **Data Modeling:** Star Schema, Merged Queries (Power Query).
* **Analysis:** DAX (Complex Logic, Dynamic Formatting, SWITCH statements).
* **Data Cleaning:** Power Query for handling nulls and standardizing monetary values.

## ⚙️ Technical Challenges & Solutions
During development, several data modeling challenges were encountered and solved:

### 1. Ambiguous Relationships
* **Problem:** The relationship between `Customer` and `Account` tables was initially ambiguous due to overlapping keys, preventing accurate filtering.
* **Solution:** Re-evaluated primary keys and utilized **Merged Queries** in Power Query to flatten the model and remove ambiguity.

### 2. "Transaction ID" Confusion
* **Problem:** The `Transaction ID` column was initially treated as a unique primary key, but further investigation revealed it was a categorical variable (e.g., "Deposit", "Withdrawal").
* **Solution:** Shifted the modeling strategy to use `Account Number` as the unique connector for transaction histories.

## 🧠 Advanced DAX Logic
I utilized advanced DAX patterns to handle dynamic formatting and risk categorization.

**1. Automated Loan Risk Tiering:**
Classified customers based on their Loan-to-Deposit ratio to flag high-risk borrowers automatically.
```
Loan Risk Tier = SWITCH(
    TRUE(),
    [Loan to Deposit Ratio] > 1000, "🚨 Critical Risk",
    [Loan to Deposit Ratio] > 5,    "⚠️ High Risk",
    [Loan to Deposit Ratio] > 1,    "⚠️ Moderate Risk",
    [Loan to Deposit Ratio] > 0,    "✅ Low Risk",
    "No Risk"
)
```

**2. Dynamic Currency Formatting:**
Power BI cards do not natively support the Naira (₦) symbol with dynamic scaling (K, M, B). I created a measure to handle this.
```
Dynamic Loan Display = 
VAR amt = SUM(Loan[Bank Loans])
RETURN SWITCH(
    TRUE(),
    amt >= 1_000_000_000, FORMAT(amt / 1_000_000_000, "₦#,0.00") & "B",
    amt >= 1_000_000,     FORMAT(amt / 1_000_000, "₦#,0.00") & "M",
    FORMAT(amt, "₦#,0.00")
)
```

📊 Key Insights

Demographics: The customer base is dominated by Senior Citizens (60+), who are also the largest group of borrowers.
Loan Risk: A significant portion of loan customers are flagged as "Critical Risk," indicating aggressive borrowing behavior relative to their deposits.
Transaction Trends: Peak transaction volumes occur between 6 PM and 12 AM, suggesting a need for 24/7 support or targeted evening services.
Account Types: Domiciliary accounts hold the highest opening balances (₦1.29T), signaling a strong base of international or high-net-worth clients.
Geography: Lagos houses the largest concentration of customers and transaction volume, followed by Abuja.


Created by Moses Noah.
