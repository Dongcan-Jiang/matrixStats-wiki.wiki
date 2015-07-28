





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks

This report benchmark the performance of colMins() and rowMins() against alternative methods.

## Alternative methods

* apply() + min()
* lapply() + pmin()
* lapply() + pmin.int()

See also [StackOverflow:colMins?].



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
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623384 33.3    1168576 62.5  1168576  62.5
Vcells 957452  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622123 33.3    1168576 62.5  1168576  62.5
Vcells 954369  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.003024| 0.0041695| 0.0053560| 0.0049305| 0.0054815| 0.066133|
|4  |lapply+pmin.int | 0.016976| 0.0184895| 0.0195657| 0.0191170| 0.0200125| 0.051247|
|3  |lapply+pmin     | 0.026545| 0.0284275| 0.0298714| 0.0295615| 0.0305505| 0.060969|
|2  |apply+min       | 0.028627| 0.0307405| 0.0320543| 0.0319865| 0.0328380| 0.061924|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int | 5.613757| 4.434465| 3.653043| 3.877294| 3.650917| 0.7749081|
|3  |lapply+pmin     | 8.778109| 6.817964| 5.577194| 5.995639| 5.573383| 0.9219149|
|2  |apply+min       | 9.466601| 7.372707| 5.984741| 6.487476| 5.990696| 0.9363555|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.003046| 0.0036160| 0.0055724| 0.0046635| 0.005606| 0.087650|
|4  |lapply+pmin.int | 0.017178| 0.0183800| 0.0194458| 0.0191735| 0.020131| 0.033352|
|3  |lapply+pmin     | 0.027226| 0.0288505| 0.0299890| 0.0296730| 0.030681| 0.040141|
|2  |apply+min       | 0.028998| 0.0305305| 0.0322059| 0.0318205| 0.033078| 0.062528|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int | 5.639527| 5.082965| 3.489681| 4.111397| 3.590974| 0.3805134|
|3  |lapply+pmin     | 8.938280| 7.978567| 5.381717| 6.362818| 5.472886| 0.4579692|
|2  |apply+min       | 9.520026| 8.443169| 5.779565| 6.823309| 5.900464| 0.7133828|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMins | 3.046| 3.6160| 5.57238| 4.6635| 5.6060| 87.650|
|1  |colMins | 3.024| 4.1695| 5.35600| 4.9305| 5.4815| 66.133|


|   |expr    |       min|      lq|      mean|   median|        uq|       max|
|:--|:-------|---------:|-------:|---------:|--------:|---------:|---------:|
|2  |rowMins | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins | 0.9927774| 1.15307| 0.9611692| 1.057253| 0.9777917| 0.7545123|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622229 33.3    1168576 62.5  1168576  62.5
Vcells 955709  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622223 33.3    1168576 62.5  1168576  62.5
Vcells 960816  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.018557| 0.020170| 0.0216684| 0.0215465| 0.0225755| 0.036622|
|2  |apply+min       | 0.235996| 0.241697| 0.2510920| 0.2497935| 0.2574795| 0.324408|
|4  |lapply+pmin.int | 0.275400| 0.284213| 0.3259664| 0.2948905| 0.2974555| 3.683076|
|3  |lapply+pmin     | 0.341063| 0.347161| 0.3577613| 0.3550015| 0.3655685| 0.399256|


|   |expr            |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.000000|
|2  |apply+min       | 12.71736| 11.98299| 11.58795| 11.59323| 11.40526|   8.858282|
|4  |lapply+pmin.int | 14.84076| 14.09088| 15.04343| 13.68624| 13.17603| 100.570040|
|3  |lapply+pmin     | 18.37921| 17.21175| 16.51077| 16.47606| 16.19315|  10.902081|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.029565| 0.0310630| 0.0334046| 0.0332145| 0.0341565| 0.050917|
|2  |apply+min       | 0.255706| 0.2603800| 0.2996302| 0.2633225| 0.2668140| 3.743454|
|4  |lapply+pmin.int | 0.312416| 0.3332860| 0.3375026| 0.3361295| 0.3411370| 0.379411|
|3  |lapply+pmin     | 0.397304| 0.4043735| 0.4111591| 0.4080070| 0.4152715| 0.464612|


