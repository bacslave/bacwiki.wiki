라이브러리 설치 또는 불러오기에서 에러가 나는 경우
```
library("phyloseq"); packageVersion("phyloseq")
```    
```
> library("phyloseq"); packageVersion("phyloseq")
Error: package or namespace load failed for ‘phyloseq’ in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]):
 ‘Biostrings’이라고 불리는 패키지가 없습니다
```
다른 패키지가 없어서 에러가 나는 경우,  
없다는 패키지를 새로 설치해주면 되지만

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
계속 끝 없는 꼬리물기인 경우에는 
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("Biostrings")
```
BiocManager를 이용하거나,

설치된 R version에서 안된다고 하면 최신 version을 다운받고

Rstudion의 > Tool > Global options > General > R version 에서 최신 version으로 설정하고

Rstudion off/on을 해준다.

