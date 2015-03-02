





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
Ncells 1749572 93.5    2637877 140.9  2637877 140.9
Vcells 1891646 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749907 93.5    2637877 140.9  2637877 140.9
Vcells 1892355 14.5    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans    | 0.016554| 0.026947| 0.0373376| 0.032337| 0.036764| 0.448087|   100|a   |
|apply+weigthed.mean | 0.165916| 0.253493| 0.2821606| 0.258305| 0.315856| 0.751815|   100| b  |


|expr                |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans    |  1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+weigthed.mean | 10.02271| 9.407095| 7.55701| 7.987909| 8.591448| 1.677833|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowWeightedMeans    | 0.045425| 0.050045| 0.0663939| 0.0565895| 0.065443| 0.556259|   100|a   |
|apply+weigthed.mean | 0.165532| 0.172075| 0.1931246| 0.1761175| 0.182084| 0.376871|   100| b  |


|expr                |      min|       lq|     mean|   median|      uq|       max| neval|cld |
|:-------------------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|apply+weigthed.mean | 3.644073| 3.438405| 2.908769| 3.112194| 2.78233| 0.6775099|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x10,benchmark.png)
![](figures/rowWeightedMeans,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:----------------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colWeightedMeans | 16.554| 26.947| 37.33760| 32.3370| 36.764| 448.087|   100|a   |
|rowWeightedMeans | 45.425| 50.045| 66.39391| 56.5895| 65.443| 556.259|   100| b  |


|expr             |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowWeightedMeans | 2.74405| 1.857164| 1.778205| 1.749992| 1.780084| 1.241408|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750438 93.5    2637877 140.9  2637877 140.9
Vcells 1894287 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750432 93.5    2637877 140.9  2637877 140.9
Vcells 1904330 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:-------------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|colWeightedMeans    | 0.056204| 0.0906575| 0.1135815| 0.097779| 0.141664|  0.205951|   100|a   |
|apply+weigthed.mean | 1.730754| 1.8098620| 2.8191912| 2.731634| 2.853857| 16.034098|   100| b  |


|expr                |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+weigthed.mean | 30.79414| 19.96373| 24.82087| 27.93681| 20.14525| 77.85395|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:-------------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|rowWeightedMeans    | 0.184779| 0.2700465| 0.3087417| 0.2929505| 0.398621|  0.567808|   100|a   |
|apply+weigthed.mean | 1.768094| 2.2452440| 2.8595344| 2.7216245| 2.840190| 10.519250|   100| b  |


|expr                |      min|       lq|   mean|  median|      uq|      max| neval|cld |
|:-------------------|--------:|--------:|------:|-------:|-------:|--------:|-----:|:---|
|rowWeightedMeans    | 1.000000| 1.000000| 1.0000| 1.00000| 1.00000|  1.00000|   100|a   |
|apply+weigthed.mean | 9.568696| 8.314287| 9.2619| 9.29039| 7.12504| 18.52607|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x100,benchmark.png)
![](figures/rowWeightedMeans,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |     min|       lq|     mean|   median|      uq|     max| neval|cld |
|:----------------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colWeightedMeans |  56.204|  90.6575| 113.5815|  97.7790| 141.664| 205.951|   100|a   |
|rowWeightedMeans | 184.779| 270.0465| 308.7417| 292.9505| 398.621| 567.808|   100| b  |


|expr             |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowWeightedMeans | 3.287649| 2.978755| 2.71824| 2.996047| 2.813848| 2.757005|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750471 93.5    2637877 140.9  2637877 140.9
Vcells 1895671 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750465 93.5    2637877 140.9  2637877 140.9
Vcells 1905714 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|        lq|      mean|    median|        uq|     max| neval|cld |
|:-------------------|--------:|---------:|---------:|---------:|---------:|-------:|-----:|:---|
|colWeightedMeans    | 0.078916| 0.1077880| 0.1705124| 0.1183745| 0.1360825| 4.96629|   100|a   |
|apply+weigthed.mean | 0.588210| 0.8545985| 0.9914264| 0.8750010| 0.9285090| 6.89337|   100| b  |


|expr                |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+weigthed.mean | 7.453622| 7.928513| 5.814393| 7.391803| 6.823133| 1.388032|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowWeightedMeans    | 0.209416| 0.3058465| 0.3365391| 0.3223995| 0.4038175| 0.579741|   100|a   |
|apply+weigthed.mean | 0.569733| 0.9554565| 1.1978810| 0.9904870| 1.0430330| 5.697703|   100| b  |


|expr                |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowWeightedMeans    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+weigthed.mean | 2.72058| 3.123974| 3.559411| 3.072235| 2.582932| 9.828015|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x10,benchmark.png)
![](figures/rowWeightedMeans,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans |  78.916| 107.7880| 170.5124| 118.3745| 136.0825| 4966.290|   100|a   |
|rowWeightedMeans | 209.416| 305.8465| 336.5391| 322.3995| 403.8175|  579.741|   100| b  |


|expr             |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowWeightedMeans | 2.653657| 2.837482| 1.973692| 2.723555| 2.967446| 0.1167352|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750507 93.5    2637877 140.9  2637877 140.9
Vcells 1895020 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750501 93.5    2637877 140.9  2637877 140.9
Vcells 1905063 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |       min|        lq|       mean|    median|         uq|       max| neval|cld |
|:-------------------|---------:|---------:|----------:|---------:|----------:|---------:|-----:|:---|
|colWeightedMeans    |  0.055049|  0.081996|  0.1057324|  0.107403|  0.1410865|  0.204796|   100|a   |
|apply+weigthed.mean | 12.683076| 15.113867| 18.9908522| 19.511579| 20.8465995| 46.177525|   100| b  |


|expr                |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colWeightedMeans    |   1.0000|   1.0000|   1.0000|   1.000|   1.0000|   1.0000|   100|a   |
|apply+weigthed.mean | 230.3961| 184.3244| 179.6124| 181.667| 147.7576| 225.4806|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |       min|         lq|       mean|     median|         uq|       max| neval|cld |
|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|rowWeightedMeans    |  0.185164|  0.2941055|  0.3403502|  0.3021895|  0.4132495|  0.458481|   100|a   |
|apply+weigthed.mean | 12.950234| 16.7069980| 19.0299558| 19.5294795| 20.5867555| 33.502534|   100| b  |


|expr                |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:-------------------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|rowWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.0000|   100|a   |
|apply+weigthed.mean | 69.93926| 56.80614| 55.91287| 64.6266| 49.81677| 73.0729|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x1000,benchmark.png)
![](figures/rowWeightedMeans,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:----------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colWeightedMeans |  55.049|  81.9960| 105.7324| 107.4030| 141.0865| 204.796|   100|a   |
|rowWeightedMeans | 185.164| 294.1055| 340.3502| 302.1895| 413.2495| 458.481|   100| b  |


|expr             |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowWeightedMeans | 3.363621| 3.586827| 3.218977| 2.813604| 2.929051| 2.23872|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750545 93.5    2637877 140.9  2637877 140.9
Vcells 1896038 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750539 93.5    2637877 140.9  2637877 140.9
Vcells 1996081 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |       min|         lq|       mean|     median|         uq|       max| neval|cld |
|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|colWeightedMeans    |  0.361088|  0.5033285|  0.8352508|  0.5466355|  0.5926375|   7.93467|   100|a   |
|apply+weigthed.mean | 16.726630| 19.9321410| 27.5224611| 24.2578670| 27.5422935| 324.20351|   100| b  |


|expr                |      min|       lq|     mean|   median|      uq|     max| neval|cld |
|:-------------------|--------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.0000|   100|a   |
|apply+weigthed.mean | 46.32286| 39.60066| 32.95113| 44.37668| 46.4741| 40.8591|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:-------------------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|rowWeightedMeans    |  1.483613|  1.534042|  2.282712|  1.58601|  2.308569|  10.10004|   100|a   |
|apply+weigthed.mean | 17.190885| 19.633416| 27.059331| 24.08040| 27.305355| 294.47622|   100| b  |


|expr                |      min|       lq|     mean| median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|rowWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.000|  1.00000|  1.00000|   100|a   |
|apply+weigthed.mean | 11.58718| 12.79849| 11.85403| 15.183| 11.82783| 29.15596|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x1000,benchmark.png)
![](figures/rowWeightedMeans,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colWeightedMeans |  361.088|  503.3285|  835.2509|  546.6355|  592.6375|  7934.67|   100|a   |
|rowWeightedMeans | 1483.613| 1534.0420| 2282.7119| 1586.0105| 2308.5690| 10100.03|   100| b  |


|expr             |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMeans | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowWeightedMeans | 4.10873| 3.047795| 2.732966| 2.901404| 3.895415| 1.272899|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750581 93.5    2637877 140.9  2637877 140.9
Vcells 1897503 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750575 93.5    2637877 140.9  2637877 140.9
Vcells 1997546 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|       lq|       mean|   median|         uq|        max| neval|cld |
|:-------------------|--------:|--------:|----------:|--------:|----------:|----------:|-----:|:---|
|colWeightedMeans    | 0.391499| 0.557799|  0.9048812| 0.655000|  0.7416145|   5.904038|   100|a   |
|apply+weigthed.mean | 4.985538| 8.338679| 12.5739294| 8.777719| 12.0846645| 309.507899|   100| b  |


|expr                |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|   100|a   |
|apply+weigthed.mean | 12.73448| 14.94925| 13.89567| 13.4011| 16.29508| 52.42309|   100| b  |
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:-------------------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|rowWeightedMeans    | 1.515179| 1.720552|  2.631157| 2.475061|  2.524144|  7.712166|   100|a   |
|apply+weigthed.mean | 5.375111| 8.725172| 10.321765| 9.774557| 12.406486| 22.297298|   100| b  |


|expr                |      min|       lq|   mean|   median|       uq|      max| neval|cld |
|:-------------------|--------:|--------:|------:|--------:|--------:|--------:|-----:|:---|
|rowWeightedMeans    | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+weigthed.mean | 3.547509| 5.071146| 3.9229| 3.949218| 4.915127| 2.891185|   100| b  |
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x100,benchmark.png)
![](figures/rowWeightedMeans,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:----------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colWeightedMeans |  391.499|  557.799|  904.8812|  655.000|  741.6145| 5904.038|   100|a   |
|rowWeightedMeans | 1515.179| 1720.553| 2631.1566| 2475.061| 2524.1435| 7712.166|   100| b  |


|expr             |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowWeightedMeans | 3.870199| 3.084538| 2.907737| 3.77872| 3.403579| 1.306253|   100| b  |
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
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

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
Total processing time was 33.03 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:35:16 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



