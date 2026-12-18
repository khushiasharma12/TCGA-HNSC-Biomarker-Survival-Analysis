# Integrative Analysis of Molecular Alterations, Prognostic Biomarkers and Pathways in Head and Neck Squamous Cell Carcinoma (TCGA-HNSC)

## Project Overview
Head and Neck Squamous Cell Carcinoma (HNSCC) is a major cancer type with considerable molecular heterogeneity. This project presents an integrative in-silico analysis of publicly available TCGA-HNSC datasets to investigate gene expression patterns, survival associations, somatic mutations, copy-number alterations, and molecular interaction networks.
Using UALCAN,cBioPortal,Enrichr,and STRING-db,the study examines selected molecular biomarkers and explores their associations with patient survival and cancer-related signalling pathways.

## Tools & Databases Used
* **UALCAN:** Tumor vs. Normal gene expression and Kaplan-Meier overall survival analysis (TCGA HNSC dataset).
* **cBioPortal:** Somatic mutation and copy-number alteration (GISTIC) OncoPrint profiling (TCGA PanCancer Atlas, *n* = 523 samples).
* **Enrichr:** Pathway enrichment analysis using the **Reactome Pathways** database.
* **STRING-db:** Protein-protein interaction (PPI) network mapping (*Homo sapiens*).

## Key Findings
1. **Differential Expression (`Step1_PCNA_BoxPlot`):** `PCNA` showed higher expression in primary HNSC tumors (*n* = 520) compared to normal tissue (*n* = 44).
2. **Survival Analysis (`Step2_ERBB2_Survival`):** ERBB2 expression groups showed a statistically significant association with overall survival (log-rank p = 0.023).
3. **Mutation & Copy-Number Alterations (`Step3_OncoPrint`):** Across 523 TCGA PanCancer Atlas HNSC cases, genetic alterations (mostly gene amplifications) were found in:
   * **CCND1:** 24%
   * **MMP1:** 6%
   * **ERBB2:** 3%
   * **PCNA:** 0.8% (PCNA showed a low copy-number alteration frequency (0.8%), despite its elevated expression in primary tumours, suggesting that its overexpression may not be primarily associated with frequent DNA-level amplification.) 
4. **Pathway & Interaction Networks (`Step4_Reactome_Pathways` & `Step4_STRING_Network`):** Analyzing 25 core HNSC oncogenes (`MYC`, `CCND1`, `EGFR`, `ERBB2`, `PIK3CA`, `MET`, `FGFR1`, `HRAS`, `KRAS`, `NRAS`, `AKT1`, `CDK4`, `CDK6`, `MDM2`, `BCL2`, `STAT3`, `NOTCH1`, `TP63`, `SOX2`, `TERT`, `AURKA`, `BIRC5`, `PCNA`, `MMP1`, `PLAU`) highlighted strong protein-protein interactions and enrichment in receptor tyrosine kinase and cell-cycle signaling pathways.

## Repository Contents
* `ST1_PCNA_BoxPlot` - TCGA HNSC Tumor vs. Normal expression plot for `PCNA`.
* `ST2_ERBB2_Survival` - Kaplan-Meier overall survival curve for `ERBB2` (*p* = 0.023).
* `ST3_OncoPrint` - Somatic mutation and copy-number alteration chart across 523 HNSC samples.
* `ST4a_Reactome_Pathways` - Enrichr Reactome pathway enrichment bar chart.
* `ST4b_STRING_Network` - STRING-db *Homo sapiens* protein-protein interaction network.

## What I Learned & Future Scope
* **Key Takeaways:** Learned how to query large-scale clinical cancer cohorts (TCGA), interpret Kaplan-Meier log-rank *p*-values, distinguish copy-number-driven vs. expression-driven oncogenes, and connect gene lists to biological signaling pathways.
* **Future Scope:** Extend the current web-based analysis into a reproducible computational workflow using R (DESeq2 and survival analysis) and Python (Pandas), enabling independent processing of TCGA expression count matrices, statistical validation, and systematic visualization of molecular findings.
