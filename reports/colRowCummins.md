





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks

This report benchmark the performance of colCummins() and rowCummins() against alternative methods.

## Alternative methods

* apply() + cummin()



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
Ncells   651042 34.8    1168576  62.5  1168576  62.5
Vcells 12127090 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649731 34.7    1168576  62.5  1168576  62.5
Vcells 12123354 92.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0039| 0.0046| 0.0075| 0.0065| 0.0079| 0.1255|
|apply+cummin | 0.0997| 0.1036| 0.1072| 0.1051| 0.1066| 0.2802|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cummin | 25.89| 22.41| 14.32|  16.06| 13.51| 2.233|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0023| 0.0033| 0.0056| 0.0048| 0.0058| 0.0997|
|apply+cummin | 0.0693| 0.0724| 0.0771| 0.0735| 0.0751| 0.2348|


|expr         |   min|    lq|  mean| median| uq|   max|
|:------------|-----:|-----:|-----:|------:|--:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1| 1.000|
|apply+cummin | 29.98| 22.11| 13.68|  15.28| 13| 2.355|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 2.311| 3.273| 5.637|  4.813| 5.775|  99.7|
|1  |colCummins | 3.851| 4.621| 7.481|  6.545| 7.893| 125.5|


|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|1  |colCummins | 1.666| 1.412| 1.327|   1.36| 1.367| 1.259|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649821 34.8    1168576  62.5  1168576  62.5
Vcells 12124433 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649815 34.8    1168576  62.5  1168576  62.5
Vcells 12129476 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0262| 0.0354| 0.0452| 0.0452| 0.0545| 0.0897|
|apply+cummin | 0.5085| 0.5320| 0.7480| 0.8744| 0.9352| 1.0182|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 19.43| 15.02| 16.56|  19.33| 17.17| 11.35|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|    uq|   max|
|:------------|------:|------:|------:|------:|-----:|-----:|
|rowCummins   | 0.0239| 0.0337| 0.0434| 0.0431| 0.051| 0.107|
|apply+cummin | 0.5081| 0.5264| 0.7518| 0.8225| 0.941| 1.120|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 21.29| 15.63| 17.34|  19.08| 18.45| 10.47|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 23.87| 33.68| 43.35|  43.12| 51.01| 107.0|
|1  |colCummins | 26.18| 35.42| 45.17|  45.23| 54.47|  89.7|


|   |expr       |   min|    lq|  mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colCummins | 1.097| 1.051| 1.042|  1.049| 1.068| 0.8381|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649856 34.8    1168576  62.5  1168576  62.5
Vcells 12124456 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649850 34.8    1168576  62.5  1168576  62.5
Vcells 12129499 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0289| 0.0335| 0.0424| 0.0395| 0.0479| 0.0920|
|apply+cummin | 0.3749| 0.3865| 0.5601| 0.6092| 0.6625| 0.7561|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cummin | 12.99| 11.54| 13.21|  15.44| 13.82| 8.217|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0493| 0.0525| 0.0591| 0.0562| 0.0627| 0.1082|
|apply+cummin | 0.5905| 0.6019| 0.6356| 0.6204| 0.6567| 0.8796|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.000|
|apply+cummin | 11.98| 11.45| 10.76|  11.04| 10.47| 8.132|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins | 28.87| 33.49| 42.39|  39.46| 47.93|  92.0|
|rowCummins | 49.27| 52.55| 59.07|  56.20| 62.75| 108.2|


|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCummins | 1.707| 1.569| 1.394|  1.424| 1.309| 1.176|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649894 34.8    1168576  62.5  1168576  62.5
Vcells 12125016 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649888 34.8    1168576  62.5  1168576  62.5
Vcells 12130059 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0443| 0.0466| 0.0597| 0.0622| 0.0724| 0.0774|
|apply+cummin | 3.2625| 3.5379| 3.8095| 3.6149| 3.7364| 9.8240|


