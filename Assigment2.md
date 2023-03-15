# Assignment 2: Differential Gene Expression and Preliminary ORA

## Objective

Your task is to take the normalized expression data that was created in Assignment #1 and rank your genes according to differential expression. Once your list is ranked you will perform thresholded over-representation analysis to highlight dominant themes in your top set of genes.

Include a brief introduction section with a summary of the normalization and results done in the first assignment. Assume that the person reading the report has not read your assignment #1 report. Including basic statistics from that analysis will be helpful. (for example, data downloaded from GEO with id X, …)

## Time managerment

Started: Mar 11, 2023

Finished: Mar 11, 2023

Time Estimated: 5 hours

Time Spent: 4 hours


## Results

**Link to R Notebook**

[R Notebook Assignment 2: Differential Gene Expression and Preliminary ORA](https://github.com/bcb420-2023/Xiaolin_Bu/blob/main/Assignment2/Assignment2.Rmd)

In assignment 1, we have downloaded the supplementary data of the dataset [GSE224681](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE224681)] [[1](https://www.frontiersin.org/articles/10.3389/fimmu.2023.1000497/full)] from GEO database.
The experiment of this dataset consists of treating tumor associated macrophages(TAMs) with cisplatin and comparing the induced expression changes with a control group. In this case, the experimental group would be TAMs that are treated with cisplatin, and the control group are TAMs that received no treatment.There are 3 replicates for each group.
In assignment 1, we have completed the pre-processing of the data, including the process of data cleaning and normalization, and the process of gene ID conversion.The initial data is a data frame of 6 columns(samples) and 63925 rows(genes).Using edgeR, we filter out any genes of total CPM < 3, which is the size of our smallest group of replicates.We filter out 50690 uninformative features, and 13235 features are left.Then we remove the Ensemble gene IDs which are not able to be mapped to the symbol IDs and map from Ensemble IDs to HUGO symbols for each feature.We merge multiple Ensemble gene IDs corresponding to one symbol ID by taking the sum.The final data is a data frame of 6 columns and 12226 rows, with unique HUGO identifiers as rownames. In this assignment, we will use this data for the next work, Differential Gene Expression Analysis and Thresholded Over-representation Analysis.

### Differential Gene Expression

Microarray analysis and RNA-seq generate large amounts of data, which require statistical analysis
 to identify differentially expressed genes between two or more biological samples. This involves comparing the expression levels of each gene and calculating a statistical significance value, such as a p-value or a false discovery rate(FDR). Genes with a significant difference in expression levels are considered to be differentially expressed.

There are common methods and software packages used in differential gene expression analysis.

1. t-test: t-test is a statistical test used to determine if the means of two samples are significantly different from each other. It is a simple and commonly used method for differential gene expression analysis.
2. Analysis of variance (ANOVA): ANOVA is used to test for differences between two or more groups. ANOVA is commonly used in differential expression analysis to test for gene expression differences among multiple groups.
3. DESeq2: DESeq2 is a widely used software package for differential gene expression analysis in RNA-seq data. It models count data using a negative binomial distribution and estimates the dispersion of the data using maximum likelihood.[3]
4. edgeR: edgeR is another widely used software package for differential gene expression analysis in RNA-seq data. It models count data using a negative binomial distribution and estimates the dispersion of the data using empirical Bayes methods.[4]
5. Limma: Limma is a software package used for differential gene expression analysis in microarray and RNA-seq data. It uses a linear modeling approach to estimate the effect of different experimental conditions on gene expression. Limma also performs normalization of the data to correct for differences in array quality and other technical effects.[5]

In this assigment, I choose DESeq2 to complete Differential Gene Expression Analysis. The following are the steps typically involved in using DESeq2 for differential gene expression analysis[4]:

1. Normalization: The count matrix is normalized to correct for differences in sequencing depth and other technical effects. DESeq2 uses a normalization method based on the median of ratios between each sample and a geometric mean of all samples.
2. Differential expression analysis: DESeq2 uses a negative binomial distribution to model the count data and estimate the dispersion of the data using maximum likelihood estimation. Differential expression analysis is then performed using a generalized linear model, which includes terms for the experimental design and sample covariates. DESeq2 calculates p-values and log2 fold changes for each gene, which are used to identify differentially expressed genes.
3. Multiple testing correction: The p-values are adjusted for multiple testing using a method such as the Benjamini-Hochberg procedure to control the false discovery rate.

I use the multiple hypothesis correction method, Benjamini-Hochberg, to correct my p-values.This method is a built-in default method of DESeq2. The the threshold of p-value and adjusted p-value are both set at <0.05, which has been the standard in most areas of statistical testing. 

According to the result of DESeq2, 2218 genes pass the threshold p-value, but after adjustment, 893 genes are left. We conclude that these 893 genes are my significantly differentially expressed genes. We uncover 432 up-regulated genes and 461 down-regulated genes in the samples with cisplatin treatment compared to the samples without cisplatin treatment.Then we use a heatmap and a vocalo plot to visualize the differentially expressed genes.

### **Thresholded over-representation analysis**

Thresholded over-representation analysis (ORA) is a statistical method used for identifying enriched gene sets in biological datasets. The following are the steps involved in thresholded ORA[6, 7]:

1. Gene set definition: A gene set is defined as a group of genes that share a common function or are involved in a specific biological pathway. The gene set can be defined based on prior knowledge from databases such as Gene Ontology (GO) or Kyoto Encyclopedia of Genes and Genomes (KEGG).
2. Thresholding: The thresholding step involves filtering the genes in the dataset based on a predefined threshold, such as a fold change or p-value. This reduces the number of genes analyzed, which improves the statistical power and reduces false positives.
3. Over-representation analysis: Over-representation analysis involves comparing the number of genes in the gene set to the number of genes in the dataset that pass the threshold. A statistical test, such as Fisher's exact test or chi-square test, is used to determine if the gene set is over-represented in the dataset compared to what would be expected by chance.
4. Multiple testing correction: Since multiple gene sets are typically tested, multiple testing correction is applied to control the false discovery rate. Common methods for multiple testing correction include the Benjamini-Hochberg procedure or the Bonferroni correction.
5. Functional analysis: The enriched gene sets can be further analyzed for functional enrichment using tools such as Enrichr, DAVID, or GSEA. This involves identifying enriched biological pathways and functions that are associated with the differentially expressed genes.

In this assigment, I choose g:Profiler to complete Thresholded Over-Representation Analysis.Because g:Profiler is easy (just copy and paste) and it has been used in previous assignments. And the results are easy to interpret.

I copy the gene names from three gene list files and paste them into the query box of g:Profiler. Set the Organism option to “Homo sapiens(Human)”, the Significance threshold to “Benjamini-Hochberg FDR” and the User threshold to 0.05.Select GO biological process(No electronic GO annotations), KEGG, Reactome, and WikiPathways as the data sources.According to the website of g:Profiler, the annotation data sources (KEGG, Reactome etc) are updated during the same update routine straight from the data sources.GO biological processes was last released on 2022-12-04, KEGG was was last released on 2022-12-26, Reactome was last released on 2022-12-28, and WikiPathways was last released on 2022-12-10.All annotation databases have been updated to the latest version. This would result in my good result.The original paper used KEGG, GO, Reactome and HALLMARK as the annotation sources.And We have practiced three data sources(GO biological processes, Reactome and WikiPathways) in our previous assignment. So I choose the annotation sources above.

For all DEGs, GO biological processes returned 302 results, KEGG returned 5 results, Reactome returned 54 results, and WikiPathways returnd 10 results.

Same as the homework assignment, we then placed an arbitrary restriction on the term sizes of 5-200 to remove large pathways and focus on smaller, more local ones.All of the results have changed.The number of terms of GO:BP changed from 302 to 124, the number of terms of KEGG changed from 5 to 4, the number of terms of Reactome changed from 54 to 37, and the number of terms of WikiPathways change from 10 to 9.

Then we only input up-regulated genes into g:Profiler and place an arbitrary restriction on the term sizes of 5-200. We get 235 terms from GO:BP, 6 terms from KEGG, 5 terms from Reactome and 7 terms from WikiPathways.Compared to the gene list of all differentially expressed genes together, the number of terms from GO biological processes and KEGG have become more (111 terms more from GO:BP, 2 terms more from KEGG), and the number of terms from the other data sources have been less(32 terms less from Reactome, 2 terms less from WikiPathways).

Next we only input down-regulated genes into g:Profiler and place an arbitrary restriction on the term sizes of 5-200. We get 39 terms from GO:BP, 9 terms from KEGG, 4 terms from Reactome and 6 terms from WikiPathways. Compared to the gene list of all differentially expressed genes together, the number of terms from GO biological processes and KEGG have become less (85 terms less from GO:BP, 1 terms less from KEGG), and the number of terms from Reactome has become more(9 terms more from Reactome).Only the number of the terms returned from WikiPathways remains consistent.

## ****Interpretation****

In my results of Thresholded Over-Representation Analysis, the upregulated genes are significantly enriched in p53 pathway, DNA repair pathway.The downregulated genes are significantly enriched in cholesterol metabolism related pathways. 

According to the original paper, they performed gene set enrichment analysis (GSEA) for up- and downregulated genes in cisplatin condition to evaluate pathway enrichment under cisplatin treatment.They choose the following databases REACTOM, KEGG, HALLMARK, GO as the annotation databases.The interferon alpha and gamma responses were the top upregulated pathways, along with p53 pathway, inflammatory response, IL-6 and TNFa signaling, epithelial-mesenchymal transition, endocytosis, hypoxia, KRAS signaling, DNA repair. The downregulated genes showed significant enrichment for Myc targets, cholesterol homeostasis, mTORC1 signaling, WNTbeta-catenin signaling.[1]

So I think my over-representation results support conclusions or mechanism discussed in the original paper.

## Conclusion

In this assigment, I have learnt how to complete Differential Gene Expression analysis and Thresholded over-representation analysis.These analyses can provide valuable insights into the biological processes and pathways that are differentially expressed between experimental groups.After completing the analysis, it is important to thoroughly interpret the results and draw meaningful conclusions. This involves understanding the biological context of the pathways and functions identified in the ORA analysis, and how they relate to the research question being investigated. It is also essential to consider the limitations and potential biases of the analysis, and to use appropriate statistical methods for multiple testing correction to control for false positives.

## References

[1] LARIONOVA, Irina, et al. Tumor-associated macrophages respond to chemotherapy by detrimental transcriptional reprogramming and suppressing stabilin-1 mediated clearance of EGF. Frontiers in Immunology, 14: 543.

[2] Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome biology 2014; 15: 1–21

[3] Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.Bioinformatics, 26(1), 139-140.

[4] Ritchie, M. E., Phipson, B., Wu, D., Hu, Y., Law, C. W., Shi, W., & Smyth, G. K. (2015). limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic acids research, 43(7), e47-e47.

[5]Khatri P, Sirota M, Butte AJ. Ten years of pathway analysis: current approaches and outstanding challenges. PLoS Comput Biol. 2012;8(2):e1002375. doi:10.1371/journal.pcbi.1002375

[6]Subramanian A, Tamayo P, Mootha VK, et al. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005;102(43):15545-15550. doi:10.1073/pnas.0506580102