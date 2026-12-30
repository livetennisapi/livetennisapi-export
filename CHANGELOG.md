# Changelog

## 0.1.1 (2026-12-30)

- The `rankings` dataset needs ULTRA. The rankings listing moved from PRO to ULTRA on 30 December 2026.
  A Pro subscription that was active when the change took effect keeps it while it runs.
- A refused request now prints the plan the API names in its 403 answer. When the answer names none, it says "a higher plan".

## 0.1.0 (2026-11-09)

First release.

- The `livetennisapi-export` command and a Python API (`fetch`, `write`, `export`, `to_dataframe`).
- Six datasets: `matches`, `fixtures`, `players`, `player`, `rankings` and `tournaments`.
- CSV, JSON Lines and Parquet output. Parquet comes with the `parquet` extra.
- Paging follows `meta.has_more`, and nothing is written until every page has arrived.