|expr         |   min|    lq|  mean| median|    uq| max|
|:------------|-----:|-----:|-----:|------:|-----:|---:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|   1|
|apply+cummin | 73.69| 75.95| 63.84|  58.15| 51.63| 127|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|    lq|   mean| median|     uq|   max|
|:------------|------:|-----:|------:|------:|------:|-----:|
|rowCummins   | 0.0227| 0.040| 0.0515| 0.0468| 0.0674| 0.127|
|apply+cummin | 1.8574| 2.021| 3.2118| 3.6209| 3.8026| 7.473|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 81.78| 50.49| 62.43|  77.41| 56.44| 58.83|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCummins | 22.71| 40.04| 51.45|  46.77| 67.37| 127.04|
|1  |colCummins | 44.27| 46.58| 59.67|  62.17| 72.37|  77.38|


|   |expr       |   min|    lq| mean| median|    uq|    max|
|:--|:----------|-----:|-----:|----:|------:|-----:|------:|
|2  |rowCummins | 1.000| 1.000| 1.00|  1.000| 1.000| 1.0000|
|1  |colCummins | 1.949| 1.163| 1.16|  1.329| 1.074| 0.6091|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649929 34.8    1168576  62.5  1168576  62.5
Vcells 12125355 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649923 34.8    1168576  62.5  1168576  62.5
Vcells 12175398 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|  mean| median|     uq|    max|
|:------------|------:|------:|-----:|------:|------:|------:|
|colCummins   | 0.2541| 0.3022| 0.351| 0.3376| 0.3913|  0.885|
|apply+cummin | 4.8358| 5.5189| 7.683| 8.0605| 8.5743| 29.180|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 19.03| 18.26| 21.89|  23.88| 21.91| 32.97|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|     max|
|:------------|------:|------:|------:|------:|------:|-------:|
|rowCummins   | 0.2071| 0.2529| 0.3186| 0.3451| 0.3902|  0.4423|
|apply+cummin | 4.9975| 5.6833| 7.4198| 7.1863| 8.2840| 28.3403|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 24.13| 22.47| 23.29|  20.82| 21.23| 64.07|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|   max|
|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins | 254.1| 302.2| 351.0|  337.6| 391.3| 885.0|
|rowCummins | 207.1| 252.9| 318.6|  345.1| 390.2| 442.3|


|expr       |    min|     lq|   mean| median|     uq|    max|
|:----------|------:|------:|------:|------:|------:|------:|
|colCummins | 1.0000| 1.0000| 1.0000|  1.000| 1.0000| 1.0000|
|rowCummins | 0.8152| 0.8369| 0.9075|  1.022| 0.9971| 0.4998|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649966 34.8    1168576  62.5  1168576  62.5
Vcells 12125777 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649960 34.8    1168576  62.5  1168576  62.5
Vcells 12175820 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|   max|
|:------------|------:|------:|------:|------:|------:|-----:|
|colCummins   | 0.2691| 0.3085| 0.4333| 0.3272| 0.3877| 9.174|
|apply+cummin | 3.3830| 4.1800| 4.8939| 5.3888| 5.5897| 6.723|


|expr         |   min|    lq|  mean| median|    uq|    max|
|:------------|-----:|-----:|-----:|------:|-----:|------:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00| 1.0000|
|apply+cummin | 12.57| 13.55| 11.29|  16.47| 14.42| 0.7329|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|    lq|   mean| median|     uq|   max|
|:------------|------:|-----:|------:|------:|------:|-----:|
|rowCummins   | 0.2202| 0.226| 0.3616|  0.271| 0.3476| 7.513|
|apply+cummin | 3.4342| 3.571| 4.1379|  3.699| 4.5702| 6.619|


|expr         |  min|   lq|  mean| median|    uq|   max|
|:------------|----:|----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.0|  1.0|  1.00|   1.00|  1.00| 1.000|
|apply+cummin | 15.6| 15.8| 11.44|  13.65| 13.15| 0.881|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|  max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|----:|
|2  |rowCummins | 220.2| 226.0| 361.6|  271.0| 347.6| 7513|
|1  |colCummins | 269.1| 308.5| 433.3|  327.2| 387.6| 9173|


|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCummins | 1.222| 1.365| 1.198|  1.207| 1.115| 1.221|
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
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650009 34.8    1168576  62.5  1168576  62.5
Vcells 12241921 93.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   649994 34.8    1168576  62.5  1168576  62.5
Vcells 12242049 93.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0046| 0.0058| 0.0081| 0.0083| 0.0092| 0.0323|
|apply+cummin | 0.1074| 0.1124| 0.1176| 0.1143| 0.1164| 0.3680|


