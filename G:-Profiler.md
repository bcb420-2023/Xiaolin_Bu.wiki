## Objective

Use this list of genes:[[genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt)](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [[g:profiler](https://biit.cs.ut.ee/gprofiler/gost)](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:

- Data sources : Reactome, Go biologoical process, and Wiki pathways
- Multiple hypothesis testing - Benjamini hochberg

## Time managerment

Started: Mar 7, 2023

Finished: Mar 7, 2023

Time Estimated: 3 hours

Time Spent: 2 hours

## Results

According to the assignment, I input 485 genes from the gene list to run query in the website of g:profiler.

### 1. What is the top term returned in each data source?

After running the query, 485 genes are found to be enriched in 1161 terms in the GO biological process, 135 pathways in Reactome, and 59 pathways in WikiPathways. The immune system process pathway is the top term in the GO biological process, with a term ID of GO:0002376 and an adjusted p-value of 6.246×10^(-123). In Reactome, the top term is Immune System, with an adjusted p-value of 1.910×10^(-77) and a term ID of REAC:R-HSA-168256. The most significant term in WikiPathways is the TYROBP causal network in the microglia pathway, which is numbered WP:WP3945, with an adjusted p-value of 4.841×10^(-21).

### 2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

There are 2014 genes in the term immune system process, 2041 genes in the  pathway Immune System and 60 genes in the geneset of TYROBP causal network in the microglia.

### 3. How many genes from our query are found in the above genesets?

From the gene list, 252 genes are found in the geneset of immune system process, 217 genes belong to the pathway Immune System and 27 genes are enriched in the term TYROBP causal network in the microglia.

### 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Before I change the size of the returned genesets, 485 genes from the gene list are found to be enriched in 1161 terms in the GO biological process, 135 pathways in Reactome, and 59 pathways in WikiPathways. Then I limit the size of the terms between 5 and 200 genes, the genes from the gene list are enriched in 899 terms in GO biological process, 113 pathways in Reactome, and 57 pathways in WikiPathways. The top term of GO biological process is regulation of leukocyte proliferation. Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell is the most significant term in Reactome. The top term in WikiPathways has not changed.

The results in GO biological process and Reactome have changed.

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

The 4 subtypes of ovarian cancer expression are: 1. Immunoreactive subtype 2. Differentiated subtype 3. Proliferative subtype 4. Mesenchymal subtype. According to the results, I find that these genes from the gene list are mainly enriched in immune-related pathways, such as those related to regulating the proliferation and differentiation of immune cells, regulating immune cell interactions and mediating immune responses. Therefore, I think that the list of genes represent the immunoreactive subtype of ovarian cancer.

### 6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

Based on the analysis, I found that the TFEC gene is not annotated in any pathway. I try to  input TFEC or ENSG00000105967 into the website of g:profiler, but no results is returned. The gene is not associated with the pathway in g:profiler. By searching for this gene in genecard, I found that TFEC (transcription factor EC) is a protein-coding gene. Diseases related to TFEC include Waldenberg Syndrome, Type 2A and Renal Cell Carcinoma of Childhood. Among its related pathways are C-MYB transcription factor network. Gene Ontology (GO) annotations associated with this gene include DNA-binding transcription factor activity and protein dimerization activity. However, this gene is not annotated in g:profiler.

## Reference

- Cook DP, Vanderhyden BC. Ovarian cancer and the evolution of subtype classifications using transcriptional profiling†. Biol Reprod. 2019 Sep 1;101(3):645-658. doi: 10.1093/biolre/ioz099. PMID: 31187121.
- Cancer Genome Atlas Research Network. Integrated genomic analyses of ovarian carcinoma. Nature. 2011 Jun 29;474(7353):609-15. doi: 10.1038/nature10166. Erratum in: Nature. 2012 Oct 11;490(7419):298. PMID: 21720365; PMCID: PMC3163504.
- Stelzer G, Rosen N, Plaschkes I, Zimmerman S, Twik M, Fishilevich S, Stein TI, Nudel R, Lieder I, Mazor Y, Kaplan S, Dahary D, Warshawsky D, Guan-Golan Y, Kohn A, Rappaport N, Safran M, Lancet D. The GeneCards Suite: From Gene Data Mining to Disease Genome Sequence Analyses. Curr Protoc Bioinformatics. 2016 Jun 20;54:1.30.1-1.30.33. doi: 10.1002/cpbi.5
. PMID: 27322403.