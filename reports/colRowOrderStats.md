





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
Ncells  771959 41.3    1442291 77.1  1168576  62.5
Vcells 1101984  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771170 41.2    1442291 77.1  1442291  77.1
Vcells 1100075  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.006000| 0.0072085| 0.0104670| 0.0107085| 0.011634| 0.080670|
|3  |rowQ(t(X))     | 0.028714| 0.0333855| 0.0375242| 0.0378960| 0.039996| 0.091355|
|2  |apply+quantile | 0.980587| 0.9971430| 1.0301843| 1.0079625| 1.023259| 2.442567|


|   |expr           |        min|         lq|     mean|    median|        uq|       max|
|:--|:--------------|----------:|----------:|--------:|---------:|---------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |   4.785667|   4.631407|  3.58498|  3.538871|  3.437855|  1.132453|
|2  |apply+quantile | 163.431167| 138.328778| 98.42164| 94.127329| 87.954229| 30.278505|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 0.005450| 0.0081235| 0.0112634| 0.011141| 0.0121945| 0.077529|
|3  |rowQ           | 0.022568| 0.0270645| 0.0312170| 0.031319| 0.0341800| 0.072026|
|2  |apply+quantile | 0.975296| 1.0042050| 1.0744356| 1.070868| 1.0870620| 2.577430|


|   |expr           |        min|         lq|     mean|    median|        uq|        max|
|:--|:--------------|----------:|----------:|--------:|---------:|---------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|  1.00000|  1.000000|  1.000000|  1.0000000|
|3  |rowQ           |   4.140917|   3.331631|  2.77156|  2.811148|  2.802903|  0.9290201|
|2  |apply+quantile | 178.953395| 123.617283| 95.39219| 96.119513| 89.143630| 33.2447213|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |  min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|----:|------:|--------:|-------:|-------:|------:|
|1  |colOrderStats | 6.00| 7.2085| 10.46705| 10.7085| 11.6340| 80.670|
|2  |rowOrderStats | 5.45| 8.1235| 11.26335| 11.1410| 12.1945| 77.529|


|   |expr          |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 0.9083333| 1.126934| 1.076077| 1.040388| 1.048178| 0.9610636|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771380 41.2    1442291 77.1  1442291  77.1
Vcells 1101324  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771373 41.2    1442291 77.1  1442291  77.1
Vcells 1106430  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|    median|         uq|       max|
|:--|:--------------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |colOrderStats  |  0.148603|  0.152421|  0.1618073|  0.157015|  0.1697895|  0.191530|
|3  |rowQ(t(X))     |  0.456228|  0.463302|  0.4909096|  0.490303|  0.5044910|  0.680009|
|2  |apply+quantile | 10.005002| 10.149368| 10.6548140| 10.302071| 10.8431870| 16.406596|


|   |expr           |       min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  3.070113|  3.03962|  3.033915|  3.122651|  2.971273|  3.550405|
|2  |apply+quantile | 67.327053| 66.58772| 65.848796| 65.612018| 63.862530| 85.660711|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|       mean|     median|         uq|       max|
|:--|:--------------|--------:|---------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  | 0.150234|  0.153719|  0.1656056|  0.1675460|  0.1716385|  0.193148|
|3  |rowQ           | 0.439118|  0.447403|  0.4683370|  0.4682305|  0.4784120|  0.530202|
|2  |apply+quantile | 9.730965| 10.118805| 11.1267969| 10.2523665| 10.7815940| 68.186608|


|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ           |  2.922894|  2.910525|  2.828026|  2.794639|  2.787323|   2.745056|
|2  |apply+quantile | 64.772056| 65.826638| 67.188522| 61.191353| 62.815709| 353.027771|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats | 148.603| 152.421| 161.8073| 157.015| 169.7895| 191.530|
|2  |rowOrderStats | 150.234| 153.719| 165.6056| 167.546| 171.6385| 193.148|


