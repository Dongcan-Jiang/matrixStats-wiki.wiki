





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks on multicore processing

This report benchmark the performance of colAnyMissings() and rowAnyMissings() on multicore processing.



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604443 32.3    1168576 62.5  1168576  62.5
Vcells 935183  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604039 32.3    1168576 62.5  1168576  62.5
Vcells 934322  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings              | 0.003651| 0.0037860| 0.0041905| 0.0038910| 0.004236| 0.012576|
|2  |colAnyMissings(mc.cores=2L) | 0.003713| 0.0038825| 0.0050040| 0.0040395| 0.004404| 0.080269|


|   |expr                        |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.016982| 1.025489| 1.194136| 1.038165| 1.03966| 6.382713|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings              | 0.004160| 0.0043975| 0.0046896| 0.0045575| 0.004800| 0.011109|
|2  |rowAnyMissings(mc.cores=2L) | 0.004196| 0.0044675| 0.0054162| 0.0046230| 0.004871| 0.076610|


|   |expr                        |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnyMissings(mc.cores=2L) | 1.008654| 1.015918| 1.154937| 1.014372| 1.014792| 6.89621|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnyMissings | 3.651| 3.7860| 4.19052| 3.8910| 4.236| 12.576|
|2  |rowAnyMissings | 4.160| 4.3975| 4.68957| 4.5575| 4.800| 11.109|


|   |expr           |      min|       lq|    mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.139414| 1.161516| 1.11909| 1.171293| 1.133144| 0.8833492|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604133 32.3    1168576 62.5  1168576  62.5
Vcells 935405  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604127 32.3    1168576 62.5  1168576  62.5
Vcells 940448  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.010373| 0.010641| 0.0113031| 0.0108155| 0.0111380| 0.043822|
|2  |colAnyMissings(mc.cores=2L) | 0.010301| 0.010716| 0.0110953| 0.0108580| 0.0111225| 0.022818|


|   |expr                        |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colAnyMissings              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colAnyMissings(mc.cores=2L) | 0.9930589| 1.007048| 0.9816183| 1.003929| 0.9986084| 0.5206974|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings              | 0.013211| 0.0136135| 0.0139124| 0.013781| 0.0139765| 0.022393|
|2  |rowAnyMissings(mc.cores=2L) | 0.013378| 0.0136235| 0.0142417| 0.013847| 0.0140525| 0.036840|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.012641| 1.000735| 1.023671| 1.004789| 1.005438| 1.645157|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 10.373| 10.6410| 11.30308| 10.8155| 11.1380| 43.822|
|2  |rowAnyMissings | 13.211| 13.6135| 13.91240| 13.7810| 13.9765| 22.393|


|   |expr           |      min|       lq|    mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.273595| 1.279344| 1.23085| 1.27419| 1.254848| 0.510999|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604168 32.3    1168576 62.5  1168576  62.5
Vcells 935639  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604162 32.3    1168576 62.5  1168576  62.5
Vcells 940682  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.009344| 0.0095745| 0.0100142| 0.0097635| 0.0099100| 0.032469|
|2  |colAnyMissings(mc.cores=2L) | 0.009420| 0.0096745| 0.0098802| 0.0098465| 0.0100225| 0.010838|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(mc.cores=2L) | 1.008134| 1.010444| 0.986616| 1.008501| 1.011352| 0.3337953|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings              | 0.013798| 0.013936| 0.0144964| 0.014078| 0.0142815| 0.036125|
|2  |rowAnyMissings(mc.cores=2L) | 0.013813| 0.014003| 0.0142290| 0.014088| 0.0142090| 0.023030|


|   |expr                        |      min|       lq|      mean|  median|        uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|-------:|---------:|---------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.001087| 1.004808| 0.9815527| 1.00071| 0.9949235| 0.6375087|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings |  9.344|  9.5745| 10.01422|  9.7635|  9.9100| 32.469|
|2  |rowAnyMissings | 13.798| 13.9360| 14.49642| 14.0780| 14.2815| 36.125|


