





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks

This report benchmark the performance of colMads() and rowMads() against alternative methods.

## Alternative methods

* apply() + mad()
* colMads2() and rowMads2()

where `rowMads2()` and `colMads2()` are:

```r
> rowMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- rowMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- rowMedians(x, na.rm = FALSE)
+     const * mad
+ }
> colMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- colMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- colMedians(x, na.rm = FALSE)
+     const * mad
+ }
```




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
Ncells  651541 34.8    1168576 62.5  1168576  62.5
Vcells 1015185  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651124 34.8    1168576 62.5  1168576  62.5
Vcells 1014113  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colMads   | 0.007700| 0.0096250| 0.0165501| 0.0146290| 0.0184785| 0.172076|   100|a   |
|colMads2  | 0.025408| 0.0281030| 0.0520929| 0.0448480| 0.0731420| 0.150518|   100|a   |
|apply+mad | 0.955071| 0.9737415| 1.1338940| 0.9952985| 1.1438915| 4.142874|   100| b  |


|expr      |       min|         lq|      mean|    median|        uq|        max| neval|cld |
|:---------|---------:|----------:|---------:|---------:|---------:|----------:|-----:|:---|
|colMads   |   1.00000|   1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|colMads2  |   3.29974|   2.919792|  3.147581|  3.065691|  3.958222|  0.8747181|   100|a   |
|apply+mad | 124.03519| 101.167948| 68.512652| 68.035990| 61.903915| 24.0758386|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowMads   | 0.007701| 0.0103945| 0.0188098| 0.0148220| 0.0204035| 0.173230|   100|a   |
|rowMads2  | 0.024638| 0.0284880| 0.0510497| 0.0433085| 0.0712175| 0.102784|   100|a   |
|apply+mad | 0.944293| 0.9870225| 1.2697250| 1.0649755| 1.4872700| 5.273868|   100| b  |


|expr      |        min|       lq|      mean|    median|        uq|        max| neval|cld |
|:---------|----------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowMads   |   1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|rowMads2  |   3.199325|  2.74068|  2.713998|  2.921907|  3.490455|  0.5933383|   100|a   |
|apply+mad | 122.619530| 94.95623| 67.503413| 71.850999| 72.892886| 30.4443110|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|      lq|     mean| median|      uq|     max| neval|cld |
|:-------|-----:|-------:|--------:|------:|-------:|-------:|-----:|:---|
|colMads | 7.700|  9.6250| 16.55014| 14.629| 18.4785| 172.076|   100|a   |
|rowMads | 7.701| 10.3945| 18.80979| 14.822| 20.4035| 173.230|   100|a   |


|expr    |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads | 1.00013| 1.079948| 1.136534| 1.013193| 1.104175| 1.006706|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651308 34.8    1168576 62.5  1168576  62.5
Vcells 1015506  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651302 34.8    1168576 62.5  1168576  62.5
Vcells 1020549  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|         lq|       mean|     median|         uq|       max| neval|cld |
|:---------|---------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|colMads   |  0.477729|  0.4919720|  0.5694939|  0.5173785|  0.6230490|  0.875001|   100|a   |
|colMads2  |  0.643259|  0.6834865|  0.7936989|  0.7737585|  0.8884745|  1.047076|   100|a   |
|apply+mad | 10.378742| 11.7245400| 14.1480865| 14.7329545| 15.9807825| 21.242139|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colMads2  |  1.346494|  1.389279|  1.393692|  1.495537|  1.426011|  1.196657|   100|a   |
|apply+mad | 21.725166| 23.831722| 24.843261| 28.476163| 25.649319| 24.276702|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|       mean|     median|         uq|       max| neval|cld |
|:---------|---------:|---------:|----------:|----------:|----------:|---------:|-----:|:---|
|rowMads   |  0.479653|  0.491587|  0.5334354|  0.5164165|  0.5712720|  0.688683|   100|a   |
|rowMads2  |  0.636714|  0.654615|  0.7219396|  0.6848340|  0.7412295|  0.987793|   100|a   |
|apply+mad | 10.113124| 10.827983| 12.5764432| 11.3411265| 14.7787645| 18.958593|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowMads2  |  1.327447|  1.331636|  1.353378|  1.326127|  1.297507|  1.434322|   100|a   |
|apply+mad | 21.084250| 22.026585| 23.576321| 21.961201| 25.869926| 27.528766|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|      uq|     max| neval|cld |
|:--|:-------|-------:|-------:|--------:|--------:|-------:|-------:|-----:|:---|
|2  |rowMads | 479.653| 491.587| 533.4354| 516.4165| 571.272| 688.683|   100|a   |
|1  |colMads | 477.729| 491.972| 569.4939| 517.3785| 623.049| 875.001|   100| b  |


