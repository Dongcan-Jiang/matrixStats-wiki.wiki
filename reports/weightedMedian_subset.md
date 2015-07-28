





[matrixStats]: Benchmark report

---------------------------------------



# weightedMedian() benchmarks on subsetted computation

This report benchmark the performance of weightedMedian() on subsetted computation.


## Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = "double")
> data <- data[1:3]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783069 95.3    3205452 171.2  3205452 171.2
Vcells 1756615 13.5   12458315  95.1 86222569 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |weightedMedian_x_w_S            | 0.022969| 0.0262620| 0.0273577| 0.027243| 0.0281545| 0.040116|
|2  |weightedMedian(x,w,idxs)        | 0.031559| 0.0330435| 0.0349320| 0.034348| 0.0356195| 0.047807|
|3  |weightedMedian(x[idxs],w[idxs]) | 0.038176| 0.0395240| 0.0420984| 0.040964| 0.0428775| 0.094133|


|   |expr                            |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |weightedMedian(x,w,idxs)        | 1.373982| 1.258225| 1.27686| 1.260801| 1.265144| 1.191719|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.662066| 1.504988| 1.53881| 1.503652| 1.522936| 2.346520|
_Figure: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian_x_w_S,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783095 95.3    3205452 171.2  3205452 171.2
Vcells 1781754 13.6    7973321  60.9 86222569 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 0.274916| 0.2810915| 0.2850538| 0.2833290| 0.285043| 0.317667|
|2  |weightedMedian(x,w,idxs)        | 0.464662| 0.4685115| 0.4737362| 0.4700360| 0.472048| 0.560717|
|3  |weightedMedian(x[idxs],w[idxs]) | 0.517152| 0.5213710| 0.5283217| 0.5234815| 0.526124| 0.608646|


|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMedian(x,w,idxs)        | 1.690196| 1.666758| 1.661919| 1.658976| 1.656059| 1.765109|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.881127| 1.854809| 1.853411| 1.847610| 1.845771| 1.915987|
_Figure: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian_x_w_S,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783107 95.3    3205452 171.2  3205452 171.2
Vcells 2029774 15.5    6378656  48.7 86222569 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 3.160696| 3.181767| 3.273436| 3.198684| 3.295989| 3.671673|
|2  |weightedMedian(x,w,idxs)        | 5.741897| 5.936645| 6.186723| 6.121036| 6.418689| 7.155704|
|3  |weightedMedian(x[idxs],w[idxs]) | 6.228534| 6.323125| 6.772269| 6.579442| 6.960873| 9.217449|


|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMedian(x,w,idxs)        | 1.816656| 1.865833| 1.889979| 1.913611| 1.947424| 1.948895|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.970621| 1.987300| 2.068857| 2.056922| 2.111922| 2.510422|
_Figure: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian_x_w_S,n=100000,benchmark.png)


## Appendix

### Session information
```r
R version 3.2.1 RC (2015-06-10 r68509)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 14.04.2 LTS

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.9-9000
[4] ggplot2_1.0.1           knitr_1.10.5            R.devices_2.13.0       
[7] R.utils_2.1.0           R.oo_1.19.0             R.methodsS3_1.7.0      

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   cwhmisc_5.0          base64enc_0.1-2     
 [7] tools_3.2.1          boot_1.3-16          digest_0.6.8        
[10] lattice_0.20-31      annotate_1.46.0      RSQLite_1.0.0       
[13] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[16] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[19] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[22] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[25] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[28] XML_3.98-1.2         laeken_0.4.6         limma_3.24.7        
[31] reshape2_1.4.1       magrittr_1.5         splines_3.2.1       
[34] scales_0.2.4         MASS_7.3-40          BiocGenerics_0.14.0 
[37] mime_0.3.1           colorspace_1.2-6     xtable_1.7-4        
[40] labeling_0.3         stringi_0.4-1        munsell_0.4.2       
```
Total processing time was 3.51 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMedian_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-28 00:14:09 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



