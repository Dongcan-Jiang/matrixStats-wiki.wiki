





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
+ }
```



## Data type "integer"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751583 93.6    2637877 140.9  2164898 115.7
Vcells 12897306 98.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751570 93.6    2637877 140.9  2164898 115.7
Vcells 12897548 98.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   | 0.0038| 0.0092| 0.0156| 0.0114| 0.0164| 0.3030|
|2  |colVarColMeans            | 0.0185| 0.0316| 0.0481| 0.0420| 0.0597| 0.2899|
|4  |genefilter::rowVars(t(.)) | 0.0485| 0.0670| 0.0980| 0.0949| 0.1209| 0.1963|
|3  |apply+var                 | 0.3257| 0.3896| 0.5198| 0.5649| 0.5988| 0.7880|


|   |expr                      |   min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|-----:|------:|------:|------:|------:|------:|
|1  |colVars                   |  1.00|  1.000|  1.000|  1.000|  1.000| 1.0000|
|2  |colVarColMeans            |  4.80|  3.416|  3.071|  3.695|  3.647| 0.9568|
|4  |genefilter::rowVars(t(.)) | 12.60|  7.249|  6.262|  8.355|  7.388| 0.6480|
|3  |apply+var                 | 84.59| 42.162| 33.221| 49.742| 36.598| 2.6010|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             | 0.0054| 0.0069| 0.0147| 0.0104| 0.0127| 0.3538|
|2  |rowVarRowMeans      | 0.0312| 0.0437| 0.0545| 0.0550| 0.0647| 0.0882|
|4  |genefilter::rowVars | 0.0535| 0.0670| 0.0822| 0.0818| 0.0953| 0.1813|
|3  |apply+var           | 0.4900| 0.5228| 0.5383| 0.5374| 0.5514| 0.6771|


|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             |  1.000|  1.000|  1.000|  1.000|  1.000| 1.0000|
|2  |rowVarRowMeans      |  5.785|  6.305|  3.712|  5.296|  5.091| 0.2492|
|4  |genefilter::rowVars |  9.928|  9.666|  5.597|  7.870|  7.500| 0.5125|
|3  |apply+var           | 90.918| 75.436| 36.674| 51.698| 43.407| 1.9140|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |  min|   lq|  mean| median|    uq|   max|
|:--|:-------|----:|----:|-----:|------:|-----:|-----:|
|2  |rowVars | 5.39| 6.93| 14.68|  10.39| 12.70| 353.8|
|1  |colVars | 3.85| 9.24| 15.65|  11.36| 16.36| 303.0|


|   |expr    |    min|    lq|  mean| median|    uq|    max|
|:--|:-------|------:|-----:|-----:|------:|-----:|------:|
|2  |rowVars | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colVars | 0.7143| 1.333| 1.066|  1.093| 1.288| 0.8564|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752122 93.6    2637877 140.9  2637877 140.9
Vcells 12899363 98.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752116 93.6    2637877 140.9  2637877 140.9
Vcells 12904406 98.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|     max|
|:--|:-------------------------|------:|------:|------:|------:|------:|-------:|
|1  |colVars                   | 0.0708| 0.0887| 0.0977| 0.0970| 0.1082|  0.1247|
|2  |colVarColMeans            | 0.0905| 0.1632| 0.1776| 0.1757| 0.2086|  0.2995|
|4  |genefilter::rowVars(t(.)) | 0.2433| 0.3649| 0.4191| 0.3927| 0.4804|  1.3570|
|3  |apply+var                 | 3.0588| 3.7069| 5.1174| 5.2469| 6.0963| 13.3209|


|   |expr                      |    min|     lq|   mean| median|     uq|     max|
|:--|:-------------------------|------:|------:|------:|------:|------:|-------:|
|1  |colVars                   |  1.000|  1.000|  1.000|  1.000|  1.000|   1.000|
|2  |colVarColMeans            |  1.277|  1.839|  1.818|  1.812|  1.929|   2.401|
|4  |genefilter::rowVars(t(.)) |  3.435|  4.113|  4.291|  4.048|  4.441|  10.880|
|3  |apply+var                 | 43.184| 41.776| 52.404| 54.087| 56.357| 106.802|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|     max|
|:--|:-------------------|------:|------:|------:|------:|------:|-------:|
|1  |rowVars             | 0.0704| 0.0876| 0.1014| 0.0920| 0.1091|  0.2575|
|2  |rowVarRowMeans      | 0.1328| 0.1804| 0.2193| 0.2260| 0.2589|  0.3214|
|4  |genefilter::rowVars | 0.2075| 0.2816| 0.3237| 0.3313| 0.3721|  0.4181|
|3  |apply+var           | 3.0923| 3.2596| 4.9380| 5.2631| 5.5304| 12.8382|


|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|2  |rowVarRowMeans      |  1.885|  2.059|  2.163|  2.456|  2.372|  1.248|
|4  |genefilter::rowVars |  2.945|  3.215|  3.194|  3.600|  3.409|  1.623|
|3  |apply+var           | 43.896| 37.219| 48.716| 57.204| 50.675| 49.850|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|   mean| median|    uq|   max|
|:--|:-------|-----:|-----:|------:|------:|-----:|-----:|
|2  |rowVars | 70.45| 87.58| 101.36|  92.00| 109.1| 257.5|
|1  |colVars | 70.83| 88.73|  97.65|  97.01| 108.2| 124.7|


|   |expr    |   min|    lq|   mean| median|     uq|    max|
|:--|:-------|-----:|-----:|------:|------:|------:|------:|
|2  |rowVars | 1.000| 1.000| 1.0000|  1.000| 1.0000| 1.0000|
|1  |colVars | 1.006| 1.013| 0.9634|  1.054| 0.9912| 0.4843|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752157 93.6    2637877 140.9  2637877 140.9
Vcells 12899850 98.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752151 93.6    2637877 140.9  2637877 140.9
Vcells 12904893 98.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   | 0.0708| 0.0814| 0.0904| 0.0889| 0.0999| 0.1324|
|2  |colVarColMeans            | 0.0866| 0.1074| 0.1542| 0.1686| 0.1846| 0.2302|
|4  |genefilter::rowVars(t(.)) | 0.2421| 0.2575| 0.3440| 0.3647| 0.4073| 0.4847|
|3  |apply+var                 | 0.5582| 0.6652| 0.9006| 0.9845| 1.0478| 1.2819|


|   |expr                      |   min|    lq|  mean| median|     uq|   max|
|:--|:-------------------------|-----:|-----:|-----:|------:|------:|-----:|
|1  |colVars                   | 1.000| 1.000| 1.000|  1.000|  1.000| 1.000|
|2  |colVarColMeans            | 1.223| 1.319| 1.705|  1.896|  1.848| 1.738|
|4  |genefilter::rowVars(t(.)) | 3.418| 3.163| 3.804|  4.102|  4.077| 3.660|
|3  |apply+var                 | 7.880| 8.170| 9.957| 11.071| 10.489| 9.680|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             | 0.0728| 0.0787| 0.0872| 0.0862| 0.0914| 0.1428|
|2  |rowVarRowMeans      | 0.1317| 0.1374| 0.1711| 0.1494| 0.2086| 0.3049|
|4  |genefilter::rowVars | 0.2063| 0.2098| 0.2485| 0.2252| 0.2654| 0.4084|
|3  |apply+var           | 0.5624| 0.6205| 0.7546| 0.6687| 0.9533| 1.2981|


|   |expr                |   min|    lq|  mean| median|     uq|   max|
|:--|:-------------------|-----:|-----:|-----:|------:|------:|-----:|
|1  |rowVars             | 1.000| 1.000| 1.000|  1.000|  1.000| 1.000|
|2  |rowVarRowMeans      | 1.810| 1.746| 1.962|  1.732|  2.282| 2.135|
|4  |genefilter::rowVars | 2.836| 2.665| 2.848|  2.612|  2.903| 2.860|
|3  |apply+var           | 7.730| 7.883| 8.649|  7.754| 10.427| 9.089|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowVars | 72.76| 78.72| 87.25|  86.23| 91.43| 142.8|
|1  |colVars | 70.83| 81.42| 90.44|  88.93| 99.90| 132.4|


|   |expr    |    min|    lq|  mean| median|    uq|    max|
|:--|:-------|------:|-----:|-----:|------:|-----:|------:|
|2  |rowVars | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colVars | 0.9736| 1.034| 1.037|  1.031| 1.093| 0.9272|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752188 93.6    2637877 140.9  2637877 140.9
Vcells 12900569 98.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752191 93.6    2637877 140.9  2637877 140.9
Vcells 12905627 98.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |colVars                   |  0.0743|  0.0949|  0.1052|  0.1011|  0.1215|  0.1994|
|2  |colVarColMeans            |  0.1074|  0.1355|  0.1870|  0.1913|  0.2300|  0.3676|
|4  |genefilter::rowVars(t(.)) |  0.2745|  0.3328|  0.4071|  0.4161|  0.4995|  0.5524|
|3  |apply+var                 | 27.1666| 37.4013| 42.2111| 43.1402| 46.1452| 58.7382|


|   |expr                      |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |colVars                   |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|2  |colVarColMeans            |   1.446|   1.428|   1.778|   1.893|   1.894|   1.844|
|4  |genefilter::rowVars(t(.)) |   3.694|   3.507|   3.870|   4.118|   4.112|   2.770|
|3  |apply+var                 | 365.648| 394.149| 401.315| 426.913| 379.941| 294.564|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |rowVars             |  0.0739|  0.0789|  0.1013|  0.0989|  0.1116|  0.2021|
|2  |rowVarRowMeans      |  0.1567|  0.1665|  0.2137|  0.2029|  0.2475|  0.3680|
|4  |genefilter::rowVars |  0.2398|  0.2564|  0.3260|  0.3197|  0.3780|  0.5220|
|3  |apply+var           | 27.5103| 30.4955| 36.2216| 35.0019| 41.5485| 52.3410|


|   |expr                |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |rowVars             |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|2  |rowVarRowMeans      |   2.120|   2.110|   2.110|   2.051|   2.217|   1.821|
|4  |genefilter::rowVars |   3.245|   3.249|   3.217|   3.232|   3.386|   2.583|
|3  |apply+var           | 372.204| 386.430| 357.548| 353.791| 372.175| 258.983|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowVars | 73.91| 78.92| 101.3|  98.93| 111.6| 202.1|
|1  |colVars | 74.30| 94.89| 105.2| 101.05| 121.5| 199.4|


|   |expr    |   min|    lq|  mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowVars | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colVars | 1.005| 1.202| 1.038|  1.021| 1.088| 0.9867|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752230 93.6    2637877 140.9  2637877 140.9
Vcells 12901047 98.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752224 93.6    2637877 140.9  2637877 140.9
Vcells 12951090 98.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |     min|      lq|    mean|  median|      uq|    max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|------:|
|1  |colVars                   |  0.6794|  0.7106|  0.8168|  0.8034|  0.8581|  2.039|
|2  |colVarColMeans            |  0.7164|  0.7639|  1.1030|  1.2817|  1.3885|  1.577|
|4  |genefilter::rowVars(t(.)) |  2.0441|  2.1713|  2.8913|  3.0902|  3.3033|  9.150|
|3  |apply+var                 | 30.4264| 43.7246| 49.3704| 50.2309| 54.1351| 81.430|


|   |expr                      |    min|     lq|  mean| median|     uq|     max|
|:--|:-------------------------|------:|------:|-----:|------:|------:|-------:|
|1  |colVars                   |  1.000|  1.000|  1.00|  1.000|  1.000|  1.0000|
|2  |colVarColMeans            |  1.054|  1.075|  1.35|  1.595|  1.618|  0.7733|
|4  |genefilter::rowVars(t(.)) |  3.009|  3.055|  3.54|  3.846|  3.850|  4.4873|
|3  |apply+var                 | 44.781| 61.530| 60.44| 62.523| 63.090| 39.9343|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |     min|      lq|    mean|  median|     uq|    max|
|:--|:-------------------|-------:|-------:|-------:|-------:|------:|------:|
|1  |rowVars             |  0.6825|  0.7595|  0.8566|  0.8225|  0.957|  1.137|
|2  |rowVarRowMeans      |  1.1452|  1.1837|  1.4860|  1.2977|  1.824|  3.102|
|4  |genefilter::rowVars |  1.7331|  1.8326|  2.2123|  1.9165|  2.601|  5.286|
|3  |apply+var           | 30.9588| 37.3222| 43.8149| 42.9801| 49.839| 74.796|


|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|2  |rowVarRowMeans      |  1.678|  1.558|  1.735|  1.578|  1.906|  2.728|
|4  |genefilter::rowVars |  2.539|  2.413|  2.583|  2.330|  2.718|  4.649|
|3  |apply+var           | 45.359| 49.140| 51.153| 52.258| 52.079| 65.775|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|  mean| median|    uq|  max|
|:-------|-----:|-----:|-----:|------:|-----:|----:|
|colVars | 679.4| 710.6| 816.8|  803.4| 858.1| 2039|
|rowVars | 682.5| 759.5| 856.6|  822.5| 957.0| 1137|


|expr    |   min|    lq|  mean| median|    uq|    max|
|:-------|-----:|-----:|-----:|------:|-----:|------:|
|colVars | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowVars | 1.004| 1.069| 1.049|  1.024| 1.115| 0.5577|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752264 93.6    2637877 140.9  2637877 140.9
Vcells 12901636 98.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752258 93.6    2637877 140.9  2637877 140.9
Vcells 12951679 98.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|    uq|     max|
|:--|:-------------------------|------:|------:|------:|------:|-----:|-------:|
|1  |colVars                   | 0.6702| 0.7793| 0.7955| 0.8211| 0.839|  0.9324|
|2  |colVarColMeans            | 0.6918| 0.8377| 1.1695| 1.2779| 1.390|  1.5772|
|4  |genefilter::rowVars(t(.)) | 2.0576| 2.9120| 3.1969| 3.2178| 3.441|  4.6183|
|3  |apply+var                 | 5.3639| 7.2289| 8.8747| 9.1438| 9.681| 21.8958|


|   |expr                      |   min|    lq|   mean| median|     uq|    max|
|:--|:-------------------------|-----:|-----:|------:|------:|------:|------:|
|1  |colVars                   | 1.000| 1.000|  1.000|  1.000|  1.000|  1.000|
|2  |colVarColMeans            | 1.032| 1.075|  1.470|  1.556|  1.656|  1.692|
|4  |genefilter::rowVars(t(.)) | 3.070| 3.736|  4.019|  3.919|  4.102|  4.953|
|3  |apply+var                 | 8.003| 9.276| 11.156| 11.136| 11.539| 23.484|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             | 0.7306| 0.8879| 0.9686| 0.9874|  1.057|  1.207|
|2  |rowVarRowMeans      | 1.1314| 1.6451| 1.6835| 1.8060|  1.860|  2.064|
|4  |genefilter::rowVars | 1.7546| 2.2422| 2.5708| 2.6302|  2.911|  3.670|
|3  |apply+var           | 5.4452| 8.3437| 9.3191| 9.6038| 10.092| 18.970|


|   |expr                |   min|    lq|  mean| median|    uq|    max|
|:--|:-------------------|-----:|-----:|-----:|------:|-----:|------:|
|1  |rowVars             | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|2  |rowVarRowMeans      | 1.548| 1.853| 1.738|  1.829| 1.760|  1.711|
|4  |genefilter::rowVars | 2.401| 2.525| 2.654|  2.664| 2.754|  3.041|
|3  |apply+var           | 7.453| 9.397| 9.621|  9.726| 9.549| 15.719|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|  mean| median|   uq|    max|
|:-------|-----:|-----:|-----:|------:|----:|------:|
|colVars | 670.2| 779.3| 795.5|  821.1|  839|  932.4|
|rowVars | 730.6| 887.9| 968.6|  987.4| 1057| 1206.8|


|expr    |  min|    lq|  mean| median|   uq|   max|
|:-------|----:|-----:|-----:|------:|----:|-----:|
|colVars | 1.00| 1.000| 1.000|  1.000| 1.00| 1.000|
|rowVars | 1.09| 1.139| 1.218|  1.202| 1.26| 1.294|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



## Data type "double"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752310 93.6    2637877 140.9  2637877 140.9
Vcells 13017410 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752295 93.6    2637877 140.9  2637877 140.9
Vcells 13017538 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   | 0.0035| 0.0071| 0.0104| 0.0092| 0.0119| 0.0266|
|2  |colVarColMeans            | 0.0177| 0.0223| 0.0326| 0.0281| 0.0366| 0.0816|
|4  |genefilter::rowVars(t(.)) | 0.0481| 0.0533| 0.0745| 0.0622| 0.0857| 0.1859|
|3  |apply+var                 | 0.3141| 0.3195| 0.3754| 0.3237| 0.3619| 0.5890|


|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|2  |colVarColMeans            |  5.111|  3.135|  3.140|  3.042|  3.064|  3.072|
|4  |genefilter::rowVars(t(.)) | 13.887|  7.486|  7.183|  6.729|  7.177|  7.000|
|3  |apply+var                 | 90.656| 44.860| 36.193| 35.038| 30.319| 22.173|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             | 0.0031| 0.0050| 0.0096| 0.0077| 0.0114| 0.0577|
|2  |rowVarRowMeans      | 0.0177| 0.0219| 0.0384| 0.0294| 0.0398| 0.6021|
|4  |genefilter::rowVars | 0.0346| 0.0391| 0.0641| 0.0535| 0.0666| 0.5104|
|3  |apply+var           | 0.3149| 0.3230| 0.4145| 0.3305| 0.5359| 0.9501|


|   |expr                |    min|     lq|   mean| median|     uq|   max|
|:--|:-------------------|------:|------:|------:|------:|------:|-----:|
|1  |rowVars             |   1.00|  1.000|  1.000|  1.000|  1.000|  1.00|
|2  |rowVarRowMeans      |   5.75|  4.384|  3.996|  3.825|  3.508| 10.43|
|4  |genefilter::rowVars |  11.25|  7.806|  6.664|  6.949|  5.864|  8.84|
|3  |apply+var           | 102.24| 64.524| 43.114| 42.920| 47.183| 16.45|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|   mean| median|    uq|   max|
|:--|:-------|-----:|-----:|------:|------:|-----:|-----:|
|2  |rowVars | 3.080| 5.005|  9.613|   7.70| 11.36| 57.74|
|1  |colVars | 3.465| 7.122| 10.372|   9.24| 11.94| 26.56|


|   |expr    |   min|    lq|  mean| median|    uq|  max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|----:|
|2  |rowVars | 1.000| 1.000| 1.000|    1.0| 1.000| 1.00|
|1  |colVars | 1.125| 1.423| 1.079|    1.2| 1.051| 0.46|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752329 93.6    2637877 140.9  2637877 140.9
Vcells 13018259 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752332 93.6    2637877 140.9  2637877 140.9
Vcells 13028317 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   | 0.0543| 0.0845| 0.0932| 0.0934| 0.1084| 0.1270|
|2  |colVarColMeans            | 0.0597| 0.0880| 0.1109| 0.1107| 0.1330| 0.2017|
|4  |genefilter::rowVars(t(.)) | 0.2479| 0.3322| 0.3934| 0.3878| 0.4689| 0.5470|
|3  |apply+var                 | 3.0319| 3.2307| 4.4890| 5.0637| 5.1961| 7.8969|


|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|1  |colVars                   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|2  |colVarColMeans            |  1.099|  1.041|  1.189|  1.186|  1.227|  1.588|
|4  |genefilter::rowVars(t(.)) |  4.567|  3.932|  4.219|  4.155|  4.327|  4.306|
|3  |apply+var                 | 55.858| 38.234| 48.144| 54.243| 47.950| 62.163|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|     max|
|:--|:-------------------|------:|------:|------:|------:|------:|-------:|
|1  |rowVars             | 0.0547| 0.0882| 0.1051| 0.1003| 0.1182|  0.1817|
|2  |rowVarRowMeans      | 0.0928| 0.1332| 0.1519| 0.1482| 0.1769|  0.2641|
|4  |genefilter::rowVars | 0.2125| 0.2983| 0.3393| 0.3359| 0.3875|  0.8835|
|3  |apply+var           | 3.0769| 4.8088| 4.9277| 5.2063| 5.3851| 11.5994|


|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|2  |rowVarRowMeans      |  1.697|  1.511|  1.446|  1.478|  1.497|  1.453|
|4  |genefilter::rowVars |  3.887|  3.384|  3.228|  3.349|  3.279|  4.862|
|3  |apply+var           | 56.288| 54.550| 46.891| 51.917| 45.566| 63.839|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|   mean| median|    uq|   max|
|:-------|-----:|-----:|------:|------:|-----:|-----:|
|colVars | 54.28| 84.50|  93.24|  93.35| 108.4| 127.0|
|rowVars | 54.66| 88.15| 105.09| 100.28| 118.2| 181.7|


|expr    |   min|    lq|  mean| median|    uq|  max|
|:-------|-----:|-----:|-----:|------:|-----:|----:|
|colVars | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|rowVars | 1.007| 1.043| 1.127|  1.074| 1.091| 1.43|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752373 93.6    2637877 140.9  2637877 140.9
Vcells 13019253 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752367 93.6    2637877 140.9  2637877 140.9
Vcells 13029296 99.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|2  |colVarColMeans            | 0.0597| 0.0735| 0.0956| 0.0903| 0.1118| 0.3411|
|1  |colVars                   | 0.0539| 0.0693| 0.0907| 0.0974| 0.1080| 0.1193|
|4  |genefilter::rowVars(t(.)) | 0.2475| 0.3719| 0.3887| 0.3888| 0.4410| 0.7253|
|3  |apply+var                 | 0.5436| 0.9370| 0.9442| 0.9834| 1.0273| 1.1460|


|   |expr                      |    min|      lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|-------:|------:|------:|------:|------:|
|2  |colVarColMeans            | 1.0000|  1.0000| 1.0000|  1.000| 1.0000| 1.0000|
|1  |colVars                   | 0.9032|  0.9424| 0.9486|  1.079| 0.9656| 0.3499|
|4  |genefilter::rowVars(t(.)) | 4.1483|  5.0576| 4.0641|  4.307| 3.9432| 2.1264|
|3  |apply+var                 | 9.1095| 12.7433| 9.8720| 10.893| 9.1859| 3.3600|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|1  |rowVars             | 0.0535| 0.0608| 0.0873| 0.0951| 0.1089| 0.1959|
|2  |rowVarRowMeans      | 0.0905| 0.1091| 0.1359| 0.1384| 0.1549| 0.2283|
|4  |genefilter::rowVars | 0.2083| 0.2244| 0.3002| 0.3182| 0.3515| 0.4631|
|3  |apply+var           | 0.5536| 0.7000| 0.8867| 0.9541| 0.9982| 1.2438|


|   |expr                |    min|     lq|   mean| median|    uq|   max|
|:--|:-------------------|------:|------:|------:|------:|-----:|-----:|
|1  |rowVars             |  1.000|  1.000|  1.000|  1.000| 1.000| 1.000|
|2  |rowVarRowMeans      |  1.691|  1.794|  1.556|  1.456| 1.422| 1.165|
|4  |genefilter::rowVars |  3.892|  3.690|  3.437|  3.346| 3.226| 2.364|
|3  |apply+var           | 10.345| 11.509| 10.153| 10.034| 9.162| 6.348|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowVars | 53.51| 60.82| 87.34|  95.08| 108.9| 195.9|
|1  |colVars | 53.90| 69.29| 90.73|  97.39| 108.0| 119.3|


|   |expr    |   min|    lq|  mean| median|     uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|------:|-----:|
|2  |rowVars | 1.000| 1.000| 1.000|  1.000| 1.0000| 1.000|
|1  |colVars | 1.007| 1.139| 1.039|  1.024| 0.9912| 0.609|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752415 93.6    2637877 140.9  2637877 140.9
Vcells 13019283 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752409 93.6    2637877 140.9  2637877 140.9
Vcells 13029326 99.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |colVars                   |  0.0577|  0.0893|  0.1028|  0.1024|  0.1136|  0.2025|
|2  |colVarColMeans            |  0.0766|  0.1166|  0.1391|  0.1342|  0.1778|  0.2221|
|4  |genefilter::rowVars(t(.)) |  0.2841|  0.4306|  0.4986|  0.4500|  0.5160|  4.6749|
|3  |apply+var                 | 27.0780| 38.0714| 44.3039| 44.2123| 50.5976| 65.4079|


|   |expr                      |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |colVars                   |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|2  |colVarColMeans            |   1.327|   1.306|   1.353|   1.310|   1.566|   1.097|
|4  |genefilter::rowVars(t(.)) |   4.920|   4.821|   4.849|   4.395|   4.544|  23.087|
|3  |apply+var                 | 468.933| 426.283| 430.863| 431.767| 445.548| 323.024|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |rowVars             |  0.0554|  0.0622|  0.0965|  0.0885|  0.1089|  0.1898|
|2  |rowVarRowMeans      |  0.1151|  0.1209|  0.1569|  0.1644|  0.1771|  0.2383|
|4  |genefilter::rowVars |  0.2433|  0.2810|  0.3398|  0.3268|  0.3975|  0.5705|
|3  |apply+var           | 27.3175| 31.5258| 37.6524| 34.7617| 43.9161| 59.0839|


|   |expr                |     min|      lq|    mean|  median|      uq|     max|
|:--|:-------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|1  |rowVars             |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|2  |rowVarRowMeans      |   2.076|   1.944|   1.625|   1.857|   1.625|   1.256|
|4  |genefilter::rowVars |   4.389|   4.520|   3.520|   3.691|   3.648|   3.006|
|3  |apply+var           | 492.793| 507.086| 390.005| 392.608| 403.111| 311.323|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|   mean| median|    uq|   max|
|:--|:-------|-----:|-----:|------:|------:|-----:|-----:|
|2  |rowVars | 55.43| 62.17|  96.54|  88.54| 108.9| 189.8|
|1  |colVars | 57.74| 89.31| 102.83| 102.40| 113.6| 202.5|


|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowVars | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colVars | 1.042| 1.437| 1.065|  1.157| 1.042| 1.067|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752448 93.6    2637877 140.9  2637877 140.9
Vcells 13020450 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752442  93.6    2637877 140.9  2637877 140.9
Vcells 13120493 100.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |     min|      lq|    mean|  median|      uq|    max|
|:--|:-------------------------|-------:|-------:|-------:|-------:|-------:|------:|
|2  |colVarColMeans            |  0.3984|  0.5788|  0.6621|  0.6402|  0.7574|  1.001|
|1  |colVars                   |  0.5166|  0.7786|  0.8167|  0.8731|  0.9010|  1.201|
|4  |genefilter::rowVars(t(.)) |  2.1442|  3.1763|  3.3279|  3.4165|  3.5882|  7.603|
|3  |apply+var                 | 30.8336| 43.8699| 48.1165| 48.6453| 51.7538| 66.952|


|   |expr                      |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------------|------:|------:|------:|------:|------:|------:|
|2  |colVarColMeans            |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colVars                   |  1.297|  1.345|  1.233|  1.364|  1.190|  1.200|
|4  |genefilter::rowVars(t(.)) |  5.382|  5.488|  5.026|  5.337|  4.737|  7.594|
|3  |apply+var                 | 77.388| 75.797| 72.668| 75.987| 68.331| 66.867|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |     min|      lq|    mean|  median|      uq|    max|
|:--|:-------------------|-------:|-------:|-------:|-------:|-------:|------:|
|2  |rowVarRowMeans      |  0.7064|  0.7666|  0.8541|  0.7776|  0.9735|  1.225|
|1  |rowVars             |  0.5582|  0.6621|  0.9238|  0.8533|  1.1666|  2.006|
|4  |genefilter::rowVars |  1.8605|  1.9034|  2.2013|  1.9527|  2.6477|  3.868|
|3  |apply+var           | 30.8021| 34.7937| 42.4410| 41.7246| 48.7273| 66.315|


|   |expr                |     min|      lq|   mean| median|     uq|    max|
|:--|:-------------------|-------:|-------:|------:|------:|------:|------:|
|2  |rowVarRowMeans      |  1.0000|  1.0000|  1.000|  1.000|  1.000|  1.000|
|1  |rowVars             |  0.7902|  0.8637|  1.082|  1.097|  1.198|  1.637|
|4  |genefilter::rowVars |  2.6338|  2.4828|  2.577|  2.511|  2.720|  3.157|
|3  |apply+var           | 43.6049| 45.3848| 49.693| 53.658| 50.051| 54.121|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|   uq|  max|
|:--|:-------|-----:|-----:|-----:|------:|----:|----:|
|2  |rowVars | 558.2| 662.1| 923.8|  853.3| 1167| 2006|
|1  |colVars | 516.6| 778.6| 816.7|  873.1|  901| 1201|


|   |expr    |    min|    lq|   mean| median|     uq|    max|
|:--|:-------|------:|-----:|------:|------:|------:|------:|
|2  |rowVars | 1.0000| 1.000| 1.0000|  1.000| 1.0000| 1.0000|
|1  |colVars | 0.9255| 1.176| 0.8841|  1.023| 0.7723| 0.5988|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752483 93.6    2637877 140.9  2637877 140.9
Vcells 13020473 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752477  93.6    2637877 140.9  2637877 140.9
Vcells 13120516 100.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |    min|     lq|   mean| median|     uq|      max|
|:--|:-------------------------|------:|------:|------:|------:|------:|--------:|
|2  |colVarColMeans            | 0.4015| 0.5759| 0.6639| 0.6479| 0.7551|   1.1934|
|1  |colVars                   | 0.5058| 0.5578| 0.7346| 0.7768| 0.8606|   0.9489|
|4  |genefilter::rowVars(t(.)) | 2.1280| 2.8107| 6.3427| 3.1320| 3.3941| 305.6133|
|3  |apply+var                 | 5.2061| 6.6085| 8.3026| 8.7115| 9.5338|  11.4485|


|   |expr                      |   min|      lq|   mean| median|     uq|      max|
|:--|:-------------------------|-----:|-------:|------:|------:|------:|--------:|
|2  |colVarColMeans            |  1.00|  1.0000|  1.000|  1.000|  1.000|   1.0000|
|1  |colVars                   |  1.26|  0.9686|  1.107|  1.199|  1.140|   0.7952|
|4  |genefilter::rowVars(t(.)) |  5.30|  4.8807|  9.554|  4.834|  4.495| 256.0955|
|3  |apply+var                 | 12.97| 11.4752| 12.506| 13.446| 12.626|   9.5935|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |    min|     lq|   mean| median|     uq|    max|
|:--|:-------------------|------:|------:|------:|------:|------:|------:|
|2  |rowVarRowMeans      | 0.6983| 0.9229| 0.9737| 0.9822|  1.037|  1.408|
|1  |rowVars             | 0.5301| 0.9362| 1.2216| 1.3196|  1.484|  1.736|
|4  |genefilter::rowVars | 1.8097| 2.4025| 2.8746| 2.7580|  2.910| 13.101|
|3  |apply+var           | 5.3231| 8.2744| 9.2792| 9.5761| 10.624| 12.068|


|   |expr                |    min|    lq|  mean| median|     uq|   max|
|:--|:-------------------|------:|-----:|-----:|------:|------:|-----:|
|2  |rowVarRowMeans      | 1.0000| 1.000| 1.000|  1.000|  1.000| 1.000|
|1  |rowVars             | 0.7591| 1.014| 1.255|  1.343|  1.431| 1.233|
|4  |genefilter::rowVars | 2.5915| 2.603| 2.952|  2.808|  2.807| 9.304|
|3  |apply+var           | 7.6229| 8.965| 9.530|  9.750| 10.248| 8.570|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|   mean| median|     uq|    max|
|:-------|-----:|-----:|------:|------:|------:|------:|
|colVars | 505.8| 557.8|  734.6|  776.8|  860.6|  948.9|
|rowVars | 530.1| 936.2| 1221.6| 1319.6| 1483.8| 1736.1|


|expr    |   min|    lq|  mean| median|    uq|  max|
|:-------|-----:|-----:|-----:|------:|-----:|----:|
|colVars | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|rowVars | 1.048| 1.678| 1.663|  1.699| 1.724| 1.83|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
Total processing time was 1.63 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:24:25 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



