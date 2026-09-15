# Pipeline Documentation & Wiki

## 1. Interaction Processing and Cleaning (`process_interactions.py`) — **v2.3.0**

`process_interactions.py` is responsible for filtering, cleaning, and structuring the raw dataset of biological interactions from GloBI. It uses **DuckDB** as an in-memory streaming processing engine, enabling high-performance execution on large datasets (CSV files with millions of rows) while maintaining strict RAM limits.

### Main Features
* **Dynamic Taxonomic Filtering:** Filters interactions involving a focal taxon (e.g., *Formicidae*) and target interacting groups (e.g., *Fungi*, *Bacteria*).
* **Strict Species Name Handling:** Optional filtering to discard generic/single-word taxa and prioritize binomial species names.
* **Invalid Term Removal:** Discards records containing generic or uninformative names (e.g., *animalia*, *plantae*, *unknown*).
* **Smart Deduplication:** Groups duplicate records using a rank-based specificity and traceability score to prioritize PMC-backed references.
* **Source Traceability & PMC Extraction:** Categorizes sources into PMC articles or sequencing records (*nuccore*), with direct exports for unique PMCIDs (`.txt`) and PMC-SRO triplets (`.csv`).
* **Visual Statistical Report:** Generates pipeline funnel statistics and exports PNG distribution charts.

### Basic Usage
```bash
python3 scripts/process_interactions.py \
    --input data/raw/globi_data.csv \
    --output data/processed/unique_pairs.csv \
    --output-origin data/processed/interactions_origin.csv \
    --output-pmcid-list data/processed/lista_pmcids.txt \
    --output-triplets data/processed/trincas_pmc.csv \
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
| `--output-pmcid-list` |`-p` |	`None` |	Path to save a TXT file with unique PMCIDs (e.g., PMC1234567).|
| `--output-triplets` |	`-t-csv` | `None` | Path to save a semicolon-delimited CSV with PMCIDs and SRO triplets.|
| `--interacting-taxa` | `-m` | `Fungi Bacteria` | List of biological groups interacting with the focal taxon. |
| `--any-side` |  | `False` | When enabled, searches for the focal taxon on either side. |
| `--invalid-terms` | `-t` | `animalia plantae fungi unknown "no name"` | Generic terms to exclude. |
| `--separator` | `-s` | `" , "` | Delimiter used to concatenate the pair in the final output. |
| `--memory-limit` |  | `4GB` | RAM limit allocated for DuckDB. |
| `--threads` |  | `2` | Number of threads for parallel DuckDB processing. |
| `--stats` |  | `False` | When enabled, prints console statistics and saves PNG charts. |
| `--stats-dir` |  | `./stats` | Folder where generated PNG charts will be saved. |
