





[matrixStats]: Benchmark report

---------------------------------------



# logSumExp() benchmarks on subsetted computation

This report benchmark the performance of logSumExp() on subsetted computation.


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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737971 92.9    2637877 140.9  2637877 140.9
Vcells 2718733 20.8   12424113  94.8 46931553 358.1
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x,idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |logSumExp_x_S      | 0.018190| 0.0184115| 0.0185983| 0.0185350| 0.0186860| 0.021368|
|2  |logSumExp(x,idxs)  | 0.019904| 0.0200320| 0.0204285| 0.0201775| 0.0203445| 0.031764|
|3  |logSumExp(x[idxs]) | 0.022640| 0.0228190| 0.0235007| 0.0229420| 0.0230765| 0.062507|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |logSumExp(x,idxs)  | 1.094228| 1.088016| 1.098407| 1.088616| 1.088756| 1.486522|
|3  |logSumExp(x[idxs]) | 1.244640| 1.239388| 1.263592| 1.237766| 1.234962| 2.925262|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737991 92.9    2637877 140.9  2637877 140.9
Vcells 2728958 20.9    7951432  60.7 46931553 358.1
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x,idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |logSumExp_x_S      | 0.162083| 0.1624645| 0.1628407| 0.1626945| 0.1628635| 0.171552|
|2  |logSumExp(x,idxs)  | 0.178996| 0.1792870| 0.1800385| 0.1795195| 0.1798435| 0.197245|
|3  |logSumExp(x[idxs]) | 0.194484| 0.2008350| 0.2037732| 0.2051525| 0.2056260| 0.233367|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |logSumExp(x,idxs)  | 1.104348| 1.103546| 1.105611| 1.103415| 1.104259| 1.149768|
|3  |logSumExp(x[idxs]) | 1.199904| 1.236178| 1.251365| 1.260968| 1.262566| 1.360328|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738003 92.9    2637877 140.9  2637877 140.9
Vcells 2823978 21.6    7951432  60.7 46931553 358.1
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x,idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.605183| 1.606690| 1.628702| 1.608413| 1.613183| 1.784961|
|3  |logSumExp(x[idxs]) | 1.962098| 1.965941| 2.043471| 1.969539| 2.058024| 3.971720|
|2  |logSumExp(x,idxs)  | 2.032977| 2.034143| 2.073032| 2.036776| 2.064614| 2.471381|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |logSumExp(x[idxs]) | 1.222352| 1.223597| 1.254662| 1.224523| 1.275754| 2.225102|
|2  |logSumExp(x,idxs)  | 1.266508| 1.266046| 1.272812| 1.266326| 1.279839| 1.384557|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738015 92.9    2637877 140.9  2637877 140.9
Vcells 3768986 28.8    7951432  60.7 46931553 358.1
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x,idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |logSumExp_x_S      | 16.03993| 16.10606| 16.47005| 16.14950| 16.58515|  18.16673|
|3  |logSumExp(x[idxs]) | 26.11687| 26.74195| 30.34531| 28.16093| 28.76450| 150.38189|
|2  |logSumExp(x,idxs)  | 40.59316| 42.79276| 45.06114| 44.60037| 46.17875|  59.83052|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |logSumExp(x[idxs]) | 1.628240| 1.660366| 1.842454| 1.743765| 1.734353| 8.277871|
|2  |logSumExp(x,idxs)  | 2.530756| 2.656935| 2.735944| 2.761718| 2.784343| 3.293411|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x,idxs)() and logSumExp(x[idxs])() on n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n=1000000,benchmark.png)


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
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 11.98 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('logSumExp_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:57:46 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



