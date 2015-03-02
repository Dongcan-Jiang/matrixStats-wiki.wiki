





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
Ncells  804188   43    1442291 77.1  1442291  77.1
Vcells 1166836    9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802376 42.9    1442291 77.1  1442291  77.1
Vcells 1161226  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|colRanks   | 0.022713| 0.026370| 0.0476120| 0.0404210| 0.059476| 0.325672|   100|a   |
|apply+rank | 0.606304| 0.624204| 0.7230097| 0.6396015| 0.820723| 1.089806|   100| b  |


|expr       |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.00000|   100|a   |
|apply+rank | 26.69414| 23.67099| 15.18544| 15.8235| 13.79923| 3.34633|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowRanks   | 0.011934| 0.0207885| 0.0339269| 0.0277180| 0.042346| 0.209415|   100|a   |
|apply+rank | 0.608613| 0.6871440| 0.9229394| 0.8990605| 1.044380| 3.336396|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 50.99824| 33.05404| 27.20375| 32.43598| 24.66303| 15.93198|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|     uq|     max| neval|cld |
|:--|:--------|------:|-------:|--------:|------:|------:|-------:|-----:|:---|
|2  |rowRanks | 11.934| 20.7885| 33.92692| 27.718| 42.346| 209.415|   100|a   |
|1  |colRanks | 22.713| 26.3700| 47.61204| 40.421| 59.476| 325.672|   100| b  |


|   |expr     |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 1.903218| 1.26849| 1.403371| 1.458294| 1.404525| 1.555151|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802552 42.9    1442291 77.1  1442291  77.1
Vcells 1162459  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802546 42.9    1442291 77.1  1442291  77.1
Vcells 1167502  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|        lq|      mean|    median|         uq|       max| neval|cld |
|:----------|-------:|---------:|---------:|---------:|----------:|---------:|-----:|:---|
|colRanks   | 0.47003| 0.5391295| 0.5920061| 0.6026465|  0.6471085|  0.742577|   100|a   |
|apply+rank | 6.81022| 8.5684970| 9.6460513| 9.8297970| 10.2320745| 17.547352|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 14.48891| 15.89321| 16.29384| 16.31105| 15.81199| 23.63035|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowRanks   | 0.431150| 0.5014035| 0.5385706|  0.544326|  0.572235|  0.684449|   100|a   |
|apply+rank | 6.753631| 8.7444200| 9.9026693| 10.055958| 10.431866| 19.122584|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 15.66423| 17.43989| 18.38695| 18.47415| 18.23004| 27.93865|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowRanks | 431.15| 501.4035| 538.5706| 544.3260| 572.2350| 684.449|   100|a   |
|1  |colRanks | 470.03| 539.1295| 592.0061| 602.6465| 647.1085| 742.577|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 1.090177| 1.075241| 1.099217| 1.107143| 1.130844| 1.084927|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802587 42.9    1442291 77.1  1442291  77.1
Vcells 1162687  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802581 42.9    1442291 77.1  1442291  77.1
Vcells 1167730  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colRanks   | 0.683294| 0.755088| 0.8401127| 0.789157| 0.8159105|  5.747747|   100|a   |
|apply+rank | 2.873296| 3.081171| 3.3790218| 3.157970| 3.2445845| 10.866479|   100| b  |


|expr       |      min|       lq|     mean| median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|apply+rank | 4.205065| 4.080546| 4.022106| 4.0017| 3.976643| 1.890563|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|rowRanks   | 0.548945| 0.629785| 0.6782511| 0.664816| 0.7008095|  1.400848|   100|a   |
|apply+rank | 2.170371| 2.995904| 3.6958813| 3.170481| 3.4002980| 33.839754|   100| b  |


|expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|   100|a   |
|apply+rank | 3.953713| 4.757027| 5.449134| 4.76896| 4.851958| 24.15662|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|      max| neval|cld |
|:--|:--------|-------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 548.945| 629.785| 678.2511| 664.816| 700.8095| 1400.848|   100|a   |
|1  |colRanks | 683.294| 755.088| 840.1127| 789.157| 815.9105| 5747.747|   100| b  |


