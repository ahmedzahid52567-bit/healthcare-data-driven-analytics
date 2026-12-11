# Data dictionary

## Patient Details (15,757 rows, 56 columns in the source file)

Key columns used in the dashboard:

| Column | Meaning | Notes |
|---|---|---|
| Admission No | Patient identifier | Joins to Admission Details; 12,244 distinct values |
| D.O.A | Date of admission | Real dates, 2017-01-04 to 2019-12-03 (mainly Jan 2017 – Mar 2019) |
| D.O.D | Date of discharge/death | Unreliable: before D.O.A in about 7.9% of rows. Not used for stay length |
| AGE | Age in years | Mean 61.4, median 62, range 4–110 |
| GENDER | M / F | Male 63.4%, Female 36.6% |
| RURAL | R = rural, U = urban | Urban 76.6%, Rural 23.4% |
| TYPE OF ADMISSION-EMERGENCY/OPD | E = emergency, O = OPD | Emergency 69.3%, OPD 30.7% |
| duration of intensive unit stay | ICU stay in days | Mean 3.8, median 3, max 58 |
| OUTCOME | DISCHARGE / EXPIRY / DAMA | 87.3% / 7.0% / 5.7% |
| DM, HTN, CAD, CKD | Diabetes, hypertension, coronary artery disease, chronic kidney disease (0/1) | CAD 67.0%, HTN 48.6%, DM 32.3%, CKD 9.8% |
| ACS, STEMI, HEART FAILURE, AKI | Acute coronary syndrome, ST-elevation MI, heart failure, acute kidney injury (0/1) | ACS 36.6%, Heart Failure 28.9%, AKI 22.2%, STEMI 14.0% |
| CARDIOGENIC SHOCK, SHOCK | Shock flags (0/1) | Highest expiry groups: 47.6% and 71.6% |
| HB, TLC, PLATELETS, GLUCOSE, UREA, CREATININE | Lab values | Small missing counts, left blank |
| BNP | B-type natriuretic peptide | Missing in 57.6% of rows — not used as a KPI |
| EF | Ejection fraction (%) | Missing in 10.1% of rows; mean 43.5, median 42 |

## Admission Details (12,244 rows, 2 columns)

| Column | Meaning |
|---|---|
| Admission No | Patient identifier (one row per patient) |
| Name | Patient name — kept out of this repository and off dashboard pages 1–2 |

## Helper columns added in the model

- `Year` = YEAR(D.O.A)
- `Age Group` = <=30, 31-45, 46-60, 61-75, 75+
