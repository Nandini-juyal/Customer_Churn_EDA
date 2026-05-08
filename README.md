# Customer Churn EDA — Telecom Customer Analysis

Exploratory Data Analysis (EDA) on a real-world telecom customer churn dataset using Python — uncovering patterns in customer behavior, pricing, and service usage to support business retention strategies.



## 📌 Objective

Telecom companies lose significant revenue when customers leave. This project analyzes **why customers churn** and identifies the key factors driving it — giving businesses data-backed insights to improve retention.



## 📂 Dataset

- **Source:** IBM Telco Customer Churn Dataset (Kaggle)
- **Size:** 7,043 customer records, 21 features
- **Target Variable:** `Churn` — whether a customer left within the last month
- **Features include:** contract type, tenure, monthly charges, internet service, tech support, payment method, and more



## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical plots and heatmaps |
| Jupyter Notebook | Interactive analysis environment |



## 🔍 Analysis Workflow

1. **Data Loading** — Imported and inspected the raw CSV dataset
2. **Data Cleaning** — Handled missing values, corrected data types, removed inconsistencies
3. **Exploratory Analysis** — Examined distributions, correlations, and feature relationships
4. **Visualization** — Built charts to surface churn patterns across customer segments
5. **Insight Generation** — Translated findings into actionable business recommendations


## 📊 Key Insights

| Finding | Business Implication |
|--------|----------------------|
| 📋 **Month-to-month contracts** have the highest churn rate | Offer incentives to move customers to annual contracts |
| 📉 **Low-tenure customers** (< 12 months) churn significantly more | Focus onboarding and early engagement efforts |
| 💸 **High monthly charges** correlate with increased churn | Review pricing for high-spend segments |
| 🛠️ **Absence of tech support** increases churn risk | Bundle tech support into core plans |



## 📁 Repository Structure

```
Customer_Churn_EDA/
│
├── Customer_churn_EDA (1).ipynb   # Main analysis notebook
├── Telco-Customer-Churn.csv       # Dataset
└── README.md                      # Project documentation
```



## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/Nandini-juyal/Customer_Churn_EDA.git
cd Customer_Churn_EDA
```

2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Launch the notebook:
```bash
jupyter notebook "Customer_churn_EDA (1).ipynb"
```

---

## 🔮 Future Work

- Build a **classification model** (Logistic Regression / Random Forest) to predict churn probability for new customers using scikit-learn
- Create an **interactive dashboard** using Power BI or Tableau for business stakeholders
- Perform **customer segmentation** using clustering to identify high-risk groups

---

## 👩‍💻 Author

**Nandini Juyal**
BCA Student, VIPS — IP University, Delhi | CGPA: 9.31
[GitHub](https://github.com/Nandini-juyal) • [LinkedIn](https://linkedin.com/in/nandini-juyal-7b502133b) • juyalnandini28@gmail.com


