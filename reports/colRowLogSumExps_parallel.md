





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
Ncells  617426 33.0    1168576 62.5  1168576  62.5
Vcells 1063588  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616334 33.0    1168576 62.5  1168576  62.5
Vcells 1060760  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colLogSumExps              | 0.007695| 0.0081170| 0.0084312| 0.0083390| 0.008518| 0.017320|
|2  |colLogSumExps(mc.cores=2L) | 0.007971| 0.0082535| 0.0092362| 0.0084575| 0.008775| 0.071535|


|   |expr                       |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colLogSumExps              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colLogSumExps(mc.cores=2L) | 1.035867| 1.016817| 1.095482| 1.01421| 1.030171| 4.130196|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps              | 0.006766| 0.0070780| 0.0073535| 0.0072945| 0.0075060| 0.009326|
|2  |rowLogSumExps(mc.cores=2L) | 0.006945| 0.0073275| 0.0078359| 0.0075065| 0.0078275| 0.035692|


|   |expr                       |      min|      lq|     mean|   median|       uq|     max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |rowLogSumExps              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowLogSumExps(mc.cores=2L) | 1.026456| 1.03525| 1.065603| 1.029063| 1.042832| 3.82715|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x10 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x10,benchmark.png)
![](figures/rowLogSumExps,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowLogSumExps | 6.766| 7.078| 7.35347| 7.2945| 7.506|  9.326|
|1  |colLogSumExps | 7.695| 8.117| 8.43122| 8.3390| 8.518| 17.320|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowLogSumExps | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colLogSumExps | 1.137304| 1.146793| 1.146564| 1.14319| 1.134826| 1.857174|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616394 33.0    1168576 62.5  1168576  62.5
Vcells 1061733  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616388 33.0    1168576 62.5  1168576  62.5
Vcells 1071776  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps              | 0.242429| 0.2430980| 0.2440538| 0.2433505| 0.2437155| 0.275063|
|2  |colLogSumExps(mc.cores=2L) | 0.242766| 0.2432265| 0.2439833| 0.2435590| 0.2439185| 0.260362|


|   |expr                       |     min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colLogSumExps              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(mc.cores=2L) | 1.00139| 1.000529| 0.9997109| 1.000857| 1.000833| 0.9465541|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowLogSumExps              | 0.265458| 0.2661095| 0.2703005| 0.2687890| 0.274243| 0.282551|
|2  |rowLogSumExps(mc.cores=2L) | 0.265478| 0.2664185| 0.2717044| 0.2741065| 0.274516| 0.311881|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(mc.cores=2L) | 1.000075| 1.001161| 1.005194| 1.019783| 1.000995| 1.103804|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x100 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x100,benchmark.png)
![](figures/rowLogSumExps,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps | 242.429| 243.0980| 244.0538| 243.3505| 243.7155| 275.063|
|2  |rowLogSumExps | 265.458| 266.1095| 270.3005| 268.7890| 274.2430| 282.551|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps | 1.094993| 1.094659| 1.107545| 1.104534| 1.125259| 1.027223|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616429 33.0    1168576 62.5  1168576  62.5
Vcells 1061962  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616423 33.0    1168576 62.5  1168576  62.5
Vcells 1072005  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colLogSumExps              | 0.239218| 0.2397065| 0.2409511| 0.2399090| 0.240153| 0.274022|
|2  |colLogSumExps(mc.cores=2L) | 0.239214| 0.2397995| 0.2404869| 0.2400685| 0.240471| 0.252909|


|   |expr                       |       min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colLogSumExps              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(mc.cores=2L) | 0.9999833| 1.000388| 0.9980736| 1.000665| 1.001324| 0.9229514|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 0.241638| 0.2420545| 0.2424422| 0.2422395| 0.2425875| 0.245721|
|1  |rowLogSumExps              | 0.241706| 0.2420515| 0.2433640| 0.2422450| 0.2427860| 0.278276|


|   |expr                       |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowLogSumExps              | 1.000281| 0.9999876| 1.003802| 1.000023| 1.000818| 1.132488|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x10 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x10,benchmark.png)
![](figures/rowLogSumExps,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colLogSumExps | 239.218| 239.7065| 240.9511| 239.909| 240.153| 274.022|
|2  |rowLogSumExps | 241.706| 242.0515| 243.3640| 242.245| 242.786| 278.276|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps | 1.010401| 1.009783| 1.010014| 1.009737| 1.010964| 1.015524|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616464 33.0    1168576 62.5  1168576  62.5
Vcells 1062604  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616458 33.0    1168576 62.5  1168576  62.5
Vcells 1072647  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colLogSumExps              | 0.272225| 0.2728895| 0.2756648| 0.2731930| 0.273828| 0.312125|
|2  |colLogSumExps(mc.cores=2L) | 0.272494| 0.2730220| 0.2739929| 0.2732895| 0.273769| 0.291484|


|   |expr                       |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colLogSumExps              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colLogSumExps(mc.cores=2L) | 1.000988| 1.000485| 0.9939349| 1.000353| 0.9997845| 0.9338694|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 0.274693| 0.275307| 0.2780194| 0.275661| 0.277097| 0.324723|
|1  |rowLogSumExps              | 0.274736| 0.275278| 0.2777395| 0.275690| 0.278812| 0.296790|


|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |rowLogSumExps              | 1.000156| 0.9998947| 0.9989932| 1.000105| 1.006189| 0.913979|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 10x1000 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x1000,benchmark.png)
![](figures/rowLogSumExps,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colLogSumExps | 272.225| 272.8895| 275.6648| 273.193| 273.828| 312.125|
|2  |rowLogSumExps | 274.736| 275.2780| 277.7395| 275.690| 278.812| 296.790|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowLogSumExps | 1.009224| 1.008753| 1.007526| 1.00914| 1.018201| 0.950869|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616501 33.0    1168576 62.5  1168576  62.5
Vcells 1062999  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616495 33.0    1168576 62.5  1168576  62.5
Vcells 1163042  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 2.381016| 2.384339| 2.411948| 2.385098| 2.423383| 2.718837|
|2  |colLogSumExps(mc.cores=2L) | 2.381024| 2.382369| 2.406248| 2.385299| 2.419152| 2.691159|


|   |expr                       |      min|        lq|      mean|   median|        uq|       max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colLogSumExps              | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colLogSumExps(mc.cores=2L) | 1.000003| 0.9991734| 0.9976366| 1.000085| 0.9982543| 0.9898199|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps              | 2.405744| 2.408379| 2.436753| 2.410353| 2.427359| 2.799697|
|2  |rowLogSumExps(mc.cores=2L) | 2.406298| 2.409263| 2.452133| 2.410662| 2.429083| 2.729740|


|   |expr                       |     min|       lq|     mean|   median|      uq|       max|
|:--|:--------------------------|-------:|--------:|--------:|--------:|-------:|---------:|
|1  |rowLogSumExps              | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowLogSumExps(mc.cores=2L) | 1.00023| 1.000367| 1.006312| 1.000128| 1.00071| 0.9750127|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 100x1000 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x1000,benchmark.png)
![](figures/rowLogSumExps,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 2.381016| 2.384339| 2.411948| 2.385098| 2.423383| 2.718837|
|2  |rowLogSumExps | 2.405744| 2.408379| 2.436753| 2.410353| 2.427359| 2.799697|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps | 1.010385| 1.010082| 1.010284| 1.010589| 1.001641| 1.029741|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616539 33.0    1168576 62.5  1168576  62.5
Vcells 1063563  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, na.rm = FALSE), `colLogSumExps(mc.cores=2L)` = colLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616533 33.0    1168576 62.5  1168576  62.5
Vcells 1163606  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, na.rm = FALSE), `rowLogSumExps(mc.cores=2L)` = rowLogSumExps(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 2.325293| 2.326515| 2.357572| 2.328982| 2.330259| 2.621364|
|2  |colLogSumExps(mc.cores=2L) | 2.325461| 2.326678| 2.353338| 2.329108| 2.330942| 2.689921|


|   |expr                       |      min|      lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|-------:|---------:|--------:|--------:|--------:|
|1  |colLogSumExps              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(mc.cores=2L) | 1.000072| 1.00007| 0.9982039| 1.000054| 1.000293| 1.026153|
_Table: Benchmarking of rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(mc.cores=2L) | 2.352806| 2.354227| 2.404996| 2.356447| 2.423767| 2.722048|
|1  |rowLogSumExps              | 2.353038| 2.355752| 2.383711| 2.356663| 2.376463| 2.689284|


|   |expr                       |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowLogSumExps(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowLogSumExps              | 1.000099| 1.000647| 0.9911494| 1.000091| 0.9804829| 0.9879635|
_Figure: Benchmarking of colLogSumExps() and colLogSumExps(mc.cores=2L)() on 1000x100 data  as well as rowLogSumExps() and rowLogSumExps(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x100,benchmark.png)
![](figures/rowLogSumExps,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps | 2.325293| 2.326515| 2.357572| 2.328982| 2.330259| 2.621364|
|2  |rowLogSumExps | 2.353038| 2.355752| 2.383711| 2.356663| 2.376463| 2.689284|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowLogSumExps | 1.011932| 1.012567| 1.011087| 1.011885| 1.019828| 1.02591|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x100,benchmark.png)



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
Total processing time was 5.92 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:42:15 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