|   |expr            |       min|       lq|     mean|    median|        uq|       max|
|:--|:---------------|---------:|--------:|--------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  8.648943|  8.38232|  8.96973|  7.927938|  7.811515| 73.520710|
|4  |lapply+pmin.int | 10.567089| 10.72936| 10.10348| 10.119963|  9.987469|  7.451558|
|3  |lapply+pmin     | 13.438322| 13.01785| 12.30846| 12.284002| 12.157906|  9.124890|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins | 18.557| 20.170| 21.66836| 21.5465| 22.5755| 36.622|
|2  |rowMins | 29.565| 31.063| 33.40459| 33.2145| 34.1565| 50.917|


|   |expr    |      min|       lq|    mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|-------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000000|
|2  |rowMins | 1.593199| 1.540059| 1.54163| 1.541527| 1.51299| 1.390339|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622266 33.3    1168576 62.5  1168576  62.5
Vcells 956195  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622260 33.3    1168576 62.5  1168576  62.5
Vcells 961302  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMins         | 0.014392| 0.0167875| 0.0220014| 0.0195645| 0.027449|  0.034641|
|2  |apply+min       | 0.124459| 0.1320880| 0.1485912| 0.1411105| 0.158946|  0.514720|
|4  |lapply+pmin.int | 1.209843| 1.2610060| 1.3660909| 1.3142105| 1.360029|  2.696209|
|3  |lapply+pmin     | 1.776347| 1.8367585| 2.4770868| 1.9152845| 2.014372| 51.317222|


