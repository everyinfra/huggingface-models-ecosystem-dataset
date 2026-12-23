# Hugging Face Models Ecosystem Metadata, Downloads & Likes Dataset

> Large-scale snapshot of open-source Hugging Face models with tags, likes, downloads, and pipeline tasks — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-5,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`5,000` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/huggingface-models-ecosystem-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Huggingface-Models.parquet` | 5,000 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/huggingface-models-ecosystem-dataset/rele |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Huggingface-Models.parquet` | 5,000 | 0.01 MB | Model_ID, Author, Pipeline_Tag, Library_Name, Downloads |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/huggingface-models-ecosystem-dataset/releases/download/v2026.12/Huggingface-Models.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Huggingface-Models.parquet")
```

## Schema Preview (`Huggingface-Models.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Model_ID` | `VARCHAR` |
| `Author` | `VARCHAR` |
| `Pipeline_Tag` | `VARCHAR` |
| `Library_Name` | `VARCHAR` |
| `Downloads` | `VARCHAR` |
| `Likes` | `VARCHAR` |
| `Created_At` | `VARCHAR` |
| `Tags` | `VARCHAR` |
| `Private` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-hfmods-b&utm_source=github&utm_medium=dataset&utm_campaign=huggingface-models-ecosystem-dataset) — Track live open-source AI model adoption across GitHub, Reddit, X, and 156 platforms (1,595 APIs).

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset muhammadaqeelkabir/huggingface-models-dataset and original public platform records) and enriched with reproducible refresh tooling._
