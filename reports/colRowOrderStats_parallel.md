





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
Ncells  773091 41.3    1442291 77.1  1442291  77.1
Vcells 1103109  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771744 41.3    1442291 77.1  1442291  77.1
Vcells 1099441  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats              | 0.005111| 0.0052440| 0.0053852| 0.0053500| 0.005468| 0.006294|
|2  |colOrderStats(mc.cores=2L) | 0.005124| 0.0053685| 0.0058377| 0.0054865| 0.005605| 0.034659|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 1.002544| 1.023741| 1.084025| 1.025514| 1.025055| 5.506673|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |     min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.00501| 0.0053165| 0.0055190| 0.0054760| 0.0056365| 0.008027|
|2  |rowOrderStats(mc.cores=2L) | 0.00513| 0.0054050| 0.0060214| 0.0055725| 0.0057975| 0.031340|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.023952| 1.016646| 1.091033| 1.017622| 1.028564| 3.904323|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|   max|
|:--|:-------------|-----:|------:|-------:|------:|------:|-----:|
|1  |colOrderStats | 5.111| 5.2440| 5.38517|  5.350| 5.4680| 6.294|
|2  |rowOrderStats | 5.010| 5.3165| 5.51900|  5.476| 5.6365| 8.027|


|   |expr          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 0.9802387| 1.013825| 1.024852| 1.023551| 1.030816| 1.275342|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771805 41.3    1442291 77.1  1442291  77.1
Vcells 1100465  8.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771798 41.3    1442291 77.1  1442291  77.1
Vcells 1105507  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.145258| 0.1458730| 0.1474658| 0.1462675| 0.1467405| 0.176357|
|2  |colOrderStats(mc.cores=2L) | 0.145428| 0.1459235| 0.1471390| 0.1462880| 0.1468425| 0.179053|


|   |expr                       |     min|       lq|      mean|  median|       uq|      max|
|:--|:--------------------------|-------:|--------:|---------:|-------:|--------:|--------:|
|1  |colOrderStats              | 1.00000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 1.00117| 1.000346| 0.9977834| 1.00014| 1.000695| 1.015287|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats              | 0.146317| 0.147044| 0.1476857| 0.147549| 0.1480575| 0.152944|
|2  |rowOrderStats(mc.cores=2L) | 0.146564| 0.147341| 0.1486268| 0.147678| 0.1484550| 0.179183|


|   |expr                       |      min|      lq|     mean|   median|       uq|     max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |rowOrderStats              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats(mc.cores=2L) | 1.001688| 1.00202| 1.006372| 1.000874| 1.002685| 1.17156|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 145.258| 145.873| 147.4658| 146.2675| 146.7405| 176.357|
|2  |rowOrderStats | 146.317| 147.044| 147.6857| 147.5490| 148.0575| 152.944|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.007291| 1.008028| 1.001491| 1.008761| 1.008975| 0.8672409|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771840 41.3    1442291 77.1  1442291  77.1
Vcells 1100950  8.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771833 41.3    1442291 77.1  1442291  77.1
Vcells 1105992  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 0.134204| 0.1348970| 0.1355133| 0.1352085| 0.135605| 0.148617|
|1  |colOrderStats              | 0.134199| 0.1348185| 0.1357764| 0.1352210| 0.135500| 0.163486|


|   |expr                       |       min|        lq|     mean|   median|        uq|      max|
|:--|:--------------------------|---------:|---------:|--------:|--------:|---------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colOrderStats              | 0.9999627| 0.9994181| 1.001941| 1.000092| 0.9992257| 1.100049|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.137419| 0.1381535| 0.1394701| 0.1384355| 0.1389055| 0.171031|
|2  |rowOrderStats(mc.cores=2L) | 0.137345| 0.1380860| 0.1389430| 0.1385275| 0.1390285| 0.168484|


