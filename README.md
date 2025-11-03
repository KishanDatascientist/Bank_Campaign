# 🏦 Bank Marketing Campaign Prediction

This project focuses on analyzing a **bank's marketing campaign data** to understand customer behavior and build a **predictive model** that helps the marketing team identify which customers are most likely to buy the product (term deposit).  
The project is divided into three key tasks:  

1. **Task 1:** Prepare a complete **data analysis report** on the given data.  
2. **Task 2:** Create a **predictive model** to classify potential buyers.  
3. **Task 3:** Provide **data-driven suggestions** to improve marketing effectiveness.  

---

## 📊 Project Objectives

- Understand the factors influencing customer decisions to subscribe to a term deposit.  
- Build and evaluate machine learning models to predict customer responses.  
- Provide actionable insights for campaign optimization and customer targeting.  

---

## 🧩 Dataset Description

The dataset contains information about customers contacted during multiple marketing campaigns conducted by a Portuguese bank.

**Key Features:**
- **Demographic Information:** age, job, marital, education  
- **Financial Information:** default, balance, housing, loan  
- **Campaign Details:** contact type, duration, previous campaign outcome, number of contacts  
- **Target Variable:** `y` — whether the client subscribed to a term deposit (`yes`/`no`)

---

## ⚙️ Project Workflow

### **1. Exploratory Data Analysis (EDA)**
Performed comprehensive analysis to identify patterns and relationships, including:
- Distribution of target variable (`y`)
- Correlation between features
- Effect of campaign-related features (`contact`, `month`, `duration`, etc.)
- Impact of socio-economic factors on subscription probability
- Visualizations using **Matplotlib** and **Seaborn**

**Key EDA Findings:**
- Majority of customers did **not** subscribe (`~88% no` vs `~12% yes`), indicating a class imbalance.  
- **Duration** of the call strongly correlates with success — longer calls are more likely to convert.  
- Customers with **no credit in default** and **no existing loans** tend to subscribe more often.  
- **Education level**, **job type**, and **marital status** influence purchasing decisions.  
- Campaigns with **fewer previous contacts** and **positive previous outcomes** show higher success rates.

---

### **2. Data Preprocessing**
- Handled missing values and categorical encoding (OneHotEncoding / LabelEncoding).  
- Scaled numerical variables using `StandardScaler`.  
- Addressed class imbalance using `SMOTE` or class weights (depending on model).  
- Split data into **train-test** sets for model evaluation.

---

### **3. Predictive Modeling**
Trained and compared multiple machine learning models to predict customer purchase intent.

| Model | Accuracy | Precision | Recall | F1-Score | Remarks |
|:------|:---------:|:----------:|:-------:|:--------:|:--------|
| Logistic Regression | 0.89 | 0.67 | 0.58 | 0.62 | Good baseline; interpretable |
| Random Forest | 0.91 | 0.73 | 0.63 | 0.68 | Strong and stable performance |
| Gradient Boosting | 0.92 | 0.74 | 0.66 | 0.70 | Good generalization |
| **XGBoost** | **0.94** | **0.78** | **0.69** | **0.73** | ⭐ Best performer overall |
| LightGBM | 0.93 | 0.76 | 0.68 | 0.72 | Close to XGBoost with faster training |

**Best Model:**  
✅ **XGBoost** delivered the highest accuracy and balanced metrics, making it the optimal model for predicting potential buyers.

---

### **4. Feature Importance**
- **Duration** of last contact is the most influential predictor.  
- **Previous outcome** and **number of contacts** are strong campaign indicators.  
- **Age**, **job type**, and **education** play key roles in decision-making.  

---

## 🧠 Insights and Suggestions for the Bank Marketing Team

Based on data analysis and modeling results:

### **1. Target the Right Customers**
- Focus on **middle-aged and older customers (30–60 yrs)** who show higher response rates.
- Customers with **higher balance** and **no existing loans** are more likely to invest.

### **2. Optimize Campaign Strategy**
- **Limit repeated contacts** — customers who were contacted fewer times responded better.
- **Call duration** is crucial — longer, more personalized conversations yield better conversions.

### **3. Leverage Past Campaigns**
- Prioritize clients with **successful previous outcomes** for follow-up campaigns.
- Track feedback to continuously refine target lists.

### **4. Timing and Channels**
- Campaigns in **May–August** performed best — concentrate marketing efforts during these months.
- Maintain effective communication channels like **cellular contact**, which had better results than traditional methods.

### **5. Customer Education**
- Educate customers about financial products via short awareness campaigns.
- Offer **personalized plans** for different income and age groups.

---

## 🧰 Tech Stack

- **Languages:** Python  
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, lightgbm  
- **ML Techniques:** Feature Engineering, Class Imbalance Handling, Model Tuning  
- **Environment:** Jupyter Notebook / VS Code  

---

## 🚀 How to Run the Project

1. Clone the repository  
   ```bash
   git clone https://github.com/<your-username>/Bank_Campaign_Project.git
   cd Bank_Campaign_Project
