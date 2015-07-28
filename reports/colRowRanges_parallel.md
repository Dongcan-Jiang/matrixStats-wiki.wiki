





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks on multicore processing

This report benchmark the performance of colRanges() and rowRanges() on multicore processing.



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
Ncells  777726 41.6    1442291 77.1  1442291  77.1
Vcells 1108090  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776379 41.5    1442291 77.1  1442291  77.1
Vcells 1104426  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.002633| 0.002785| 0.0028922| 0.0028755| 0.0029485| 0.003835|
|2  |colRanges(mc.cores=2L) | 0.002739| 0.002868| 0.0032542| 0.0029440| 0.0030635| 0.027181|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.040258| 1.029802| 1.125151| 1.023822| 1.039003| 7.087614|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges              | 0.003163| 0.0033340| 0.0034952| 0.003406| 0.0035325| 0.006456|
|2  |rowRanges(mc.cores=2L) | 0.003283| 0.0034535| 0.0038715| 0.003562| 0.0037035| 0.024982|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.037939| 1.035843| 1.107662| 1.045802| 1.048408| 3.869579|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x10,benchmark.png)
![](figures/rowRanges,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|     uq|   max|
|:--|:---------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colRanges | 2.633| 2.785| 2.89219| 2.8755| 2.9485| 3.835|
|2  |rowRanges | 3.163| 3.334| 3.49520| 3.4060| 3.5325| 6.456|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowRanges | 1.201291| 1.197127| 1.208496| 1.18449| 1.198067| 1.683442|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776441 41.5    1442291 77.1  1442291  77.1
Vcells 1105451  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776435 41.5    1442291 77.1  1442291  77.1
Vcells 1110494  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.019857| 0.0202460| 0.0206893| 0.0203770| 0.020555| 0.044066|
|2  |colRanges(mc.cores=2L) | 0.020045| 0.0203185| 0.0205791| 0.0204475| 0.020663| 0.025059|


|   |expr                   |      min|       lq|      mean|  median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colRanges              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.009468| 1.003581| 0.9946721| 1.00346| 1.005254| 0.5686697|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.029307| 0.0296560| 0.0301698| 0.0298330| 0.0300655| 0.038322|
|2  |rowRanges(mc.cores=2L) | 0.029522| 0.0297845| 0.0302406| 0.0299635| 0.0301750| 0.051478|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.007336| 1.004333| 1.002348| 1.004374| 1.003642| 1.343301|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x100,benchmark.png)
![](figures/rowRanges,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|    max|
|:--|:---------|------:|------:|--------:|------:|-------:|------:|
|1  |colRanges | 19.857| 20.246| 20.68934| 20.377| 20.5550| 44.066|
|2  |rowRanges | 29.307| 29.656| 30.16978| 29.833| 30.0655| 38.322|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges | 1.475903| 1.464783| 1.458228| 1.464053| 1.462686| 0.8696501|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776476 41.5    1442291 77.1  1442291  77.1
Vcells 1105680  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776470 41.5    1442291 77.1  1442291  77.1
Vcells 1110723  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.016802| 0.017005| 0.0175888| 0.0171115| 0.017296| 0.038424|
|2  |colRanges(mc.cores=2L) | 0.016913| 0.017096| 0.0174737| 0.0171820| 0.017328| 0.026382|


|   |expr                   |      min|       lq|      mean|  median|      uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|-------:|---------:|
|1  |colRanges              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.00000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.006606| 1.005351| 0.9934561| 1.00412| 1.00185| 0.6866021|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.032596| 0.0327475| 0.0332973| 0.0328870| 0.0330645| 0.053748|
|2  |rowRanges(mc.cores=2L) | 0.032653| 0.0328285| 0.0331315| 0.0329565| 0.0331335| 0.041523|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(mc.cores=2L) | 1.001749| 1.002474| 0.9950209| 1.002113| 1.002087| 0.7725497|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x10,benchmark.png)
![](figures/rowRanges,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges | 16.802| 17.0050| 17.58881| 17.1115| 17.2960| 38.424|
|2  |rowRanges | 32.596| 32.7475| 33.29729| 32.8870| 33.0645| 53.748|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.940007| 1.925757| 1.893095| 1.921924| 1.911685| 1.398813|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776511 41.5    1442291 77.1  1442291  77.1
Vcells 1106268  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776505 41.5    1442291 77.1  1442291  77.1
Vcells 1111311  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanges              | 0.040487| 0.0416475| 0.0429703| 0.042039| 0.0435785| 0.075572|
|2  |colRanges(mc.cores=2L) | 0.040590| 0.0418740| 0.0432586| 0.042270| 0.0435070| 0.061742|


|   |expr                   |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.002544| 1.005438| 1.006711| 1.005495| 0.9983593| 0.8169957|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.051304| 0.0518365| 0.0522264| 0.0520665| 0.0523575| 0.056299|
|2  |rowRanges(mc.cores=2L) | 0.051497| 0.0520870| 0.0525766| 0.0522695| 0.0524965| 0.076255|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.003762| 1.004833| 1.006706| 1.003899| 1.002655| 1.354465|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x1000,benchmark.png)
![](figures/rowRanges,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges | 40.487| 41.6475| 42.97026| 42.0390| 43.5785| 75.572|
|2  |rowRanges | 51.304| 51.8365| 52.22638| 52.0665| 52.3575| 56.299|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges | 1.267172| 1.244649| 1.215408| 1.238528| 1.201453| 0.7449717|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776548 41.5    1442291 77.1  1442291  77.1
Vcells 1106653  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776542 41.5    1442291 77.1  1442291  77.1
Vcells 1156696  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.198016| 0.1986425| 0.2003648| 0.1990235| 0.1993825| 0.230676|
|2  |colRanges(mc.cores=2L) | 0.198126| 0.1986950| 0.2002196| 0.1990745| 0.1995160| 0.232712|


|   |expr                   |      min|       lq|      mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|-------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.000555| 1.000264| 0.9992752| 1.000256| 1.00067| 1.008826|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.292148| 0.293133| 0.2941085| 0.2935425| 0.294297| 0.313933|
|1  |rowRanges              | 0.292225| 0.293090| 0.2940040| 0.2936335| 0.294164| 0.319794|


|   |expr                   |      min|        lq|      mean|  median|        uq|     max|
|:--|:----------------------|--------:|---------:|---------:|-------:|---------:|-------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.0000000| 1.0000000| 1.00000| 1.0000000| 1.00000|
|1  |rowRanges              | 1.000264| 0.9998533| 0.9996446| 1.00031| 0.9995481| 1.01867|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x1000,benchmark.png)
![](figures/rowRanges,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges | 198.016| 198.6425| 200.3648| 199.0235| 199.3825| 230.676|
|2  |rowRanges | 292.225| 293.0900| 294.0040| 293.6335| 294.1640| 319.794|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.475765| 1.475465| 1.467343| 1.475371| 1.475375| 1.386334|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776586 41.5    1442291 77.1  1442291  77.1
Vcells 1107200  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776580 41.5    1442291 77.1  1442291  77.1
Vcells 1157243  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.148437| 0.148855| 0.1495963| 0.1489755| 0.1492990| 0.172381|
|2  |colRanges(mc.cores=2L) | 0.148515| 0.148929| 0.1497500| 0.1490735| 0.1493425| 0.179870|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.000525| 1.000497| 1.001028| 1.000658| 1.000291| 1.043445|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.222810| 0.2231995| 0.2281616| 0.2235070| 0.2239375| 0.296217|
|2  |rowRanges(mc.cores=2L) | 0.222712| 0.2232850| 0.2262481| 0.2236775| 0.2242325| 0.296328|


|   |expr                   |       min|       lq|      mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 0.9995602| 1.000383| 0.9916136| 1.000763| 1.001317| 1.000375|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x100,benchmark.png)
![](figures/rowRanges,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges | 148.437| 148.8550| 149.5963| 148.9755| 149.2990| 172.381|
|2  |rowRanges | 222.810| 223.1995| 228.1616| 223.5070| 223.9375| 296.217|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.501041| 1.499442| 1.525182| 1.500294| 1.499926| 1.718385|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x100,benchmark.png)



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
Ncells  776630 41.5    1442291 77.1  1442291  77.1
Vcells 1223548  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776615 41.5    1442291 77.1  1442291  77.1
Vcells 1223676  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.003244| 0.003359| 0.0034940| 0.0034495| 0.003584| 0.003956|
|2  |colRanges(mc.cores=2L) | 0.003300| 0.003447| 0.0038126| 0.0035390| 0.003732| 0.023723|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.017263| 1.026198| 1.091185| 1.025946| 1.041295| 5.996714|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges              | 0.003303| 0.0035965| 0.0037577| 0.0036810| 0.003861| 0.006698|
|2  |rowRanges(mc.cores=2L) | 0.003461| 0.0036835| 0.0040296| 0.0038015| 0.003957| 0.024965|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.047835| 1.02419| 1.072364| 1.032736| 1.024864| 3.727232|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x10,benchmark.png)
![](figures/rowRanges,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|    uq|   max|
|:--|:---------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colRanges | 3.244| 3.3590| 3.49398| 3.4495| 3.584| 3.956|
|2  |rowRanges | 3.303| 3.5965| 3.75768| 3.6810| 3.861| 6.698|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.018187| 1.070706| 1.075473| 1.067111| 1.077288| 1.693124|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776657 41.5    1442291 77.1  1442291  77.1
Vcells 1223558  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776651 41.5    1442291 77.1  1442291  77.1
Vcells 1233601  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|     max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|-------:|
|1  |colRanges              | 0.050926| 0.0513285| 0.0519350| 0.051524| 0.0517415| 0.07264|
|2  |colRanges(mc.cores=2L) | 0.051009| 0.0514645| 0.0517815| 0.051595| 0.0517385| 0.06186|


|   |expr                   |     min|      lq|      mean|   median|       uq|       max|
|:--|:----------------------|-------:|-------:|---------:|--------:|--------:|---------:|
|1  |colRanges              | 1.00000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.00163| 1.00265| 0.9970428| 1.001378| 0.999942| 0.8515969|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowRanges              | 0.067080| 0.067472| 0.0678277| 0.0676830| 0.067910| 0.072605|
|2  |rowRanges(mc.cores=2L) | 0.067098| 0.067612| 0.0680678| 0.0678095| 0.067954| 0.090980|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.000268| 1.002075| 1.00354| 1.001869| 1.000648| 1.253082|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x100,benchmark.png)
![](figures/rowRanges,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colRanges | 50.926| 51.3285| 51.93505| 51.524| 51.7415| 72.640|
|2  |rowRanges | 67.080| 67.4720| 67.82772| 67.683| 67.9100| 72.605|


|   |expr      |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colRanges | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges | 1.317205| 1.314513| 1.30601| 1.313621| 1.312486| 0.9995182|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776692 41.5    1442291 77.1  1442291  77.1
Vcells 1224379  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776686 41.5    1442291 77.1  1442291  77.1
Vcells 1234422  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.045509| 0.0457705| 0.0463021| 0.0458835| 0.046046| 0.067105|
|2  |colRanges(mc.cores=2L) | 0.045580| 0.0458845| 0.0461506| 0.0459905| 0.046127| 0.056698|


|   |expr                   |     min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanges              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.00156| 1.002491| 0.9967291| 1.002332| 1.001759| 0.8449147|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.058315| 0.0587055| 0.0591359| 0.0588365| 0.0589720| 0.079820|
|2  |rowRanges(mc.cores=2L) | 0.058412| 0.0587415| 0.0589545| 0.0588965| 0.0590405| 0.062201|


|   |expr                   |      min|       lq|      mean|  median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowRanges(mc.cores=2L) | 1.001663| 1.000613| 0.9969323| 1.00102| 1.001162| 0.7792658|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x10,benchmark.png)
![](figures/rowRanges,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colRanges | 45.509| 45.7705| 46.30207| 45.8835| 46.046| 67.105|
|2  |rowRanges | 58.315| 58.7055| 59.13594| 58.8365| 58.972| 79.820|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.281395| 1.282606| 1.277177| 1.282302| 1.280719| 1.189479|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776727 41.5    1442291 77.1  1442291  77.1
Vcells 1225357  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776721 41.5    1442291 77.1  1442291  77.1
Vcells 1235400  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.071828| 0.072580| 0.0731668| 0.0727870| 0.0730455| 0.096889|
|2  |colRanges(mc.cores=2L) | 0.072012| 0.072672| 0.0730623| 0.0728345| 0.0731075| 0.077840|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanges              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(mc.cores=2L) | 1.002562| 1.001268| 0.9985715| 1.000653| 1.000849| 0.8033936|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges              | 0.081015| 0.0815405| 0.0820515| 0.081826| 0.0821920| 0.085586|
|2  |rowRanges(mc.cores=2L) | 0.081352| 0.0816335| 0.0823117| 0.081889| 0.0821525| 0.108716|


|   |expr                   |     min|      lq|    mean|  median|        uq|      max|
|:--|:----------------------|-------:|-------:|-------:|-------:|---------:|--------:|
|1  |rowRanges              | 1.00000| 1.00000| 1.00000| 1.00000| 1.0000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.00416| 1.00114| 1.00317| 1.00077| 0.9995194| 1.270255|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x1000,benchmark.png)
![](figures/rowRanges,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colRanges | 71.828| 72.5800| 73.16682| 72.787| 73.0455| 96.889|
|2  |rowRanges | 81.015| 81.5405| 82.05154| 81.826| 82.1920| 85.586|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges | 1.127903| 1.123457| 1.121431| 1.124184| 1.125217| 0.8833407|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776767 41.5    1442291 77.1  1442291  77.1
Vcells 1225387  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776758 41.5    1442291 77.1  1442291  77.1
Vcells 1325425 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanges(mc.cores=2L) | 0.478689| 0.4791550| 0.4819854| 0.4794625| 0.4800650| 0.524989|
|1  |colRanges              | 0.478624| 0.4791885| 0.4808002| 0.4794770| 0.4800505| 0.502430|


|   |expr                   |       min|      lq|     mean|  median|        uq|       max|
|:--|:----------------------|---------:|-------:|--------:|-------:|---------:|---------:|
|2  |colRanges(mc.cores=2L) | 1.0000000| 1.00000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|1  |colRanges              | 0.9998642| 1.00007| 0.997541| 1.00003| 0.9999698| 0.9570296|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges              | 0.590289| 0.5907905| 0.5928322| 0.591235| 0.5920015| 0.633573|
|2  |rowRanges(mc.cores=2L) | 0.590157| 0.5909700| 0.5943991| 0.591476| 0.5923955| 0.642220|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 0.9997764| 1.000304| 1.002643| 1.000408| 1.000665| 1.013648|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x1000,benchmark.png)
![](figures/rowRanges,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colRanges | 478.624| 479.1885| 480.8002| 479.477| 480.0505| 502.430|
|2  |rowRanges | 590.289| 590.7905| 592.8322| 591.235| 592.0015| 633.573|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.233304| 1.232898| 1.233012| 1.233083| 1.233207| 1.261017|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776802 41.5    1442291 77.1  1442291  77.1
Vcells 1226551  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776796 41.5    1442291 77.1  1442291  77.1
Vcells 1326594 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanges(mc.cores=2L) | 0.429991| 0.4304805| 0.4447210| 0.4307565| 0.4455375| 0.558072|
|1  |colRanges              | 0.429870| 0.4303370| 0.4507604| 0.4309245| 0.4840525| 0.569535|


|   |expr                   |       min|        lq|    mean|  median|       uq|     max|
|:--|:----------------------|---------:|---------:|-------:|-------:|--------:|-------:|
|2  |colRanges(mc.cores=2L) | 1.0000000| 1.0000000| 1.00000| 1.00000| 1.000000| 1.00000|
|1  |colRanges              | 0.9997186| 0.9996667| 1.01358| 1.00039| 1.086446| 1.02054|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.547745| 0.5482760| 0.5524882| 0.5486005| 0.5491455| 0.604805|
|2  |rowRanges(mc.cores=2L) | 0.547872| 0.5484125| 0.5547784| 0.5486935| 0.5506690| 0.660250|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.000232| 1.000249| 1.004145| 1.000169| 1.002774| 1.091674|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x100,benchmark.png)
![](figures/rowRanges,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colRanges | 429.870| 430.337| 450.7604| 430.9245| 484.0525| 569.535|
|2  |rowRanges | 547.745| 548.276| 552.4882| 548.6005| 549.1455| 604.805|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.274211| 1.274062| 1.22568| 1.273078| 1.134475| 1.061928|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x100,benchmark.png)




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
Total processing time was 8.95 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanges_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:51:26 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



