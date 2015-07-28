





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks on multicore processing

This report benchmark the performance of colDiffs() and rowDiffs() on multicore processing.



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
Ncells 615987 32.9    1168576 62.5  1168576  62.5
Vcells 947263  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614880 32.9    1168576 62.5  1168576  62.5
Vcells 944360  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.002432| 0.0025935| 0.0027202| 0.0026895| 0.0028450| 0.003273|
|2  |colDiffs(mc.cores=2L) | 0.002581| 0.0027220| 0.0030830| 0.0028245| 0.0029325| 0.025608|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.061266| 1.049547| 1.133369| 1.050195| 1.030756| 7.824015|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.002324| 0.0025035| 0.0026337| 0.002596| 0.0027175| 0.004012|
|2  |rowDiffs(mc.cores=2L) | 0.002502| 0.0026350| 0.0029573| 0.002767| 0.0028820| 0.020534|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.076592| 1.052526| 1.122837| 1.065871| 1.060534| 5.118146|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|   max|
|:--|:--------|-----:|------:|-------:|------:|------:|-----:|
|2  |rowDiffs | 2.324| 2.5035| 2.63374| 2.5960| 2.7175| 4.012|
|1  |colDiffs | 2.432| 2.5935| 2.72020| 2.6895| 2.8450| 3.273|


|   |expr     |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.046472| 1.03595| 1.032828| 1.036017| 1.046918| 0.8158026|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614942 32.9    1168576 62.5  1168576  62.5
Vcells 945385  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614936 32.9    1168576 62.5  1168576  62.5
Vcells 950428  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.013991| 0.0144905| 0.0168501| 0.0161540| 0.0187875| 0.033506|
|2  |colDiffs(mc.cores=2L) | 0.014195| 0.0146840| 0.0169425| 0.0183295| 0.0188620| 0.019788|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 1.014581| 1.013354| 1.005485| 1.134672| 1.003965| 0.5905808|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs              | 0.014099| 0.014353| 0.0146020| 0.0144575| 0.014615| 0.022226|
|2  |rowDiffs(mc.cores=2L) | 0.014144| 0.014459| 0.0149354| 0.0146020| 0.014855| 0.033698|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.003192| 1.007385| 1.022835| 1.009995| 1.016422| 1.516152|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 14.099| 14.3530| 14.60196| 14.4575| 14.6150| 22.226|
|1  |colDiffs | 13.991| 14.4905| 16.85012| 16.1540| 18.7875| 33.506|


|   |expr     |       min|      lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 0.9923399| 1.00958| 1.153963| 1.117344| 1.285494| 1.507514|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614977 32.9    1168576 62.5  1168576  62.5
Vcells 945618  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614971 32.9    1168576 62.5  1168576  62.5
Vcells 950661  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.013971| 0.0141710| 0.0146501| 0.0143075| 0.014445| 0.033645|
|2  |colDiffs(mc.cores=2L) | 0.013894| 0.0143005| 0.0144568| 0.0144225| 0.014561| 0.015455|


|   |expr                  |       min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|---------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 0.9944886| 1.009138| 0.9868021| 1.008038| 1.008031| 0.459355|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.012838| 0.0132055| 0.0136835| 0.013336| 0.0135225| 0.032104|
|2  |rowDiffs(mc.cores=2L) | 0.012959| 0.0132585| 0.0135622| 0.013414| 0.0136860| 0.015253|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(mc.cores=2L) | 1.009425| 1.004013| 0.991136| 1.005849| 1.012091| 0.4751121|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 12.838| 13.2055| 13.68351| 13.3360| 13.5225| 32.104|
|1  |colDiffs | 13.971| 14.1710| 14.65011| 14.3075| 14.4450| 33.645|


|   |expr     |      min|       lq|    mean|   median|      uq|   max|
|:--|:--------|--------:|--------:|-------:|--------:|-------:|-----:|
|2  |rowDiffs | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000|
|1  |colDiffs | 1.088254| 1.073114| 1.07064| 1.072848| 1.06822| 1.048|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615012 32.9    1168576 62.5  1168576  62.5
Vcells 946214  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615006 32.9    1168576 62.5  1168576  62.5
Vcells 951257  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.012077| 0.012372| 0.0134255| 0.0134425| 0.0137510| 0.031265|
|2  |colDiffs(mc.cores=2L) | 0.012113| 0.012512| 0.0132276| 0.0135190| 0.0137715| 0.017271|