|   |expr           |     min|       lq|     mean|   median|      uq|    max|
|:--|:--------------|-------:|--------:|--------:|--------:|-------:|------:|
|1  |colAnyMissings | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000|
|2  |rowAnyMissings | 1.47667| 1.455533| 1.447583| 1.441901| 1.44112| 1.1126|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604203 32.3    1168576 62.5  1168576  62.5
Vcells 936282  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604197 32.3    1168576 62.5  1168576  62.5
Vcells 941325  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings              | 0.011837| 0.0121005| 0.0125101| 0.0122165| 0.012397| 0.034623|
|2  |colAnyMissings(mc.cores=2L) | 0.011746| 0.0121425| 0.0123592| 0.0123070| 0.012535| 0.014858|


|   |expr                        |       min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnyMissings              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(mc.cores=2L) | 0.9923122| 1.003471| 0.9879361| 1.007408| 1.011132| 0.4291367|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.015657| 0.0161415| 0.0171340| 0.0163160| 0.0165255| 0.032789|
|2  |rowAnyMissings(mc.cores=2L) | 0.015779| 0.0161370| 0.0175287| 0.0163605| 0.0166965| 0.054775|


|   |expr                        |      min|        lq|    mean|   median|       uq|     max|
|:--|:---------------------------|--------:|---------:|-------:|--------:|--------:|-------:|
|1  |rowAnyMissings              | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowAnyMissings(mc.cores=2L) | 1.007792| 0.9997212| 1.02304| 1.002727| 1.010348| 1.67053|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 11.837| 12.1005| 12.51010| 12.2165| 12.3970| 34.623|
|2  |rowAnyMissings | 15.657| 16.1415| 17.13396| 16.3160| 16.5255| 32.789|


|   |expr           |      min|       lq|    mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.322717| 1.333953| 1.36961| 1.335571| 1.333024| 0.9470294|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604240 32.3    1168576 62.5  1168576  62.5
Vcells 936682  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604234 32.3    1168576 62.5  1168576  62.5
Vcells 986725  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.068997| 0.069281| 0.0701126| 0.0694680| 0.0696660| 0.090855|
|2  |colAnyMissings(mc.cores=2L) | 0.069039| 0.069360| 0.0698623| 0.0695145| 0.0696915| 0.094388|


|   |expr                        |      min|      lq|      mean|   median|       uq|      max|
|:--|:---------------------------|--------:|-------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.000609| 1.00114| 0.9964297| 1.000669| 1.000366| 1.038886|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings              | 0.091545| 0.0918755| 0.0924187| 0.0920500| 0.092250| 0.118509|
|2  |rowAnyMissings(mc.cores=2L) | 0.091623| 0.0919410| 0.0922794| 0.0921485| 0.092363| 0.095069|


|   |expr                        |      min|       lq|      mean|  median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.000852| 1.000713| 0.9984925| 1.00107| 1.001225| 0.8022091|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|     uq|     max|
|:--|:--------------|------:|-------:|--------:|------:|------:|-------:|
|1  |colAnyMissings | 68.997| 69.2810| 70.11262| 69.468| 69.666|  90.855|
|2  |rowAnyMissings | 91.545| 91.8755| 92.41870| 92.050| 92.250| 118.509|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.326797| 1.326128| 1.318146| 1.325071| 1.324175| 1.304375|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604278 32.3    1168576 62.5  1168576  62.5
Vcells 937249  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604272 32.3    1168576 62.5  1168576  62.5
Vcells 987292  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 0.067809| 0.0681495| 0.0683631| 0.0682980| 0.0685085| 0.072020|
|1  |colAnyMissings              | 0.067769| 0.0681335| 0.0686478| 0.0683175| 0.0684750| 0.094093|


|   |expr                        |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings              | 0.9994101| 0.9997652| 1.004165| 1.000285| 0.999511| 1.306484|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.102759| 0.105934| 0.1058981| 0.1062035| 0.1064395| 0.111734|
|2  |rowAnyMissings(mc.cores=2L) | 0.102774| 0.106040| 0.1062447| 0.1062555| 0.1064970| 0.131583|


