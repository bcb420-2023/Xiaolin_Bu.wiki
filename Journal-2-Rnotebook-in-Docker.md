# Docker image preparation

## Run docker from the command line
`docker run -it risserlin/bcb420-base-image:latest /bin/bash`

## Start R environment
`R`

## Install the required R package
`BiocManager::install("DESeq2")`
`BiocManager::install("pheatmap")`

## Generate my own docker image
`docker commit -m "R env for Xiaolin_Bu" -a "Xiaolin_Bu" 36f55bafd8e8 risserlin/bcb420-base-image:Xiaolin_Bu`


# Running Docker Environment

`docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio -p 24187:8787 risserlin/bcb420-base-image:Xiaolin_Bu`




# Difference analysis exercise
## Build the required matrix
`dat <- matrix(sample(0:1000,10*5),nrow = 5,ncol = 10)`

`colnames(dat) <- c(paste0("cond",1:5),paste0("ctrl",1:5))`

`rownames(dat) <- paste0("gene",1:5)`

## Build the required matrix
`condition <- factor(c(rep('cond',5),rep('ctrl',5)))`

`table(condition)`

`coldata <- data.frame(row.names = colnames(dat),condition)`

## Use DESeq2 for difference analysis

`library(DESeq2)`

`dds <- DESeqDataSetFromMatrix(dat,DataFrame(coldata), design = ~condition)`

`dds = DESeq(dds)`

`res <- results(dds)`

`res = res[order(res$padj),]`

`summary(res) `

## Running Docker Environment

`write.csv(res,file = "res.csv")`

# Export dockerfile
docker history --no-trunc 11e0f7e3f0a8  | tac | tr -s ' ' | cut -d " " -f 5- | sed 's,^/bin/sh -c #(nop) ,,g' | sed 's,^/bin/sh -c,RUN,g' | sed 's, && ,\n  & ,g' | sed 's,\s*[0-9]*[\.]*[0-9]*\s*[kMG]*B\s*$,,g' | head -n -1 > dockerfile1


# Log my progress in my journal

# References

[https://zhuanlan.zhihu.com/p/122380334](https://zhuanlan.zhihu.com/p/122380334)

[https://bioconductor.org/packages/release/bioc/html/DESeq2.html](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)