|expr         |   min|    lq|  mean| median|   uq|   max|
|:------------|-----:|-----:|-----:|------:|----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.0|  1.00|
|apply+cummin | 23.25| 19.46| 14.61|  13.81| 12.6| 11.38|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0042| 0.0054| 0.0077| 0.0075| 0.0089| 0.0235|
|apply+cummin | 0.1043| 0.1093| 0.1201| 0.1128| 0.1284| 0.2895|


|expr         |   min|    lq|  mean| median|   uq|   max|
|:------------|-----:|-----:|-----:|------:|----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.0|  1.00|
|apply+cummin | 24.63| 20.28| 15.62|  15.02| 14.5| 12.33|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 4.236| 5.390| 7.689|  7.508| 8.855| 23.48|
|1  |colCummins | 4.620| 5.775| 8.050|  8.277| 9.240| 32.34|


|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCummins | 1.091| 1.071| 1.047|  1.103| 1.044| 1.377|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650037 34.8    1168576  62.5  1168576  62.5
Vcells 12241932 93.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650031 34.8    1168576  62.5  1168576  62.5
Vcells 12251975 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0423| 0.0472| 0.0636| 0.0581| 0.0774| 0.1024|
|apply+cummin | 0.5501| 0.5663| 0.7817| 0.6477| 1.0084| 1.3685|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 12.99| 12.01| 12.29|  11.14| 13.03| 13.36|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0370| 0.0397| 0.0639| 0.0683| 0.0824| 0.1059|
|apply+cummin | 0.5563| 0.6508| 0.8935| 0.9643| 1.0748| 1.2153|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 15.05| 16.41| 13.98|  14.11| 13.05| 11.48|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq| mean| median|    uq|   max|
|:----------|-----:|-----:|----:|------:|-----:|-----:|
|colCummins | 42.35| 47.16| 63.6|  58.13| 77.38| 102.4|
|rowCummins | 36.96| 39.65| 63.9|  68.33| 82.38| 105.9|


|expr       |    min|     lq|  mean| median|    uq|   max|
|:----------|------:|------:|-----:|------:|-----:|-----:|
|colCummins | 1.0000| 1.0000| 1.000|  1.000| 1.000| 1.000|
|rowCummins | 0.8727| 0.8408| 1.005|  1.175| 1.065| 1.034|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650072 34.8    1168576  62.5  1168576  62.5
Vcells 12242624 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650066 34.8    1168576  62.5  1168576  62.5
Vcells 12252667 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0416| 0.0664| 0.0727| 0.0735| 0.0808| 0.1247|
|apply+cummin | 0.4327| 0.5468| 0.6623| 0.6983| 0.7532| 0.8230|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00| 1.000| 1.000|  1.000| 1.000| 1.000|
|apply+cummin | 10.41| 8.235| 9.115|  9.497| 9.317| 6.599|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0393| 0.0466| 0.0639| 0.0674| 0.0747| 0.1301|
|apply+cummin | 0.4300| 0.4421| 0.6610| 0.7335| 0.7678| 0.8681|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00| 1.000|  1.00|   1.00|  1.00| 1.000|
|apply+cummin | 10.95| 9.492| 10.35|  10.89| 10.28| 6.671|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 39.27| 46.58| 63.86|  67.37| 74.68| 130.1|
|1  |colCummins | 41.58| 66.41| 72.66|  73.53| 80.84| 124.7|


|   |expr       |   min|    lq|  mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|1  |colCummins | 1.059| 1.426| 1.138|  1.091| 1.083| 0.9586|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650110 34.8    1168576  62.5  1168576  62.5
Vcells 12242650 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650104 34.8    1168576  62.5  1168576  62.5
Vcells 12252693 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.0416| 0.0452| 0.0692| 0.0706| 0.0783| 0.1028|
|apply+cummin | 1.9267| 2.1209| 2.8261| 2.5569| 3.4388| 6.5973|


