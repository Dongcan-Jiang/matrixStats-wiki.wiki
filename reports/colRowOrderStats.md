





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks

This report benchmark the performance of colOrderStats() and rowOrderStats() against alternative methods.

## Alternative methods

* apply() + quantile(..., type=3L)
* Biobase::rowQ()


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
Ncells  800459 42.8    1442291 77.1  1168576  62.5
Vcells 1162402  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799018 42.7    1442291 77.1  1442291  77.1
Vcells 1158256  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colOrderStats  | 0.003080| 0.0067375| 0.0165424| 0.0144365| 0.025023| 0.139739|   100|a   |
|3  |rowQ(t(X))     | 0.051970| 0.0762220| 0.1150829| 0.1272285| 0.153982| 0.278323|   100|a   |
|2  |apply+quantile | 1.776563| 2.0204315| 2.4361507| 2.5233735| 2.582272| 7.390730|   100| b  |


|   |expr           |       min|       lq|       mean|     median|         uq|       max| neval|cld |
|:--|:--------------|---------:|--------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |colOrderStats  |   1.00000|   1.0000|   1.000000|   1.000000|   1.000000|  1.000000|   100|a   |
|3  |rowQ(t(X))     |  16.87338|  11.3131|   6.956859|   8.812974|   6.153619|  1.991735|   100|a   |
|2  |apply+quantile | 576.80617| 299.8785| 147.267329| 174.791224| 103.195920| 52.889530|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |rowOrderStats  | 0.003850| 0.0069300| 0.0166810| 0.0159765| 0.024253| 0.125881|   100|a   |
|3  |rowQ           | 0.035801| 0.0548575| 0.0833781| 0.0642880| 0.111637| 0.209415|   100|a   |
|2  |apply+quantile | 1.798890| 1.8581735| 2.2692153| 2.3957610| 2.530880| 6.712056|   100| b  |


|   |expr           |        min|         lq|       mean|    median|         uq|       max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|---------:|----------:|---------:|-----:|:---|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|  1.000000|   100|a   |
|3  |rowQ           |   9.298961|   7.915945|   4.998385|   4.02391|   4.603018|  1.663595|   100|a   |
|2  |apply+quantile | 467.244156| 268.134704| 136.035846| 149.95531| 104.353296| 53.320644|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |  min|     lq|     mean|  median|     uq|     max| neval|cld |
|:-------------|----:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colOrderStats | 3.08| 6.7375| 16.54237| 14.4365| 25.023| 139.739|   100|a   |
|rowOrderStats | 3.85| 6.9300| 16.68101| 15.9765| 24.253| 125.881|   100|a   |


|expr          |  min|       lq|     mean|   median|        uq|       max| neval|cld |
|:-------------|----:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|colOrderStats | 1.00| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowOrderStats | 1.25| 1.028571| 1.008381| 1.106674| 0.9692283| 0.9008294|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799205 42.7    1442291 77.1  1442291  77.1
Vcells 1159465  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799198 42.7    1442291 77.1  1442291  77.1
Vcells 1164571  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|        uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|----------:|----------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  |  0.139354|  0.153405|  0.1723640|  0.1661085|  0.195172|  0.233283|   100|a   |
|3  |rowQ(t(X))     |  0.501596|  0.592830|  0.6903657|  0.7036960|  0.781650|  0.879235|   100|a   |
|2  |apply+quantile | 18.339202| 21.804172| 24.3878165| 24.8845725| 26.027694| 32.618681|   100| b  |


|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|3  |rowQ(t(X))     |   3.599437|   3.864476|   4.005278|   4.236364|   4.004929|   3.768963|   100|a   |
|2  |apply+quantile | 131.601547| 142.134689| 141.490215| 149.809146| 133.357723| 139.824509|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|        uq|        max| neval|cld |
|:--|:--------------|---------:|---------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |rowOrderStats  |  0.142434|  0.150133|  0.1676369|  0.1630290|  0.177850|   0.253301|   100|a   |
|3  |rowQ           |  0.470415|  0.480616|  0.5406262|  0.5362415|  0.567423|   0.738728|   100|a   |
|2  |apply+quantile | 17.681316| 19.133554| 23.4236419| 21.8798150| 24.250939| 150.890361|   100| b  |


