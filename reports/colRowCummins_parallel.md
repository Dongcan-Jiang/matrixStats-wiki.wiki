





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks on multicore processing

This report benchmark the performance of colCummins() and rowCummins() on multicore processing.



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
Ncells 610999 32.7    1168576 62.5  1168576  62.5
Vcells 943195  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609898 32.6    1168576 62.5  1168576  62.5
Vcells 940302  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins              | 0.002481| 0.0027205| 0.0028723| 0.0028220| 0.002992| 0.003498|
|2  |colCummins(mc.cores=2L) | 0.002568| 0.0028200| 0.0032699| 0.0029735| 0.003233| 0.027056|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 1.035066| 1.036574| 1.138419| 1.053685| 1.080548| 7.734705|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.002496| 0.0026855| 0.0028794| 0.0028400| 0.0030275| 0.004223|
|2  |rowCummins(mc.cores=2L) | 0.002636| 0.0028340| 0.0031994| 0.0030025| 0.0031530| 0.021255|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 1.05609| 1.055297| 1.111128| 1.057218| 1.041453| 5.033152|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+10x10 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|   max|
|:--|:----------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCummins | 2.481| 2.7205| 2.87230|  2.822| 2.9920| 3.498|
|2  |rowCummins | 2.496| 2.6855| 2.87937|  2.840| 3.0275| 4.223|


|   |expr       |      min|        lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCummins | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins | 1.006046| 0.9871347| 1.002461| 1.006379| 1.011865| 1.207261|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609960 32.6    1168576 62.5  1168576  62.5
Vcells 941327  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609954 32.6    1168576 62.5  1168576  62.5
Vcells 946370  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.026583| 0.0270160| 0.0291422| 0.0273585| 0.0315240| 0.045348|
|2  |colCummins(mc.cores=2L) | 0.026726| 0.0271225| 0.0289001| 0.0274065| 0.0314775| 0.036214|


|   |expr                    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCummins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 1.005379| 1.003942| 0.9916945| 1.001755| 0.9985249| 0.7985799|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.016562| 0.0168955| 0.0172097| 0.0170440| 0.0172740| 0.023104|
|2  |rowCummins(mc.cores=2L) | 0.016509| 0.0169600| 0.0174774| 0.0171455| 0.0173385| 0.036216|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.9967999| 1.003818| 1.015559| 1.005955| 1.003734| 1.567521|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+100x100 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|     uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowCummins | 16.562| 16.8955| 17.20969| 17.0440| 17.274| 23.104|
|1  |colCummins | 26.583| 27.0160| 29.14218| 27.3585| 31.524| 45.348|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.60506| 1.599006| 1.693359| 1.605169| 1.824939| 1.962777|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609995 32.6    1168576 62.5  1168576  62.5
Vcells 941560  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609989 32.6    1168576 62.5  1168576  62.5
Vcells 946603  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins              | 0.027776| 0.0280725| 0.0285768| 0.028211| 0.0284760| 0.047880|
|2  |colCummins(mc.cores=2L) | 0.027790| 0.0281525| 0.0284893| 0.028284| 0.0285305| 0.033512|


|   |expr                    |      min|      lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colCummins              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 1.000504| 1.00285| 0.9969395| 1.002588| 1.001914| 0.6999165|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.019636| 0.019872| 0.0203811| 0.0200190| 0.0201795| 0.039315|
|2  |rowCummins(mc.cores=2L) | 0.019695| 0.019976| 0.0202840| 0.0201945| 0.0203900| 0.023133|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(mc.cores=2L) | 1.003005| 1.005233| 0.9952377| 1.008767| 1.010431| 0.5884014|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+1000x10 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|    max|
|:--|:----------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins | 19.636| 19.8720| 20.38106| 20.019| 20.1795| 39.315|
|1  |colCummins | 27.776| 28.0725| 28.57677| 28.211| 28.4760| 47.880|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.414545| 1.412666| 1.402124| 1.409211| 1.411135| 1.217856|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610030 32.6    1168576 62.5  1168576  62.5
Vcells 942132  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610024 32.6    1168576 62.5  1168576  62.5
Vcells 947175  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.020245| 0.020522| 0.0211731| 0.0206735| 0.0210045| 0.043413|
|2  |colCummins(mc.cores=2L) | 0.019997| 0.020584| 0.0211950| 0.0207830| 0.0211225| 0.028921|


