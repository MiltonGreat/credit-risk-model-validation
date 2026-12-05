# Data

The raw data is **not** committed to this repository. It is the OpenIntro
extract of the Lending Club loan data (`loans_full_schema`), which is
distributed under the **Creative Commons Attribution-ShareAlike 4.0
International (CC BY-SA 4.0)** license. It is not relicensed under MIT.

## Source

- **Dataset:** `loans_full_schema` (10,000 rows, 55 columns)
- **Distribution:** the `openintro` R package (v2.4.0 or later)
- **Original:** the Lending Club historical loan data, published by Lending
  Club and distributed by OpenIntro as a teaching dataset
- **Snapshot:** loans issued in Q1 2018
- **License:** CC BY-SA 4.0

## Download

### Option 1 — from the openintro R package

- In an R session
- install.packages("openintro")
- library(openintro)
- data(loans_full_schema)
- write.csv(loans_full_schema, "data/loans_full_schema.csv", row.names = FALSE)

### Option 2 — from the OpenIntro GitHub repository

The openintro repository on GitHub publishes the CSV. The file is
loans_full_schema.csv under data-raw/. Download it and place it at
data/loans_full_schema.csv.

## Expected file

- **Name:** loans_full_schema.csv (or .tsv, if you convert it; the
    notebooks read CSV)

- **Location:** data/loans_full_schema.csv (or the project root; the
    notebooks check both)

- **Shape:** 10,000 rows, 55 columns

- **Schema:** config/ds_appendix_a.tsv is the expected column set. A file
    whose column set differs will halt NB01 with a schema set-equality error
    (LC-A03-DS v2.1 §2).

- **Content hash:** the pipeline logs the SHA-256-16 of the file on load.
    A different hash means the file is not the one the artifacts were
    produced against.

## What is not committed

- data/loans_full_schema.csv — the raw data (license, size).
- data/german_credit_data.csv — the German Credit dataset (UCI Statlog).

The German Credit dataset is the UCI Statlog German Credit data, German-named
variant. Download from the UCI Machine Learning Repository (dataset ID 144)
and save as data/german_credit_data.csv. The expected column set is in
NB05 Phase 3 (GC_EXPECTED_COLUMNS); a file whose column set differs will
halt NB05.
