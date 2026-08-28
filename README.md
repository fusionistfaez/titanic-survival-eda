# 🚢 Titanic Survival — Exploratory Data Analysis

An end-to-end Exploratory Data Analysis (EDA) of the Titanic passenger dataset, built as my
Day 1 practical task for the **Data Science Internship at SafeX Solutions**. This project
cleans real missing data, then analyzes and visualizes which factors — class, gender, age, and
embarkation port — most strongly shaped who survived.

---

## 📊 Dashboard & Visualizations

**Survival Rate by Age Group & Passenger Class**
![Dashboard Overview](images/dashboard_overview.png)

**Embarkation Port Distribution & Age Distribution by Outcome**
![Embarkation and Age Insights](images/embarkation_and_age_insights.png)

**Key Insights & Findings**
![Key Insights and Findings](images/key_insights_and_findings.png)

---

## 📁 Dataset & Features

The dataset (`Titanic-Dataset.csv`) is the classic 891-passenger Titanic dataset from
[Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset):

| Column        | Description                                              | Data Type |
|---------------|-----------------------------------------------------------|-----------|
| `PassengerId` | Unique passenger identifier                                | `int`     |
| `Survived`    | Survival outcome (0 = No, 1 = Yes)                          | `int`     |
| `Pclass`      | Ticket class (1st, 2nd, 3rd)                                | `int`     |
| `Name`        | Passenger name                                              | `string`  |
| `Sex`         | Gender                                                       | `string`  |
| `Age`         | Age in years (missing for ~20% of passengers)                | `float`   |
| `SibSp`       | # of siblings/spouses aboard                                 | `int`     |
| `Parch`       | # of parents/children aboard                                 | `int`     |
| `Ticket`      | Ticket number                                                | `string`  |
| `Fare`        | Passenger fare (PKR-style formatting used in analysis)       | `float`   |
| `Cabin`       | Cabin number (missing for ~77% of passengers)                | `string`  |
| `Embarked`    | Port of embarkation (S/C/Q)                                  | `string`  |

**Cleaning applied:** `Age` filled with the median for each Pclass+Sex group, `Embarked` filled
with the most common port, and `Cabin` converted into a `HasCabin` flag instead of being dropped
outright (since ~77% missing would have meant losing the column's signal entirely).

---

## 🔍 Key Findings & Insights

- **Overall Survival Rate:** 38.4% (342 of 891 passengers)
- **Highest-Surviving Age Group:** Children (0–12) — 58.0%
- **Highest-Surviving Class:** 1st Class — 63.0%
- **Female Survival Rate:** 74.2%  |  **Male Survival Rate:** 18.9%
- **Busiest Embarkation Port:** Southampton (646 passengers)
- **Average Fare:** Rs 32.20  |  **1st Class Average Fare:** Rs 84.15

**Written Summary:** Cleaning the dataset showed that Age (~20% missing) and Embarked
(2 missing) needed targeted fixes, while Cabin (~77% missing) was better converted into a
simple "had a recorded cabin" flag than dropped or filled. The clearest pattern in the data is
that survival was driven overwhelmingly by who you were, not how old you were on average —
women survived at roughly 74% versus 19% for men, and 1st class passengers survived at close to
3x the rate of 3rd class passengers, reflecting their priority access to lifeboats. Age still
mattered at the extremes: children had a noticeably higher survival rate than young or
middle-aged adults, consistent with the "women and children first" evacuation protocol. Fare
correlates strongly with Pclass rather than acting as an independent factor, confirming it was
mostly a stand-in for the passenger's class and deck location rather than a separate driver of
survival.

---

## 💡 Practical Takeaways

1. "Women and children first" is clearly visible in the data — gender was the single strongest
   predictor of survival.
2. Ticket class mattered almost as much as gender — 1st class passengers survived at roughly
   2–3x the rate of 3rd class.
3. Fare is strongly correlated with Pclass, confirming it acts mainly as a proxy for class
   rather than an independent survival factor.
4. Missing data needs a column-by-column strategy — a blanket dropna() would have discarded
   most of the dataset given how sparse `Cabin` is.

---

## 🛠️ Tech Stack & Libraries

- **Language:** Python 3.10+
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Notebook Environment:** Jupyter Notebook / VS Code

---

## 🚀 Getting Started

### 1. Clone Repository
```
git clone https://github.com/fusionistfaez/titanic-survival-eda.git
cd titanic-survival-eda
```

### 2. Set Up Environment & Install Dependencies
```
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run Notebook
```
jupyter notebook titanic_survival_eda.ipynb
```

---

## 👤 Author

**Muhammad Faez Salman** — [@fusionistfaez](https://github.com/fusionistfaez)

*Day 1 Data Science Internship Task — SafeX Solutions*
