Date : 2020.05.12

Journal of Allergy and Clinical Immunology (April 2020)  
Distinct associations of sputum and oral microbiota with atopic, immunologic, and clinical features in mild asthma  
논문에 실린 Figure를 그리고 싶어서 시작한 페이지


***
### Method

[`Negative binomial regression`](https://github.com/bacslave/bacwiki/wiki/Negative-binomial-regression) corrected for multiple testing (q<0.10) was used to determine specific OTUs that differed in relative abundance between groups.



### Figure

Mean difference in relative abundance (mean sequence reads) of specific bacterial taxa present in IS and OW in the two-group comparisons shown [`negative binomial regression`](https://github.com/bacslave/bacwiki/wiki/Negative-binomial-regression) model q<0.1).

***

[`DESeq2`](https://github.com/bacslave/bacwiki/wiki/library_DESeq2/), Differential gene expression analysis based on the negative binomial distribution  
(RNA-Seq 데이터에서 DEG를 계산하기 위한 library)

[`Phyloseq`](), Explore microbiome profiles using R  
(Microbiome 분석을 위한 library)



참고자료 Bioconductor, Example using Negative Binomial in Microbiome Differential Abundance
(https://www.bioconductor.org/packages/release/bioc/vignettes/phyloseq/inst/doc/phyloseq-mixture-models.html)

[`Phyloseq`]() -> [`DESeq2`](https://github.com/bacslave/bacwiki/wiki/library_DESeq2/) 로 자료를 변환하여 DEG처럼 log2FC를 이용한 마이크로바이옴 OTUs를 계산


***
### phyloseq 불러오기  
```
library("phyloseq"); packageVersion("phyloseq")
```    
```
> library("phyloseq"); packageVersion("phyloseq")
Error: package or namespace load failed for ‘phyloseq’ in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]):
 ‘Biostrings’이라고 불리는 패키지가 없습니다
```

Biostrings 설치 1  
```
install.packages("Biostrings")
```
```
> install.packages("Biostrings")
Installing package into ‘C:/Users/user/Documents/R/win-library/3.5’
(as ‘lib’ is unspecified)
Warning in install.packages :
  package ‘Biostrings’ is not available (for R version 3.5.1)
```
이 방법으로는 안되는 것 같다.  
Biostrings 설치 2  
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("Biostrings")
```
phyloseq 불러오기 2  
```
library("phyloseq"); packageVersion("phyloseq")
```    
```
> library("phyloseq"); packageVersion("phyloseq")
Error: package or namespace load failed for ‘phyloseq’ in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]):
 ‘rhdf5’이라고 불리는 패키지가 없습니다
In addition: Warning message:
패키지 ‘phyloseq’는 R 버전 3.5.2에서 작성되었습니다 
```

rhdf5 설치   
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("rhdf5")
```
phyloseq 불러오기 3  
```
library("phyloseq"); packageVersion("phyloseq")
```    
```
> library("phyloseq"); packageVersion("phyloseq")
Warning message:
패키지 ‘phyloseq’는 R 버전 3.5.2에서 작성되었습니다 
[1] ‘1.26.1’
```

한 줄 실행하려고 많이도 했다...

***
### OTU count data into R
```
filepath = system.file("extdata", "study_1457_split_library_seqs_and_mapping.zip", package="phyloseq")
kostic = microbio_me_qiime(filepath)
```
```
Found biom-format file, now parsing it... 
Done parsing biom... 
Importing Sample Metdadata from mapping file...
Merging the imported objects... 
Successfully merged, phyloseq-class created. 
 Returning... 
Warning message:
In microbio_me_qiime(filepath) : NAs introduced by coercion
```
```
kostic
```
```
> kostic
phyloseq-class experiment-level object
otu_table()   OTU Table:         [ 2505 taxa and 190 samples ]
```
```
head(sample_data(kostic)$DIAGNOSIS, 10)
sample_data() Sample Data:       [ 190 samples by 71 sample variables ]
tax_table()   Taxonomy Table:    [ 2505 taxa by 7 taxonomic ranks ]
```
```
> head(sample_data(kostic)$DIAGNOSIS, 10)
 [1] Healthy Tumor   Tumor   Healthy Healthy Healthy Tumor  
 [8] Healthy Healthy Healthy
Levels: Healthy None Tumor
```

***

### DESeq2 불러오기
```
BiocManager::install("DESeq2")
library("DESeq2"); packageVersion("DESeq2")
kostic <- subset_samples(kostic, DIAGNOSIS != "None")
kostic <- prune_samples(sample_sums(kostic) > 500, kostic)
kostic
```
```
> kostic
phyloseq-class experiment-level object
otu_table()   OTU Table:         [ 2505 taxa and 177 samples ]
sample_data() Sample Data:       [ 177 samples by 71 sample variables ]
tax_table()   Taxonomy Table:    [ 2505 taxa by 7 taxonomic ranks ]
```
```
diagdds = phyloseq_to_deseq2(kostic, ~ DIAGNOSIS)
```
에서 계속 에러가 나서, 결국  R studio의  R version을 4.0으로 올리고, 처음부터 모든 작업을 반복함


***
```
diagdds = phyloseq_to_deseq2(kostic, ~ DIAGNOSIS)
```
```
Loading required namespace: DESeq2
converting counts to integer mode
Warning message:
In DESeqDataSet(se, design = design, ignoreRank) :
  some variables in design formula are characters, converting to factors
```
