# 🛡️ FinShield — AI-Powered Financial Risk Assessment

FinShield is an AI/ML-based financial risk assessment system that predicts an individual's financial risk level using key personal finance indicators.

## 📌 Project Overview

FinShield uses a Machine Learning model to classify financial risk into three categories:

- 🟢 Low Risk
- 🟡 Moderate Risk
- 🔴 High Risk

The system accepts financial information from the user and provides a predicted risk category along with probability scores and a visual risk chart.

## 🤖 Machine Learning Model

The project uses a **Random Forest Classifier** for financial risk prediction.

### Input Features

The model uses five financial indicators:

1. **Savings Rate (%)**
2. **Debt-to-Income Ratio**
3. **Expense Ratio (%)**
4. **Emergency Fund (Months)**
5. **Investment Rate (%)**

### Output

The model predicts:

- High Risk
- Moderate Risk
- Low Risk

It also provides the probability associated with each risk category.

## 📊 Model Performance

The trained Random Forest model achieved approximately **99.5% accuracy** on the evaluated dataset.

Model performance was further evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 🖥️ Interactive Application

FinShield includes an interactive interface built using **Gradio**.

Users can enter their financial information and receive:

- 🎯 Predicted financial risk
- 📊 Risk probabilities
- 📈 Probability visualization
- 💡 Automated financial assessment

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Gradio
- Google Colab
- GitHub

## 📂 Project Structure

```text
FinShield/
│
├── FinShield_01_FinancialDataExploration.ipynb
│
└── README.md