|   |expr           |        min|         lq|       mean|    median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   100|a   |
|3  |rowQ           |   3.302688|   3.201268|   3.224984|   3.28924|   3.190458|   2.916404|   100|a   |
|2  |apply+quantile | 124.136905| 127.444030| 139.728453| 134.20812| 136.356134| 595.695876|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|      uq|     max| neval|cld |
|:--|:-------------|-------:|-------:|--------:|--------:|-------:|-------:|-----:|:---|
|2  |rowOrderStats | 142.434| 150.133| 167.6369| 163.0290| 177.850| 253.301|   100|a   |
|1  |colOrderStats | 139.354| 153.405| 172.3640| 166.1085| 195.172| 233.283|   100|a   |


|   |expr          |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colOrderStats | 0.9783759| 1.021794| 1.028198| 1.018889| 1.097397| 0.9209715|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799245 42.7    1442291 77.1  1442291  77.1
Vcells 1159950  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799238 42.7    1442291 77.1  1442291  77.1
Vcells 1165056  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colOrderStats  | 0.122801| 0.1362750| 0.1490397| 0.1482080| 0.162644| 0.188629|   100|a   |
|3  |rowQ(t(X))     | 0.481964| 0.6311325| 0.7637571| 0.7094705| 0.747389| 5.218435|   100| b  |
|2  |apply+quantile | 2.269304| 2.6525255| 3.2000030| 3.2270690| 3.465740| 8.442039|   100|  c |


|   |expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowQ(t(X))     |  3.924756|  4.631315|  5.124523|  4.786992|  4.595245| 27.66507|   100| b  |
|2  |apply+quantile | 18.479524| 19.464506| 21.470813| 21.773919| 21.308751| 44.75472|   100|  c |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowOrderStats  | 0.132425| 0.1607190| 0.1764792| 0.1765020| 0.1909380| 0.281017|   100|a   |
|3  |rowQ           | 0.443853| 0.6209315| 0.7176781| 0.6875285| 0.7379575| 5.262320|   100| b  |
|2  |apply+quantile | 2.221569| 3.2813475| 3.5016528| 3.4164665| 3.6383925| 8.294217|   100|  c |


|   |expr           |       min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowQ           |  3.351731|  3.86346|  4.066644|  3.895301|  3.864906| 18.72598|   100| b  |
|2  |apply+quantile | 16.776054| 20.41667| 19.841731| 19.356531| 19.055361| 29.51500|   100|  c |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|  median|      uq|     max| neval|cld |
|:-------------|-------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colOrderStats | 122.801| 136.275| 149.0397| 148.208| 162.644| 188.629|   100|a   |
|rowOrderStats | 132.425| 160.719| 176.4792| 176.502| 190.938| 281.017|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowOrderStats | 1.078371| 1.179373| 1.184109| 1.190907| 1.173963| 1.489787|   100| b  |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799275 42.7    1442291 77.1  1442291  77.1
Vcells 1160701  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799268 42.7    1442291 77.1  1442291  77.1
Vcells 1165807  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|      median|          uq|        max| neval|cld |
|:--|:--------------|----------:|-----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|1  |colOrderStats  |   0.142434|   0.1534050|   0.1700274|   0.1713055|   0.1865110|   0.284097|   100|a   |
|3  |rowQ(t(X))     |   0.478883|   0.5233455|   0.6390243|   0.6161200|   0.7423845|   0.872691|   100|a   |
|2  |apply+quantile | 193.081687| 221.0231780| 241.6630440| 234.5115755| 254.0818590| 366.843695|   100| b  |


|   |expr           |        min|          lq|        mean|      median|          uq|         max| neval|cld |
|:--|:--------------|----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----:|:---|
|1  |colOrderStats  |    1.00000|    1.000000|    1.000000|    1.000000|    1.000000|    1.000000|   100|a   |
|3  |rowQ(t(X))     |    3.36214|    3.411528|    3.758361|    3.596615|    3.980379|    3.071807|   100|a   |
|2  |apply+quantile | 1355.58706| 1440.782100| 1421.318151| 1368.966995| 1362.288868| 1291.262122|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|      median|          uq|        max| neval|cld |
|:--|:--------------|----------:|-----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|1  |rowOrderStats  |   0.143588|   0.1460910|   0.1685992|   0.1599495|   0.1803515|   0.222504|   100|a   |
|3  |rowQ           |   0.445778|   0.4596355|   0.5481406|   0.5497150|   0.5918675|   0.788002|   100|a   |
|2  |apply+quantile | 194.094886| 210.9560570| 225.4051764| 219.2369915| 235.2672400| 359.239701|   100| b  |


