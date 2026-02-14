# Loan Approval Prediction - EDA Project

**Author:** Abhiram  
**Location:** Hyderabad, Telangana, India  
**Date:** February 2026

---

## 📊 Project Overview

Comprehensive Exploratory Data Analysis (EDA) on a loan approval dataset to understand applicant characteristics, identify key patterns, and prepare features for predictive modeling. The analysis reveals relationships between demographic factors, income levels, credit history, and loan approval outcomes.

---

## 📁 Dataset Information

**Dataset:** Loan Approval Dataset (614 rows × 13 columns)
- **Source:** Standard machine learning dataset for loan prediction
- **Target Variable:** `LoanStatus` (Y/N - Approved/Rejected)

### Key Features:
├── LoanID: Unique identifier
├── Gender: Male/Female
├── Married: Yes/No
├── Dependents: 0/1/2/3+
├── Education: Graduate/Not Graduate
├── Self_Employed: Yes/No
├── ApplicantIncome: Primary applicant's income
├── CoapplicantIncome: Co-applicant's income
├── LoanAmount: Loan amount requested
├── Loan_Amount_Term: Loan term (months)
├── Credit_History: Credit history (1.0/0.0)
├── Property_Area: Urban/Semiurban/Rural
└── LoanStatus: Target (Y/N)

**Data Quality Issues Identified:**
- Missing values: LoanAmount (20), LoanAmountTerm (14), CreditHistory (47)

---

## 🔍 Analysis Performed

### 1. **Univariate Analysis**
- Distributions of numerical features (ApplicantIncome, LoanAmount, CoapplicantIncome)
- Frequency distributions of categorical features
- Box plots and histograms for outliers detection

### 2. **Bivariate Analysis**
Key Relationships with LoanStatus:
├── Gender: Males (322Y/137N) vs Females (67Y/36N)
├── Married: Yes (267Y/104N) vs No (126Y/74N)
├── CreditHistory: Strong predictor of approval
└── Income levels: Higher incomes correlate with approval

### 3. **Statistical Tests**
- **Chi-square tests**: Gender, Married, Dependents vs LoanStatus
- **T-tests**: Numerical features vs LoanStatus
- Most categorical features show no significant independence from approval status

---

## 📈 Key Findings

1. **Credit History** is the strongest predictor of loan approval
2. **Higher Applicant Income** strongly correlates with approval
3. **Urban property areas** have higher approval rates
4. **Self-employed** applicants face higher rejection rates
5. **CoapplicantIncome** shows many zeros (single applicants)

---

## 📊 Visualizations Included

- Distribution plots (histograms, boxplots)
- Crosstab bar charts (Categorical vs LoanStatus)
- Statistical test results
- Property Area distribution

---

## 🚀 Next Steps (Planned)

✅ Phase 1: Data Loading & Cleaning ✓
✅ Phase 2: Univariate Analysis ✓
✅ Phase 3: Bivariate Analysis ✓
✅ Phase 4: Statistical Testing ✓
⏳ Phase 5: Feature Engineering
⏳ Phase 6: Model Building (Logistic Regression, Random Forest)
⏳ Phase 7: Model Evaluation & Deployment

