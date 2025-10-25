# Layoffs Data Analysis: SQL Data Cleaning & Exploratory Analysis

![SQL](https://img.shields.io/badge/SQL-MySQL-4479A1?logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 🎯 Project Overview

This project demonstrates a comprehensive SQL-based data analysis workflow, transforming raw layoff data into actionable business intelligence. The analysis follows a systematic two-phase approach:

1. **Data Cleaning**: Standardization, deduplication, and quality assurance
2. **Exploratory Data Analysis (EDA)**: Pattern identification, trend analysis, and insight extraction

**Technologies:** MySQL  
**Data Source:** Kaggle - Global Layoffs Dataset (2020-2023)

---

## 📊 Dataset Schema

| Column | Data Type | Description |
|--------|-----------|-------------|
| `company` | TEXT | Company name |
| `location` | TEXT | City/location of layoffs |
| `industry` | TEXT | Industry sector |
| `total_laid_off` | INT | Number of employees laid off |
| `percentage_laid_off` | TEXT | Percentage of workforce affected |
| `date` | TEXT → DATE | Date of layoff event |
| `stage` | TEXT | Company funding stage |
| `country` | TEXT | Country of operation |
| `funds_raised_millions` | INT | Total funding raised (millions USD) |

---

## 🧹 Data Cleaning Process

### 1. Remove Duplicates

Implemented `ROW_NUMBER()` window function with comprehensive partitioning across all columns to identify and eliminate duplicate records:

```sql
WITH duplicate_cte AS (
    SELECT *,
           ROW_NUMBER() OVER(
               PARTITION BY company, location, industry, 
                           total_laid_off, percentage_laid_off, `date`, 
                           stage, country, funds_raised_millions
           ) AS row_num
    FROM layoffs_staging
)
DELETE FROM layoffs_staging2
WHERE row_num > 1;
```

---

### 2. Standardize Data

**Text Normalization:**

```sql
-- Remove leading/trailing whitespace from company names
UPDATE layoffs_staging2
SET company = TRIM(company);
```

**Industry Categorization:**

```sql
-- Standardize industry name variations
UPDATE layoffs_staging2
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%';
```

**Geographic Standardization:**

```sql
-- Remove trailing periods from country names
UPDATE layoffs_staging2
SET country = TRIM(TRAILING '.' FROM country)
WHERE country LIKE 'United States%';
```

**Date Format Conversion:**

```sql
-- Convert text dates to proper DATE format
UPDATE layoffs_staging2
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y');

-- Modify column type to DATE
ALTER TABLE layoffs_staging2
MODIFY COLUMN `date` DATE;
```

---

### 3. Handle Null Values

Utilized self-join technique to populate missing industry values by cross-referencing company names:

```sql
UPDATE layoffs_staging2 t1
JOIN layoffs_staging2 t2
    ON t1.company = t2.company
SET t1.industry = t2.industry
WHERE t1.industry IS NULL 
  AND t2.industry IS NOT NULL;
```

---

### 4. Remove Invalid Records

Eliminated records lacking meaningful layoff metrics:

```sql
DELETE FROM layoffs_staging2
WHERE total_laid_off IS NULL
  AND percentage_laid_off IS NULL;
```

**Rationale:** Records without either absolute or percentage layoff data provide no analytical value for this study.

---

## 🔍 Exploratory Data Analysis

### Company-Level Analysis

```sql
-- Total layoffs by company
SELECT company, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY company
ORDER BY 2 DESC;

-- Companies with complete workforce elimination
SELECT *
FROM layoffs_staging2
WHERE percentage_laid_off = 1
ORDER BY funds_raised_millions DESC;
```

---

### Geographic Analysis

```sql
-- Layoffs by country
SELECT country, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY country
ORDER BY 2 DESC;
```

---

### Industry Analysis

```sql
-- Layoffs by industry sector
SELECT industry, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY industry
ORDER BY 2 DESC;
```

---

### Funding Stage Analysis

```sql
-- Layoffs by company funding stage
SELECT stage, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY stage
ORDER BY 2 DESC;
```

---

### Temporal Analysis

```sql
-- Annual layoff trends
SELECT YEAR(`date`), SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY YEAR(`date`)
ORDER BY 1 DESC;

-- Dataset date range
SELECT MIN(`date`), MAX(`date`)
FROM layoffs_staging2;
```

---

### Rolling Totals Analysis

Implemented window functions to calculate cumulative layoffs over time:

```sql
WITH Rolling_Total AS (
    SELECT SUBSTRING(`date`, 1, 7) AS `MONTH`, 
           SUM(total_laid_off) AS total_off
    FROM layoffs_staging2
    WHERE SUBSTRING(`date`, 1, 7) IS NOT NULL
    GROUP BY `MONTH`
    ORDER BY 1 ASC
)
SELECT `MONTH`, 
       total_off,
       SUM(total_off) OVER(ORDER BY `MONTH`) AS rolling_total
FROM Rolling_Total;
```

**Purpose:** Reveals acceleration or deceleration trends in layoff patterns that are not visible through period-over-period comparisons alone.

---

### Year-over-Year Company Rankings

Most complex query utilizing nested CTEs and advanced window functions:

```sql
WITH Company_Year (company, years, total_laid_off) AS (
    SELECT company, YEAR(`date`), SUM(total_laid_off)
    FROM layoffs_staging2
    GROUP BY company, YEAR(`date`)
), 
Company_Year_Rank AS (
    SELECT *, 
           DENSE_RANK() OVER(PARTITION BY years 
                            ORDER BY total_laid_off DESC) AS Ranking
    FROM Company_Year
    WHERE years IS NOT NULL
)
SELECT *
FROM Company_Year_Rank
WHERE Ranking <= 5;
```

**Output:** Identifies the top 5 companies with the highest layoffs for each year in the dataset, enabling year-over-year comparative analysis.

---

## 💡 Analytical Insights

### Key Findings

The exploratory analysis revealed several significant patterns:

**Industry Distribution:**
- Certain industries showed higher concentrations of layoff events
- Variation in layoff patterns across different sectors
- Industry-specific trends correlating with economic cycles

**Geographic Patterns:**
- Concentration of layoffs in specific countries and tech hubs
- Regional variation in workforce reduction strategies
- Geographic correlation with company funding stages

**Temporal Trends:**
- Identifiable peak periods of layoff activity
- Year-over-year changes in layoff volumes
- Seasonal patterns in workforce reductions

**Company Characteristics:**
- Multiple companies experienced complete workforce elimination (100% layoff rate)
- Correlation between funding stage and layoff magnitude
- Repeat layoff events among certain companies

**Business Applications:**
- Workforce planning benchmarking for HR departments
- Risk assessment indicators for investment decisions
- Market intelligence for identifying employment trends
- Strategic insights for talent acquisition planning

---

## 🛠️ SQL Techniques Demonstrated

| Category | Techniques |
|----------|-----------|
| **Window Functions** | `ROW_NUMBER()`, `DENSE_RANK()`, `SUM() OVER()`, `PARTITION BY` |
| **Advanced SQL** | Common Table Expressions (CTEs), nested CTEs, self-joins |
| **Data Cleaning** | `TRIM()`, `LIKE` pattern matching, type conversion, NULL handling |
| **Date Functions** | `STR_TO_DATE()`, `YEAR()`, `MONTH()`, `SUBSTRING()` |
| **Aggregation** | Multi-dimensional `GROUP BY`, conditional aggregation |
| **Data Transformation** | `ALTER TABLE`, `MODIFY COLUMN`, `UPDATE` with `JOIN` |

---

## 📚 References

This project follows methodologies from **Alex The Analyst's** SQL tutorial series:

- [Data Cleaning Tutorial](https://www.youtube.com/watch?v=4UltKCnnnTA&list=PLUaB-1hjhk8FE_XZ87vPPSfHqb6OcM0cF&index=19)
- [Exploratory Data Analysis Tutorial](https://www.youtube.com/watch?v=QYd-RtK58VQ&list=PLUaB-1hjhk8FE_XZ87vPPSfHqb6OcM0cF&index=20)

**Dataset:** [Kaggle - Layoffs Dataset 2022](https://www.kaggle.com/datasets/swaptr/layoffs-2022)

