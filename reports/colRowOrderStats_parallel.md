





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks on multicore processing

This report benchmark the performance of colOrderStats() and rowOrderStats() on multicore processing.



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
Ncells  773262 41.3    1442291 77.1  1442291  77.1
Vcells 1103753  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771702 41.3    1442291 77.1  1442291  77.1
Vcells 1099429  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats              | 0.006220| 0.0069165| 0.0083280| 0.009002| 0.0093910| 0.021609|
|2  |colOrderStats(mc.cores=2L) | 0.016757| 0.0178145| 0.0242437| 0.019685| 0.0208275| 0.192175|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 2.694051| 2.575652| 2.911085| 2.186736| 2.217815| 8.893285|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats              | 0.006252| 0.0068370| 0.0081868| 0.0082710| 0.009409| 0.013737|
|2  |rowOrderStats(mc.cores=2L) | 0.016849| 0.0196795| 0.0240241| 0.0219025| 0.024183| 0.091869|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 2.694978| 2.878382| 2.934475| 2.648108| 2.570199| 6.687705|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowOrderStats | 6.252| 6.8370| 8.18683|  8.271| 9.409| 13.737|
|1  |colOrderStats | 6.220| 6.9165| 8.32805|  9.002| 9.391| 21.609|


|   |expr          |       min|       lq|    mean|   median|        uq|      max|
|:--|:-------------|---------:|--------:|-------:|--------:|---------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|1  |colOrderStats | 0.9948816| 1.011628| 1.01725| 1.088381| 0.9980869| 1.573051|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771763 41.3    1442291 77.1  1442291  77.1
Vcells 1100453  8.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771756 41.3    1442291 77.1  1442291  77.1
Vcells 1105495  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.149937| 0.1621795| 0.1788176| 0.1706365| 0.1995985| 0.221931|
|2  |colOrderStats(mc.cores=2L) | 0.114746| 0.1620170| 0.1940356| 0.1943885| 0.2253480| 0.407716|


|   |expr                       |       min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colOrderStats(mc.cores=2L) | 0.7652948| 0.998998| 1.085104| 1.139196| 1.129007| 1.83713|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats              | 0.152606| 0.1669065| 0.1866950| 0.1919635| 0.203396| 0.222133|
|2  |rowOrderStats(mc.cores=2L) | 0.120864| 0.1833155| 0.2147143| 0.2093080| 0.238513| 0.361325|


|   |expr                       |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 0.7920003| 1.098313| 1.150081| 1.090353| 1.172653| 1.626616|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 149.937| 162.1795| 178.8176| 170.6365| 199.5985| 221.931|
|2  |rowOrderStats | 152.606| 166.9065| 186.6950| 191.9635| 203.3960| 222.133|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats | 1.017801| 1.029147| 1.044053| 1.124985| 1.019026| 1.00091|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771798 41.3    1442291 77.1  1442291  77.1
Vcells 1100940  8.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771791 41.3    1442291 77.1  1442291  77.1
Vcells 1105982  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.140413| 0.154251| 0.1730339| 0.1661145| 0.1922635| 0.216754|
|2  |colOrderStats(mc.cores=2L) | 0.130755| 0.173270| 0.2014303| 0.1967155| 0.2238480| 0.398980|


|   |expr                       |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 0.9312172| 1.123299| 1.164109| 1.184216| 1.164277| 1.840704|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats              | 0.145027| 0.160760| 0.1751113| 0.167023| 0.1922910| 0.217114|
|2  |rowOrderStats(mc.cores=2L) | 0.124591| 0.162218| 0.1947698| 0.187297| 0.2121635| 0.413170|


|   |expr                       |       min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats(mc.cores=2L) | 0.8590883| 1.009069| 1.112263| 1.121385| 1.103346| 1.90301|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 140.413| 154.251| 173.0339| 166.1145| 192.2635| 216.754|
|2  |rowOrderStats | 145.027| 160.760| 175.1113| 167.0230| 192.2910| 217.114|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.03286| 1.042198| 1.012006| 1.005469| 1.000143| 1.001661|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771833 41.3    1442291 77.1  1442291  77.1
Vcells 1101265  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771826 41.3    1442291 77.1  1442291  77.1
Vcells 1106307  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats              | 0.142881| 0.1533985| 0.1715582| 0.1607235| 0.192735| 0.203659|
|2  |colOrderStats(mc.cores=2L) | 0.095290| 0.1702560| 0.2028136| 0.1989065| 0.231647| 0.454772|