|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 1.002981| 1.011316| 0.9852586| 1.005691| 1.001491| 0.5524068|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.013063| 0.0134225| 0.0136397| 0.0135645| 0.0137425| 0.015943|
|2  |rowDiffs(mc.cores=2L) | 0.013192| 0.0134870| 0.0140212| 0.0137055| 0.0139935| 0.032715|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.009875| 1.004805| 1.027969| 1.010395| 1.018264| 2.051998|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colDiffs | 12.077| 12.3720| 13.42548| 13.4425| 13.7510| 31.265|
|2  |rowDiffs | 13.063| 13.4225| 13.63967| 13.5645| 13.7425| 15.943|


|   |expr     |      min|       lq|     mean|   median|        uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs | 1.081643| 1.084909| 1.015954| 1.009076| 0.9993819| 0.5099312|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615049 32.9    1168576 62.5  1168576  62.5
Vcells 946601  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615043 32.9    1168576 62.5  1168576  62.5
Vcells 996644  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs              | 0.126416| 0.132420| 0.1458112| 0.132779| 0.133022| 1.417258|
|2  |colDiffs(mc.cores=2L) | 0.128433| 0.132369| 0.1867417| 0.132887| 0.133600| 1.465705|


|   |expr                  |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.015955| 0.9996149| 1.280709| 1.000813| 1.004345| 1.034184|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs              | 0.114986| 0.115593| 0.1293579| 0.115819| 0.116298| 1.359023|
|2  |rowDiffs(mc.cores=2L) | 0.115350| 0.115785| 0.1681306| 0.116192| 0.117666| 1.441553|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.003166| 1.001661| 1.299732| 1.003221| 1.011763| 1.060727|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|      uq|      max|
|:--|:--------|-------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs | 114.986| 115.593| 129.3579| 115.819| 116.298| 1359.023|
|1  |colDiffs | 126.416| 132.420| 145.8112| 132.779| 133.022| 1417.258|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.099403| 1.145571| 1.127192| 1.146435| 1.143803| 1.042851|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615087 32.9    1168576 62.5  1168576  62.5
Vcells 947065  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615081 32.9    1168576 62.5  1168576  62.5
Vcells 997108  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.116036| 0.1165585| 0.1295901| 0.1168335| 0.1170905| 1.336391|
|2  |colDiffs(mc.cores=2L) | 0.116359| 0.1168695| 0.1674746| 0.1171940| 0.1178985| 1.370422|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.002784| 1.002668| 1.292342| 1.003086| 1.006901| 1.025465|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.116281| 0.1197840| 0.1324372| 0.120008| 0.1203565| 1.337631|
|2  |rowDiffs(mc.cores=2L) | 0.117497| 0.1199305| 0.1704190| 0.120201| 0.1205305| 1.412979|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.010457| 1.001223| 1.286791| 1.001608| 1.001446| 1.056329|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 116.036| 116.5585| 129.5901| 116.8335| 117.0905| 1336.391|
|2  |rowDiffs | 116.281| 119.7840| 132.4372| 120.0080| 120.3565| 1337.631|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 1.002111| 1.027673| 1.02197| 1.027171| 1.027893| 1.000928|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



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
Ncells  615122 32.9    1168576 62.5  1168576  62.5
Vcells 1063360  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615116 32.9    1168576 62.5  1168576  62.5
Vcells 1063503  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs              | 0.002335| 0.0025480| 0.0026694| 0.002621| 0.0027235| 0.003486|
|2  |colDiffs(mc.cores=2L) | 0.002400| 0.0026335| 0.0029382| 0.002703| 0.0028360| 0.021586|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.027837| 1.033556| 1.100693| 1.031286| 1.041307| 6.192197|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.002586| 0.0027745| 0.0029133| 0.0028580| 0.0030050| 0.004125|
|2  |rowDiffs(mc.cores=2L) | 0.002755| 0.0028785| 0.0031667| 0.0029735| 0.0030465| 0.020647|


