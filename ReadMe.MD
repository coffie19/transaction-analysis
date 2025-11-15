# 📘 Transaction Analysis – README

This project loads, cleans, and analyzes transaction data from `data/transactions.csv`.  
It produces summary statistics and several visualizations, including:

- Spend by category (bar chart)
- Daily spend over time (line chart)
- Quantity distribution (pie chart)

The analysis is written in Python and can be run in Jupyter Notebook or any Python environment that supports the required libraries.

---

## 📦 1. Installation

### Prerequisites
- Python 3.9+
- pip
- Optional but recommended: Anaconda or a virtual environment

### 1.1 Clone or download the project
```bash
git clone <your-repository-url>
cd <project-folder>

python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows

pip install pandas matplotlib sympy ipython

project/
│
├── data/
│     └── transactions.csv
│
├── analysis.py or notebook.ipynb
└── README.md

python analysis.py

Data Cleaning

The script:

Standardizes column names.

Converts types:

Date → datetime

Price → numeric

Quantity → numeric

Adds a Total = Price × Quantity column.

The first four rows are printed so you can verify the load.

Spend by Category (Bar Chart)

Shows total spending across categories.

Interpretation:

Higher bars = categories with greater spending.

4.3 Daily Spend Over Time (Line Chart)

Shows spending trends day-by-day.

Interpretation:

Peaks indicate high-spend days.

Helps identify patterns or anomalies.

4.4 Quantity Distribution (Pie Chart)

Shows the ratio of quantities purchased.

Interpretation:

Each slice indicates how much each category contributes to the total quantity purchased.

4.5 Summary Output

Printed results include:

Cleaned dataframe

Totals per transaction

Spend by category table

Overall total spend