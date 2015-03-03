





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks

This report benchmark the performance of colCumsums() and rowCumsums() against alternative methods.

## Alternative methods

* apply() + cumsum()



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
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651056 34.8    1168576  62.5  1168576  62.5
Vcells 12124559 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650873 34.8    1168576  62.5  1168576  62.5
Vcells 12124318 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0019| 0.0031| 0.0058| 0.0046| 0.0058| 0.1451|
|apply+cumsum | 0.0670| 0.0720| 0.0754| 0.0735| 0.0751| 0.2418|


|expr         |  min|    lq| mean| median| uq|   max|
|:------------|----:|-----:|----:|------:|--:|-----:|
|colCumsums   |  1.0|  1.00|    1|   1.00|  1| 1.000|
|apply+cumsum | 34.8| 23.37|   13|  15.91| 13| 1.666|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0023| 0.0033| 0.0058| 0.0052| 0.0058| 0.1012|
|apply+cumsum | 0.0678| 0.0718| 0.0788| 0.0731| 0.0762| 0.2344|


|expr         |   min|    lq| mean| median|   uq|   max|
|:------------|-----:|-----:|----:|------:|----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.0|   1.00|  1.0| 1.000|
|apply+cumsum | 29.33| 21.94| 13.6|  14.07| 13.2| 2.316|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x10,benchmark.png)
![](figures/rowCumsums,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 1.925| 3.080| 5.802|  4.620| 5.775| 145.1|
|rowCumsums | 2.310| 3.273| 5.795|  5.198| 5.776| 101.2|


|expr       | min|    lq|   mean| median| uq|    max|
|:----------|---:|-----:|------:|------:|--:|------:|
|colCumsums | 1.0| 1.000| 1.0000|  1.000|  1| 1.0000|
|rowCumsums | 1.2| 1.062| 0.9987|  1.125|  1| 0.6976|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650967 34.8    1168576  62.5  1168576  62.5
Vcells 12125401 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650961 34.8    1168576  62.5  1168576  62.5
Vcells 12130444 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0266| 0.0331| 0.0509| 0.0541| 0.0620| 0.1113|
|apply+cumsum | 0.5128| 0.5998| 0.7811| 0.8542| 0.8889| 1.1591|


|expr         |  min|    lq|  mean| median|    uq|   max|
|:------------|----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.0|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumsum | 19.3| 18.12| 15.36|  15.79| 14.34| 10.42|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|   max|
|:------------|------:|------:|------:|------:|------:|-----:|
|rowCumsums   | 0.0350| 0.0358| 0.0441| 0.0391| 0.0487| 0.119|
|apply+cumsum | 0.5178| 0.5287| 0.6042| 0.5663| 0.6075| 1.015|


|expr         |   min|    lq| mean| median|    uq|   max|
|:------------|-----:|-----:|----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.0|   1.00|  1.00| 1.000|
|apply+cumsum | 14.78| 14.77| 13.7|  14.49| 12.47| 8.534|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x100,benchmark.png)
![](figures/rowCumsums,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumsums | 35.03| 35.80| 44.09|  39.07| 48.70| 119.0|
|1  |colCumsums | 26.56| 33.11| 50.87|  54.09| 61.98| 111.3|


|   |expr       |    min|     lq|  mean| median|    uq|    max|
|:--|:----------|------:|------:|-----:|------:|-----:|------:|
|2  |rowCumsums | 1.0000| 1.0000| 1.000|  1.000| 1.000| 1.0000|
|1  |colCumsums | 0.7582| 0.9247| 1.154|  1.384| 1.273| 0.9353|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651002 34.8    1168576  62.5  1168576  62.5
Vcells 12125424 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650996 34.8    1168576  62.5  1168576  62.5
Vcells 12130467 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0262| 0.0516| 0.0529| 0.0537| 0.0579| 0.1089|
|apply+cumsum | 0.3850| 0.5212| 0.5905| 0.6167| 0.6369| 0.7607|


|expr         |   min|   lq|  mean| median|    uq|   max|
|:------------|-----:|----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.0|  1.00|   1.00|  1.00| 1.000|
|apply+cumsum | 14.71| 10.1| 11.17|  11.48| 10.99| 6.982|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0470| 0.0491| 0.0592| 0.0543| 0.0666| 0.1039|
|apply+cumsum | 0.3826| 0.3921| 0.4814| 0.4094| 0.5957| 0.7495|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumsums   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+cumsum | 8.147| 7.988| 8.129|  7.542| 8.945| 7.211|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x10,benchmark.png)
![](figures/rowCumsums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 26.18| 51.59| 52.88|  53.70| 57.94| 108.9|
|rowCumsums | 46.97| 49.08| 59.23|  54.28| 66.60| 103.9|


|expr       |   min|     lq| mean| median|    uq|    max|
|:----------|-----:|------:|----:|------:|-----:|------:|
|colCumsums | 1.000| 1.0000| 1.00|  1.000| 1.000| 1.0000|
|rowCumsums | 1.794| 0.9515| 1.12|  1.011| 1.149| 0.9541|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651040 34.8    1168576  62.5  1168576  62.5
Vcells 12125975 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651034 34.8    1168576  62.5  1168576  62.5
Vcells 12131018 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|      max|
|:------------|------:|------:|------:|------:|------:|--------:|
|colCumsums   | 0.0423| 0.0435| 0.0576| 0.0589| 0.0678|   0.1113|
|apply+cumsum | 1.7219| 1.9209| 3.2802| 2.0360| 2.2943| 103.7839|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00|   1.0|
|apply+cumsum | 40.66| 44.16| 56.92|  34.57| 33.86| 932.9|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|  mean| median|    uq|   max|
|:------------|------:|------:|-----:|------:|-----:|-----:|
|rowCumsums   | 0.0339| 0.0422| 0.060| 0.0606| 0.067| 0.092|
|apply+cumsum | 1.8882| 1.9973| 2.663| 2.1519| 3.542| 7.619|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumsum | 55.74| 47.38| 44.39|  35.49| 52.89| 82.81|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x1000,benchmark.png)
![](figures/rowCumsums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 42.34| 43.50| 57.63|  58.90| 67.75| 111.3|
|rowCumsums | 33.88| 42.15| 59.98|  60.63| 66.98|  92.0|


|expr       | min|    lq|  mean| median|     uq|   max|
|:----------|---:|-----:|-----:|------:|------:|-----:|
|colCumsums | 1.0| 1.000| 1.000|  1.000| 1.0000| 1.000|
|rowCumsums | 0.8| 0.969| 1.041|  1.029| 0.9886| 0.827|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651076 34.8    1168576  62.5  1168576  62.5
Vcells 12126316 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651070 34.8    1168576  62.5  1168576  62.5
Vcells 12176359 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.2548| 0.2602| 0.3143| 0.2774| 0.3076|  0.532|
|apply+cumsum | 5.0298| 5.2411| 6.5583| 5.7920| 6.9786| 26.242|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumsum | 19.74| 20.14| 20.87|  20.88| 22.69| 49.33|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.3326| 0.3767| 0.5102| 0.3963| 0.6286|  1.524|
|apply+cumsum | 5.0652| 5.5418| 7.6961| 7.1091| 9.0385| 25.015|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumsum | 15.23| 14.71| 15.08|  17.94| 14.38| 16.42|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x1000,benchmark.png)
![](figures/rowCumsums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|  max|
|:----------|-----:|-----:|-----:|------:|-----:|----:|
|colCumsums | 254.8| 260.2| 314.3|  277.4| 307.6|  532|
|rowCumsums | 332.6| 376.7| 510.2|  396.3| 628.6| 1524|


|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumsums | 1.305| 1.448| 1.623|  1.429| 2.044| 2.864|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651113 34.8    1168576  62.5  1168576  62.5
Vcells 12126741 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651107 34.8    1168576  62.5  1168576  62.5
Vcells 12176784 93.0   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|    lq|   mean| median|     uq|   max|
|:------------|------:|-----:|------:|------:|------:|-----:|
|colCumsums   | 0.2418| 0.257| 0.4566| 0.3661| 0.4729| 8.854|
|apply+cumsum | 3.4280| 3.534| 4.9625| 5.6013| 5.8675| 7.599|


|expr         |   min|    lq|  mean| median|    uq|    max|
|:------------|-----:|-----:|-----:|------:|-----:|------:|
|colCumsums   |  1.00|  1.00|  1.00|    1.0|  1.00| 1.0000|
|apply+cumsum | 14.18| 13.75| 10.87|   15.3| 12.41| 0.8583|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|   max|
|:------------|------:|------:|------:|------:|------:|-----:|
|rowCumsums   | 0.3345| 0.3449| 0.5644| 0.3817| 0.6392| 7.937|
|apply+cumsum | 3.4500| 3.6524| 4.8047| 4.5378| 5.7501| 7.604|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.00| 1.000|   1.00| 1.000| 1.000|
|apply+cumsum | 10.31| 10.59| 8.513|  11.89| 8.995| 0.958|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x100,benchmark.png)
![](figures/rowCumsums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|  max|
|:----------|-----:|-----:|-----:|------:|-----:|----:|
|colCumsums | 241.8| 257.0| 456.6|  366.1| 472.9| 8854|
|rowCumsums | 334.5| 344.9| 564.4|  381.7| 639.2| 7937|


|expr       |   min|    lq|  mean| median|    uq|    max|
|:----------|-----:|-----:|-----:|------:|-----:|------:|
|colCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCumsums | 1.384| 1.342| 1.236|  1.043| 1.352| 0.8964|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x100,benchmark.png)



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
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651156 34.8    1168576  62.5  1168576  62.5
Vcells 12242878 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651141 34.8    1168576  62.5  1168576  62.5
Vcells 12243006 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0038| 0.0046| 0.0066| 0.0071| 0.0081| 0.0243|
|apply+cumsum | 0.1070| 0.1101| 0.1150| 0.1120| 0.1139| 0.2833|


