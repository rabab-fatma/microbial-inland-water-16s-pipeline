# Microbial Communities in Inland Water Systems (16S rRNA Study)

This repository documents my project on **microbial community structure in inland aquatic ecosystems** using **16S rRNA V3–V4 amplicon sequencing** data from public NCBI datasets.

The goal of this repo is to **summarize what I did and what I found**, and to host **figures and notes** from the analysis.  
It does **not** contain raw sequencing data.

---

## 🧬 Project overview

In this project, I analyzed microbial communities from multiple **inland water environments**, including:

- Glaciers  
- Rivers  
- Lakes  
- Tanks  
- Hot springs  

Using 16S rRNA amplicon data, I compared:

- Overall microbial diversity between environments  
- Differences in community composition  
- Shared vs. environment-specific (“core”) taxa  

All sequencing data were obtained from **public metagenomic / amplicon projects on NCBI**. No new sequencing was generated.


<img width="664" height="358" alt="image" src="https://github.com/user-attachments/assets/dea0ad85-480b-43ed-b792-08468b876aa7" />

---

## 🔍 What I did

I followed a standard 16S amplicon analysis workflow:


<img width="774" height="412" alt="image" src="https://github.com/user-attachments/assets/aca7e6e8-46e0-4c6d-a787-d49dabf594a4" />

1. **Data collection**
   - Identified relevant NCBI projects for inland water microbiomes.
   - Collected sample metadata (environment type, location, etc.).

2. **Quality control**
   - Performed basic QC on raw reads (e.g., per-base quality, adapter content).
   - Filtered / trimmed reads to remove low-quality bases and artifacts.

3. **Feature inference & taxonomy**
   - Denoised reads to obtain **amplicon sequence variants (ASVs)**.
   - Assigned taxonomy to ASVs using a reference database.
   - Generated feature tables (samples × ASVs) and taxonomic summaries.

4. **Diversity analysis**
   - **Alpha diversity**: compared richness/diversity across environments.
   - **Beta diversity**: calculated between-sample distances and visualized clustering by environment.

5. **Core microbiome & biomarkers**
   - Identified **core taxa** within each environment (genera consistently present across samples).
   - Highlighted environment-enriched taxa (potential biomarkers) and discussed their ecological roles.

---

## 📊 Key outputs  
  - Boxplots or violin plots of alpha diversity (e.g., Shannon, Chao1) for each environment.
  - PCoA plot showing clustering of samples by environment. 
  - Stacked barplots of major phyla/genera across environments. 
  - Heatmap of core taxa for each environment.
  - LEfSe or similar plots showing environment-specific enriched taxa.
---

