* `process_interactions.py` — pipeline for filtering, cleaning, and extracting unique Subject–Relation–Object pairs from raw interaction data (GloBI), with optional classification of the source type for each record. The pipeline processes the data using DuckDB (streaming, without loading the entire dataset into memory) and performs the following steps:

  1. **Filtering** — removes invalid terms (e.g., `animalia`, `plantae`, `unknown`) and selects interactions between the focal taxon (default: `Formicidae`) and the taxa of interest (default: `Fungi`, `Bacteria`), either on either side of the interaction or only when the focal taxon occurs on one side (`--any-side`).
  2. **Deduplication** — removes duplicate records based on the combination of source taxon, interaction type, and target taxon.
  3. **SRO pair extraction** — generates a list of unique Source–Relation–Target pairs.
  4. **Optional source classification (`--classify-source`)** — classifies each record by source type (e.g., GloBI, occurrence observation, data repository, scientific article with DOI, institutional catalog) based on keyword rules applied to the study URL, with a fallback to the source archive identifier. It also generates a summary table with the count and percentage for each category.

**Main parameters:** `--input`/`-i`, `--output`/`-o`, `--focal-taxon`/`-a`, `--interacting-taxa`/`-m`, `--any-side`, `--output-origin` (saves the complete dataset, including source metadata, before pair extraction), `--classify-source`, `--summary-output`, `--classified-output`, `--memory-limit`, `--threads`.

**Current version:** `1.6.0`.
