# Smoking and Health Analysis Dashboard

**Analyst:** Sapphire IQ Health Data Analyst  |  **Tool used:** Power BI (PBIP / PBIR + TMDL) & Python (`pandas`, `matplotlib`)

> **Disclaimer:** *For educational and exploratory analysis only. Does not establish medical diagnoses or prove causation.*

---

## 1. Project overview
This project delivers an interactive executive dashboard analyzing smoking behavior, cardiovascular metrics (blood pressure and cholesterol), organ-level records, and diagnosed health conditions across a 10,000-patient cohort. Built for the Sapphire IQ management team, it enables rapid cohort segmentation by demographics, smoking status, organ category, and blood pressure risk to surface high-priority health patterns and guide preventive wellness outreach.

## 2. Dataset
- **Source file:** `data/Smoking_Health_Analysis.csv` (kept untouched as received; cleaned copy saved separately as `data/clean_data.csv`).
- **Size:** **10,000 rows** and **15 columns** (`Patient_ID`, `Age`, `Gender`, `Region`, `Diagnosis_Date`, `Smoking_Status`, `Cigarettes_Per_Day`, `Years_Smoking`, `Diagnosed_Organ`, `Health_Condition`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, `Resting_Heart_Rate_bpm`).
- **Scope:** Covers 3 smoking statuses (`Never Smoked`, `Former Smoker`, `Current Smoker`), 5 organ categories (`Lungs`, `Heart`, `Liver`, `Kidneys`, `No Recorded Organ Condition`), and 16 health condition labels (`No Diagnosed Condition` plus 15 clinical conditions).

## 3. Data preparation
- **Checks done:** Verified **0 missing/null values** across all 15 columns and **0 duplicate `Patient_ID` records**. Trimmed leading/trailing whitespace, standardized category casing, formatted `Diagnosis_Date` as `YYYY-MM-DD`, and enforced integer/decimal data types in `data/clean_data.csv`.
- **Fields created (DAX calculated columns in `dashboard/measures_and_columns.dax`):**
  - `Age Group`: `18-29` (`<30`), `30-44` (`30–44`), `45-59` (`45–59`), `60+` (`>=60`), with `Age Group Sort` for logical ordering.
  - `BP Risk Category`: `High` (`Systolic >= 140` or `Diastolic >= 90`), `Elevated` (`Systolic >= 120` or `Diastolic >= 80`), else `Lower Range`, with `BP Risk Sort`.
  - `Smoking Exposure` & `Exposure Level`: `Cigarettes_Per_Day * Years_Smoking`, bucketed into `Low` (`<= 100`), `Medium` (`101–306`), and `High` (`> 306` cigarette-years) using tertiles of active smoking exposure (`> 0`).
- **How non-recorded categories were treated:** Retained `"No Recorded Organ Condition"` (2,773 rows) and `"No Diagnosed Condition"` (4,228 rows) as explicit labels in `clean_data.csv` so visuals never show `(Blank)` categories, while excluding them in the `Patients with Organ Category` and `Patients with Health Condition` DAX measures.

## 4. KPI definitions
- **Total Patients** = `DISTINCTCOUNT(Patients[Patient_ID])` → **10,000**
- **Current Smokers** = `CALCULATE([Total Patients], Patients[Smoking_Status] = "Current Smoker")` → **3,015** (`30.1%`)
- **Patients with Organ Category** = `CALCULATE([Total Patients], NOT(ISBLANK(Patients[Diagnosed_Organ])), Patients[Diagnosed_Organ] <> "No Recorded Organ Condition")` → **7,227** (`72.3%`)
- **Patients with Health Condition** = `CALCULATE([Total Patients], NOT(ISBLANK(Patients[Health_Condition])), Patients[Health_Condition] <> "No Diagnosed Condition")` → **5,772** (`57.7%`)
- **Avg Cigarettes per Day** = `DIVIDE(SUM(Patients[Cigarettes_Per_Day]), COUNTROWS(Patients), 0)` → **5.2** overall (**17.1** among Current Smokers)
- **Avg Cholesterol** = `DIVIDE(SUM(Patients[Total_Cholesterol_mg_dL]), COUNTROWS(Patients), 0)` → **196.9 mg/dL**
- **Current Smoker %** = `DIVIDE([Current Smokers], [Total Patients], 0)` → **30.1%**

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

