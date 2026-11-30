# M&A Advisory Deal Pipeline & Fee Analyzer

**BTE320 Final Project** | Yash Patel & Preston Paone

A progressive Python application that models an M&A advisory firm's deal pipeline (Sell-Side, Buy-Side, and Restructuring mandates), calculates mandate-specific advisory fees, validates financial inputs, persists data to JSON, and generates executive analytics and visualizations using Pandas, Matplotlib, and Seaborn.

---

## Version Progression & Change Log

This repository was developed incrementally across the semester to reflect each course module, with every milestone tracked in GitHub's commit history:

| Version | Modules | New Concepts Integrated | Summary of Changes |
| :--- | :--- | :--- | :--- |
| **v1.0** | Modules 1–6 | Lists, dicts, sets, loops, conditionals, functions, recursion | Built the initial M&A pipeline using dictionaries in a list, manual `if/elif` fee calculations, unique sector tracking (`set`), stage counts (`dict`), and a recursive EBITDA projection helper. |
| **v2.0** | Module 7 | Comprehensions, `try-except` validation, JSON File I/O | Replaced manual loops with list/set comprehensions, added `ValueError` validation for invalid financials/probabilities, and added `json.dump()` / `json.load()` persistence. |
| **v3.0** | Module 8 | Pandas DataFrames, sorting, `groupby()` aggregations | Loaded saved JSON deal records into a Pandas DataFrame to sort deals by Enterprise Value and generate `groupby()` sector summaries. |
| **v4.0** | Module 9 | Matplotlib & Seaborn visualizations | Added a 2-panel executive dashboard plotting Expected Advisory Fees by Mandate Type (bar chart) and Enterprise Value vs. Total Fee by Sector (scatterplot). |
| **v5.0** | Module 10 | Abstract classes (`ABC`), class attributes, inheritance, polymorphism | Refactored raw dictionaries into an `AdvisoryMandate` abstract parent class with three child classes (`SellSideMandate`, `BuySideMandate`, `RestructuringMandate`) overriding `calculate_fee()`, feeding cleanly into JSON, Pandas, and Seaborn. |

---

## Core Python Concepts Demonstrated

- **Abstract Classes & Hierarchical Inheritance (`abc`):** `AdvisoryMandate` defines the shared deal blueprint and enforces an abstract `calculate_fee()` method across all three mandate subclasses using `super().__init__()`.
- **Class Attributes:** Tracks shared firm metadata (`firm_name`) and a live counter of instantiated deals (`total_mandates`) across all subclasses.
- **Polymorphism:** Iterates through mixed subclass objects in a single `pipeline` list, dynamically executing each mandate's overridden fee formula without `if/elif` branching.
- **Data Structures, Recursion & Error Handling:** Uses lists, sets, dictionaries, comprehensions, recursive EBITDA growth projections (`project_ebitda()`), and `try-except` validation checks.
- **File I/O, Pandas & Visualization:** Exports OOP objects via `to_dict()` to `deal_pipeline.json`, loads them into Pandas for sorting and `groupby()` KPI summaries, and renders a 2-panel Seaborn/Matplotlib dashboard.

---

## How to Run

1. Click **`ma_deal_pipeline.ipynb`** in this repository and select **Open in Colab** (or run locally in Jupyter with `pandas`, `matplotlib`, and `seaborn` installed).
2. Run **Runtime → Restart session and run all** to execute Cells 1–4 sequentially and view the polymorphism output, validation check, Pandas summary tables, and Seaborn charts.
