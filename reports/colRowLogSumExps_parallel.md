





[matrixStats]: Benchmark report

---------------------------------------



# colLogSumExps() and rowLogSumExps() benchmarks on multicore processing

This report benchmark the performance of colLogSumExps() and rowLogSumExps() on multicore processing.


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
Ncells  616917 33.0    1168576 62.5  1168576  62.5
Vcells 1062199  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616278 33.0    1168576 62.5  1168576  62.5
Vcells 1060704  8.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps              | 0.008644| 0.0092595| 0.0106540| 0.0107445| 0.0112590| 0.031356|
|2  |colLogSumExps(mc.cores=2L) | 0.021006| 0.0225545| 0.0322886| 0.0237900| 0.0245665| 0.210553|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(mc.cores=2L) | 2.430125| 2.435823| 3.030645| 2.214156| 2.181943| 6.714919|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |     min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|-------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowLogSumExps              | 0.00792| 0.0088090| 0.0099762| 0.010212| 0.0106650| 0.022958|
|2  |rowLogSumExps(mc.cores=2L) | 0.01962| 0.0206715| 0.0244052| 0.021643| 0.0233825| 0.102937|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(mc.cores=2L) | 2.477273| 2.346634| 2.446349| 2.119369| 2.192452| 4.483709|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x10 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x10,benchmark.png)
![](figures/rowLogSumExps,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean|  median|     uq|    max|
|:--|:-------------|-----:|------:|--------:|-------:|------:|------:|
|2  |rowLogSumExps | 7.920| 8.8090|  9.97617| 10.2120| 10.665| 22.958|
|1  |colLogSumExps | 8.644| 9.2595| 10.65403| 10.7445| 11.259| 31.356|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colLogSumExps | 1.091414| 1.051141| 1.067948| 1.052145| 1.055696| 1.365798|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616338 33.0    1168576 62.5  1168576  62.5
Vcells 1061677  8.1    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616332 33.0    1168576 62.5  1168576  62.5
Vcells 1071720  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colLogSumExps(mc.cores=2L) | 0.157809| 0.2517825| 0.2901962| 0.273389| 0.3256280| 0.531981|
|1  |colLogSumExps              | 0.230947| 0.2569250| 0.3647812| 0.293768| 0.4700575| 0.566202|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colLogSumExps              | 1.463459| 1.020424| 1.257016| 1.074542| 1.443541| 1.064328|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 0.168615| 0.1898655| 0.2251869| 0.2058490| 0.245577| 0.697294|
|1  |rowLogSumExps              | 0.279949| 0.2909210| 0.3008676| 0.2994115| 0.310026| 0.335818|


|   |expr                       |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |rowLogSumExps              | 1.660285| 1.532248| 1.336079| 1.45452| 1.262439| 0.4816017|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x100 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x100,benchmark.png)
![](figures/rowLogSumExps,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps | 230.947| 256.925| 364.7812| 293.7680| 470.0575| 566.202|
|2  |rowLogSumExps | 279.949| 290.921| 300.8676| 299.4115| 310.0260| 335.818|


|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowLogSumExps | 1.212179| 1.132319| 0.8247891| 1.019211| 0.6595491| 0.5931063|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616373 33.0    1168576 62.5  1168576  62.5
Vcells 1061906  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616367 33.0    1168576 62.5  1168576  62.5
Vcells 1071949  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 0.230362| 0.2605550| 0.2778540| 0.283269| 0.297189| 0.323345|
|2  |colLogSumExps(mc.cores=2L) | 0.179194| 0.2978735| 0.3236596| 0.318346| 0.345424| 0.603170|


|   |expr                       |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(mc.cores=2L) | 0.77788| 1.143227| 1.164855| 1.123829| 1.162304| 1.865407|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 0.181540| 0.2043205| 0.2314918| 0.222349| 0.2459125| 0.498896|
|1  |rowLogSumExps              | 0.248219| 0.2881225| 0.3529814| 0.302590| 0.4003965| 0.573457|


|   |expr                       |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowLogSumExps              | 1.367296| 1.41015| 1.524812| 1.360879| 1.628207| 1.149452|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x10 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x10,benchmark.png)
![](figures/rowLogSumExps,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colLogSumExps | 230.362| 260.5550| 277.8539| 283.269| 297.1890| 323.345|
|2  |rowLogSumExps | 248.219| 288.1225| 352.9814| 302.590| 400.3965| 573.457|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps | 1.077517| 1.105803| 1.270385| 1.068207| 1.347279| 1.773514|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616409 33.0    1168576 62.5  1168576  62.5
Vcells 1062559  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616403 33.0    1168576 62.5  1168576  62.5
Vcells 1072602  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps              | 0.262976| 0.2832055| 0.2979190| 0.2899000| 0.3171805| 0.349466|
|2  |colLogSumExps(mc.cores=2L) | 0.162916| 0.1984655| 0.3097658| 0.3226455| 0.3732470| 0.681440|


|   |expr                       |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(mc.cores=2L) | 0.619509| 0.7007826| 1.039765| 1.112955| 1.176765| 1.949947|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowLogSumExps              | 0.275754| 0.2995030| 0.3143679| 0.3221175| 0.328751| 0.345159|
|2  |rowLogSumExps(mc.cores=2L) | 0.250519| 0.2994385| 0.3501132| 0.3239895| 0.375037| 0.655351|


|   |expr                       |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(mc.cores=2L) | 0.9084873| 0.9997846| 1.113705| 1.005812| 1.140794| 1.898693|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x1000 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x1000,benchmark.png)
![](figures/rowLogSumExps,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps | 262.976| 283.2055| 297.9190| 289.9000| 317.1805| 349.466|
|2  |rowLogSumExps | 275.754| 299.5030| 314.3679| 322.1175| 328.7510| 345.159|


|   |expr          |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colLogSumExps | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps | 1.04859| 1.057547| 1.055213| 1.111133| 1.036479| 0.9876755|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616446 33.0    1168576 62.5  1168576  62.5
Vcells 1062966  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616440 33.0    1168576 62.5  1168576  62.5
Vcells 1163009  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colLogSumExps(mc.cores=2L) | 1.219427| 1.275493| 1.456541| 1.299095| 1.351468| 2.676518|
|1  |colLogSumExps              | 2.254154| 2.307718| 2.567089| 2.354099| 2.421555| 4.807871|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colLogSumExps              | 1.848535| 1.809275| 1.762455| 1.812108| 1.791795| 1.796316|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.283583| 1.329049| 1.677598| 1.388478| 1.909747| 4.891218|
|1  |rowLogSumExps              | 2.363619| 2.452297| 2.550832| 2.546162| 2.619277| 2.979066|


|   |expr                       |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |rowLogSumExps              | 1.841423| 1.845152| 1.520526| 1.833778| 1.37153| 0.6090642|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x1000 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x1000,benchmark.png)
![](figures/rowLogSumExps,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 2.254154| 2.307718| 2.567089| 2.354099| 2.421555| 4.807871|
|2  |rowLogSumExps | 2.363619| 2.452297| 2.550832| 2.546162| 2.619277| 2.979066|


|   |expr          |      min|      lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colLogSumExps | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps | 1.048561| 1.06265| 0.9936671| 1.081586| 1.081651| 0.6196227|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616484 33.0    1168576 62.5  1168576  62.5
Vcells 1063517  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616478 33.0    1168576 62.5  1168576  62.5
Vcells 1163560  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colLogSumExps(mc.cores=2L) | 1.219105| 1.242590| 1.526016| 1.273262| 1.872688| 4.325572|
|1  |colLogSumExps              | 2.206199| 2.293513| 2.487103| 2.393089| 2.493355| 3.463945|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colLogSumExps              | 1.809687| 1.845752| 1.629801| 1.879495| 1.331432| 0.8008062|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.277038| 1.306993| 1.667007| 1.416847| 1.850421| 4.70080|
|1  |rowLogSumExps              | 2.324062| 2.391123| 2.440832| 2.428126| 2.479800| 2.62472|


|   |expr                       |      min|       lq|   mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|
|1  |rowLogSumExps              | 1.819885| 1.829484| 1.4642| 1.713753| 1.340128| 0.558356|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x100 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x100,benchmark.png)
![](figures/rowLogSumExps,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 2.206199| 2.293513| 2.487103| 2.393089| 2.493355| 3.463945|
|2  |rowLogSumExps | 2.324062| 2.391123| 2.440832| 2.428126| 2.479800| 2.624720|


|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowLogSumExps | 1.053424| 1.042559| 0.9813953| 1.014641| 0.9945634| 0.7577257|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x100,benchmark.png)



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
Total processing time was 5.67 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowLogSumExps_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:11:38 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



