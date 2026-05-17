<div align="center">
<img src="assets/banner.svg" width="100%" alt="AI LAB 11"/>
</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Setup](#setup) &nbsp;·&nbsp; [How to Run](#how-to-run)

---

## Overview

**Lab 11** implements a full data preprocessing pipeline — the critical step before any ML model can be trained. Two tasks clean the same customer dataset using Pandas and scikit-learn, taking it from raw inconsistent records to a model-ready feature matrix.

---

## What Was Built

**Task 1 — Dataset Inspection & Initial Cleaning**
Loads `Lab11.csv` and runs a full structural inspection: `df.info()` for column types and null counts, `df.isnull().sum()` for missing values per column, `df.duplicated().sum()` for exact duplicate rows, and `df[col].unique()` to expose inconsistent categorical values (`'Male'`, `'male'`, `'MALE'`). This task identifies every problem in the dataset before fixing anything.

**Task 2 — Full Cleaning Pipeline**
`clean_data(raw)` drops duplicate rows and standardises all text columns (`gender`, `city`, `education`, `employment_status`) to lowercase with stripped whitespace. `fix_missing(raw)` fills numeric NaNs with column means and fills remaining categorical NaNs with the mode. Categorical columns are then label-encoded to integers. Numeric columns are scaled with `StandardScaler` (zero mean, unit variance). The final output is a clean, encoded, scaled DataFrame ready for any ML model.

---

## Setup

```bash
pip install jupyter pandas numpy scikit-learn
```

---

## How to Run

```bash
jupyter notebook i230062_A_LAB11.ipynb
```

Requires `Lab11.csv` in the same directory as the notebook.

---

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |

**CS3105 — Artificial Intelligence · Spring 2026 · FAST NUCES Islamabad**

</div>

---

<div align="center"><sub>github.com/ruhank-dev</sub></div>
