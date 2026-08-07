# 💰 Smart Budget Calculator

A simple and intuitive **Smart Budget Calculator** built with **Python, Flask, SQLite, HTML, CSS, and Bootstrap** that helps users efficiently manage their personal finances. Users can record income and expenses, monitor their financial activities, and instantly view a complete financial summary through a clean web interface.

🌐 **Live Demo:** https://smart-budget-calculator.onrender.com

---

## 📖 Overview

Smart Budget Calculator is a lightweight web application designed to simplify personal finance management. Instead of manually tracking expenses, users can quickly add transactions, categorize them, monitor their balance, and maintain a complete history of their financial activities.

The application stores all transaction data securely using **SQLite** and performs automatic calculations for income, expenses, and remaining balance.

---

## ✨ Features

- 💰 Add Income
- 💸 Add Expenses
- 📂 Categorize Transactions
- 📋 View Complete Transaction History
- 🗑 Delete Transactions
- 📊 Automatic Budget Summary
- 💵 Real-time Balance Calculation
- 💾 SQLite Database Storage
- 🌐 Responsive Web Interface
- ⚡ Lightweight and Fast

---

## 🛠 Tech Stack

### Backend
- Python 3
- Flask
- Flask SQLAlchemy

### Frontend
- HTML5
- CSS3
- Bootstrap
- Jinja2 Templates

### Database
- SQLite

### Deployment
- Render

---

## 📸 Live Demo

👉 **Visit the Application**

https://smart-budget-calculator.onrender.com

---

## 📂 Project Structure

```
smart-budget-calculator/
│
├── app.py
├── models.py
├── requirements.txt
├── Procfile
├── runtime.txt
├── README.md
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── add_transaction.html
│   └── report.html
│
├── static/
│   ├── css/
│   └── images/
│
└── budget.db
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/smart-budget-calculator.git
```

Move into the project folder

```bash
cd smart-budget-calculator
```

Create a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required dependencies

```bash
pip install -r requirements.txt
```

Run the Flask application

```bash
python app.py
```

Open your browser

```
http://127.0.0.1:5000
```

---

## 🚀 How It Works

### 1. Add Transaction

Users can enter

- Transaction Type
  - Income
  - Expense
- Category
- Amount

The transaction is stored in the SQLite database.

---

### 2. View Transactions

The home page displays all transactions including

- Income
- Expense
- Category
- Amount
- Date
- Delete Action

---

### 3. Budget Summary

The application automatically calculates

- Total Income
- Total Expenses
- Remaining Balance

using the stored transaction data.

---

## 🗄 Database Schema

### Transaction Table

| Field | Type | Description |
|------|------|-------------|
| id | Integer | Primary Key |
| type | String | Income or Expense |
| category | String | Transaction Category |
| amount | Float | Transaction Amount |
| date | DateTime | Transaction Date |

---

## 🧮 Budget Formula

```
Remaining Balance = Total Income - Total Expenses
```

Where

```
Total Income = Sum of all Income Transactions

Total Expenses = Sum of all Expense Transactions
```

---

## 🎯 Use Cases

- Personal Expense Tracking
- Student Budget Management
- Monthly Expense Monitoring
- Daily Financial Planning
- Household Budget Management
- Small Financial Record Keeping

---

## 🔮 Future Enhancements

- 🔐 User Authentication
- 📅 Monthly Reports
- 📄 Export to PDF
- 📥 Export to Excel
- 🔎 Search Transactions
- ✏ Edit Transactions
- 🌙 Dark Mode
- ☁ Cloud Database Support
- 📧 Email Reports
- 👥 Multi-user Accounts

---

## 📚 Learning Outcomes

This project demonstrates practical knowledge of

- Flask Framework
- Python Web Development
- SQLAlchemy ORM
- CRUD Operations
- SQLite Database
- HTML & CSS
- Bootstrap
- Template Rendering using Jinja2
- Database Integration
- Web Application Deployment using Render

---

## 👨‍💻 Author

**Your Name**

**Lathvika Maddi**

---

