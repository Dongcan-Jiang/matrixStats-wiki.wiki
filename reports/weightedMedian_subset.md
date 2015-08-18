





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
Ncells 1783033 95.3    3205452 171.2  3205452 171.2
Vcells 1756627 13.5   12458326  95.1 86222577 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMedian_x_w_S            | 0.022758| 0.0258775| 0.0270704| 0.0268565| 0.0279010| 0.048681|
|2  |weightedMedian(x,w,idxs)        | 0.031391| 0.0335575| 0.0352827| 0.0345270| 0.0362585| 0.048662|
|3  |weightedMedian(x[idxs],w[idxs]) | 0.038834| 0.0405370| 0.0428412| 0.0414850| 0.0427525| 0.097480|


|   |expr                            |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |weightedMedian(x,w,idxs)        | 1.379339| 1.296783| 1.303369| 1.285611| 1.299541| 0.9996097|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.706389| 1.566496| 1.582584| 1.544691| 1.532293| 2.0024239|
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
Ncells 1783059 95.3    3205452 171.2  3205452 171.2
Vcells 1781766 13.6    7973328  60.9 86222577 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMedian_x_w_S            | 0.273142| 0.2806015| 0.2910395| 0.2827325| 0.2954575| 0.390365|
|2  |weightedMedian(x,w,idxs)        | 0.465927| 0.4693495| 0.4867146| 0.4786060| 0.4897510| 0.684757|
|3  |weightedMedian(x[idxs],w[idxs]) | 0.516315| 0.5226125| 0.5362219| 0.5312275| 0.5393880| 0.643903|


|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMedian(x,w,idxs)        | 1.705805| 1.672655| 1.672332| 1.692787| 1.657602| 1.754145|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.890281| 1.862472| 1.842437| 1.878905| 1.825603| 1.649490|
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
Ncells 1783071 95.3    3205452 171.2  3205452 171.2
Vcells 2029786 15.5    6378662  48.7 86222577 657.9
> stats <- microbenchmark(weightedMedian_x_w_S = weightedMedian(x_S, w = w_S, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x,w,idxs)` = weightedMedian(x, w = w, idxs = idxs, ties = "mean", na.rm = FALSE), 
+     `weightedMedian(x[idxs],w[idxs])` = weightedMedian(x[idxs], w = w[idxs], ties = "mean", na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 3.142636| 3.166370| 3.232845| 3.203174| 3.259463| 3.897451|
|2  |weightedMedian(x,w,idxs)        | 5.714921| 5.944167| 6.070171| 6.030054| 6.167948| 6.964057|
|3  |weightedMedian(x[idxs],w[idxs]) | 6.178487| 6.393042| 6.659269| 6.552250| 6.690455| 8.876999|


|   |expr                            |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMedian(x,w,idxs)        | 1.818512| 1.877281| 1.877656| 1.882524| 1.892320| 1.786823|
|3  |weightedMedian(x[idxs],w[idxs]) | 1.966021| 2.019045| 2.059879| 2.045549| 2.052624| 2.277642|
_Figure: Benchmarking of weightedMedian_x_w_S(), weightedMedian(x,w,idxs)() and weightedMedian(x[idxs],w[idxs])() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian_x_w_S,n=100000,benchmark.png)


## Appendix

### Session information
```r
R version 3.2.1 RC (2015-06-10 r68509)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 14.04.3 LTS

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
Total processing time was 3.45 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:42:58 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