|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMads | 0.9959888| 1.000783| 1.067597| 1.001863| 1.090635| 1.270542|   100| b  |
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651348 34.8    1168576 62.5  1168576  62.5
Vcells 1015989  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651342 34.8    1168576 62.5  1168576  62.5
Vcells 1021032  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colMads   | 0.306039| 0.3326010| 0.4116629| 0.3722510| 0.403625| 3.940773|   100|a   |
|colMads2  | 0.602069| 0.6586565| 0.8760251| 0.8368905| 0.863260| 5.909812|   100| b  |
|apply+mad | 1.953642| 2.7682040| 2.8755023| 2.8446175| 3.017462| 7.523539|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|colMads2  | 1.967295| 1.980320| 2.128016| 2.248189| 2.138767| 1.499658|   100| b  |
|apply+mad | 6.383637| 8.322897| 6.985090| 7.641665| 7.475903| 1.909153|   100|  c |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowMads   | 0.309119| 0.317395| 0.3405041| 0.335681| 0.368979| 0.444623|   100|a   |
|rowMads2  | 0.617467| 0.630940| 0.7494484| 0.677520| 0.813601| 4.683735|   100| b  |
|apply+mad | 1.930544| 2.019854| 2.3366554| 2.097999| 2.650601| 5.152223|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|rowMads2  | 1.997506| 1.987870| 2.200997| 2.018345| 2.205006| 10.53417|   100| b  |
|apply+mad | 6.245310| 6.363849| 6.862341| 6.249980| 7.183609| 11.58785|   100|  c |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|      uq|      max| neval|cld |
|:--|:-------|-------:|-------:|--------:|-------:|-------:|--------:|-----:|:---|
|2  |rowMads | 309.119| 317.395| 340.5041| 335.681| 368.979|  444.623|   100|a   |
|1  |colMads | 306.039| 332.601| 411.6629| 372.251| 403.625| 3940.773|   100|a   |


|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMads | 0.9900362| 1.047909| 1.208981| 1.108943| 1.093897| 8.863179|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651378 34.8    1168576 62.5  1168576  62.5
Vcells 1016676  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651372 34.8    1168576 62.5  1168576  62.5
Vcells 1021719  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|         lq|        mean|      median|          uq|        max| neval|cld |
|:---------|---------:|----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|colMads   |  0.517379|   0.526233|   0.5686741|   0.5443260|   0.6284380|   0.699462|   100|a   |
|colMads2  |  0.705621|   0.747389|   0.8407671|   0.7674065|   0.9082995|   3.346789|   100|a   |
|apply+mad | 99.371217| 106.286143| 116.2806962| 113.6081575| 122.9223085| 210.615180|   100| b  |


|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|colMads2  |   1.363838|   1.420262|   1.478469|   1.409829|   1.445329|   4.784805|   100|a   |
|apply+mad | 192.066584| 201.975443| 204.476878| 208.713450| 195.599739| 301.110253|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|          lq|        mean|      median|          uq|        max| neval|cld |
|:---------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|-----:|:---|
|rowMads   |  0.518534|   0.5285430|   0.5812158|   0.5487525|   0.6378695|   0.751816|   100|a   |
|rowMads2  |  0.699847|   0.7302585|   0.8023448|   0.7695235|   0.8538285|   1.097504|   100|a   |
|apply+mad | 98.538562| 108.1995570| 116.2089370| 115.5875910| 121.0108205| 219.174244|   100| b  |