|expr         |   min|    lq|  mean| median|   uq|   max|
|:------------|-----:|-----:|-----:|------:|----:|-----:|
|colCummins   |  1.00|  1.00|  1.00|    1.0|  1.0|  1.00|
|apply+cummin | 46.34| 46.89| 40.83|   36.2| 43.9| 64.19|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.0362| 0.0381| 0.0562| 0.0639| 0.0685| 0.0916|
|apply+cummin | 1.9498| 2.0980| 2.5211| 2.2079| 2.6758| 5.9799|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 53.88| 55.05| 44.88|  34.55| 39.05| 65.27|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCummins | 36.19| 38.11| 56.17|  63.90| 68.52|  91.62|
|1  |colCummins | 41.58| 45.23| 69.22|  70.64| 78.34| 102.78|


|   |expr       |   min|    lq|  mean| median|    uq|   max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCummins | 1.149| 1.187| 1.232|  1.105| 1.143| 1.122|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650145 34.8    1168576  62.5  1168576  62.5
Vcells 12243564 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650139 34.8    1168576  62.5  1168576  62.5
Vcells 12343607 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |   min|     lq|   mean| median|     uq|   max|
|:------------|-----:|------:|------:|------:|------:|-----:|
|colCummins   | 0.378| 0.4013| 0.7366| 0.5039| 0.5996| 22.90|
|apply+cummin | 5.530| 5.6604| 6.8831| 6.1683| 7.1091| 26.32|


|expr         |   min|   lq|  mean| median|    uq|   max|
|:------------|-----:|----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.0| 1.000|   1.00|  1.00| 1.000|
|apply+cummin | 14.63| 14.1| 9.345|  12.24| 11.86| 1.149|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|     max|
|:------------|------:|------:|------:|------:|------:|-------:|
|rowCummins   | 0.3484| 0.3574| 0.4652| 0.4508| 0.5001|  0.7634|
|apply+cummin | 5.7173| 6.1812| 7.9817| 7.5226| 8.4853| 25.9605|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|apply+cummin | 16.41| 17.29| 17.16|  16.69| 16.97| 34.01|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|  mean| median|    uq|     max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|-------:|
|2  |rowCummins | 348.4| 357.4| 465.2|  450.8| 500.1|   763.4|
|1  |colCummins | 378.0| 401.3| 736.6|  503.9| 599.6| 22904.0|


|   |expr       |   min|    lq|  mean| median|    uq| max|
|:--|:----------|-----:|-----:|-----:|------:|-----:|---:|
|2  |rowCummins | 1.000| 1.000| 1.000|  1.000| 1.000|   1|
|1  |colCummins | 1.085| 1.123| 1.583|  1.118| 1.199|  30|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650182 34.8    1168576  62.5  1168576  62.5
Vcells 12243589 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   650176 34.8    1168576  62.5  1168576  62.5
Vcells 12343632 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|colCummins   | 0.3723| 0.3942| 0.5596| 0.4918| 0.5965|  6.306|
|apply+cummin | 3.9773| 4.1315| 5.1847| 4.8300| 6.3437| 12.849|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|colCummins   |  1.00|  1.00| 1.000|  1.000|  1.00| 1.000|
|apply+cummin | 10.68| 10.48| 9.266|  9.822| 10.63| 2.038|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |    min|     lq|   mean| median|     uq|    max|
|:------------|------:|------:|------:|------:|------:|------:|
|rowCummins   | 0.3565| 0.3776| 0.5763| 0.5091| 0.6281|  5.227|
|apply+cummin | 4.1525| 4.7800| 5.9457| 6.0601| 6.8112| 13.770|


|expr         |   min|    lq|  mean| median|    uq|   max|
|:------------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCummins   |  1.00|  1.00|  1.00|    1.0|  1.00| 1.000|
|apply+cummin | 11.65| 12.66| 10.32|   11.9| 10.84| 2.634|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|  mean| median|    uq|  max|
|:----------|-----:|-----:|-----:|------:|-----:|----:|
|colCummins | 372.3| 394.2| 559.6|  491.8| 596.5| 6306|
|rowCummins | 356.5| 377.6| 576.3|  509.1| 628.1| 5227|


|expr       |    min|    lq| mean| median|    uq|    max|
|:----------|------:|-----:|----:|------:|-----:|------:|
|colCummins | 1.0000| 1.000| 1.00|  1.000| 1.000| 1.0000|
|rowCummins | 0.9576| 0.958| 1.03|  1.035| 1.053| 0.8289|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
Total processing time was 47.91 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCummins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:00:10 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