|   |expr          |      min|       lq|     mean|  median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowOrderStats | 1.010976| 1.008516| 1.023475| 1.06707| 1.01089| 1.008448|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771416 41.2    1442291 77.1  1442291  77.1
Vcells 1101820  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771409 41.2    1442291 77.1  1442291  77.1
Vcells 1106926  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.136914| 0.1427600| 0.1476792| 0.1477255| 0.1521295| 0.164370|
|3  |rowQ(t(X))     | 0.437240| 0.4488695| 0.5082704| 0.4581210| 0.4784825| 2.070986|
|2  |apply+quantile | 1.365921| 1.4085005| 1.4631440| 1.4389645| 1.4900015| 2.947658|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ(t(X))     | 3.193538| 3.144225| 3.441720| 3.101164| 3.145231| 12.59954|
|2  |apply+quantile | 9.976489| 9.866212| 9.907585| 9.740800| 9.794297| 17.93307|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.139878| 0.1458770| 0.1520631| 0.1498745| 0.1561305| 0.213686|
|3  |rowQ           | 0.417638| 0.4262875| 0.4617058| 0.4406235| 0.4624915| 2.011072|
|2  |apply+quantile | 1.354500| 1.4012335| 1.5080893| 1.4429010| 1.5300415| 3.118729|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 2.985730| 2.922239| 3.036278| 2.939950| 2.962211|  9.411342|
|2  |apply+quantile | 9.683438| 9.605582| 9.917524| 9.627395| 9.799760| 14.594915|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 136.914| 142.760| 147.6792| 147.7255| 152.1295| 164.370|
|2  |rowOrderStats | 139.878| 145.877| 152.0631| 149.8745| 156.1305| 213.686|


|   |expr          |      min|       lq|     mean|   median|     uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|------:|-------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.00000|
|2  |rowOrderStats | 1.021649| 1.021834| 1.029685| 1.014547| 1.0263| 1.30003|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771454 41.3    1442291 77.1  1442291  77.1
Vcells 1102518  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771447 41.2    1442291 77.1  1442291  77.1
Vcells 1107624  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|         uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|----------:|----------:|
|1  |colOrderStats  |  0.141704|   0.1469825|   0.1594267|   0.1631300|   0.168696|   0.190003|
|3  |rowQ(t(X))     |  0.409116|   0.4191370|   0.4436682|   0.4523975|   0.458660|   0.519350|
|2  |apply+quantile | 96.938856| 101.8162990| 105.1647138| 104.8173140| 107.227619| 166.879382|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   2.887117|   2.851612|   2.782898|   2.773233|   2.718855|   2.733378|
|2  |apply+quantile | 684.093999| 692.710350| 659.643003| 642.538552| 635.626325| 878.298669|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|     median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|----------:|-----------:|----------:|
|1  |rowOrderStats  |  0.144879|   0.1516275|   0.1633295|   0.162706|   0.1716800|   0.191110|
|3  |rowQ           |  0.390835|   0.4057560|   0.4253378|   0.427204|   0.4367645|   0.536531|
|2  |apply+quantile | 96.842198| 101.4040200| 104.6281877| 103.514709| 106.0707330| 168.227619|


|   |expr           |        min|         lq|      mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|---------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   2.697665|   2.676005|   2.60417|   2.625619|   2.544062|   2.807446|
|2  |apply+quantile | 668.435025| 668.770639| 640.59589| 636.207079| 617.839777| 880.265915|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowOrderStats | 144.879| 151.6275| 163.3295| 162.706| 171.680| 191.110|
|1  |colOrderStats | 141.704| 146.9825| 159.4267| 163.130| 168.696| 190.003|


|   |expr          |       min|        lq|     mean|   median|        uq|       max|
|:--|:-------------|---------:|---------:|--------:|--------:|---------:|---------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colOrderStats | 0.9780852| 0.9693657| 0.976105| 1.002606| 0.9826188| 0.9942075|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771487 41.3    1442291 77.1  1442291  77.1
Vcells 1102980  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771480 41.3    1442291 77.1  1442291  77.1
Vcells 1153086  8.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.433141|   1.456624|   1.488503|   1.466393|   1.504025|   1.941046|
|3  |rowQ(t(X))     |   4.290070|   4.338630|   4.772487|   4.420589|   4.700041|   6.779417|
|2  |apply+quantile | 101.379823| 106.552024| 110.501390| 108.984104| 111.828378| 162.647927|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.993474|  2.978551|  3.206233|  3.014599|  3.124976|  3.492662|
|2  |apply+quantile | 70.739601| 73.149960| 74.236594| 74.321186| 74.352763| 83.793958|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.448455|   1.459181|   1.515477|   1.484595|   1.574874|   1.931405|
|3  |rowQ           |   4.153792|   4.175504|   4.576073|   4.232939|   4.517349|  13.193643|
|2  |apply+quantile | 102.016139| 105.872049| 110.314177| 109.029023| 112.390309| 166.501471|