|   |expr     |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowRanks | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |colRanks | 1.24474| 1.198962| 1.238646| 1.187031| 1.16424| 4.103048|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802616 42.9    1442291 77.1  1442291  77.1
Vcells 1163279  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802619 42.9    1442291 77.1  1442291  77.1
Vcells 1168337  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|         lq|      mean|     median|         uq|       max| neval|cld |
|:----------|---------:|----------:|---------:|----------:|----------:|---------:|-----:|:---|
|colRanks   |  0.322592|  0.3780255|  0.409434|  0.4011225|  0.4525135|  0.520844|   100|a   |
|apply+rank | 57.292682| 64.8406650| 72.090478| 71.3962365| 76.8281275| 95.500507|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   100|a   |
|apply+rank | 177.6011| 171.5246| 176.0735| 177.9911| 169.7809| 183.3572|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|         lq|       mean|     median|         uq|        max| neval|cld |
|:----------|---------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|rowRanks   |  0.290256|  0.3019975|  0.3483226|  0.3487695|  0.3759085|   0.531622|   100|a   |
|apply+rank | 57.118683| 66.2619140| 73.0240982| 73.2041720| 77.0891260| 121.242370|   100| b  |


|expr       |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |   1.0000|   1.0000|   1.000|   1.0000|   1.0000|   1.0000|   100|a   |
|apply+rank | 196.7873| 219.4121| 209.645| 209.8927| 205.0742| 228.0612|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowRanks | 290.256| 301.9975| 348.3226| 348.7695| 375.9085| 531.622|   100|a   |
|1  |colRanks | 322.592| 378.0255| 409.4340| 401.1225| 452.5135| 520.844|   100| b  |


|   |expr     |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colRanks | 1.111405| 1.25175| 1.175445| 1.150108| 1.203786| 0.9797262|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802660 42.9    1442291 77.1  1442291  77.1
Vcells 1163685  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802654 42.9    1442291 77.1  1442291  77.1
Vcells 1213728  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colRanks   |  4.639464|  4.767076|  6.972635|  5.270212|  5.742549| 139.8052|   100|a   |
|apply+rank | 68.878253| 78.890133| 91.049296| 85.685338| 98.911389| 236.7108|   100| b  |


|expr       |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000| 1.000000|   100|a   |
|apply+rank | 14.84617| 16.54895| 13.05809| 16.25842| 17.2243| 1.693147|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|         uq|       max| neval|cld |
|:----------|---------:|---------:|---------:|---------:|----------:|---------:|-----:|:---|
|rowRanks   |  4.406953|  4.541302|  5.624223|  4.983036|   5.505803|  13.29785|   100|a   |
|apply+rank | 70.502758| 81.270881| 99.060494| 93.452744| 106.108294| 274.07213|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 15.99807| 17.89594| 17.61319| 18.75418| 19.27208| 20.61026|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanks | 4.406953| 4.541302| 5.624223| 4.983036| 5.505803|  13.29785|   100|a   |
|1  |colRanks | 4.639464| 4.767076| 6.972635| 5.270212| 5.742549| 139.80523|   100|a   |


|   |expr     |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colRanks | 1.05276| 1.049716| 1.239751| 1.057631| 1.042999| 10.51337|   100|a   |
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802697 42.9    1442291 77.1  1442291  77.1
Vcells 1164226  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802691 42.9    1442291 77.1  1442291  77.1
Vcells 1214269  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colRanks   |  5.89249|  6.627174|  8.263228|  7.442891|  8.113673|  27.35906|   100|a   |
|apply+rank | 22.26034| 28.391694| 35.469872| 32.661217| 35.736998| 172.58675|   100| b  |


|expr       |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|apply+rank | 3.777748| 4.284133| 4.292496| 4.388243| 4.40454| 6.308213|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowRanks   |  5.638805|  5.719645|  7.773878|  5.962167|  6.574628| 134.6596|   100|a   |
|apply+rank | 20.947649| 23.463130| 27.625174| 25.733781| 28.710437| 169.1726|   100| b  |


