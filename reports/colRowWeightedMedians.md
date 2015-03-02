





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
Ncells 1751089 93.6    2637877 140.9  2637877 140.9
Vcells 1894498 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751058 93.6    2637877 140.9  2637877 140.9
Vcells 1894153 14.5    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 0.154368| 0.158987| 0.2011393| 0.1630290| 0.2419445| 0.571657|   100|a   |
|1  |colWeightedMedians   | 0.170536| 0.175925| 0.2230740| 0.1795815| 0.2688915| 0.552410|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colWeightedMedians   | 1.104737| 1.106537| 1.109052| 1.101531| 1.111377| 0.9663312|   100| b  |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 0.154753| 0.1593715| 0.2004234| 0.1659160| 0.240982| 0.448473|   100|a   |
|1  |rowWeightedMedians   | 0.172075| 0.1778495| 0.2220616| 0.1868965| 0.267929| 0.409592|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |rowWeightedMedians   | 1.111933| 1.115943| 1.107963| 1.126453| 1.111822| 0.9133036|   100| b  |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x10,benchmark.png)
![](figures/rowWeightedMedians,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colWeightedMedians | 170.536| 175.9250| 223.0740| 179.5815| 268.8915| 552.410|   100|a   |
|rowWeightedMedians | 172.075| 177.8495| 222.0616| 186.8965| 267.9290| 409.592|   100|a   |


|expr               |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colWeightedMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowWeightedMedians | 1.009024| 1.010939| 0.9954615| 1.040734| 0.9964205| 0.7414638|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751330 93.6    2637877 140.9  2637877 140.9
Vcells 1895604 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751324 93.6    2637877 140.9  2637877 140.9
Vcells 1905647 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.957106| 2.122637| 2.909956| 3.033053| 3.196273| 10.76755|   100|a   |
|1  |colWeightedMedians   | 2.061429| 2.944898| 3.207675| 3.249589| 3.389520| 11.02893|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |colWeightedMedians   | 1.053305| 1.387377| 1.102311| 1.071392| 1.06046| 1.024275|   100| b  |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 2.006766| 2.193661| 2.760632| 3.037094| 3.199545|  3.789487|   100|a   |
|1  |rowWeightedMedians   | 2.137264| 2.329549| 3.153235| 3.246317| 3.415696| 11.047022|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |rowWeightedMedians   | 1.065029| 1.061946| 1.142215| 1.068889| 1.067557| 2.915176|   100| b  |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x100,benchmark.png)
![](figures/rowWeightedMedians,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowWeightedMedians | 2.137264| 2.329549| 3.153235| 3.246317| 3.415696| 11.04702|   100|a   |
|1  |colWeightedMedians | 2.061429| 2.944898| 3.207675| 3.249589| 3.389520| 11.02893|   100|a   |


|   |expr               |       min|       lq|     mean|   median|        uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|2  |rowWeightedMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|1  |colWeightedMedians | 0.9645177| 1.264149| 1.017265| 1.001008| 0.9923366| 0.9983622|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751363 93.6    2637877 140.9  2637877 140.9
Vcells 1896979 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751357 93.6    2637877 140.9  2637877 140.9
Vcells 1907022 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.054389| 1.139849| 1.356293| 1.277085| 1.570805| 1.718050|   100|a   |
|1  |colWeightedMedians   | 1.084801| 1.197977| 1.540833| 1.510560| 1.661077| 6.193139|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colWeightedMedians   | 1.028843| 1.050996| 1.136061| 1.182818| 1.057469| 3.604749|   100| b  |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.124836| 1.474760| 1.656180| 1.513062| 1.668776| 7.497362|   100|a   |
|1  |rowWeightedMedians   | 1.155633| 1.498819| 1.611718| 1.581198| 1.689563| 3.601245|   100|a   |


|   |expr                 |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |rowWeightedMedians   | 1.027379| 1.016314| 0.9731538| 1.045032| 1.012457| 0.4803349|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x10,benchmark.png)
![](figures/rowWeightedMedians,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMedians | 1.084801| 1.197977| 1.540833| 1.510560| 1.661077| 6.193139|   100|a   |
|rowWeightedMedians | 1.155633| 1.498819| 1.611718| 1.581198| 1.689563| 3.601245|   100|a   |


|expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowWeightedMedians | 1.065295| 1.251125| 1.046005| 1.046763| 1.017149| 0.5814895|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751399 93.6    2637877 140.9  2637877 140.9
Vcells 1896692 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751393 93.6    2637877 140.9  2637877 140.9
Vcells 1906735 14.6    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 11.05549| 13.93764| 17.31970| 18.18599| 19.29774|  27.9157|   100|a   |
|1  |colWeightedMedians   | 12.10295| 15.78061| 21.76669| 19.59569| 20.94688| 312.5036|   100|a   |


|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colWeightedMedians   | 1.094746| 1.132229| 1.256759| 1.077516| 1.085458| 11.19455|   100|a   |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 11.06896| 12.99739| 16.54618| 16.98012| 18.92606| 26.22845|   100|a   |
|1  |rowWeightedMedians   | 12.50484| 15.11271| 18.22833| 18.76092| 20.52863| 27.03030|   100| b  |


|   |expr                 |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |rowWeightedMedians   | 1.129721| 1.16275| 1.101664| 1.104875| 1.084675| 1.030572|   100| b  |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x1000,benchmark.png)
![](figures/rowWeightedMedians,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowWeightedMedians | 12.50484| 15.11271| 18.22833| 18.76092| 20.52863|  27.0303|   100|a   |
|1  |colWeightedMedians | 12.10295| 15.78061| 21.76669| 19.59569| 20.94688| 312.5036|   100|a   |


|   |expr               |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowWeightedMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colWeightedMedians | 0.9678611| 1.044194| 1.194114| 1.044495| 1.020374| 11.56123|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751437 93.6    2637877 140.9  2637877 140.9
Vcells 1897245 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751431 93.6    2637877 140.9  2637877 140.9
Vcells 1997288 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 19.20843| 24.93346| 28.34845| 28.83997| 30.84847| 39.36692|   100|a   |
|1  |colWeightedMedians   | 20.25011| 27.36695| 30.68081| 31.20821| 32.91510| 43.52327|   100| b  |


|   |expr                 |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |colWeightedMedians   | 1.054231| 1.097599| 1.082275| 1.082116| 1.066993| 1.10558|   100| b  |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 20.25820| 22.65665| 26.65195| 25.21660| 29.37487|  44.54801|   100|a   |
|1  |rowWeightedMedians   | 21.42268| 25.24085| 31.48700| 28.59726| 32.07397| 303.53226|   100|a   |


|   |expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |rowWeightedMedians   | 1.057482| 1.114059| 1.181414| 1.134065| 1.091885| 6.813598|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x1000,benchmark.png)
![](figures/rowWeightedMedians,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowWeightedMedians | 21.42268| 25.24085| 31.48700| 28.59726| 32.07397| 303.53226|   100|a   |
|1  |colWeightedMedians | 20.25011| 27.36695| 30.68081| 31.20821| 32.91510|  43.52327|   100|a   |


|   |expr               |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |rowWeightedMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colWeightedMedians | 0.945265| 1.084232| 0.9743961| 1.091301| 1.026225| 0.1433893|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751473 93.6    2637877 140.9  2637877 140.9
Vcells 1898695 14.5    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751467 93.6    2637877 140.9  2637877 140.9
Vcells 1998738 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                 |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMedians   | 10.37913| 11.94416| 14.35188| 14.10163| 15.48669| 22.41817|   100|a   |
|apply+weigthedMedian | 10.19589| 13.28745| 14.61118| 14.37437| 15.37352| 22.73345|   100|a   |


|expr                 |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMedians   | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+weigthedMedian | 0.9823455| 1.112465| 1.018067| 1.019341| 0.992692| 1.014064|   100|a   |
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 10.88188| 13.57559| 18.35284| 15.09115| 16.75319| 314.65358|   100|a   |
|1  |rowWeightedMedians   | 10.99582| 13.86315| 15.67278| 15.65299| 17.14103|  21.19941|   100|a   |


|   |expr                 |      min|       lq|      mean|  median|      uq|       max| neval|cld |
|:--|:--------------------|--------:|--------:|---------:|-------:|-------:|---------:|-----:|:---|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000000| 1.00000| 1.00000| 1.0000000|   100|a   |
|1  |rowWeightedMedians   | 1.010471| 1.021182| 0.8539707| 1.03723| 1.02315| 0.0673738|   100|a   |
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x100,benchmark.png)
![](figures/rowWeightedMedians,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMedians | 10.37913| 11.94416| 14.35188| 14.10163| 15.48669| 22.41817|   100|a   |
|rowWeightedMedians | 10.99582| 13.86315| 15.67278| 15.65299| 17.14103| 21.19941|   100| b  |


|expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowWeightedMedians | 1.059417| 1.160664| 1.092037| 1.110013| 1.106823| 0.945635|   100| b  |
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
Total processing time was 47 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:36:09 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



