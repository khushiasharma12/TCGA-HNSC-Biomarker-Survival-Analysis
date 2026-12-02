
# In-Silico Multi-Omics Identification of Prognostic Biomarkers and Enriched Oncogenic Pathways in Head and Neck Squamous Cell Carcinoma (HNSC)

## Project Overview
Head and Neck Squamous Cell Carcinoma (HNSC) represents one of the highest clinical cancer burdens in India. This study integrates public transcriptomic, clinical survival, and somatic alteration datasets from **The Cancer Genome Atlas (TCGA)** to evaluate candidate biomarkers and oncogenic signaling networks in HNSC.

## Tools & Databases Used
* **UALCAN:** Tumor vs. Normal differential gene expression and Kaplan-Meier overall survival analysis (TCGA HNSC cohort).
* **cBioPortal:** Somatic mutation and putative copy-number alteration (GISTIC) OncoPrint profiling (TCGA PanCancer Atlas, *n* = 523 samples).
* **Enrichr:** Functional pathway enrichment analysis using the **Reactome Pathways** database.
* **STRING-db:** Protein-protein interaction (PPI) network construction (*Homo sapiens*).

## Key Findings
1. **Differential Expression (`Step1_PCNA_BoxPlot`):** `PCNA` (Proliferating Cell Nuclear Antigen) demonstrated marked transcriptional overexpression in primary HNSC tumors (*n* = 520) compared to normal adjacent tissue (*n* = 44).
2. **Prognostic Survival Analysis (`Step2_ERBB2_Survival`):** `ERBB2` expression levels showed a statistically significant association with overall patient survival in HNSC (**Logrank *p* = 0.023**).
3. **Somatic Alteration Frequencies (`Step3_OncoPrint`):** Across 523 TCGA PanCancer Atlas HNSC patients, genomic alterations (predominantly gene amplifications) were observed in:
   * **CCND1:** 24%
   * **MMP1:** 6%
   * **ERBB2:** 3%
   * **PCNA:** 0.8% (indicating transcriptional rather than copy-number-driven upregulation)
4. **Pathway & Interaction Networks (`Step4_Reactome_Pathways` & `Step4_STRING_Network`):** Functional enrichment and PPI mapping across 25 core HNSC oncogenes (`MYC`, `CCND1`, `EGFR`, `ERBB2`, `PIK3CA`, `MET`, `FGFR1`, `HRAS`, `KRAS`, `NRAS`, `AKT1`, `CDK4`, `CDK6`, `MDM2`, `BCL2`, `STAT3`, `NOTCH1`, `TP63`, `SOX2`, `TERT`, `AURKA`, `BIRC5`, `PCNA`, `MMP1`, `PLAU`) revealed dense functional clustering around cell-cycle regulation and receptor tyrosine kinase signaling.

## Repository Contents
* `Step1_PCNA_BoxPlot` — TCGA HNSC Tumor vs. Normal expression profile for `PCNA`.
* `Step2_ERBB2_Survival` — Kaplan-Meier overall survival curve for `ERBB2` (*p* = 0.023).
* `Step3_OncoPrint` — Somatic mutation and copy-number alteration landscape across 523 HNSC cases.
* `Step4_Reactome_Pathways` — Enrichr Reactome pathway enrichment bar chart.
* `Step4_STRING_Network` — STRING-db *Homo sapiens* protein-protein interaction network.
*
