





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
Ncells  779795 41.7    1442291 77.1  1442291  77.1
Vcells 1110455  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778229 41.6    1442291 77.1  1442291  77.1
Vcells 1106125  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.013701| 0.0141260| 0.0145555| 0.0143860| 0.0147315| 0.029626|
|2  |colRanks(mc.cores=2L) | 0.013927| 0.0143155| 0.0151956| 0.0145495| 0.0147655| 0.065810|


|   |expr                  |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colRanks(mc.cores=2L) | 1.016495| 1.013415| 1.043975| 1.011365| 1.002308| 2.22136|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks              | 0.008576| 0.0091325| 0.0095628| 0.0093085| 0.0095735| 0.018082|
|2  |rowRanks(mc.cores=2L) | 0.008754| 0.0091730| 0.0099167| 0.0094085| 0.0096655| 0.041515|


|   |expr                  |      min|       lq|     mean|   median|      uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |rowRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowRanks(mc.cores=2L) | 1.020756| 1.004435| 1.036999| 1.010743| 1.00961| 2.29593|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowRanks |  8.576|  9.1325|  9.56285|  9.3085|  9.5735| 18.082|
|1  |colRanks | 13.701| 14.1260| 14.55553| 14.3860| 14.7315| 29.626|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.597598| 1.546784| 1.522091| 1.545469| 1.538779| 1.638425|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778294 41.6    1442291 77.1  1442291  77.1
Vcells 1107155  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778285 41.6    1442291 77.1  1442291  77.1
Vcells 1112193  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |colRanks(mc.cores=2L) | 0.327867| 0.3309940| 0.3355295| 0.3336945| 0.339252|  0.369715|
|1  |colRanks              | 0.328011| 0.3316185| 0.9188260| 0.3347810| 0.339352| 58.521996|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|1  |colRanks              | 1.000439| 1.001887| 2.738436| 1.003256| 1.000295| 158.2895|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.322224| 0.326515| 0.3398033| 0.3349670| 0.3504745| 0.412184|
|1  |rowRanks              | 0.322536| 0.326692| 0.3441585| 0.3448315| 0.3554350| 0.429679|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowRanks              | 1.000968| 1.000542| 1.012817| 1.029449| 1.014154| 1.042445|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|       max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|---------:|
|1  |colRanks | 328.011| 331.6185| 918.8260| 334.7810| 339.352| 58521.996|
|2  |rowRanks | 322.536| 326.6920| 344.1585| 344.8315| 355.435|   429.679|


|   |expr     |       min|        lq|      mean|   median|       uq|       max|
|:--|:--------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |colRanks | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks | 0.9833085| 0.9851441| 0.3745633| 1.030021| 1.047393| 0.0073422|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778329 41.6    1442291 77.1  1442291  77.1
Vcells 1107385  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778320 41.6    1442291 77.1  1442291  77.1
Vcells 1112423  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colRanks              | 0.402406| 0.405172| 0.4114243| 0.4064605| 0.408593| 0.459939|
|2  |colRanks(mc.cores=2L) | 0.401217| 0.405212| 0.4280232| 0.4068810| 0.410371| 1.937733|


|   |expr                  |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 0.9970453| 1.000099| 1.040345| 1.001035| 1.004352| 4.213022|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks              | 0.389447| 0.3922335| 0.3967689| 0.3935435| 0.3971135| 0.448806|
|2  |rowRanks(mc.cores=2L) | 0.389378| 0.3922965| 0.3958695| 0.3937610| 0.3954005| 0.417140|


|   |expr                  |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowRanks              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanks(mc.cores=2L) | 0.9998228| 1.000161| 0.9977332| 1.000553| 0.9956864| 0.9294439|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks | 389.447| 392.2335| 396.7689| 393.5435| 397.1135| 448.806|
|1  |colRanks | 402.406| 405.1720| 411.4243| 406.4605| 408.5930| 459.939|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.033275| 1.032987| 1.036937| 1.032822| 1.028907| 1.024806|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778361 41.6    1442291 77.1  1442291  77.1
Vcells 1107964  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778355 41.6    1442291 77.1  1442291  77.1
Vcells 1113007  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.216324| 0.218089| 0.2208043| 0.2188650| 0.2203015| 0.280109|
|2  |colRanks(mc.cores=2L) | 0.216884| 0.218235| 0.2359801| 0.2192975| 0.2210205| 1.729253|