|   |expr           |         min|          lq|        mean|      median|          uq|         max| neval|cld |
|:--|:--------------|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----:|:---|
|1  |rowOrderStats  |    1.000000|    1.000000|    1.000000|    1.000000|    1.000000|    1.000000|   100|a   |
|3  |rowQ           |    3.104563|    3.146227|    3.251147|    3.436803|    3.281744|    3.541518|   100|a   |
|2  |apply+quantile | 1351.748656| 1444.004470| 1336.929494| 1370.663813| 1304.492838| 1614.531429|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowOrderStats | 143.588| 146.091| 168.5992| 159.9495| 180.3515| 222.504|   100|a   |
|1  |colOrderStats | 142.434| 153.405| 170.0274| 171.3055| 186.5110| 284.097|   100|a   |


|   |expr          |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colOrderStats | 0.9919631| 1.050065| 1.008471| 1.070997| 1.034153| 1.276817|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799319 42.7    1442291 77.1  1442291  77.1
Vcells 1161714  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799312 42.7    1442291 77.1  1442291  77.1
Vcells 1211820  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |colOrderStats  |   1.382755|   1.410472|   1.572915|   1.447428|   1.71959|   3.524639|   100|a   |
|3  |rowQ(t(X))     |   5.158767|   5.769882|   7.644872|   6.734383|   8.43742|  26.132208|   100|a   |
|2  |apply+quantile | 198.199649| 226.334193| 252.994507| 243.409206| 275.60213| 352.822136|   100| b  |


|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|3  |rowQ(t(X))     |   3.730789|   4.090745|   4.860322|   4.652657|   4.906646|   7.414152|   100|a   |
|2  |apply+quantile | 143.336780| 160.466988| 160.844390| 168.166769| 160.271999| 100.101638|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowOrderStats  |   1.441653|   1.540971|   1.725433|   1.667814|   1.808706|   2.487958|   100|a   |
|3  |rowQ           |   4.871977|   5.290038|   6.917429|   6.211809|   7.177273|  22.739610|   100|a   |
|2  |apply+quantile | 207.431612| 234.804526| 260.516532| 253.553125| 276.081779| 372.113328|   100| b  |


|   |expr           |        min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   100|a   |
|3  |rowQ           |   3.379438|   3.432924|   4.009097|   3.724521|   3.96818|   9.139869|   100|a   |
|2  |apply+quantile | 143.884563| 152.374347| 150.986145| 152.027220| 152.64045| 149.565760|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 1.382755| 1.410472| 1.572915| 1.447428| 1.719590| 3.524639|   100|a   |
|rowOrderStats | 1.441653| 1.540971| 1.725433| 1.667814| 1.808706| 2.487958|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowOrderStats | 1.042595| 1.092522| 1.096966| 1.152261| 1.051824| 0.705876|   100| b  |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799350 42.7    1442291 77.1  1442291  77.1
Vcells 1162374  8.9    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799343 42.7    1442291 77.1  1442291  77.1
Vcells 1212480  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  |  1.278433|  1.452817|  1.774704|  1.622197|  1.685329|  11.14788|   100|a   |
|3  |rowQ(t(X))     |  5.383195|  7.876734| 12.186704|  8.994832| 13.168888| 203.62750|   100| b  |
|2  |apply+quantile | 23.797463| 33.344511| 40.187073| 35.553761| 42.192098| 175.51663|   100|  c |


|   |expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowQ(t(X))     |  4.210776|  5.421697|  6.866895|  5.544848|  7.813838| 18.26603|   100| b  |
|2  |apply+quantile | 18.614556| 22.951625| 22.644384| 21.917050| 25.034932| 15.74440|   100|  c |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowOrderStats  |  1.445502|  1.538277|  1.777864|  1.808129|  1.932276|   2.6762|   100|a   |
|3  |rowQ           |  4.995932|  6.547104|  8.162763|  7.369557|  9.681783|  13.0661|   100| b  |
|2  |apply+quantile | 22.898211| 29.794466| 35.821358| 32.744753| 35.417680| 196.8843|   100|  c |


