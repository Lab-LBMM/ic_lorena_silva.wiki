# 🔬 Project Documentation: LLMs for Extracting Ecological Relationships (Formicidae–Microorganisms)

Welcome to the Wiki for the Undergraduate Research Project **"Fine-tuning large language models for the extraction of ecological relationships involving microorganisms and ants"** (FAPESP 2026/12637-3).

This Wiki serves as the central technical hub, laboratory notebook, and methodology guide for the project. Here you will find detailed documentation on data curation, model selection criteria, fine-tuning protocols, and knowledge graph construction.

---

### 📌 Navigation & Documentation Index

- **[1. Data Curation & Preprocessing](link)**  
  Details on handling raw interaction data from GloBI and BioC-PMC, filtering criteria, and annotation protocols using the SRO (*Subject–Relation–Object*) scheme.
- **[2. Model Selection & Baseline Evaluation](link)**  
  Eligibility criteria for candidate LLMs (licensing, weight availability, LoRA/QLoRA compatibility, hardware constraints) and baseline benchmarking results.
- **[3. Fine-Tuning Experiments (LoRA / QLoRA)](link)**  
  Hyperparameter configurations, training logs, hardware setup, and performance metrics for domain-specific relation extraction.
- **[4. Knowledge Graph Construction](link)**  
  Methods for structuring extracted ecological interactions, schema definitions, and graph visualization pipelines.
- **[5. Academic Presentations & Lab Notes](link)**  
  Step-by-step documentation exported from Notion and presentation materials (including posters and abstracts) from the UNESP Undergraduate Research Congress (CIC).

---

### 🛠️ Pipeline Overview

[Raw Data (GloBI / BioC-PMC)] ➔ [SRO Annotation & Curation] ➔ [LoRA/QLoRA Fine-Tuning] ➔ [Relation Extraction] ➔ [Knowledge Graph]


---

### 👥 Team & Funding

- **Undergraduate Fellow:** Lorena Silva (Biological Sciences, UNESP Rio Claro)
- **Advisor:** Prof. Dr. Renato Augusto Corrêa dos Santos (CEIS / IB / UNESP Rio Claro)
- **External Collaborator:** Prof. Dr. Ruben Interian (Institute of Computing / UNICAMP)
- **Financial Support:** São Paulo Research Foundation (FAPESP, grant numbers 2024/19418-0 and 2026/12637-3)