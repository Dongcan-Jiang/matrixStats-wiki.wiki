





[matrixStats]: Benchmark report

---------------------------------------



# colRanks() and rowRanks() benchmarks

This report benchmark the performance of colRanks() and rowRanks() against alternative methods.

## Alternative methods

* apply() + rank()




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
Ncells  778512 41.6    1442291 77.1  1442291  77.1
Vcells 1108334  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777609 41.6    1442291 77.1  1442291  77.1
Vcells 1105748  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks   | 0.013426| 0.015741| 0.0201070| 0.0194835| 0.0212185| 0.179553|
|2  |apply+rank | 0.355237| 0.361800| 0.3687711| 0.3667370| 0.3714550| 0.494859|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+rank | 26.45889| 22.98456| 18.34046| 18.82295| 17.50619| 2.756061|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowRanks   | 0.009700| 0.0109225| 0.0141592| 0.013082| 0.015001| 0.127443|
|2  |apply+rank | 0.364983| 0.3773455| 0.3818521| 0.380500| 0.383603| 0.500589|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+rank | 37.62711| 34.54754| 26.96846| 29.08577| 25.57183| 3.927944|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowRanks |  9.700| 10.9225| 14.15921| 13.0820| 15.0010| 127.443|
|1  |colRanks | 13.426| 15.7410| 20.10697| 19.4835| 21.2185| 179.553|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.384124| 1.441154| 1.420063| 1.489337| 1.414472| 1.408889|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777787 41.6    1442291 77.1  1442291  77.1
Vcells 1106990  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777781 41.6    1442291 77.1  1442291  77.1
Vcells 1112033  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.335667| 0.345023| 0.3612476| 0.359160| 0.3773415| 0.407982|
|2  |apply+rank | 4.056529| 4.116852| 4.3921408| 4.193155| 4.3549225| 7.505064|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 12.08498| 11.93211| 12.15825| 11.67489| 11.54106| 18.39558|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowRanks   | 0.317227| 0.323838| 0.3363211| 0.331906| 0.345582| 0.389118|
|2  |apply+rank | 4.046438| 4.110273| 4.3012117| 4.164057| 4.208475| 7.703021|


|   |expr       |      min|       lq|   mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 12.75565| 12.69237| 12.789| 12.54589| 12.17793| 19.79611|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowRanks | 317.227| 323.838| 336.3211| 331.906| 345.5820| 389.118|
|1  |colRanks | 335.667| 345.023| 361.2477| 359.160| 377.3415| 407.982|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.058129| 1.065419| 1.074115| 1.082114| 1.091902| 1.048479|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777822 41.6    1442291 77.1  1442291  77.1
Vcells 1107224  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777816 41.6    1442291 77.1  1442291  77.1
Vcells 1112267  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks   | 0.407839| 0.4141145| 0.4385175| 0.4230855| 0.4267005| 2.103781|
|2  |apply+rank | 1.514205| 1.5259520| 1.5926909| 1.5344950| 1.5529050| 3.353692|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 3.712752| 3.684855| 3.631989| 3.626915| 3.639333| 1.594126|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowRanks   | 0.396946| 0.401611| 0.4095689| 0.4093505| 0.412389| 0.469909|
|2  |apply+rank | 1.511332| 1.525783| 1.6415680| 1.5415335| 1.556385| 5.900758|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 3.807399| 3.799156| 4.008039| 3.765803| 3.774069| 12.55724|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 396.946| 401.6110| 409.5689| 409.3505| 412.3890|  469.909|
|1  |colRanks | 407.839| 414.1145| 438.5175| 423.0855| 426.7005| 2103.781|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.027442| 1.031133| 1.070681| 1.033553| 1.034704| 4.476997|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777860 41.6    1442291 77.1  1442291  77.1
Vcells 1107807  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777854 41.6    1442291 77.1  1442291  77.1
Vcells 1112850  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|    median|        uq|       max|
|:--|:----------|---------:|----------:|----------:|---------:|---------:|---------:|
|1  |colRanks   |  0.225942|  0.2411855|  0.2810826|  0.275198|  0.285465|  1.729984|
|2  |apply+rank | 31.172108| 32.7003105| 34.1969969| 33.698157| 34.185259| 91.297826|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|  1.0000|
|2  |apply+rank | 137.9651| 135.5816| 121.6617| 122.4506| 119.7529| 52.7738|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|    median|         uq|       max|
|:--|:----------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |rowRanks   |  0.209303|  0.222375|  0.2427878|  0.250955|  0.2588695|  0.289068|
|2  |apply+rank | 32.112183| 32.917216| 34.0989092| 33.986751| 34.7422580| 40.803022|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+rank | 153.4244| 148.0257| 140.4474| 135.4297| 134.2076| 141.1537|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks | 209.303| 222.3750| 242.7878| 250.955| 258.8695|  289.068|
|1  |colRanks | 225.942| 241.1855| 281.0826| 275.198| 285.4650| 1729.984|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.079497| 1.084589| 1.15773| 1.096603| 1.102737| 5.984696|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777895 41.6    1442291 77.1  1442291  77.1
Vcells 1108197  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777889 41.6    1442291 77.1  1442291  77.1
Vcells 1158240  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colRanks   |  3.209414|  3.223118|  3.517783|  3.278159|  3.428397|   6.282901|
|2  |apply+rank | 40.332848| 42.283926| 45.241057| 43.733232| 45.217517| 110.068327|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 12.56704| 13.11895| 12.86067| 13.34079| 13.18911| 17.51871|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowRanks   |  3.137516|  3.176778|  3.435385|  3.260934|  3.433295|   6.215101|
|2  |apply+rank | 40.377381| 42.358199| 45.285679| 43.987330| 45.374004| 106.371960|