|   |expr           |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowQ           |  3.456192|  4.256129|  4.591331|  4.075791|  5.010557|  4.882335|   100| b  |
|2  |apply+quantile | 15.841010| 19.368733| 20.148535| 18.109739| 18.329509| 73.568590|   100|  c |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 1.278433| 1.452817| 1.774704| 1.622197| 1.685329| 11.14788|   100|a   |
|rowOrderStats | 1.445502| 1.538277| 1.777864| 1.808129| 1.932276|  2.67620|   100|a   |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowOrderStats | 1.130683| 1.058823| 1.001781| 1.114618| 1.146528| 0.2400636|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x100,benchmark.png)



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
Ncells  799396 42.7    1442291 77.1  1442291  77.1
Vcells 1278236  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799380 42.7    1442291 77.1  1442291  77.1
Vcells 1278427  9.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colOrderStats  | 0.007700| 0.010587| 0.0423228| 0.0225205| 0.032337| 2.088760|   100|a   |
|3  |rowQ(t(X))     | 0.027333| 0.044463| 0.0884749| 0.1126000| 0.127421| 0.200946|   100|a   |
|2  |apply+quantile | 2.274693| 2.717005| 3.4814658| 2.8238300| 3.479598| 7.741423|   100| b  |


|   |expr           |       min|         lq|      mean|     median|         uq|       max| neval|cld |
|:--|:--------------|---------:|----------:|---------:|----------:|----------:|---------:|-----:|:---|
|1  |colOrderStats  |   1.00000|   1.000000|  1.000000|   1.000000|   1.000000| 1.0000000|   100|a   |
|3  |rowQ(t(X))     |   3.54974|   4.199773|  2.090479|   4.999889|   3.940409| 0.0962035|   100|a   |
|2  |apply+quantile | 295.41468| 256.635969| 82.259856| 125.389312| 107.604246| 3.7062291|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowOrderStats  | 0.008855| 0.010587| 0.0215006| 0.0219435| 0.0319520| 0.050045|   100|a   |
|3  |rowQ           | 0.017324| 0.025600| 0.0571012| 0.0535095| 0.0873855| 0.129730|   100|a   |
|2  |apply+quantile | 2.474484| 2.645211| 2.9791511| 2.7260515| 2.8584755| 7.814949|   100| b  |


|   |expr           |        min|        lq|       mean|     median|        uq|        max| neval|cld |
|:--|:--------------|----------:|---------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |rowOrderStats  |   1.000000|   1.00000|   1.000000|   1.000000|  1.000000|   1.000000|   100|a   |
|3  |rowQ           |   1.956409|   2.41806|   2.655791|   2.438512|  2.734899|   2.592267|   100|a   |
|2  |apply+quantile | 279.444833| 249.85468| 138.561109| 124.230478| 89.461552| 156.158437|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean|  median|     uq|      max| neval|cld |
|:--|:-------------|-----:|------:|--------:|-------:|------:|--------:|-----:|:---|
|2  |rowOrderStats | 8.855| 10.587| 21.50063| 21.9435| 31.952|   50.045|   100|a   |
|1  |colOrderStats | 7.700| 10.587| 42.32278| 22.5205| 32.337| 2088.760|   100|a   |


|   |expr          |       min| lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|---------:|--:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowOrderStats | 1.0000000|  1| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colOrderStats | 0.8695652|  1| 1.968444| 1.026295| 1.012049| 41.73764|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799421 42.7    1442291 77.1  1442291  77.1
Vcells 1279167  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799414 42.7    1442291 77.1  1442291  77.1
Vcells 1289273  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|        uq|       max| neval|cld |
|:--|:--------------|---------:|----------:|----------:|----------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  |  0.333755|  0.4386560|  0.4755807|  0.4648325|  0.518149|  1.022823|   100|a   |
|3  |rowQ(t(X))     |  0.455786|  0.6201615|  0.6743360|  0.6938800|  0.756051|  0.876926|   100|a   |
|2  |apply+quantile | 19.220361| 24.2757680| 27.0513160| 26.9109690| 29.098277| 42.497751|   100| b  |


|   |expr           |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |colOrderStats  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|3  |rowQ(t(X))     |  1.36563|  1.413776|  1.417921|  1.492753|  1.459138|  0.8573585|   100|a   |
|2  |apply+quantile | 57.58823| 55.341242| 56.880602| 57.893906| 56.158127| 41.5494675|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|         uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |rowOrderStats  |  0.337605|  0.356468|  0.4295210|  0.4249905|  0.4919720|  0.606303|   100|a   |
|3  |rowQ           |  0.417676|  0.483695|  0.5701754|  0.5895580|  0.6280535|  0.790311|   100|a   |
|2  |apply+quantile | 18.713377| 21.183626| 24.6540506| 24.1518130| 27.3952410| 34.666635|   100| b  |


