# 💰 FinTrack AI - Smart Personal Expense Tracking System

A modern browser-based personal finance management application built with HTML, CSS, and JavaScript. Features include AI-based expense categorization, SMS transaction analysis, CSV import/export, budget monitoring, financial dashboards, and a smart financial assistant.

\<p align="center">   \<img src="[https://img.shields.io/badge/version-1.0.0-blue](https://img.shields.io/badge/version-1.0.0-blue)" alt="Version">   \<img src="[https://img.shields.io/badge/HTML5-orange?logo=html5](https://img.shields.io/badge/HTML5-orange?logo=html5)" alt="HTML5">   \<img src="[https://img.shields.io/badge/CSS3-blue?logo=css3](https://img.shields.io/badge/CSS3-blue?logo=css3)" alt="CSS3">   \<img src="[https://img.shields.io/badge/JavaScript-yellow?logo=javascript](https://img.shields.io/badge/JavaScript-yellow?logo=javascript)" alt="JavaScript">   \<img src="[https://img.shields.io/badge/Machine_Learning-Naive_Bayes-green](https://img.shields.io/badge/Machine_Learning-Naive_Bayes-green)" alt="Machine Learning">   \<img src="[https://img.shields.io/badge/Deployment-GitHub_Pages-black?logo=github](https://img.shields.io/badge/Deployment-GitHub_Pages-black?logo=github)" alt="GitHub Pages"> \</p>

---

## ✨ Features

### 💳 Expense Management

- Add Transactions - Record daily income and expenses.
- Transaction Categorization - Automatically suggest suitable expense categories.
- Transaction Review - Review and correct predicted categories before saving.
- Transaction History - View and manage saved transactions.
- CSV Import - Upload transaction records using CSV files.
- CSV Export - Download saved financial records.

### 🤖 AI-Based Categorization

- Naive Bayes Classification - Predict expense categories using transaction descriptions.
- Smart Suggestions - Automatically identify possible transaction categories.
- Text Analysis - Analyze transaction descriptions and payment messages.
- Manual Correction - Allow users to correct category predictions.
- Lightweight Classification - Uses a machine-learning-inspired approach.

### 📩 SMS Transaction Analyzer

- SMS Analysis - Analyze SMS-style payment messages.
- Transaction Extraction - Extract transaction details where supported.
- Expense Identification - Identify possible payment and expense information.
- Category Suggestions - Suggest categories based on extracted descriptions.

### 📊 Financial Dashboard

- Expense Summary - Display total expenses and financial information.
- Spending Insights - Understand daily and monthly spending patterns.
- Transaction Overview - View recorded financial transactions.
- Category Analysis - Organize expenses by category.
- Financial Monitoring - Track personal spending activity.

### 🎯 Budget Management

- Monthly Budget - Set a monthly spending limit.
- Expense Monitoring - Monitor expenses against the budget.
- Budget Progress - View current budget utilization.
- Overspending Alerts - Display alerts when spending exceeds the configured budget.

### 💬 Financial Assistant

- Finance Questions - Ask basic finance-related questions.
- Rule-Based Responses - Get predefined financial guidance.
- Spending Assistance - Receive basic spending-related suggestions.

### 🎨 User Interface

- Modern Design - Clean and user-friendly dashboard.
- Dark Mode - Switch between light and dark themes.
- Responsive Layout - Supports modern desktop and mobile browsers.
- Interactive Elements - Simple navigation and transaction controls.

---

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Edge, Firefox, etc.).
- Git (optional, for cloning the repository).
- Basic internet connection for accessing externally hosted resources, if used.

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Open the project folder**

```bash
cd FinTrackAI
```

**3. Run the application**

Locate the `index.html` file and open it in your web browser.

No additional package installation or backend server is required.

**4. Start using FinTrack AI**

Add transactions, analyze payment messages, import CSV files, and explore the financial dashboard.

---

## 📁 Project Structure

```text
FinTrackAI/
│
├── index.html          # Main website application
│
├── README.md           # Project documentation
│
└── assets/             # Optional website screenshots
    ├── dashboard.png
    ├── transactions.png
    ├── budget.png
    └── assistant.png
```

