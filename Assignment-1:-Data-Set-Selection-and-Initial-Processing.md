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
I used edgeR to remove uninformative and/or lowly expressed genes by filtering out all reads whose counts are too low.For our experiment, the size of the smallest group of replicates n = 3. Use edgeR::cpm to conver to CPM, then filter out any rows with CPM < 3.Eventually we filtered out 50690 uninformative features.

### 4. Mapping to HUGO Symbols
Supplementary file reveals that the rownames in the data are Ensemble Gene IDs. We must map from Ensemble IDs to HUGO symbols.I found that 1034 expression values were unable to be mapped to HUGO symbols. I removed the unmapped rows.Then I demonstrated that there were 4 repeated identifiers before the mapping to HUGO symbols. I merged the rows based on the same HUGO symbols.The final coverage of my dataset is 12197 features across 6 samples.

## Conclusion
In this assignment, I learned how to find the desired dataset in the GEO database, the process of data cleaning and normalization, and the process of gene ID conversion. In this job, I think it is relatively significant to find the appropriate dataset for downstream analysis. In short, I am familiar with the Procedure of GEO data processing, and what needs to be further learned is the methods and principles in the workflow.