|   |expr           |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowQ           |  1.237174|  1.35691|  1.327468|  1.387226|  1.276604|  1.303492|   100|a   |
|2  |apply+quantile | 55.429798| 59.42645| 57.398945| 56.829066| 55.684553| 57.177080|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------------|-------:|-------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowOrderStats | 337.605| 356.468| 429.5210| 424.9905| 491.972|  606.303|   100|a   |
|1  |colOrderStats | 333.755| 438.656| 475.5807| 464.8325| 518.149| 1022.823|   100| b  |


|   |expr          |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colOrderStats | 0.9885961| 1.230562| 1.107235| 1.093748| 1.053208| 1.686983|   100| b  |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799461 42.7    1442291 77.1  1442291  77.1
Vcells 1279195  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799454 42.7    1442291 77.1  1442291  77.1
Vcells 1289301  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  | 0.292951| 0.3920765| 0.7083507| 0.4088215| 0.4669500| 12.372032|   100|a   |
|3  |rowQ(t(X))     | 0.418061| 0.6228570| 0.6608397| 0.6601970| 0.6998475|  0.933129|   100|a   |
|2  |apply+quantile | 2.670041| 4.0612640| 6.0758007| 4.2675995| 4.7214595| 52.038447|   100| b  |


|   |expr           |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  | 1.000000|  1.000000| 1.0000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|3  |rowQ(t(X))     | 1.427068|  1.588611| 0.9329273|  1.614878|  1.498763| 0.0754225|   100|a   |
|2  |apply+quantile | 9.114292| 10.358346| 8.5773904| 10.438784| 10.111274| 4.2061358|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowOrderStats  | 0.386110| 0.4323045| 0.5134139| 0.4642555| 0.4906245|  1.569458|   100|a   |
|3  |rowQ           | 0.506600| 0.5681930| 1.0200940| 0.6018765| 0.6432590| 23.279700|   100|a   |
|2  |apply+quantile | 3.709801| 4.2470045| 5.2022326| 4.4837505| 4.8115390| 21.085463|   100| b  |


|   |expr           |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |rowOrderStats  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|3  |rowQ           | 1.312061| 1.314335|  1.986884| 1.296434| 1.311103| 14.83296|   100|a   |
|2  |apply+quantile | 9.608145| 9.824104| 10.132629| 9.657937| 9.806968| 13.43487|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colOrderStats | 292.951| 392.0765| 708.3507| 408.8215| 466.9500| 12372.032|   100|a   |
|rowOrderStats | 386.110| 432.3045| 513.4139| 464.2555| 490.6245|  1569.458|   100|a   |


|expr          |      min|       lq|      mean|   median|     uq|       max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|------:|---------:|-----:|:---|
|colOrderStats | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000| 1.0000000|   100|a   |
|rowOrderStats | 1.318002| 1.102602| 0.7248019| 1.135595| 1.0507| 0.1268553|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799491 42.7    1442291 77.1  1442291  77.1
Vcells 1280322  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799484 42.7    1442291 77.1  1442291  77.1
Vcells 1290428  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|      median|          uq|        max| neval|cld |
|:--|:--------------|----------:|-----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|1  |colOrderStats  |   0.306424|   0.3214375|   0.3694565|   0.3483840|   0.4074745|   0.532777|   100|a   |
|3  |rowQ(t(X))     |   0.432304|   0.5183415|   0.5778821|   0.5472125|   0.6605820|   0.859218|   100|a   |
|2  |apply+quantile | 195.241663| 216.2020160| 243.5490060| 232.8626255| 254.2558580| 455.811534|   100| b  |


|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|3  |rowQ(t(X))     |   1.410803|   1.612573|   1.564141|   1.570717|   1.621162|   1.612716|   100|a   |
|2  |apply+quantile | 637.161786| 672.609811| 659.208810| 668.407922| 623.979802| 855.539060|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|        mean|      median|          uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|1  |rowOrderStats  |   0.307964|   0.319320|   0.3692410|   0.3462670|   0.4105545|   0.714860|   100|a   |
|3  |rowQ           |   0.395734|   0.411709|   0.4881609|   0.4704145|   0.5452885|   0.676365|   100|a   |
|2  |apply+quantile | 183.419730| 206.563541| 226.7396882| 221.3455765| 242.8935605| 367.965836|   100| b  |