---

## 📖 Usage

### Adding Transactions

1. Open the FinTrack AI website.
2. Navigate to the transaction section.
3. Enter the transaction description and amount.
4. Allow the system to suggest an expense category.
5. Review the suggested category.
6. Save the transaction.

### Analyzing SMS Messages

1. Open the SMS Transaction Analyzer.
2. Enter or paste a payment-related message.
3. Click the analyze option.
4. Review the extracted transaction details.
5. Confirm and save the transaction where supported.

### Importing CSV Files

1. Open the CSV Import section.
2. Select a transaction CSV file.
3. Upload the file.
4. Review the imported transaction records.
5. Save the supported records.

### Managing Monthly Budgets

1. Navigate to Budget Management.
2. Enter your monthly budget amount.
3. Save the budget.
4. Monitor your expenses.
5. Check alerts when spending exceeds the configured budget.

### Exporting Transactions

1. Open the transaction management section.
2. Select the CSV Export option.
3. Download your transaction records.

---

## 🧠 Expense Categorization System

FinTrack AI uses a lightweight Naive Bayes-based classification approach to suggest suitable expense categories.

**Classification Process:**

```text
Transaction Description
          |
          v
     Text Processing
          |
          v
  Feature Identification
          |
          v
 Naive Bayes Classification
          |
          v
  Predicted Category
          |
          v
   User Verification
          |
          v
  Save Transaction
```

The system uses transaction descriptions and available text information to suggest categories. Users can manually correct predictions before saving.

---

## 🛠️ Technologies Used

### Frontend

- HTML5 - Website structure.
- CSS3 - Styling and responsive design.
- JavaScript - Application functionality and interactions.

### Machine Learning

- Naive Bayes-based classification.
- Transaction text analysis.
- Automated expense category suggestions.

### Data Storage

- Browser Local Storage - Stores transaction and budget information locally.

### Deployment

- GitHub Pages - Static website hosting.

---

## 🔒 Data Privacy

- Transactions are stored in the user's browser.
- No user account is required.
- No direct bank account connection is implemented.
- Data is not automatically synchronized across devices.
- Clearing browser storage may remove saved information.
- Users should avoid entering sensitive banking credentials.

---

## ⚠️ Current Limitations

- Category predictions depend on a limited classification dataset.
- Predicted categories may require manual correction.
- Financial Assistant uses predefined rules instead of a generative AI model.
- Direct banking integration is not available.
- Browser Local Storage does not provide cloud synchronization.

---

## 🔮 Future Enhancements

- Expand the transaction training dataset.
- Improve classification accuracy.
- Introduce interactive financial charts.
- Add advanced spending analytics.
- Support additional transaction formats.
- Implement secure cloud-based synchronization.
- Evaluate the classification model using Accuracy, Precision, Recall, and F1-score.
- Explore authorized financial data service integration.

---

## 🎯 Project Objective

The main objective of FinTrack AI is to simplify personal expense management by combining web technologies and machine-learning-based classification.

The project helps users organize financial transactions, monitor monthly budgets, understand spending patterns, and improve financial awareness through an easy-to-use web application.

---

## 👨‍💻 Project Information

| Detail         | Description                                |
| -------------- | ------------------------------------------ |
| Project Name   | FinTrack AI                                |
| Project Type   | Web-Based Finance Management System        |
| Domain         | Artificial Intelligence & Personal Finance |
| Frontend       | HTML5, CSS3, JavaScript                    |
| Classification | Naive Bayes                                |
| Storage        | Browser Local Storage                      |
| Deployment     | GitHub Pages                               |
| Initiative     | Portfolio Building Projects 2026           |

---

\<p align="center">
&#x20; \<b>💰 FinTrack AI\</b>
&#x20; \<br>
&#x20; Track Smart. Spend Wisely. Manage Better.
&#x20; \<br>\<br>
&#x20; Developed as part of the Portfolio Building Projects 2026 initiative.
\</p>
