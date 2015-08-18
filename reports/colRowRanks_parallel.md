





[matrixStats]: Benchmark report

---------------------------------------



# colRanks() and rowRanks() benchmarks on multicore processing

This report benchmark the performance of colRanks() and rowRanks() on multicore processing.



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
Ncells  779530 41.7    1442291 77.1  1442291  77.1
Vcells 1109786  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778192 41.6    1442291 77.1  1442291  77.1
Vcells 1106137  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.014483| 0.0153495| 0.0176732| 0.0181100| 0.0185055| 0.042298|
|2  |colRanks(mc.cores=2L) | 0.028068| 0.0308340| 0.0424019| 0.0330095| 0.0374650| 0.251140|


|   |expr                  |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colRanks              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 1.937996| 2.008795| 2.39922| 1.822722| 2.024533| 5.937397|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks              | 0.009473| 0.0103010| 0.0122931| 0.0130230| 0.0140130| 0.023942|
|2  |rowRanks(mc.cores=2L) | 0.020529| 0.0224405| 0.0287507| 0.0255455| 0.0298255| 0.098638|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 2.167107| 2.178478| 2.338777| 1.961568| 2.128417| 4.119873|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowRanks |  9.473| 10.3010| 12.29306| 13.023| 14.0130| 23.942|
|1  |colRanks | 14.483| 15.3495| 17.67320| 18.110| 18.5055| 42.298|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.528871| 1.490098| 1.437657| 1.390617| 1.320595| 1.766686|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778254 41.6    1442291 77.1  1442291  77.1
Vcells 1107162  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778248 41.6    1442291 77.1  1442291  77.1
Vcells 1112205  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.353877| 0.3832045| 0.4717597| 0.4115645| 0.4324195| 1.893571|
|2  |colRanks(mc.cores=2L) | 0.267993| 0.4020280| 0.4480288| 0.4442605| 0.4981220| 0.625373|


|   |expr                  |       min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanks              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(mc.cores=2L) | 0.7573055| 1.049121| 0.9496972| 1.079443| 1.151942| 0.3302612|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.211255| 0.2487045| 0.2808649| 0.2678115| 0.3003240| 0.464161|
|1  |rowRanks              | 0.338718| 0.3422680| 0.3553139| 0.3543315| 0.3623535| 0.402535|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.603361| 1.376203| 1.265071| 1.323063| 1.206542| 0.8672314|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 338.718| 342.2680| 355.3139| 354.3315| 362.3535|  402.535|
|1  |colRanks | 353.877| 383.2045| 471.7597| 411.5645| 432.4195| 1893.571|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.044754| 1.119604| 1.327726| 1.161524| 1.193364| 4.704115|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778292 41.6    1442291 77.1  1442291  77.1
Vcells 1107397  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778283 41.6    1442291 77.1  1442291  77.1
Vcells 1112435  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks              | 0.414765| 0.4647060| 0.5588112| 0.483750| 0.6434045| 2.725536|
|2  |colRanks(mc.cores=2L) | 0.349453| 0.4283985| 0.5400691| 0.553327| 0.5900295| 1.068819|


|   |expr                  |       min|      lq|      mean|   median|        uq|     max|
|:--|:---------------------|---------:|-------:|---------:|--------:|---------:|-------:|
|1  |colRanks              | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.00000|
|2  |colRanks(mc.cores=2L) | 0.8425325| 0.92187| 0.9664609| 1.143828| 0.9170429| 0.39215|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks              | 0.426298| 0.4546110| 0.4717052| 0.4650420| 0.4925445| 0.523194|
|2  |rowRanks(mc.cores=2L) | 0.339970| 0.4564785| 0.5050690| 0.4829425| 0.5386555| 1.009795|


|   |expr                  |       min|       lq|    mean|   median|       uq|      max|
|:--|:---------------------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowRanks              | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 0.7974938| 1.004108| 1.07073| 1.038492| 1.093618| 1.930058|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|      max|
|:--|:--------|-------:|-------:|--------:|-------:|--------:|--------:|
|2  |rowRanks | 426.298| 454.611| 471.7052| 465.042| 492.5445|  523.194|
|1  |colRanks | 414.765| 464.706| 558.8112| 483.750| 643.4045| 2725.536|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 0.9729462| 1.022206| 1.184662| 1.040229| 1.306287| 5.209417|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778327 41.6    1442291 77.1  1442291  77.1
Vcells 1107980  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778318 41.6    1442291 77.1  1442291  77.1
Vcells 1113018  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.240788| 0.2570935| 0.2846567| 0.2737025| 0.2814170| 1.759899|
|2  |colRanks(mc.cores=2L) | 0.260045| 0.2939575| 0.3502988| 0.3260830| 0.3899395| 0.659571|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(mc.cores=2L) | 1.079975| 1.143388| 1.230601| 1.191377| 1.385629| 0.3747778|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.169096| 0.2349040| 0.2859774| 0.2726320| 0.3216450| 0.649355|
|1  |rowRanks              | 0.221330| 0.2684485| 0.3682416| 0.4067425| 0.4412805| 0.541494|


