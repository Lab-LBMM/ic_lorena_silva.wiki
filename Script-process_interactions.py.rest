## 1. Interaction Processing and Cleaning (`process_interactions.py`)

`process_interactions.py` is responsible for filtering, cleaning, and structuring the raw dataset of biological interactions from GloBI.

It uses **DuckDB** as an in-memory processing engine, making it possible to handle large volumes of data (CSV files with millions of rows) quickly and with controlled RAM usage.

### Main Features

* **Dynamic Taxonomic Filtering**: Filters interactions involving a focal taxon (e.g., `Formicidae`) and target interacting groups (e.g., `Fungi`, `Bacteria`).
* **Invalid Term Removal**: Discards records containing generic or uninformative names (e.g., *animalia*, *plantae*, *unknown*).
* **Smart Deduplication**: Groups and removes duplicate records based on the triad `(source_taxon_name, interaction_type, target_taxon_name)`.
* **Source Traceability**: Categorizes data sources into verifiable PMC (PubMed Central) articles or sequencing records (`nuccore`).
* **Visual Statistical Report**: Generates funnel statistics and exports `.png` distribution charts.

### Basic Usage

```bash
python3 scripts/process_interactions.py \
    --input data/raw/globi_data.csv \
    --output data/processed/unique_pairs.csv \
    --output-origin data/processed/interactions_origin.csv \
    --focal-taxon "Formicidae" \
    --interacting-taxa Fungi Bacteria \
    --stats \
    --memory-limit "4GB" \
    --threads 4

```

### Script Arguments

| Argument | Short | Default | Description |
| --- | --- | --- | --- |
| `--input` | `-i` | *Required* | Path to the raw input GloBI CSV file. |
| `--output` | `-o` | *Required* | Path to the output CSV file containing unique extracted pairs. |
| `--output-origin` |  | `None` | Path to save the detailed origin and traceability CSV. |
| `--focal-taxon` | `-a` | `Formicidae` | Name of the focal taxon for analysis. |
| `--interacting-taxa` | `-m` | `Fungi Bacteria` | List of biological groups interacting with the focal taxon. |
| `--any-side` |  | `False` | When enabled, searches for the focal taxon on either side. |
| `--invalid-terms` | `-t` | `animalia plantae fungi unknown "no name"` | Generic terms to exclude. |
| `--separator` | `-s` | `" , "` | Delimiter used to concatenate the pair in the final output. |
| `--memory-limit` |  | `4GB` | RAM limit allocated for DuckDB. |
| `--threads` |  | `2` | Number of threads for parallel DuckDB processing. |
| `--stats` |  | `False` | When enabled, prints console statistics and saves PNG charts. |
| `--stats-dir` |  | `./stats` | Folder where generated PNG charts will be saved. |
