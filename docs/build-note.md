# Zahid_Ahmed_Healthcare_Analytics.pbix — Build Note

**What this is:** a real Power BI file (`.pbix`) for the VOIS For Tech DIY Project —
Healthcare Data-Driven Analytics. Built 11 Dec 2026. It is **not** a web dashboard
and **not** a PPT. The PPT for the VOIS upload (`vois-diy-project-healthcare-ppt.pptx`)
is a separate file in this same folder.

## How it was built

- Built with the **pbix-mcp** Python library, version **0.9.154** (PyPI), using its
  `PBIXBuilder` API — no Power BI Desktop was available on the Linux machine that
  built it.
- Method, in order: (1) a tiny test PBIX (2 tables, 1 relationship, 1 measure,
  1 card) was built and read back successfully; (2) the full file was built;
  (3) the full file was verified by reading it back with pbix-mcp's `ModelReader`
  and by evaluating every DAX measure with its built-in DAX engine.
- **Final check still to do:** open the file in Power BI Desktop on a Windows
  laptop and confirm the Overview card shows **15,757**. That step could not be
  done here — there is no Power BI Desktop on this machine.

## Source data

- `P2-Dataset2-Healthcare_Data_Driven_Analytics.xlsx`, sheet **Patient Details** —
  15,757 rows, 56 columns.
- `P2-Daset1-Admission_Data.xlsx`, sheet **Admission Details** — 12,244 rows
  (Admission No, Name).

## Model

| Table | Rows | Columns | Notes |
|---|---|---|---|
| Patient Details | 15,757 | 54 | Fact table. D.O.A is a real date. |
| Admission Details | 12,244 | 2 | Dimension. Joined many-to-one on Admission No (Patient Details * → Admission Details 1), active, single cross-filter. |
| Condition Prevalence | 7 | 3 | Summary table computed from the data (CAD, HTN, ACS, DM, HEART FAILURE, AKI, STEMI with patient counts and %). Used only for the Overview conditions bar chart. It is **not** filtered by the page slicers — the slicers filter the Patient Details table. |

Helper columns added as physical columns in Patient Details: **Year** (year of
D.O.A) and **Age Group** (<=30, 31-45, 46-60, 61-75, 75+).

## Cleaning done before loading

- The text value **'EMPTY'** in numeric lab columns was turned into blank/null
  (never 0). That is why BNP is blank in **9,081 rows (57.6%)** — 8,441 blank cells
  plus 640 'EMPTY' cells — and EF is blank in **1,599 rows (10.1%)**.
- **D.O.D was not loaded.** It has mixed types (dates and text like '4/23/2017')
  and in **1,247 rows (7.9%)** it is before D.O.A, so no length of stay was ever
  calculated from it. ICU stay uses only the `duration of intensive unit stay`
  column. (Earlier notes said 1,246 rows; the recompute for this build counted
  1,247 — same 7.9%.)
