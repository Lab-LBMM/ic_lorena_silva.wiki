## 1. Processamento e Limpeza de Interações (`process_interactions.py`)

O `process_interactions.py` é o script responsável por filtrar, limpar e estruturar o conjunto de dados bruto de interações biológicas do GloBI.

Ele utiliza o **DuckDB** como motor de processamento em memória, permitindo manipular grandes volumes de dados (arquivos CSV com milhões de linhas) de forma rápida e com consumo controlado de RAM.

### ⚙️ Funcionalidades Principais

* **Filtragem Taxonômica Dinâmica**: Seleciona interações envolvendo um táxon focal (ex: `Formicidae`) e grupos de interesse (ex: `Fungi`, `Bacteria`).
* **Remoção de Termos Inválidos**: Descarta registros contendo nomes genéricos ou sem identificação útil (ex: *animalia*, *plantae*, *unknown*).
* **Deduplicação Inteligente**: Agrupa e remove registros duplicados com base na tripla `(source_taxon_name, interaction_type, target_taxon_name)`.
* **Rastreabilidade da Fonte**: Classifica as fontes dos dados em artigos verificáveis do PMC (PubMed Central) ou registros de sequenciamento (`nuccore`).
* **Relatório Estatístico Visual**: Gera estatísticas do funil de filtragem e gráficos `.png` de distribuição.

### 🚀 Uso Básico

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