|   |expr                    |       min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 0.9877501| 1.003021| 1.001035| 1.005297| 1.005618| 0.6661829|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.014602| 0.0150045| 0.0152070| 0.0151375| 0.0153010| 0.017415|
|2  |rowCummins(mc.cores=2L) | 0.014523| 0.0151260| 0.0156523| 0.0152975| 0.0155665| 0.037473|


|   |expr                    |       min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.9945898| 1.008098| 1.029281| 1.01057| 1.017352| 2.151766|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+10x1000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins | 14.602| 15.0045| 15.20704| 15.1375| 15.3010| 17.415|
|1  |colCummins | 20.245| 20.5220| 21.17312| 20.6735| 21.0045| 43.413|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.386454| 1.367723| 1.392324| 1.365714| 1.372753| 2.492851|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610067 32.6    1168576 62.5  1168576  62.5
Vcells 942517  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610061 32.6    1168576 62.5  1168576  62.5
Vcells 992560  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.242515| 0.243106| 0.2970988| 0.2435695| 0.2509830| 1.463128|
|1  |colCummins              | 0.242521| 0.243018| 0.2614272| 0.2445740| 0.2507825| 1.463370|


|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colCummins              | 1.000025| 0.999638| 0.8799335| 1.004124| 0.9992011| 1.000165|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.120147| 0.1209995| 0.1467756| 0.1219995| 0.1228860| 1.320991|
|2  |rowCummins(mc.cores=2L) | 0.119759| 0.1211820| 0.1597429| 0.1223660| 0.1233715| 1.379815|


|   |expr                    |       min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCummins(mc.cores=2L) | 0.9967706| 1.001508| 1.088347| 1.003004| 1.003951| 1.04453|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+100x1000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 120.147| 120.9995| 146.7756| 121.9995| 122.8860| 1320.991|
|1  |colCummins | 242.521| 243.0180| 261.4272| 244.5740| 250.7825| 1463.370|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 2.018536| 2.008421| 1.781135| 2.004713| 2.040774| 1.107782|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610106 32.6    1168576 62.5  1168576  62.5
Vcells 943068  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610100 32.6    1168576 62.5  1168576  62.5
Vcells 993111  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.254128| 0.254581| 0.2682308| 0.2548125| 0.2553810| 1.520311|
|2  |colCummins(mc.cores=2L) | 0.254206| 0.254803| 0.3042228| 0.2550245| 0.2558395| 1.546134|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 1.000307| 1.000872| 1.134183| 1.000832| 1.001795| 1.016985|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.139655| 0.140432| 0.1538266| 0.140835| 0.1413225| 1.348216|
|2  |rowCummins(mc.cores=2L) | 0.139564| 0.140503| 0.1910844| 0.140937| 0.1417510| 1.379378|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.9993484| 1.000506| 1.242206| 1.000724| 1.003032| 1.023114|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+1000x100 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 139.655| 140.432| 153.8266| 140.8350| 141.3225| 1348.216|
|1  |colCummins | 254.128| 254.581| 268.2308| 254.8125| 255.3810| 1520.311|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCummins | 1.819684| 1.812842| 1.743722| 1.809298| 1.80708| 1.127646|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x100,benchmark.png)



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
Ncells  610150 32.6    1168576 62.5  1168576  62.5
Vcells 1059419  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610135 32.6    1168576 62.5  1168576  62.5
Vcells 1059547  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.002784| 0.002946| 0.0030521| 0.0030165| 0.0031085| 0.003482|
|2  |colCummins(mc.cores=2L) | 0.002931| 0.003066| 0.0033781| 0.0031340| 0.0032505| 0.022402|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 1.052802| 1.040733| 1.106802| 1.038952| 1.045681| 6.433659|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.002811| 0.0030075| 0.0031731| 0.003106| 0.0031965| 0.006478|
|2  |rowCummins(mc.cores=2L) | 0.002870| 0.0031075| 0.0034316| 0.003225| 0.0033545| 0.021529|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 1.020989| 1.03325| 1.081443| 1.038313| 1.049429| 3.323402|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+10x10 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|   max|
|:--|:----------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCummins | 2.784| 2.9460| 3.05209| 3.0165| 3.1085| 3.482|
|2  |rowCummins | 2.811| 3.0075| 3.17314| 3.1060| 3.1965| 6.478|