|   |expr            |       min|         lq|       mean|    median|        uq|        max|
|:--|:---------------|---------:|----------:|----------:|---------:|---------:|----------:|
|1  |colMins         |   1.00000|   1.000000|   1.000000|  1.000000|  1.000000|    1.00000|
|2  |apply+min       |   8.64779|   7.868235|   6.753721|  7.212579|  5.790593|   14.85869|
|4  |lapply+pmin.int |  84.06358|  75.115771|  62.091147| 67.173222| 49.547470|   77.83289|
|3  |lapply+pmin     | 123.42600| 109.412271| 112.587793| 97.895908| 73.385970| 1481.40129|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.037522| 0.0398745| 0.0447507| 0.0425215| 0.0491130| 0.057870|
|2  |apply+min       | 0.124254| 0.1296145| 0.1415156| 0.1348505| 0.1560225| 0.180073|
|4  |lapply+pmin.int | 1.218909| 1.2488260| 1.3011237| 1.2765180| 1.3220360| 2.703598|
|3  |lapply+pmin     | 1.779146| 1.8298025| 2.0016286| 1.8819410| 1.9705970| 3.308834|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  3.311497|  3.250561|  3.162314|  3.171349|  3.176807|  3.111681|
|4  |lapply+pmin.int | 32.485182| 31.318913| 29.074969| 30.020531| 26.918250| 46.718472|
|3  |lapply+pmin     | 47.416076| 45.889039| 44.728482| 44.258575| 40.123735| 57.177017|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins | 14.392| 16.7875| 22.00138| 19.5645| 27.449| 34.641|
|2  |rowMins | 37.522| 39.8745| 44.75065| 42.5215| 49.113| 57.870|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 2.607143| 2.375249| 2.033993| 2.173401| 1.789246| 1.670564|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622305 33.3    1168576 62.5  1168576  62.5
Vcells 956948  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622299 33.3    1168576 62.5  1168576  62.5
Vcells 962055  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.030203| 0.0318245| 0.0336506| 0.0333250| 0.0341265| 0.055001|
|4  |lapply+pmin.int | 0.175323| 0.1778370| 0.1798733| 0.1793645| 0.1811300| 0.191989|
|3  |lapply+pmin     | 0.187725| 0.1902320| 0.1925818| 0.1917410| 0.1939650| 0.207779|
|2  |apply+min       | 1.117624| 1.1418975| 1.2139961| 1.1646830| 1.2253145| 2.652781|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  5.804821|  5.588053|  5.345329|  5.382281|  5.307606|  3.490646|
|3  |lapply+pmin     |  6.215442|  5.977533|  5.722991|  5.753668|  5.683706|  3.777731|
|2  |apply+min       | 37.003741| 35.881082| 36.076560| 34.949227| 35.905074| 48.231505|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.043610| 0.0463120| 0.0491721| 0.0474275| 0.050224| 0.065265|
|4  |lapply+pmin.int | 0.203707| 0.2061485| 0.2142973| 0.2080075| 0.215260| 0.281180|
|3  |lapply+pmin     | 0.215583| 0.2180990| 0.2237328| 0.2209345| 0.226442| 0.284408|
|2  |apply+min       | 1.113970| 1.1439925| 1.2370067| 1.1818400| 1.259429| 2.691103|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  4.671107|  4.451298|  4.358111|  4.385799|  4.285999|  4.308282|
|3  |lapply+pmin     |  4.943430|  4.709341|  4.549997|  4.658363|  4.508641|  4.357742|
|2  |apply+min       | 25.543912| 24.701859| 25.156694| 24.918876| 25.076238| 41.233479|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins | 30.203| 31.8245| 33.65055| 33.3250| 34.1265| 55.001|
|2  |rowMins | 43.610| 46.3120| 49.17207| 47.4275| 50.2240| 65.265|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.443896| 1.455231| 1.461256| 1.423181| 1.471701| 1.186615|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622338 33.3    1168576 62.5  1168576  62.5
Vcells 957423  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622332 33.3    1168576 62.5  1168576  62.5
Vcells 1007530  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.152718| 0.1551175| 0.1617273| 0.1593515| 0.1686585| 0.204515|
|4  |lapply+pmin.int | 1.608127| 1.6232755| 1.8011938| 1.6322910| 1.6540350| 5.652479|
|3  |lapply+pmin     | 1.674061| 1.6881620| 1.8558775| 1.6981375| 1.7139720| 4.144962|
|2  |apply+min       | 2.093672| 2.1287595| 2.3430366| 2.1484520| 2.1875445| 4.611546|


|   |expr            |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|  1.00000|
|4  |lapply+pmin.int | 10.53004| 10.46481| 11.13723| 10.24334|  9.807006| 27.63846|
|3  |lapply+pmin     | 10.96178| 10.88312| 11.47535| 10.65655| 10.162381| 20.26728|
|2  |apply+min       | 13.70940| 13.72353| 14.48758| 13.48247| 12.970259| 22.54869|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMins         | 0.230007| 0.234798| 0.2445378| 0.240521| 0.2519915| 0.275690|
|4  |lapply+pmin.int | 1.863182| 1.876600| 2.0368085| 1.891031| 2.0086675| 4.270978|
|3  |lapply+pmin     | 1.929003| 1.945836| 2.1423366| 1.960128| 2.0803210| 4.805287|
|2  |apply+min       | 2.134439| 2.157805| 2.5003578| 2.189257| 2.3236305| 4.795634|


