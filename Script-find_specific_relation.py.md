## 3. Extraction and Validation of Taxonomic Evidence (`find_specific_relation.py`) — **v2.0.0**

`find_specific_relation.py` cross-references full-text articles stored in SQLite (`literature.db`) with Subject-Relation-Object (SRO) triplets to locate exact sentence snippets validating biological interactions and identify the specific paper section where they occur.

It combines **spaCy** for syntactic tokenization and lemmatization with the **GBIF REST API** and manual mappings for synonym resolution and hierarchical taxonomic expansion.

### Main Features

* **Syntactic Sentence Segmentation (spaCy)**: Accurately segments sentences without splitting at scientific abbreviations (`sp.`, `spp.`, `var.`, `et al.`, `Fig.`).
* **Relation Lemmatization**: Maps GloBI interaction types (e.g., *pathogenOf*, *parasiteOf*, *symbiontOf*) to expanded lemma sets (e.g., *infect*, *disease*, *isolate*, *host*, *antagonist*).
* **Dynamic Taxonomic Expansion (GBIF)**:
  * Resolves taxonomic synonyms and manual reclassifications (e.g., connecting *Torrubia* or *Cordyceps* to *Ophiocordyceps*).
  * Expands higher ranks (families, orders, genera) to include child species names automatically.
  * Handles abbreviated binomials in text (e.g., matching *C. leonardi* to *Camponotus leonardi*).
* **Paper Section Tracking**: Parses paragraphs and headers to assign the exact paper section where the interaction is reported (*Abstract*, *Introduction*, *Materials and Methods*, *Results*, *Discussion*, or *Conclusion*).
* **Confirmed Evidence Filtering**: Retains only confirmed relationships (`found == True`) in the final dataset to minimize noise and facilitate downstream analysis.

### Basic Usage

```bash
python3 scripts/find_specific_relation.py \
    --database literature.db \
    --relations_csv trincas_pmc.csv \
    --output validated_relations.csv \
    --pmid_col "pmid" \
    --subject_col "sourceTaxonName" \
    --relation_col "interactionTypeName" \
    --object_col "targetTaxonName"

```

### Script Arguments

| Argument | Default | Description |
| --- | --- | --- |
| `--database` | *Required* | Path to the SQLite database file created by Script 2. |
| `--relations_csv` | *Required* | CSV containing GloBI Subject-Relation-Object pairs. |
| `--output` | *Required* | Path to the output CSV file containing snippets and evidence status. |
| `--pmid_col` | `pmid` | Column name containing PMCIDs in the input CSV. |
| `--subject_col` | `sourceTaxonName` | Column name for the subject taxon. |
| `--relation_col` | `interactionTypeName` | Column name for the interaction type. |
| `--object_col` | `targetTaxonName` | Column name for the object taxon. |

### Output Table Schema (`relation_evidence.csv`)

| Column | Description |
| --- | --- |
| `pmid` | PMC article identifier. |
| `subject` | Original subject taxon name. |
| `relation` | Original ecological interaction name. |
| `object` | Original object taxon name. |
| `found` | `True` if evidence was found in the text; `False` otherwise. |
| `relation_term_matched` | `True` if an explicit interaction term/lemma was matched alongside taxa. |
| `snippet` | Article text snippet supporting the relationship. |