|   |expr           |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  2.86774|  2.861538|  3.019561|  2.851242|  2.868387|  6.831111|
|2  |apply+quantile | 70.43100| 72.555778| 72.791741| 73.440272| 71.364613| 86.207435|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.433141| 1.456624| 1.488503| 1.466393| 1.504025| 1.941046|
|2  |rowOrderStats | 1.448455| 1.459181| 1.515477| 1.484595| 1.574874| 1.931405|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.010686| 1.001755| 1.018121| 1.012412| 1.047107| 0.9950331|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771524 41.3    1442291 77.1  1442291  77.1
Vcells 1103540  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771517 41.3    1442291 77.1  1442291  77.1
Vcells 1153646  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.391365|  1.413968|  1.446078|  1.422582|  1.457150|  1.592426|
|3  |rowQ(t(X))     |  4.329654|  4.364655|  5.546239|  4.486912|  5.869068| 60.412908|
|2  |apply+quantile | 13.242904| 13.533741| 14.230751| 13.872936| 15.061877| 16.426494|


|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     | 3.111803| 3.086814| 3.835365| 3.154063|  4.027772| 37.93765|
|2  |apply+quantile | 9.517922| 9.571466| 9.840927| 9.751941| 10.336532| 10.31539|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.434256|  1.441063|  1.473780|  1.457736|  1.479840|  1.643313|
|3  |rowQ           |  4.179357|  4.200641|  5.335231|  4.310265|  5.695199| 59.645797|
|2  |apply+quantile | 13.311893| 13.555352| 14.708623| 13.792780| 14.925353| 68.833633|


|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.00000|
|3  |rowQ           | 2.913955| 2.914960| 3.620100| 2.956821|  3.848522| 36.29607|
|2  |apply+quantile | 9.281393| 9.406495| 9.980202| 9.461782| 10.085785| 41.88711|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colOrderStats | 1.391365| 1.413968| 1.446078| 1.422582| 1.45715| 1.592426|
|2  |rowOrderStats | 1.434256| 1.441063| 1.473780| 1.457736| 1.47984| 1.643313|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.030827| 1.019163| 1.019157| 1.024711| 1.015572| 1.031956|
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
Ncells  771569 41.3    1442291 77.1  1442291  77.1
Vcells 1219295  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771553 41.3    1442291 77.1  1442291  77.1
Vcells 1219486  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats  | 0.007506| 0.0090825| 0.0114280| 0.012120| 0.0134815| 0.024487|
|3  |rowQ(t(X))     | 0.014459| 0.0170170| 0.0211039| 0.022155| 0.0240360| 0.061821|
|2  |apply+quantile | 0.984196| 0.9929170| 1.0220473| 1.000529| 1.0130085| 2.589067|


|   |expr           |        min|         lq|      mean|   median|        uq|        max|
|:--|:--------------|----------:|----------:|---------:|--------:|---------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.926326|   1.873603|  1.846679|  1.82797|  1.782888|   2.524646|
|2  |apply+quantile | 131.121236| 109.321993| 89.433376| 82.55190| 75.140637| 105.732307|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.007646| 0.0094965| 0.0117369| 0.0125565| 0.0135150| 0.023745|
|3  |rowQ           | 0.009721| 0.0114060| 0.0148563| 0.0151595| 0.0172255| 0.044601|
|2  |apply+quantile | 0.980503| 1.0119730| 1.0471487| 1.0263430| 1.0436620| 2.654300|


|   |expr           |        min|         lq|      mean|    median|        uq|        max|
|:--|:--------------|----------:|----------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ           |   1.271384|   1.201074|  1.265772|  1.207303|  1.274547|   1.878332|
|2  |apply+quantile | 128.237379| 106.562734| 89.218204| 81.737984| 77.222493| 111.783533|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|-----:|------:|--------:|-------:|-------:|------:|
|1  |colOrderStats | 7.506| 9.0825| 11.42803| 12.1200| 13.4815| 24.487|
|2  |rowOrderStats | 7.646| 9.4965| 11.73694| 12.5565| 13.5150| 23.745|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.018652| 1.045582| 1.027031| 1.036015| 1.002485| 0.9696982|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771596 41.3    1442291 77.1  1442291  77.1
Vcells 1220168  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771589 41.3    1442291 77.1  1442291  77.1
Vcells 1230274  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|    median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |colOrderStats  |  0.379198|  0.3816420|  0.3932514|  0.393153|  0.3997810|  0.438376|
|3  |rowQ(t(X))     |  0.435473|  0.4414955|  0.4633060|  0.461137|  0.4759055|  0.560958|
|2  |apply+quantile | 10.476311| 10.6103570| 11.0384074| 10.737842| 11.1258360| 13.669926|


