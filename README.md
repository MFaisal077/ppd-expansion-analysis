# London Borough Expansion Analysis

> **In progress.** The data is loaded, cleaned and checked, and two of the five
> metrics (rental yield and price growth) are built. The other three metrics,
> the final ranking, the dashboard and the memo are still to come.

Which two London boroughs should a lettings and sales agency open new branches
in? This project ranks the 32 London boroughs on five metrics (price growth,
sales volume trend, price volatility, gross rental yield and affordability),
using public data led by HM Land Registry Price Paid Data, 2015 to 2025.

The client is fictional; this is a portfolio project. The full brief, including
metric definitions, weights and data quality rules, is in
`Project Brief London Borough Expansion Analysis (HM Land Registry Price Paid Data).docx`.

## What the data shows so far

These are early patterns, not a recommendation.

- **Where rents pay best, prices have mostly risen fastest.** Barking and
  Dagenham is 1st for yield (8.5%) and 2nd for price growth (3.5% a year).
  Hammersmith and Fulham is last on both.
- **Outer London rose while much of the centre fell.** From 2020 to 2025 the
  median price rose in 21 boroughs, fell in 10 and was flat in Islington.
- **Every borough sold fewer homes in 2025 than in 2022.** London as a whole was
  down 13.7%.

<img src="docs/figures/yield_vs_growth.png" width="560" alt="Scatter chart of rental yield against yearly price growth for the 32 London boroughs">

## How it is built

A layered warehouse in PostgreSQL, each layer built by numbered SQL files:

| Layer | Schema | What it holds | Status |
|---|---|---|---|
| Raw | `raw` | Source files loaded as text, unchanged | Done |
| Staging | `stg` | Typed columns, out-of-scope rows removed, every drop counted with a reason | Done |
| Core | `core` | One row per sale, joined to its borough through the postcode directory | Done |
| Marts | `mart` | Borough-by-year medians and the five metrics | Medians, growth and yield done; affordability, sales trend and volatility to do |
| Scoring | `mart` | Rescaled, weighted ranking and weight sensitivity | To do |

Data quality checks write to `qa.check_log`. A failed check stops the build.

## Prerequisites

- Python 3.10 or newer (developed on 3.14)
- PostgreSQL 15 or newer (developed on 18)
- About 10 GB of free disk space: 6 GB of source files, plus the database

## Setup

**1. Clone and install**

```bash
git clone https://github.com/MFaisal077/ppd-expansion-analysis.git
cd ppd-expansion-analysis
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
```

**2. Create the database**

```bash
createdb -U postgres -h localhost ppd_expansion
```

Store the password in a password file rather than on the command line, so the
scripts can connect without prompting:

- Windows: `%APPDATA%\postgresql\pgpass.conf`
- macOS / Linux: `~/.pgpass` (then `chmod 600 ~/.pgpass`)

containing one line:

```
localhost:5432:*:postgres:YOUR_PASSWORD
```

The scripts connect to `host=localhost dbname=ppd_expansion user=postgres` by
default. To use something else, set `DATABASE_URL` or pass `--dsn`.

## Get the data

Source files are not in the repository (about 6 GB). Only
`data/raw/MANIFEST.csv` (file sizes and SHA-256 hashes) and
`data/raw/ppd_profile.csv` are committed, so you can check your copies match.

**Price Paid Data** downloads automatically:

```bash
python raw_data/collect_data.py
```

This fetches the 2015 to 2025 yearly files into `data/raw/ppd/`, rewrites the
manifest and profile, and reports which manual downloads are missing. HM Land
Registry regenerates the yearly files every month, so a fresh download may not
match the committed hashes; that is expected.

**Three files must be downloaded by hand.** `python raw_data/collect_data.py --manual`
prints the links. Put them here:

| Dataset | Save to | Notes |
|---|---|---|
| ONS Postcode Directory, August 2026 | `data/raw/onspd/` | Unzip in place, keeping the `Data`, `Documents` and `User Guide` folders |
| ASHE Table 8, 2025 provisional | `data/raw/ashe/` | Residence-based earnings. The loader uses Table 8.7a (annual pay) and 8.7b (its CVs) |
| Private rental market in London, April 2025 to March 2026 | `data/raw/rents/` | ONS ad hoc release, one xlsx |

Then confirm everything is in place:

```bash
python raw_data/collect_data.py --report-only
```

## Load the raw layer

```bash
python scripts/load_raw.py
```

This creates the schemas and raw tables, then loads:

