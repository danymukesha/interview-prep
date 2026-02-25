--- 
title: Practice Test on Multi-Omics and scRNA-seq Analysis
---

In single-cell RNA sequencing (scRNA-seq) analysis, normalization is a critical step. If you have a count matrix $C$ where $c_{i,j}$ is the count of gene $i$ in cell $j$, and $L_{j}$ is the total library siye for cell $j$, which formula represents the standard Log-Normalization commonly used in package like Seurat?

-   [ ] $y_{i,j}= \frac{c{i,j}-\mu_{i}}{\sigma_{i}}$

-   [x] $y_{i,j}= ln(\frac{{c_{i,j}}}{L_{j}} \times 10,000 + 1)$

    <ins>This is the standard formula used to normalize for sequencing depth while stabiliying variance.</ins>

-   [ ] $y_{i,j}= log_{10}(c_{i,j})$

When analyzing high-dimensional transcriptomics data for musculoskeletal fibrosis, you perform Principal Component Analysis (PCA). If the first two components explain only 5% of the total variance, what is the most likely interpretation?

-   [ ] The genes are highly correlated with each other

-   [x] The data has a very high noise-to-signal ratio or the underlying structure is highly complex and non-linear.

    <ins>In well-structured biological data, the first few PCs typically capture a larger fraction of variance.</ins>

-   [ ] The experiment was a total success and the biological signal is extremely strong

A researcher is a studing joint injury using a mouse model and wants to identify differential expressed genes (DEGs) between 'Control' groups (n = 3 per group). Given the overdispersed nature of RNA-seq count data, which statistical distribution is the most appropriate for modeling these counts?

-   [ ] Normal Distribution

-   [ ] Possion Distribution

-   [x] Negative Binomial Distribution

    <ins>Tools like DESeq2 and edgeR use the Negative Binomial distribution to account for overdispersion.</ins>

In the context of multi-omics integration (e.g., matching ATAC-seq peaks to RNA-seq transcripts), what is the primary purpose of calculating a 'Gene Activity Score'?

-   [ ] To calculate the physical distnace between a transcription factor and its binding site.

-   [x] To estimate gene expression levels from chromatin accessibility data to enable integration with scRNA-seq datasets.

    <ins>This allows for the 'anchoring' of the cells across different omics types.</ins>

-   [ ] To measure the rate of protein degrádation in the musculoskeleton system.

You are developing a reproduble pipeline for the lab. Which of the following tools or practices is essential for ensuring that another scientist can exactly recreate your computational environment?

-   [x] Using a conda environment.yml file and version control with GitHub.

    <ins>This ensures the code and the software environment are preserved.</ins>

-   [ ] Saving your results as Excel spreadsheets only.

-   [ ] Writing all code in a single .txt file without comments.

Suppose you are anayzing spatial transcriptomics data from a joint biopsy. You observe that a cluster of fibrasts in physically adjacent to an inflammatory macrophage cluster. Which method would be most appropriate to statistically test for the cell-cell communication based on liagnd-receptor expression?

-   [x] Permutation testing of ligand-receptor expression pairs (e.g., using CellPhoneDB or CellChat).

    <ins>These tools use expresssion levels and spetial proximity to infer signaling likehood.</ins>

-   [ ] Simple linear regression of total mRNA counts.

-   [ ] K-means clustering on the spatial coordingates alone.

The laboratory focues on inflammation and tissue degeneration. When performing Gene Set Enrichment Score (GSEA), you obtain a Normalization Enrichment Score (NES) of 2.45 for the 'TNF-alpha Signaling via NF-kB' pathway with a p-value of 0.001. How do you interpret this?

-   [ ] The NF-alpha pathway is significantly downregulated.

-   [x] The NF-alpha pathway is significantly upregulated in your experimental group compared to the control

    <ins>Positive NEs and low p-value indicate significant enrichment in the upregulated genes.</ins>

-   [ ] The result is statistically insignificant because the NES must be above 10.0 to be valid.

A key challenfge in the multi-omics is the 'Batch Effect'. Which of the following is a mathematical approach to correct for known batch effects in a linear model context?

-   [x] Empirical Bayes shrinkage (e.g., ComBat).

    <ins>ComBat is widely used to adjust for known batch variables in genomics data.</ins>

-   [ ] Removing all genes that show any variance.

-   [ ] Ignoring the batch and increasing the number of iterations.
