## Objective

**Practise using GSEA**

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

- mesenchymal vs immuno rank file
- genesets from the baderlab geneset collection from February 1, 2020 containing GO = biological process, no IEA and pathways.
- maximum geneset size of 200
- minimum geneset size of 15
- gene set permutation

## Time managerment

Started: Mar 21, 2023

Finished: Mar 21, 2023

Time Estimated: 2 hours

Time Spent: 2 hours

## Results

[R html report](https://github.com/bcb420-2023/Xiaolin_Bu/blob/main/GSEA/GSEA_Homework_Assignment3.Rmd)

[R markdown](https://github.com/bcb420-2023/Xiaolin_Bu/blob/main/GSEA/GSEA_Homework_Assignment3.html)

## Interpretation

**1.Explain the reasons for using each of the above parameters.**

GSEA is used to evaluate the distribution trend of a predefined gene set in a gene table that is sorted by its correlation with a phenotype, in order to determine its contribution to the phenotype. The input data consists of two parts: a gene set with known functions (which can be GO annotations, MsigDB annotations, or other gene set definitions in the appropriate format) and an expression matrix (which can also be a sorted list). GSEA sorts the genes in the gene set according to their correlation with the phenotype (which can be understood as the change in expression values), and then determines whether the genes in each annotation of the gene set are enriched in the upper or lower part of the gene table sorted by phenotype correlation. This allows GSEA to determine the impact of coordinated changes in genes within the gene set on the phenotype.

The reasons for using each of the above parameters:

- Mesenchymal vs. immuno rank file:
This parameter specifies the ranked list of genes that will be used for the GSEA analysis. In this case, the list compares mesenchymal and immunoreactive ovarian cancer subtypes, where mesenchymal genes have positive scores and immunoreactive genes have negative scores.

- Genesets from the Baderlab geneset collection from February 1, 2020 containing GO biological process, no IEA and pathways:
This parameter specifies the gene sets that will be used for the GSEA analysis. The Baderlab geneset collection is a curated database of gene sets that includes GO biological process and pathway gene sets. The "no IEA" filter ensures that only experimentally validated gene sets are used in the analysis.

- Maximum geneset size of 200:
This parameter specifies the maximum number of genes allowed in a gene set. It is set to 200 in this analysis, which means that any gene set with more than 200 genes will be excluded.

- Minimum geneset size of 15:
This parameter specifies the minimum number of genes allowed in a gene set. It is set to 15 in this analysis, which means that any gene set with fewer than 15 genes will be excluded.

- Gene set permutation:
This parameter specifies the method used to calculate the statistical significance of the enrichment score for each gene set. Gene set permutation is a widely used method that randomly shuffles gene labels to generate a null distribution of enrichment scores. The actual enrichment score is then compared to this null distribution to calculate a p-value.


**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**

- **What is its pvalue, ES, NES and FDR associated with it.**

- **How many genes in its leading edge?**

- **What is the top gene associated with this geneset.**

The top gene set returned for the Mesenchymal subtype is HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION:

pvalue: 1e-10

ES: 0.8607771 

NES: 2.57155  

FDR: 4.281452e-09

There are 108 genes in its leading edge.

The top gene associated with this geneset is FBN1(Entrez ID:2200).

The top gene set returned for the Immunoreactive subtype is HALLMARK_INTERFERON_ALPHA_RESPONSE :

pvalue: 1e-10

ES: -0.8624638 

NES: -2.983914  

FDR: 4.281452e-09

There are 67 genes in its leading edge.

The top gene associated with this geneset is SAMD9(Entrez ID:54809).


## Reference

- Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., ... & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545-15550.

- Yu, G., Wang, L. G., Han, Y., & He, Q. Y. (2012). clusterProfiler: an R package for comparing biological themes among gene clusters. Omics: a journal of integrative biology, 16(5), 284-287.