|   |expr                  |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.065352| 1.037484| 1.086973| 1.040413| 1.01381| 5.005333|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|   max|
|:--|:--------|-----:|------:|-------:|------:|------:|-----:|
|1  |colDiffs | 2.335| 2.5480| 2.66940|  2.621| 2.7235| 3.486|
|2  |rowDiffs | 2.586| 2.7745| 2.91333|  2.858| 3.0050| 4.125|


|   |expr     |      min|       lq|    mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|-------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000000|
|2  |rowDiffs | 1.107495| 1.088893| 1.09138| 1.090423| 1.10336| 1.183305|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615158 32.9    1168576 62.5  1168576  62.5
Vcells 1063385  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615152 32.9    1168576 62.5  1168576  62.5
Vcells 1073428  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.013478| 0.0138340| 0.0274996| 0.0139685| 0.0141815| 1.323454|
|2  |colDiffs(mc.cores=2L) | 0.013733| 0.0139725| 0.0145898| 0.0140865| 0.0143090| 0.028650|


|   |expr                  |     min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 1.01892| 1.010012| 0.5305451| 1.008448| 1.008991| 0.0216479|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.012425| 0.0127220| 0.0129912| 0.012845| 0.0130190| 0.018195|
|2  |rowDiffs(mc.cores=2L) | 0.012425| 0.0128015| 0.0261594| 0.012936| 0.0131055| 1.305766|


|   |expr                  | min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------|---:|--------:|--------:|--------:|--------:|-------:|
|1  |rowDiffs              |   1| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |rowDiffs(mc.cores=2L) |   1| 1.006249| 2.013619| 1.007084| 1.006644| 71.7651|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|      max|
|:--|:--------|------:|------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs | 12.425| 12.722| 12.99123| 12.8450| 13.0190|   18.195|
|1  |colDiffs | 13.478| 13.834| 27.49964| 13.9685| 14.1815| 1323.454|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs | 1.084748| 1.087408| 2.116785| 1.087466| 1.089293| 72.73724|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615193 32.9    1168576 62.5  1168576  62.5
Vcells 1064180  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615187 32.9    1168576 62.5  1168576  62.5
Vcells 1074223  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.011957| 0.0122375| 0.0250557| 0.0123455| 0.0124655| 1.253822|
|2  |colDiffs(mc.cores=2L) | 0.011953| 0.0122780| 0.0125578| 0.0124310| 0.0126285| 0.018189|


|   |expr                  |       min|      lq|      mean|   median|       uq|       max|
|:--|:---------------------|---------:|-------:|---------:|--------:|--------:|---------:|
|1  |colDiffs              | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 0.9996655| 1.00331| 0.5011933| 1.006926| 1.013076| 0.0145068|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.011776| 0.0119975| 0.0124269| 0.0121745| 0.0123565| 0.032740|
|2  |rowDiffs(mc.cores=2L) | 0.011842| 0.0121675| 0.0249519| 0.0122890| 0.0124770| 1.261159|


|   |expr                  |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 1.005605| 1.01417| 2.007899| 1.009405| 1.009752| 38.52043|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|      max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs | 11.776| 11.9975| 12.42689| 12.1745| 12.3565|   32.740|
|1  |colDiffs | 11.957| 12.2375| 25.05572| 12.3455| 12.4655| 1253.822|


|   |expr     |     min|       lq|    mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs | 1.01537| 1.020004| 2.01625| 1.014046| 1.008821| 38.29633|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615228 32.9    1168576 62.5  1168576  62.5
Vcells 1065128  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615222 32.9    1168576 62.5  1168576  62.5
Vcells 1075171  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.010803| 0.0111520| 0.0116710| 0.0112855| 0.011430| 0.031771|
|2  |colDiffs(mc.cores=2L) | 0.010855| 0.0112675| 0.0238889| 0.0113850| 0.011566| 1.252142|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colDiffs(mc.cores=2L) | 1.004814| 1.010357| 2.046868| 1.008817| 1.011899| 39.41148|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs              | 0.010714| 0.0112295| 0.0240846| 0.0113605| 0.011575| 1.263759|
|2  |rowDiffs(mc.cores=2L) | 0.011139| 0.0113400| 0.0119286| 0.0115395| 0.011766| 0.041193|


