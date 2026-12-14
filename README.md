# Graduate Employment Analysis (Singapore, 2013–2022)

**Question:** Which university degrees in Singapore offer the best career value, in terms of employment security and salary?

A data cleaning and exploratory analysis project on Singapore's graduate employment survey data, done as a pair project for a Programming for Data Analytics module.

## Data
Two graduate employment survey datasets (5,135 rows each), covering graduates from Singapore's autonomous universities from 2013 to 2022: employment rates and monthly salaries by university, school and degree.

## Data cleaning (Python, pandas)
- Merged the two datasets on a shared key column (5,135 rows × 52 columns)
- Dropped 35 completely empty columns and duplicate columns created by the merge
- Removed 108 rows with no employment data
- Converted placeholder text values (`na`, `N/A`) into proper missing values, and removed a corrupted row where the column header had been read in as data
- Filled missing salaries with the median salary of the same school, so missing values didn't distort comparisons between schools
- Converted text-stored numbers to numeric types
- Engineered two features: **salary level** (Low / Medium / High) and **employment tier** (by employment rate band)

**Result:** a clean dataset of **4,898 rows × 15 columns**.

## Analysis
- Salary distribution with salary-level thresholds (histogram with KDE)
- Salary spread across the top 15 schools (box plot)
- Employment rate trends by university over time (line chart)

## Key findings
- Most graduate salaries fall in the **S$3,000–4,000** range, with a slight right skew from a few high earners above S$5,000.
- Salaries vary noticeably between schools, both in median pay and in how widely pay is spread.
- Employment rates stay mostly in the **low-to-mid 90% range**, but fluctuate year to year. **NUS** showed the most stable employment trend.
- **Higher pay doesn't consistently mean more stable employment**, so salary alone is a poor guide to career security.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn
