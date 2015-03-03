





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks

This report benchmark the performance of colQuantiles() and rowQuantiles() against alternative methods.

## Alternative methods

* apply() + quantile()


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
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803424 43.0    1442291  77.1  1442291  77.1
Vcells 12392380 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   802936 42.9    1442291  77.1  1442291  77.1
Vcells 12390435 94.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|     uq|   max|
|:--------------|------:|------:|------:|------:|------:|-----:|
|colQuantiles   | 0.5763| 0.6207| 0.7712| 0.7108| 0.8998| 1.232|
|apply+quantile | 2.0195| 2.1011| 2.4397| 2.1721| 2.7062| 7.581|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 3.504| 3.385| 3.163|  3.056| 3.007| 6.156|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|     uq|   max|
|:--------------|------:|------:|------:|------:|------:|-----:|
|rowQuantiles   | 0.5697| 0.6177| 0.7676| 0.7158| 0.8919| 1.277|
|apply+quantile | 2.0072| 2.1070| 2.5201| 2.2091| 2.9638| 7.813|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 3.523| 3.411| 3.283|  3.086| 3.323| 6.117|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x10,benchmark.png)
![](figures/rowQuantiles,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|    lq|  mean| median|    uq|  max|
|:------------|-----:|-----:|-----:|------:|-----:|----:|
|colQuantiles | 576.3| 620.7| 771.2|  710.8| 899.8| 1231|
|rowQuantiles | 569.7| 617.7| 767.6|  715.8| 891.9| 1277|


|expr         |    min|    lq|   mean| median|     uq|   max|
|:------------|------:|-----:|------:|------:|------:|-----:|
|colQuantiles | 1.0000| 1.000| 1.0000|  1.000| 1.0000| 1.000|
|rowQuantiles | 0.9886| 0.995| 0.9953|  1.007| 0.9912| 1.037|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803602 43.0    1442291  77.1  1442291  77.1
Vcells 12392537 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803596 43.0    1442291  77.1  1442291  77.1
Vcells 12402580 94.7   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|    uq|   max|
|:--------------|------:|------:|------:|------:|-----:|-----:|
|colQuantiles   |  4.376|  6.089|  6.892|  7.085|  7.33| 14.05|
|apply+quantile | 21.102| 27.822| 30.035| 30.461| 32.02| 42.65|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles   | 1.000| 1.000| 1.000|    1.0| 1.000| 1.000|
|apply+quantile | 4.822| 4.569| 4.358|    4.3| 4.368| 3.034|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|     uq|    max|
|:--------------|------:|------:|------:|------:|------:|------:|
|rowQuantiles   |  4.325|  4.647|  7.267|  5.912|  6.909| 132.57|
|apply+quantile | 20.663| 23.325| 26.381| 26.167| 28.569|  38.38|


|expr           |   min|   lq| mean| median|    uq|    max|
|:--------------|-----:|----:|----:|------:|-----:|------:|
|rowQuantiles   | 1.000| 1.00| 1.00|  1.000| 1.000| 1.0000|
|apply+quantile | 4.777| 5.02| 3.63|  4.426| 4.135| 0.2895|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x100,benchmark.png)
![](figures/rowQuantiles,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|  mean| median|    uq|    max|
|:--|:------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowQuantiles | 4.325| 4.647| 7.267|  5.912| 6.909| 132.57|
|1  |colQuantiles | 4.376| 6.089| 6.892|  7.085| 7.330|  14.05|


|   |expr         |   min|   lq|   mean| median|    uq|   max|
|:--|:------------|-----:|----:|------:|------:|-----:|-----:|
|2  |rowQuantiles | 1.000| 1.00| 1.0000|  1.000| 1.000| 1.000|
|1  |colQuantiles | 1.012| 1.31| 0.9484|  1.198| 1.061| 0.106|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803637 43.0    1442291  77.1  1442291  77.1
Vcells 12392776 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803631 43.0    1442291  77.1  1442291  77.1
Vcells 12402819 94.7   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colQuantiles   | 2.195| 3.218| 3.341|  3.395| 3.547|  6.081|
|apply+quantile | 3.026| 4.443| 4.681|  4.610| 4.851| 10.547|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 1.378| 1.381| 1.401|  1.358| 1.367| 1.734|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowQuantiles   | 2.179| 3.457| 3.789|  3.546| 3.724| 12.88|
|apply+quantile | 3.076| 4.558| 5.145|  4.767| 5.052| 19.59|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 1.411| 1.318| 1.358|  1.344| 1.357| 1.521|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x10,benchmark.png)
![](figures/rowQuantiles,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|    lq|  mean| median|    uq|    max|
|:------------|-----:|-----:|-----:|------:|-----:|------:|
|colQuantiles | 2.195| 3.218| 3.341|  3.395| 3.547|  6.081|
|rowQuantiles | 2.179| 3.457| 3.789|  3.546| 3.724| 12.880|


|expr         |    min|    lq|  mean| median|   uq|   max|
|:------------|------:|-----:|-----:|------:|----:|-----:|
|colQuantiles | 1.0000| 1.000| 1.000|  1.000| 1.00| 1.000|
|rowQuantiles | 0.9926| 1.074| 1.134|  1.045| 1.05| 2.118|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803675 43.0    1442291  77.1  1442291  77.1
Vcells 12393063 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803669 43.0    1442291  77.1  1442291  77.1
Vcells 12403106 94.7   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|    uq|    max|
|:--------------|------:|------:|------:|------:|-----:|------:|
|colQuantiles   |  24.73|  29.17|  34.07|  32.49|  38.5|  52.51|
|apply+quantile | 215.44| 238.94| 260.49| 255.57| 276.1| 448.40|


|expr           |   min|    lq|  mean| median|    uq|  max|
|:--------------|-----:|-----:|-----:|------:|-----:|----:|
|colQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|apply+quantile | 8.713| 8.192| 7.646|  7.866| 7.173| 8.54|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|     uq|   max|
|:--------------|------:|------:|------:|------:|------:|-----:|
|rowQuantiles   |  22.97|  26.11|  35.35|  31.62|  40.37| 213.3|
|apply+quantile | 200.82| 239.00| 267.87| 268.46| 292.94| 375.5|


|expr           |   min|    lq|  mean| median|    uq|  max|
|:--------------|-----:|-----:|-----:|------:|-----:|----:|
|rowQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|apply+quantile | 8.744| 9.153| 7.579|  8.489| 7.257| 1.76|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x1000,benchmark.png)
![](figures/rowQuantiles,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|  mean| median|    uq|    max|
|:--|:------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowQuantiles | 22.97| 26.11| 35.35|  31.62| 40.37| 213.32|
|1  |colQuantiles | 24.73| 29.17| 34.07|  32.49| 38.50|  52.51|


|   |expr         |   min|    lq|   mean| median|     uq|    max|
|:--|:------------|-----:|-----:|------:|------:|------:|------:|
|2  |rowQuantiles | 1.000| 1.000| 1.0000|  1.000| 1.0000| 1.0000|
|1  |colQuantiles | 1.077| 1.117| 0.9638|  1.027| 0.9538| 0.2461|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803710 43.0    1442291  77.1  1442291  77.1
Vcells 12393851 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803704 43.0    1442291  77.1  1442291  77.1
Vcells 12493894 95.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|   mean| median|     uq|   max|
|:--------------|------:|------:|------:|------:|------:|-----:|
|colQuantiles   |  40.04|  43.95|  54.12|  51.37|  58.19| 222.7|
|apply+quantile | 227.00| 244.49| 264.06| 256.64| 282.71| 420.8|


|expr           |   min|    lq|  mean| median|    uq|  max|
|:--------------|-----:|-----:|-----:|------:|-----:|----:|
|colQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|apply+quantile | 5.669| 5.563| 4.879|  4.995| 4.858| 1.89|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|    lq|   mean| median|     uq|    max|
|:--------------|------:|-----:|------:|------:|------:|------:|
|rowQuantiles   |  40.85|  44.4|  50.73|  49.37|  54.83|  70.88|
|apply+quantile | 226.93| 248.4| 262.10| 258.20| 270.40| 389.32|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 5.555| 5.594| 5.167|  5.229| 4.931| 5.492|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x1000,benchmark.png)
![](figures/rowQuantiles,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|  mean| median|    uq|    max|
|:--|:------------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowQuantiles | 40.85| 44.40| 50.73|  49.37| 54.83|  70.88|
|1  |colQuantiles | 40.04| 43.95| 54.12|  51.37| 58.19| 222.69|


|   |expr         |    min|     lq|  mean| median|    uq|   max|
|:--|:------------|------:|------:|-----:|------:|-----:|-----:|
|2  |rowQuantiles | 1.0000| 1.0000| 1.000|   1.00| 1.000| 1.000|
|1  |colQuantiles | 0.9801| 0.9898| 1.067|   1.04| 1.061| 3.142|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803747 43.0    1442291  77.1  1442291  77.1
Vcells 12394330 94.6   35610798 271.7 68120027 519.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   803741 43.0    1442291  77.1  1442291  77.1
Vcells 12494373 95.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles   | 17.37| 19.85| 23.73|  22.98| 27.12| 45.90|
|apply+quantile | 30.14| 34.26| 38.61|  37.28| 43.07| 53.76|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 1.735| 1.726| 1.627|  1.622| 1.588| 1.171|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|rowQuantiles   | 17.88| 22.14| 25.21|  24.73| 28.05|  40.92|
|apply+quantile | 31.56| 37.20| 44.29|  42.33| 47.23| 179.83|


|expr           |   min|   lq|  mean| median|    uq|   max|
|:--------------|-----:|----:|-----:|------:|-----:|-----:|
|rowQuantiles   | 1.000| 1.00| 1.000|  1.000| 1.000| 1.000|
|apply+quantile | 1.765| 1.68| 1.757|  1.712| 1.684| 4.394|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x100,benchmark.png)
![](figures/rowQuantiles,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colQuantiles | 17.37| 19.85| 23.73|  22.98| 27.12| 45.90|
|rowQuantiles | 17.88| 22.14| 25.21|  24.73| 28.05| 40.92|


|expr         |  min|    lq|  mean| median|    uq|    max|
|:------------|----:|-----:|-----:|------:|-----:|------:|
|colQuantiles | 1.00| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowQuantiles | 1.03| 1.116| 1.062|  1.076| 1.034| 0.8915|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         BiocGenerics_0.13.6 splines_3.2.0      
 [4] MASS_7.3-39         munsell_0.4.2       lattice_0.20-30    
 [7] colorspace_1.2-4    R.cache_0.11.1-9000 multcomp_1.3-9     
[10] stringr_0.6.2       plyr_1.8.1          tools_3.2.0        
[13] parallel_3.2.0      grid_3.2.0          Biobase_2.27.2     
[16] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[19] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[22] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[25] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[28] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[31] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 2.7 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colQuantiles')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:18:28 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