|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.00000|
|4  |lapply+pmin.int | 8.100545| 7.992402|  8.329218| 7.862228| 7.971172| 15.49196|
|3  |lapply+pmin     | 8.386714| 8.287275|  8.760759| 8.149507| 8.255520| 17.43004|
|2  |apply+min       | 9.279887| 9.190046| 10.224832| 9.102145| 9.221067| 17.39502|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 152.718| 155.1175| 161.7273| 159.3515| 168.6585| 204.515|
|2  |rowMins | 230.007| 234.7980| 244.5378| 240.5210| 251.9915| 275.690|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.50609| 1.513678| 1.512038| 1.509374| 1.494093| 1.348019|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622373 33.3    1168576 62.5  1168576  62.5
Vcells 958101  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622367 33.3    1168576 62.5  1168576  62.5
Vcells 1008208  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colMins         | 0.120285| 0.123059| 0.1324639| 0.131673| 0.1384295| 0.162369|
|2  |apply+min       | 1.058910| 1.096933| 1.3114614| 1.117862| 1.1733900| 4.095410|
|4  |lapply+pmin.int | 2.748812| 2.809045| 3.1054724| 2.854357| 2.9989625| 6.687940|
|3  |lapply+pmin     | 3.348481| 3.438956| 3.7898983| 3.509554| 3.6491910| 8.816791|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  8.803342|  8.913879|  9.900517|  8.489687|  8.476445| 25.22286|
|4  |lapply+pmin.int | 22.852492| 22.826819| 23.443908| 21.677614| 21.664186| 41.18976|
|3  |lapply+pmin     | 27.837893| 27.945587| 28.610792| 26.653558| 26.361368| 54.30095|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowMins         | 0.196759| 0.200880| 0.2133626| 0.213836| 0.2174935|  0.289907|
|2  |apply+min       | 1.072019| 1.107664| 1.3858611| 1.124411| 1.2023020|  4.222430|
|4  |lapply+pmin.int | 2.891039| 2.937830| 3.6367081| 2.980296| 3.1608270| 51.542437|
|3  |lapply+pmin     | 3.495775| 3.560427| 3.9132786| 3.643020| 3.8421555|  6.735415|


|   |expr            |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   1.00000|
|2  |apply+min       |  5.448386|  5.514058|  6.495331|  5.258287|  5.52799|  14.56477|
|4  |lapply+pmin.int | 14.693300| 14.624801| 17.044727| 13.937298| 14.53297| 177.78956|
|3  |lapply+pmin     | 17.766786| 17.724149| 18.340973| 17.036514| 17.66561|  23.23302|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colMins | 120.285| 123.059| 132.4639| 131.673| 138.4295| 162.369|
|2  |rowMins | 196.759| 200.880| 213.3627| 213.836| 217.4935| 289.907|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMins | 1.635773| 1.632388| 1.610723| 1.623993| 1.57115| 1.785483|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622417 33.3    1168576 62.5  1168576  62.5
Vcells 1073920  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622402 33.3    1168576 62.5  1168576  62.5
Vcells 1074112  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.003055| 0.0042270| 0.0050771| 0.0051315| 0.0056710| 0.019968|
|4  |lapply+pmin.int | 0.017614| 0.0188100| 0.0196580| 0.0195935| 0.0204990| 0.022453|
|3  |lapply+pmin     | 0.027208| 0.0291825| 0.0304634| 0.0299760| 0.0310340| 0.051108|
|2  |apply+min       | 0.029094| 0.0313570| 0.0326647| 0.0325365| 0.0334425| 0.064661|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int | 5.765630| 4.449965| 3.871909| 3.818279| 3.614706| 1.124449|
|3  |lapply+pmin     | 8.906056| 6.903833| 6.000191| 5.841567| 5.472404| 2.559495|
|2  |apply+min       | 9.523404| 7.418264| 6.433759| 6.340544| 5.897108| 3.238231|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.003110| 0.0036370| 0.0049381| 0.0049885| 0.0057190| 0.022687|
|4  |lapply+pmin.int | 0.017429| 0.0188510| 0.0198847| 0.0196070| 0.0207610| 0.034931|
|3  |lapply+pmin     | 0.027784| 0.0295235| 0.0306064| 0.0302655| 0.0314175| 0.037926|
|2  |apply+min       | 0.029031| 0.0316120| 0.0329946| 0.0325590| 0.0334595| 0.064277|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int | 5.604180| 5.183118| 4.026792| 3.930440| 3.630180| 1.539692|
|3  |lapply+pmin     | 8.933762| 8.117542| 6.197989| 6.067054| 5.493530| 1.671706|
|2  |apply+min       | 9.334727| 8.691779| 6.681633| 6.526812| 5.850586| 2.833208|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowMins | 3.110| 3.637| 4.93811| 4.9885| 5.719| 22.687|
|1  |colMins | 3.055| 4.227| 5.07708| 5.1315| 5.671| 19.968|