|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|rowMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|rowMads2  |   1.349665|   1.381644|   1.380459|   1.402314|   1.338563|   1.459804|   100|a   |
|apply+mad | 190.032981| 204.712875| 199.941115| 210.637019| 189.710937| 291.526443|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:-------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMads | 517.379| 526.233| 568.6741| 544.3260| 628.4380| 699.462|   100|a   |
|rowMads | 518.534| 528.543| 581.2158| 548.7525| 637.8695| 751.816|   100|a   |


|expr    |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads | 1.002232| 1.00439| 1.022054| 1.008132| 1.015008| 1.074849|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651422 34.8    1168576 62.5  1168576  62.5
Vcells 1017141  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651416 34.8    1168576 62.5  1168576  62.5
Vcells 1067184  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|colMads   |   4.744942|   4.766692|   5.191743|   4.841950|   5.700206|   6.821383|   100|a   |
|colMads2  |   6.309010|   6.379649|   7.315914|   6.607734|   8.376019|  13.775574|   100|a   |
|apply+mad | 111.791753| 124.595125| 132.333741| 131.650175| 137.618692| 228.940909|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colMads2  |  1.329629|  1.338381|  1.409144|  1.364685|  1.469424|  2.019469|   100|a   |
|apply+mad | 23.560194| 26.138699| 25.489272| 27.189495| 24.142760| 33.562242|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|rowMads   |   4.850805|   4.872170|   5.374827|   4.961093|   5.930408|   7.542786|   100|a   |
|rowMads2  |   6.591181|   6.681452|   7.649338|   6.778269|   8.650684|  14.282944|   100|a   |
|apply+mad | 111.197384| 123.719163| 135.228298| 130.574421| 140.948543| 234.348740|   100| b  |


|expr      |       min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|   100|a   |
|rowMads2  |  1.358781|  1.371351|  1.423179|  1.366285|  1.45870|  1.89359|   100|a   |
|apply+mad | 22.923491| 25.393033| 25.159564| 26.319686| 23.76709| 31.06925|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 4.744942| 4.766692| 5.191743| 4.841950| 5.700206| 6.821383|   100|a   |
|rowMads | 4.850805| 4.872170| 5.374827| 4.961093| 5.930408| 7.542786|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads | 1.022311| 1.022128| 1.035265| 1.024606| 1.040385| 1.105756|   100| b  |
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651453 34.8    1168576 62.5  1168576  62.5
Vcells 1017689  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651447 34.8    1168576 62.5  1168576  62.5
Vcells 1067732  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|     mean|    median|        uq|        max| neval|cld |
|:---------|---------:|---------:|--------:|---------:|---------:|----------:|-----:|:---|
|colMads   |  3.478828|  3.498846|  3.80910|  3.541383|  4.127091|   4.947812|   100|a   |
|colMads2  |  5.864388|  5.941572|  7.15714|  6.623902|  7.617468|  12.269250|   100| b  |
|apply+mad | 18.955514| 21.834198| 25.00924| 23.744339| 26.405141| 119.582065|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|colMads2  | 1.685737| 1.698152| 1.878958| 1.870428| 1.845723|  2.479732|   100| b  |
|apply+mad | 5.448822| 6.240399| 6.565656| 6.704820| 6.398003| 24.168676|   100|  c |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowMads   |  3.607789|  3.650133|  4.249907|  4.405029|  4.603472|  5.352399|   100|a   |
|rowMads2  |  6.160803|  6.274363|  8.025742|  8.080182|  9.052383| 13.143096|   100| b  |
|apply+mad | 18.656020| 22.736145| 26.095672| 25.764962| 28.689072| 35.305658|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads2  | 1.707639| 1.718941| 1.888451| 1.834309| 1.966425| 2.455552|   100| b  |
|apply+mad | 5.171040| 6.228853| 6.140293| 5.848989| 6.232051| 6.596231|   100|  c |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 3.478828| 3.498846| 3.809100| 3.541383| 4.127091| 4.947812|   100|a   |
|rowMads | 3.607789| 3.650133| 4.249907| 4.405029| 4.603472| 5.352399|   100| b  |