|expr       |      min|     lq|    mean|   median|       uq|      max| neval|cld |
|:----------|--------:|------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   | 1.000000| 1.0000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+rank | 3.714909| 4.1022| 3.55359| 4.316179| 4.366853| 1.256298|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanks | 5.638805| 5.719645| 7.773878| 5.962167| 6.574628| 134.65955|   100|a   |
|1  |colRanks | 5.892490| 6.627174| 8.263228| 7.442891| 8.113673|  27.35906|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 1.044989| 1.158669| 1.062948| 1.248353| 1.234088| 0.203172|   100|a   |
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
Ncells  802740 42.9    1442291 77.1  1442291  77.1
Vcells 1280571  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802725 42.9    1442291 77.1  1442291  77.1
Vcells 1280699  9.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colRanks   | 0.023483| 0.0381120| 0.0534942| 0.0440785| 0.0667905| 0.118182|   100|a   |
|apply+rank | 0.603224| 0.6511505| 0.8949109| 0.9173460| 0.9641180| 2.550706|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 25.68769| 17.08518| 16.72913| 20.81164| 14.43496| 21.58286|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   | 0.011935| 0.021173| 0.0440089| 0.025023| 0.042346| 1.010890|   100|a   |
|apply+rank | 0.598604| 0.630940| 0.8937483| 0.939866| 0.990487| 2.321658|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+rank | 50.15534| 29.79927| 20.30836| 37.56008| 23.39033| 2.296648|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|      max| neval|cld |
|:--|:--------|------:|------:|--------:|-------:|-------:|--------:|-----:|:---|
|2  |rowRanks | 11.935| 21.173| 44.00888| 25.0230| 42.3460| 1010.890|   100|a   |
|1  |colRanks | 23.483| 38.112| 53.49417| 44.0785| 66.7905|  118.182|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colRanks | 1.967574| 1.800028| 1.215531| 1.761519| 1.577256| 0.1169089|   100|a   |
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802768 42.9    1442291 77.1  1442291  77.1
Vcells 1280582  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802762 42.9    1442291 77.1  1442291  77.1
Vcells 1290625  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colRanks   | 0.503906| 0.570310| 0.6766729| 0.611885|  0.709663|  5.572593|   100|a   |
|apply+rank | 6.862958| 8.137733| 9.7583923| 9.884268| 10.508664| 24.048838|   100| b  |


|expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|   100|a   |
|apply+rank | 13.61952| 14.26896| 14.42114| 16.1538| 14.80796| 4.315556|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:----------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowRanks   | 0.473494| 0.494474| 0.5574334| 0.5437485| 0.5830135|  0.801475|   100|a   |
|apply+rank | 6.808294| 7.216346| 8.7957883| 8.1513985| 9.8247935| 19.545262|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 14.37884| 14.59398| 15.77909| 14.99112| 16.85174| 24.38661|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|-------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 473.494| 494.474| 557.4334| 543.7485| 583.0135|  801.475|   100|a   |
|1  |colRanks | 503.906| 570.310| 676.6729| 611.8850| 709.6630| 5572.593|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 1.064229| 1.153367| 1.213908| 1.125309| 1.217232| 6.952922|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802804 42.9    1442291 77.1  1442291  77.1
Vcells 1281415  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802798 42.9    1442291 77.1  1442291  77.1
Vcells 1291458  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colRanks   | 0.673285| 0.745657| 0.8740194| 0.818028| 0.8921315| 5.772384|   100|a   |
|apply+rank | 2.161517| 2.739332| 3.2481337| 3.129484| 3.2774985| 8.697648|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+rank | 3.210404| 3.673716| 3.716318| 3.825643| 3.673784| 1.506769|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   | 0.643643| 0.679444| 0.7459298| 0.726024| 0.808981| 0.917731|   100|a   |
|apply+rank | 2.181920| 2.356111| 3.1000844| 3.082326| 3.239196| 8.405083|   100| b  |


|expr       |      min|       lq|  mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|-----:|--------:|--------:|--------:|-----:|:---|
|rowRanks   | 1.000000| 1.000000| 1.000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+rank | 3.389954| 3.467704| 4.156| 4.245488| 4.004044| 9.158547|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|      max| neval|cld |
|:--|:--------|-------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 643.643| 679.444| 745.9298| 726.024| 808.9810|  917.731|   100|a   |
|1  |colRanks | 673.285| 745.657| 874.0194| 818.028| 892.1315| 5772.384|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 1.046053| 1.097452| 1.171718| 1.126723| 1.102784| 6.289843|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802842 42.9    1442291 77.1  1442291  77.1
Vcells 1282399  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802836 42.9    1442291 77.1  1442291  77.1
Vcells 1292442  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|       mean|    median|        uq|       max| neval|cld |
|:----------|---------:|---------:|----------:|---------:|---------:|---------:|-----:|:---|
|colRanks   |  0.349154|  0.378988|  0.4502276|  0.434229|  0.460791|   1.09173|   100|a   |
|apply+rank | 58.442540| 66.049612| 75.1496672| 72.301840| 81.097843| 192.56700|   100| b  |


