





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks on multicore processing

This report benchmark the performance of colAnys() and rowAnys() on multicore processing.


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606125 32.4    1168576 62.5  1168576  62.5
Vcells 936554  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605684 32.4    1168576 62.5  1168576  62.5
Vcells 935628  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnys              | 0.003335| 0.003951| 0.0053834| 0.0055325| 0.0059530| 0.032410|
|2  |colAnys(mc.cores=2L) | 0.015037| 0.017170| 0.0271425| 0.0192340| 0.0229695| 0.195961|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 4.508846| 4.345735| 5.041837| 3.476548| 3.858475| 6.046313|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.003590| 0.004150| 0.0052833| 0.0051025| 0.0061375| 0.014538|
|2  |rowAnys(mc.cores=2L) | 0.015138| 0.016379| 0.0202440| 0.0176495| 0.0196695| 0.063594|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 4.216713| 3.946747| 3.831707| 3.458991| 3.204807| 4.374329|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x10 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowAnys | 3.590| 4.150| 5.28328| 5.1025| 6.1375| 14.538|
|1  |colAnys | 3.335| 3.951| 5.38345| 5.5325| 5.9530| 32.410|


|   |expr    |       min|        lq|    mean|   median|        uq|     max|
|:--|:-------|---------:|---------:|-------:|--------:|---------:|-------:|
|2  |rowAnys | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000| 1.00000|
|1  |colAnys | 0.9289694| 0.9520482| 1.01896| 1.084272| 0.9699389| 2.22933|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605744 32.4    1168576 62.5  1168576  62.5
Vcells 936651  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605738 32.4    1168576 62.5  1168576  62.5
Vcells 941694  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAnys              | 0.003756| 0.004396| 0.0055611| 0.0049745| 0.006374| 0.023836|
|2  |colAnys(mc.cores=2L) | 0.015880| 0.017000| 0.0211017| 0.0183510| 0.019746| 0.080335|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 4.227902| 3.867152| 3.794505| 3.689014| 3.097898| 3.370322|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.013777| 0.0142420| 0.0155499| 0.0155370| 0.0161915| 0.025003|
|2  |rowAnys(mc.cores=2L) | 0.021277| 0.0240255| 0.0283210| 0.0251595| 0.0259965| 0.096256|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.544386| 1.686947| 1.821294| 1.619328| 1.605565| 3.849778|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x100 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys |  3.756|  4.396|  5.56112|  4.9745|  6.3740| 23.836|
|2  |rowAnys | 13.777| 14.242| 15.54992| 15.5370| 16.1915| 25.003|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnys | 3.667998| 3.239763| 2.796185| 3.123329| 2.540242| 1.04896|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605779 32.4    1168576 62.5  1168576  62.5
Vcells 936888  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605773 32.4    1168576 62.5  1168576  62.5
Vcells 941931  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnys              | 0.003261| 0.003836| 0.0049439| 0.0049625| 0.0057265| 0.022069|
|2  |colAnys(mc.cores=2L) | 0.015321| 0.017536| 0.0227520| 0.0200225| 0.0230510| 0.073865|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 4.698252| 4.571429| 4.602066| 4.034761| 4.025321| 3.347003|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.013324| 0.014748| 0.0160118| 0.0164105| 0.0167615| 0.032544|
|2  |rowAnys(mc.cores=2L) | 0.020092| 0.022555| 0.0256732| 0.0240240| 0.0248775| 0.075520|


