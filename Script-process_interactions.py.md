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
```

### 🎛️ Argumentos do Script

| Argumento | Atalho | Padrão | Descrição |
| --- | --- | --- | --- |
| `--input` | `-i` | *Obrigatório* | Caminho para o CSV bruto do GloBI de entrada. |
| `--output` | `-o` | *Obrigatório* | Caminho do CSV de saída com os pares únicos extraídos. |
| `--output-origin` |  | `None` | Caminho para salvar o CSV detalhado de origem e rastreabilidade. |
| `--focal-taxon` | `-a` | `Formicidae` | Nome do táxon focal da análise. |
| `--interacting-taxa` | `-m` | `Fungi Bacteria` | Lista de grupos biológicos em interação com o táxon focal. |
| `--any-side` |  | `False` | Se ativado, busca o táxon focal em qualquer um dos lados. |
| `--invalid-terms` | `-t` | `animalia plantae fungi unknown "no name"` | Termos genéricos que serão desconsiderados. |
| `--separator` | `-s` | `" , "` | Delimitador usado para concatenar o par no CSV final. |
| `--memory-limit` |  | `4GB` | Limite de memória RAM alocada para o DuckDB. |
| `--threads` |  | `2` | Número de threads para processamento paralelo do DuckDB. |
| `--stats` |  | `False` | Se ativado, gera estatísticas no console e salva gráficos em PNG. |
| `--stats-dir` |  | `./stats` | Pasta onde os gráficos PNG gerados serão salvos. |