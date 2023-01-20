# Docker image preparation

## Run docker from the command line
`docker run -it risserlin/bcb420-base-image:latest /bin/bash`

## Start R environment
`R`

## Install the required R package
`BiocManager::install("DESeq2")`
`BiocManager::install("pheatmap")`

## Generate my own docker image
`docker commit -m "R env for Xiaolin_Bu" -a "Xiaolin_Bu" ff18afb9d56c risserlin/bcb420-base-image:Xiaolin_Bu`