| Table | Source | Rows (approx.) |
|---|---|---|
| `raw.ppd` | Price Paid yearly files, England and Wales | 11.1 million |
| `raw.onspd` | Postcode directory, whole UK | 2.7 million |
| `raw.lad_names` | Local authority codes and names | 361 |
| `raw.ashe_table8` | ASHE 8.7a and 8.7b, every worksheet | 7,200 |
| `raw.rents_borough` | Rents by borough and bedroom category | 198 |

Every table is rebuilt on each run, so it is safe to re-run. Load and check
history is kept across runs. To see the latest results:

```sql
SELECT * FROM qa.check_log WHERE run_id = (SELECT max(run_id) FROM qa.check_log);
SELECT * FROM raw.load_log  WHERE run_id = (SELECT max(run_id) FROM raw.load_log);
```

## Build staging

Run the staging SQL against the database, in pgAdmin's Query Tool or with psql:

```bash
psql -U postgres -h localhost -d ppd_expansion -f sql/02_stg_ppd.sql
```

This builds `stg.ppd` (10.6 million sales in scope, with real types) and
`stg.ppd_dropped` (627,291 excluded sales, each with a reason). Every raw row
lands in exactly one of the two:

```sql
SELECT reason, count(*) FROM stg.ppd_dropped GROUP BY reason;
```

Then the three smaller sources:

```bash
psql -U postgres -h localhost -d ppd_expansion -f sql/03_stg_inputs.sql
```

This builds `stg.borough` (the 33 London areas, 32 of them ranked),
`stg.earnings` (median full-time pay with its quality band) and `stg.rents`
(2-bed median monthly rent).

## Build core

```bash
psql -U postgres -h localhost -d ppd_expansion -f sql/04_core_sales.sql
```

This builds `core.sales`: one row per London sale (1.19 million), with its
borough from the ONS Postcode Directory. Sales that Price Paid Data places in
London but that could not be given a borough go to `core.sales_unmatched` with
a reason. The file logs its checks to `qa.check_log` and stops with an error
if one fails. The postcode match rate is 99.92%.

## Build marts

```bash
psql -U postgres -h localhost -d ppd_expansion -f sql/05_mart_borough_year.sql
psql -U postgres -h localhost -d ppd_expansion -f sql/06_mart_metrics.sql
```

| Table | What it holds | Rows |
|---|---|---|
| `mart.borough_year` | Sales count and median prices per area and year, category A sales only. Medians need at least 30 sales | 363 |
| `mart.metric_growth` | Compound annual growth in median price, 2020 to 2025 | 33 |
| `mart.metric_yield` | 12 × median 2-bed monthly rent ÷ median flat price, 2025 | 33 |

## Side analysis: children councils arrange education for

The same borough-level approach, applied to a different business: a tutoring
agency that is paid by councils. It asks which London councils are responsible
for the most children who may need tuition, and which group is growing.

- **Croydon stands out.** It is 1st for looked-after children aged 5 and over
  (475), 1st for unaccompanied asylum-seeking children (94) and 3rd for children
  with an education, health and care (EHC) plan taught outside school (147).
- **Education outside school is growing.** In London that last group rose 73%
  from 2023 to 2026, from 1,255 to 2,177. Unaccompanied asylum-seeking children
  fell 28%, from 1,384 to 1,002.

<img src="docs/figures/council_tuition_need_by_borough.png" width="640" alt="Bar charts of four groups of children by London council, with Croydon highest for looked-after and asylum-seeking children">

<img src="docs/figures/council_tuition_trend.png" width="560" alt="Line chart showing education outside school rising and asylum-seeking children falling in London, 2023 to 2026">

**Where the data comes from.** All of it is published by the Department for
Education on its Explore Education Statistics site, broken down by council. The
figures were downloaded as CSV files on 3 December 2026.