|   |expr       |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 12.86922| 13.3337| 13.18213| 13.48918| 13.21588| 17.11508|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.137516| 3.176778| 3.435385| 3.260934| 3.433295| 6.215101|
|1  |colRanks | 3.209414| 3.223118| 3.517783| 3.278159| 3.428397| 6.282901|


|   |expr     |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colRanks | 1.022916| 1.014587| 1.023985| 1.005282| 0.9985737| 1.010909|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777931 41.6    1442291 77.1  1442291  77.1
Vcells 1108658  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777925 41.6    1442291 77.1  1442291  77.1
Vcells 1158701  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks   |  3.918156|  3.947921|  4.174784|  4.005653|  4.131092|  6.16236|
|2  |apply+rank | 14.857336| 14.973886| 16.930534| 16.598130| 16.887827| 71.60273|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 3.79192| 3.792854| 4.055428| 4.143677| 4.087982| 11.61937|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowRanks   |  3.868484|  3.898045|  4.086084|  3.983888|  4.030355|  8.121528|
|2  |apply+rank | 14.916780| 15.033891| 17.456018| 16.582559| 16.738529| 75.506812|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 3.855976| 3.856777| 4.272066| 4.162405| 4.153115| 9.297119|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.868484| 3.898045| 4.086084| 3.983888| 4.030355| 8.121528|
|1  |colRanks | 3.918156| 3.947921| 4.174784| 4.005653| 4.131092| 6.162360|


|   |expr     |     min|       lq|     mean|   median|       uq|       max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.01284| 1.012795| 1.021708| 1.005463| 1.024994| 0.7587685|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x100,benchmark.png)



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
Ncells  777975 41.6    1442291 77.1  1442291  77.1
Vcells 1224902  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777960 41.6    1442291 77.1  1442291  77.1
Vcells 1225030  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.014095| 0.015392| 0.0186512| 0.019442| 0.0207875| 0.048152|
|2  |apply+rank | 0.347024| 0.355268| 0.3611713| 0.358339| 0.3616520| 0.468459|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+rank | 24.62036| 23.08134| 19.36453| 18.43118| 17.39757| 9.728755|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   | 0.009381| 0.0104230| 0.0127361| 0.0127510| 0.0142575| 0.034703|
|2  |apply+rank | 0.347162| 0.3548215| 0.3602430| 0.3575245| 0.3626275| 0.475497|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|
|2  |apply+rank | 37.00693| 34.04217| 28.28514| 28.03894| 25.43416| 13.7019|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean| median|      uq|    max|
|:--|:--------|------:|------:|--------:|------:|-------:|------:|
|2  |rowRanks |  9.381| 10.423| 12.73612| 12.751| 14.2575| 34.703|
|1  |colRanks | 14.095| 15.392| 18.65118| 19.442| 20.7875| 48.152|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.502505| 1.476734| 1.464432| 1.524743| 1.458005| 1.387546|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778003 41.6    1442291 77.1  1442291  77.1
Vcells 1224913  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777997 41.6    1442291 77.1  1442291  77.1
Vcells 1234956  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.386353| 0.3954025| 0.4180374| 0.407504| 0.4372955| 0.580536|
|2  |apply+rank | 4.128809| 4.1718350| 4.4799422| 4.224346| 4.4999660| 7.684065|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 10.68662| 10.55086| 10.71661| 10.36639| 10.29045| 13.23616|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowRanks   | 0.361530| 0.3715465| 0.3882892| 0.377732| 0.401119| 0.511801|
|2  |apply+rank | 4.099335| 4.1723670| 4.4974445| 4.223422| 4.575422| 7.614517|


|   |expr       |      min|       lq|     mean| median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.000|  1.00000|  1.00000|
|2  |apply+rank | 11.33885| 11.22973| 11.58272| 11.181| 11.40664| 14.87789|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowRanks | 361.530| 371.5465| 388.2892| 377.732| 401.1190| 511.801|
|1  |colRanks | 386.353| 395.4025| 418.0374| 407.504| 437.2955| 580.536|


