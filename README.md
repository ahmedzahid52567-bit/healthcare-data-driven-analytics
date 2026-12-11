# Healthcare Data-Driven Analytics

A Power BI dashboard that turns 15,757 cardiac-care admissions into decisions doctors and hospitals can act on.

**Student:** Zahid Ahmed
**Program:** VOIS For Tech x Edunet Foundation — Power BI DIY Project (December 2026)

## Problem statement

- **No single view.** Admission, diagnosis, lab and outcome data sit in separate Excel sheets, so no one sees the full picture of a ward.
- **Risk is spotted late.** Emergency cases, heart failure and shock look the same on a list — until the outcome is already decided.
- **Repeat visits are invisible.** 12,244 patients made 15,757 admissions. 2,598 patients came back 2 or more times, up to 17 times.
- **Beds and ICU time are planned blind.** Average ICU stay is 3.8 days, but emergency patients stay 4.6 days and OPD patients 2.0 days.

## Dataset

| File | Rows | What it is |
|---|---:|---|
| Patient Details | 15,757 admissions | 56 columns: admission/discharge dates, age, gender, rural/urban, emergency/OPD, ICU stay days, outcome, comorbidities, diagnoses, labs |
| Admission Details | 12,244 patients | Admission No + Name, joined many-to-one on Admission No |

Coverage: Jan 2017 – Mar 2019 (2019 covers mainly Jan–Mar: 2,341 of 2,397 rows in 2019).

> The raw Excel files are **not** in this repository. They contain patient-level records and are kept out for privacy. Aggregated results are in `data/`.

## Dashboard pages

1. **Overview** — KPI cards (total admissions, total patients, discharge %, expiry %), outcome donut, most common conditions, admissions by year.
2. **Who is at risk** — expiry rate by admission type, age group and condition, plus average ICU stay by admission type. Slicers: gender, rural/urban, admission type, year.
3. **Patient detail** — search by Admission No: age, gender, diagnosis, labs and outcome. No patient names on pages 1–2.

## Key results (recomputed from the source files)

- Discharge 13,756 (87.3%) · Expiry 1,105 (7.0%) · DAMA 896 (5.7%)
- Emergency 10,924 (69.3%), OPD 4,833 (30.7%) — emergency expiry 9.9% vs OPD 0.6%
- Mean age 61.4 (median 62) · Male 63.4%, Female 36.6% · Urban 76.6%, Rural 23.4%
- Average ICU stay 3.8 days (median 3) — Emergency 4.6 days, OPD 2.0 days
- Most common conditions: CAD 67.0%, Hypertension 48.6%, ACS 36.6%, Diabetes 32.3%, Heart Failure 28.9%, AKI 22.2%, STEMI 14.0%
- Highest expiry: Shock 71.6% (735 patients), Cardiogenic Shock 47.6% (944), AKI 16.2%, Heart Failure 14.1%, Age 75+ 10.8%

## DAX measures

See [`dax/measures.dax`](dax/measures.dax) for the full list. The core measures:

```dax
Total Admissions = COUNTROWS('Patient Details')

Total Patients = DISTINCTCOUNT('Patient Details'[Admission No])

Expiry Rate % =
DIVIDE(
    CALCULATE(COUNTROWS('Patient Details'), 'Patient Details'[OUTCOME] = "EXPIRY"),
    [Total Admissions]
) * 100

Avg ICU Stay = AVERAGE('Patient Details'[duration of intensive unit stay])
```

## Data quality — stated honestly

- BNP is missing in 57.6% of rows (9,081 of 15,757), so it is not used as a KPI. EF is missing in 10.1% (1,599 rows).
- In about 1,246 rows (7.9%) the discharge date is before the admission date, so length of stay is never calculated from those dates — ICU stay days are used instead.
- Smoking/alcohol flags are not presented as risk findings: in this file they do not behave like clean risk factors (diabetes, hypertension and CAD groups show lower expiry), so they are left out of the findings.

## Files

- `Zahid_Ahmed_Healthcare_Analytics.pbix` — the Power BI project itself (open in Power BI Desktop; Overview card should show 15,757). Binary file — uploaded separately, see below.
- `Zahid_Ahmed_Healthcare_DIY_Project_Template.pptx` — the DIY Project presentation in the VOIS template. Binary file — uploaded separately.
- `vois-healthcare-powerbi-build-guide.pdf` — step-by-step build guide. Binary file — uploaded separately.
- `dax/measures.dax` — all DAX measures and helper columns.
- `docs/` — build note, data dictionary, and the full presentation text.
- `data/` — aggregated result tables (CSV). No patient-level data.

## How to open the project

1. Download `Zahid_Ahmed_Healthcare_Analytics.pbix`.
2. Open it in Microsoft Power BI Desktop (double-click, or File > Open).
3. Check the Overview page: Total Admissions should show **15,757** and Total Patients **12,244**.

## End users

Doctors and ICU team, hospital management, nursing and ward staff, and patients and families. No patient is named on any dashboard page; names stay in the source file only.