|   |expr                 |      min|      lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|-------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.507956| 1.52936| 1.60339| 1.463941| 1.484205| 2.320551|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x10 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys |  3.261|  3.836|  4.94386|  4.9625|  5.7265| 22.069|
|2  |rowAnys | 13.324| 14.748| 16.01182| 16.4105| 16.7615| 32.544|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 4.085863| 3.84463| 3.238728| 3.306902| 2.927006| 1.474648|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605814 32.4    1168576 62.5  1168576  62.5
Vcells 937461  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605808 32.4    1168576 62.5  1168576  62.5
Vcells 942504  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys              | 0.008213| 0.0086220| 0.0100513| 0.009478| 0.0107340| 0.034175|
|2  |colAnys(mc.cores=2L) | 0.020171| 0.0227005| 0.0267086| 0.023881| 0.0246815| 0.085454|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 2.455984| 2.632858| 2.657224| 2.519624| 2.299376| 2.500483|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.020626| 0.0214685| 0.0230255| 0.0229355| 0.0236905| 0.039588|
|2  |rowAnys(mc.cores=2L) | 0.024297| 0.0274910| 0.0323863| 0.0285960| 0.0299070| 0.109490|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.177979| 1.280527| 1.406538| 1.246801| 1.262405| 2.765737|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x1000 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  8.213|  8.6220| 10.05130|  9.4780| 10.7340| 34.175|
|2  |rowAnys | 20.626| 21.4685| 23.02554| 22.9355| 23.6905| 39.588|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 2.511384| 2.489968| 2.290802| 2.419867| 2.207052| 1.158391|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605851 32.4    1168576 62.5  1168576  62.5
Vcells 937844  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605845 32.4    1168576 62.5  1168576  62.5
Vcells 987887  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colAnys              | 0.009000| 0.010205| 0.0115124| 0.011438| 0.0120275| 0.030119|
|2  |colAnys(mc.cores=2L) | 0.021198| 0.022076| 0.0276072| 0.022649| 0.0244405| 0.116140|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 2.355333| 2.163253| 2.398033| 1.980154| 2.032052| 3.856038|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.100030| 0.1077175| 0.1233750| 0.1105380| 0.1464735| 0.158488|
|2  |rowAnys(mc.cores=2L) | 0.071127| 0.1264250| 0.1506343| 0.1479105| 0.1804210| 0.262725|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 0.7110567| 1.173672| 1.220946| 1.338096| 1.231766| 1.657696|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x1000 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|       lq|      mean|  median|       uq|     max|
|:--|:-------|------:|--------:|---------:|-------:|--------:|-------:|
|1  |colAnys |   9.00|  10.2050|  11.51242|  11.438|  12.0275|  30.119|
|2  |rowAnys | 100.03| 107.7175| 123.37504| 110.538| 146.4735| 158.488|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000| 1.000000|  1.00000| 1.00000|
|2  |rowAnys | 11.11444| 10.55537| 10.71669| 9.664102| 12.17822| 5.26206|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605880 32.4    1168576 62.5  1168576  62.5
Vcells 938288  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605883 32.4    1168576 62.5  1168576  62.5
Vcells 988346  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys              | 0.004201| 0.0046425| 0.0060291| 0.0052665| 0.0064845| 0.032678|
|2  |colAnys(mc.cores=2L) | 0.015960| 0.0178480| 0.0218619| 0.0188090| 0.0204880| 0.184382|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnys              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(mc.cores=2L) | 3.799095| 3.84448| 3.626028| 3.571442| 3.159534| 5.642389|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAnys(mc.cores=2L) | 0.072883| 0.1089440| 0.1425893| 0.1269145| 0.1609375| 0.337044|
|1  |rowAnys              | 0.102066| 0.1035355| 0.1212490| 0.1278185| 0.1324770| 0.163943|


|   |expr                 |      min|        lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowAnys(mc.cores=2L) | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowAnys              | 1.400409| 0.9503552| 0.8503376| 1.007123| 0.8231581| 0.4864142|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x100 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colAnys |   4.201|   4.6425|   6.02915|   5.2665|   6.4845|  32.678|
|2  |rowAnys | 102.066| 103.5355| 121.24903| 127.8185| 132.4770| 163.943|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|
|2  |rowAnys | 24.29564| 22.30167| 20.11047| 24.2701| 20.42979| 5.016923|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 3.68 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnys_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:07:56 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



