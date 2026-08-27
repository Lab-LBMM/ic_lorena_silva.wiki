## 2. Download and Storage of PMC Articles (`fetch_literature.py`)

`fetch_literature.py` connects to the public **PubMed Central Open Access Data (`pmc-oa-opendata`)** AWS S3 bucket to retrieve the full-text content and metadata of identified articles, storing them in a local **SQLite** database.

### Main Features

* **Public Unauthenticated Access**: Uses unsigned requests via `boto3` to access PMC Open Access S3 buckets.
* **Version Resolution**: Automatically identifies and downloads the latest registered version for each article (`PMCxxxx.vX`).
* **JATS XML Parser**: Parses XML files to extract title, authors, publication year, abstract, and full-text sections.
* **Year and DOI Filtering**: Allows filtering out articles published before a given year and filtering specific journal DOI prefixes via the Crossref API.
* **Batch Commit (Buffer)**: Writes articles to SQLite in batches (`INSERT OR REPLACE`) to optimize network usage and maximize ingestion speed.

### Basic Usage

```bash
python3 scripts/fetch_literature.py \
    --database literature.db \
    --pmcid_list pmcid_list.txt \
    --min_year 2000 \
    --buffer_size 400

```

### Script Arguments

| Argument | Default | Description |
| --- | --- | --- |
| `--database` | *Required* | Path to the SQLite database where articles will be stored. |
| `--pmcid_list` | *Required* | Text file containing one PMCID per line (e.g., `PMC7156370`). |
| `--min_year` | `None` | Minimum publication year required to save the article to the database. |
| `--doi_to_keep` | `None` | File containing a list of allowed DOIs for journal-level filtering. |
| `--buffer_size` | `400` | Number of articles held in memory before committing to the database. |

### Database Schema (`pcw_literature`)

The script creates and populates the `pcw_literature` table using the following SQL schema:

```sql
CREATE TABLE IF NOT EXISTS pcw_literature (
    pmcid TEXT PRIMARY KEY,
    pmid INTEGER,
    title TEXT,
    year INTEGER,
    doi TEXT,
    journal_name TEXT,
    first_author TEXT,
    abstract TEXT,
    content TEXT
);

```