|   |expr                       |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 0.6669186| 1.109894| 1.182186| 1.237569| 1.201894| 2.233007|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 0.092841| 0.1122035| 0.1619218| 0.1468165| 0.202381| 0.359322|
|1  |rowOrderStats              | 0.144913| 0.1550480| 0.2130374| 0.1692820| 0.270714| 0.357962|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowOrderStats              | 1.560873| 1.381846| 1.315681| 1.153018| 1.337645| 0.9962151|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colOrderStats | 142.881| 153.3985| 171.5582| 160.7235| 192.735| 203.659|
|2  |rowOrderStats | 144.913| 155.0480| 213.0374| 169.2820| 270.714| 357.962|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.014222| 1.010753| 1.241779| 1.05325| 1.404592| 1.757654|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771870 41.3    1442291 77.1  1442291  77.1
Vcells 1102209  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771863 41.3    1442291 77.1  1442291  77.1
Vcells 1152251  8.8    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|---------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.880225| 0.955655| 1.167786| 0.9941865| 1.257519| 3.331461|
|1  |colOrderStats              | 1.573650| 1.684986| 1.868670| 1.7663445| 1.959431| 2.770718|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats              | 1.787781| 1.763175| 1.600182| 1.776673| 1.558172| 0.8316826|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 0.828913| 0.877689| 0.9390684| 0.9025315| 0.9296825| 1.789457|
|1  |rowOrderStats              | 1.444757| 1.499810| 1.6908118| 1.5475870| 1.5971480| 3.264347|


|   |expr                       |      min|       lq|    mean|   median|      uq|      max|
|:--|:--------------------------|--------:|--------:|-------:|--------:|-------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000000|
|1  |rowOrderStats              | 1.742954| 1.708817| 1.80052| 1.714718| 1.71795| 1.824211|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.444757| 1.499810| 1.690812| 1.547587| 1.597148| 3.264347|
|1  |colOrderStats | 1.573650| 1.684986| 1.868670| 1.766344| 1.959431| 2.770718|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats | 1.089214| 1.123467| 1.105191| 1.141354| 1.226831| 0.8487817|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771908 41.3    1442291 77.1  1442291  77.1
Vcells 1102786  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771901 41.3    1442291 77.1  1442291  77.1
Vcells 1152828  8.8    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.844546| 0.884232| 1.118880| 0.921956| 1.327215| 3.283571|
|1  |colOrderStats              | 1.402448| 1.457467| 1.659472| 1.511095| 1.833147| 2.684334|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats              | 1.660594| 1.648286| 1.483154| 1.639009| 1.381198| 0.8175045|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 0.900130| 0.9953565| 1.339896| 1.116756| 1.565387| 3.393686|
|1  |rowOrderStats              | 1.571797| 1.5801150| 1.678126| 1.622610| 1.640148| 2.524408|


|   |expr                       |      min|       lq|    mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |rowOrderStats              | 1.746189| 1.587487| 1.25243| 1.452967| 1.047759| 0.7438543|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.402448| 1.457467| 1.659472| 1.511095| 1.833147| 2.684334|
|2  |rowOrderStats | 1.571797| 1.580115| 1.678126| 1.622610| 1.640148| 2.524408|


|   |expr          |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowOrderStats | 1.120752| 1.084151| 1.011241| 1.073798| 0.8947171| 0.9404225|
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
Ncells  771952 41.3    1442291 77.1  1442291  77.1
Vcells 1218535  9.3    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771936 41.3    1442291 77.1  1442291  77.1
Vcells 1218662  9.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats              | 0.008078| 0.0087635| 0.0103204| 0.0101355| 0.011288| 0.039274|
|2  |colOrderStats(mc.cores=2L) | 0.017911| 0.0188260| 0.0288277| 0.0204545| 0.021377| 0.193312|


|   |expr                       |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 2.217257| 2.148228| 2.79328| 2.018105| 1.893781| 4.922137|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 0.008095| 0.0087900| 0.0101915| 0.010915| 0.011332| 0.017432|
|2  |rowOrderStats(mc.cores=2L) | 0.017746| 0.0199095| 0.0243019| 0.021115| 0.027104| 0.090048|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 2.192217| 2.265017| 2.384521| 1.934494| 2.391811| 5.165672|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean|  median|     uq|    max|
|:--|:-------------|-----:|------:|--------:|-------:|------:|------:|
|1  |colOrderStats | 8.078| 8.7635| 10.32037| 10.1355| 11.288| 39.274|
|2  |rowOrderStats | 8.095| 8.7900| 10.19153| 10.9150| 11.332| 17.432|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.002104| 1.003024| 0.987516| 1.076908| 1.003898| 0.443856|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771979 41.3    1442291 77.1  1442291  77.1
Vcells 1219339  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771972 41.3    1442291 77.1  1442291  77.1
Vcells 1229381  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.269748| 0.2957605| 0.3285444| 0.313836| 0.3349310| 0.561842|
|1  |colOrderStats              | 0.389577| 0.4792805| 0.5039968| 0.505892| 0.5459235| 0.895668|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats              | 1.444226| 1.620502| 1.534029| 1.611963| 1.629958| 1.594164|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 0.252746| 0.2734110| 0.3054151| 0.2843350| 0.3015085| 0.888824|
|1  |rowOrderStats              | 0.391003| 0.4151615| 0.4818463| 0.4181325| 0.4322735| 0.879686|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowOrderStats              | 1.547019| 1.518452| 1.577677| 1.470563| 1.433703| 0.989719|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 391.003| 415.1615| 481.8463| 418.1325| 432.2735| 879.686|
|1  |colOrderStats | 389.577| 479.2805| 503.9968| 505.8920| 545.9235| 895.668|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.996353| 1.154443| 1.04597| 1.209884| 1.262912| 1.018168|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772014 41.3    1442291 77.1  1442291  77.1
Vcells 1219362  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772007 41.3    1442291 77.1  1442291  77.1
Vcells 1229404  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.315529| 0.3664575| 0.4080649| 0.3924010| 0.424809| 0.704981|
|1  |colOrderStats              | 0.342423| 0.5119265| 0.6001484| 0.6396735| 0.693688| 0.801078|


