





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks

This report benchmark the performance of colCumprods() and rowCumprods() against alternative methods.

## Alternative methods

* apply() + cumprod()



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651334 34.8    1168576  62.5  1168576  62.5
Vcells 12126972 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650308 34.8    1168576  62.5  1168576  62.5
Vcells 12124034 92.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0023| 0.0046| 0.0077| 0.0054| 0.0081| 0.1613|
|apply+cumprod | 0.0716| 0.1089| 0.1065| 0.1116| 0.1132| 0.2930|


|expr          |   min|    lq|  mean| median| uq|   max|
|:-------------|-----:|-----:|-----:|------:|--:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1| 1.000|
|apply+cumprod | 30.98| 23.58| 13.78|  20.71| 14| 1.816|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.0042| 0.0054| 0.0085| 0.0069| 0.0092| 0.1116|
|apply+cumprod | 0.0878| 0.1130| 0.1162| 0.1147| 0.1161| 0.3022|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 20.72| 20.96| 13.64|  16.55| 12.56| 2.707|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 2.311| 4.621| 7.727|  5.390| 8.085| 161.3|
|rowCumprods | 4.236| 5.390| 8.524|  6.931| 9.240| 111.6|


|expr        |   min|    lq|  mean| median|    uq|    max|
|:-----------|-----:|-----:|-----:|------:|-----:|------:|
|colCumprods | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCumprods | 1.833| 1.166| 1.103|  1.286| 1.143| 0.6921|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650402 34.8    1168576  62.5  1168576  62.5
Vcells 12125117 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650396 34.8    1168576  62.5  1168576  62.5
Vcells 12130160 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0346| 0.0500| 0.0577| 0.0547| 0.0654| 0.1086|
|apply+cumprod | 0.8989| 0.9272| 0.9656| 0.9416| 0.9886| 1.1899|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 25.94| 18.53| 16.74|  17.23| 15.11| 10.96|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|   max|
|:-------------|------:|------:|------:|------:|------:|-----:|
|rowCumprods   | 0.0385| 0.0404| 0.0528| 0.0502| 0.0577| 0.127|
|apply+cumprod | 0.5235| 0.5393| 0.6871| 0.6048| 0.9216| 1.147|


|expr          |  min|    lq|  mean| median|    uq|   max|
|:-------------|----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.0|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 13.6| 13.34| 13.01|  12.04| 15.96| 9.027|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumprods | 38.50| 40.42| 52.82|  50.24| 57.74| 127.0|
|1  |colCumprods | 34.65| 50.05| 57.69|  54.66| 65.44| 108.6|


|   |expr        | min|    lq|  mean| median|    uq|    max|
|:--|:-----------|---:|-----:|-----:|------:|-----:|------:|
|2  |rowCumprods | 1.0| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colCumprods | 0.9| 1.238| 1.092|  1.088| 1.133| 0.8545|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650428 34.8    1168576  62.5  1168576  62.5
Vcells 12125125 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650431 34.8    1168576  62.5  1168576  62.5
Vcells 12130183 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0219| 0.0287| 0.0421| 0.0475| 0.0508| 0.0839|
|apply+cumprod | 0.4000| 0.4204| 0.5327| 0.4868| 0.6140| 1.2804|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 18.23| 14.66| 12.66|  10.24| 12.08| 15.26|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.0400| 0.0454| 0.0629|  0.066| 0.0758| 0.1305|
|apply+cumprod | 0.4011| 0.4111| 0.5560|  0.609| 0.6648| 0.7815|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.00| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+cumprod | 10.02| 9.051| 8.837|  9.224| 8.766| 5.988|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|    max|
|:-----------|-----:|-----:|-----:|------:|-----:|------:|
|colCumprods | 21.94| 28.68| 42.09|  47.54| 50.81|  83.92|
|rowCumprods | 40.04| 45.42| 62.91|  66.02| 75.84| 130.50|


|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumprods | 1.825| 1.584| 1.495|  1.389| 1.492| 1.555|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650475 34.8    1168576  62.5  1168576  62.5
Vcells 12125717 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650469 34.8    1168576  62.5  1168576  62.5
Vcells 12130760 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0362| 0.0373| 0.0532| 0.0593| 0.0624| 0.1374|
|apply+cumprod | 2.0968| 2.2006| 2.6149| 2.3116| 2.8494| 5.1122|


