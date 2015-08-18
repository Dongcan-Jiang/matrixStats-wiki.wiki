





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
Ncells 1736589 92.8    2637877 140.9  2637877 140.9
Vcells 7160312 54.7   20861456 159.2 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count           | 0.004197| 0.0045155| 0.0062582| 0.0048375| 0.0051085| 0.145698|
|2  |sum(x == value) | 0.008565| 0.0089125| 0.0093036| 0.0091850| 0.0094580| 0.017039|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum(x == value) | 2.040743| 1.973757| 1.486631| 1.898708| 1.851424| 0.1169474|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736526 92.8    2637877 140.9  2637877 140.9
Vcells 7160635 54.7   20861456 159.2 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |count           | 0.004178| 0.004879| 0.0061242| 0.005212| 0.0069095| 0.029121|
|2  |sum(x == value) | 0.078796| 0.081679| 0.0883551| 0.090228| 0.0916940| 0.129800|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |sum(x == value) | 18.85974| 16.74093| 14.42718| 17.31159| 13.27071| 4.457264|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736538 92.8    2637877 140.9  2637877 140.9
Vcells 7160643 54.7   20861456 159.2 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |count           | 0.004211| 0.0049675| 0.0085928| 0.007743| 0.0089255| 0.036059|
|2  |sum(x == value) | 0.784883| 0.9967525| 1.0194148| 1.002604| 1.0232760| 5.862298|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |sum(x == value) | 186.3887| 200.6548| 118.6355| 129.4853| 114.6464| 162.5752|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736550 92.8    2637877 140.9  2637877 140.9
Vcells 7161163 54.7   20861456 159.2 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |count           | 0.004501| 0.005072| 0.0204778| 0.0327075| 0.033875|  0.039463|
|2  |sum(x == value) | 8.419426| 9.066209| 9.4941459| 9.1775190| 9.443005| 12.213205|


|   |expr            |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |count           |    1.000|    1.000|   1.0000|   1.0000|   1.0000|   1.000|
|2  |sum(x == value) | 1870.568| 1787.502| 463.6323| 280.5937| 278.7603| 309.485|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736562 92.8    2637877 140.9  2637877 140.9
Vcells 7161171 54.7   20861456 159.2 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|         lq|       mean|     median|         uq|        max|
|:--|:---------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |count           |  0.003981|  0.0051465|  0.0229807|  0.0060385|  0.0416335|   0.053086|
|2  |sum(x == value) | 87.660641| 87.9138650| 92.1789699| 88.1105440| 89.1953790| 208.068911|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |     1.00|     1.00|    1.000|     1.00|    1.000|    1.000|
|2  |sum(x == value) | 22019.75| 17082.26| 4011.142| 14591.46| 2142.394| 3919.469|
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
Ncells  1736574 92.8    2637877 140.9  2637877 140.9
Vcells 12716997 97.1   26863101 205.0 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count           | 0.003985| 0.0043465| 0.0049232| 0.0046185| 0.0049375| 0.030032|
|2  |sum(x == value) | 0.007391| 0.0076000| 0.0078860| 0.0078810| 0.0080635| 0.011868|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum(x == value) | 1.854705| 1.748533| 1.601811| 1.706398| 1.633114| 0.3951785|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736586 92.8    2637877 140.9  2637877 140.9
Vcells 12717005 97.1   26863101 205.0 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |count           | 0.004082| 0.0046230| 0.0057732| 0.005031| 0.0060095| 0.037451|
|2  |sum(x == value) | 0.070139| 0.0704115| 0.0721472| 0.070981| 0.0717880| 0.110940|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |sum(x == value) | 17.18251| 15.23069| 12.49681| 14.10873| 11.94575| 2.962271|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736598 92.8    2637877 140.9  2637877 140.9
Vcells 12717293 97.1   26863101 205.0 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count           | 0.004245| 0.0047295| 0.0069669| 0.0071750| 0.0080495| 0.029725|
|2  |sum(x == value) | 0.696933| 0.7082785| 0.7549600| 0.7717955| 0.7763085| 0.858729|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |   1.0000|   1.0000|   1.0000|   1.0000|  1.00000|  1.00000|
|2  |sum(x == value) | 164.1774| 149.7576| 108.3645| 107.5673| 96.44183| 28.88912|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736610 92.8    2637877 140.9  2637877 140.9
Vcells 12717630 97.1   26863101 205.0 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |count           | 0.004080| 0.004971| 0.0197751| 0.0321415| 0.0332895|  0.039249|
|2  |sum(x == value) | 7.026439| 7.532941| 7.7876588| 7.6039720| 7.7207660| 12.219760|


|   |expr            |      min|       lq|     mean|  median|      uq|      max|
|:--|:---------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |count           |    1.000|    1.000|   1.0000|   1.000|   1.000|   1.0000|
|2  |sum(x == value) | 1722.166| 1515.377| 393.8107| 236.578| 231.928| 311.3394|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736622 92.8    2637877 140.9  2637877 140.9
Vcells 12717638 97.1   26863101 205.0 46932326 358.1
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|       lq|       mean|    median|         uq|      max|
|:--|:---------------|---------:|--------:|----------:|---------:|----------:|--------:|
|1  |count           |  0.004221|  0.00496|  0.0221477|  0.005805|  0.0411225|  0.05027|
|2  |sum(x == value) | 73.341020| 73.65383| 74.8971839| 75.172044| 75.4743065| 79.05284|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count           |     1.00|     1.00|    1.000|     1.00|    1.000|    1.000|
|2  |sum(x == value) | 17375.27| 14849.56| 3381.709| 12949.53| 1835.353| 1572.565|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000000,benchmark.png)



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
Total processing time was 24.66 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:25:20 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



