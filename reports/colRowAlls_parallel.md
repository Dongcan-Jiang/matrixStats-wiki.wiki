





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks on multicore processing

This report benchmark the performance of colAlls() and rowAlls() on multicore processing.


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
Ncells 602585 32.2    1168576 62.5  1168576  62.5
Vcells 932283  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602366 32.2    1168576 62.5  1168576  62.5
Vcells 932016  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAlls              | 0.002655| 0.0027735| 0.0029442| 0.0028625| 0.003093| 0.003549|
|2  |colAlls(mc.cores=2L) | 0.002820| 0.0029335| 0.0033603| 0.0030345| 0.003205| 0.027773|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 1.062147| 1.057689| 1.14132| 1.060087| 1.036211| 7.825585|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|      uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|-------:|--------:|
|1  |rowAlls              | 0.002793| 0.0029115| 0.0031162| 0.0030575| 0.00322| 0.004707|
|2  |rowAlls(mc.cores=2L) | 0.002878| 0.0030680| 0.0034519| 0.0032135| 0.00342| 0.023399|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.030433| 1.053752| 1.10773| 1.051022| 1.062112| 4.971107|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x10 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|   max|
|:--|:-------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colAlls | 2.655| 2.7735| 2.94425| 2.8625| 3.093| 3.549|
|2  |rowAlls | 2.793| 2.9115| 3.11623| 3.0575| 3.220| 4.707|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAlls | 1.051977| 1.049757| 1.058412| 1.068122| 1.04106| 1.326289|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602426 32.2    1168576 62.5  1168576  62.5
Vcells 933039  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602420 32.2    1168576 62.5  1168576  62.5
Vcells 938082  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.003429| 0.0035540| 0.0039203| 0.0036715| 0.0038190| 0.024838|
|2  |colAlls(mc.cores=2L) | 0.003506| 0.0036715| 0.0038778| 0.0038045| 0.0040035| 0.006158|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAlls              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAlls(mc.cores=2L) | 1.022455| 1.033061| 0.9891591| 1.036225| 1.048311| 0.2479266|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.010541| 0.0106920| 0.0109274| 0.0107845| 0.0110360| 0.013737|
|2  |rowAlls(mc.cores=2L) | 0.010656| 0.0108495| 0.0112962| 0.0110325| 0.0113125| 0.032908|


|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.01091| 1.014731| 1.033752| 1.022996| 1.025054| 2.395574|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x100 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colAlls |  3.429|  3.554|  3.92034|  3.6715|  3.819| 24.838|
|2  |rowAlls | 10.541| 10.692| 10.92735| 10.7845| 11.036| 13.737|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls | 3.074074| 3.008441| 2.787348| 2.937355| 2.889762| 0.5530639|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602461 32.2    1168576 62.5  1168576  62.5
Vcells 933273  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602455 32.2    1168576 62.5  1168576  62.5
Vcells 938316  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.002686| 0.0027630| 0.0030692| 0.0028085| 0.0028875| 0.023298|
|2  |colAlls(mc.cores=2L) | 0.002788| 0.0028845| 0.0030073| 0.0029685| 0.0030840| 0.003925|


|   |expr                 |      min|       lq|      mean|  median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colAlls              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |colAlls(mc.cores=2L) | 1.037975| 1.043974| 0.9798288| 1.05697| 1.068052| 0.1684694|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.014242| 0.0143685| 0.0147836| 0.0144745| 0.0145865| 0.035888|
|2  |rowAlls(mc.cores=2L) | 0.014405| 0.0145390| 0.0147636| 0.0146475| 0.0147735| 0.016970|