|expr          |   min|    lq|  mean| median|    uq|  max|
|:-------------|-----:|-----:|-----:|------:|-----:|----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.0|
|apply+cumprod | 57.95| 58.93| 49.16|  38.99| 45.69| 37.2|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |   min|     lq|   mean| median|     uq|    max|
|:-------------|-----:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.037| 0.0389| 0.0597| 0.0633| 0.0685| 0.1174|
|apply+cumprod | 2.028| 2.2035| 3.0702| 2.5467| 3.9787| 8.0486|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 54.87| 56.67| 51.45|  40.22| 58.06| 68.55|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 36.19| 37.34| 53.19|  59.28| 62.36| 137.4|
|rowCumprods | 36.96| 38.88| 59.67|  63.33| 68.52| 117.4|


|expr        |   min|    lq|  mean| median|    uq|    max|
|:-----------|-----:|-----:|-----:|------:|-----:|------:|
|colCumprods | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCumprods | 1.021| 1.041| 1.122|  1.068| 1.099| 0.8543|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650510 34.8    1168576  62.5  1168576  62.5
Vcells 12126062 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650504 34.8    1168576  62.5  1168576  62.5
Vcells 12176105 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |   min|    lq|   mean| median|     uq|     max|
|:-------------|-----:|-----:|------:|------:|------:|-------:|
|colCumprods   | 0.221| 0.224| 0.2702| 0.2298| 0.2752|  0.5151|
|apply+cumprod | 5.347| 5.472| 6.8073| 6.1065| 6.4197| 28.5054|


|expr          |  min|    lq|  mean| median|    uq|   max|
|:-------------|----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.0|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 24.2| 24.42| 25.19|  26.57| 23.32| 55.34|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|     max|
|:-------------|------:|------:|------:|------:|------:|-------:|
|rowCumprods   | 0.3692| 0.3742| 0.4362| 0.4158| 0.4202|  0.6918|
|apply+cumprod | 5.3890| 5.7685| 7.1406| 5.9656| 7.1915| 35.3980|


|expr          |  min|    lq|  mean| median|    uq|   max|
|:-------------|----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.0|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 14.6| 15.42| 16.37|  14.35| 17.12| 51.17|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 221.0| 224.0| 270.2|  229.8| 275.2| 515.1|
|rowCumprods | 369.2| 374.2| 436.2|  415.8| 420.2| 691.8|


|expr        |   min|   lq|  mean| median|    uq|   max|
|:-----------|-----:|----:|-----:|------:|-----:|-----:|
|colCumprods | 1.000| 1.00| 1.000|  1.000| 1.000| 1.000|
|rowCumprods | 1.671| 1.67| 1.615|  1.809| 1.527| 1.343|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650547 34.8    1168576  62.5  1168576  62.5
Vcells 12126486 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650541 34.8    1168576  62.5  1168576  62.5
Vcells 12176529 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|     max|
|:-------------|------:|------:|------:|------:|------:|-------:|
|colCumprods   | 0.2063| 0.2102| 0.3021| 0.2689| 0.4013|  0.4981|
|apply+cumprod | 3.7383| 3.7930| 4.5552| 4.0572| 4.7983| 11.0516|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 18.12| 18.05| 15.08|  15.09| 11.96| 22.19|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.3749| 0.4211| 0.5242| 0.5018| 0.6423| 0.6979|
|apply+cumprod | 3.7448| 3.9350| 4.8654| 4.7039| 5.4692| 9.9976|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   | 1.000| 1.000| 1.000|  1.000| 1.000|  1.00|
|apply+cumprod | 9.988| 9.344| 9.281|  9.374| 8.515| 14.32|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 206.3| 210.2| 302.1|  268.9| 401.3| 498.1|
|rowCumprods | 374.9| 421.1| 524.2|  501.8| 642.3| 697.9|


|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumprods | 1.817| 2.004| 1.735|  1.866| 1.601| 1.401|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650590 34.8    1168576  62.5  1168576  62.5
Vcells 12242640 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650575 34.8    1168576  62.5  1168576  62.5
Vcells 12242768 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0038| 0.0046| 0.0064| 0.0064| 0.0077| 0.0227|
|apply+cumprod | 0.1066| 0.1089| 0.1121| 0.1101| 0.1118| 0.2802|


|expr          |  min|    lq|  mean| median|    uq|   max|
|:-------------|----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.0|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 27.7| 23.58| 17.45|  17.33| 14.52| 12.34|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.0023| 0.0031| 0.0049| 0.0048| 0.0058| 0.0243|
|apply+cumprod | 0.0689| 0.0720| 0.0804| 0.0743| 0.0760| 0.2860|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 29.83| 23.36| 16.48|  15.44| 13.17| 11.79|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |  min|    lq|  mean| median|    uq|   max|
|:--|:-----------|----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumprods | 2.31| 3.081| 4.878|  4.813| 5.775| 24.25|
|1  |colCumprods | 3.85| 4.620| 6.426|  6.353| 7.700| 22.71|