|   |expr           |       min|        lq|      mean|   median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.148405|  1.156832|  1.178142|  1.17292|  1.190416|  1.279627|
|2  |apply+quantile | 27.627548| 27.801859| 28.069593| 27.31212| 27.829827| 31.183108|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  |  0.380947|  0.3842760|  0.4042350|  0.3969760|  0.4155220|  0.535439|
|3  |rowQ           |  0.418253|  0.4350845|  0.4533364|  0.4463865|  0.4721085|  0.609889|
|2  |apply+quantile | 10.448236| 10.6386300| 11.1855063| 10.8344925| 11.6144355| 13.705555|


|   |expr           |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.09793|  1.132219|  1.121468|  1.124467|  1.136182|  1.139045|
|2  |apply+quantile | 27.42701| 27.684867| 27.670805| 27.292563| 27.951433| 25.596856|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|-------:|-------:|
|1  |colOrderStats | 379.198| 381.642| 393.2514| 393.153| 399.781| 438.376|
|2  |rowOrderStats | 380.947| 384.276| 404.2350| 396.976| 415.522| 535.439|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.004612| 1.006902| 1.02793| 1.009724| 1.039374| 1.221415|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771632 41.3    1442291 77.1  1442291  77.1
Vcells 1221131  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771625 41.3    1442291 77.1  1442291  77.1
Vcells 1231237  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.340879| 0.3562315| 0.3679661| 0.3724175| 0.3766675| 0.422507|
|3  |rowQ(t(X))     | 0.397544| 0.4057060| 0.4266266| 0.4342660| 0.4419060| 0.491992|
|2  |apply+quantile | 1.713601| 1.7592680| 1.8926535| 1.8612980| 1.8896125| 3.510703|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ(t(X))     | 1.166232| 1.138883| 1.159418| 1.166073| 1.173199| 1.164459|
|2  |apply+quantile | 5.027007| 4.938553| 5.143554| 4.997880| 5.016659| 8.309219|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.345601| 0.3480705| 0.3550354| 0.3516590| 0.357156| 0.393825|
|3  |rowQ           | 0.377824| 0.3814585| 0.3887154| 0.3850225| 0.391681| 0.423062|
|2  |apply+quantile | 1.707010| 1.7303655| 1.8030195| 1.7460590| 1.774378| 3.402972|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ           | 1.093238| 1.095923| 1.094864| 1.094875| 1.096666| 1.074239|
|2  |apply+quantile | 4.939251| 4.971307| 5.078422| 4.965205| 4.968076| 8.640823|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 345.601| 348.0705| 355.0354| 351.6590| 357.1560| 393.825|
|1  |colOrderStats | 340.879| 356.2315| 367.9661| 372.4175| 376.6675| 422.507|


|   |expr          |       min|       lq|     mean|  median|      uq|      max|
|:--|:-------------|---------:|--------:|--------:|-------:|-------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|1  |colOrderStats | 0.9863368| 1.023446| 1.036421| 1.05903| 1.05463| 1.072829|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771670 41.3    1442291 77.1  1442291  77.1
Vcells 1221157  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771663 41.3    1442291 77.1  1442291  77.1
Vcells 1231263  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |colOrderStats  |  0.333620|   0.3378170|   0.3549127|   0.3557075|   0.3648955|   0.400142|
|3  |rowQ(t(X))     |  0.392396|   0.3965255|   0.4217418|   0.4234485|   0.4380395|   0.486126|
|2  |apply+quantile | 96.400551| 101.9603720| 105.3938793| 105.1395415| 107.1561450| 164.111734|


