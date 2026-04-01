# Titanic Passenger Dataset — Exploratory Data Analysis & Visualization

> A structured, hand-coded EDA examining how sex, passenger class, age, and family structure determined who survived the sinking of the RMS Titanic on April 15, 1912.

---

## Overview

This project presents a complete exploratory data analysis of the Titanic passenger dataset using Python. The analysis moves from initial data inspection through cleaning, feature engineering, univariate and multivariate visualization, advanced charting, and critical reflection — producing 22 original plots and substantive written interpretations for every finding.

The work is structured across five parts, each building on the last. No auto-EDA libraries were used. Every visualization was hand-coded using `pandas`, `numpy`, `matplotlib`, and `seaborn`.

**Key finding:** Survival on the Titanic was not random. It was determined by three compounding factors — sex, passenger class, and age — operating simultaneously. Women survived at nearly four times the rate of men. First-class passengers survived at over twice the rate of third-class passengers. Children had the highest survival rate of any age group. And where all three factors aligned against a passenger — male, third class, adult — the survival rate fell to approximately 13%.

---

## Project Structure

```
titanic-eda/
│
├── UsmanIfty_A2_DataViz.ipynb      # Main Jupyter Notebook — all code, charts, interpretations
├── titanic_eda_report.html         # Self-contained HTML frontend — all charts embedded
├── README.md                       # This file
└── requirements.txt                # Python dependencies
```

---

## Analysis Structure

| Part | Focus | Questions Covered |
|------|-------|-------------------|
| Part 1 | Data Inspection & Cleaning | Q1(a–d), Q2(a–f) |
| Part 2 | Univariate Distributions | Q3(a–c), Q4(a–c), Q5(a–d) |
| Part 3 | Bivariate & Multivariate Analysis | Q6(a–d), Q7(a–d), Q8(a–b) |
| Part 4 | Advanced Visualization & Storytelling | Q9(a–b), Q10(a–b), Q11(a–b) |
| Part 5 | Reflection & Critical Analysis | Q12(a–b), Q13(a–b) |

---

## Dataset

The Titanic dataset is loaded directly from the Seaborn library:

```python
df = sns.load_dataset('titanic')
```

- **Rows:** 891 passengers
- **Columns:** 15 variables
- **Target:** `survived` (0 = did not survive, 1 = survived)
- **Overall survival rate:** 38.38%

### Column Reference

| Column | Type | Missing | Description |
|--------|------|---------|-------------|
| `survived` | Binary (0/1) | No | Survival outcome |
| `pclass` | Ordinal (1/2/3) | No | Ticket class — 1 = First |
| `sex` | Categorical | No | Passenger sex |
| `age` | Continuous | ~20% | Age in years |
| `sibsp` | Discrete | No | Siblings / spouses aboard |
| `parch` | Discrete | No | Parents / children aboard |
| `fare` | Continuous | No | Passenger fare (£) |
| `embarked` | Categorical | 2 rows | Port: C / Q / S |
| `class` | Ordinal | No | Ticket class (text label) |
| `who` | Categorical | No | man / woman / child |
| `deck` | Categorical | ~77% | Cabin deck A–G |
| `embark_town` | Categorical | 2 rows | Port name |
| `alone` | Boolean | No | True if travelling alone |

---

## Key Findings

### Survival Rates

| Group | Survival Rate |
|-------|--------------|
| Female passengers | ~74.2% |
| Male passengers | ~18.9% |
| 1st class | ~63.0% |
| 2nd class | ~47.3% |
| 3rd class | ~24.2% |
| Children (0–12) | ~58.0% |
| Seniors (60+) | Lowest of all age groups |

### Data Cleaning Decisions

| Column | Action | Reason |
|--------|--------|--------|
| `age` | Group-based median imputation (sex × pclass) | 20% missing; group medians capture demographic structure better than a global median |
| `deck` | Dropped | 77% missing; imputing would fabricate data for 3 in every 4 passengers |
| `embarked` | Mode fill (S = Southampton) | Only 2 missing; mode is appropriate for near-complete categorical data |

### Engineered Features

```python
# Family size (including self)
df['family_size'] = df['sibsp'] + df['parch'] + 1

# Travel group category
df['travel_group'] = df['family_size'].apply(lambda x:
    'Solo' if x == 1 else 'Small' if x <= 4 else 'Large')

# Age group bins
df['age_group'] = pd.cut(df['age'],
    bins=[0, 12, 17, 59, 120],
    labels=['Child', 'Teen', 'Adult', 'Senior'])
```

---

## Charts Produced (22 Total)

| # | Chart | Question |
|---|-------|----------|
| 1 | Age histogram — three bin sizes (1×3 grid) | Q3(a) |
| 2 | Age histogram with KDE overlay (bins=15) | Q3(b) |
| 3 | KDE by survival status — survivors vs. non-survivors | Q3(c) |
| 4 | Fare distribution — raw vs. log-transformed | Q4(a) |
| 5 | Box plot — fare by passenger class | Q4(c) |
| 6 | Count plots — pclass, sex, embarked (1×3 grid) | Q5(a) |
| 7 | Travel group distribution with percentage labels | Q5(b) |
| 8 | Age group distribution — ordered bar chart | Q5(c) |
| 9 | Sex and survived count plots side by side | Q5(d) |
| 10 | Survival rate by sex — bar chart (proportion) | Q6(a) |
| 11 | Survival rate by pclass and age_group | Q6(b) |
| 12 | Grouped bar chart — survival by sex AND pclass | Q6(c) |
| 13 | Survival rate by travel group | Q6(d) |
| 14 | Pearson correlation heatmap (coolwarm) | Q7(a) |
| 15 | Scatter plot — age vs. fare coloured by survival | Q8(a) |
| 16 | Pair plot — age, fare, pclass, survived, family_size | Q8(b) |
| 17 | Split violin plot — age by pclass and sex | Q9(a) |
| 18 | Box + strip plot overlay — fare by embarkation port | Q9(b) |
| 19 | FacetGrid 2×3 KDE — age by sex × pclass | Q10(a) |
| 20 | Catplot — survival rate by age_group, pclass, sex | Q10(b) |
| 21 | Annotated narrative chart — survival by sex, age, class | Q11(a) |
| 22 | Misleading vs. corrected survival chart | Q12(a) |

---

## Getting Started

### Requirements

```
python >= 3.9
pandas
numpy
matplotlib
seaborn
jupyter
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Notebook

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/titanic-eda.git
cd titanic-eda

# Launch Jupyter
jupyter notebook UsmanIfty_A2_DataViz.ipynb
```

Or open directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/titanic-eda/blob/main/UsmanIfty_A2_DataViz.ipynb)

### Viewing the HTML Report

Open `titanic_eda_report.html` in any browser. The file is fully self-contained — all 22 charts are embedded as base64 images. No internet connection or Python installation required.

---

## Technical Notes

- `np.random.seed(42)` is set at the top of the notebook for full reproducibility
- All analysis is hand-coded — no auto-EDA libraries (pandas-profiling, sweetviz, ydata-profiling) are used
- Every plot has a title, labelled axes, and a legend where applicable
- Every plot is followed immediately by a written interpretation in a markdown cell
- The cleaned dataframe from Part 1 carries forward into all subsequent parts without reloading

---

## Authors

**Usman Ifty**
National University of Computer and Emerging Sciences (FAST-NUCES)
CS4048 — Data Science — Spring 2026

---

## License

This project is submitted as academic coursework. The Titanic dataset is publicly available via the Seaborn library under standard open-data terms.

---

*"The goal of visualization is insight, not pictures."*
— Steven Skiena, The Data Science Design Manual
