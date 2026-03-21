# 📊 Customer Churn Analysis Dashboard — Power BI

A Power BI dashboard built to analyze customer churn patterns, retention metrics, and billing insights for a telecom dataset. The project covers end-to-end data preparation, cleaning, transformation, DAX measure creation, and visual reporting.

---

## 📁 Dataset

**Source file:** `telco_churn_unclean (2)`

The raw dataset contained dirty data including inconsistent text casing, logic-based errors (e.g., customers with no phone service listed under Multiple Lines), duplicate records, and incorrect data types.

---

## 🧹 Data Cleaning (Power Query)

### Contract Column
- Replaced `Month To Month` with `Month-to-Month` for consistency.

### General Text Columns
- **Capitalize Each Word** applied to all textual columns.
- **Trim** applied to remove leading/trailing whitespace from all textual columns.
- **Clean** applied to remove non-printable characters.

### Logic-Based Error Corrections

#### Multiple Lines
Customers with **No Phone Service** cannot have Multiple Lines. A new calculated column was created to enforce this logic:

```
If PhoneService = "No Phone Service"
    → "No Phone Service"
Else
    → Value from [Multiple Lines] column
```

The original `Multiple Lines` column was then removed and the new column's data type was corrected to **Text**.

#### Streaming TV
Customers with **No Internet Service** cannot have Streaming TV. The same logic was applied:

```
If InternetService = "No"
    → "No Internet Service"
Else
    → Value from [StreamingTV] column
```

The original `StreamingTV` column was then removed and the new column's data type was corrected to **Text**.

### Duplicate Removal
- Removed duplicate records based on **CustomerID** to ensure one row per customer.

---

## 🔢 DAX Measures

### Core KPIs

#### Total Customers
```DAX
Total Customers = COUNT('telco_churn_unclean (2)'[Contract])
```

#### Churned Customers
```DAX
Churned Customes =
CALCULATE(
    COUNT('telco_churn_unclean (2)'[customerID]),
    'telco_churn_unclean (2)'[Churn] = "Yes"
)
```

#### Retained Customers
```DAX
Retained_Customers =
CALCULATE(
    COUNT('telco_churn_unclean (2)'[customerID]),
    'telco_churn_unclean (2)'[Churn] = "No"
)
```

#### Churn Rate %
```DAX
Churn Rate  % =
DIVIDE(
    [Churned Customes],
    [Total Customers],
    0
)
```

---

### Billing & Revenue Insights

#### Average Monthly Charges (All Customers)
```DAX
Avg Monthly Charges =
AVERAGE('telco_churn_unclean (2)'[MonthlyCharges])
```

#### Average Monthly Charges — Churned Only
```DAX
Avg Monthly Charges (Churned) =
CALCULATE(
    AVERAGE('telco_churn_unclean (2)'[MonthlyCharges]),
    'telco_churn_unclean (2)'[Churn] = "Yes"
)
```

#### Average Monthly Charges — Retained Only
```DAX
Avg Monthly Charges (Retained) =
CALCULATE(
    AVERAGE('telco_churn_unclean (2)'[MonthlyCharges]),
    'telco_churn_unclean (2)'[Churn] = "No"
)
```

---

## 🧮 Calculated Columns

### Tenure Band
Groups customers into tenure buckets for cohort-level analysis:

```DAX
Tenure Band =
IF(
    'telco_churn_unclean (2)'[tenure] <= 6, "0-6 Months",
    IF(
        'telco_churn_unclean (2)'[tenure] <= 12, "6-12 Months",
        "12+ Months"
    )
)
```

### Customer Type
Classifies customers as New or Existing based on a 6-month tenure threshold:

```DAX
Customer Type =
IF(
    'telco_churn_unclean (2)'[tenure] <= 6,
    "New Customer",
    "Existing Customer"
)
```

### Risk Type
Identifies high-risk customers — those on a Month-to-Month contract with tenure of 6 months or less:

```DAX
Risk Type =
IF(
    'telco_churn_unclean (2)'[Contract] = "Month-To-Month"
    && 'telco_churn_unclean (2)'[tenure] <= 6,
    "High Risk",
    "Normal"
)
```

---

## 📈 Dashboard Visuals

| Visual | Description |
|---|---|
| **Total Customers** | KPI card — 7,043 total customers |
| **Churn Rate %** | KPI card — 26.54% overall churn rate |
| **Churned Customers** | KPI card — 1,869 churned customers |
| **Retained Customers by Risk Type** | Bar chart showing Normal vs High Risk retained customers |
| **Churned Customers by Contract** | Horizontal bar chart broken down by contract type (Month-to-Month, One Year, Two Year) |
| **Sum of Monthly Charges by Customer Type** | Line chart comparing Existing vs New customers |
| **Sum of Monthly Charges by Online Backup & Online Security** | Clustered bar chart segmented by service add-ons |
| **Avg Monthly Charges by Churn** | Bar chart comparing churned vs retained average spend |
| **Churn Rate % by Tenure Band** | Bar chart showing churn rate across 0–6, 6–12, and 12+ month bands |
| **Customer Retention Overview** | Donut chart — 73.46% retained, 26.54% churned |

---

## 🗂️ File Structure

```
├── telco_churn_unclean (2).csv     # Raw source dataset
├── CustomerChurnDashboard.pbix     # Power BI report file
└── README.md                       # Project documentation
```

---

## 💡 Key Insights from the Dashboard

- **26.54%** of customers have churned — roughly 1 in 4.
- Customers on **Month-to-Month contracts** show the highest churn (1,655 out of 1,869 churned customers).
- **New customers (0–6 months tenure)** have a churn rate of ~52.94%, making early retention critical.
- Customers with **both Online Backup and Online Security** tend to have higher monthly charges, suggesting bundled services correlate with higher spend.
- **High Risk** customers (Month-to-Month + ≤6 months tenure) are a priority segment for retention intervention.
