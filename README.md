
---

 📝 Dataset

- `creditcard.csv` – Original credit card transactions dataset  
- `creditcard_balanced.csv` – Dataset after sampling/processing to handle class imbalance  
- Columns include:
  - `Time`: Time since the first transaction  
  - `Amount`: Transaction amount  
  - `Class`: 0 = Normal, 1 = Fraud  
  - `V1` … `V28`: Anonymized features  

Source:[Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)

---

 🔍 Exploratory Data Analysis (EDA)

- Checked for missing values and cleaned dataset  
- Visualized transaction distributions, fraud vs normal  
- Fraudulent transactions are rare (<1% of total)  
- Most fraud occurs at unusual times or high amounts  

![EDA Example](images/Transaction Analysis.png)  

---

 📊 Power BI Dashboard

- Interactive dashboard for visualizing fraud patterns  
- Key features:
  - Filter transactions by time and amount  
  - Compare normal vs fraudulent transactions  
  - Highlight unusual transaction patterns  

![Dashboard Overview](images/Overview Dashboard.png)

---

 🏁 Insights & Conclusion

- Fraud is rare but critical to detect early  
- High-risk transactions occur at unusual hours or amounts  
- Power BI dashboard helps stakeholders easily monitor and understand fraud trends  

![Fraud Insights](images/Fraud Insights.png)  
![Conclusion](images/Conclusion And Recommendations.png)

---

## ⚡ How to Run

1. Clone the repository:

```bash
git clone https://github.com/Sanjana07-km/credit-card-fraud-dashboard.git
