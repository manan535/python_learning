#  Bike Sharing Demand Analysis

##  Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Bike Sharing dataset to understand the factors that influence bike rental demand. The analysis explores the relationship between bike rentals and factors such as time, season, weather conditions, temperature, and working days.

A **Random Forest Regression** model is also used to predict the total number of bike rentals.

---

##  Dataset

The project uses the `hour.csv` dataset, which contains hourly bike-sharing rental data.

The dataset contains **17,379 records and 17 columns**.

### Target Variable

- `cnt` — Total number of bike rentals

### Important Features

| Feature | Description |
|---|---|
| `season` | Season of the year |
| `yr` | Year |
| `mnth` | Month |
| `hr` | Hour of the day |
| `holiday` | Whether the day is a holiday |
| `weekday` | Day of the week |
| `workingday` | Whether it is a working day |
| `weathersit` | Weather condition |
| `temp` | Normalized temperature |
| `atemp` | Normalized feeling temperature |
| `hum` | Normalized humidity |
| `windspeed` | Normalized wind speed |

---

##  Exploratory Data Analysis

The following analyses are performed:

- Dataset structure and statistical summary
- Missing value and duplicate checks
- Unique value analysis
- Distribution of bike rental demand
- Bike rentals by hour
- Bike rentals by season
- Impact of weather conditions on bike rentals
- Working day vs non-working day analysis
- Relationship between temperature and bike rentals
- Correlation analysis
- Outlier analysis

---

##  Machine Learning

A **Random Forest Regressor** is used to predict total bike rental demand.

### Data Preparation

The following columns are excluded before training:

- `instant` — Identifier column
- `dteday` — Raw date column
- `casual` and `registered` — These columns are excluded to prevent data leakage because their sum equals `cnt`

The dataset is split into:

- **80% Training Data**
- **20% Testing Data**

### Model Evaluation

The model is evaluated using the **R² Score**, which measures how well the model explains the variation in bike rental demand.

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Project Structure

```text
week3/
└── Lab1/
    ├── hour.csv
    ├── main.ipynb
    └── README.md