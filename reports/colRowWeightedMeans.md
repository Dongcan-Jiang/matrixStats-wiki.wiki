





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMeans() and rowWeightedMeans() benchmarks

This report benchmark the performance of colWeightedMeans() and rowWeightedMeans() against alternative methods.

## Alternative methods

* apply() + weighted.mean()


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
Ncells  1753652 93.7    2637877 140.9  2637877 140.9
Vcells 13014067 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752211 93.6    2637877 140.9  2637877 140.9
Vcells 13008784 99.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|colWeightedMeans    | 0.0154| 0.0216| 0.0368| 0.0281| 0.0462| 0.4015|
|apply+weigthed.mean | 0.1663| 0.1738| 0.2510| 0.2781| 0.3037| 0.8419|


|expr                |  min|    lq|  mean| median|    uq|   max|
|:-------------------|----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans    |  1.0| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+weigthed.mean | 10.8| 8.062| 6.814|  9.897| 6.575| 2.097|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|rowWeightedMeans    | 0.0477| 0.0508| 0.0765| 0.0587| 0.0893| 0.5378|
|apply+weigthed.mean | 0.1655| 0.1757| 0.2328| 0.1805| 0.3037| 0.4585|


|expr                |   min|    lq|  mean| median|    uq|    max|
|:-------------------|-----:|-----:|-----:|------:|-----:|------:|
|rowWeightedMeans    | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|apply+weigthed.mean | 3.468| 3.458| 3.045|  3.075| 3.401| 0.8525|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x10,benchmark.png)
![](figures/rowWeightedMeans,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |   min|    lq|  mean| median|    uq|   max|
|:----------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 15.40| 21.56| 36.84|  28.10| 46.20| 401.5|
|rowWeightedMeans | 47.73| 50.81| 76.46|  58.71| 89.31| 537.8|


|expr             | min|    lq|  mean| median|    uq|   max|
|:----------------|---:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.0| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 3.1| 2.357| 2.075|  2.089| 1.933| 1.339|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752742 93.7    2637877 140.9  2637877 140.9
Vcells 13010716 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752736 93.7    2637877 140.9  2637877 140.9
Vcells 13020759 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|colWeightedMeans    | 0.0554| 0.0887| 0.1113| 0.0995| 0.1463| 0.2163|
|apply+weigthed.mean | 1.6264| 1.7421| 2.4824| 2.7112| 2.7686| 4.5956|


|expr                |   min|    lq|  mean| median|    uq|   max|
|:-------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans    |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+weigthed.mean | 29.34| 19.63| 22.31|  27.25| 18.93| 21.24|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|rowWeightedMeans    | 0.1848| 0.2776| 0.3051| 0.2853| 0.3959| 0.4465|
|apply+weigthed.mean | 1.6630| 1.8595| 2.5226| 2.7428| 2.8400| 3.8857|


|expr                | min|  lq|  mean| median|    uq|   max|
|:-------------------|---:|---:|-----:|------:|-----:|-----:|
|rowWeightedMeans    |   1| 1.0| 1.000|  1.000| 1.000| 1.000|
|apply+weigthed.mean |   9| 6.7| 8.268|  9.615| 7.173| 8.702|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x100,benchmark.png)
![](figures/rowWeightedMeans,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|  mean| median|    uq|   max|
|:----------------|------:|------:|-----:|------:|-----:|-----:|
|colWeightedMeans |  55.44|  88.73| 111.3|  99.51| 146.3| 216.3|
|rowWeightedMeans | 184.78| 277.55| 305.1| 285.25| 395.9| 446.5|


|expr             |   min|    lq|  mean| median|    uq|   max|
|:----------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 3.333| 3.128| 2.742|  2.866| 2.707| 2.064|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752775 93.7    2637877 140.9  2637877 140.9
Vcells 13011843 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752769 93.7    2637877 140.9  2637877 140.9
Vcells 13021886 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|colWeightedMeans    | 0.0789| 0.0808| 0.1005| 0.0851| 0.1113| 0.1890|
|apply+weigthed.mean | 0.5124| 0.5249| 0.6579| 0.5951| 0.8465| 0.9966|


|expr                |   min|    lq|  mean| median|    uq|   max|
|:-------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans    | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+weigthed.mean | 6.493| 6.493| 6.544|  6.995| 7.609| 5.273|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|    max|
|:-------------------|------:|------:|------:|------:|------:|------:|
|rowWeightedMeans    | 0.2094| 0.3105| 0.3379| 0.3205| 0.4057| 0.5305|
|apply+weigthed.mean | 0.5155| 0.8735| 0.9009| 0.9070| 0.9533| 3.0184|


|expr                |   min|    lq|  mean| median|   uq|  max|
|:-------------------|-----:|-----:|-----:|------:|----:|----:|
|rowWeightedMeans    | 1.000| 1.000| 1.000|   1.00| 1.00| 1.00|
|apply+weigthed.mean | 2.461| 2.813| 2.666|   2.83| 2.35| 5.69|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x10,benchmark.png)
![](figures/rowWeightedMeans,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|  mean| median|    uq|   max|
|:----------------|------:|------:|-----:|------:|-----:|-----:|
|colWeightedMeans |  78.92|  80.84| 100.5|  85.08| 111.3| 189.0|
|rowWeightedMeans | 209.42| 310.47| 337.9| 320.48| 405.7| 530.5|


|expr             |   min|   lq|  mean| median|    uq|   max|
|:----------------|-----:|----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.000| 1.00| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 2.654| 3.84| 3.361|  3.767| 3.647| 2.807|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752811 93.7    2637877 140.9  2637877 140.9
Vcells 13011429 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752805 93.7    2637877 140.9  2637877 140.9
Vcells 13021472 99.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |     min|     lq|    mean|  median|      uq|     max|
|:-------------------|-------:|------:|-------:|-------:|-------:|-------:|
|colWeightedMeans    |  0.0547|  0.073|  0.1014|  0.1107|  0.1166|  0.1717|
|apply+weigthed.mean | 12.6627| 13.100| 16.7431| 16.7826| 19.2587| 25.6283|


|expr                |   min|    lq|  mean| median|    uq|   max|
|:-------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans    |   1.0|   1.0|   1.0|    1.0|   1.0|   1.0|
|apply+weigthed.mean | 231.6| 179.6| 165.1|  151.6| 165.1| 149.3|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|    lq|    mean| median|      uq|     max|
|:-------------------|------:|-----:|-------:|------:|-------:|-------:|
|rowWeightedMeans    |  0.184|  0.19|  0.2939|  0.298|  0.3159|  0.4685|
|apply+weigthed.mean | 12.645| 13.15| 16.1378| 14.621| 18.3713| 31.0615|


|expr                |   min|    lq|  mean| median|    uq|  max|
|:-------------------|-----:|-----:|-----:|------:|-----:|----:|
|rowWeightedMeans    |  1.00|  1.00|  1.00|   1.00|  1.00|  1.0|
|apply+weigthed.mean | 68.72| 69.24| 54.91|  49.07| 58.16| 66.3|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x1000,benchmark.png)
![](figures/rowWeightedMeans,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|  mean| median|    uq|   max|
|:----------------|------:|------:|-----:|------:|-----:|-----:|
|colWeightedMeans |  54.66|  72.95| 101.4|  110.7| 116.6| 171.7|
|rowWeightedMeans | 184.01| 189.98| 293.9|  298.0| 315.9| 468.5|


|expr             |   min|    lq|  mean| median|    uq|   max|
|:----------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 3.366| 2.604| 2.898|  2.692| 2.708| 2.729|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752849 93.7    2637877 140.9  2637877 140.9
Vcells 13011902 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752843  93.7    2637877 140.9  2637877 140.9
Vcells 13111945 100.1   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |     min|      lq|    mean|  median|      uq|     max|
|:-------------------|-------:|-------:|-------:|-------:|-------:|-------:|
|colWeightedMeans    |  0.3603|  0.5012|  0.5881|  0.6155|  0.6717|  0.8165|
|apply+weigthed.mean | 16.1403| 21.5003| 25.5164| 26.1266| 26.7707| 48.4899|


|expr                |   min|   lq|  mean| median|    uq|   max|
|:-------------------|-----:|----:|-----:|------:|-----:|-----:|
|colWeightedMeans    |  1.00|  1.0|  1.00|   1.00|  1.00|  1.00|
|apply+weigthed.mean | 44.79| 42.9| 43.39|  42.44| 39.85| 59.39|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|  mean| median|     uq|    max|
|:-------------------|------:|------:|-----:|------:|------:|------:|
|rowWeightedMeans    |  1.462|  1.971|  2.19|  2.362|  2.482|  2.618|
|apply+weigthed.mean | 16.491| 21.966| 26.29| 26.899| 28.321| 54.551|


|expr                |   min|    lq| mean| median|    uq|   max|
|:-------------------|-----:|-----:|----:|------:|-----:|-----:|
|rowWeightedMeans    |  1.00|  1.00|    1|   1.00|  1.00|  1.00|
|apply+weigthed.mean | 11.28| 11.14|   12|  11.39| 11.41| 20.84|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x1000,benchmark.png)
![](figures/rowWeightedMeans,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|   mean| median|     uq|    max|
|:----------------|------:|------:|------:|------:|------:|------:|
|colWeightedMeans |  360.3|  501.2|  588.1|  615.5|  671.7|  816.5|
|rowWeightedMeans | 1462.4| 1971.2| 2190.4| 2361.9| 2482.2| 2618.1|


|expr             |   min|    lq|  mean| median|    uq|   max|
|:----------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 4.059| 3.933| 3.725|  3.837| 3.695| 3.207|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752885 93.7    2637877 140.9  2637877 140.9
Vcells 13013258 99.3   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1752879  93.7    2637877 140.9  2637877 140.9
Vcells 13113301 100.1   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |    min|     lq|   mean| median|     uq|   max|
|:-------------------|------:|------:|------:|------:|------:|-----:|
|colWeightedMeans    | 0.3984| 0.5713| 0.6613| 0.6344| 0.7091|  1.15|
|apply+weigthed.mean | 4.9097| 7.6340| 8.0393| 8.1352| 8.3997| 20.96|


|expr                |   min|    lq|  mean| median|    uq|   max|
|:-------------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans    |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+weigthed.mean | 12.32| 13.36| 12.16|  12.82| 11.85| 18.23|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |   min|    lq|  mean| median|    uq|    max|
|:-------------------|-----:|-----:|-----:|------:|-----:|------:|
|rowWeightedMeans    | 1.524| 2.300| 2.339|  2.391| 2.550|  2.971|
|apply+weigthed.mean | 5.283| 8.657| 9.588|  9.158| 9.601| 28.159|


|expr                |   min|    lq|  mean| median|    uq|   max|
|:-------------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowWeightedMeans    | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+weigthed.mean | 3.465| 3.765| 4.099|  3.829| 3.764| 9.477|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x100,benchmark.png)
![](figures/rowWeightedMeans,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|   mean| median|     uq|  max|
|:----------------|------:|------:|------:|------:|------:|----:|
|colWeightedMeans |  398.4|  571.3|  661.3|  634.4|  709.1| 1150|
|rowWeightedMeans | 1524.4| 2299.7| 2339.2| 2391.3| 2550.5| 2971|


|expr             |   min|    lq|  mean| median|    uq|   max|
|:----------------|-----:|-----:|-----:|------:|-----:|-----:|
|colWeightedMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowWeightedMeans | 3.826| 4.026| 3.537|  3.769| 3.597| 2.583|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,1000x100,benchmark.png)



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
Total processing time was 32.11 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colWeightedMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:25:03 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



