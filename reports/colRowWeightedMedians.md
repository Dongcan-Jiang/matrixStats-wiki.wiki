





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMedians() and rowWeightedMedians() benchmarks

This report benchmark the performance of colWeightedMedians() and rowWeightedMedians() against alternative methods.

## Alternative methods

* apply() + weightedMedian()


## Data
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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754956 93.8    2637877 140.9  2637877 140.9
Vcells 13016185 99.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753362 93.7    2637877 140.9  2637877 140.9
Vcells 13010582 99.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |    min|     lq|   mean| median|     uq|    max|
|:--|:--------------------|------:|------:|------:|------:|------:|------:|
|2  |apply+weigthedMedian | 0.1571| 0.1646| 0.2398| 0.2192| 0.3049| 0.6633|
|1  |colWeightedMedians   | 0.1767| 0.1790| 0.2622| 0.2995| 0.3289| 0.4127|


|   |expr                 |   min|    lq|  mean| median|    uq|    max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colWeightedMedians   | 1.125| 1.088| 1.093|  1.366| 1.079| 0.6222|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |    min|     lq|   mean| median|     uq|    max|
|:--|:--------------------|------:|------:|------:|------:|------:|------:|
|2  |apply+weigthedMedian | 0.1567| 0.1607| 0.1893| 0.1628| 0.1696| 0.3676|
|1  |rowWeightedMedians   | 0.1736| 0.1786| 0.2235| 0.1817| 0.2947| 0.4161|