| Publication | Used for | Links |
|---|---|---|
| Children looked after in England including adoptions, 2026 | Looked-after children aged 5 and over, and unaccompanied asylum-seeking children, on 31 March | [Release](https://explore-education-statistics.service.gov.uk/find-statistics/children-looked-after-in-england-including-adoptions/2026) · [Data](https://explore-education-statistics.service.gov.uk/data-catalogue/data-set/0ccea146-b4a9-4e36-a05e-f9163e40f2cb) |
| Children missing education, autumn term 2025/26 | Children not in school or educated otherwise on the autumn census day | [Release](https://explore-education-statistics.service.gov.uk/find-statistics/children-missing-education/2025-26-autumn-term) · [Data](https://explore-education-statistics.service.gov.uk/data-catalogue/data-set/5fd47e69-cc0b-4916-8fb6-431a4504974e) |
| Education, health and care plans, 2026 | Plans recorded as "Other arrangements LA": education the council arranges outside school, in January | [Release](https://explore-education-statistics.service.gov.uk/find-statistics/education-health-and-care-plans/2026) · [Data](https://explore-education-statistics.service.gov.uk/data-catalogue/data-set/262aaba5-f871-4c2f-8fba-a0d1122be74c) |

**What to keep in mind**

- The groups overlap, so they cannot be added together. Unaccompanied
  asylum-seeking children are also looked-after children.
- The figures show need, not what councils spend on tuition or who supplies it.
- The trend starts in 2023 because councils began reporting EHC plans child by
  child that year ([methodology](https://explore-education-statistics.service.gov.uk/methodology/education-health-and-care-plans)).
  Better reporting since then may explain part of the rise.
- EHC plans cover ages 0 to 25. Children missing education is rounded to the
  nearest 10. The City of London is left out of the council comparison.
- This data is not part of the PostgreSQL warehouse, and the repository does not
  yet include a script that rebuilds these two charts.

## Repository layout

```
raw_data/collect_data.py   download Price Paid Data, profile it, check manual downloads
scripts/load_raw.py        load every source into the raw schema
sql/00_create_schemas.sql  schemas, raw.load_log, qa.check_log
sql/01_raw_tables.sql      raw table definitions
sql/02_stg_ppd.sql         Price Paid staging: stg.ppd (kept) and stg.ppd_dropped (with reason)
sql/03_stg_inputs.sql      staging for the borough list, earnings and 2-bed rents
sql/04_core_sales.sql      core.sales (London sales with borough), unmatched list, checks
sql/05_mart_borough_year.sql  sales and median prices per borough and year
sql/06_mart_metrics.sql    price growth and rental yield per borough
docs/decision.md           assumptions and decisions log
docs/figures/              charts made from the data
data/raw/                  source files (git-ignored apart from the manifest and profile)
```

## Building on this

Conventions the next layers should follow:

- **Raw is never edited.** All columns are text, values exactly as in the
  file. Spreadsheet rows keep `row_num` so any value traces back to its cell.
  Typing, trimming and filtering belong in staging.
- **Number SQL files in build order** (`03_stg_...`, `04_core_...`), one layer
  or topic per file.
- **Log every check** to `qa.check_log` with `status` of `pass`, `fail` or
  `info`, and stop the build on `fail`. The brief lists the eight checks
  required (row reconciliation, unique transactions, price floor, at least 99%
  postcode match and so on).
- **Count every dropped row by reason** in staging, so raw rows equal staging
  rows plus dropped rows.

Things already learned about the data:

- The yearly Price Paid files contain only record status `A`. Status `C` and
  `D` rows appear only in the monthly change files, so the deleted-records
  check will find none here.
- The postcode directory keeps retired postcodes (`doterm` is set). Keep them,
  because older sales use them. London boroughs are `lad26cd` codes starting
  `E09`; `E09000001` is the City of London, shown but not ranked.
- ASHE suppresses unreliable estimates as `x` (the City of London, for
  example). The CV file (8.7b) gives the quality of each estimate.
- The rents file has no all-properties median per borough, only medians by
  bedroom category, and its notes warn against comparing areas.

## Decisions

Every choice that changes a number is recorded in
[docs/decision.md](docs/decision.md), with the reason and the alternative.
No decisions are open at present.

## Data sources and licences

All sources are published under the
[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

| Source | Publisher | Used for |
|---|---|---|
| [Price Paid Data](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads) | HM Land Registry | Sales and prices |
| [ONS Postcode Directory](https://geoportal.statistics.gov.uk/datasets/9e5a92a3cfb14dc7ad43d6ea7a7b8c7f/about) | Office for National Statistics | Matching each sale to its borough |
| [Earnings by place of residence, ASHE Table 8](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/datasets/placeofresidencebylocalauthorityashetable8) | Office for National Statistics | Affordability |
| [Private rental market in London, April 2025 to March 2026](https://www.ons.gov.uk/economy/inflationandpriceindices/adhocs/3389privaterentalmarketinlondonapril2025tomarch2026) | Office for National Statistics | Rental yield |
| [Explore Education Statistics](https://explore-education-statistics.service.gov.uk/) (three publications, linked above) | Department for Education | Side analysis only |

- Contains HM Land Registry data © Crown copyright and database right 2026.
- Contains OS data © Crown copyright and database right 2026.
- Contains Royal Mail data © Royal Mail copyright and database right 2026.
- Source: Office for National Statistics.
- Source: Department for Education.
