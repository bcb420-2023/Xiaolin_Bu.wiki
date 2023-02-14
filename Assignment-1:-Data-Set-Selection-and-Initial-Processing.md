# Assignment 1: Data Set Selection and Initial Processing

## Objectives
- Selecting an appropriate RNA-seq dataset from GEO database

- Complete the workflow of the GEO data processing

## Time management
Time estimated: **12h**, taken: **16h**.

Start date: **2023-01-31**, End date **2023-02-14**.

## Resources
**Link to R Notebook**

[R Notebook: Assignment 1: Data Set Selection and Initial Processing](https://github.com/bcb420-2023/Xiaolin_Bu/blob/main/Assignment1.Rmd)

**Database**

[Gene Expression omnibus, GEO](https://www.ncbi.nlm.nih.gov/geo/)

**Dataset**

[GSE224681](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE224681)

**Environment**

Rstudio Version: 2021.09.2 Build 382

R Vsersion: 4.1.2

## Procedure and Results

### 1. Environment preparation
The workflow of GEO data analysis requires the installation of some R packages, such as GEOquery, edgeR, limma, clusterProfiler, org.Hs.eg.db.

### 2. Data Selection
I searched the dataset in GEO database using the keyword, "Illumina Nextseq".I chose the dataset, GSE224681. Because tumor resistance to chemotherapy and metastatic relapse account for more than 90% of cancer specific mortality. Tumor associated macrophages (TAMs) can process chemotherapeutic agents and impair their action. Little is known about the direct effects of chemotherapy on TAMs. The experiment consists of treating tumor associated macrophages(TAMs) with cisplatin and comparing the induced expression changes with a control group. In this case, the experimental group would be TAMs that are treated with cisplatin, and the control group are TAMs that received no treatment.The study explored the role of cisplatin in TAMs. The dataset is from a project studying genes associated with chemotherapy resistance. I thought it would be interesting to explore the mechanism of chemotherapy resistance in TAMs.

### 3. Cleaning the Data
Lowly expressed genes should be removed from both biological and statistical perspectives; biologically, a gene must have a certain amount of expression to be able to transcribe and translate proteins and have biological significance; statistically, an overexpressed gene is not able to obtain significant differences and is not statistically significant.

The first principle to follow is that the count number of a gene should be at least 10-15 in some samples. we can artificially specify that only those above 10 are counted. However, it is slightly better to use cpm instead of raw counts. CPM is well known to eliminate sequencing depth differences.

### 4. Data Normalization

During sample preparation or sequencing, external factors that do not have biological significance can affect the expression of individual samples. For example, samples prepared in the first batch of an experiment will have higher expression overall than samples prepared in the second batch. Assuming that the range and distribution of expression values should be similar for all samples, normalization is needed to ensure that the expression distribution is similar for each sample throughout the experiment.

There are 7 common normalization methods:

1. Total count，TC

2. Upper Quartile, UQ

3. Median, Med

4. DESeq

5. Trimmed Mean of M-values, TMM

6. Quantile

7. Reads Per Kilobase Per Million mapped reads, RPKM



All these methods can be further divided into two categories based on their principles, the first one based on the size of the library (TMM, DESeq) and the second one based on the distribution of the number of reads (TC, UQ, Med, Q, RPKM).

The prerequisite assumption of TMM, DESeq in the first category is that the expression of most genes is not different, and then, based on this assumption a normalization factor is proposed for the criteria based on the mean, or median, proportion, etc. In the case of TMM, however, the ratio is calculated by comparing each sequencing data with the reference data, whereas DESeq considers all samples.

The second type of normalization method presupposes that the distribution of the number of reads should be similar, either in single quartiles (TC, Med, UQ, RPKM), or in all quartiles (Q).

In our work flow, we use TMM of edgeR to normalize the data.

### 5. Mapping to HUGO Symbols
Supplementary file reveals that the rownames in the data are Ensemble Gene IDs. We must map from Ensemble IDs to HUGO symbols. Same as other gene IDs, Ensemble gene IDs may not match the gene information we want to obtain one-to-one. Some Ensemble gene IDs may not have corresponding symbol IDs, some Ensemble gene IDs may correspond to multiple symbol IDs, and some Ensemble gene IDs have multiple correspondences to one. We should remove the Ensemble gene IDs which are not able to be mapped to the symbol IDs.In the case of multiple symbol IDs for one Ensemble gene ID, we only need to select one of the matching relationships. In the case of multiple Ensemble gene IDs corresponding to one symbol ID, we can merge them by taking the mean, maximum or sum. 

In  our workflow, we merge multiple Ensemble gene IDs corresponding to one symbol ID by taking the sum.We use the bitr function of clusterProfiler to transform the IDs.

## Conclusion
In this assignment, I learned how to find the desired dataset in the GEO database, the process of data cleaning and normalization, and the process of gene ID conversion. In this job, I think it is relatively significant to find the appropriate dataset for downstream analysis. In short, I am familiar with the Procedure of GEO data processing, and what needs to be further learned is the methods and principles in the workflow.