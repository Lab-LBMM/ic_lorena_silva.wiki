## 3. Extraction and Validation of Taxonomic Evidence (`find_specific_relation.py`)

`find_specific_relation.py` cross-references the downloaded article database (`literature.db`) with GloBI ecological relationships to locate the exact sentence snippet validating the biological interaction.

It combines **spaCy** for syntactic sentence understanding with the **GBIF REST API** for synonym resolution and hierarchical expansion.

### Main Features

* **Syntactic Sentence Segmentation (spaCy)**: Understands grammatical structures without incorrectly splitting sentences at taxonomic abbreviations (`sp.`, `spp.`, `var.`, `et al.`, `Fig.`).
* **Relation Lemmatization**: Unifies verb and noun variations of ecological interactions (e.g., *infects*, *infected*, *infecting*, and *infection* map to the lemma `infect`).
* **Dynamic Taxonomic Expansion (GBIF)**:
* Resolves older synonyms (e.g., recognizes that *Psilocybe coprophila* is synonymous with *Deconica coprophila*).
* Resolves higher taxonomic ranks: if the dataset specifies the family **Ophiocordycipitaceae** or **Formicidae**, the script queries GBIF and automatically searches for child genera and species in the text.


* **Sliding Sentence Window**: Evaluates up to 3 consecutive sentences to capture full contextual evidence within paragraphs.
* **Result Sorting**: Exports the CSV with confirmed evidence (`found = True`) listed at the top of the file and unconfirmed records at the bottom.

### Basic Usage

```bash
python3 scripts/find_specific_relation.py \
    --database literature.db \
    --relations_csv relations.csv \
    --output relation_evidence.csv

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
| `distance_chars` | Additional sentence distance in the window used to connect the triad (0 = same sentence). |
| `snippet` | Article text snippet supporting the relationship. |