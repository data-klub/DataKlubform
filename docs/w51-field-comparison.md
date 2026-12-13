# W51: Field comparison in Databricks (Kubilay + Alperen)

## Goal

Kubilay generated the fake house data himself; it is not modelled on one site. We check it
against real OLX and Otodom listings that anyone can see online, and find what we should add.
Someone could later buy or parse data from OLX or Otodom, and the fake data should have the same
fields and value formats, so the pipeline works unchanged. We also practise Python (pandas) and
SQL in Databricks Free Edition.

- **Time:** about 1.5–2 hours of work each.
- **Joint review:** Wednesday 2026-12-16, 1 hour.

## Rules

- Each of us uses our own free workspace. We share through GitHub, not a shared workspace.
- Column names in English, listing content in Polish with diacritics, prices in PLN.
- Type the real field lists by hand while looking at public listings, as **shapes** (for example
  "two-digit number + m²"). Do not copy real listing text, seller names or phones. Do not commit
  real data. Never bypass Otodom's bot protection.
- Text files are UTF-8 with LF.

## Layout (same for both of us)

Catalog `house_prices` with schemas `bronze`, `silver`, `gold`. Volume `house_prices.bronze.files`
for uploaded files. Bronze holds raw data (`bronze.fake_sample`); silver holds tables we compute.

```sql
CREATE CATALOG IF NOT EXISTS house_prices;
CREATE SCHEMA IF NOT EXISTS house_prices.bronze;
CREATE SCHEMA IF NOT EXISTS house_prices.silver;
CREATE SCHEMA IF NOT EXISTS house_prices.gold;
CREATE VOLUME IF NOT EXISTS house_prices.bronze.files;
```

Create notebooks in your own workspace: **Workspace → Create → Notebook**, language Python,
compute **Serverless**. Run a cell with `Shift+Enter`. Start a cell with `%sql` to write SQL.

## Tasks

| # | Task | Who | Time |
|---|---|---|---|
| 1 | Load the fake sample into `bronze.fake_sample` | both | 15 min |
| 2 | Build the fake field catalog, save to `silver.fake_field_catalog` | both | 20 min |
| 3 | Type the real field catalog as a CSV. Alperen: OLX. Kubilay: Otodom. | one site each | 30–40 min |
| 4 | Load the CSV into `silver.real_field_catalog`, add `canonical_field` | each | 20 min |
| 5 | SQL gap check with a `FULL OUTER JOIN` | each | 20 min |
| 6 | If time is left: compare value formats of 3 matched fields | each | 15 min |

### Task 1: Load the sample

Upload the generator's parquet file: **Catalog → house_prices → bronze → files → Upload to this
volume**. Check the file name:

```python
display(dbutils.fs.ls("/Volumes/house_prices/bronze/files/"))
```

Create the table from the file (no empty table first; parquet carries its own schema):

```sql
%sql
DROP TABLE IF EXISTS house_prices.bronze.fake_sample;

CREATE TABLE house_prices.bronze.fake_sample AS
SELECT * FROM read_files(
  '/Volumes/house_prices/bronze/files/fake_sample.parquet',   -- use the exact name from the listing
  format => 'parquet'
);
```

Check it: `SELECT COUNT(*) FROM house_prices.bronze.fake_sample;` and
`DESCRIBE house_prices.bronze.fake_sample;`. "No rows returned" after `CREATE TABLE` is normal.

### Task 2: Fake field catalog

```python
import pandas as pd

df = spark.table("house_prices.bronze.fake_sample").toPandas()

catalog = pd.DataFrame({
    "source": "fake",
    "field_name": df.columns,
    "dtype": df.dtypes.astype(str).values,
    "null_share": df.isna().mean().round(2).values,
    # TODO: example_value = first non-null value per column, as text
})

spark.createDataFrame(catalog).write.mode("overwrite").saveAsTable(
    "house_prices.silver.fake_field_catalog")
```

Hints for `example_value`: `df[col].dropna()`, `.iloc[0]`, `str(...)`. What happens for a column
that is entirely null?

### Task 3: Real field catalog (CSV, typed by hand)

Look at 3–5 public listings on your site. One row per visible field:

```
source,polish_label,field_name_en,type_guess,example_shape
otodom,Powierzchnia,area_m2,number,"two-digit number + m²"
```

Keep Polish labels with diacritics. Save as UTF-8, upload to the volume.

### Task 4: Load it and map

```python
real = pd.read_csv("/Volumes/house_prices/bronze/files/real_fields_otodom.csv")   # your file name
spark.createDataFrame(real).write.mode("overwrite").saveAsTable(
    "house_prices.silver.real_field_catalog")
```

Then add a `canonical_field` column to both catalogs: the same name for fields that mean the same
thing (decide which ones do), blank when there is no match.

### Task 5: Gap check

```sql
%sql
SELECT r.polish_label, r.field_name_en, f.field_name AS fake_field
FROM house_prices.silver.real_field_catalog r
FULL OUTER JOIN house_prices.silver.fake_field_catalog f
  ON r.canonical_field = f.canonical_field
WHERE f.field_name IS NULL OR r.field_name_en IS NULL
```

Questions to answer: which real fields are missing from the fake data? Which fake fields are on no
site? How many gaps per site (`GROUP BY source`)? Why a `FULL OUTER JOIN` and not an `INNER JOIN`?

### Task 6 (optional): Value formats

Pick 3 matched fields. Compare the formats: text or number, decimal comma, labels like "parter" for
the floor. This shows what silver parsing would have to do.

## Share your work

Export each notebook (**File → Export → Source file**), and commit the `.py` and CSV files on a
branch under `databricks/`. Do not edit the `# Databricks notebook source` and
`# COMMAND ----------` lines. To use a partner's notebook: **Workspace → Import**.

## Wednesday agenda (60 min)

1. Compare the two real catalogs: which fields do both sites share? (10 min)
2. Go through the gaps one by one: add, skip or later. (30 min)
3. Pick the top missing fields, with a proposed English name and Polish label each. (15 min)
4. Leftovers go to `docs/backlog-inbox.md` until the tracker is decided. (5 min)

Bring: the gap table, your list of fields you were unsure how to map, and your CSV.

## Open decisions (the team decides)

- Thursday 2026-12-17: GitHub Issues or Linear (ADR 0010, still Proposed).
- The volume and tables both live in `bronze`, and there is no `raw` schema. The repo spec still
  says `raw.landing`, so this needs to be raised with the team.
