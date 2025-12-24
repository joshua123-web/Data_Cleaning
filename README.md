# IMDB Dataset Cleaning with Pandas

## Overview
This project focuses on cleaning a messy IMDB dataset using **Python and pandas**.  
The dataset contained common real-world data issues such as inconsistent encodings, mixed data types, missing values, and numeric values embedded in text. The goal of this project was to transform the raw dataset into a structured, analysis-ready format.

This project emphasizes **data cleaning and preprocessing**, which is a critical step in most data science and analytics workflows.

---

## Dataset
- **Source:** IMDB-style movie dataset (CSV)
- **Original File:** `messy_IMDB_dataset.csv`
- **Encoding:** Windows-1252
- **Delimiter:** Semicolon (`;`)

The dataset required custom parameters when loading due to encoding and delimiter inconsistencies.

```python
df = pd.read_csv(
    'messy_IMDB_dataset.csv',
    encoding='Windows-1252',
    sep=';'
)