|   |expr                  |      min|      lq|    mean|   median|       uq|    max|
|:--|:---------------------|--------:|-------:|-------:|--------:|--------:|------:|
|1  |colRanks              | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.0000|
|2  |colRanks(mc.cores=2L) | 1.002589| 1.00067| 1.06873| 1.001976| 1.003264| 6.1735|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanks              | 0.201211| 0.2032015| 0.2059383| 0.2048405| 0.207578| 0.236811|
|2  |rowRanks(mc.cores=2L) | 0.200785| 0.2031240| 0.2067259| 0.2048875| 0.207586| 0.255811|


|   |expr                  |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 0.9978828| 0.9996186| 1.003824| 1.000229| 1.000039| 1.080233|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+10x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks | 201.211| 203.2015| 205.9383| 204.8405| 207.5780| 236.811|
|1  |colRanks | 216.324| 218.0890| 220.8043| 218.8650| 220.3015| 280.109|


|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.07511| 1.073265| 1.072187| 1.068466| 1.061295| 1.182838|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778398 41.6    1442291 77.1  1442291  77.1
Vcells 1108356  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778392 41.6    1442291 77.1  1442291  77.1
Vcells 1158399  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 3.200857| 3.211247| 3.379249| 3.219944| 3.256906| 4.722764|
|2  |colRanks(mc.cores=2L) | 3.204965| 3.212932| 3.293436| 3.222310| 3.244355| 5.004469|


|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colRanks              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 1.001283| 1.000525| 0.9746059| 1.000735| 0.996146| 1.059648|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 3.129401| 3.139360| 3.216207| 3.143612| 3.170195| 4.705028|
|1  |rowRanks              | 3.131413| 3.138901| 3.252357| 3.148979| 3.187043| 4.639809|


|   |expr                  |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.000643| 0.999854| 1.01124| 1.001707| 1.005315| 0.9861384|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+100x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.131413| 3.138901| 3.252357| 3.148979| 3.187043| 4.639809|
|1  |colRanks | 3.200857| 3.211247| 3.379249| 3.219944| 3.256906| 4.722764|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.022177| 1.023048| 1.039015| 1.022536| 1.021921| 1.017879|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778436 41.6    1442291 77.1  1442291  77.1
Vcells 1108882  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778430 41.6    1442291 77.1  1442291  77.1
Vcells 1158925  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 3.905637| 3.920106| 4.085280| 3.926518| 3.957580| 7.957959|
|2  |colRanks(mc.cores=2L) | 3.912189| 3.919948| 4.057957| 3.931786| 3.961349| 5.436713|


|   |expr                  |      min|        lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colRanks              | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(mc.cores=2L) | 1.001678| 0.9999597| 0.9933119| 1.001342| 1.000952| 0.6831793|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 3.865337| 3.877992| 4.021309| 3.909015| 4.096415| 5.397142|
|2  |rowRanks(mc.cores=2L) | 3.863430| 3.881108| 4.015595| 3.916570| 4.019695| 5.491287|


|   |expr                  |       min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|---------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowRanks              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 0.9995066| 1.000803| 0.9985791| 1.001933| 0.9812713| 1.017443|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on integer+1000x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.865337| 3.877992| 4.021309| 3.909015| 4.096415| 5.397142|
|1  |colRanks | 3.905637| 3.920106| 4.085280| 3.926518| 3.957580| 7.957959|


|   |expr     |      min|      lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|-------:|--------:|--------:|---------:|--------:|
|2  |rowRanks | 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colRanks | 1.010426| 1.01086| 1.015908| 1.004477| 0.9661081| 1.474476|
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
Ncells  778480 41.6    1442291 77.1  1442291  77.1
Vcells 1225214  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778465 41.6    1442291 77.1  1442291  77.1
Vcells 1225342  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks              | 0.013527| 0.0141460| 0.0143945| 0.014350| 0.0146010| 0.017790|
|2  |colRanks(mc.cores=2L) | 0.013530| 0.0142895| 0.0150221| 0.014488| 0.0147715| 0.059662|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 1.000222| 1.010144| 1.043601| 1.009617| 1.011677| 3.353682|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanks              | 0.009183| 0.0095150| 0.0097754| 0.0096965| 0.009974| 0.013351|
|2  |rowRanks(mc.cores=2L) | 0.009083| 0.0096285| 0.0101316| 0.0098335| 0.010009| 0.040983|