|expr       |      min|       lq|     mean|   median|      uq|     max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colRanks   |   1.0000|   1.0000|   1.0000|   1.0000|   1.000|   1.000|   100|a   |
|apply+rank | 167.3833| 174.2789| 166.9149| 166.5062| 175.997| 176.387|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|       mean|    median|        uq|       max| neval|cld |
|:----------|---------:|---------:|----------:|---------:|---------:|---------:|-----:|:---|
|rowRanks   |  0.308349|  0.318165|  0.3845468|  0.367632|  0.397851|   0.96816|   100|a   |
|apply+rank | 57.413943| 63.135704| 69.0190886| 68.352791| 73.439572| 100.23274|   100| b  |


|expr       |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |   1.0000|   1.000|   1.0000|   1.0000|   1.0000|   1.0000|   100|a   |
|apply+rank | 186.1979| 198.437| 179.4817| 185.9272| 184.5906| 103.5291|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:--------|-------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowRanks | 308.349| 318.165| 384.5467| 367.632| 397.851|  968.16|   100|a   |
|1  |colRanks | 349.154| 378.988| 450.2276| 434.229| 460.791| 1091.73|   100| b  |


|   |expr     |      min|       lq|     mean|   median|     uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|------:|--------:|-----:|:---|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|   100|a   |
|1  |colRanks | 1.132334| 1.191168| 1.170801| 1.181151| 1.1582| 1.127634|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802877 42.9    1442291 77.1  1442291  77.1
Vcells 1282422  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802871 42.9    1442291 77.1  1442291  77.1
Vcells 1382465 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|       mean|    median|         uq|      max| neval|cld |
|:----------|---------:|---------:|----------:|---------:|----------:|--------:|-----:|:---|
|colRanks   |  4.936264|  5.239992|   8.032363|  6.012403|   6.683377| 136.5874|   100|a   |
|apply+rank | 74.342673| 86.263346| 101.018396| 93.272201| 102.020855| 327.1145|   100| b  |


|expr       |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.00000|   100|a   |
|apply+rank | 15.06051| 16.46249| 12.57642| 15.5133| 15.26487| 2.39491|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowRanks   |  5.049826|  5.088128|  5.920468|  5.354324|  6.339228|  13.94726|   100|a   |
|apply+rank | 69.830629| 81.866210| 97.735787| 88.346525| 94.202249| 230.65126|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+rank | 13.82832| 16.08965| 16.50812| 16.50003| 14.86021| 16.53739|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanks | 5.049826| 5.088128| 5.920468| 5.354324| 6.339228|  13.94726|   100|a   |
|1  |colRanks | 4.936264| 5.239992| 8.032363| 6.012403| 6.683377| 136.58740|   100|a   |


|   |expr     |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 0.9775117| 1.029847| 1.356711| 1.122906| 1.054289| 9.793133|   100|a   |
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802914 42.9    1442291 77.1  1442291  77.1
Vcells 1283597  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802908 42.9    1442291 77.1  1442291  77.1
Vcells 1383640 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colRanks   |  6.620437|  6.932827|  8.061604|  7.815526|  8.529424|  13.6674|   100|a   |
|apply+rank | 21.202489| 29.541167| 36.238078| 32.752067| 35.667708| 173.2265|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|apply+rank | 3.202581| 4.261056| 4.495145| 4.190641| 4.181725| 12.67443|   100| b  |
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:----------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|rowRanks   |  6.660087|  6.759791|  7.65378|  7.552796|  8.223963|  11.94319|   100|a   |
|apply+rank | 21.647111| 27.055905| 37.73623| 29.553486| 32.620413| 171.45922|   100| b  |


|expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|   100|a   |
|apply+rank | 3.250275| 4.002477| 4.930404| 3.91292| 3.966508| 14.35623|   100| b  |
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 6.660087| 6.759791| 7.653780| 7.552796| 8.223963| 11.94319|   100|a   |
|1  |colRanks | 6.620437| 6.932827| 8.061604| 7.815526| 8.529424| 13.66740|   100| b  |


|   |expr     |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanks | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanks | 0.9940466| 1.025598| 1.053284| 1.034786| 1.037143| 1.144367|   100| b  |
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
Total processing time was 2.12 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:31:36 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