|   |expr                        |      min|       lq|     mean|  median|      uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.000146| 1.001001| 1.003273| 1.00049| 1.00054| 1.177645|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|      mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colAnyMissings |  67.769|  68.1335|  68.64785|  68.3175|  68.4750|  94.093|
|2  |rowAnyMissings | 102.759| 105.9340| 105.89806| 106.2035| 106.4395| 111.734|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.516313| 1.554801| 1.542628| 1.554558| 1.554429| 1.187485|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604322 32.3    1168576 62.5  1168576  62.5
Vcells 1053648  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604307 32.3    1168576 62.5  1168576  62.5
Vcells 1053776  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings              | 0.003856| 0.0039755| 0.0041460| 0.004071| 0.0042320| 0.005538|
|2  |colAnyMissings(mc.cores=2L) | 0.003909| 0.0040510| 0.0044614| 0.004127| 0.0042615| 0.026049|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.013745| 1.018991| 1.076061| 1.013756| 1.006971| 4.703684|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings              | 0.004017| 0.004117| 0.0042788| 0.0042040| 0.004338| 0.006350|
|2  |rowAnyMissings(mc.cores=2L) | 0.004054| 0.004225| 0.0045549| 0.0042945| 0.004411| 0.026508|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.009211| 1.026233| 1.064544| 1.021527| 1.016828| 4.174488|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|    uq|   max|
|:--|:--------------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colAnyMissings | 3.856| 3.9755| 4.14601|  4.071| 4.232| 5.538|
|2  |rowAnyMissings | 4.017| 4.1170| 4.27877|  4.204| 4.338| 6.350|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.041753| 1.035593| 1.032021| 1.03267| 1.025047| 1.146623|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604349 32.3    1168576 62.5  1168576  62.5
Vcells 1053658  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604343 32.3    1168576 62.5  1168576  62.5
Vcells 1063701  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|     mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colAnyMissings              | 0.030066| 0.0303310| 0.030755| 0.030494| 0.0306645| 0.052787|
|2  |colAnyMissings(mc.cores=2L) | 0.030112| 0.0303925| 0.030587| 0.030527| 0.0306625| 0.033047|


|   |expr                        |     min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------------|-------:|--------:|---------:|--------:|---------:|---------:|
|1  |colAnyMissings              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colAnyMissings(mc.cores=2L) | 1.00153| 1.002028| 0.9945385| 1.001082| 0.9999348| 0.6260443|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings              | 0.038356| 0.0385875| 0.0388493| 0.0387155| 0.038905| 0.045209|
|2  |rowAnyMissings(mc.cores=2L) | 0.038360| 0.0386800| 0.0390564| 0.0388250| 0.038952| 0.061352|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.000104| 1.002397| 1.005331| 1.002828| 1.001208| 1.357075|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 30.066| 30.3310| 30.75501| 30.4940| 30.6645| 52.787|
|2  |rowAnyMissings | 38.356| 38.5875| 38.84929| 38.7155| 38.9050| 45.209|


|   |expr           |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.275727| 1.272213| 1.263186| 1.26961| 1.268731| 0.8564419|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604384 32.3    1168576 62.5  1168576  62.5
Vcells 1054507  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604378 32.3    1168576 62.5  1168576  62.5
Vcells 1064550  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.028935| 0.0292895| 0.0296880| 0.0294095| 0.0295190| 0.051161|
|2  |colAnyMissings(mc.cores=2L) | 0.029106| 0.0293820| 0.0295392| 0.0295465| 0.0296425| 0.030126|


|   |expr                        |     min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------------|-------:|--------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.00591| 1.003158| 0.9949889| 1.004658| 1.004184| 0.588847|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.037694| 0.0379955| 0.0384236| 0.0381250| 0.0382360| 0.059451|
|2  |rowAnyMissings(mc.cores=2L) | 0.037727| 0.0380320| 0.0381788| 0.0381465| 0.0383295| 0.039102|


|   |expr                        |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.000876| 1.000961| 0.9936299| 1.000564| 1.002445| 0.6577181|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings | 28.935| 29.2895| 29.68798| 29.4095| 29.519| 51.161|
|2  |rowAnyMissings | 37.694| 37.9955| 38.42355| 38.1250| 38.236| 59.451|


