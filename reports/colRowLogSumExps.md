





[matrixStats]: Benchmark report

---------------------------------------



# colLogSumExps() and rowLogSumExps() benchmarks

This report benchmark the performance of colLogSumExps() and rowLogSumExps() against alternative methods.

## Alternative methods

* apply() + matrixStats::logSumExp()
* apply() + logSumExp0()

where

```r
> logSumExp0 <- function(lx, ...) {
+     iMax <- which.max(lx)
+     log1p(sum(exp(lx[-iMax] - lx[iMax]))) + lx[iMax]
+ }
```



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
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650811 34.8    1168576 62.5  1168576  62.5
Vcells 1128043  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650079 34.8    1168576 62.5  1168576  62.5
Vcells 1126121  8.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colLogSumExps    | 0.012319| 0.016554| 0.0219741| 0.0200185| 0.0250230| 0.110867|   100|a   |
|apply+logSumExp  | 0.082766| 0.088540| 0.1131505| 0.0916200| 0.1503255| 0.261770|   100| b  |
|apply+logSumExp0 | 0.113563| 0.118182| 0.1562344| 0.1228010| 0.2111475| 0.294491|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+logSumExp  | 6.718565| 5.348556| 5.149267| 4.576766| 6.007493| 2.361117|   100| b  |
|apply+logSumExp0 | 9.218524| 7.139181| 7.109935| 6.134376| 8.438137| 2.656255|   100|  c |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowLogSumExps    | 0.011935| 0.0180940| 0.0223013| 0.0215590| 0.023098| 0.149748|   100|a   |
|apply+logSumExp  | 0.092005| 0.1337725| 0.1356625| 0.1358900| 0.137622| 0.165146|   100| b  |
|apply+logSumExp0 | 0.115488| 0.1766950| 0.1784271| 0.1803515| 0.183624| 0.348384|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+logSumExp  | 7.708839| 7.393197| 6.083167| 6.303168| 5.958178| 1.102826|   100| b  |
|apply+logSumExp0 | 9.676414| 9.765392| 8.000748| 8.365485| 7.949779| 2.326468|   100|  c |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x10,benchmark.png)
![](figures/rowLogSumExps,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|    mean|  median|     uq|     max| neval|cld |
|:-------------|------:|------:|-------:|-------:|------:|-------:|-----:|:---|
|colLogSumExps | 12.319| 16.554| 21.9741| 20.0185| 25.023| 110.867|   100|a   |
|rowLogSumExps | 11.935| 18.094| 22.3013| 21.5590| 23.098| 149.748|   100|a   |


|expr          |       min|       lq|    mean|   median|        uq|      max| neval|cld |
|:-------------|---------:|--------:|-------:|--------:|---------:|--------:|-----:|:---|
|colLogSumExps | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|   100|a   |
|rowLogSumExps | 0.9688286| 1.093029| 1.01489| 1.076954| 0.9230708| 1.350699|   100|a   |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650217 34.8    1168576 62.5  1168576  62.5
Vcells 1127379  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650211 34.8    1168576 62.5  1168576  62.5
Vcells 1137422  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:----------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colLogSumExps    | 0.496592| 0.531622| 0.6568323| 0.711588| 0.7527785| 1.017434|   100|a   |
|apply+logSumExp  | 1.100199| 1.190279| 1.7075408| 1.758085| 1.8327670| 7.377641|   100| b  |
|apply+logSumExp0 | 1.566763| 1.680325| 2.1974060| 2.179225| 2.5175995| 8.503631|   100|  c |


|expr             |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+logSumExp  | 2.215499| 2.238956| 2.59966| 2.470650| 2.434670| 7.251223|   100| b  |
|apply+logSumExp0 | 3.155031| 3.160751| 3.34546| 3.062481| 3.344409| 8.357919|   100|  c |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|rowLogSumExps    | 0.527388| 0.5668455| 0.6417267| 0.591675| 0.742000|   0.92312|   100|a   |
|apply+logSumExp  | 1.136770| 1.2464815| 2.4871262| 1.345222| 1.746730| 104.34367|   100|a   |
|apply+logSumExp0 | 1.646834| 1.7290210| 2.1167197| 1.810247| 2.297598|   8.64337|   100|a   |


|expr             |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|   100|a   |
|apply+logSumExp  | 2.155472| 2.198979| 3.875678| 2.273583| 2.354083| 113.033698|   100|a   |
|apply+logSumExp0 | 3.122623| 3.050251| 3.298475| 3.059528| 3.096493|   9.363214|   100|a   |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x100,benchmark.png)
![](figures/rowLogSumExps,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowLogSumExps | 527.388| 566.8455| 641.7267| 591.675| 742.0000|  923.120|   100|a   |
|1  |colLogSumExps | 496.592| 531.6220| 656.8323| 711.588| 752.7785| 1017.434|   100|a   |


|   |expr          |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowLogSumExps | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colLogSumExps | 0.9416066| 0.9378605| 1.023539| 1.202667| 1.014526| 1.102169|   100|a   |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650257 34.8    1168576 62.5  1168576  62.5
Vcells 1127864  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650251 34.8    1168576 62.5  1168576  62.5
Vcells 1137907  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps    | 0.487737| 0.5050600| 0.6366068| 0.695997| 0.719095| 0.741807|   100|a   |
|apply+logSumExp  | 0.731413| 0.8161035| 1.0607144| 1.135037| 1.201250| 3.565443|   100| b  |
|apply+logSumExp0 | 0.954687| 1.0528500| 1.4214969| 1.447813| 1.475529| 5.244997|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+logSumExp  | 1.499605| 1.615855| 1.666200| 1.630808| 1.670503| 4.806429|   100| b  |
|apply+logSumExp0 | 1.957381| 2.084604| 2.232928| 2.080200| 2.051925| 7.070568|   100|  c |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowLogSumExps    | 0.520843| 0.5343170| 0.6025423| 0.5435560| 0.711203| 0.798010|   100|a   |
|apply+logSumExp  | 0.739113| 0.7752975| 0.9774064| 0.8340035| 1.091922| 3.736363|   100| b  |
|apply+logSumExp0 | 0.959691| 1.0020360| 1.1492806| 1.0493850| 1.117137| 3.835296|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+logSumExp  | 1.419071| 1.451007| 1.622138| 1.534347| 1.535318| 4.682100|   100| b  |
|apply+logSumExp0 | 1.842572| 1.875359| 1.907386| 1.930592| 1.570771| 4.806075|   100|  c |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x10,benchmark.png)
![](figures/rowLogSumExps,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:-------------|-------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowLogSumExps | 520.843| 534.317| 602.5423| 543.556| 711.203| 798.010|   100|a   |
|1  |colLogSumExps | 487.737| 505.060| 636.6068| 695.997| 719.095| 741.807|   100| b  |


|   |expr          |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowLogSumExps | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colLogSumExps | 0.9364377| 0.9452441| 1.056535| 1.280451| 1.011097| 0.9295711|   100| b  |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650287 34.8    1168576 62.5  1168576  62.5
Vcells 1128549  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650281 34.8    1168576 62.5  1168576  62.5
Vcells 1138592  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|   median|         uq|       max| neval|cld |
|:----------------|--------:|--------:|---------:|--------:|----------:|---------:|-----:|:---|
|colLogSumExps    | 0.548560| 0.560686| 0.6309635| 0.585131|  0.7531635|  0.873076|   100|a   |
|apply+logSumExp  | 4.425046| 4.796911| 6.2382396| 5.654973|  7.6432590| 11.334197|   100| b  |
|apply+logSumExp0 | 7.364168| 7.817451| 9.4995725| 8.329633| 11.2416155| 15.947869|   100|  c |


|expr             |       min|        lq|      mean|    median|       uq|      max| neval|cld |
|:----------------|---------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colLogSumExps    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|   100|a   |
|apply+logSumExp  |  8.066658|  8.555431|  9.886848|  9.664457| 10.14821| 12.98191|   100| b  |
|apply+logSumExp0 | 13.424544| 13.942655| 15.055662| 14.235500| 14.92586| 18.26630|   100|  c |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|     mean|   median|        uq|       max| neval|cld |
|:----------------|--------:|---------:|--------:|--------:|---------:|---------:|-----:|:---|
|rowLogSumExps    | 0.571272| 0.5966795| 0.649853| 0.612270|  0.620354|  0.913881|   100|a   |
|apply+logSumExp  | 4.406953| 4.7539890| 5.589396| 4.866203|  6.131738| 14.885011|   100| b  |
|apply+logSumExp0 | 7.520460| 7.8853955| 9.402491| 8.307883| 10.805077| 15.100201|   100|  c |


|expr             |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowLogSumExps    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|apply+logSumExp  |  7.714282|  7.967408|  8.601016|  7.947806|  9.884257| 16.28769|   100| b  |
|apply+logSumExp0 | 13.164412| 13.215462| 14.468642| 13.568986| 17.417600| 16.52316|   100|  c |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x1000,benchmark.png)
![](figures/rowLogSumExps,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colLogSumExps | 548.560| 560.6860| 630.9635| 585.131| 753.1635| 873.076|   100|a   |
|rowLogSumExps | 571.272| 596.6795| 649.8530| 612.270| 620.3540| 913.881|   100|a   |


|expr          |      min|       lq|     mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|rowLogSumExps | 1.041403| 1.064196| 1.029938| 1.046381| 0.8236645| 1.046737|   100|a   |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650333 34.8    1168576 62.5  1168576  62.5
Vcells 1129036  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650327 34.8    1168576 62.5  1168576  62.5
Vcells 1229079  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|       lq|      mean|    median|        uq|        max| neval|cld |
|:----------------|---------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|colLogSumExps    |  4.994777|  5.00748|  5.736691|  5.075039|  6.731497|   8.252256|   100|a   |
|apply+logSumExp  | 10.865323| 11.95782| 16.271623| 13.821384| 17.230728| 159.834764|   100| b  |
|apply+logSumExp0 | 15.965192| 19.74640| 22.318501| 22.332136| 24.714615|  30.665424|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|apply+logSumExp  | 2.175337| 2.387992| 2.836413| 2.723404| 2.559717| 19.368614|   100| b  |
|apply+logSumExp0 | 3.196377| 3.943380| 3.890483| 4.400387| 3.671489|  3.716005|   100|  c |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:----------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowLogSumExps    |  5.72542|  5.749479|  6.449903|  5.800871|  7.275628|   9.272769|   100|a   |
|apply+logSumExp  | 11.29917| 12.268672| 15.409911| 15.432416| 17.459775|  28.187477|   100| b  |
|apply+logSumExp0 | 16.12880| 18.480095| 24.205779| 22.179502| 25.224101| 127.348893|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|apply+logSumExp  | 1.973509| 2.133875| 2.389170| 2.660362| 2.399762|  3.039812|   100| b  |
|apply+logSumExp0 | 2.817051| 3.214221| 3.752891| 3.823478| 3.466931| 13.733642|   100|  c |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x1000,benchmark.png)
![](figures/rowLogSumExps,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps | 4.994777| 5.007480| 5.736691| 5.075039| 6.731497| 8.252256|   100|a   |
|rowLogSumExps | 5.725420| 5.749479| 6.449903| 5.800871| 7.275628| 9.272769|   100| b  |


|expr          |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowLogSumExps | 1.146281| 1.148178| 1.124325| 1.14302| 1.080834| 1.123665|   100| b  |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650364 34.8    1168576 62.5  1168576  62.5
Vcells 1129661  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 2L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 2L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  650358 34.8    1168576 62.5  1168576  62.5
Vcells 1229704  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `apply+logSumExp` = apply(X, 
+     MARGIN = 1L, FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, MARGIN = 1L, FUN = logSumExp0, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:----------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|colLogSumExps    | 4.896999|  4.963981|  5.872526|  5.632645|  6.703202|   8.674166|   100|a   |
|apply+logSumExp  | 7.116643|  8.034950| 10.995815| 10.027472| 11.261056| 119.297583|   100| b  |
|apply+logSumExp0 | 9.330898| 10.797764| 12.680762| 12.455183| 13.564428|  18.278765|   100| b  |


|expr             |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|apply+logSumExp  | 1.453266| 1.618650| 1.872417| 1.780242| 1.679952| 13.753205|   100| b  |
|apply+logSumExp0 | 1.905432| 2.175223| 2.159337| 2.211249| 2.023574|  2.107265|   100| b  |
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowLogSumExps    |  5.613398|  5.703477|  6.770485|  5.930408|  8.016665|   9.956062|   100|a   |
|apply+logSumExp  |  7.846900|  9.416934| 11.024121| 10.888229| 12.460764|  15.183736|   100| b  |
|apply+logSumExp0 | 10.056150| 11.606167| 15.786885| 14.191324| 14.753935| 115.274816|   100|  c |


|expr             |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|apply+logSumExp  | 1.397888| 1.651086| 1.628262| 1.836000| 1.554358|  1.525075|   100| b  |
|apply+logSumExp0 | 1.791455| 2.034928| 2.331722| 2.392976| 1.840408| 11.578355|   100|  c |
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x100,benchmark.png)
![](figures/rowLogSumExps,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps | 4.896999| 4.963981| 5.872526| 5.632645| 6.703202| 8.674166|   100|a   |
|rowLogSumExps | 5.613398| 5.703477| 6.770485| 5.930408| 8.016665| 9.956062|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowLogSumExps | 1.146294| 1.148972| 1.152908| 1.052864| 1.195946| 1.147783|   100| b  |
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 35.69 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colLogSumExps')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:13:47 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