|   |expr                  |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(mc.cores=2L) | 0.9891103| 1.011929| 1.036439| 1.014129| 1.003509| 3.069658|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|    mean|  median|     uq|    max|
|:--|:--------|------:|------:|-------:|-------:|------:|------:|
|2  |rowRanks |  9.183|  9.515|  9.7754|  9.6965|  9.974| 13.351|
|1  |colRanks | 13.527| 14.146| 14.3945| 14.3500| 14.601| 17.790|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.473048| 1.486705| 1.472523| 1.479915| 1.463906| 1.332485|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778510 41.6    1442291 77.1  1442291  77.1
Vcells 1225229  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778501 41.6    1442291 77.1  1442291  77.1
Vcells 1235267  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanks              | 0.381466| 0.3832955| 0.4018413| 0.3845585| 0.386681| 1.984822|
|2  |colRanks(mc.cores=2L) | 0.381128| 0.3833830| 0.3872443| 0.3847645| 0.387988| 0.443750|


|   |expr                  |       min|       lq|      mean|   median|      uq|       max|
|:--|:---------------------|---------:|--------:|---------:|--------:|-------:|---------:|
|1  |colRanks              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |colRanks(mc.cores=2L) | 0.9991139| 1.000228| 0.9636747| 1.000536| 1.00338| 0.2235717|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.358946| 0.360640| 0.3632011| 0.3615355| 0.3633565| 0.417161|
|1  |rowRanks              | 0.358392| 0.360572| 0.3626317| 0.3616300| 0.3634045| 0.400197|


|   |expr                  |       min|        lq|      mean|   median|       uq|       max|
|:--|:---------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 0.9984566| 0.9998114| 0.9984323| 1.000261| 1.000132| 0.9593346|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 358.392| 360.5720| 362.6317| 361.6300| 363.4045|  400.197|
|1  |colRanks | 381.466| 383.2955| 401.8413| 384.5585| 386.6810| 1984.822|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.064382| 1.063021| 1.108125| 1.063403| 1.064051| 4.959612|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778545 41.6    1442291 77.1  1442291  77.1
Vcells 1226045  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778536 41.6    1442291 77.1  1442291  77.1
Vcells 1236083  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks              | 0.525185| 0.5274535| 0.5374823| 0.5285295| 0.5308745| 0.665601|
|2  |colRanks(mc.cores=2L) | 0.524729| 0.5278485| 0.5532349| 0.5292565| 0.5344105| 2.053280|


|   |expr                  |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(mc.cores=2L) | 0.9991317| 1.000749| 1.029308| 1.001375| 1.006661| 3.084851|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.489038| 0.4910720| 0.4975525| 0.4921425| 0.4937235| 0.610585|
|1  |rowRanks              | 0.489058| 0.4911125| 0.4957749| 0.4921895| 0.4938925| 0.542133|


|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 1.000041| 1.000082| 0.9964275| 1.000096| 1.000342| 0.8878911|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x10 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks | 489.058| 491.1125| 495.7749| 492.1895| 493.8925| 542.133|
|1  |colRanks | 525.185| 527.4535| 537.4823| 528.5295| 530.8745| 665.601|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.073871| 1.073997| 1.084126| 1.073833| 1.074879| 1.227745|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778577 41.6    1442291 77.1  1442291  77.1
Vcells 1227010  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778571 41.6    1442291 77.1  1442291  77.1
Vcells 1237053  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanks              | 0.256797| 0.2586105| 0.2756193| 0.2593815| 0.261834| 1.740281|
|2  |colRanks(mc.cores=2L) | 0.256314| 0.2586410| 0.2610176| 0.2597020| 0.261522| 0.287572|