|   |expr           |        min|        lq|       mean|     median|         uq|         max| neval|cld |
|:--|:--------------|----------:|---------:|----------:|----------:|----------:|-----------:|-----:|:---|
|1  |rowOrderStats  |   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|   1.0000000|   100|a   |
|3  |rowQ           |   1.285001|   1.28933|   1.322066|   1.358531|   1.328176|   0.9461503|   100|a   |
|2  |apply+quantile | 595.588218| 646.88570| 614.069707| 639.233818| 591.623184| 514.7383208|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowOrderStats | 307.964| 319.3200| 369.2410| 346.267| 410.5545| 714.860|   100|a   |
|1  |colOrderStats | 306.424| 321.4375| 369.4565| 348.384| 407.4745| 532.777|   100|a   |


|   |expr          |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colOrderStats | 0.9949994| 1.006631| 1.000584| 1.006114| 0.992498| 0.7452886|   100|a   |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799535 42.7    1442291 77.1  1442291  77.1
Vcells 1280354  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799528 42.7    1442291 77.1  1442291  77.1
Vcells 1380460 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colOrderStats  |   3.334856|   3.361418|   3.651816|   3.383167|   3.690746|   4.989772|   100|a   |
|3  |rowQ(t(X))     |   4.750331|   4.864278|   6.886860|   5.040779|   5.805490| 143.119297|   100|a   |
|2  |apply+quantile | 199.540058| 215.683867| 232.536581| 224.473133| 235.713209| 450.488392|   100| b  |


|   |expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowQ(t(X))     |  1.424449|  1.447091|  1.885873|  1.489958|  1.572985| 28.68253|   100|a   |
|2  |apply+quantile | 59.834685| 64.164548| 63.676979| 66.349991| 63.866007| 90.28236|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowOrderStats  |   3.500386|   3.526178|   3.810774|   3.553702|   3.940003|   5.425540|   100|a   |
|3  |rowQ           |   4.310714|   4.361913|   4.822148|   4.418117|   5.317368|   6.526123|   100|a   |
|2  |apply+quantile | 196.963562| 221.446627| 249.273543| 242.087467| 270.733615| 447.662061|   100| b  |


|   |expr           |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowQ           |  1.231497|  1.237009|  1.265399|  1.243243|  1.349585|  1.202852|   100|a   |
|2  |apply+quantile | 56.269098| 62.800751| 65.412830| 68.122613| 68.714054| 82.510139|   100| b  |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 3.334856| 3.361418| 3.651816| 3.383167| 3.690746| 4.989772|   100|a   |
|rowOrderStats | 3.500386| 3.526178| 3.810774| 3.553702| 3.940003| 5.425540|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowOrderStats | 1.049636| 1.049015| 1.043529| 1.050407| 1.067536| 1.087332|   100| b  |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799566 42.8    1442291 77.1  1442291  77.1
Vcells 1281707  9.8    2742208 21.0 42431529 323.8
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  799559 42.8    1442291 77.1  1442291  77.1
Vcells 1381813 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colOrderStats  |  3.474210|  4.260285|  4.851166|  4.789597|  5.169739|  10.36065|   100|a   |
|3  |rowQ(t(X))     |  4.918556|  7.045426|  8.353996|  7.544712|  8.393342|  19.52525|   100|a   |
|2  |apply+quantile | 28.036189| 38.339095| 47.023068| 42.440585| 47.076007| 229.12261|   100| b  |


|   |expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |rowQ(t(X))     | 1.415734| 1.653745| 1.722059| 1.575229| 1.623552|  1.884558|   100|a   |
|2  |apply+quantile | 8.069803| 8.999185| 9.693147| 8.860994| 9.106071| 22.114696|   100| b  |
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowOrderStats  |  3.667071|  3.870327|  4.523089|  4.532640|  4.956282|   5.782008|   100|a   |
|3  |rowQ           |  4.431590|  4.901426|  7.519547|  5.939261|  6.662397| 148.226095|   100| b  |
|2  |apply+quantile | 28.168614| 34.614473| 38.046349| 37.733562| 41.193527|  48.829472|   100|  c |


|   |expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |rowQ           | 1.208482| 1.266411| 1.662480| 1.310332| 1.344233| 25.635747|   100| b  |
|2  |apply+quantile | 7.681502| 8.943553| 8.411585| 8.324853| 8.311378|  8.445072|   100|  c |
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowOrderStats | 3.667071| 3.870327| 4.523089| 4.532640| 4.956282|  5.782008|   100|a   |
|1  |colOrderStats | 3.474210| 4.260285| 4.851166| 4.789597| 5.169739| 10.360649|   100| b  |


|   |expr          |       min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |colOrderStats | 0.9474073| 1.100756| 1.072534| 1.05669| 1.043068| 1.791877|   100| b  |
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
Total processing time was 4.49 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colOrderStats')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:24:56 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