|   |expr           |        min|         lq|       mean|    median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|---------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.176176|   1.173788|   1.188297|   1.19044|   1.200452|   1.214884|
|2  |apply+quantile | 288.953153| 301.821318| 296.957219| 295.57865| 293.662555| 410.133737|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |rowOrderStats  |  0.336331|   0.3394610|   0.3599079|   0.3591605|   0.3669250|   0.474200|
|3  |rowQ           |  0.371877|   0.3809655|   0.3992561|   0.3983585|   0.4073385|   0.451252|
|2  |apply+quantile | 97.216978| 101.2259445| 104.8362967| 103.8998130| 106.8350905| 158.997595|


|   |expr           |        min|         lq|       mean|     median|         uq|         max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|
|3  |rowQ           |   1.105688|   1.122266|   1.109329|   1.109138|   1.110141|   0.9516069|
|2  |apply+quantile | 289.051494| 298.196095| 291.286448| 289.285189| 291.163291| 335.2964888|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 333.620| 337.817| 354.9127| 355.7075| 364.8955| 400.142|
|2  |rowOrderStats | 336.331| 339.461| 359.9079| 359.1605| 366.9250| 474.200|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.008126| 1.004867| 1.014075| 1.009707| 1.005562| 1.185079|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771703 41.3    1442291 77.1  1442291  77.1
Vcells 1222301  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771696 41.3    1442291 77.1  1442291  77.1
Vcells 1322407 10.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   3.698069|   3.714935|   3.779816|   3.726518|   3.824318|   4.203114|
|3  |rowQ(t(X))     |   4.213448|   4.237333|   5.615696|   4.268927|   4.370565|  64.958095|
|2  |apply+quantile | 105.507349| 110.521078| 113.808484| 112.619977| 115.645280| 168.734700|


|   |expr           |       min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     |  1.139364|  1.140621|  1.485706|  1.145554|  1.142835| 15.45475|
|2  |apply+quantile | 28.530389| 29.750474| 30.109533| 30.221235| 30.239452| 40.14516|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   3.719613|   3.724066|   3.798986|   3.745760|   3.777318|   4.461157|
|3  |rowQ           |   4.064873|   4.068943|   4.171399|   4.100003|   4.130009|   4.800902|
|2  |apply+quantile | 105.822328| 110.856623| 114.802518| 113.413528| 116.027260| 171.396190|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.092821|  1.092608|  1.098029|  1.094572|  1.093371|  1.076156|
|2  |apply+quantile | 28.449822| 29.767635| 30.219252| 30.277837| 30.716837| 38.419672|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 3.698069| 3.714935| 3.779816| 3.726518| 3.824318| 4.203114|
|2  |rowOrderStats | 3.719613| 3.724066| 3.798986| 3.745760| 3.777318| 4.461157|


|   |expr          |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowOrderStats | 1.005826| 1.002458| 1.005072| 1.005164| 0.9877102| 1.061393|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771740 41.3    1442291 77.1  1442291  77.1
Vcells 1222326  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771733 41.3    1442291 77.1  1442291  77.1
Vcells 1322432 10.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  3.836827|  3.844446|  3.934751|  3.862960|  3.964001|  4.521178|
|3  |rowQ(t(X))     |  4.347135|  4.369331|  4.621842|  4.423311|  4.523227|  6.352197|
|2  |apply+quantile | 17.204259| 17.336433| 19.011729| 18.781506| 19.085484| 74.428671|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 1.133003| 1.136531| 1.174621| 1.145057| 1.141076|  1.404987|
|2  |apply+quantile | 4.483981| 4.509475| 4.831749| 4.861946| 4.814703| 16.462230|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  3.889552|  3.898474|  4.020618|  3.916646|  4.166860|  4.420683|
|3  |rowQ           |  4.204563|  4.209023|  4.317829|  4.238247|  4.313354|  5.759514|
|2  |apply+quantile | 17.257488| 17.443828| 19.167835| 18.879171| 19.167064| 75.135379|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 1.080989| 1.079659| 1.073922| 1.082112| 1.035157|  1.302856|
|2  |apply+quantile | 4.436883| 4.474528| 4.767386| 4.820240| 4.599882| 16.996328|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 3.836827| 3.844446| 3.934751| 3.862960| 3.964001| 4.521178|
|2  |rowOrderStats | 3.889552| 3.898474| 4.020618| 3.916646| 4.166860| 4.420683|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.013742| 1.014053| 1.021823| 1.013897| 1.051175| 0.9777724|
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
Total processing time was 1.91 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:48:15 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



