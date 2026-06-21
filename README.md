# Hospital Readmission Analysis
### Data cleaning, feature engineering, and exploratory analysis of 10 years of diabetic patient records from 130 US hospitals.

---

## Project Overview

This project analyzes the **Diabetes 130-US Hospitals (1999–2008)** dataset from the UCI Machine Learning Repository — a real clinical dataset of over 100,000 hospital encounters. The goal was to clean a genuinely messy, high-dimensional healthcare dataset, engineer clinically meaningful features, and surface insights related to 30-day patient readmission risk.

Unlike typical beginner cleaning projects, this dataset required handling **informative missingness** (where a missing value is itself a clinical signal), **multi-table merging**, **medical code decoding**, and **repeat-patient leakage risk** — all of which are documented and addressed below.

---

## Dataset

- **Source:** [Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (UCI Machine Learning Repository)
- **Raw shape:** 101,766 rows × 50 columns
- **Final clean shape:** 101,766 rows × 49 columns (after drops, merges, and feature engineering)
- **Time period:** 1999–2008

---

## Project Structure

```
hospital-readmission-analysis/
├── data/
│   ├── diabetic_data.csv                       # Original raw dataset (never modified)
│   ├── IDS_mapping.csv                         # Original raw ID mapping file (3 tables stacked)
│   ├── admission_type_mapping.csv              # Extracted lookup table
│   ├── discharge_disposition_mapping.csv       # Extracted lookup table
│   ├── admission_source_mapping.csv            # Extracted lookup table
│   └── diabetic_data_cleaned.csv               # Exported clean dataset
├── 01_data_exploration.ipynb                   # Data profiling and problem identification
├── 02_data_cleaning.ipynb                      # Full cleaning + feature engineering pipeline
├── 03_visualization.ipynb                      # EDA and clinical insights
├── requirements.txt
└── README.md
```

---

## Problems Found in Raw Data

| Issue | Detail |
|-------|--------|
| `IDS_mapping.csv` structure | 3 separate lookup tables stacked vertically in a single file, separated by blank rows |
| Missing value placeholder | Dataset uses `'?'` instead of standard `NaN` |
| `weight` | ~97% missing |
| `payer_code` | ~40% missing |
| `medical_specialty` | ~49% missing |
| `max_glu_serum` | ~95% missing |
| `A1Cresult` | ~83% missing |
| `diag_1` / `diag_2` / `diag_3` | Hundreds of raw ICD-9 codes, too granular for direct analysis |
| `gender` | Contains non-real category `'Unknown/Invalid'` |
| `examide`, `citoglipton` | Zero variance — 100% single value |
| `acetohexamide`, `tolazamide`, `troglitazone`, `glimepiride-pioglitazone`, `tolbutamide` | Near-zero variance (99.96–100% single value) |
| `admission_type_id`, `discharge_disposition_id`, `admission_source_id` | Numeric codes requiring mapping to readable descriptions |
| Most categorical columns | Stored as plain string instead of `category` dtype |
| `age` | Stored as bucketed range strings, e.g. `[70-80)` |
| Repeat patients | 16,773+ patients have multiple hospital encounters — not statistically independent records |

---

## Cleaning Pipeline (Notebook 2)

### 1. Missing Value Handling
| Column | Strategy | Reasoning |
|--------|----------|-----------|
| `weight` | Dropped column | ~97% missing, no usable signal |
| `race` | Fill `'Unknown'` | Low missing rate |
| `gender` | Drop affected rows | `'Unknown/Invalid'` not a real category, negligible row loss |
| `medical_specialty` | Fill `'Unknown'` | High missing but clinically relevant — kept |
| `payer_code` | Fill `'Unknown'` | Too many rows to justify dropping |
| `max_glu_serum` / `A1Cresult` | Fill `'Not Tested'` | **Missingness is informative** — absence indicates the test was never ordered, not random data loss |
| `diag_1` / `diag_2` / `diag_3` | Fill `'Unknown'` | Small counts, no reliable recovery method |

### 2. Columns Dropped (11 total)
`weight`, `examide`, `citoglipton`, `acetohexamide`, `tolazamide`, `troglitazone`, `glimepiride-pioglitazone`, `tolbutamide` (zero/near-zero variance) and `admission_type_id`, `discharge_disposition_id`, `admission_source_id` (replaced by merged description columns).

### 3. ID Mapping
The 3 extracted lookup tables were merged into the main dataset to convert numeric codes into readable descriptions (e.g. `admission_type_id = 1` → `"Emergency"`). Several lookup entries had blank/inconsistent labels (`NaN`, `'Not Mapped'`, `'Not Available'`, `'Unknown/Invalid'`) which were standardized to a single `'Unknown'` category **before** merging to avoid fragmenting equivalent meanings.

### 4. Diagnosis Code Grouping
Raw ICD-9 codes in `diag_1/2/3` were converted into 9 broad clinical categories (Circulatory, Respiratory, Digestive, Diabetes, Injury, Musculoskeletal, Genitourinary, Neoplasms, Other) using standard ICD-9 range definitions.

### 5. Data Type Conversion
All categorical columns converted to `category` dtype **after** ID mapping and diagnosis grouping (converting numeric IDs to category before merging would have broken the merge operation).

### 6. Feature Engineering
| Feature | Description |
|---------|-------------|
| `readmitted_30` | Binary target: 1 if readmitted within 30 days |
| `total_visits` | Combined outpatient + emergency + inpatient visit count |
| `diabetes_control` | Combines A1C and glucose serum results into one clinical signal |
| `is_polypharmacy` | Binary flag for 5+ medications |
| `comorbidity_burden` | Count of unique confirmed diagnosis categories (excludes `'Unknown'`) |
| `age_numeric` | Numeric midpoint extracted from age range |
| `encounter_sequence` / `is_first_encounter` | Flags repeat patient visits to prevent data leakage in future modeling |
| `number_outpatient_log` / `number_emergency_log` | Log-transformed visit counts (raw columns retained) |

### 7. Outlier Handling
Outliers in visit-count columns were checked using the IQR method but **deliberately not capped or removed** — in this dataset, extreme values represent genuine high-risk patients (e.g. frequent ER visits), and removing them would erase the signal most relevant to readmission risk. Log-transformed versions were added alongside raw columns instead.

---

## Key Insights (Notebook 3)

- Patients with more prior inpatient visits show substantially higher 30-day readmission rates
- Poor or untested diabetes control (A1C/glucose) is associated with elevated readmission risk
- Length of hospital stay correlates only weakly with number of diagnoses (Pearson r ≈ 0.22)
- The majority of patients fall in the 60–80 age range
- Higher comorbidity burden is associated with increased readmission risk

---

## How to Run

```bash
git clone https://github.com/ABDULMOIZ-AWAN/hospital-readmission-analysis.git
cd hospital-readmission-analysis

python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

pip install -r requirements.txt

# Run notebooks in order:
# 01_data_exploration.ipynb → 02_data_cleaning.ipynb → 03_visualization.ipynb
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
ipykernel
```

---

## Tools Used

- **Python 3.13**
- **Pandas / NumPy** — data manipulation and cleaning
- **Matplotlib / Seaborn** — visualization
- **Jupyter Notebook** — interactive development
- **VS Code** — development environment

---

## Author

**Abdul Moiz**