|   |expr       |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCummins | 1.009698| 1.020876| 1.039661| 1.02967| 1.028309| 1.860425|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610168 32.6    1168576 62.5  1168576  62.5
Vcells 1059414  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610171 32.6    1168576 62.5  1168576  62.5
Vcells 1069472  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.049747| 0.0500105| 0.0505609| 0.0501875| 0.0504815| 0.068708|
|2  |colCummins(mc.cores=2L) | 0.049925| 0.0501590| 0.0628791| 0.0503305| 0.0505415| 1.270212|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |colCummins(mc.cores=2L) | 1.003578| 1.002969| 1.243629| 1.002849| 1.001189| 18.4871|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.045686| 0.0460725| 0.0598953| 0.0462165| 0.0464630| 1.379993|
|2  |rowCummins(mc.cores=2L) | 0.045853| 0.0461305| 0.0467819| 0.0462790| 0.0468155| 0.065649|


|   |expr                    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 1.003655| 1.001259| 0.7810614| 1.001352| 1.007587| 0.047572|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+100x100 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins | 45.686| 46.0725| 59.89528| 46.2165| 46.4630| 1379.993|
|1  |colCummins | 49.747| 50.0105| 50.56094| 50.1875| 50.4815|   68.708|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.088889| 1.085474| 0.8441557| 1.085922| 1.086488| 0.0497887|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610212 32.6    1168576 62.5  1168576  62.5
Vcells 1060242  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610206 32.6    1168576 62.5  1168576  62.5
Vcells 1070285  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.047858| 0.048095| 0.0609954| 0.0482115| 0.0485065| 1.264237|
|2  |colCummins(mc.cores=2L) | 0.048002| 0.048214| 0.0487100| 0.0483710| 0.0485830| 0.058912|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 1.003009| 1.002474| 0.7985846| 1.003308| 1.001577| 0.0465989|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.047665| 0.0479880| 0.0486781| 0.048144| 0.0483895| 0.067062|
|2  |rowCummins(mc.cores=2L) | 0.047651| 0.0480505| 0.0606627| 0.048264| 0.0485430| 1.248438|


|   |expr                    |       min|       lq|   mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.0000| 1.000000| 1.000000|  1.00000|
|2  |rowCummins(mc.cores=2L) | 0.9997063| 1.001302| 1.2462| 1.002493| 1.003172| 18.61618|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+1000x10 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|      uq|      max|
|:--|:----------|------:|------:|--------:|-------:|-------:|--------:|
|2  |rowCummins | 47.665| 47.988| 48.67811| 48.1440| 48.3895|   67.062|
|1  |colCummins | 47.858| 48.095| 60.99540| 48.2115| 48.5065| 1264.237|