*(Full-page PDF export also available at `screenshots/dashboard.pdf`.)*

## 6. Key findings
1. **Substantial active smoking cohort:** **30.1% (3,015)** of patients are Current Smokers averaging **17.1 cigarettes/day**, alongside **27.2% (2,722)** Former Smokers and **42.6% (4,263)** Never Smoked.
2. **Older adults carry the largest current-smoker volume:** Current smoker counts rise steadily across age brackets from **508** (`18-29`), **668** (`30-44`), and **715** (`45-59`) to **1,124** (`60+`).
3. **Blood pressure risk is elevated among current smokers:** Current smoking is associated with a higher share of **High BP** (**27.5%**) compared to Former Smokers (**22.8%**) and Never Smoked (**23.4%**).
4. **Respiratory and cardiac categories dominate recorded organs:** **72.3% (7,227)** of patients have a recorded organ category, led by **Lungs (2,792)** and **Heart (2,197)**; **57.7% (5,772)** have a diagnosed condition, most commonly **COPD (717)** and **Reduced Lung Function (689)**.
5. **Cholesterol shifts modestly with BP risk:** Average total cholesterol increases slightly across BP Risk Categories from **195.4 mg/dL** (`Lower Range`, n=2,500) to **197.2 mg/dL** (`Elevated`, n=5,053) and **197.9 mg/dL** (`High`, n=2,447).

## 7. Recommendations
1. **Prioritize smoking-cessation outreach for adults aged 45+:** Because the `60+` (**1,124**) and `45-59` (**715**) cohorts account for **61.0%** of all Current Smokers, targeted cessation programs in these age groups can address the largest share of active exposure.
2. **Pair blood-pressure screening with smoking-status intake:** Since Current Smokers show a **27.5%** High-BP rate versus **23.4%** for Never Smoked, routine hypertension screening during smoking-cessation consults can help flag elevated cardiovascular risk early.
3. **Focus preventive respiratory & cardiac monitoring on active-exposure tiers:** With **Lungs (2,792)** and **Heart (2,197)** representing the top recorded organ categories and **COPD (717)** the top diagnosis, pulmonary and cardiac screening workflows should be prioritized for patients with `Medium` (`101–306`) and `High` (`> 306` cigarette-years) exposure.

## 8. How to use the dashboard
- Use the top slicer bar (**Gender**, **Age Group**, **Smoking Status**, **Organ Category**, and **BP Risk Category**) to filter all 4 KPI cards and all 6 analytical visuals simultaneously.
- Click any bar, donut slice, or matrix cell to cross-filter and cross-highlight related visuals across the page.
- Open `dashboard/Smoking_Health_Dashboard.pbip` in **Power BI Desktop** (Windows) to interact with live slicers and tooltips, or view `screenshots/dashboard.png` / `screenshots/dashboard.pdf` for a static full-page snapshot.

## 9. Limitations
- **Cross-sectional & observational:** The dataset captures a single-point snapshot and does not support longitudinal tracking or causal claims.
- **Former-smoker exposure proxy:** `Cigarettes_Per_Day` is recorded as `0` for Former Smokers, so `Cigarettes_Per_Day * Years_Smoking` reflects current active exposure rather than historical pack-years for former smokers.
- **Platform note:** Built as a Power BI Project (`PBIP` / `PBIR` + `TMDL`) because Power BI Desktop is not natively available on macOS; opening in Power BI Desktop on Windows compiles the `.pbix` model directly.
