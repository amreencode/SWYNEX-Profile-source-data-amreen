# SWYNEX Data Engineering Internship
## Task 01 – Source Data Profiling

### Project Overview
As part of my SWYNEX Data Engineering Internship, I completed this task using a simulated retail dataset. My main objective was to understand the source data, check its quality, verify unique IDs and validate timestamps.

### Tools and Technologies
- Python
- Pandas
- Google Colab

### Dataset Information
The dataset contains 160 records and 6 columns:

| Column | Description |
|---|---|
| event_id | Unique synthetic event identifier |
| order_id | Synthetic order identifier |
| updated_at | Date and time of the record update |
| region | Fictional region |
| amount | Fictional transaction amount |
| status | Record status |

### Work Performed

**1. Dataset Exploration**

I loaded the CSV file into Google Colab using Pandas and checked the dataset structure, number of records, columns and data types.

**2. Data Quality Checks**

I checked for missing values and duplicate records.

Results:
- Missing values: 0
- Duplicate rows: 0

**3. ID Uniqueness Check**

I verified the uniqueness of both identifiers.

- Total unique event IDs: 160
- Duplicate event IDs: 0
- Total unique order IDs: 160
- Duplicate order IDs: 0

**4. Timestamp Validation**

I converted the `updated_at` column into a datetime format and checked for invalid timestamps.

Results:
- Invalid timestamps: 0
- Unique timestamps: 160
- Earliest timestamp: 2026-01-01 08:00:00 UTC
- Latest timestamp: 2026-01-07 23:00:00 UTC
- Chronological order: True

**5. Data Validation Testing**

I created and executed three test cases to check whether the validation logic works correctly.

| Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|
| Normal dataset | Accepted | Accepted | PASS |
| Empty dataset | Rejected | Rejected | PASS |
| Duplicate event ID | Rejected | Rejected | PASS |

### Data Summary

**Region Distribution**

| Region | Records |
|---|---:|
| South | 47 |
| East | 41 |
| North | 40 |
| West | 32 |

**Status Distribution**

| Status | Records |
|---|---:|
| Pending | 62 |
| Closed | 51 |
| Open | 47 |

### Project Files
- `practice-data.csv` – Original source dataset
- `data-dictionary (1).csv` – Dataset field descriptions
- `profiled-output.csv` – Final profiled dataset
- `validation-results.csv` – Test case results
- `Screenshots/` – Screenshots of the work and validation outputs

### Conclusion
I successfully completed the source data profiling task using Python and Pandas. I learned how to explore a dataset, identify data quality issues, verify unique identifiers, validate timestamps and perform basic validation testing.

This task gave me practical experience in handling and understanding structured data as part of my Data Engineering learning journey.
