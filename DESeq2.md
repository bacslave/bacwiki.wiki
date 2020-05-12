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


[`Phyloseq`]() -> [`DESeq2`](https://github.com/bacslave/bacwiki/wiki/library_DESeq2/) 로 자료를 변환하여 DEG처럼 log2FC를 이용한 마이크로바이옴 OTUs를 계산하기 위한 
