# Diabetes EDA

## Dataset
- File: `diabetes_PUBLIC_unmodified.csv`
- Shape: 442 rows, 11 columns
- Columns: age, sex, bmi, bp, s1, s2, s3, s4, s5, s6, target
- Target = diabetes progression

## How to Run
1. Install:
   ```bash
   pip install pandas matplotlib
  ## Findings
   Target is slightly right-skewed. Mean = 152.1, Median = 140.5, Range 25-346, IQR 87-211 (n=442).

   BMI is associated with progression. Correlation r ≈ 0.59. Higher BMI tends to go with higher progression.

   Blood pressure is associated with progression.

    Correlation r ≈ 0.44. Higher BP tends to go with higher progression.

   ## Limitations

    Association is not causation. We cannot say BMI or BP cause progression.
    
    Limited generalisability. Only 442 patients, observational data.