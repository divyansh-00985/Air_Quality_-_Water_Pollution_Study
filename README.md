# Global Cities Air Quality & Water Pollution Analysis (2020)

An exploratory data analysis (EDA) project written in **R** examining global urban air quality and water pollution metrics from 2020. Using `dplyr` and base R visualization tools, this study evaluates data cleanliness, central tendencies, country-level aggregations, and extreme pollution benchmarks across global cities[cite: 8, 9].

---

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Key Analytical Tasks & Methodology](#key-analytical-tasks--methodology)
- [Visualizations](#visualizations)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Authors](#authors)

---

## 🎯 Project Overview
Urban environmental monitoring requires structured querying to pinpoint high-risk regions and evaluate ecological tradeoffs. This project performs a two-part statistical exploration:
1. **Data Auditing & Summary Statistics:** Verifying dataset dimensions, data types, missing values (`NA`), and measures of central tendency (`mean`, `median`, `fivenum`)[cite: 8, 9].
2. **Conditional Filtering & Comparative Analysis:** Isolating cities by pollution thresholds, analyzing country-specific subsets (including India and the United States), and identifying global minimum/maximum extremes[cite: 8, 9].

---

## 🗂️ Dataset Description
* **Source File:** `AirWater.csv` / `AirWater1.xlsx` (Cities Air Quality and Water Pollution, 2020)[cite: 8]
* **Primary Variables:**
  * `City` / `Region` / `Country`: Geographic identifiers[cite: 8, 9]
  * `AirQuality`: Numeric air quality index score[cite: 8, 9]
  * `WaterPollution`: Numeric water pollution index score[cite: 8, 9]

---

## 🔍 Key Analytical Tasks & Methodology

### 1. Data Inspection & Cleaning
* **Structural Audit:** Checked dataset dimensions (`dim()`), internal structure (`str()`), column headers (`names()`), and head/tail slices (`slice_head()`, `slice_tail()`)[cite: 8].
* **Missing Value Verification:** Evaluated null counts using `is.na()` across the dataset, confirming zero missing values (`0 NAs`) prior to statistical computation[cite: 8].

### 2. Descriptive & Grouped Statistics
* **Central Tendency & Spread:** Computed `mean()`, `median()`, and Tukey's five-number summary (`fivenum()`) for both `AirQuality` and `WaterPollution`[cite: 8, 9].
* **Country-Level Aggregation:** Grouped records by `Country` using `dplyr` pipelines (`group_by() %>% summarize()`) to compare average air quality across nations[cite: 9].
* **Data Reshaping & Sorting:** Demonstrated dataset transposition (`t()`) and ordered ranking (`arrange()`)[cite: 9].

### 3. Conditional Filtering & Extremes
* **Multi-Condition Subsetting:**
  * Filtered low-pollution cities (`AirQuality < 50` and `WaterPollution < 40`)[cite: 9].
  * Quantified high-risk cities (`AirQuality < 30` and `WaterPollution > 80`)[cite: 9].
  * Extracted dedicated regional subsets (e.g., all cities in **India**)[cite: 9].
* **Extreme Value Detection:** Used `slice_max()`, `slice_min()`, and `which()` to pinpoint cities with minimum/maximum water pollution as well as cities scoring `100` on both `AirQuality` and `WaterPollution`[cite: 8, 9].

---

## 📊 Visualizations
* **Bivariate Scatter Plot:** `plot(AirQuality, WaterPollution)` to inspect correlation patterns between air quality and water contamination[cite: 8].
* **Comparative Boxplot:** Horizontal notched boxplot comparing the distribution, median, and interquartile spread of `AirQuality` vs. `WaterPollution`[cite: 9].

---

## 📁 Repository Structure
```text
├── data/
│   └── AirWater.csv         # 2020 Cities Air Quality & Water Pollution dataset
├── scripts/
│   └── analysis.R           # Clean R source code
├── R project (2).pdf        # Project report & script printout
└── README.md                # Project documentation
