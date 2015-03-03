





[matrixStats]: Benchmark report

---------------------------------------


# weightedMean() benchmarks

This report benchmark the performance of weightedMean() against alternative methods.

## Alternative methods

* stats::weighted.mean()
* stats:::weighted.mean.default()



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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757423  93.9    2637877 140.9  2637877 140.9
Vcells 13339188 101.8   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|   mean| median|     uq|    max|
|:--|:-----------------------------|------:|------:|------:|------:|------:|------:|
|1  |weightedMean                  | 0.0058| 0.0069| 0.0091| 0.0077| 0.0085| 0.1382|
|3  |stats:::weighted.mean.default | 0.0204| 0.0216| 0.0230| 0.0221| 0.0231| 0.0789|
|2  |stats::weighted.mean          | 0.0277| 0.0289| 0.0307| 0.0296| 0.0308| 0.0801|


|   |expr                          |   min|    lq|  mean| median|    uq|    max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|------:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|3  |stats:::weighted.mean.default | 3.532| 3.111| 2.535|  2.875| 2.727| 0.5710|
|2  |stats::weighted.mean          | 4.799| 4.166| 3.382|  3.850| 3.636| 0.5794|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757483  93.9    2637877 140.9  2637877 140.9
Vcells 13348831 101.9   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|   mean| median|     uq|    max|
|:--|:-----------------------------|------:|------:|------:|------:|------:|------:|
|1  |weightedMean                  | 0.0693| 0.0797| 0.0841| 0.0830| 0.0878| 0.1332|
|3  |stats:::weighted.mean.default | 0.2687| 0.2854| 0.2932| 0.2895| 0.2943| 0.3442|
|2  |stats::weighted.mean          | 0.2768| 0.2989| 0.3083| 0.3032| 0.3099| 0.4142|


|   |expr                          |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|3  |stats:::weighted.mean.default | 3.878| 3.582| 3.489|  3.490| 3.353| 2.584|
|2  |stats::weighted.mean          | 3.994| 3.751| 3.668|  3.654| 3.531| 3.110|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757495  93.9    2637877 140.9  2637877 140.9
Vcells 13439351 102.6   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|  mean| median|     uq|    max|
|:--|:-----------------------------|------:|------:|-----:|------:|------:|------:|
|1  |weightedMean                  | 0.4011| 0.4429| 0.689| 0.7643| 0.8303|  1.165|
|3  |stats:::weighted.mean.default | 1.8732| 2.8387| 3.276| 3.1430| 3.4059| 14.490|
|2  |stats::weighted.mean          | 1.9506| 2.6158| 3.128| 3.1547| 3.3762| 13.995|


|   |expr                          |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000|  1.00|
|3  |stats:::weighted.mean.default | 4.670| 6.409| 4.755|  4.112| 4.102| 12.44|
|2  |stats::weighted.mean          | 4.863| 5.906| 4.540|  4.127| 4.066| 12.01|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757507  93.9    2637877 140.9  2637877 140.9
Vcells 14339359 109.5   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                          |    min|     lq|   mean| median|     uq|    max|
|:-----------------------------|------:|------:|------:|------:|------:|------:|
|weightedMean                  |  4.385|  4.657|  6.878|  7.763|  8.135|  10.62|
|stats::weighted.mean          | 22.415| 29.905| 37.715| 33.586| 39.088| 335.71|
|stats:::weighted.mean.default | 22.527| 31.567| 36.739| 35.880| 41.047|  53.69|


|expr                          |   min|    lq|  mean| median|    uq|    max|
|:-----------------------------|-----:|-----:|-----:|------:|-----:|------:|
|weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|stats::weighted.mean          | 5.112| 6.422| 5.484|  4.326| 4.805| 31.613|
|stats:::weighted.mean.default | 5.137| 6.779| 5.342|  4.622| 5.046|  5.056|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000000,benchmark.png)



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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757519  93.9    2637877 140.9  2637877 140.9
Vcells 13896076 106.1   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|   mean| median|     uq|    max|
|:--|:-----------------------------|------:|------:|------:|------:|------:|------:|
|1  |weightedMean                  | 0.0058| 0.0069| 0.0078| 0.0077| 0.0081| 0.0246|
|3  |stats:::weighted.mean.default | 0.0192| 0.0204| 0.0224| 0.0212| 0.0216| 0.0770|
|2  |stats::weighted.mean          | 0.0266| 0.0281| 0.0295| 0.0289| 0.0296| 0.0758|