|   |expr    |       min|       lq|     mean|   median|        uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins | 0.9823151| 1.162222| 1.028142| 1.028666| 0.9916069| 0.8801516|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622445 33.3    1168576 62.5  1168576  62.5
Vcells 1074851  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622439 33.3    1168576 62.5  1168576  62.5
Vcells 1084958  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.042640| 0.0437100| 0.0457222| 0.0455030| 0.0461205| 0.059143|
|2  |apply+min       | 0.263709| 0.2690320| 0.3324531| 0.2721270| 0.2774045| 3.188848|
|4  |lapply+pmin.int | 0.307771| 0.3145735| 0.3201444| 0.3191315| 0.3236375| 0.351650|
|3  |lapply+pmin     | 0.371301| 0.3787460| 0.4140185| 0.3834270| 0.3891445| 3.295548|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |apply+min       | 6.184545| 6.154930| 7.271148| 5.980419| 6.014776| 53.917590|
|4  |lapply+pmin.int | 7.217894| 7.196831| 7.001943| 7.013417| 7.017216|  5.945759|
|3  |lapply+pmin     | 8.707810| 8.664974| 9.055082| 8.426411| 8.437560| 55.721691|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.059049| 0.0613560| 0.0640560| 0.0625325| 0.0653210| 0.082485|
|2  |apply+min       | 0.265170| 0.2703570| 0.3171216| 0.2771575| 0.2885955| 3.642134|
|4  |lapply+pmin.int | 0.336984| 0.3422985| 0.3810443| 0.3489670| 0.3578435| 3.188804|
|3  |lapply+pmin     | 0.401403| 0.4077400| 0.4524207| 0.4152740| 0.4311760| 3.430690|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+min       | 4.490677| 4.406366| 4.950697| 4.432215| 4.418112| 44.15511|
|4  |lapply+pmin.int | 5.706854| 5.578892| 5.948616| 5.580570| 5.478231| 38.65920|
|3  |lapply+pmin     | 6.797795| 6.645479| 7.062899| 6.640931| 6.600879| 41.59168|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins | 42.640| 43.710| 45.72223| 45.5030| 46.1205| 59.143|
|2  |rowMins | 59.049| 61.356| 64.05595| 62.5325| 65.3210| 82.485|


