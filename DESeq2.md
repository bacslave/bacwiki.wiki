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
불러오기가 안된다면 [`패키지 설치`](https://github.com/bacslave/bacwiki/wiki/package-install) 참고
```
library("phyloseq"); packageVersion("phyloseq")
```    

### OTU count data into R
```
filepath = system.file("extdata", "study_1457_split_library_seqs_and_mapping.zip", package="phyloseq")
kostic = microbio_me_qiime(filepath)
```
여기서 `mapping.zip`은 qiime 'otu_table.biom'과 'mappling_file.txt'이다.  
즉 qiime raw 데이터가 필요하다.
 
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


### DESeq2 
불러오기가 안된다면 [`패키지 설치`](https://github.com/bacslave/bacwiki/wiki/package-install) 참고
```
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
```
Loading required namespace: DESeq2
converting counts to integer mode
Warning message:
In DESeqDataSet(se, design = design, ignoreRank) :
  some variables in design formula are characters, converting to factors
```
```
gm_mean = function(x, na.rm=TRUE){
  exp(sum(log(x[x > 0]), na.rm=na.rm) / length(x))
  }
geoMeans = apply(counts(diagdds), 1, gm_mean)
diagdds = estimateSizeFactors(diagdds, geoMeans = geoMeans)
diagdds = DESeq(diagdds, fitType="local")
```
마지막 계산은 시간이 소요된다.
```
res = results(diagdds)
res = res[order(res$padj, na.last=NA), ]
alpha = 0.01
sigtab = res[(res$padj < alpha), ]
sigtab = cbind(as(sigtab, "data.frame"), as(tax_table(kostic)[rownames(sigtab), ], "matrix"))
head(sigtab)
```
```
         baseMean log2FoldChange     lfcSE      stat       pvalue         padj  Kingdom         Phylum                Class             Order             Family            Genus Species  
64396  181.564648       2.195547 0.4282121  5.127241 2.940185e-07 0.0007238735 Bacteria   Fusobacteria Fusobacteria (class)   Fusobacteriales   Fusobacteriaceae    Fusobacterium    <NA>  
72853   28.633097      -1.604873 0.3310712 -4.847515 1.250173e-06 0.0015389626 Bacteria     Firmicutes           Clostridia     Clostridiales    Ruminococcaceae Faecalibacterium    <NA>  
374052  75.002469       2.523486 0.5411855  4.662885 3.118073e-06 0.0025588983 Bacteria   Fusobacteria Fusobacteria (class)   Fusobacteriales   Fusobacteriaceae    Fusobacterium    <NA>  
307981   3.258919       2.153038 0.4832019  4.455773 8.359162e-06 0.0051450643 Bacteria Proteobacteria  Gammaproteobacteria Enterobacteriales Enterobacteriaceae       Klebsiella    <NA>  
180285 168.356513      -1.204357 0.2782362 -4.328542 1.501000e-05 0.0073909224 Bacteria     Firmicutes           Clostridia     Clostridiales    Ruminococcaceae Faecalibacterium    <NA>  
```
```
posigtab = sigtab[sigtab[, "log2FoldChange"] > 0, ]
posigtab = posigtab[, c("baseMean", "log2FoldChange", "lfcSE", "padj", "Phylum", "Class", "Family", "Genus")]
```
```
library("ggplot2")
theme_set(theme_bw())
sigtabgen = subset(sigtab, !is.na(Genus))
# Phylum order
x = tapply(sigtabgen$log2FoldChange, sigtabgen$Phylum, function(x) max(x))
x = sort(x, TRUE)
sigtabgen$Phylum = factor(as.character(sigtabgen$Phylum), levels=names(x))
# Genus order
x = tapply(sigtabgen$log2FoldChange, sigtabgen$Genus, function(x) max(x))
x = sort(x, TRUE)
sigtabgen$Genus = factor(as.character(sigtabgen$Genus), levels=names(x))
ggplot(sigtabgen, aes(y=Genus, x=log2FoldChange, color=Phylum)) + 
  geom_vline(xintercept = 0.0, color = "gray", size = 0.5) +
  geom_point(size=6) + 
  theme(axis.text.x = element_text(angle = -90, hjust = 0, vjust=0.5))
```