|   |expr     |      min|       lq|     mean|   median|       uq|    max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|1  |colRanks | 1.068661| 1.064207| 1.076613| 1.078818| 1.090189| 1.1343|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778038 41.6    1442291 77.1  1442291  77.1
Vcells 1225696  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778032 41.6    1442291 77.1  1442291  77.1
Vcells 1235739  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colRanks   | 0.513508| 0.532945| 0.5742814| 0.566568| 0.579114| 2.399499|
|2  |apply+rank | 1.481738| 1.510514| 1.6509935| 1.619414| 1.637021| 3.392839|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 2.885521| 2.834277| 2.874886| 2.858288| 2.826768| 1.413978|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowRanks   | 0.495457| 0.501516| 0.5479026| 0.5155055| 0.562311| 2.313322|
|2  |apply+rank | 1.484105| 1.504485| 1.6591557| 1.5951020| 1.680449| 3.456923|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 2.995426| 2.999874| 3.028195| 3.094248| 2.988468| 1.494354|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|-------:|--------:|--------:|-------:|--------:|
|2  |rowRanks | 495.457| 501.516| 547.9026| 515.5055| 562.311| 2313.322|
|1  |colRanks | 513.508| 532.945| 574.2814| 566.5680| 579.114| 2399.499|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.036433| 1.062668| 1.048145| 1.099053| 1.029882| 1.037252|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778076 41.6    1442291 77.1  1442291  77.1
Vcells 1225722  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778070 41.6    1442291 77.1  1442291  77.1
Vcells 1235765  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colRanks   |  0.262015|  0.274038|  0.302552|  0.310021|  0.324943|  0.359632|
|2  |apply+rank | 32.652960| 33.366129| 34.585556| 34.517297| 35.157741| 40.018024|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+rank | 124.6225| 121.7573| 114.3128| 111.3386| 108.1966| 111.2749|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|----------:|---------:|---------:|---------:|
|1  |rowRanks   |  0.241571|  0.251415|  0.2743038|  0.279712|  0.292036|  0.328084|
|2  |apply+rank | 31.493717| 32.759696| 34.4963702| 33.935915| 34.630450| 91.911351|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+rank | 130.3704| 130.3013| 125.7597| 121.3245| 118.5828| 280.1458|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|      uq|     max|
|:--|:--------|-------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowRanks | 241.571| 251.415| 274.3038| 279.712| 292.036| 328.084|
|1  |colRanks | 262.015| 274.038| 302.5520| 310.021| 324.943| 359.632|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.084629| 1.089983| 1.102982| 1.108358| 1.112681| 1.096158|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778111 41.6    1442291 77.1  1442291  77.1
Vcells 1226752  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778105 41.6    1442291 77.1  1442291  77.1
Vcells 1326795 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colRanks   |  3.742473|  3.768768|  4.170352|  3.814773|  4.095269|   6.674758|
|2  |apply+rank | 41.183403| 43.906790| 46.655913| 44.394168| 46.327419| 104.278078|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 11.00433| 11.65017| 11.18752| 11.63744| 11.31242| 15.62275|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   |  3.608725|  3.629189|  3.943823|  3.784786|  3.824719|   6.8597|
|2  |apply+rank | 41.478318| 43.921425| 47.548522| 44.612389| 47.202287| 102.2201|


|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowRanks   |  1.0000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|2  |apply+rank | 11.4939| 12.10227| 12.05645| 11.7873| 12.34137| 14.90154|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.608725| 3.629189| 3.943823| 3.784786| 3.824719| 6.859700|
|1  |colRanks | 3.742473| 3.768768| 4.170352| 3.814773| 4.095269| 6.674758|


|   |expr     |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.037062| 1.03846| 1.057439| 1.007923| 1.070737| 0.9730393|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778147 41.6    1442291 77.1  1442291  77.1
Vcells 1226776  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778141 41.6    1442291 77.1  1442291  77.1
Vcells 1326819 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks   |  4.970328|  5.039714|  5.289889|  5.06551|  5.257471|  7.25247|
|2  |apply+rank | 14.598495| 16.167967| 18.234657| 16.27157| 17.187062| 74.97868|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 2.937129| 3.208112| 3.447077| 3.212228| 3.269074| 10.33836|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowRanks   |  4.853831|  4.882614|  5.247152|  5.060815|  5.155232|  9.578377|
|2  |apply+rank | 14.651598| 16.210763| 17.667937| 16.397118| 17.024917| 71.615835|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 3.018564| 3.320099| 3.367148| 3.240016| 3.302454| 7.476824|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 4.853831| 4.882614| 5.247152| 5.060815| 5.155232| 9.578377|
|1  |colRanks | 4.970328| 5.039714| 5.289889| 5.065510| 5.257471| 7.252470|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.024001| 1.032175| 1.008145| 1.000928| 1.019832| 0.7571711|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 53.99 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRanks')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:52:32 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