|   |expr                 |   min|    lq| mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.00|  1.000| 1.000| 1.000|
|1  |rowWeightedMedians   | 1.108| 1.111| 1.18|  1.116| 1.738| 1.132|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x10,benchmark.png)
![](figures/rowWeightedMedians,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|  mean| median|    uq|   max|
|:--|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowWeightedMedians | 173.6| 178.6| 223.5|  181.7| 294.7| 416.1|
|1  |colWeightedMedians | 176.7| 179.0| 262.2|  299.5| 328.9| 412.7|


|   |expr               |   min|    lq|  mean| median|    uq|    max|
|:--|:------------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowWeightedMedians | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colWeightedMedians | 1.018| 1.002| 1.174|  1.648| 1.116| 0.9917|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753634 93.7    2637877 140.9  2637877 140.9
Vcells 13012033 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753628 93.7    2637877 140.9  2637877 140.9
Vcells 13022076 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|    max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |apply+weigthedMedian | 2.030| 3.090| 3.024|  3.144| 3.236|  3.965|
|1  |colWeightedMedians   | 2.126| 3.224| 3.314|  3.372| 3.483| 13.706|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colWeightedMedians   | 1.047| 1.043| 1.096|  1.072| 1.076| 3.456|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|    max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |apply+weigthedMedian | 2.008| 2.272| 3.002|  3.190| 3.361|  9.834|
|1  |rowWeightedMedians   | 2.147| 2.395| 3.192|  3.385| 3.525| 12.379|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |rowWeightedMedians   | 1.069| 1.054| 1.063|  1.061| 1.049| 1.259|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x100,benchmark.png)
![](figures/rowWeightedMedians,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |   min|    lq|  mean| median|    uq|   max|
|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 2.126| 3.224| 3.314|  3.372| 3.483| 13.71|
|rowWeightedMedians | 2.147| 2.395| 3.192|  3.385| 3.525| 12.38|


|expr               |  min|     lq|  mean| median|    uq|    max|
|:------------------|----:|------:|-----:|------:|-----:|------:|
|colWeightedMedians | 1.00| 1.0000| 1.000|  1.000| 1.000| 1.0000|
|rowWeightedMedians | 1.01| 0.7428| 0.963|  1.004| 1.012| 0.9032|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753667 93.7    2637877 140.9  2637877 140.9
Vcells 13013163 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753661 93.7    2637877 140.9  2637877 140.9
Vcells 13023206 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.058| 1.216| 1.456|  1.561| 1.602| 1.820|
|1  |colWeightedMedians   | 1.090| 1.190| 1.496|  1.614| 1.681| 1.856|


|   |expr                 |   min|     lq|  mean| median|   uq|  max|
|:--|:--------------------|-----:|------:|-----:|------:|----:|----:|
|2  |apply+weigthedMedian | 1.000| 1.0000| 1.000|  1.000| 1.00| 1.00|
|1  |colWeightedMedians   | 1.031| 0.9782| 1.028|  1.034| 1.05| 1.02|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.054| 1.133| 1.340|  1.264| 1.611| 1.731|
|1  |rowWeightedMedians   | 1.097| 1.179| 1.428|  1.522| 1.672| 1.882|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |rowWeightedMedians   | 1.041| 1.041| 1.066|  1.204| 1.038| 1.087|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x10,benchmark.png)
![](figures/rowWeightedMedians,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|  mean| median|    uq|   max|
|:--|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowWeightedMedians | 1.097| 1.179| 1.428|  1.522| 1.672| 1.882|
|1  |colWeightedMedians | 1.090| 1.190| 1.496|  1.614| 1.681| 1.856|


|   |expr               |    min|   lq|  mean| median|    uq|    max|
|:--|:------------------|------:|----:|-----:|------:|-----:|------:|
|2  |rowWeightedMedians | 1.0000| 1.00| 1.000|  1.000| 1.000| 1.0000|
|1  |colWeightedMedians | 0.9937| 1.01| 1.048|  1.061| 1.005| 0.9861|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753703 93.7    2637877 140.9  2637877 140.9
Vcells 13012766 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753697 93.7    2637877 140.9  2637877 140.9
Vcells 13022809 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 11.47| 14.67| 18.12|  18.78| 20.51| 32.78|
|1  |colWeightedMedians   | 12.21| 15.86| 19.45|  20.10| 21.27| 54.25|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|1  |colWeightedMedians   | 1.065| 1.081| 1.074|   1.07| 1.037| 1.655|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 11.33| 14.30| 17.99|  19.00| 20.65| 28.99|
|1  |rowWeightedMedians   | 12.09| 15.76| 19.21|  20.39| 21.41| 27.12|


|   |expr                 |   min|    lq|  mean| median|    uq|    max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |rowWeightedMedians   | 1.067| 1.102| 1.067|  1.073| 1.037| 0.9355|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x1000,benchmark.png)
![](figures/rowWeightedMedians,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |   min|    lq|  mean| median|    uq|   max|
|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 12.21| 15.86| 19.45|  20.10| 21.27| 54.25|
|rowWeightedMedians | 12.09| 15.76| 19.21|  20.39| 21.41| 27.12|


|expr               |    min|     lq|   mean| median|    uq|    max|
|:------------------|------:|------:|------:|------:|-----:|------:|
|colWeightedMedians | 1.0000| 1.0000| 1.0000|  1.000| 1.000| 1.0000|
|rowWeightedMedians | 0.9895| 0.9932| 0.9873|  1.014| 1.007| 0.4999|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753732 93.7    2637877 140.9  2637877 140.9
Vcells 13013229 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753735  93.7    2637877 140.9  2637877 140.9
Vcells 13113287 100.1   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 19.38| 24.04| 28.08|  28.73| 31.24| 40.89|
|1  |colWeightedMedians   | 20.27| 25.87| 29.39|  30.58| 32.73| 43.05|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colWeightedMedians   | 1.046| 1.076| 1.047|  1.064| 1.048| 1.053|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 20.13| 26.15| 33.41|  33.07| 38.48| 96.57|
|1  |rowWeightedMedians   | 20.98| 31.43| 36.05|  35.84| 41.28| 80.73|


|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |rowWeightedMedians   | 1.042| 1.202| 1.079|  1.084| 1.073| 0.836|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x1000,benchmark.png)
![](figures/rowWeightedMedians,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |   min|    lq|  mean| median|    uq|   max|
|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 20.27| 25.87| 29.39|  30.58| 32.73| 43.05|
|rowWeightedMedians | 20.98| 31.43| 36.05|  35.84| 41.28| 80.73|


|expr               |   min|    lq|  mean| median|    uq|   max|
|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMedians | 1.035| 1.215| 1.226|  1.172| 1.261| 1.875|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753777 93.7    2637877 140.9  2637877 140.9
Vcells 13014609 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753771  93.7    2637877 140.9  2637877 140.9
Vcells 13114652 100.1   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                 |   min|    lq|  mean| median|    uq|   max|
|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians   | 10.35| 11.41| 13.45|  13.84| 14.82| 25.81|
|apply+weigthedMedian | 10.25| 11.63| 13.69|  14.13| 14.97| 31.33|


|expr                 |    min|   lq|  mean| median|   uq|   max|
|:--------------------|------:|----:|-----:|------:|----:|-----:|
|colWeightedMedians   | 1.0000| 1.00| 1.000|  1.000| 1.00| 1.000|
|apply+weigthedMedian | 0.9904| 1.02| 1.018|  1.021| 1.01| 1.214|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |apply+weigthedMedian | 10.81| 13.56| 15.13|  15.42| 16.36| 42.06|
|1  |rowWeightedMedians   | 10.97| 13.73| 15.18|  15.50| 16.36| 27.08|


|   |expr                 |   min|    lq|  mean| median| uq|    max|
|:--|:--------------------|-----:|-----:|-----:|------:|--:|------:|
|2  |apply+weigthedMedian | 1.000| 1.000| 1.000|  1.000|  1| 1.0000|
|1  |rowWeightedMedians   | 1.015| 1.012| 1.003|  1.005|  1| 0.6438|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x100,benchmark.png)
![](figures/rowWeightedMedians,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |   min|    lq|  mean| median|    uq|   max|
|:------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 10.35| 11.41| 13.45|  13.84| 14.82| 25.81|
|rowWeightedMedians | 10.97| 13.73| 15.18|  15.50| 16.36| 27.08|


|expr               |  min|    lq|  mean| median|    uq|   max|
|:------------------|----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMedians | 1.00| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMedians | 1.06| 1.203| 1.129|  1.119| 1.104| 1.049|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x100,benchmark.png)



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
Total processing time was 49.18 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colWeightedMedians')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:25:58 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