- Also not loaded: `SNO`, `month year` (does not match D.O.A), `DOCTORS NOTE`
  (it only repeats the outcome). One `CHEST INFECTION` value was a stray `\`
  character — turned into blank.
- Binary 0/1 columns (CAD, HTN, DM, ACS, STEMI, HEART FAILURE, AKI, SHOCK,
  CARDIOGENIC SHOCK, etc.) were kept as 0/1 integers.

## DAX measures (all on 'Patient Details')

- `Total Admissions = COUNTROWS('Patient Details')`
- `Total Patients = DISTINCTCOUNT('Patient Details'[Admission No])`
- `Expiry Rate % = DIVIDE(CALCULATE(COUNTROWS('Patient Details'), 'Patient Details'[OUTCOME] = "EXPIRY"), [Total Admissions]) * 100`
- `Discharge Rate %` — same pattern with `"DISCHARGE"`
- `DAMA Rate %` — same pattern with `"DAMA"`
- `Avg ICU Stay = AVERAGE('Patient Details'[duration of intensive unit stay])`
- `Avg Age = AVERAGE('Patient Details'[AGE])`
- `Expiry Rate - Heart Failure`, `Expiry Rate - AKI`, `Expiry Rate - Shock`,
  `Expiry Rate - Cardiogenic Shock` — each is the expiry count inside that
  condition group divided by that group's total, × 100.

## Pages and visuals (23 visuals)

1. **Overview** (10 visuals) — KPI cards: Total Admissions, Total Patients,
   Discharge Rate %, Expiry Rate %, Avg ICU Stay, Avg Age, DAMA Rate %; donut
   chart of OUTCOME; bar chart of most common conditions; column chart of
   admissions by Year.
2. **Who is at risk** (11 visuals) — bar chart Expiry Rate % by admission type;
   bar chart Expiry Rate % by Age Group; cards for Shock, Cardiogenic Shock,
   AKI and Heart Failure expiry rates; bar chart Avg ICU Stay by admission type;
   slicers for GENDER, RURAL, admission type and Year.
3. **Patient detail** (2 visuals) — table with Admission No, Name, AGE, GENDER,
   HEART FAILURE, ACS, AKI, ICU stay days, OUTCOME; slicer on Admission No.
   No patient names appear on pages 1 or 2.

Note: the file has no textbox visuals — page titles come from the page names
(Overview / Who is at risk / Patient detail).

## Check numbers (all verified by DAX evaluation on the finished file)

| Check | Value |
|---|---|
| Total Admissions | 15,757 |
| Total Patients | 12,244 |
| Discharge / Expiry / DAMA | 13,756 (87.3%) / 1,105 (7.0%) / 896 (5.7%) |
| Male / Female | 9,990 (63.4%) / 5,767 (36.6%) |
| Urban / Rural | 12,077 (76.6%) / 3,680 (23.4%) |
| Emergency / OPD | 10,924 (69.3%) / 4,833 (30.7%) |
| Emergency expiry / OPD expiry | 9.9% / 0.6% |
| Mean age / median age | 61.4 / 62 |
| Mean ICU stay / median | 3.8 days / 3 days |
| Emergency ICU mean / OPD ICU mean | 4.6 / 2.0 days |
| CAD / HTN / ACS / DM / Heart Failure / AKI / STEMI | 67.0% / 48.6% / 36.6% / 32.3% / 28.9% / 22.2% / 14.0% |
| Expiry: Shock / Cardiogenic Shock / AKI / Heart Failure | 71.6% / 47.6% / 16.2% / 14.1% |
| Expiry by age: 75+ / 31–45 | 10.8% / 4.8% |
| Admissions by year: 2017 / 2018 / 2019 | 5,571 / 7,789 / 2,397 (2019 mainly Jan–Mar) |

## Verification done on the finished file

- Valid PBIX ZIP (entries: Version, [Content_Types].xml, DiagramLayout, Settings,
  Metadata, Report/Layout, DataModel). `PBIXBuilder.validate()` returned no issues.
- Read back with `ModelReader`: 3 tables, 54 + 2 + 3 columns, all 11 measures
  with the exact expressions above, relationship many-to-one active.
- Row counts read back: Patient Details 15,757; Admission Details 12,244;
  Condition Prevalence 7. BNP nulls 9,081 and EF nulls 1,599 read back exactly.
- DAX engine evaluation: **11/11 measures** reproduce the check numbers above,
  and **11/11 filter-context checks** pass (Emergency/OPD expiry, age-group
  expiry, outcome counts, admissions by year).
- All 23 visuals in Report/Layout carry a compiled query and dataTransforms.

## What Zahid must do

1. Copy `Zahid_Ahmed_Healthcare_Analytics.pbix` to his Windows laptop.
2. Open it in Power BI Desktop and confirm the Overview card shows **15,757**.
3. If a visual looks empty, click it and check its field well — the bindings are
   in the file, but this is the first time the file is opened in real Desktop.
4. For the VOIS submission, upload the **PPT** at
   voisfortech.com/attemptassignment-sm/57 (that page accepts .pptx only).
   This .pbix is the project itself, to show the trainer if asked.