|   |expr                       |       min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 0.9994615| 0.9995114| 0.9962202| 1.000665| 1.000886| 0.985108|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 134.199| 134.8185| 135.7764| 135.2210| 135.5000| 163.486|
|2  |rowOrderStats | 137.419| 138.1535| 139.4701| 138.4355| 138.9055| 171.031|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.023994| 1.024737| 1.027205| 1.023772| 1.025133| 1.046151|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771875 41.3    1442291 77.1  1442291  77.1
Vcells 1101276  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771868 41.3    1442291 77.1  1442291  77.1
Vcells 1106318  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats              | 0.136592| 0.1374395| 0.1384490| 0.137909| 0.1384905| 0.172692|
|2  |colOrderStats(mc.cores=2L) | 0.136674| 0.1376440| 0.1388272| 0.138038| 0.1390405| 0.168936|


|   |expr                       |    min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats              | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(mc.cores=2L) | 1.0006| 1.001488| 1.002732| 1.000935| 1.003971| 0.9782503|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats              | 0.143813| 0.144801| 0.1454811| 0.1451085| 0.145688| 0.151091|
|2  |rowOrderStats(mc.cores=2L) | 0.143818| 0.144814| 0.1458764| 0.1452470| 0.145957| 0.181376|


|   |expr                       |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.000035| 1.00009| 1.002718| 1.000954| 1.001846| 1.200442|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+10x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 136.592| 137.4395| 138.4490| 137.9090| 138.4905| 172.692|
|2  |rowOrderStats | 143.813| 144.8010| 145.4811| 145.1085| 145.6880| 151.091|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.052866| 1.053562| 1.050792| 1.052205| 1.051971| 0.874916|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771912 41.3    1442291 77.1  1442291  77.1
Vcells 1102222  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771905 41.3    1442291 77.1  1442291  77.1
Vcells 1152264  8.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.429654| 1.433911| 1.482476| 1.436397| 1.521775| 1.861581|
|1  |colOrderStats              | 1.431086| 1.434211| 1.502168| 1.471630| 1.567344| 1.628873|


|   |expr                       |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats              | 1.001002| 1.00021| 1.013283| 1.024528| 1.029945| 0.8749944|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.447782| 1.450205| 1.459427| 1.45165| 1.456017| 1.513767|
|1  |rowOrderStats              | 1.446977| 1.449908| 1.461485| 1.45185| 1.458270| 1.549131|


|   |expr                       |      min|        lq|    mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|-------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |rowOrderStats              | 0.999444| 0.9997952| 1.00141| 1.000137| 1.001547| 1.023362|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+100x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowOrderStats | 1.446977| 1.449908| 1.461485| 1.45185| 1.458270| 1.549131|
|1  |colOrderStats | 1.431086| 1.434211| 1.502168| 1.47163| 1.567344| 1.628873|