|   |expr        |   min|  lq|  mean| median|    uq|    max|
|:--|:-----------|-----:|---:|-----:|------:|-----:|------:|
|2  |rowCumprods | 1.000| 1.0| 1.000|   1.00| 1.000| 1.0000|
|1  |colCumprods | 1.667| 1.5| 1.317|   1.32| 1.333| 0.9365|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650618 34.8    1168576  62.5  1168576  62.5
Vcells 12242651 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650612 34.8    1168576  62.5  1168576  62.5
Vcells 12252694 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0200| 0.0229| 0.0351| 0.0283| 0.0422| 0.1698|
|apply+cumprod | 0.5143| 0.5428| 0.8077| 0.8677| 0.9308| 1.7273|


|expr          |   min|   lq|  mean| median|    uq|   max|
|:-------------|-----:|----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.0|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 25.69| 23.7| 23.03|  30.67| 22.08| 10.17|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.0181| 0.0204| 0.0279| 0.0264| 0.0318| 0.0835|
|apply+cumprod | 0.5178| 0.5334| 0.6745| 0.6152| 0.8334| 0.9439|


|expr          |   min|    lq|  mean| median|    uq|  max|
|:-------------|-----:|-----:|-----:|------:|-----:|----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.0|
|apply+cumprod | 28.62| 26.14| 24.21|  23.33| 26.24| 11.3|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|  mean| median|    uq|    max|
|:--|:-----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCumprods | 18.09| 20.40| 27.86|  26.37| 31.76|  83.54|
|1  |colCumprods | 20.02| 22.91| 35.07|  28.30| 42.15| 169.76|


|   |expr        |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumprods | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCumprods | 1.106| 1.123| 1.259|  1.073| 1.327| 2.032|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650653 34.8    1168576  62.5  1168576  62.5
Vcells 12243352 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650647 34.8    1168576  62.5  1168576  62.5
Vcells 12253395 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0385| 0.0464| 0.0506| 0.0487| 0.0550| 0.1105|
|apply+cumprod | 0.5366| 0.7501| 0.7520| 0.7576| 0.8003| 1.0348|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 13.94| 16.17| 14.87|  15.56| 14.54| 9.366|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.0466| 0.0572| 0.0636| 0.0616| 0.0708| 0.1047|
|apply+cumprod | 0.5478| 0.6413| 0.7286| 0.7676| 0.8109| 0.9035|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 11.76| 11.22| 11.45|  12.46| 11.45| 8.629|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|   max|
|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 38.50| 46.39| 50.56|  48.70| 55.05| 110.5|
|rowCumprods | 46.58| 57.17| 63.63|  61.59| 70.83| 104.7|


|expr        |  min|    lq|  mean| median|    uq|    max|
|:-----------|----:|-----:|-----:|------:|-----:|------:|
|colCumprods | 1.00| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCumprods | 1.21| 1.232| 1.259|  1.265| 1.287| 0.9477|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650691 34.8    1168576  62.5  1168576  62.5
Vcells 12243378 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650685 34.8    1168576  62.5  1168576  62.5
Vcells 12253421 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.0204| 0.0241| 0.0406| 0.0408| 0.0568| 0.0693|
|apply+cumprod | 1.9032| 2.0637| 2.7402| 2.3063| 3.4184| 6.8599|


|expr          |   min|    lq|  mean| median|   uq| max|
|:-------------|-----:|-----:|-----:|------:|----:|---:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.0|   1|
|apply+cumprod | 93.28| 85.77| 67.45|  56.52| 60.2|  99|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|    uq|    max|
|:-------------|------:|------:|------:|------:|-----:|------:|
|rowCumprods   | 0.0177| 0.0192| 0.0399| 0.0402| 0.055| 0.0905|
|apply+cumprod | 1.9867| 2.1067| 2.8862| 2.3244| 3.619| 7.4858|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumprods   |   1.0|   1.0|  1.00|   1.00|  1.00|  1.00|
|apply+cumprod | 112.2| 109.4| 72.39|  57.78| 65.75| 82.75|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|  mean| median|    uq|   max|
|:--|:-----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumprods | 17.71| 19.25| 39.87|  40.23| 55.05| 90.47|
|1  |colCumprods | 20.40| 24.06| 40.63|  40.81| 56.78| 69.29|


