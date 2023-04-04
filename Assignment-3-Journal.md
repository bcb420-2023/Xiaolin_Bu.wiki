## Objective

Your task is to take the ranked data that was created in Assignment #2 and perform non-thresholded pathway analysis. Once you performed pathways analysis you summarize and visualize your results using Cytoscape and the Enrichment map pipeline.
Include a brief introduction section with a summary of the normalization and scoring done in the first two assignments. Assume that the person reading the report has not read your assignment #1 or #2 report. Including basic statistics from that analysis will be helpful. (for example, data downloaded from GEO with id X, …)

## Time managerment

Started: Apr 4, 2023

Finished: Apr 4, 2023

Time Estimated: 6 hours

Time Spent: 5 hours

## Results


**Link to R Notebook**

[R Notebook Assignment 3: Data set Pathway and Network Analysis](https://github.com/bcb420-2023/Xiaolin_Bu/blob/main/Assignment3/Assignment3.Rmd)

In assignment 1, we have downloaded the supplementary data of the dataset [GSE224681](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE224681) [[1](https://www.frontiersin.org/articles/10.3389/fimmu.2023.1000497/full)] from GEO database.

The experiment of this dataset consists of treating tumor associated macrophages(TAMs) with cisplatin and comparing the induced expression changes with a control group. In this case, the experimental group would be TAMs that are treated with cisplatin, and the control group are TAMs that received no treatment.There are 3 replicates for each group.

In assignment 1, we have completed the pre-processing of the data, including the process of data cleaning and normalization, and the process of gene ID conversion.The initial data is a data frame of 6 columns(samples) and 63925 rows(genes).Using edgeR, we filter out any genes of total CPM < 3, which is the size of our smallest group of replicates.We filter out 50690 uninformative features, and 13235 features are left.Then we remove the Ensemble gene IDs which are not able to be mapped to the symbol IDs and map from Ensemble IDs to HUGO symbols for each feature.We merge multiple Ensemble gene IDs corresponding to one symbol ID by taking the sum.

The final data is a data frame of 6 columns and 12226 rows, with unique HUGO identifiers as rownames.

In assignment 2, we have performed Preliminary Differential Expression Analysis by using DESeq2 on the clean data above. Then we extracted the genes with an adjusted p-value of < 0.05 and prepared three gene lists, all DEGs, up-regualted genes only and down-regulated genes only. We performed a thresholded ORA using g:Profiler on three gene lists and revealed some overrepresented pathways in our data. In our results of Thresholded Over-Representation Analysis, the upregulated genes are significantly enriched in p53 pathway, DNA repair pathway. The downregulated genes are significantly enriched in cholesterol metabolism related pathways. Our over-representation results support conclusions or mechanism discussed in the original paper, which identified p53 pathway, inflammatory response, IL-6 and TNFa signaling, epithelial-mesenchymal transition, endocytosis, hypoxia, KRAS signaling, DNA repair for the upregulated genes and Myc targets, cholesterol homeostasis, mTORC1 signaling, WNTbeta-catenin signaling for the downregulated genes.

### Non-thresholded Geneset Enrichment Analysis

Non-thresholded Geneset Enrichment Analysis (NTGSEA) is a method for gene set enrichment analysis that differs from traditional GSEA in that it does not require the binarization of gene expression data using a threshold. Instead, NTGSEA utilizes the continuous information in gene expression data to perform gene set enrichment analysis.

The principle underlying NTGSEA is that gene expression data contains continuous information that can be used to more accurately assess the enrichment of gene sets in a given sample. In traditional GSEA, gene expression data is binarized using a threshold, only considering the up- and down-regulation of genes, and ignoring the continuous nature of gene expression data. In contrast, NTGSEA preserves the continuous nature of gene expression data, which allows for a more precise assessment of gene set enrichment.

The method of NTGSEA is similar to GSEA. First, a gene set (e.g. a KEGG pathway) is selected, and genes are ranked according to their expression levels. The cumulative enrichment score (CIS) and reverse cumulative enrichment score (RIS) are calculated for the genes in the gene set, reflecting the up- and down-regulation of genes, respectively. The gene set enrichment score (ES) is then calculated, and statistical significance is determined using gene permutation analysis to obtain the gene set's enrichment p-value. Unlike GSEA, NTGSEA does not binarize gene expression data using a threshold, allowing for the preservation of all gene expression information and an increase in the accuracy of gene set enrichment analysis.

In this assignment, we use the ranked gene list by log2FoldChange and GSEA software to perform Non-thresholded Geneset Enrichment Analysis. The software version of GSEA on windows is 4.3.1. First, I load the ranked genelist into GSEA. I choose following gene set databases HALLMARK, KEGG, GO:BP, and REACTOME as my annotation sources. Set `Number of permutations` at 1000 and set `Collapse/Remap to gene symbols` at `No_Collapse`. Limit gene set size to 15-200. Then run the GSEAPreranked program and get my results.

According to the results from GSEA, 2515 / 4099 gene sets are upregulated in phenotype cispaltin-treated. 582 gene sets are significant at FDR < 25%. 582 gene sets are significant at FDR < 25%. 538 gene sets are significantly enriched at nominal pvalue < 5%.

As for non-cisplatin-treated phenotype, 1584 / 4099 gene sets are upregulated. 147 gene sets are significantly enriched at FDR < 25%. 109 gene sets are significantly enriched at nominal pvalue < 1% and 224 gene sets are significantly enriched at nominal pvalue < 5%.

Based on above results, we uncover that HALLMARK_INTERFERON_ALPHA_RESPONSE is the top upregulated pathway for the cisplatin-treated phenotype, along with HALLMARK_INTERFERON_GAMMA_RESPONSE, HALLMARK_INFLAMMATORY_RESPONSE and so on. The non-cisplatin-treated phenotype shows significant enrichment for REACTOME_SELENOAMINO_ACID_METABOLISM,  HALLMARK_MYC_TARGETS_V2, 	REACTOME_SELENOAMINO_ACID_METABOLISM.

In my results of Thresholded Over-Representation Analysis in assignment 2, the upregulated genes are significantly enriched in p53 pathway, DNA repair pathway and the downregulated genes are significantly enriched in cholesterol metabolism related pathways. Comparing to the above results, we see that upregulated genes are also enriched in HALLMARK_P53_PATHWAY and downregulated genes show significant enrichment for HALLMARK_CHOLESTEROL_HOMEOSTASIS (not in top 20 pathways). We find some similarity between the two results. However, it is difficult to compare two results directly. Because we use different annotation genesets for g:Profier and GSEA.

### Visualization in Cytoscape

**Cytoscape**

Cytoscape is an open-source software platform for visualizing and analyzing biological networks, including protein-protein interaction networks, metabolic networks, and signaling networks.

Cytoscape provides a rich set of features for network visualization and editing, allowing users to easily create and customize network layouts, annotate and color code nodes and edges, and adjust node and edge sizes. In addition, Cytoscape offers a variety of analysis tools, such as network layout algorithms, network clustering analysis, and network topology analysis, to help users better understand network structures and functions.

One of the most important features of Cytoscape is its extensibility. Users can install various plugins to extend Cytoscape's functionality to more domains and tasks. For example, many plugins are available for gene expression data analysis, protein structure analysis, metabolic pathway analysis, and more.

Cytoscape also supports multiple data formats, including common bioinformatics file formats such as GML, SIF, XGMML, and more. Additionally, it supports data interaction with external databases, such as importing gene expression data, protein-protein interaction data, and more.

**Enrichmentmap**

Enrichmentmap is a Cytoscape plugin used for visualizing and analyzing gene set enrichment results. This plugin can display gene set enrichment results as a graphical network, where nodes represent gene sets and edges represent the similarity between gene sets. Users can use Enrichmentmap to compare multiple gene set enrichment results, identify common enriched pathways, and further explore the biological significance of these pathways.

**AutoAnnotate**

AutoAnnotate is another Cytoscape plugin used for automating the annotation of network nodes. This plugin can use various public databases, such as Gene Ontology, Kegg, and Reactome, to annotate nodes with biological functions and pathway information. Users can choose different databases and annotation methods based on their requirements to quickly and accurately annotate network nodes.

I use the EnrichmentMap plugin from CytoScape to visualize my GSEA results. I import the results of GSEA into EnrichmentMap. Set `FDR q-value cutoff` at 0.05, `p-value cutoff` at 1.0, `NES(GSEA only)` at `ALL`, `Data Set Edges` at `Automatic`, `Cutoff(edge similarity)` at `0.375`, `Metric` at `Jaccard+Overlap Combined`. Then build an enrichment map.

The main network contains 223 nodes and 524 edges. There are so many nodes in network that we could not annotate them clearly. Then I change FDR q-value cutoff at 0.001 to remove some nodes in main network. There are 58 nodes and 161 edges left.

Then I use the following parameters of AutoAnnotate plugin from Cytoscape to annotate the network:

Cluster algorithm: MCL Cluster

Edge weight column: None

Layout network to prevent cluster overlap: TRUE

Label column: GS_DESCR

Label Algorithm: WordCloud: Adjacent Words(default)

Max words per label: 3

Minimum word occurence: 1

Adjacent word bonus: 8

There are 21 clusters in the annotated network.

The major themes present in the network are hallmark gamma response, hallmark v2, human geneset p53, and human geneset inflammatory. They fit with the model perfectly. There is no novel pathways or themes.

## Interpretation and detailed view of results

According to the original paper, they performed gene set enrichment analysis (GSEA) for up- and downregulated genes in cisplatin condition to evaluate pathway enrichment under cisplatin treatment.They choose the following databases REACTOM, KEGG, HALLMARK, GO as the annotation databases.The interferon alpha and gamma responses were the top upregulated pathways, along with p53 pathway, inflammatory response, IL-6 and TNFa signaling, epithelial-mesenchymal transition, endocytosis, hypoxia, KRAS signaling, DNA repair. The downregulated genes showed significant enrichment for Myc targets, cholesterol homeostasis, mTORC1 signaling, WNTbeta-catenin signaling.

Comparing my results to the results in original paper, I could confirm that the enrichment results support conclusions or mechanism discussed in the original paper. The annotation databases of this assignment and thresholded methods in Assignment 2 are different. So there are some difference in the description and numbers of pathways. But the main findings are generally consistent.

There are 893 significantly differentially expressed genes(p.adj < 0.05). However, 418 significant genes that are not annotated to any of the pathways returned in the enrichment analysis and 98 significant genes that are not annotated to any pathways in entire set of pathways used for the analysis. Then I use heatmap to visualize the expression of those genes.

## Reference

[1] LARIONOVA, Irina, et al. Tumor-associated macrophages respond to chemotherapy by detrimental transcriptional reprogramming and suppressing stabilin-1 mediated clearance of EGF. Frontiers in Immunology, 14: 543.

[2] Love MI, Huber W, Anders S (2014). “Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2.” Genome Biology, 15, 550. doi: [[10.1186/s13059-014-0550-8](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8)](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8).

[3] Kolde R (2019). *pheatmap: Pretty Heatmaps*. R package version 1.0.12,[https://cran.r-project.org/package=pheatmap](https://cran.r-project.org/package=pheatmap).

[4] Subramanian A, Tamayo P, Mootha VK, et al. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005;102(43):15545-15550. doi:10.1073/pnas.0506580102

[5] Reimand J, Isserlin R, Voisin V, et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc. 2019;14(2):482-517. doi:10.1038/s41596-018-0103-9

[6] Shannon P, Markiel A, Ozier O, et al. Cytoscape: a software environment for integrated models of biomolecular interaction networks. *Genome Res*. 2003;13(11):2498-2504. doi:10.1101/gr.1239303

[7] Merico D, Isserlin R, Stueker O, Emili A, Bader GD. Enrichment map: a network-based method for gene-set enrichment visualization and interpretation. *PLoS One*. 2010;5(11):e13984. Published 2010 Nov 15. doi:10.1371/journal.pone.0013984

[8] Kucera M, Isserlin R, Arkhangorodsky A, Bader GD. AutoAnnotate: A Cytoscape app for summarizing networks with semantic annotations. *F1000Res*. 2016;5:1717. Published 2016 Jul 15. doi:10.12688/f1000research.9090.1