|expr    |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads | 1.03707| 1.043239| 1.115725| 1.243872| 1.115428| 1.081771|   100| b  |
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
Ncells  651490 34.8    1168576 62.5  1168576  62.5
Vcells 1133385  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651484 34.8    1168576 62.5  1168576  62.5
Vcells 1133528  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colMads   | 0.013474| 0.0192490| 0.0265589| 0.0221355| 0.0292570| 0.187088|   100|a   |
|colMads2  | 0.027717| 0.0454255| 0.0686190| 0.0604385| 0.0954695| 0.129346|   100|a   |
|apply+mad | 0.961231| 1.4562815| 1.4478394| 1.4997810| 1.5323095| 3.417621|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|colMads2  |  2.057073|  2.359889|  2.583653|  2.730388|  3.263134|  0.6913645|   100|a   |
|apply+mad | 71.339691| 75.654917| 54.514303| 67.754557| 52.374116| 18.2674517|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowMads   | 0.011935| 0.0177090| 0.0253617| 0.0200185| 0.0282950| 0.212110|   100|a   |
|rowMads2  | 0.027718| 0.0427305| 0.0585794| 0.0477350| 0.0767995| 0.122031|   100|a   |
|apply+mad | 0.945062| 0.9818260| 1.3707331| 1.5040155| 1.5577165| 4.671801|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|rowMads2  |  2.322413|  2.412926|  2.309754|  2.384544|  2.714243|  0.5753194|   100|a   |
|apply+mad | 79.184080| 55.442205| 54.047302| 75.131279| 55.052712| 22.0253689|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:--|:-------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|2  |rowMads | 11.935| 17.709| 25.36173| 20.0185| 28.295| 212.110|   100|a   |
|1  |colMads | 13.474| 19.249| 26.55889| 22.1355| 29.257| 187.088|   100|a   |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colMads | 1.128948| 1.086961| 1.047203| 1.105752| 1.033999| 0.8820329|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651524 34.8    1168576 62.5  1168576  62.5
Vcells 1134213  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651518 34.8    1168576 62.5  1168576  62.5
Vcells 1144256  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colMads   |  0.861527|  0.889822|  1.115767|  1.152553|  1.235125|  1.456666|   100|a   |
|colMads2  |  0.898098|  0.952377|  1.171288|  1.218765|  1.308075|  1.997911|   100|a   |
|apply+mad | 10.483449| 11.422736| 14.945103| 15.957493| 16.685440| 27.251269|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colMads2  |  1.042449|  1.070301|  1.049761|  1.057448|  1.059062|  1.371564|   100|a   |
|apply+mad | 12.168451| 12.837102| 13.394470| 13.845344| 13.509111| 18.707974|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|         lq|       mean|    median|        uq|       max| neval|cld |
|:---------|---------:|----------:|----------:|---------:|---------:|---------:|-----:|:---|
|rowMads   |  0.871151|  0.8850100|  0.9653305|  0.912149|  1.044188|  1.288056|   100|a   |
|rowMads2  |  0.905412|  0.9429455|  1.0421057|  0.980864|  1.113673|  1.897439|   100|a   |
|apply+mad | 10.454577| 11.1355610| 13.0798473| 11.427549| 15.504787| 20.789818|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowMads2  |  1.039328|  1.065463|  1.079533|  1.075333|  1.066544|  1.473103|   100|a   |
|apply+mad | 12.000878| 12.582413| 13.549606| 12.528160| 14.848648| 16.140461|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|-------:|-------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 871.151| 885.010|  965.3305|  912.149| 1044.188| 1288.056|   100|a   |
|1  |colMads | 861.527| 889.822| 1115.7666| 1152.553| 1235.125| 1456.666|   100| b  |


