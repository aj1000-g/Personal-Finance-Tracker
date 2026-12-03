# Personal Finance & Expense Tracker

**Group Name:** `ZERO__X(factor)`  
**University:** K.R. Mangalam University  
**Course:** B.Tech CSE (AI/ML) — First Year Capstone Project  
**Faculty Mentor:** Swati Jain  

---

## Problem Statement

College students and young earners receive pocket money, stipends, or freelance earnings and spend daily across categories such as Food, Travel, Books, Entertainment, and Shopping. Without a structured tracking tool, they often lose track of small daily expenses, remain unaware of their actual net balance, exceed monthly category budgets without warning, and lack clear visual or statistical spending summaries.

This application solves these challenges using a modular, beginner-friendly Python CLI system.

---

## Team Members & Module Distribution

| Member Name | Role | File(s) | Responsibilities |
| :--- | :--- | :--- | :--- |
| **Sakshi Vats** | Member 1 (Menu & Transactions) | `main.py` | Main CLI menu (options 1–11), user input handling, add/view/search transactions, total income/expense/balance calculation, and module integration. |
| **Aman Jha** | Member 2 (OOP & Budget) | `oop_budget.py` | `Transaction` base class, constructor & encapsulation (`__amount`), `Income` & `Expense` inheritance/polymorphism, `BudgetManager` alerts, and custom exceptions (`InvalidAmountError`, `BudgetExceededError`). |
| **Aashi** | Member 3 (Files & Pandas) & Member 4 (NumPy & Graphs) | `file_handler.py`, `analytics.py` | CSV/JSON saving & loading, Pandas cleaning, filtering, and `groupby`; NumPy mean & standard deviation, lambda sorting, 3 Matplotlib graphs, and `insights.txt`. |

---

## Common Transaction Format

All modules share a single five-field transaction schema:

`date, type, category, amount, description`

- `date`: Transaction date in `YYYY-MM-DD` format
- `type`: `Income` or `Expense`
- `category`: Spending or earning category (e.g., `Food`, `Travel`, `Books`, `Allowance`)
- `amount`: Positive numeric value (`> 0`)
- `description`: Short note describing the transaction

---

## Project Structure

```text
Personal_Finance_Tracker/
├── main.py                              # Member 1: Main menu and transaction operations
├── oop_budget.py                        # Member 2: OOP classes, custom exceptions, budget alerts
├── file_handler.py                      # Member 3: CSV/JSON storage, Pandas cleaning & grouping
├── analytics.py                         # Member 4: NumPy stats, lambda sorting, charts & insights
├── requirements.txt                     # Python dependencies (pandas, numpy, matplotlib)
├── README.md                            # Project documentation
├── data/
│   ├── transactions.csv                 # Sample transaction records
│   ├── transactions.json                # JSON transaction export
│   └── budgets.json                     # Category-wise budget limits
└── output/
    ├── insights.txt                     # Generated spending insights report
    └── charts/
        ├── 1_expense_bar_chart.png      # Bar chart: Expenses by Category
        ├── 2_expense_pie_chart.png      # Pie chart: Category Share (%)
        └── 3_income_vs_expense_line.png # Line graph: Income vs Expense Trend
```

---

## How to Run

1. Open a terminal inside the `Personal_Finance_Tracker` folder:
   ```bash
   cd Personal_Finance_Tracker
   ```
2. Install required dependencies (if not already installed):
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python main.py
   ```

---

## Key Features

- **Menu-Driven CLI (Options 1–11):** Add income/expenses, view formatted transactions, search by keyword, and compute net balance.
- **OOP & Validation:** Encapsulated private fields (`__amount`, `__budgets`), polymorphic `Income`/`Expense` classes, custom exceptions, and automatic 80% warning / 100% exceeded budget alerts.
- **Pandas Processing:** Automatic data cleaning (`dropna`, whitespace trimming, numeric validation, duplicate removal), filtering, and category-wise `groupby` aggregation.
- **NumPy & Visual Analytics:** Mean and standard deviation calculations, lambda-based sorting, 3 exported Matplotlib PNG charts, and a generated summary report in `output/insights.txt`.
