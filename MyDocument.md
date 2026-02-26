# NYC Job Postings Data Analysis

## 1. Project Overview

This project analyzes NYC job posting data to extract insights related to job demand, salary distribution, education requirements, and skills associated with higher-paying roles. The dataset was processed using PySpark, and several data cleaning, transformation, and feature engineering steps were applied before performing KPI analysis.

---

# 2. Learnings

* Learned how to perform **data profiling and exploration** using PySpark.
* Understood how to handle **messy and inconsistent real-world datasets**.
* Practiced **feature engineering techniques** such as deriving average salary and extracting structured information from text fields.
* Learned how to use **window functions, aggregations, and filtering** for analytical queries.
* Improved understanding of **data preprocessing pipelines** using reusable functions.
* Gained experience in creating **visualizations for business KPIs** using Matplotlib.

---

# 3. Challenges

### 1. Inconsistent Data Formats

The `Posting_Date` column contained mixed formats such as timestamps, placeholder dates (`1900-01-01`), and even non-date text values. Cleaning and extracting valid date patterns was required before performing time-based analysis.

### 2. Unstructured Text Fields

Columns such as `Preferred_Skills` and `Min_Qual_Requirements` contained long free-text descriptions. Extracting meaningful information such as skills and education levels required text cleaning and pattern matching.

### 3. Missing and Placeholder Values

Some columns contained placeholder values like `Not Specified`, `Error Name`, or default dates. These values had to be handled during data cleaning to avoid misleading results.

### 4. Weak Correlation Analysis

The correlation between education level and salary was relatively weak because salary is influenced by multiple factors such as job category, agency, and experience.

---

# 4. Considerations

* The dataset contains **government job postings**, so salary structures follow standardized pay scales.
* Skills and qualifications were extracted using **keyword-based methods**, which may not capture all variations in skill descriptions.
* Some columns contained **high-cardinality text values**, which were not useful for analytical grouping and were removed during preprocessing.
* Salary values were represented as ranges, so an **average salary feature** was created to simplify analysis.

---

# 5. Assumptions

* The midpoint of the salary range represents the **approximate salary offered for the role**.
* Education levels were inferred from qualification text using keyword matching.
* Only relevant columns required for analysis were retained in the processed dataset.
* Skills extracted from the `Preferred_Skills` column represent **major competencies required for the role**.

---

# 6. Final Output

After data cleaning, feature engineering, and feature removal, the processed dataset was stored in a target file for further analysis and reporting.