|   |expr           |      min|      lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.302713| 1.29724| 1.294246| 1.29635| 1.295301| 1.162038|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604419 32.3    1168576 62.5  1168576  62.5
Vcells 1055526  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604413 32.3    1168576 62.5  1168576  62.5
Vcells 1065569  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.033014| 0.033226| 0.0336762| 0.0334005| 0.0336365| 0.057387|
|2  |colAnyMissings(mc.cores=2L) | 0.033064| 0.033312| 0.0336166| 0.0334775| 0.0336570| 0.038496|


|   |expr                        |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(mc.cores=2L) | 1.001515| 1.002588| 0.9982296| 1.002305| 1.000609| 0.6708139|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |     min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.03921| 0.0394435| 0.0396484| 0.0395495| 0.0397375| 0.042251|
|2  |rowAnyMissings(mc.cores=2L) | 0.03915| 0.0395620| 0.0400120| 0.0396805| 0.0398215| 0.064303|


|   |expr                        |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 0.9984698| 1.003004| 1.009172| 1.003312| 1.002114| 1.521929|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 33.014| 33.2260| 33.67621| 33.4005| 33.6365| 57.387|
|2  |rowAnyMissings | 39.210| 39.4435| 39.64840| 39.5495| 39.7375| 42.251|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAnyMissings | 1.187678| 1.187128| 1.177342| 1.184099| 1.18138| 0.7362469|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604456 32.3    1168576 62.5  1168576  62.5
Vcells 1055551  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604450 32.3    1168576 62.5  1168576  62.5
Vcells 1155594  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 0.271993| 0.2725000| 0.2829480| 0.2729805| 0.297941| 0.325364|
|1  |colAnyMissings              | 0.272056| 0.2724805| 0.2841345| 0.2830090| 0.297924| 0.302759|


|   |expr                        |      min|        lq|     mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colAnyMissings              | 1.000232| 0.9999284| 1.004193| 1.036737| 0.9999429| 0.930524|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 0.342249| 0.3425690| 0.3435966| 0.3427465| 0.343055| 0.368370|
|1  |rowAnyMissings              | 0.342084| 0.3425555| 0.3436605| 0.3427730| 0.343211| 0.365766|


|   |expr                        |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAnyMissings              | 0.9995179| 0.9999606| 1.000186| 1.000077| 1.000455| 0.992931|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|      uq|     max|
|:--|:--------------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 272.056| 272.4805| 284.1345| 283.009| 297.924| 302.759|
|2  |rowAnyMissings | 342.084| 342.5555| 343.6605| 342.773| 343.211| 365.766|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.257403| 1.257174| 1.209499| 1.211173| 1.152009| 1.208109|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604494 32.3    1168576 62.5  1168576  62.5
Vcells 1056758  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604488 32.3    1168576 62.5  1168576  62.5
Vcells 1156801  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.257441| 0.2578010| 0.2589762| 0.2579865| 0.2581725| 0.290506|
|2  |colAnyMissings(mc.cores=2L) | 0.257493| 0.2578765| 0.2591111| 0.2580740| 0.2583115| 0.291602|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.000202| 1.000293| 1.000521| 1.000339| 1.000538| 1.003773|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings              | 0.345626| 0.3459425| 0.3463443| 0.346067| 0.3463115| 0.349533|
|2  |rowAnyMissings(mc.cores=2L) | 0.345522| 0.3461055| 0.3468700| 0.346281| 0.3464995| 0.367170|


|   |expr                        |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 0.9996991| 1.000471| 1.001518| 1.000618| 1.000543| 1.050459|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings | 257.441| 257.8010| 258.9762| 257.9865| 258.1725| 290.506|
|2  |rowAnyMissings | 345.626| 345.9425| 346.3443| 346.0670| 346.3115| 349.533|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.342545| 1.341897| 1.33736| 1.341415| 1.341396| 1.203187|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 7.56 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnyMissings_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:38:16 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