|   |expr                  |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colRanks              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colRanks(mc.cores=2L) | 0.9981191| 1.000118| 0.9470221| 1.001236| 0.9988084| 0.1652446|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanks(mc.cores=2L) | 0.242843| 0.2445320| 0.2502663| 0.2471365| 0.2520620| 0.313565|
|1  |rowRanks              | 0.241877| 0.2442355| 0.2495549| 0.2474800| 0.2526345| 0.273588|


|   |expr                  |       min|        lq|      mean|  median|       uq|       max|
|:--|:---------------------|---------:|---------:|---------:|-------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|1  |rowRanks              | 0.9960221| 0.9987875| 0.9971575| 1.00139| 1.002271| 0.8725081|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+10x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 241.877| 244.2355| 249.5549| 247.4800| 252.6345|  273.588|
|1  |colRanks | 256.797| 258.6105| 275.6193| 259.3815| 261.8340| 1740.281|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.061684| 1.058857| 1.104443| 1.048091| 1.036414| 6.360955|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778614 41.6    1442291 77.1  1442291  77.1
Vcells 1227035  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778608 41.6    1442291 77.1  1442291  77.1
Vcells 1327078 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 3.730475| 3.746824| 3.979258| 3.756531| 3.964027| 7.676732|
|1  |colRanks              | 3.725893| 3.748914| 3.884338| 3.757995| 3.842198| 5.311251|


|   |expr                  |       min|       lq|      mean|  median|        uq|       max|
|:--|:---------------------|---------:|--------:|---------:|-------:|---------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.0000000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|1  |colRanks              | 0.9987717| 1.000558| 0.9761462| 1.00039| 0.9692662| 0.6918635|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(mc.cores=2L) | 3.557949| 3.603778| 3.716823| 3.622104| 3.709995| 5.194028|
|1  |rowRanks              | 3.532043| 3.604074| 3.739238| 3.629475| 3.713551| 5.101375|


|   |expr                  |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks(mc.cores=2L) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanks              | 0.9927188| 1.000082| 1.006031| 1.002035| 1.000958| 0.9821616|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+100x1000 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.532043| 3.604074| 3.739238| 3.629475| 3.713551| 5.101375|
|1  |colRanks | 3.725893| 3.748914| 3.884338| 3.757995| 3.842198| 5.311251|


|   |expr     |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colRanks | 1.054883| 1.040188| 1.038805| 1.03541| 1.034642| 1.041141|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778652 41.6    1442291 77.1  1442291  77.1
Vcells 1228197  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `colRanks(mc.cores=2L)` = colRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778646 41.6    1442291 77.1  1442291  77.1
Vcells 1328240 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `rowRanks(mc.cores=2L)` = rowRanks(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(mc.cores=2L) | 4.996168| 5.013485| 5.833573| 5.032771| 5.201016| 64.46137|
|1  |colRanks              | 4.994689| 5.012729| 5.199964| 5.035107| 5.151846|  6.62481|


|   |expr                  |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |colRanks(mc.cores=2L) | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colRanks              | 0.999704| 0.9998493| 0.8913858| 1.000464| 0.9905461| 0.1027718|
_Table: Benchmarking of rowRanks() and rowRanks(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks              | 4.833042| 4.855948| 4.993782| 4.861877| 4.897080| 6.884761|
|2  |rowRanks(mc.cores=2L) | 4.851700| 4.856808| 4.979263| 4.871517| 4.894944| 6.378372|


|   |expr                  |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowRanks              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanks(mc.cores=2L) | 1.003861| 1.000177| 0.9970926| 1.001983| 0.9995638| 0.9264478|
_Figure: Benchmarking of colRanks() and colRanks(mc.cores=2L)() on double+1000x100 data  as well as rowRanks() and rowRanks(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 4.833042| 4.855948| 4.993782| 4.861877| 4.897080| 6.884761|
|1  |colRanks | 4.994689| 5.012729| 5.199964| 5.035107| 5.151846| 6.624810|


|   |expr     |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colRanks | 1.033446| 1.032287| 1.041288| 1.03563| 1.052024| 0.9622426|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
Total processing time was 15.71 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:52:49 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