|expr         |  min|    lq|  mean| median|    uq|   max|
|:------------|----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.0|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cumsum | 27.8| 23.83| 17.42|  15.73| 14.09| 11.68|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0042| 0.0050| 0.0074| 0.0077| 0.0085| 0.0458|
|apply+cumsum | 0.1062| 0.1101| 0.1244| 0.1116| 0.1130| 0.9766|


|expr         |   min| lq|  mean| median|    uq|   max|
|:------------|-----:|--:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1|  1.00|    1.0|  1.00|  1.00|
|apply+cumsum | 25.09| 22| 16.75|   14.5| 13.34| 21.32|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x10,benchmark.png)
![](figures/rowCumsums,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 3.850| 4.621| 6.603|  7.122| 8.085| 24.25|
|rowCumsums | 4.235| 5.005| 7.427|  7.700| 8.470| 45.81|


|expr       | min|    lq|  mean| median|    uq|   max|
|:----------|---:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 1.0| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumsums | 1.1| 1.083| 1.125|  1.081| 1.048| 1.889|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651184 34.8    1168576  62.5  1168576  62.5
Vcells 12242889 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651178 34.8    1168576  62.5  1168576  62.5
Vcells 12252932 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0181| 0.0277| 0.0388| 0.0371| 0.0491| 0.0893|
|apply+cumsum | 0.5370| 0.9595| 0.9386| 1.0032| 1.0286| 1.1348|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|      1|  1.00|  1.00|
|apply+cumsum | 29.68| 34.62| 24.18|     27| 20.96| 12.71|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0173| 0.0200| 0.0287| 0.0273| 0.0320| 0.0847|
|apply+cumsum | 0.5351| 0.5486| 0.6440| 0.6219| 0.6354| 1.1006|


|expr         |   min|   lq|  mean| median|    uq| max|
|:------------|-----:|----:|-----:|------:|-----:|---:|
|rowCumsums   |  1.00|  1.0|  1.00|   1.00|  1.00|   1|
|apply+cumsum | 30.89| 27.4| 22.46|  22.75| 19.89|  13|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x100,benchmark.png)
![](figures/rowCumsums,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumsums | 17.32| 20.02| 28.68|  27.33| 31.95| 84.69|
|1  |colCumsums | 18.09| 27.72| 38.81|  37.15| 49.08| 89.31|


|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCumsums | 1.044| 1.385| 1.353|  1.359| 1.536| 1.054|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651219 34.8    1168576  62.5  1168576  62.5
Vcells 12243583 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651213 34.8    1168576  62.5  1168576  62.5
Vcells 12253626 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCumsums   | 0.0181| 0.0200| 0.0281| 0.0252| 0.0335| 0.0824|
|apply+cumsum | 0.4061| 0.4242| 0.5694| 0.5747| 0.6908| 0.7495|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumsum | 22.45| 21.19| 20.24|  22.79| 20.63| 9.098|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0266| 0.0308| 0.0356| 0.0335| 0.0385| 0.0943|
|apply+cumsum | 0.4042| 0.4161| 0.5063| 0.4870| 0.5097| 0.8942|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumsum | 15.22| 13.51| 14.24|  14.54| 13.24| 9.482|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x10,benchmark.png)
![](figures/rowCumsums,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 18.09| 20.02| 28.14|  25.22| 33.49| 82.38|
|rowCumsums | 26.56| 30.80| 35.55|  33.49| 38.50| 94.31|


|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumsums | 1.468| 1.538| 1.264|  1.328| 1.149| 1.145|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651258 34.8    1168576  62.5  1168576  62.5
Vcells 12243617 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651252 34.8    1168576  62.5  1168576  62.5
Vcells 12253660 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|     lq|  mean| median|     uq|    max|
|:------------|-----:|------:|-----:|------:|------:|------:|
|colCumsums   | 0.020| 0.0268| 0.042| 0.0389| 0.0601| 0.0697|
|apply+cumsum | 1.869| 2.1325| 3.054| 3.4652| 3.6222| 7.2171|


|expr         |   min|   lq|  mean| median|    uq|   max|
|:------------|-----:|----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.0|  1.00|   1.00|  1.00|   1.0|
|apply+cumsum | 93.36| 79.7| 72.66|  89.12| 60.32| 103.6|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCumsums   | 0.0181| 0.0196| 0.0382| 0.0285| 0.0543| 0.0708|
|apply+cumsum | 1.9802| 2.1015| 2.5756| 2.2200| 2.4660| 7.4427|


|expr         |   min|  lq|  mean| median|    uq|   max|
|:------------|-----:|---:|-----:|------:|-----:|-----:|
|rowCumsums   |   1.0|   1|  1.00|   1.00|  1.00|   1.0|
|apply+cumsum | 109.4| 107| 67.49|  77.93| 45.43| 105.1|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x1000,benchmark.png)
![](figures/rowCumsums,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCumsums | 18.09| 19.63| 38.17|  28.49| 54.28| 70.83|
|1  |colCumsums | 20.02| 26.75| 42.04|  38.88| 60.05| 69.68|


|   |expr       |   min|    lq|  mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colCumsums | 1.106| 1.363| 1.101|  1.365| 1.106| 0.9837|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651293 34.8    1168576  62.5  1168576  62.5
Vcells 12244518 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651287 34.8    1168576  62.5  1168576  62.5
Vcells 12344561 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|  mean| median|     uq|   max|
|:------------|------:|------:|-----:|------:|------:|-----:|
|colCumsums   | 0.1721| 0.2162| 0.509|  0.287| 0.3544| 21.83|
|apply+cumsum | 5.2708| 5.6103| 7.557|  6.708| 9.0555| 26.16|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumsum | 30.63| 25.96| 14.85|  23.37| 25.55| 1.198|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|  mean| median|     uq|    max|
|:------------|------:|------:|-----:|------:|------:|------:|
|rowCumsums   | 0.1667| 0.1942| 0.288| 0.3411| 0.3595|  0.477|
|apply+cumsum | 5.4944| 5.9670| 7.690| 7.1216| 8.5927| 28.871|


|expr         |   min|    lq|  mean| median|   uq|   max|
|:------------|-----:|-----:|-----:|------:|----:|-----:|
|rowCumsums   |  1.00|  1.00|  1.00|   1.00|  1.0|  1.00|
|apply+cumsum | 32.96| 30.72| 26.71|  20.88| 23.9| 60.53|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x1000,benchmark.png)
![](figures/rowCumsums,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq| mean| median|    uq|   max|
|:----------|-----:|-----:|----:|------:|-----:|-----:|
|colCumsums | 172.1| 216.2|  509|  287.0| 354.4| 21833|
|rowCumsums | 166.7| 194.2|  288|  341.1| 359.5|   477|


|expr       |    min|     lq|   mean| median|    uq|    max|
|:----------|------:|------:|------:|------:|-----:|------:|
|colCumsums | 1.0000| 1.0000| 1.0000|  1.000| 1.000| 1.0000|
|rowCumsums | 0.9687| 0.8985| 0.5658|  1.188| 1.015| 0.0218|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651330 34.8    1168576  62.5  1168576  62.5
Vcells 12244543 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   651324 34.8    1168576  62.5  1168576  62.5
Vcells 12344586 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|   max|
|:------------|------:|------:|------:|------:|------:|-----:|
|colCumsums   | 0.1617| 0.2135| 0.3361| 0.2466| 0.3696| 5.123|
|apply+cumsum | 3.7337| 4.5213| 5.6149| 5.9803| 6.4129| 8.976|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cumsum | 23.09| 21.18| 16.71|  24.25| 17.35| 1.752|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|     lq|   mean| median|    uq|    max|
|:------------|-----:|------:|------:|------:|-----:|------:|
|rowCumsums   | 0.169| 0.2387| 0.3889| 0.3615| 0.405|  6.648|
|apply+cumsum | 3.915| 6.3735| 6.9426| 6.9051| 7.407| 17.676|


|expr         |   min|   lq|  mean| median|    uq|   max|
|:------------|-----:|----:|-----:|------:|-----:|-----:|
|rowCumsums   |  1.00|  1.0|  1.00|    1.0|  1.00| 1.000|
|apply+cumsum | 23.16| 26.7| 17.85|   19.1| 18.29| 2.659|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x100,benchmark.png)
![](figures/rowCumsums,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|  max|
|:----------|-----:|-----:|-----:|------:|-----:|----:|
|colCumsums | 161.7| 213.5| 336.1|  246.6| 369.6| 5123|
|rowCumsums | 169.0| 238.7| 388.9|  361.5| 405.0| 6648|


|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCumsums | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCumsums | 1.045| 1.118| 1.157|  1.466| 1.096| 1.298|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x100,benchmark.png)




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
Total processing time was 37.19 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumsums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:01:34 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