|   |expr                       |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats              | 1.085235| 1.39696| 1.470718| 1.630153| 1.632941| 1.136311|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.376569| 0.396091| 0.4108121| 0.4035365| 0.4317725| 0.446124|
|2  |rowOrderStats(mc.cores=2L) | 0.284031| 0.371835| 0.4275514| 0.4180580| 0.4750055| 0.834713|


|   |expr                       |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 0.7542602| 0.9387615| 1.040747| 1.035986| 1.100129| 1.871034|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 376.569| 396.0910| 410.8121| 403.5365| 431.7725| 446.124|
|1  |colOrderStats | 342.423| 511.9265| 600.1484| 639.6735| 693.6880| 801.078|


|   |expr          |       min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colOrderStats | 0.9093234| 1.292447| 1.460883| 1.585169| 1.606605| 1.79564|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772049 41.3    1442291 77.1  1442291  77.1
Vcells 1220334  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772042 41.3    1442291 77.1  1442291  77.1
Vcells 1230376  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.216494| 0.235512| 0.2625272| 0.252481| 0.2665290| 0.498100|
|1  |colOrderStats              | 0.343792| 0.361786| 0.3679638| 0.367125| 0.3759145| 0.402057|


|   |expr                       |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colOrderStats              | 1.587998| 1.536168| 1.401622| 1.45407| 1.410408| 0.8071813|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.338061| 0.390540| 0.4007219| 0.4021115| 0.4189145| 0.436206|
|2  |rowOrderStats(mc.cores=2L) | 0.323900| 0.378908| 0.4354523| 0.4166460| 0.4561425| 0.817414|


|   |expr                       |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 0.9581111| 0.9702156| 1.086669| 1.036145| 1.088868| 1.873917|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 343.792| 361.786| 367.9638| 367.1250| 375.9145| 402.057|
|2  |rowOrderStats | 338.061| 390.540| 400.7219| 402.1115| 418.9145| 436.206|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 0.98333| 1.079478| 1.089025| 1.095299| 1.114388| 1.084936|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772086 41.3    1442291 77.1  1442291  77.1
Vcells 1220359  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772079 41.3    1442291 77.1  1442291  77.1
Vcells 1320401 10.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 2.118789| 2.215441| 2.393368| 2.278596| 2.363262| 4.821412|
|1  |colOrderStats              | 3.713070| 3.814771| 4.260151| 3.937956| 4.312464| 7.333151|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats              | 1.752449| 1.721901| 1.779982| 1.728238| 1.824794| 1.520955|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 2.136703| 2.171343| 2.513520| 2.233652| 2.734488| 3.985547|
|1  |rowOrderStats              | 3.714079| 3.789622| 3.995685| 3.858922| 3.973195| 6.059346|


|   |expr                       |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |rowOrderStats              | 1.738229| 1.745289| 1.589677| 1.727629| 1.452994| 1.52033|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 3.714079| 3.789622| 3.995685| 3.858922| 3.973195| 6.059346|
|1  |colOrderStats | 3.713070| 3.814771| 4.260151| 3.937956| 4.312464| 7.333151|


|   |expr          |       min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colOrderStats | 0.9997283| 1.006636| 1.066188| 1.020481| 1.08539| 1.210222|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772124 41.3    1442291 77.1  1442291  77.1
Vcells 1221598  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772117 41.3    1442291 77.1  1442291  77.1
Vcells 1321640 10.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 2.197389| 2.349085| 2.719575| 2.540157| 2.778773| 4.758667|
|1  |colOrderStats              | 3.840820| 4.088284| 5.182568| 4.459666| 6.156602| 8.674281|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats              | 1.747902| 1.740373| 1.905654| 1.755666| 2.215583| 1.822838|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 2.232427| 2.261071| 2.524706| 2.300808| 2.549365| 5.154228|
|1  |rowOrderStats              | 3.894480| 3.978077| 4.495361| 4.045490| 4.441818| 8.741010|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowOrderStats              | 1.744505| 1.759377| 1.780549| 1.758291| 1.742323| 1.695891|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 3.89448| 3.978077| 4.495361| 4.045490| 4.441818| 8.741010|
|1  |colOrderStats | 3.84082| 4.088284| 5.182568| 4.459666| 6.156602| 8.674281|


|   |expr          |       min|       lq|    mean|  median|       uq|      max|
|:--|:-------------|---------:|--------:|-------:|-------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9862215| 1.027704| 1.15287| 1.10238| 1.386054| 0.992366|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




## Appendix

### Session information
```r
R version 3.2.1 RC (2015-06-10 r68509)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 14.04.3 LTS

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
Total processing time was 12.75 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowOrderStats_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:17:46 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



