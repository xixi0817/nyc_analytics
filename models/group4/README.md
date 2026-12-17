# CIS 9440 Group 4: NYC DOB Permits vs. 311 Construction Complaints

This folder (`models/group4`) is the **official, final dbt code** for Group 4's ELT pipeline.
Other folders in this repository (for example `assignment_work`) are homework and are not part of this project.

## Pipeline overview

| Step | Tool | Where |
|---|---|---|
| Extract + Load | 2 Google Cloud Run functions (`extract-dob-permits`, `extract-311-construction`) pull data from NYC Open Data with the Socrata API | Code: [`group4_extract_load/`](../../group4_extract_load) |
| Raw data | BigQuery dataset `group4_project` | `dob_permit_raw`, `nyc311_construction_raw` |
| Transform: staging | dbt | [`staging/`](staging) → BigQuery dataset `group4_staging` |
| Transform: star schema | dbt | [`marts/`](marts) → BigQuery dataset `group4_warehouse` |

## Folder structure

- `staging/`: `sources.yml`, `stg_dob_permit.sql`, `stg_nyc311_complaint.sql` (filtered to 01/01/2020 to 09/10/2026 and the five NYC boroughs)
- `marts/conformed/`: `dim_date`, `dim_location` (shared by both facts)
- `marts/dob_permit/`: `fact_dob_permit` + `dim_permit_type`, `dim_permit_status`, `dim_property_type`, `dim_owner_type`
- `marts/nyc311_complaint/`: `fact_311_complaint` + `dim_complaint_type`, `dim_complaint_status`

Model files use a `g4_` prefix and an alias, so the BigQuery table names have no prefix (for example `g4_fact_dob_permit.sql` → `fact_dob_permit`).

## How to run

1. Deploy the two Cloud Functions in `group4_extract_load/`: `main_dob.py` as `main.py` in `extract-dob-permits`, and `main_311.py` as `main.py` in `extract-311-construction` (entry point `ingest_socrata_data`, packages in `requirements.txt`). Set the `SOCRATA_APP_TOKEN` environment variable, then run them to load the raw tables.
2. In dbt, run `dbt build --select group4`.

Google Cloud project: `xixilin-cis-baruch26fall`.
