# Multi-Omics Biomarker, Survival, and Pathway Analysis in Head and Neck Cancer (HNSC)

## Project Overview
Head and Neck Squamous Cell Carcinoma (HNSC) is one of the most common cancers seen in clinical practice in India. In this project, I analyzed public gene expression, patient survival, and mutation datasets from **The Cancer Genome Atlas (TCGA)** to study key biomarkers and disrupted pathways in HNSC.

## Tools & Databases Used
* **UALCAN:** Tumor vs. Normal gene expression and Kaplan-Meier overall survival analysis (TCGA HNSC dataset).
* **cBioPortal:** Somatic mutation and copy-number alteration (GISTIC) OncoPrint profiling (TCGA PanCancer Atlas, *n* = 523 samples).
* **Enrichr:** Pathway enrichment analysis using the **Reactome Pathways** database.
* **STRING-db:** Protein-protein interaction (PPI) network mapping (*Homo sapiens*).

## Key Findings
1. **Differential Expression (`Step1_PCNA_BoxPlot`):** `PCNA` showed higher expression in primary HNSC tumors (*n* = 520) compared to normal tissue (*n* = 44).
2. **Survival Analysis (`Step2_ERBB2_Survival`):** High vs. low expression of `ERBB2` showed a statistically significant difference in overall patient survival (**Logrank *p* = 0.023**).
3. **Mutation & Copy-Number Alterations (`Step3_OncoPrint`):** Across 523 TCGA PanCancer Atlas HNSC cases, genetic alterations (mostly gene amplifications) were found in:
   * **CCND1:** 24%
   * **MMP1:** 6%
   * **ERBB2:** 3%
   * **PCNA:** 0.8% (suggesting its upregulation in tumors happens at the RNA/expression level rather than through DNA amplification)
4. **Pathway & Interaction Networks (`Step4_Reactome_Pathways` & `Step4_STRING_Network`):** Analyzing 25 core HNSC oncogenes (`MYC`, `CCND1`, `EGFR`, `ERBB2`, `PIK3CA`, `MET`, `FGFR1`, `HRAS`, `KRAS`, `NRAS`, `AKT1`, `CDK4`, `CDK6`, `MDM2`, `BCL2`, `STAT3`, `NOTCH1`, `TP63`, `SOX2`, `TERT`, `AURKA`, `BIRC5`, `PCNA`, `MMP1`, `PLAU`) highlighted strong protein-protein interactions and enrichment in receptor tyrosine kinase and cell-cycle signaling pathways.

## Repository Contents
* `Step1_PCNA_BoxPlot` - TCGA HNSC Tumor vs. Normal expression plot for `PCNA`.
* `Step2_ERBB2_Survival` - Kaplan-Meier overall survival curve for `ERBB2` (*p* = 0.023).
* `Step3_OncoPrint` - Somatic mutation and copy-number alteration chart across 523 HNSC samples.
* `Step4_Reactome_Pathways` - Enrichr Reactome pathway enrichment bar chart.
* `Step4_STRING_Network` - STRING-db *Homo sapiens* protein-protein interaction network.

## What I Learned & Future Scope
* **Key Takeaways:** Learned how to query large-scale clinical cancer cohorts (TCGA), interpret Kaplan-Meier log-rank *p*-values, distinguish copy-number-driven vs. expression-driven oncogenes, and connect gene lists to biological signaling pathways.
* **Future Scope:** Reproduce the differential expression and survival workflows programmatically using **R** (`DESeq2`, `survival`) and **Python** (`Pandas`) on raw TCGA count matrices.