|   |expr        |   min|   lq|  mean| median|    uq|   max|
|:--|:-----------|-----:|----:|-----:|------:|-----:|-----:|
|2  |rowCumprods | 1.000| 1.00| 1.000|  1.000| 1.000| 1.000|
|1  |colCumprods | 1.152| 1.25| 1.019|  1.014| 1.032| 0.766|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650726 34.8    1168576  62.5  1168576  62.5
Vcells 12244303 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650720 34.8    1168576  62.5  1168576  62.5
Vcells 12344346 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|   max|
|:-------------|------:|------:|------:|------:|------:|-----:|
|colCumprods   | 0.1813| 0.2096| 0.4903| 0.2556| 0.3626| 19.59|
|apply+cumprod | 5.1499| 5.2793| 6.4683| 5.8307| 6.7163| 29.83|


|expr          |  min|    lq|  mean| median|    uq|   max|
|:-------------|----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.0|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 28.4| 25.19| 13.19|  22.81| 18.52| 1.523|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|     max|
|:-------------|------:|------:|------:|------:|------:|-------:|
|rowCumprods   | 0.1686| 0.2073| 0.2957| 0.3457| 0.3595|  0.7068|
|apply+cumprod | 5.3497| 6.0043| 7.9249| 7.5901| 8.9138| 28.2595|


|expr          |   min|    lq| mean| median|    uq|   max|
|:-------------|-----:|-----:|----:|------:|-----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.0|   1.00|  1.00|  1.00|
|apply+cumprod | 31.73| 28.96| 26.8|  21.96| 24.79| 39.98|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|     max|
|:-----------|-----:|-----:|-----:|------:|-----:|-------:|
|colCumprods | 181.3| 209.6| 490.3|  255.6| 362.6| 19586.1|
|rowCumprods | 168.6| 207.3| 295.7|  345.7| 359.5|   706.8|


|expr        |    min|    lq|  mean| median|     uq|    max|
|:-----------|------:|-----:|-----:|------:|------:|------:|
|colCumprods | 1.0000| 1.000| 1.000|  1.000| 1.0000| 1.0000|
|rowCumprods | 0.9299| 0.989| 0.603|  1.352| 0.9915| 0.0361|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650763 34.8    1168576  62.5  1168576  62.5
Vcells 12244328 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650757 34.8    1168576  62.5  1168576  62.5
Vcells 12344371 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|colCumprods   | 0.3873| 0.4102| 0.5344| 0.4947| 0.5459|  5.861|
|apply+cumprod | 5.1033| 5.2267| 6.2279| 5.9021| 7.1405| 10.822|


|expr          |   min|    lq|  mean| median|    uq|   max|
|:-------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumprods   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumprod | 13.18| 12.74| 11.65|  11.93| 13.08| 1.846|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|   mean| median|     uq|    max|
|:-------------|------:|------:|------:|------:|------:|------:|
|rowCumprods   | 0.3826| 0.4296| 0.5629| 0.5491| 0.5557|  6.017|
|apply+cumprod | 5.2947| 5.7535| 6.7652| 6.7325| 7.4456| 13.723|


|expr          |   min|    lq|  mean| median|   uq|   max|
|:-------------|-----:|-----:|-----:|------:|----:|-----:|
|rowCumprods   |  1.00|  1.00|  1.00|   1.00|  1.0| 1.000|
|apply+cumprod | 13.84| 13.39| 12.02|  12.26| 13.4| 2.281|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|  mean| median|    uq|  max|
|:-----------|-----:|-----:|-----:|------:|-----:|----:|
|colCumprods | 387.3| 410.2| 534.4|  494.7| 545.9| 5861|
|rowCumprods | 382.6| 429.6| 562.9|  549.1| 555.7| 6017|


|expr        |    min|    lq|  mean| median|    uq|   max|
|:-----------|------:|-----:|-----:|------:|-----:|-----:|
|colCumprods | 1.0000| 1.000| 1.000|   1.00| 1.000| 1.000|
|rowCumprods | 0.9881| 1.047| 1.053|   1.11| 1.018| 1.027|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.0-9000
[4] ggplot2_1.0.0           knitr_1.9.3             R.devices_2.13.0       
[7] R.utils_2.0.0           R.oo_1.19.0             R.methodsS3_1.7.0      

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
Total processing time was 36.79 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumprods')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:00:52 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