|   |expr                  |      min|       lq|    mean|  median|       uq|       max|
|:--|:---------------------|--------:|--------:|-------:|-------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.308901| 1.142801| 1.28766| 1.49191| 1.371949| 0.8338952|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks | 240.788| 257.0935| 284.6567| 273.7025| 281.4170| 1759.899|
|2  |rowRanks | 221.330| 268.4485| 368.2416| 406.7425| 441.2805|  541.494|


|   |expr     |       min|       lq|     mean|   median|       uq|       max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks | 0.9191903| 1.044167| 1.293634| 1.486075| 1.568066| 0.3076847|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778364 41.6    1442291 77.1  1442291  77.1
Vcells 1108373  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778355 41.6    1442291 77.1  1442291  77.1
Vcells 1158411  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.883901| 2.051805| 3.135527| 2.304128| 2.917234| 56.811664|
|1  |colRanks              | 3.255397| 3.367193| 3.828517| 3.480621| 4.068104|  6.054864|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks              | 1.728009| 1.641088| 1.221013| 1.510603| 1.394508| 0.1065778|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.715124| 1.782541| 2.257867| 1.963842| 2.608633| 5.176208|
|1  |rowRanks              | 3.108863| 3.245331| 3.618420| 3.341165| 3.714726| 6.107611|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowRanks              | 1.812617| 1.820621| 1.602583| 1.701341| 1.424012| 1.179939|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.108863| 3.245331| 3.618420| 3.341165| 3.714726| 6.107611|
|1  |colRanks | 3.255397| 3.367193| 3.828517| 3.480621| 4.068104| 6.054864|


|   |expr     |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.047134| 1.03755| 1.058063| 1.041739| 1.095129| 0.9913637|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778399 41.6    1442291 77.1  1442291  77.1
Vcells 1108898  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778393 41.6    1442291 77.1  1442291  77.1
Vcells 1158941  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 2.229639| 2.306363| 2.939531| 2.494953| 3.662186| 5.933081|
|1  |colRanks              | 3.981800| 4.083731| 4.749961| 4.366282| 5.156621| 8.281463|


|   |expr                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks              | 1.78585| 1.770637| 1.615891| 1.750046| 1.408072| 1.395812|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 2.076631| 2.120881| 2.623295| 2.186024| 2.752455| 7.093472|
|1  |rowRanks              | 3.865248| 3.948562| 4.300688| 4.014480| 4.324427| 6.077616|


|   |expr                  |      min|       lq|     mean|  median|       uq|     max|
|:--|:---------------------|--------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|1  |rowRanks              | 1.861307| 1.861756| 1.639422| 1.83643| 1.571117| 0.85679|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.865248| 3.948562| 4.300688| 4.014480| 4.324427| 6.077616|
|1  |colRanks | 3.981800| 4.083731| 4.749961| 4.366282| 5.156621| 8.281463|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colRanks | 1.030154| 1.034233| 1.104465| 1.087633| 1.19244| 1.362617|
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
Ncells  778443 41.6    1442291 77.1  1442291  77.1
Vcells 1225225  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778428 41.6    1442291 77.1  1442291  77.1
Vcells 1225353  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks              | 0.014816| 0.0160695| 0.0182580| 0.018522| 0.0191645| 0.043155|
|2  |colRanks(mc.cores=2L) | 0.028729| 0.0312270| 0.0409448| 0.032226| 0.0342980| 0.171836|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 1.939052| 1.943247| 2.242561| 1.739877| 1.789663| 3.981833|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowRanks              | 0.010103| 0.0109380| 0.0129734| 0.013696| 0.014382| 0.024317|
|2  |rowRanks(mc.cores=2L) | 0.021074| 0.0226295| 0.0274562| 0.024896| 0.026987| 0.102300|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 2.085915| 2.068888| 2.116352| 1.817757| 1.876443| 4.206933|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowRanks | 10.103| 10.9380| 12.97335| 13.696| 14.3820| 24.317|
|1  |colRanks | 14.816| 16.0695| 18.25804| 18.522| 19.1645| 43.155|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.466495| 1.469144| 1.40735| 1.352366| 1.332534| 1.774684|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778470 41.6    1442291 77.1  1442291  77.1
Vcells 1225235  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778464 41.6    1442291 77.1  1442291  77.1
Vcells 1235278  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colRanks(mc.cores=2L) | 0.280211| 0.480609| 0.5536486| 0.5327155| 0.5609055| 2.359826|
|1  |colRanks              | 0.405392| 0.432000| 0.6148748| 0.6852040| 0.7421425| 0.915584|


|   |expr                  |      min|        lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks              | 1.446738| 0.8988596| 1.110587| 1.286247| 1.323115| 0.3879879|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.358054| 0.401728| 0.4530272| 0.4323610| 0.4774465| 0.740467|
|1  |rowRanks              | 0.389996| 0.436329| 0.4473734| 0.4429695| 0.4615470| 0.493059|