|   |expr    |      min|       lq|    mean|  median|       uq|     max|
|:--|:-------|--------:|--------:|-------:|-------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.00000|
|2  |rowMins | 1.384826| 1.403706| 1.40098| 1.37425| 1.416312| 1.39467|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622482 33.3    1168576 62.5  1168576  62.5
Vcells 1075879  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622476 33.3    1168576 62.5  1168576  62.5
Vcells 1085986  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.039512| 0.042317| 0.0476585| 0.0456460| 0.0531310| 0.063900|
|2  |apply+min       | 0.160410| 0.165923| 0.1814095| 0.1770145| 0.1935365| 0.223667|
|4  |lapply+pmin.int | 1.291702| 1.333071| 1.4476395| 1.3984120| 1.4447300| 2.820704|
|3  |lapply+pmin     | 1.827629| 1.903330| 2.0700952| 2.0028925| 2.0801970| 3.462265|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  4.059779|  3.920954|  3.806449|  3.877985|  3.642629|  3.500266|
|4  |lapply+pmin.int | 32.691385| 31.502009| 30.375289| 30.636025| 27.191847| 44.142473|
|3  |lapply+pmin     | 46.255036| 44.977905| 43.436049| 43.878817| 39.152228| 54.182551|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.061252| 0.063866| 0.0699935| 0.0683960| 0.075996| 0.087038|
|2  |apply+min       | 0.161364| 0.167189| 0.1832727| 0.1765115| 0.192233| 0.451004|
|4  |lapply+pmin.int | 1.277699| 1.319475| 1.3943092| 1.3593495| 1.404613| 2.800185|
|3  |lapply+pmin     | 1.851372| 1.883539| 2.1188528| 1.9675930| 2.077542| 8.431899|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  2.634428|  2.617809|  2.618425|  2.580728|  2.529515|  5.181691|
|4  |lapply+pmin.int | 20.859711| 20.660046| 19.920553| 19.874693| 18.482723| 32.171982|
|3  |lapply+pmin     | 30.225495| 29.492038| 30.272136| 28.767662| 27.337511| 96.876066|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|     uq|    max|
|:--|:-------|------:|------:|--------:|------:|------:|------:|
|1  |colMins | 39.512| 42.317| 47.65846| 45.646| 53.131| 63.900|
|2  |rowMins | 61.252| 63.866| 69.99350| 68.396| 75.996| 87.038|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.550213| 1.509228| 1.468648| 1.498401| 1.430351| 1.362097|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622521 33.3    1168576 62.5  1168576  62.5
Vcells 1075906  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622515 33.3    1168576 62.5  1168576  62.5
Vcells 1086013  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.057282| 0.0594850| 0.0616404| 0.0614290| 0.0627905| 0.075046|
|4  |lapply+pmin.int | 0.212499| 0.2161845| 0.2191557| 0.2182065| 0.2198515| 0.250758|
|3  |lapply+pmin     | 0.225279| 0.2280555| 0.2717318| 0.2298630| 0.2325685| 1.622122|
|2  |apply+min       | 1.168565| 1.2023285| 1.2436940| 1.2162485| 1.2451590| 2.610792|


|   |expr            |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|4  |lapply+pmin.int |  3.709699|  3.634269|  3.555389|  3.552174|  3.50135|  3.341391|
|3  |lapply+pmin     |  3.932806|  3.833832|  4.408339|  3.741930|  3.70388| 21.615036|
|2  |apply+min       | 20.400213| 20.212297| 20.176598| 19.799256| 19.83037| 34.789223|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.069914| 0.0742710| 0.0777731| 0.0777755| 0.079613| 0.111400|
|4  |lapply+pmin.int | 0.246924| 0.2511375| 0.2650591| 0.2686460| 0.271090| 0.332460|
|3  |lapply+pmin     | 0.256436| 0.2627040| 0.2775470| 0.2817805| 0.284955| 0.345864|
|2  |apply+min       | 1.164019| 1.2254270| 1.3383169| 1.2940460| 1.324437| 2.764334|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  3.531825|  3.381367|  3.408108|  3.454121|  3.405097|  2.984381|
|3  |lapply+pmin     |  3.667878|  3.537101|  3.568677|  3.622998|  3.579252|  3.104704|
|2  |apply+min       | 16.649298| 16.499401| 17.207966| 16.638222| 16.635939| 24.814488|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|     max|
|:--|:-------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colMins | 57.282| 59.485| 61.64042| 61.4290| 62.7905|  75.046|
|2  |rowMins | 69.914| 74.271| 77.77310| 77.7755| 79.6130| 111.400|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.220523| 1.248567| 1.261722| 1.266104| 1.267915| 1.484423|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622554 33.3    1168576 62.5  1168576  62.5
Vcells 1077134  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622548 33.3    1168576 62.5  1168576  62.5
Vcells 1177241  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMins         | 0.400415| 0.4063035| 0.4156872| 0.4126555| 0.417681|  0.467841|
|4  |lapply+pmin.int | 2.027815| 2.0424145| 2.3708883| 2.0810285| 2.194853|  4.451678|
|3  |lapply+pmin     | 2.089903| 2.1182785| 3.0035682| 2.1456295| 2.262060| 51.711443|
|2  |apply+min       | 2.543708| 2.5875810| 2.9474140| 2.6365950| 2.747612|  5.279050|