|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMads | 0.9889525| 1.005437| 1.155839| 1.263558| 1.182856| 1.130903|   100| b  |
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651564 34.8    1168576 62.5  1168576  62.5
Vcells 1135155  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651558 34.8    1168576 62.5  1168576  62.5
Vcells 1145198  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads   | 0.808404| 0.823417| 1.087480| 1.123297| 1.324627| 1.388914|   100|a   |
|colMads2  | 0.853058| 0.908107| 1.200141| 1.208948| 1.383140| 3.606248|   100|a   |
|apply+mad | 2.224264| 2.448307| 3.318981| 3.432250| 3.651288| 7.679445|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|colMads2  | 1.055237| 1.102852| 1.103598| 1.076250| 1.044173| 2.596452|   100|a   |
|apply+mad | 2.751426| 2.973350| 3.051992| 3.055514| 2.756465| 5.529100|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowMads   | 0.807250| 0.8274595| 0.9811483| 0.8434345| 1.116559| 1.368512|   100|a   |
|rowMads2  | 0.876926| 0.9358240| 1.1630467| 1.1244515| 1.279010| 4.035087|   100| b  |
|apply+mad | 2.229654| 2.3672745| 2.9983334| 2.7608900| 3.451497| 7.287563|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMads2  | 1.086313| 1.130961| 1.185393| 1.333182| 1.145492| 2.948522|   100| b  |
|apply+mad | 2.762036| 2.860895| 3.055943| 3.273390| 3.091190| 5.325173|   100|  c |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------|-------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |rowMads | 807.250| 827.4595|  981.1483|  843.4345| 1116.560| 1368.512|   100|a   |
|1  |colMads | 808.404| 823.4170| 1087.4802| 1123.2970| 1324.627| 1388.914|   100| b  |


|   |expr    |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMads | 1.001429| 0.9951146| 1.108375| 1.331813| 1.186347| 1.014908|   100| b  |
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651594 34.8    1168576 62.5  1168576  62.5
Vcells 1135173  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651588 34.8    1168576 62.5  1168576  62.5
Vcells 1145216  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|          lq|       mean|      median|         uq|        max| neval|cld |
|:---------|---------:|-----------:|----------:|-----------:|----------:|----------:|-----:|:---|
|colMads   |  0.868072|   0.8767335|   0.959279|   0.8903990|   1.080181|   1.182965|   100|a   |
|colMads2  |  0.934284|   0.9720095|   1.081802|   0.9922195|   1.253796|   1.487078|   100|a   |
|apply+mad | 95.898933| 108.3648935| 118.308853| 116.0443385| 122.914995| 222.922925|   100| b  |


|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|colMads2  |   1.076275|   1.108672|   1.127724|   1.114354|   1.160727|   1.257077|   100|a   |
|apply+mad | 110.473478| 123.600722| 123.331019| 130.328469| 113.791057| 188.444227|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|          lq|        mean|      median|         uq|        max| neval|cld |
|:---------|---------:|-----------:|-----------:|-----------:|----------:|----------:|-----:|:---|
|rowMads   |  0.872306|   0.8819305|   0.9683947|   0.8977135|   1.079797|   1.337330|   100|a   |
|rowMads2  |  0.933514|   0.9693150|   1.0776523|   0.9976090|   1.234163|   1.650298|   100|a   |
|apply+mad | 97.435670| 109.7532295| 117.3204566| 116.1775325| 124.408231| 149.119958|   100| b  |


|expr      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|rowMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|rowMads2  |   1.070168|   1.099083|   1.112823|   1.111278|   1.142959|   1.234025|   100|a   |
|apply+mad | 111.698957| 124.446574| 121.149415| 129.414933| 115.214515| 111.505730|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads | 868.072| 876.7335| 959.2790| 890.3990| 1080.181| 1182.965|   100|a   |
|rowMads | 872.306| 881.9305| 968.3947| 897.7135| 1079.796| 1337.330|   100|a   |


|expr    |      min|       lq|     mean|   median|        uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|---------:|-------:|-----:|:---|
|colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|   100|a   |
|rowMads | 1.004878| 1.005928| 1.009503| 1.008215| 0.9996436| 1.13049|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651629 34.9    1168576 62.5  1168576  62.5
Vcells 1136292  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651632 34.9    1168576 62.5  1168576  62.5
Vcells 1236350  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|      mean|     median|        uq|       max| neval|cld |
|:---------|----------:|----------:|---------:|----------:|---------:|---------:|-----:|:---|
|colMads   |   8.766555|   8.839311|  10.05990|   9.360539|  11.26625|  16.11879|   100|a   |
|colMads2  |   8.843161|   8.984824|  10.54801|   9.979352|  12.04328|  17.40954|   100|a   |
|apply+mad | 113.184901| 127.071918| 138.76422| 135.396353| 143.48481| 251.23974|   100| b  |


