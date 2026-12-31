# Level 1 · Task 3 — Cleaning Data

**Oasis Infobyte Data Analytics Internship**
**Ibrahim Megahed**

| | |
|---|---|
| **Notebook** | [`OIBSIP_DA_Task3_Data_Cleaning_IbrahimMegahed.ipynb`](OIBSIP_DA_Task3_Data_Cleaning_IbrahimMegahed.ipynb) |
| **Language / tools** | Python 3, pandas, numpy, matplotlib, seaborn |
| **Runtime** | about 8 seconds end to end |
| **Charts** | 6 PNG files in this folder |

## What this task is

Take a genuinely messy public dataset and clean it, documenting every decision: what was wrong, how many rows it touched, what I did, and why I did it that way instead of the obvious alternative. The notebook ends with a before-and-after comparison and an eleven-row decision log, so the cleaning is auditable rather than invisible.

The rule throughout: **no silent changes.** Nothing is dropped without a printed reason, and where a column was left alone deliberately (the "duplicate" rows), the notebook explains why deleting them would have been the wrong call.

## The dataset

| | |
|---|---|
| **Name** | Food Inspections |
| **Publisher** | City of Chicago, Department of Public Health, via the Chicago Data Portal |
| **Landing page** | <https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5> |
| **Socrata dataset id** | `4ijn-s7e5` |
| **Licence** | Public domain, published as open data by the City of Chicago |
| **Slice used** | every inspection dated 1 January 2024 to 31 March 2024 |
| **Size** | 4,267 rows, 17 columns |

**Citation**

> City of Chicago. *Food Inspections* [Dataset]. Chicago Data Portal. https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5

**Why a slice, not the whole thing.** The full dataset holds more than 300,000 inspections going back years, which is far more than this task needs and slow to run. One quarter is enough to show every cleaning problem and keeps the notebook fast. The exact query is in the notebook and reproduced here:

```
https://data.cityofchicago.org/resource/4ijn-s7e5.csv
  ?$where=inspection_date >= '2024-01-01T00:00:00' AND inspection_date < '2024-04-01T00:00:00'
  &$limit=200000
```

**Where the data files are.**

- `data/chicago_food_inspections_2024Q1.csv` — the raw download, untouched, included so the notebook runs offline
- `data/chicago_food_inspections_2024Q1_cleaned.csv` — the cleaned output, written by the notebook

## How to run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook OIBSIP_DA_Task3_Data_Cleaning_IbrahimMegahed.ipynb
```

Then **Run All**. No randomness, no network access needed, charts written into this folder.

## The problems found, and what I did

| Column | Problem | Decision | Rows affected |
|---|---|---|---|
| `inspection_date` | ISO string with a meaningless `T00:00:00.000` suffix on every row | parsed to datetime, time normalised to midnight | 4,267 |
| `location` | coordinate pair flattened into a string with newlines, duplicating `latitude`/`longitude` | verified identical to the numeric pair (4,243 of 4,243), then dropped | 4,243 |
| `latitude` / `longitude` | arrived as text | cast to float | 4,267 |
| `city` | 10 variants for one city: `CHICAGO`, `Chicago`, `chicago`, `CCHICAGO`, `CH`, plus 3 blanks | upper-cased, typos and abbreviations mapped, blanks filled from ZIP where 606xx | 5 |
| `risk` | contains `All`, a UI placeholder, not a risk level | unmapped values set to missing, column cast to ordered category | 3 |
| `facility_type` | 51 values mixing granularity, casing, slashes and a typo (`PUBLIC SHCOOL`) | grouped into 8 named buckets by ordered keyword rules; original column kept | 51 values |
| `license_` | 11 rows carry licence number `0`, which is a placeholder not an ID | zeros set to missing, added `has_license` flag | 11 |
| `zip` | stored as an integer; 50 values outside the core 60601–60661 range | cast to 5-digit text, out-of-range rows flagged not deleted | 50 |
| `violations` | free text; 1,150 rows empty, and empty means two different things | derived violation count, distinct code count, and an `inspection_completed` flag | 1,150 |
| whole row | 29 rows look like duplicates by licence and date | kept — they are separate inspections on the same day | 0 deleted |
| `dba_name` / `aka_name` | `aka_name` duplicates `dba_name` for 73.5% of rows | one canonical `business_name`; originals kept | 3,138 |

## The three findings that make this a real cleaning task

1. **The "duplicates" were not duplicates.** 29 rows repeat a licence number and an inspection date, across 58 rows in pairs. A naive `drop_duplicates(subset=['license_', 'inspection_date'])` would delete 29 of them — and in the cases I checked, it keeps the "Out of Business" record and throws away the failed inspection next to it. The file contains **zero** fully identical rows.

2. **Missing violation text meant two different things.** Of the 1,150 empty rows, 604 are inspections that happened and genuinely found nothing (mostly passes), and 546 are inspections that never happened at all — "No Entry", "Out of Business", "Not Ready", "Business Not Located". Filling all 1,150 with zero would have been right for the first group and wrong for the second.

3. **An invalid value was removed, not relabelled.** `risk` contained `All`. Setting it to missing is honest; mapping it to "Risk 1" or "Unknown" would have invented a fact.

**Result:** 4,267 rows in, 4,267 rows out, 17 columns in, 19 out, and every transformation in the log.

## Charts

| File | What it shows |
|---|---|
| `fig01_missing_before.png` | missing values by column, as downloaded |
| `fig02_missing_before_after.png` | missing values before vs after cleaning |
| `fig03_city_standardisation.png` | the city column before and after |
| `fig04_results_and_violations.png` | inspection results, and violations by result |
| `fig05_violation_counts.png` | how many violations a typical inspection records |
| `fig06_inspections_over_time.png` | weekly inspection volume and failure rate |

## What I would do next

- Join the violation codes (1 to 63) to the city's violation code table. That turns free text into a proper category and is the single biggest upgrade available here.
- Go back twelve months instead of one quarter, so seasonality and repeat offenders can be told apart.
- Deduplicate **businesses**, not rows: `EDWARDO'S PIZZA` and `Eduardo's Enoteca` share a licence. A licence plus fuzzy name match would give a proper premises table.
- Geocode the flagged addresses against a Chicago boundary file to confirm which inspections really happened outside the city.
- Turn every check in this notebook into an assertion that runs on load, so a schema change in the source data is caught before it reaches an analysis.