|   |expr            |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|4  |lapply+pmin.int | 5.064283| 5.026820| 5.703539| 5.043017| 5.254856|   9.515365|
|3  |lapply+pmin     | 5.219342| 5.213537| 7.225549| 5.199566| 5.415760| 110.532089|
|2  |apply+min       | 6.352679| 6.368591| 7.090462| 6.389337| 6.578255|  11.283855|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.560578| 0.570415| 0.5897887| 0.5786045| 0.5976365| 0.705059|
|4  |lapply+pmin.int | 2.309158| 2.321070| 2.5630298| 2.3321050| 2.4042605| 4.711847|
|3  |lapply+pmin     | 2.375969| 2.392304| 2.7927313| 2.4098770| 2.5365825| 5.975172|
|2  |apply+min       | 2.536763| 2.616621| 3.1316009| 2.6914075| 2.9789140| 6.954752|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int | 4.119245| 4.069090| 4.345674| 4.030568| 4.022948| 6.682912|
|3  |lapply+pmin     | 4.238427| 4.193971| 4.735139| 4.164981| 4.244357| 8.474712|
|2  |apply+min       | 4.525263| 4.587223| 5.309700| 4.651549| 4.984491| 9.864071|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 400.415| 406.3035| 415.6872| 412.6555| 417.6810| 467.841|
|2  |rowMins | 560.578| 570.4150| 589.7887| 578.6045| 597.6365| 705.059|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.399992| 1.403914| 1.418828| 1.402149| 1.430844| 1.507048|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622589 33.3    1168576 62.5  1168576  62.5
Vcells 1077157  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622583 33.3    1168576 62.5  1168576  62.5
Vcells 1177264  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|    median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|---------:|--------:|---------:|
|1  |colMins         | 0.371278| 0.375018| 0.387434| 0.3848555| 0.389844|  0.453445|
|2  |apply+min       | 1.424112| 1.447666| 1.896696| 1.4616655| 1.592529|  4.325317|
|4  |lapply+pmin.int | 3.189563| 3.320329| 3.726786| 3.3714275| 3.542064|  8.029731|
|3  |lapply+pmin     | 3.830590| 3.940848| 4.848513| 4.0217975| 4.149991| 53.007141|


|   |expr            |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |apply+min       |  3.835703|  3.860256|  4.895533|  3.797959|  4.085040|   9.538791|
|4  |lapply+pmin.int |  8.590768|  8.853786|  9.619151|  8.760243|  9.085851|  17.708280|
|3  |lapply+pmin     | 10.317309| 10.508425| 12.514423| 10.450150| 10.645262| 116.898722|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMins         | 0.542784| 0.5563465| 0.5727728| 0.560434| 0.5931185|  0.632778|
|2  |apply+min       | 1.454314| 1.5109285| 2.5038592| 1.577181| 1.7034460| 49.809597|
|4  |lapply+pmin.int | 3.324113| 3.4386960| 3.7957415| 3.481336| 3.7850030|  6.195289|
|3  |lapply+pmin     | 3.967179| 4.0783545| 4.5174082| 4.131073| 4.4230690|  7.257726|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+min       | 2.679361| 2.715805| 4.371470| 2.814213| 2.872016| 78.71575|
|4  |lapply+pmin.int | 6.124191| 6.180853| 6.626958| 6.211858| 6.381529|  9.79062|
|3  |lapply+pmin     | 7.308946| 7.330602| 7.886911| 7.371203| 7.457311| 11.46962|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 371.278| 375.0180| 387.4340| 384.8555| 389.8440| 453.445|
|2  |rowMins | 542.784| 556.3465| 572.7728| 560.4340| 593.1185| 632.778|


|   |expr    |      min|      lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.461934| 1.48352| 1.478375| 1.456219| 1.521425| 1.39549|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 17.7 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:45:59 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