|   |expr       |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colCummins | 1.004049| 1.00223| 1.253035| 1.001402| 1.002418| 18.85176|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610247 32.6    1168576 62.5  1168576  62.5
Vcells 1061218  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610241 32.6    1168576 62.5  1168576  62.5
Vcells 1071261  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.055731| 0.0559735| 0.0692717| 0.0561495| 0.0563845| 1.322144|
|2  |colCummins(mc.cores=2L) | 0.055771| 0.0560490| 0.0564212| 0.0562110| 0.0564990| 0.060514|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 1.000718| 1.001349| 0.8144909| 1.001095| 1.002031| 0.0457696|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.045374| 0.045729| 0.0459958| 0.0458675| 0.0460005| 0.052033|
|2  |rowCummins(mc.cores=2L) | 0.045593| 0.045869| 0.0589138| 0.0461175| 0.0464155| 1.277228|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |rowCummins(mc.cores=2L) | 1.004827| 1.003062| 1.280853| 1.005451| 1.009022| 24.5465|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+10x1000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins | 45.374| 45.7290| 45.99580| 45.8675| 46.0005|   52.033|
|1  |colCummins | 55.731| 55.9735| 69.27175| 56.1495| 56.3845| 1322.144|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colCummins | 1.228258| 1.224026| 1.506045| 1.224167| 1.225737| 25.40972|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610284 32.6    1168576 62.5  1168576  62.5
Vcells 1061243  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610278 32.6    1168576 62.5  1168576  62.5
Vcells 1161286  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.457202| 0.4581090| 0.5381723| 0.4629475| 0.4994815| 1.807683|
|1  |colCummins              | 0.456868| 0.4578295| 0.5518952| 0.4629800| 0.4993495| 1.816223|


|   |expr                    |       min|        lq|     mean|  median|        uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|-------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|1  |colCummins              | 0.9992695| 0.9993899| 1.025499| 1.00007| 0.9997357| 1.004724|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |rowCummins(mc.cores=2L) | 0.422977| 0.423861| 0.4911954| 0.4244695| 0.428113| 1.720669|
|1  |rowCummins              | 0.422943| 0.423856| 0.5182666| 0.4249025| 0.431294| 1.691694|


|   |expr                    |       min|        lq|     mean|  median|      uq|       max|
|:--|:-----------------------|---------:|---------:|--------:|-------:|-------:|---------:|
|2  |rowCummins(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.00000| 1.0000000|
|1  |rowCummins              | 0.9999196| 0.9999882| 1.055113| 1.00102| 1.00743| 0.9831606|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+100x1000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 422.943| 423.8560| 518.2666| 424.9025| 431.2940| 1691.694|
|1  |colCummins | 456.868| 457.8295| 551.8952| 462.9800| 499.3495| 1816.223|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.080212| 1.080153| 1.064887| 1.089615| 1.157794| 1.073612|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610322 32.6    1168576 62.5  1168576  62.5
Vcells 1062411  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610316 32.6    1168576 62.5  1168576  62.5
Vcells 1162454  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.451269| 0.4518345| 0.5430488| 0.4524565| 0.4648385| 1.975767|
|2  |colCummins(mc.cores=2L) | 0.451341| 0.4519105| 0.5257445| 0.4527260| 0.4656050| 1.901718|


|   |expr                    |     min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 1.00016| 1.000168| 0.9681349| 1.000596| 1.001649| 0.9625214|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowCummins(mc.cores=2L) | 0.430375| 0.4313855| 0.5418889| 0.4561455| 0.470174| 1.789521|
|1  |rowCummins              | 0.429944| 0.4314050| 0.5155470| 0.4561485| 0.469938| 1.788964|


|   |expr                    |       min|       lq|      mean|   median|        uq|       max|
|:--|:-----------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCummins(mc.cores=2L) | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowCummins              | 0.9989985| 1.000045| 0.9513888| 1.000007| 0.9994981| 0.9996887|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+1000x100 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins | 451.269| 451.8345| 543.0488| 452.4565| 464.8385| 1975.767|
|2  |rowCummins | 429.944| 431.4050| 515.5470| 456.1485| 469.9380| 1788.964|


|   |expr       |       min|        lq|      mean|  median|      uq|       max|
|:--|:----------|---------:|---------:|---------:|-------:|-------:|---------:|
|1  |colCummins | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.00000| 1.0000000|
|2  |rowCummins | 0.9527444| 0.9547854| 0.9493567| 1.00816| 1.01097| 0.9054529|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
Total processing time was 8.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCummins_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:39:51 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