|   |expr                  |      min|      lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(mc.cores=2L) | 1.039668| 1.00984| 0.4952791| 1.015756| 1.016501| 0.0325956|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|      max|
|:--|:--------|------:|-------:|--------:|-------:|------:|--------:|
|1  |colDiffs | 10.803| 11.1520| 11.67096| 11.2855| 11.430|   31.771|
|2  |rowDiffs | 10.714| 11.2295| 24.08460| 11.3605| 11.575| 1263.759|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs | 0.9917615| 1.006949| 2.063635| 1.006646| 1.012686| 39.77712|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615265 32.9    1168576 62.5  1168576  62.5
Vcells 1065153  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615259 32.9    1168576 62.5  1168576  62.5
Vcells 1165196  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colDiffs(mc.cores=2L) | 0.094566| 0.0953495| 0.1587222| 0.0958355| 0.0964955| 1.339122|
|1  |colDiffs              | 0.094474| 0.0952930| 0.1707216| 0.0958675| 0.0966055| 1.346256|


|   |expr                  |       min|        lq|   mean|   median|      uq|      max|
|:--|:---------------------|---------:|---------:|------:|--------:|-------:|--------:|
|2  |colDiffs(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000| 1.000000| 1.00000| 1.000000|
|1  |colDiffs              | 0.9990271| 0.9994074| 1.0756| 1.000334| 1.00114| 1.005327|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.091914| 0.1021315| 0.1941582| 0.1029690| 0.1040785| 1.399527|
|2  |rowDiffs(mc.cores=2L) | 0.092290| 0.1025605| 0.1690843| 0.1030695| 0.1041515| 1.470772|


|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.004091| 1.004201| 0.8708588| 1.000976| 1.000701| 1.050906|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|       lq|     mean|   median|       uq|      max|
|:--|:--------|------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 94.474|  95.2930| 170.7216|  95.8675|  96.6055| 1346.256|
|2  |rowDiffs | 91.914| 102.1315| 194.1582| 102.9690| 104.0785| 1399.527|


|   |expr     |       min|       lq|    mean|   median|       uq|     max|
|:--|:--------|---------:|--------:|-------:|--------:|--------:|-------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs | 0.9729026| 1.071763| 1.13728| 1.074076| 1.077356| 1.03957|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615303 32.9    1168576 62.5  1168576  62.5
Vcells 1066290  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615297 32.9    1168576 62.5  1168576  62.5
Vcells 1166333  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.091356| 0.0923285| 0.1682920| 0.0929385| 0.093621| 1.373002|
|2  |colDiffs(mc.cores=2L) | 0.091624| 0.0927490| 0.1552364| 0.0931365| 0.093869| 1.337809|


|   |expr                  |      min|       lq|      mean|  median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 1.002934| 1.004554| 0.9224226| 1.00213| 1.002649| 0.9743678|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.095982| 0.096899| 0.1601140| 0.097349| 0.0979805| 1.336432|
|2  |rowDiffs(mc.cores=2L) | 0.096206| 0.097001| 0.1838543| 0.097375| 0.0979450| 1.331150|


|   |expr                  |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs(mc.cores=2L) | 1.002334| 1.001053| 1.148271| 1.000267| 0.9996377| 0.9960477|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|    mean|  median|      uq|      max|
|:--|:--------|------:|-------:|-------:|-------:|-------:|--------:|
|1  |colDiffs | 91.356| 92.3285| 168.292| 92.9385| 93.6210| 1373.002|
|2  |rowDiffs | 95.982| 96.8990| 160.114| 97.3490| 97.9805| 1336.432|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.050637| 1.049503| 0.951406| 1.047456| 1.046565| 0.9733649|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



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
Total processing time was 7.75 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowDiffs_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:41:44 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



