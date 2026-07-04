# Domestic Violence and Crimes Against Women in India (2001–2023)

## Project Overview

This project presents a comprehensive exploratory data analysis (EDA) of **Domestic Violence and Crimes Against Women in India** using publicly available datasets from the **National Crime Records Bureau (NCRB)**, **National Family Health Survey (NFHS-5)**, and **Census 2011**.

The objective is to examine national crime trends, compare state-level crime patterns, and explore district-level socio-demographic indicators that provide broader context for understanding crimes against women in India.

The analysis combines multiple datasets to provide insights into women's safety, education, household conditions, health, and domestic violence through data visualization and statistical analysis.

---

## Objectives

- Analyze long-term trends in crimes against women (2001–2023).
- Examine the trend of domestic violence cases in India.
- Compare crime statistics across Indian states.
- Study crime rates and charge-sheeting rates.
- Explore relationships between crime and demographic indicators.
- Analyze women's education, early marriage, household infrastructure, and health using NFHS-5.
- Provide integrated insights using multiple public datasets.

---

## Datasets Used

### 1. National Crime Records Bureau (NCRB)

- Crimes Against Women (2001–2023)
- Crime in India Report 2023 (State-wise Tables)

### 2. Census of India 2011

- State Population
- Literacy Rate
- Female Population Percentage

### 3. National Family Health Survey (NFHS-5)

District-level indicators including:

- Women's Literacy
- Higher Education
- Early Marriage
- Household Infrastructure
- Clean Cooking Fuel
- Electricity Access
- Sanitation
- Women's Anaemia

---

## Repository Structure

```text
DOMESTIC_VIOLENCE_INDIA/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Preparation.ipynb
│   ├── 02_clean_nfhs.ipynb
│   ├── 03_extract_ncrb_2023.ipynb
│   └── 04_Domestic_Violence_Analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Project Workflow

```
Raw Datasets
      │
      ▼
Data Cleaning & Preprocessing
      │
      ▼
Feature Engineering
      │
      ▼
Exploratory Data Analysis
      │
      ├── National Crime Trend Analysis
      ├── State-wise Crime Analysis
      ├── Census-based Analysis
      ├── NFHS-5 District Analysis
      └── Integrated Insights
      │
      ▼
Conclusions & Recommendations
```

---

## Analysis Performed

### Part A – National Crime Trend Analysis

- Total Crimes Against Women (2001–2023)
- Domestic Violence Trend
- Top Crime Categories
- Crime Category Trends
- Percentage Contribution
- Year-over-Year Growth
- CAGR Analysis
- Heatmaps
- Crime Ranking
- Summary Statistics

---

### Part B – State-wise Crime Analysis

- Top States by Total Crimes
- Top States by Crime Rate
- Top States by Charge-sheeting Rate
- Literacy vs Crime Rate
- Female Population vs Crime Rate
- Population vs Total Crimes
- Correlation Heatmap
- Cruelty by Husband or His Relatives (Section 498A IPC)
- Dowry Death Cases
- Abetment to Suicide of Women

---

### Part C – NFHS-5 District Analysis

- Dataset Inspection
- Women's Education
- Early Marriage
- Household Infrastructure
- Women's Anaemia
- Correlation Analysis
- Integrated Socio-demographic Insights

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Camelot
- Tabula
- PDF Data Extraction

---

## Key Findings

- Crimes against women have generally increased over the study period.
- Domestic violence remains one of the most frequently reported crimes against women.
- Significant differences exist in crime rates across Indian states.
- States vary considerably in charge-sheeting rates and reported offences.
- Women's education and early marriage exhibit strong socio-demographic variation across districts.
- Household infrastructure and women's health indicators differ substantially between districts.
- Integrating crime statistics with socio-demographic indicators provides a broader understanding of women's safety and well-being.

---

## How to Run

### Clone the repository

```bash
git clone https://github.com/Navjot-21/Domestic_violence_and_crime_against_women_analysis.git
```

### Navigate to the project

```bash
cd <repository-name>
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
notebooks/04_Domestic_Violence_Analysis.ipynb
```

---

## Future Scope

- Perform district-level crime analysis when comparable data becomes available.
- Develop predictive models for crime trend forecasting.
- Build an interactive Power BI or Tableau dashboard.
- Incorporate additional socio-economic indicators such as employment, poverty, and urbanization.
- Extend the analysis using spatial (GIS-based) visualization techniques.

---

## Data Sources

- National Crime Records Bureau (NCRB)
- National Family Health Survey (NFHS-5)
- Census of India 2011
- Government of India Open Data Portal

---

