# Code Structure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Databricks_POC`](https://github.com/rseshi1/Databricks_POC)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:17 UTC

## Directory layout

```text
Databricks_POC/
  Formula1-Project-Solutions-Python-Files/
    .DS_Store
    Formula1-Project-Solutions/
      .DS_Store
      Section-06/
        mount_adls_storage-lesson-6.py
        mount_adls_storage-lesson-9.py
      Section-09-10-11/
        ingestion/
          1.ingest_circuits_file.py
          2.ingest_races_file.py
          3.ingest_constructors_file.py
          4.ingest_drivers_file.py
          5.ingest_results_file.py
          6.ingest_pit_stops_file.py
          7.ingest_lap_times_file.py
          8.ingest_qualifying_file.py
      Section-12/
        ingestion/
          0.ingest_all_files.py
          1.ingest_circuits_file.py
          2.ingest_races_file.py
          3.ingest_constructors_file.py
          4.ingest_drivers_file.py
          5.ingest_results_file.py
          6.ingest_pit_stops_file.py
          7.ingest_lap_times_file.py
          8.ingest_qualifying_file.py
      Section-14/
        .DS_Store
        trans/
          1.race_results.py
          2.driver_standings.py
          3.constructor_standings.py
      Section-16-17-18/
        .DS_Store
        analysis/
          1.find_dominant_drivers.sql
          2.find_dominant_teams.sql
          3.viz_dominant_drivers.sql
          4.viz_dominant_teams.sql
        ingestion/
          0.ingest_all_files.py
          1.ingest_circuits_file.py
          2.ingest_races_file.py
          3.ingest_constructors_file.py
          4.ingest_drivers_file.py
          5.ingest_results_file.py
          6.ingest_pit_stops_file.py
          7.ingest_lap_times_file.py
          8.ingest_qualifying_file.py
          9.create_processed_database.sql
        raw/
          1.create_raw_tables.sql
        utils/
          1.prepare_for_incremental_load.sql
      Section-19/
        includes/
          common_functions.py
          configuration.py
        ingestion/
          0.ingest_all_files.py
          1.ingest_circuits_file.py
          2.ingest_races_file.py
          3.ingest_constructors_file.py
          4.ingest_drivers_file.py
          5.ingest_results_file.py
          6.ingest_pit_stops_file.py
          7.ingest_lap_times_file.py
          8.ingest_qualifying_file.py
          9.create_processed_database.sql
        trans/
          0.create_presentation_database.sql
          1.race_results.py
          2.driver_standings.py
          3.constructor_standings.py
          4.calculated_race_results.sql
      Section-20/
        formula1/
          analysis/
            1.find_dominant_drivers.sql
            2.find_dominant_teams.sql
            3.viz_dominant_drivers.sql
            4.viz_dominant_teams.sql
          demo/
            1.filter_demo.py
            10.delta_lake_demo.py
            2.join_demo.py
            3.aggregation_demo.py
            4.sql_temp_view_demo.py
            5.sql_temp_view_demo.py
            6.sql_objects_demo.sql
            7.sql_basics_demo.sql
            8.sql_functions_demo.sql
            9.sql_joins_demo.sql
          includes/
            common_functions.py
            configuration.py
          ingestion/
            0.ingest_all_files.py
            1.ingest_circuits_file.py
            2.ingest_races_file.py
            3.ingest_constructors_file.py
            4.ingest_drivers_file.py
            5.ingest_results_file.py
            6.ingest_pit_stops_file.py
            7.ingest_lap_times_file.py
            8.ingest_qualifying_file.py
            9.create_processed_database.sql
          raw/
            1.create_raw_tables.sql
          set-up/
            mount_adls_storage.py
          trans/
            0.create_presentation_database.sql
            1.race_results.py
            2.driver_standings.py
            3.constructor_standings.py
            4.calculated_race_results.py
          utils/
  … (46 more entries)
```

## File type distribution

| Extension | Files | Lines |
| --- | --- | --- |
| .py | 89 | 7734 |
| .sql | 34 | 2353 |
| (none) | 4 | 0 |
| .mf | 1 | 0 |

## Entry points

_No conventional entry point (main/app/index/server) detected. This may be a library, a notebook collection, or a documentation repo._

## Largest files

| File | Size |
| --- | --- |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-20/formula1/demo/10.delta_lake_demo.py` | 10 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Z-End of Course/formula1/demo/10.delta_lake_demo.py` | 10 KB |
| `Formula1-Project-Solutions-Python-Files/.DS_Store` | 6 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/.DS_Store` | 6 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-14/.DS_Store` | 6 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/.DS_Store` | 6 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-20/formula1/ingestion/5.ingest_results_file.py` | 5 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Z-End of Course/formula1/ingestion/5.ingest_results_file.py` | 5 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-19/ingestion/5.ingest_results_file.py` | 5 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-20/formula1/demo/6.sql_objects_demo.sql` | 4 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Z-End of Course/formula1/demo/6.sql_objects_demo.sql` | 4 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-20/formula1/raw/1.create_raw_tables.sql` | 4 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Z-End of Course/formula1/raw/1.create_raw_tables.sql` | 4 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/raw/1.create_raw_tables.sql` | 4 KB |
| `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/ingestion/5.ingest_results_file.py` | 4 KB |

## Core modules

- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-06/mount_adls_storage-lesson-6.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-06/mount_adls_storage-lesson-9.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/1.ingest_circuits_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/2.ingest_races_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/3.ingest_constructors_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/4.ingest_drivers_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/5.ingest_results_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/6.ingest_pit_stops_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/7.ingest_lap_times_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-09-10-11/ingestion/8.ingest_qualifying_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/0.ingest_all_files.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/1.ingest_circuits_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/2.ingest_races_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/3.ingest_constructors_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/4.ingest_drivers_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/5.ingest_results_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/6.ingest_pit_stops_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/7.ingest_lap_times_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-12/ingestion/8.ingest_qualifying_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-14/trans/1.race_results.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-14/trans/2.driver_standings.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-14/trans/3.constructor_standings.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/analysis/1.find_dominant_drivers.sql`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/analysis/2.find_dominant_teams.sql`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/analysis/3.viz_dominant_drivers.sql`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/analysis/4.viz_dominant_teams.sql`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/ingestion/0.ingest_all_files.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/ingestion/1.ingest_circuits_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/ingestion/2.ingest_races_file.py`
- `Formula1-Project-Solutions-Python-Files/Formula1-Project-Solutions/Section-16-17-18/ingestion/3.ingest_constructors_file.py`
