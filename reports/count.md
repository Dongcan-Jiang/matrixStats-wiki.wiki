





[matrixStats]: Benchmark report

---------------------------------------



# count() benchmarks

This report benchmark the performance of count() against alternative methods.

## Alternative methods

* sum(x == value)


## Data type "integer"
### Data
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
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736625 92.8    2637877 140.9  2637877 140.9
Vcells 7160300 54.7   20861525 159.2 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |count           | 0.003995| 0.0044205| 0.0062311| 0.0047285| 0.004982| 0.153716|
|2  |sum(x == value) | 0.008350| 0.0086240| 0.0090054| 0.0088835| 0.009195| 0.013857|


|   |expr            |      min|      lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |count           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum(x == value) | 2.090113| 1.95091| 1.445241| 1.878714| 1.845644| 0.0901468|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736562 92.8    2637877 140.9  2637877 140.9
Vcells 7160623 54.7   20861525 159.2 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count           | 0.004624| 0.0050675| 0.0063139| 0.0054355| 0.0070505| 0.029312|
|2  |sum(x == value) | 0.085847| 0.0863830| 0.0929635| 0.0897235| 0.1005445| 0.105539|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |sum(x == value) | 18.56553| 17.04647| 14.72365| 16.50695| 14.26062| 3.600539|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736574 92.8    2637877 140.9  2637877 140.9
Vcells 7160631 54.7   20861525 159.2 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |count           | 0.004232| 0.004889| 0.0086786| 0.008008| 0.009654| 0.037415|
|2  |sum(x == value) | 0.783805| 0.917119| 1.0653348| 1.039516| 1.062616| 8.438950|


|   |expr            |      min|       lq|     mean|   median|     uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |count           |   1.0000|   1.0000|   1.0000|   1.0000|   1.00|   1.0000|
|2  |sum(x == value) | 185.2091| 187.5883| 122.7537| 129.8096| 110.07| 225.5499|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736586 92.8    2637877 140.9  2637877 140.9
Vcells 7161151 54.7   20861525 159.2 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |count           | 0.004339| 0.005221| 0.0213679| 0.033992| 0.035179|  0.04510|
|2  |sum(x == value) | 9.085904| 9.126681| 9.7710606| 9.361603| 9.692669| 13.78136|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |    1.000|    1.000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |sum(x == value) | 2094.009| 1748.071| 457.2784| 275.4061| 275.5243| 305.5733|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736598 92.8    2637877 140.9  2637877 140.9
Vcells 7161159 54.7   20861525 159.2 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|         lq|       mean|     median|        uq|        max|
|:--|:---------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |count           |  0.004204|  0.0052105|  0.0231749|  0.0066075|  0.041749|   0.049257|
|2  |sum(x == value) | 87.386860| 87.5205005| 91.5271191| 87.9299280| 90.228420| 215.544726|


|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |     1.0|     1.00|    1.000|     1.00|    1.000|    1.000|
|2  |sum(x == value) | 20786.6| 16796.95| 3949.412| 13307.59| 2161.212| 4375.921|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000000,benchmark.png)



## Data type "double"
### Data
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
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736610 92.8    2637877 140.9  2637877 140.9
Vcells 12716980 97.1   26863086 205.0 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |count           | 0.004060| 0.0043265| 0.0048558| 0.004617| 0.004844| 0.029656|
|2  |sum(x == value) | 0.007343| 0.0076080| 0.0078885| 0.007784| 0.008019| 0.011449|


|   |expr            |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |sum(x == value) | 1.808621| 1.758465| 1.624559| 1.685943| 1.65545| 0.3860602|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736622 92.8    2637877 140.9  2637877 140.9
Vcells 12716988 97.1   26863086 205.0 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count           | 0.004174| 0.0046680| 0.0055356| 0.0049995| 0.0059205| 0.028197|
|2  |sum(x == value) | 0.072061| 0.0722315| 0.0731798| 0.0727870| 0.0729780| 0.107225|


|   |expr            |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |count           |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.00000|
|2  |sum(x == value) | 17.26425| 15.47376| 13.21992| 14.55886| 12.32632| 3.80271|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736634 92.8    2637877 140.9  2637877 140.9
Vcells 12717275 97.1   26863086 205.0 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |count           | 0.004204| 0.004797| 0.0067730| 0.007248| 0.007938| 0.029153|
|2  |sum(x == value) | 0.696869| 0.698579| 0.7656932| 0.785836| 0.811830| 0.831579|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|  1.00000|
|2  |sum(x == value) | 165.7633| 145.6283| 113.0512| 108.4211| 102.2714| 28.52465|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736646 92.8    2637877 140.9  2637877 140.9
Vcells 12717610 97.1   26863086 205.0 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |count           | 0.004166| 0.0051005| 0.0204699| 0.0333885| 0.0344585|  0.040916|
|2  |sum(x == value) | 7.014798| 7.5535905| 7.8352935| 7.5706830| 7.6794735| 13.870612|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |    1.000|    1.000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |sum(x == value) | 1683.821| 1480.951| 382.7715| 226.7452| 222.8615| 339.0022|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736658 92.8    2637877 140.9  2637877 140.9
Vcells 12717618 97.1   26863086 205.0 46931553 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|       lq|      mean|    median|        uq|        max|
|:--|:---------------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |count           |  0.004144|  0.00522|  0.022478|  0.006183|  0.041502|   0.045338|
|2  |sum(x == value) | 72.474883| 72.64910| 75.755294| 74.223171| 74.916331| 192.621379|


|   |expr            |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |count           |     1.00|     1.00|    1.00|     1.00|    1.000|    1.000|
|2  |sum(x == value) | 17489.11| 13917.45| 3370.19| 12004.39| 1805.126| 4248.564|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000000,benchmark.png)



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
Total processing time was 24.92 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('count')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:56:12 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