|   |expr                  |     min|      lq|      mean|   median|        uq|       max|
|:--|:---------------------|-------:|-------:|---------:|--------:|---------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.00000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowRanks              | 1.08921| 1.08613| 0.9875198| 1.024536| 0.9666989| 0.6658757|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowRanks | 389.996| 436.329| 447.3734| 442.9695| 461.5470| 493.059|
|1  |colRanks | 405.392| 432.000| 614.8748| 685.2040| 742.1425| 915.584|


|   |expr     |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.039477| 0.9900786| 1.374411| 1.546842| 1.607946| 1.856946|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778505 41.6    1442291 77.1  1442291  77.1
Vcells 1226051  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778499 41.6    1442291 77.1  1442291  77.1
Vcells 1236094  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(mc.cores=2L) | 0.326050| 0.3535875| 0.4179771| 0.3634470| 0.3959555| 1.281418|
|1  |colRanks              | 0.525799| 0.5454855| 0.6123153| 0.5627235| 0.5808650| 2.245263|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks              | 1.612633| 1.542717| 1.464949| 1.548296| 1.466996| 1.752171|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.306818| 0.3415030| 0.3917859| 0.3642510| 0.3877700| 1.215834|
|1  |rowRanks              | 0.487000| 0.5060655| 0.5343639| 0.5325965| 0.5534135| 0.686983|


|   |expr                  |     min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.58726| 1.481877| 1.363918| 1.462169| 1.427169| 0.5650303|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 487.000| 506.0655| 534.3639| 532.5965| 553.4135|  686.983|
|1  |colRanks | 525.799| 545.4855| 612.3153| 562.7235| 580.8650| 2245.263|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.079669| 1.077895| 1.145877| 1.056566| 1.049604| 3.268295|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778540 41.6    1442291 77.1  1442291  77.1
Vcells 1227017  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778534 41.6    1442291 77.1  1442291  77.1
Vcells 1237060  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(mc.cores=2L) | 0.167366| 0.1860125| 0.2235254| 0.1937785| 0.2300985| 1.572571|
|1  |colRanks              | 0.273688| 0.2847745| 0.2891421| 0.2872855| 0.2907130| 0.321055|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks              | 1.635266| 1.530943| 1.293554| 1.482546| 1.263429| 0.2041593|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.166642| 0.1963845| 0.2526034| 0.230005| 0.2905580| 0.715841|
|1  |rowRanks              | 0.244834| 0.3368305| 0.3665920| 0.357562| 0.3845125| 0.600455|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.469221| 1.715158| 1.451255| 1.554584| 1.323359| 0.8388106|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanks | 273.688| 284.7745| 289.1421| 287.2855| 290.7130| 321.055|
|2  |rowRanks | 244.834| 336.8305| 366.5919| 357.5620| 384.5125| 600.455|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks | 0.8945734| 1.182797| 1.267861| 1.244622| 1.322653| 1.870256|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778577 41.6    1442291 77.1  1442291  77.1
Vcells 1227042  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778571 41.6    1442291 77.1  1442291  77.1
Vcells 1327085 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 2.062917| 2.116477| 2.919826| 2.299027| 3.624941|  7.320842|
|1  |colRanks              | 3.760201| 3.957064| 5.044906| 4.301511| 4.994394| 57.966622|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks              | 1.822759| 1.869646| 1.727811| 1.871014| 1.377786| 7.918027|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.90817| 1.992874| 2.598554| 2.332501| 2.812789| 7.162047|
|1  |rowRanks              | 3.54145| 3.657569| 4.312723| 3.849686| 4.237046| 7.592831|


|   |expr                  |     min|       lq|     mean|   median|      uq|      max|
|:--|:---------------------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |rowRanks              | 1.85594| 1.835324| 1.659663| 1.650454| 1.50635| 1.060148|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 3.541450| 3.657569| 4.312723| 3.849686| 4.237046|  7.592831|
|1  |colRanks | 3.760201| 3.957064| 5.044906| 4.301511| 4.994394| 57.966622|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.061769| 1.081884| 1.169773| 1.117367| 1.178744| 7.634389|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778615 41.6    1442291 77.1  1442291  77.1
Vcells 1228197  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778609 41.6    1442291 77.1  1442291  77.1
Vcells 1328240 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 2.711129| 2.781330| 3.448006| 2.872696| 3.735504| 8.225583|
|1  |colRanks              | 5.012246| 5.130267| 5.632954| 5.207610| 5.797572| 9.113587|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks              | 1.848767| 1.844538| 1.633684| 1.812795| 1.552019| 1.107956|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 2.555311| 2.592332| 3.147385| 2.673064| 3.377400| 6.465659|
|1  |rowRanks              | 4.789660| 4.871473| 5.258616| 4.972173| 5.263179| 7.891346|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowRanks              | 1.874394| 1.879185| 1.670789| 1.860102| 1.558352| 1.220501|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 4.789660| 4.871473| 5.258616| 4.972173| 5.263179| 7.891346|
|1  |colRanks | 5.012246| 5.130267| 5.632954| 5.207610| 5.797572| 9.113587|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.046472| 1.053124| 1.071186| 1.047351| 1.101534| 1.154884|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
Total processing time was 15.02 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanks_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:22:03 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



