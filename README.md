# Drone Patent Landscape Analytics & 5-Year Filing Forecast

An exploratory patent analytics pipeline in Python that loads global drone patent records (`drones.csv`), performs basic cleaning and citation parsing, and visualizes filing volume, top applicants, IPC classifications, backward citation trends, and a 5-year polynomial filing forecast (2026–2030).

## Dataset Overview
- **Source file:** `drones.csv` (configured locally in the notebook)
- **Scale:** 15,776 records across 26 metadata columns (including `publication_number`, `publication_year`, `applicant`, `applicant_cleaned`, `ipc`, `cpc`, `cited_patents`, `citing_patents`, `abstract_english`, and `title_english`)
- **Active analysis window:** Publication years `2000–2025` (after dropping rows with missing `publication_year`, leaving 15,752 non-null year records prior to window filtering)

## Pipeline Summary
1. **Ingestion & Inspection:** Loads `drones.csv` with `pandas` and inspects schema, non-null counts, and memory footprint.
2. **Preprocessing:** Copies `publication_year` to `pub_year`, removes missing-year rows, and normalizes missing values in `cited_patents` and `citing_patents`.
3. **Citation Counting:** Splits semicolon-delimited strings in `cited_patents` to compute per-patent backward citation counts (`cited_patents_count`).
4. **Visualization & Forecasting:** Generates matplotlib charts for annual filings, top assignees, top IPC classes, average backward citations per year, and a degree-3 polynomial regression forecast for `2026–2030`.

## Visualizations
- **Drone Patent Filings (2000–2025):** Annual bar chart of published patent volume.
- **Top 10 Applicants in Drone Patents:** Ranked bar chart of the most prolific applicants.
- **Top IPC Classes in Drone Patents:** Horizontal bar chart of dominant IPC classification strings.
- **Average Cited Patents per Drone Patent (2000–2025):** Yearly mean backward-citation trend line.
- **Forecast of Drone Patent Filings (2000–2025 + 5Y):** Historical bars overlaid with a cubic polynomial projection for `2026–2030`.