|   |expr          |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9890178| 0.9891741| 1.027837| 1.013624| 1.074797| 1.051475|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771950 41.3    1442291 77.1  1442291  77.1
Vcells 1102797  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771943 41.3    1442291 77.1  1442291  77.1
Vcells 1152839  8.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.387622| 1.391660| 1.422679| 1.394279| 1.432977| 1.565264|
|1  |colOrderStats              | 1.388700| 1.391822| 1.428178| 1.428382| 1.433915| 1.536247|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colOrderStats(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats              | 1.000777| 1.000117| 1.003865| 1.024459| 1.000655| 0.9814619|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.432953| 1.435407| 1.450349| 1.436923| 1.439039| 1.701114|
|2  |rowOrderStats(mc.cores=2L) | 1.432049| 1.435686| 1.458388| 1.437658| 1.444840| 1.663980|


|   |expr                       |       min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(mc.cores=2L) | 0.9993691| 1.000195| 1.005543| 1.000511| 1.004031| 0.9781708|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on integer+1000x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.388700| 1.391822| 1.428178| 1.428382| 1.433915| 1.536247|
|2  |rowOrderStats | 1.432953| 1.435407| 1.450349| 1.436923| 1.439039| 1.701114|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.031867| 1.031314| 1.015524| 1.005979| 1.003573| 1.107318|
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
Ncells  771994 41.3    1442291 77.1  1442291  77.1
Vcells 1218547  9.3    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771978 41.3    1442291 77.1  1442291  77.1
Vcells 1218674  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|     max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|-------:|
|1  |colOrderStats              | 0.006837| 0.0069845| 0.0071288| 0.0071020| 0.007241| 0.00785|
|2  |colOrderStats(mc.cores=2L) | 0.006851| 0.0070695| 0.0075074| 0.0071855| 0.007349| 0.03171|


|   |expr                       |      min|      lq|     mean|   median|       uq|     max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colOrderStats(mc.cores=2L) | 1.002048| 1.01217| 1.053104| 1.011757| 1.014915| 4.03949|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |     min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.00678| 0.0069745| 0.0072216| 0.0070625| 0.0072785| 0.012142|
|2  |rowOrderStats(mc.cores=2L) | 0.00693| 0.0071030| 0.0075328| 0.0072475| 0.0074120| 0.032642|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.022124| 1.018424| 1.043094| 1.026195| 1.018342| 2.688354|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowOrderStats | 6.780| 6.9745| 7.22162| 7.0625| 7.2785| 12.142|
|1  |colOrderStats | 6.837| 6.9845| 7.12885| 7.1020| 7.2410|  7.850|


|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colOrderStats | 1.008407| 1.001434| 0.9871539| 1.005593| 0.9948478| 0.6465162|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772021 41.3    1442291 77.1  1442291  77.1
Vcells 1219348  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772014 41.3    1442291 77.1  1442291  77.1
Vcells 1229390  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.378362| 0.3791570| 0.3808936| 0.3794315| 0.3798575| 0.407815|
|2  |colOrderStats(mc.cores=2L) | 0.378476| 0.3792105| 0.3819004| 0.3796220| 0.3803060| 0.413415|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 1.000301| 1.000141| 1.002643| 1.000502| 1.001181| 1.013732|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats              | 0.390252| 0.4143275| 0.4136142| 0.4147365| 0.4155255| 0.437813|
|2  |rowOrderStats(mc.cores=2L) | 0.390136| 0.4144570| 0.4124883| 0.4148785| 0.4152985| 0.443264|


|   |expr                       |       min|       lq|      mean|   median|        uq|     max|
|:--|:--------------------------|---------:|--------:|---------:|--------:|---------:|-------:|
|1  |rowOrderStats              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.00000|
|2  |rowOrderStats(mc.cores=2L) | 0.9997028| 1.000313| 0.9972778| 1.000342| 0.9994537| 1.01245|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 378.362| 379.1570| 380.8936| 379.4315| 379.8575| 407.815|
|2  |rowOrderStats | 390.252| 414.3275| 413.6142| 414.7365| 415.5255| 437.813|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.031425| 1.09276| 1.085905| 1.093047| 1.093898| 1.073558|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772056 41.3    1442291 77.1  1442291  77.1
Vcells 1219371  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772049 41.3    1442291 77.1  1442291  77.1
Vcells 1229413  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.339027| 0.3662295| 0.3705747| 0.3726480| 0.3827665| 0.475696|
|2  |colOrderStats(mc.cores=2L) | 0.339476| 0.3707580| 0.3709308| 0.3727575| 0.3828790| 0.495754|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 1.001324| 1.012365| 1.000961| 1.000294| 1.000294| 1.042166|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 0.345266| 0.3459295| 0.3468565| 0.3463855| 0.3469465| 0.370109|
|1  |rowOrderStats              | 0.345172| 0.3460740| 0.3486327| 0.3464050| 0.3474755| 0.395735|


|   |expr                       |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats(mc.cores=2L) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowOrderStats              | 0.9997277| 1.000418| 1.005121| 1.000056| 1.001525| 1.069239|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x10 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowOrderStats | 345.172| 346.0740| 348.6327| 346.405| 347.4755| 395.735|
|1  |colOrderStats | 339.027| 366.2295| 370.5747| 372.648| 382.7665| 475.696|


|   |expr          |       min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9821973| 1.05824| 1.062937| 1.075758| 1.101564| 1.202057|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772082 41.3    1442291 77.1  1442291  77.1
Vcells 1220332  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772084 41.3    1442291 77.1  1442291  77.1
Vcells 1230389  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats              | 0.332396| 0.333221| 0.3350250| 0.3336500| 0.3341015| 0.373223|
|2  |colOrderStats(mc.cores=2L) | 0.332624| 0.333464| 0.3354173| 0.3337705| 0.3343405| 0.380225|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 1.000686| 1.000729| 1.001171| 1.000361| 1.000715| 1.018761|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats              | 0.335692| 0.355351| 0.3619938| 0.3611275| 0.377113| 0.383648|
|2  |rowOrderStats(mc.cores=2L) | 0.336013| 0.355157| 0.3622468| 0.3622490| 0.369567| 0.409281|


|   |expr                       |      min|        lq|     mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.000956| 0.9994541| 1.000699| 1.003106| 0.9799901| 1.066814|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+10x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 332.396| 333.221| 335.0250| 333.6500| 334.1015| 373.223|
|2  |rowOrderStats | 335.692| 355.351| 361.9938| 361.1275| 377.1130| 383.648|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.009916| 1.066412| 1.080498| 1.082354| 1.128738| 1.027932|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772128 41.3    1442291 77.1  1442291  77.1
Vcells 1220372  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772121 41.3    1442291 77.1  1442291  77.1
Vcells 1320414 10.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats              | 3.698788| 3.701145| 3.779931| 3.703692| 3.807541| 4.299717|
|2  |colOrderStats(mc.cores=2L) | 3.698038| 3.701687| 3.782275| 3.704203| 3.808130| 4.323774|


|   |expr                       |       min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats              | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(mc.cores=2L) | 0.9997972| 1.000146| 1.00062| 1.000138| 1.000155| 1.005595|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 3.717400| 3.721068| 3.763754| 3.722255| 3.743879| 4.190946|
|2  |rowOrderStats(mc.cores=2L) | 3.717944| 3.721112| 3.768701| 3.722591| 3.740144| 4.493929|


|   |expr                       |      min|       lq|     mean|  median|        uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|---------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.000146| 1.000012| 1.001314| 1.00009| 0.9990025| 1.072295|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+100x1000 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 3.698788| 3.701145| 3.779931| 3.703692| 3.807541| 4.299717|
|2  |rowOrderStats | 3.717400| 3.721068| 3.763754| 3.722255| 3.743879| 4.190946|


|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowOrderStats | 1.005032| 1.005383| 0.9957204| 1.005012| 0.9832799| 0.9747028|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772166 41.3    1442291 77.1  1442291  77.1
Vcells 1221611  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `colOrderStats(mc.cores=2L)` = colOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772159 41.3    1442291 77.1  1442291  77.1
Vcells 1321653 10.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `rowOrderStats(mc.cores=2L)` = rowOrderStats(X, 
+     which = which, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```


_Table: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 3.836252| 3.839923| 3.924760| 3.842590| 3.953373| 4.348844|
|1  |colOrderStats              | 3.836226| 3.839384| 3.950901| 3.843922| 4.000009| 4.473923|


|   |expr                       |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |colOrderStats(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats              | 0.9999932| 0.9998595| 1.006661| 1.000347| 1.011796| 1.028761|
_Table: Benchmarking of rowOrderStats() and rowOrderStats(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 3.886967| 3.890776| 3.988185| 3.913518| 4.025645| 4.431331|
|2  |rowOrderStats(mc.cores=2L) | 3.887856| 3.891911| 4.002250| 3.923154| 4.025666| 4.631604|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(mc.cores=2L) | 1.000229| 1.000292| 1.003527| 1.002462| 1.000005| 1.045195|
_Figure: Benchmarking of colOrderStats() and colOrderStats(mc.cores=2L)() on double+1000x100 data  as well as rowOrderStats() and rowOrderStats(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 3.836226| 3.839384| 3.950901| 3.843922| 4.000009| 4.473923|
|2  |rowOrderStats | 3.886967| 3.890776| 3.988185| 3.913518| 4.025645| 4.431331|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.013227| 1.013385| 1.009437| 1.018106| 1.006409| 0.9904799|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
Total processing time was 13.04 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:48:29 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