|   |expr                 |      min|       lq|      mean|   median|      uq|     max|
|:--|:--------------------|--------:|--------:|---------:|--------:|-------:|-------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.00000|
|2  |rowAlls(mc.cores=2L) | 1.011445| 1.011866| 0.9986478| 1.011952| 1.01282| 0.47286|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x10 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls |  2.686|  2.7630|  3.06923|  2.8085|  2.8875| 23.298|
|2  |rowAlls | 14.242| 14.3685| 14.78363| 14.4745| 14.5865| 35.888|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAlls | 5.302308| 5.200326| 4.816723| 5.153819| 5.051602| 1.54039|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602496 32.2    1168576 62.5  1168576  62.5
Vcells 933851  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602490 32.2    1168576 62.5  1168576  62.5
Vcells 938894  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls              | 0.007751| 0.0080995| 0.0085523| 0.008226| 0.0084480| 0.034923|
|2  |colAlls(mc.cores=2L) | 0.007906| 0.0081910| 0.0084645| 0.008358| 0.0085635| 0.013134|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAlls              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAlls(mc.cores=2L) | 1.019997| 1.011297| 0.9897384| 1.016047| 1.013672| 0.3760845|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowAlls              | 0.020925| 0.021450| 0.0217902| 0.021689| 0.022055| 0.024354|
|2  |rowAlls(mc.cores=2L) | 0.021012| 0.021637| 0.0222400| 0.021842| 0.022137| 0.049895|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.004158| 1.008718| 1.020644| 1.007054| 1.003718| 2.048739|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x1000 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|1  |colAlls |  7.751|  8.0995|  8.55226|  8.226|  8.448| 34.923|
|2  |rowAlls | 20.925| 21.4500| 21.79022| 21.689| 22.055| 24.354|


|   |expr    |      min|       lq|    mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|-------:|-------:|--------:|---------:|
|1  |colAlls | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|2  |rowAlls | 2.699652| 2.648312| 2.54789| 2.63664| 2.610677| 0.6973628|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602533 32.2    1168576 62.5  1168576  62.5
Vcells 934235  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602527 32.2    1168576 62.5  1168576  62.5
Vcells 984278  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colAlls              | 0.008669| 0.0091600| 0.0093852| 0.009306| 0.009492| 0.012354|
|2  |colAlls(mc.cores=2L) | 0.009025| 0.0093595| 0.0100212| 0.009518| 0.009784| 0.044545|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 1.041066| 1.02178| 1.067763| 1.022781| 1.030763| 3.605715|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.072181| 0.0725985| 0.0742515| 0.0728475| 0.0733095| 0.099976|
|2  |rowAlls(mc.cores=2L) | 0.072188| 0.0727795| 0.0738807| 0.0730470| 0.0734400| 0.094664|


|   |expr                 |      min|       lq|      mean|   median|      uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAlls(mc.cores=2L) | 1.000097| 1.002493| 0.9950062| 1.002739| 1.00178| 0.9468672|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x1000 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls |  8.669|  9.1600|  9.38521|  9.3060|  9.4920| 12.354|
|2  |rowAlls | 72.181| 72.5985| 74.25153| 72.8475| 73.3095| 99.976|


|   |expr    |      min|     lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 8.326335| 7.9256| 7.911547| 7.828014| 7.723293| 8.092602|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602571 32.2    1168576 62.5  1168576  62.5
Vcells 934690  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602565 32.2    1168576 62.5  1168576  62.5
Vcells 984733  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.003307| 0.0035835| 0.0039988| 0.0037590| 0.0039135| 0.025822|
|2  |colAlls(mc.cores=2L) | 0.003535| 0.0037775| 0.0039583| 0.0039005| 0.0041115| 0.005244|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAlls              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAlls(mc.cores=2L) | 1.068945| 1.054137| 0.9898694| 1.037643| 1.050594| 0.2030826|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.075332| 0.075490| 0.0758493| 0.0756410| 0.0758345| 0.084590|
|2  |rowAlls(mc.cores=2L) | 0.075481| 0.075649| 0.0764218| 0.0757975| 0.0760445| 0.096713|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.001978| 1.002106| 1.007548| 1.002069| 1.002769| 1.143315|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x100 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAlls |  3.307|  3.5835|  3.99878|  3.759|  3.9135| 25.822|
|2  |rowAlls | 75.332| 75.4900| 75.84927| 75.641| 75.8345| 84.590|


|   |expr    |      min|     lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|------:|-------:|--------:|--------:|--------:|
|1  |colAlls |  1.00000|  1.000|  1.0000|  1.00000|  1.00000| 1.000000|
|2  |rowAlls | 22.77956| 21.066| 18.9681| 20.12264| 19.37767| 3.275889|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 3.64 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAlls_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:37:49 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



