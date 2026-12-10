[README (1).md](https://github.com/user-attachments/files/36166382/README.1.md)
# Legalhigh -- Survey Data Analysis (Stage 1)

## Project Overview

This project analyses a customer satisfaction survey for a mid-size
corporate law firm. It demonstrates the process of generating a survey
dataset, checking and cleaning data, coding survey responses, performing
exploratory data analysis (EDA), analysing written feedback, and
carrying out statistical testing.

The project is completed using **Python in Google Colab**.

> **Dataset note:** The dataset used in this project is synthetically
> generated for educational and demonstration purposes. It does not
> contain real client responses and should not be interpreted as
> evidence about an actual law firm.

## Objectives

-   Generate at least 10,000 customer survey records.
-   Inspect and clean the dataset using Python Pandas.
-   Check missing values, duplicate records, invalid ratings, and
    inconsistent text.
-   Code Likert-scale responses and Net Promoter Score (NPS) categories.
-   Calculate Customer Satisfaction Score (CSAT) and NPS.
-   Explore customer satisfaction across services, cities, lawyers,
    communication channels, and response times.
-   Analyse open-ended feedback using keyword-based themes.
-   Use statistical methods, including a p-value and a 95% confidence
    interval, to support an analytical finding.
-   Export the cleaned dataset and analysis tables for submission.

## Tools and Technologies

-   Python
-   Google Colab
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   SciPy
-   Statsmodels

## Dataset Description

The generated dataset contains at least 10,000 records. The fields
include:

  Column                    Description
  ------------------------- -----------------------------------------
  `Client_ID`               Unique client record identifier
  `Service_Type`            Legal service received
  `Client_Type`             Customer category
  `City`                    Customer city
  `Lawyer`                  Assigned lawyer
  `Communication_Channel`   Method used to communicate
  `Response_Time`           Response time in days
  `Professionalism`         Professionalism rating from 1 to 5
  `Service_Quality`         Service quality rating from 1 to 5
  `Communication_Rating`    Communication rating from 1 to 5
  `Overall_Satisfaction`    Overall satisfaction rating from 1 to 5
  `NPS_Score`               Recommendation score from 0 to 10
  `Survey_Date`             Survey date
  `Client_Feedback`         Written customer feedback

Additional columns are created during cleaning and analysis, including
coded rating categories, NPS categories, cleaned feedback, feedback
themes, and feedback sentiment.

## Project Workflow

### 1. Data generation

A synthetic survey dataset of 10,000 records is generated using NumPy
and Pandas. The records include customer details, legal service
information, ratings, NPS scores, survey dates, and written feedback.

### 2. Data inspection and quality checks

The dataset is inspected using DataFrame information, descriptive
statistics, and checks for:

-   Missing values
-   Duplicate records
-   Unexpected categorical values
-   Invalid Likert ratings
-   Invalid NPS scores
-   Invalid response times

For demonstration, data-quality issues such as missing values, duplicate
rows, invalid ratings, and inconsistent text are introduced into a copy
of the generated dataset before cleaning.

### 3. Data cleaning

The cleaning process includes:

-   Removing duplicate records
-   Filling missing numerical values using the median
-   Removing records without client feedback for the text analysis
-   Replacing invalid ratings with missing values and imputing them
-   Trimming extra spaces and standardising text
-   Converting columns to suitable data types

The original raw data is retained separately from the cleaned DataFrame.

### 4. Response coding

Likert ratings are mapped to descriptive categories:

    Rating Category
  -------- -----------
         1 Very Poor
         2 Poor
         3 Average
         4 Good
         5 Excellent

NPS scores are grouped as:

-   **Detractors:** 0--6
-   **Passives:** 7--8
-   **Promoters:** 9--10

### 5. CSAT and NPS calculations

**Customer Satisfaction Score (CSAT)** is calculated as the percentage
of respondents whose overall satisfaction rating is 4 or 5.

`CSAT = (Number of satisfied responses / Total valid responses) × 100`

**Net Promoter Score (NPS)** is calculated as:

`NPS = Percentage of Promoters − Percentage of Detractors`

NPS ranges from -100 to +100.

### 6. Exploratory Data Analysis

Charts and summary tables are used to examine:

-   Overall satisfaction distribution
-   Satisfaction category percentages
-   Responses by legal service type
-   Average satisfaction by service type
-   Average satisfaction by city
-   Communication channel usage
-   Lawyer-wise average satisfaction
-   Response-time distribution
-   Correlations between numerical survey variables

### 7. Open-text feedback analysis

Customer comments are converted to lowercase, trimmed, and cleaned of
punctuation and special characters. A keyword-based approach identifies
themes such as:

-   Communication
-   Response Time
-   Legal Expertise
-   Professionalism
-   Pricing
-   Service Quality

Feedback is also grouped into positive, neutral, and negative categories
based on the overall satisfaction rating.

This is a basic rule-based analysis, not an advanced
natural-language-processing model.

### 8. Statistical testing

The project calculates a **95% Wilson confidence interval** for the
proportion of satisfied respondents.

An **exact binomial test** compares the observed CSAT proportion with a
70% benchmark:

-   Null hypothesis (H0): The population CSAT proportion is 70%.
-   Alternative hypothesis (H1): The population CSAT proportion is
    different from 70%.
-   Significance level: 0.05.

The p-value is interpreted against the 0.05 significance level. The
confidence interval and test result should be reported using the actual
outputs produced by the notebook.

The project also explores the relationship between response time and
customer satisfaction. Any correlation result should be interpreted as
an association, not proof that response time causes satisfaction to
change.

## Key Outputs

The notebook exports the following files:

  ------------------------------------------------------------------------------------
  File                                             Description
  ------------------------------------------------ -----------------------------------
  `Legalhigh_Cleaned_Survey_Data.csv`              Cleaned survey dataset

  `Legalhigh_EDA_Analysis.xlsx`                    Excel workbook containing cleaned
                                                   data, KPI summary, service
                                                   analysis, city analysis, and
                                                   feedback themes

  `Survey_Data_Analysis_Legalhigh_Stage_1.ipynb`   Google Colab/Jupyter notebook
                                                   containing code, outputs, and
                                                   visualisations
  ------------------------------------------------------------------------------------

The notebook also contains the statistical test results and EDA charts.

## How to Run the Project

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Upload or open the project notebook (`.ipynb`).
3.  Run the cells in order, starting with the library imports and
    dataset generation.
4.  Review the cleaning checks, analysis tables, charts, and statistical
    outputs.
5.  Run the export cells to create the CSV and Excel files.

Most required libraries are commonly available in Google Colab. If an
Excel export dependency is missing, install it with:

``` python
!pip install openpyxl
```

## Important Limitations

-   The survey records and comments are synthetic, not collected from
    real clients.
-   The synthetic ratings are generated using predefined probabilities.
    They are not independent observations from a real customer
    population.
-   NPS scores are generated separately from overall satisfaction
    ratings.
-   Feedback comments are selected according to the satisfaction rating.
    Therefore, feedback sentiment is not independent evidence of
    customer sentiment.
-   Keyword-based theme identification may miss context, synonyms,
    spelling variations, or multiple meanings.
-   Statistical significance in this synthetic dataset does not
    establish a real-world law-firm performance result.
-   Correlation does not imply causation.

## Conclusion

This project demonstrates an end-to-end Stage 1 survey analysis
workflow: dataset generation, data cleaning, response coding, CSAT and
NPS calculation, exploratory visualisation, feedback theme analysis,
statistical testing, and file export. It provides practical experience
with Python-based data analysis and communicating findings from survey
data.

------------------------------------------------------------------------

**Project:** Survey Data Analysis --- Legalhigh\
**Stage:** Stage 1 --- Data Cleaning and Exploratory Data Analysis
(EDA)\
**Environment:** Python / Google Colab