|expr      |       min|        lq|     mean|    median|       uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|colMads   |  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|  1.000000|   100|a   |
|colMads2  |  1.008738|  1.016462|  1.04852|  1.066109|  1.06897|  1.080077|   100|a   |
|apply+mad | 12.910990| 14.375772| 13.79379| 14.464590| 12.73581| 15.586763|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|      mean|     median|        uq|       max| neval|cld |
|:---------|----------:|----------:|---------:|----------:|---------:|---------:|-----:|:---|
|rowMads   |   9.027554|   9.072978|  10.22152|   9.252175|  11.72339|  12.43324|   100|a   |
|rowMads2  |   9.369008|   9.440224|  10.65149|   9.644443|  11.81462|  15.47746|   100|a   |
|apply+mad | 114.189246| 126.343971| 137.39535| 132.095181| 142.74666| 259.75877|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowMads2  |  1.037824|  1.040477|  1.042066|  1.042397|  1.007782|  1.244845|   100|a   |
|apply+mad | 12.648969| 13.925303| 13.441779| 14.277204| 12.176232| 20.892283|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMads | 9.027554| 9.072978| 10.22152| 9.252175| 11.72339| 12.43324|   100|a   |
|1  |colMads | 8.766555| 8.839311| 10.05990| 9.360539| 11.26625| 16.11879|   100|a   |


|   |expr    |       min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-------|---------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |rowMads | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |colMads | 0.9710886| 0.9742458| 0.9841891| 1.011712| 0.9610068| 1.296427|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651669 34.9    1168576 62.5  1168576  62.5
Vcells 1136326  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651663 34.9    1168576 62.5  1168576  62.5
Vcells 1236369  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMads   |  8.444348|  8.557910| 10.45295| 10.51309| 11.50165|  13.59195|   100|a   |
|colMads2  |  8.583701|  8.734027| 11.82260| 10.67516| 11.94127| 121.64118|   100|a   |
|apply+mad | 22.480921| 27.009325| 32.31450| 31.71539| 35.79686| 129.71135|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|colMads2  | 1.016503| 1.020579| 1.131030| 1.015416| 1.038222| 8.949501|   100|a   |
|apply+mad | 2.662245| 3.156066| 3.091424| 3.016752| 3.112323| 9.543248|   100| b  |
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|     mean|    median|       uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|rowMads   |  8.700343|  8.780413| 10.83944|  8.919381| 11.15789| 111.76365|   100|a   |
|rowMads2  |  8.870493|  8.999066| 11.61587|  9.353995| 12.12990| 128.43639|   100|a   |
|apply+mad | 22.288444| 26.638423| 28.88763| 28.322595| 30.72375|  39.06435|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMads2  | 1.019557| 1.024902| 1.071630| 1.048727| 1.087114| 1.1491785|   100|a   |
|apply+mad | 2.561789| 3.033846| 2.665049| 3.175399| 2.753545| 0.3495264|   100| b  |
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|    median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|---------:|--------:|---------:|-----:|:---|
|2  |rowMads | 8.700343| 8.780413| 10.83944|  8.919381| 11.15789| 111.76365|   100|a   |
|1  |colMads | 8.444348| 8.557910| 10.45295| 10.513091| 11.50165|  13.59195|   100|a   |


|   |expr    |       min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-------|---------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |rowMads | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colMads | 0.9705764| 0.9746592| 0.9643444| 1.178679| 1.030809| 0.1216133|   100|a   |
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




## Appendix

### Session information
```r
R Under development (unstable) (2015-02-27 r67909)
Platform: x86_64-w64-mingw32/x64 (64-bit)
Running under: Windows 7 x64 (build 7601) Service Pack 1

locale:
[1] LC_COLLATE=English_United States.1252 
[2] LC_CTYPE=English_United States.1252   
[3] LC_MONETARY=English_United States.1252
[4] LC_NUMERIC=C                          
[5] LC_TIME=English_United States.1252    

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 2.77 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMads')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:16:39 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



