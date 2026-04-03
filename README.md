# 💳 Credit Card Weekly Dashboard (Power BI Project)

## 📌 Overview

This project focuses on designing an interactive **Credit Card Weekly Dashboard** using Power BI to analyze revenue trends, customer behavior, and key performance indicators. The dashboard provides **real-time, data-driven insights** into financial and operational metrics, enabling stakeholders to monitor business growth and identify factors influencing revenue generation.

The analysis covers the period from **January 1 to September 24, 2023**, incorporating weekly, quarterly, and year-to-date (YTD) perspectives.

---

## 🎯 Objective

To design and implement an interactive weekly credit card dashboard that delivers real-time, data-driven insights into revenue performance and customer behavior. The dashboard presents key metrics, patterns, and trends, enabling stakeholders to track growth, analyze revenue drivers, and support informed decision-making.

---

## 🗂️ Dataset Information

The project utilizes two datasets:

* **Credit Card Data**
* **Customer Details Data**

📍 Source: Kaggle
✔ Data was already preprocessed
✔ No missing value handling or outlier treatment required

---

## 🛠️ Tech Stack

* **MySQL** – Data storage and management
* **Power BI** – Data visualization and dashboard creation
* **DAX (Data Analysis Expressions)** – Feature engineering and calculated measures

---

## ⚙️ Workflow / Steps Involved

1. Imported datasets from Kaggle
2. Created a MySQL database and defined tables matching CSV schemas
3. Loaded CSV data into MySQL with proper datatype alignment
4. Connected MySQL database to Power BI
5. Performed data modeling and visualization in Power BI
6. Created calculated columns and measures using DAX
7. Generated categorical groupings (income, age, etc.)
8. Developed Week-over-Week (WoW) metrics
9. Conducted exploratory analysis to identify key insights

---

## 📊 Key Features of Dashboard

* 📅 Weekly, Quarterly, and Year-to-Date Analysis
* 📈 Revenue, Transaction Amount, and Customer Trends
* 🔄 Week-over-Week (WoW) Growth Metrics
* 💳 Card Category Performance
* 👥 Customer Segmentation (Income, Age, Gender, Occupation)
* 🌍 State-wise Revenue Contribution
* ⚠️ Delinquency and Activation Metrics

---

## 📈 Key Insights

### 🔹 Week 53 (WoW Analysis)

* Revenue: **1M** (**+29% increase**)
* Transaction Amount: **+35%**
* Customer Count: **+12.8%**

### 🔹 Year-to-Date (YTD)

* Total Revenue: **56M**
* Total Interest Earned: **798K**
* Total Transaction Amount: **46M**
* Male Contribution: **31M** | Female: **25M**
* Top Card Categories: **Blue & Silver (~92.86%)**
* Top States: **Texas, New York**
* Activation Rate: **42.54%**
* Delinquency Rate: **6.06% (in debt)**

---

## 🧠 Analytical Insights

* **Swipe method** dominates transaction mode; chip dominates flight bookings
* **Middle-income group** contributes the highest revenue
* **Adults** are the primary users of credit card services
* **Business professionals** generate the most revenue
* **Customer acquisition trends** show early investment followed by growth
* **Price sensitivity observed** with increased customers after fee reduction
* **Lower-income group shows higher utilization ratio**, indicating reliance on credit

---

## ⚠️ Observations

* Sudden spikes or drops in trends may be influenced by:

  * Seasonal variations
  * Market conditions
  * Promotional campaigns
  * External economic factors

These require deeper domain-level analysis beyond visualization.

---

## 📌 Conclusion

This dashboard provides a **comprehensive analytical view** of credit card operations, combining financial metrics with customer segmentation. It serves as a decision-support tool for stakeholders by highlighting growth patterns, behavioral trends, and potential areas for optimization such as customer activation and retention strategies.

---

## 📁 Project Structure

```
├── datasets/
│   ├── credit_card_data.csv
│   └── customer_details.csv
├── sql/
│   ├── table_creation_queries.sql
│   └── data_import_scripts.sql
├── powerbi/
│   └── dashboard.pbix
├── README.md
```

---

## 🚀 Future Improvements

* Integration of real-time data pipelines
* Predictive analytics using machine learning
* Customer churn and risk modeling
* Enhanced interactivity with drill-through insights

---

## 👤 Author

**Anshul Laxane**

---

## ⭐ Acknowledgements

* Rishabh Mishra yt channel for his deep insightfull project tutorial for guiding to build the dashboard.
* Kaggle for dataset availability
* Power BI for visualization capabilities
* MySQL for efficient data handling

---