|   |expr                          |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|3  |stats:::weighted.mean.default | 3.333| 2.944| 2.877|   2.75| 2.667| 3.125|
|2  |stats::weighted.mean          | 4.600| 4.055| 3.784|   3.75| 3.666| 3.078|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757531  93.9    2637877 140.9  2637877 140.9
Vcells 13905340 106.1   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|   mean| median|     uq|    max|
|:--|:-----------------------------|------:|------:|------:|------:|------:|------:|
|1  |weightedMean                  | 0.0416| 0.0474| 0.0661| 0.0668| 0.0818| 0.1351|
|3  |stats:::weighted.mean.default | 0.1667| 0.1709| 0.2327| 0.2443| 0.2939| 0.3723|
|2  |stats::weighted.mean          | 0.1752| 0.1817| 0.2386| 0.2446| 0.2858| 0.3565|


|   |expr                          |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|3  |stats:::weighted.mean.default | 4.009| 3.610| 3.522|  3.657| 3.593| 2.755|
|2  |stats::weighted.mean          | 4.213| 3.837| 3.611|  3.663| 3.494| 2.638|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757543  93.9    2637877 140.9  2637877 140.9
Vcells 13995658 106.8   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |    min|     lq|   mean| median|     uq|     max|
|:--|:-----------------------------|------:|------:|------:|------:|------:|-------:|
|1  |weightedMean                  | 0.4023| 0.4552| 0.6519| 0.7276| 0.8113|  0.9108|
|3  |stats:::weighted.mean.default | 1.8332| 2.4633| 3.1671| 2.9657| 3.1851| 14.1983|
|2  |stats::weighted.mean          | 1.8870| 2.8587| 3.0117| 3.0920| 3.2644|  4.1394|


|   |expr                          |   min|    lq|  mean| median|    uq|    max|
|:--|:-----------------------------|-----:|-----:|-----:|------:|-----:|------:|
|1  |weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|3  |stats:::weighted.mean.default | 4.557| 5.411| 4.858|  4.076| 3.926| 15.589|
|2  |stats::weighted.mean          | 4.691| 6.280| 4.620|  4.250| 4.024|  4.545|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1757555  93.9    2637877 140.9  2637877 140.9
Vcells 14896035 113.7   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                          |    min|     lq|   mean| median|     uq|     max|
|:-----------------------------|------:|------:|------:|------:|------:|-------:|
|weightedMean                  |  4.501|  4.575|  6.373|  7.034|  7.759|   8.449|
|stats::weighted.mean          | 22.807| 29.050| 34.820| 33.275| 39.182|  53.259|
|stats:::weighted.mean.default | 23.393| 30.675| 41.235| 34.300| 40.258| 333.434|


|expr                          |   min|    lq|  mean| median|    uq|    max|
|:-----------------------------|-----:|-----:|-----:|------:|-----:|------:|
|weightedMean                  | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|stats::weighted.mean          | 5.067| 6.350| 5.464|  4.730| 5.050|  6.304|
|stats:::weighted.mean.default | 5.197| 6.705| 6.471|  4.876| 5.189| 39.466|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000000,benchmark.png)



## Appendix

### Session information
```r
R Under development (unstable) (2015-02-27 r67909)
Platform: x86_64-w64-mingw32/x64 (64-bit)
Running under: Windows 7 x64 (build 7601) Service Pack 1

locale:
[1] LC_COLLATE=English_United States.1252 
[2] LC_CTYPE=English_United States.1252   
[3] LC_MONETARY=English_United States.1252
[4] LC_NUMERIC=C                          
[5] LC_TIME=English_United States.1252    

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.0-9000
[4] ggplot2_1.0.0           knitr_1.9.3             R.devices_2.13.0       
[7] R.utils_2.0.0           R.oo_1.19.0             R.methodsS3_1.7.0      

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 32.1 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMean')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:39:20 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



