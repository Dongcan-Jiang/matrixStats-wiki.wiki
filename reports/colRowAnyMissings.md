





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks

This report benchmark the performance of colAnyMissings() and rowAnyMissings() against alternative methods.

## Alternative methods

* colAnyMissings() and rowAnyMissings()
* apply() + anyMissing()
* colSums() + is.na() and rowSums() + is.na()

where

```r
> colAnyMissings <- function(x, ...) colAnys(x, value = NA)
```

and

```r
> rowAnyMissings <- function(x, ...) rowAnys(x, value = NA)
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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648358 34.7    1168576  62.5  1168576  62.5
Vcells 12124139 92.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   647820 34.6    1168576  62.5  1168576  62.5
Vcells 12122819 92.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0054| 0.0065| 0.0100| 0.0094| 0.0100| 0.1540|
|3  |colSums          | 0.0104| 0.0119| 0.0146| 0.0146| 0.0154| 0.0839|
|2  |apply+anyMissing | 0.1074| 0.1097| 0.1124| 0.1105| 0.1116| 0.2271|


|   |expr             |    min|     lq|   mean| median|     uq|   max|
|:--|:----------------|------:|------:|------:|------:|------:|-----:|
|1  |colAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000| 1.000|
|3  |colSums          |  1.928|  1.823|  1.459|  1.551|  1.538| 0.545|
|2  |apply+anyMissing | 19.926| 16.760| 11.264| 11.714| 11.153| 1.475|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0035| 0.0050| 0.0076| 0.0062| 0.0071| 0.1313|
|3  |rowSums          | 0.0058| 0.0077| 0.0109| 0.0104| 0.0112| 0.0766|
|2  |apply+anyMissing | 0.0674| 0.0718| 0.0841| 0.0731| 0.0839| 0.2464|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000| 1.0000|
|3  |rowSums          |  1.667|  1.538|  1.428|  1.688|  1.567| 0.5836|
|2  |apply+anyMissing | 19.442| 14.345| 10.991| 11.874| 11.782| 1.8768|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|  mean| median|     uq|   max|
|:--|:--------------|-----:|-----:|-----:|------:|------:|-----:|
|2  |rowAnyMissings | 3.465| 5.005| 7.650|  6.160|  7.123| 131.3|
|1  |colAnyMissings | 5.390| 6.546| 9.983|  9.432| 10.010| 154.0|


|   |expr           |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colAnyMissings | 1.556| 1.308| 1.305|  1.531| 1.405| 1.173|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   647962 34.7    1168576  62.5  1168576  62.5
Vcells 12124144 92.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   647956 34.7    1168576  62.5  1168576  62.5
Vcells 12129187 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0116| 0.0139| 0.0176| 0.0169| 0.0200| 0.0331|
|3  |colSums          | 0.0181| 0.0196| 0.0267| 0.0243| 0.0291| 0.1012|
|2  |apply+anyMissing | 0.4874| 0.5062| 0.5973| 0.5690| 0.6000| 0.8727|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|3  |colSums          |  1.566|  1.417|  1.516|  1.432|  1.452|  3.058|
|2  |apply+anyMissing | 42.195| 36.526| 33.881| 33.589| 29.970| 26.360|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0146| 0.0166| 0.0211| 0.0187| 0.0206| 0.1898|
|3  |rowSums          | 0.0381| 0.0398| 0.0444| 0.0416| 0.0483| 0.0585|
|2  |apply+anyMissing | 0.4862| 0.4995| 0.5547| 0.5605| 0.5836| 0.8935|


|   |expr             |    min|     lq|  mean| median|     uq|    max|
|:--|:----------------|------:|------:|-----:|------:|------:|------:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.00|  1.000|  1.000| 1.0000|
|3  |rowSums          |  2.605|  2.407|  2.11|  2.227|  2.346| 0.3083|
|2  |apply+anyMissing | 33.233| 30.174| 26.34| 30.020| 28.336| 4.7079|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 11.55| 13.86| 17.63|  16.94| 20.02|  33.11|
|rowAnyMissings | 14.63| 16.55| 21.05|  18.67| 20.60| 189.78|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowAnyMissings | 1.267| 1.194| 1.194|  1.102| 1.029| 5.732|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648002 34.7    1168576  62.5  1168576  62.5
Vcells 12124385 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   647996 34.7    1168576  62.5  1168576  62.5
Vcells 12129428 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0096| 0.0123| 0.0168| 0.0156| 0.0196| 0.0785|
|3  |colSums          | 0.0158| 0.0219| 0.0292| 0.0320| 0.0354| 0.0616|
|2  |apply+anyMissing | 0.2406| 0.3141| 0.3438| 0.3580| 0.3774| 0.7018|


|   |expr             |   min|     lq|  mean| median|     uq|    max|
|:--|:----------------|-----:|------:|-----:|------:|------:|------:|
|1  |colAnyMissings   |  1.00|  1.000|  1.00|  1.000|  1.000| 1.0000|
|3  |colSums          |  1.64|  1.781|  1.74|  2.049|  1.804| 0.7843|
|2  |apply+anyMissing | 25.00| 25.498| 20.52| 22.962| 19.225| 8.9361|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0208| 0.0246| 0.0300| 0.0293| 0.0346| 0.0531|
|3  |rowSums          | 0.0381| 0.0447| 0.0569| 0.0591| 0.0651| 0.1105|
|2  |apply+anyMissing | 0.2387| 0.3232| 0.3919| 0.4148| 0.4340| 1.2730|


|   |expr             |    min|     lq|   mean| median|     uq|   max|
|:--|:----------------|------:|------:|------:|------:|------:|-----:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.000|   1.00|  1.000|  1.00|
|3  |rowSums          |  1.833|  1.812|  1.893|   2.02|  1.878|  2.08|
|2  |apply+anyMissing | 11.481| 13.117| 13.049|  14.18| 12.527| 23.96|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|    lq|  mean| median|    uq|   max|
|:--------------|------:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings |  9.625| 12.32| 16.75|  15.59| 19.63| 78.53|
|rowAnyMissings | 20.788| 24.64| 30.04|  29.26| 34.65| 53.12|


|expr           |  min| lq|  mean| median|    uq|    max|
|:--------------|----:|--:|-----:|------:|-----:|------:|
|colAnyMissings | 1.00|  1| 1.000|  1.000| 1.000| 1.0000|
|rowAnyMissings | 2.16|  2| 1.793|  1.877| 1.765| 0.6765|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648032 34.7    1168576  62.5  1168576  62.5
Vcells 12125042 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648026 34.7    1168576  62.5  1168576  62.5
Vcells 12130085 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0208| 0.0239| 0.0364| 0.0389| 0.0466| 0.0920|
|3  |colSums          | 0.0219| 0.0248| 0.0462| 0.0491| 0.0597| 0.1051|
|2  |apply+anyMissing | 3.0080| 3.1763| 3.8375| 3.2873| 4.6645| 7.6891|


|   |expr             |     min|     lq|    mean| median|      uq|    max|
|:--|:----------------|-------:|------:|-------:|------:|-------:|------:|
|1  |colAnyMissings   |   1.000|   1.00|   1.000|  1.000|   1.000|  1.000|
|3  |colSums          |   1.056|   1.04|   1.267|  1.262|   1.281|  1.142|
|2  |apply+anyMissing | 144.693| 133.07| 105.296| 84.548| 100.137| 83.572|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0154| 0.0189| 0.0338| 0.0327| 0.0441| 0.0647|
|3  |rowSums          | 0.0427| 0.0475| 0.0713| 0.0701| 0.0785| 0.2225|
|2  |apply+anyMissing | 2.9722| 3.1936| 4.2047| 3.3524| 5.2750| 9.6889|


|   |expr             |     min|     lq|   mean|  median|      uq|    max|
|:--|:----------------|-------:|------:|------:|-------:|-------:|------:|
|1  |rowAnyMissings   |   1.000|   1.00|   1.00|   1.000|   1.000|   1.00|
|3  |rowSums          |   2.775|   2.52|   2.11|   2.141|   1.782|   3.44|
|2  |apply+anyMissing | 193.014| 169.29| 124.37| 102.450| 119.673| 149.81|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowAnyMissings | 15.40| 18.86| 33.81|  32.72| 44.08| 64.67|
|1  |colAnyMissings | 20.79| 23.87| 36.44|  38.88| 46.58| 92.00|


|   |expr           |  min|    lq|  mean| median|    uq|   max|
|:--|:--------------|----:|-----:|-----:|------:|-----:|-----:|
|2  |rowAnyMissings | 1.00| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colAnyMissings | 1.35| 1.265| 1.078|  1.188| 1.057| 1.423|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648076 34.7    1168576  62.5  1168576  62.5
Vcells 12125455 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648070 34.7    1168576  62.5  1168576  62.5
Vcells 12175498 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|  mean| median|     uq|     max|
|:--|:----------------|------:|------:|-----:|------:|------:|-------:|
|1  |colAnyMissings   | 0.0874| 0.0909| 0.118| 0.1084| 0.1380|  0.3407|
|3  |colSums          | 0.1232| 0.1263| 0.174| 0.1694| 0.2131|  0.2845|
|2  |apply+anyMissing | 4.6884| 5.6267| 6.586| 5.8834| 7.3632| 13.9492|


|   |expr             |   min|    lq|   mean| median|     uq|    max|
|:--|:----------------|-----:|-----:|------:|------:|------:|------:|
|1  |colAnyMissings   |  1.00|  1.00|  1.000|  1.000|  1.000|  1.000|
|3  |colSums          |  1.41|  1.39|  1.475|  1.563|  1.544|  0.835|
|2  |apply+anyMissing | 53.65| 61.93| 55.825| 54.293| 53.354| 40.944|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|1  |rowAnyMissings   | 0.1113| 0.1530| 0.1736| 0.1796| 0.1984|  0.2949|
|3  |rowSums          | 0.3311| 0.3547| 0.4244| 0.4100| 0.4835|  0.6714|
|2  |apply+anyMissing | 4.7326| 6.2089| 7.8049| 7.3366| 8.6572| 19.2569|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|3  |rowSums          |  2.976|  2.318|  2.445|  2.283|  2.437|  2.277|
|2  |apply+anyMissing | 42.539| 40.576| 44.964| 40.854| 43.625| 65.305|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|  mean| median|    uq|   max|
|:--------------|------:|------:|-----:|------:|-----:|-----:|
|colAnyMissings |  87.39|  90.85| 118.0|  108.4| 138.0| 340.7|
|rowAnyMissings | 111.25| 153.02| 173.6|  179.6| 198.4| 294.9|


|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowAnyMissings | 1.273| 1.684| 1.471|  1.657| 1.438| 0.8655|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648107 34.7    1168576  62.5  1168576  62.5
Vcells 12125968 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648101 34.7    1168576  62.5  1168576  62.5
Vcells 12176011 92.9   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0743| 0.0887| 0.1106| 0.1051| 0.1240| 0.3865|
|3  |colSums          | 0.1124| 0.1170| 0.1810| 0.1682| 0.2198| 0.3534|
|2  |apply+anyMissing | 2.0672| 2.8152| 2.9291| 2.8743| 3.2094| 4.8088|


|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|1  |colAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|3  |colSums          |  1.513|  1.319|  1.637|  1.601|  1.773|  0.9143|
|2  |apply+anyMissing | 27.823| 31.727| 26.492| 27.350| 25.891| 12.4422|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.1201| 0.1228| 0.1523| 0.1419| 0.1759| 0.2214|
|3  |rowSums          | 0.3311| 0.3388| 0.3932| 0.3697| 0.4431| 0.6078|
|2  |apply+anyMissing | 2.0915| 2.6883| 3.0981| 3.0681| 3.5474| 4.4393|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|3  |rowSums          |  2.756|  2.759|  2.582|  2.607|  2.519|  2.746|
|2  |apply+anyMissing | 17.413| 21.892| 20.345| 21.628| 20.164| 20.055|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|     lq|  mean| median|    uq|   max|
|:--------------|-----:|------:|-----:|------:|-----:|-----:|
|colAnyMissings |  74.3|  88.73| 110.6|  105.1| 124.0| 386.5|
|rowAnyMissings | 120.1| 122.80| 152.3|  141.9| 175.9| 221.3|


|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 1.000| 1.000| 1.000|   1.00| 1.000| 1.0000|
|rowAnyMissings | 1.617| 1.384| 1.377|   1.35| 1.419| 0.5727|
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
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648153 34.7    1168576  62.5  1168576  62.5
Vcells 12241650 93.4   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648138 34.7    1168576  62.5  1168576  62.5
Vcells 12241778 93.4   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |colAnyMissings   | 0.0046| 0.0065| 0.0083| 0.0077| 0.0100| 0.0239|
|3  |colSums          | 0.0065| 0.0104| 0.0128| 0.0115| 0.0150| 0.0862|
|2  |apply+anyMissing | 0.0693| 0.0753| 0.1019| 0.1097| 0.1116| 0.2256|


|   |expr             |    min|     lq|  mean| median|    uq|   max|
|:--|:----------------|------:|------:|-----:|------:|-----:|-----:|
|1  |colAnyMissings   |  1.000|  1.000|  1.00|   1.00|  1.00| 1.000|
|3  |colSums          |  1.417|  1.588|  1.54|   1.50|  1.50| 3.613|
|2  |apply+anyMissing | 14.995| 11.499| 12.31|  14.25| 11.15| 9.451|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0038| 0.0046| 0.0060| 0.0058| 0.0065| 0.0181|
|3  |rowSums          | 0.0054| 0.0073| 0.0099| 0.0090| 0.0108| 0.0774|
|2  |apply+anyMissing | 0.0674| 0.0708| 0.0754| 0.0726| 0.0737| 0.1798|


|   |expr             |  min|     lq|   mean| median|     uq|   max|
|:--|:----------------|----:|------:|------:|------:|------:|-----:|
|1  |rowAnyMissings   |  1.0|  1.000|  1.000|  1.000|  1.000| 1.000|
|3  |rowSums          |  1.4|  1.583|  1.645|  1.566|  1.647| 4.276|
|2  |apply+anyMissing | 17.5| 15.329| 12.533| 12.563| 11.264| 9.936|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|  mean| median|     uq|   max|
|:--|:--------------|-----:|-----:|-----:|------:|------:|-----:|
|2  |rowAnyMissings | 3.850| 4.621| 6.014|  5.776|  6.545| 18.09|
|1  |colAnyMissings | 4.621| 6.545| 8.281|  7.700| 10.010| 23.87|


|   |expr           | min|    lq|  mean| median|    uq|   max|
|:--|:--------------|---:|-----:|-----:|------:|-----:|-----:|
|2  |rowAnyMissings | 1.0| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colAnyMissings | 1.2| 1.416| 1.377|  1.333| 1.529| 1.319|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648178 34.7    1168576  62.5  1168576  62.5
Vcells 12242435 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648172 34.7    1168576  62.5  1168576  62.5
Vcells 12252478 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |colSums          | 0.0162| 0.0223| 0.0280| 0.0258| 0.0304| 0.1051|
|1  |colAnyMissings   | 0.0269| 0.0296| 0.0397| 0.0373| 0.0466| 0.0762|
|2  |apply+anyMissing | 0.5035| 0.5414| 0.7177| 0.7807| 0.8527| 1.1626|


|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|3  |colSums          |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |colAnyMissings   |  1.667|  1.328|  1.418|  1.448|  1.532|  0.7253|
|2  |apply+anyMissing | 31.141| 24.249| 25.619| 30.267| 28.037| 11.0622|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0304| 0.0354| 0.0482| 0.0389| 0.0620| 0.1093|
|3  |rowSums          | 0.0308| 0.0331| 0.0435| 0.0393| 0.0504| 0.0889|
|2  |apply+anyMissing | 0.5043| 0.5303| 0.7666| 0.6161| 1.0400| 1.4205|


|   |expr             |    min|      lq|    mean| median|      uq|     max|
|:--|:----------------|------:|-------:|-------:|------:|-------:|-------:|
|1  |rowAnyMissings   |  1.000|  1.0000|  1.0000|   1.00|  1.0000|  1.0000|
|3  |rowSums          |  1.013|  0.9348|  0.9033|   1.01|  0.8137|  0.8134|
|2  |apply+anyMissing | 16.582| 14.9725| 15.9135|  15.85| 16.7794| 12.9928|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 26.95| 29.64| 39.72|  37.34| 46.58|  76.22|
|rowAnyMissings | 30.41| 35.42| 48.17|  38.88| 61.98| 109.33|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowAnyMissings | 1.129| 1.195| 1.213|  1.041| 1.331| 1.434|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648218 34.7    1168576  62.5  1168576  62.5
Vcells 12243296 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648212 34.7    1168576  62.5  1168576  62.5
Vcells 12253339 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |colSums          | 0.0162| 0.0185| 0.0258| 0.0223| 0.0304| 0.0608|
|1  |colAnyMissings   | 0.0266| 0.0294| 0.0397| 0.0320| 0.0504| 0.1178|
|2  |apply+anyMissing | 0.2579| 0.2668| 0.3782| 0.3416| 0.4864| 0.7410|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |colSums          |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colAnyMissings   |  1.643|  1.594|  1.542|  1.431|  1.658|  1.937|
|2  |apply+anyMissing | 15.951| 14.437| 14.681| 15.301| 15.993| 12.183|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0281| 0.0306| 0.0408| 0.0337| 0.0527| 0.0870|
|3  |rowSums          | 0.0320| 0.0345| 0.0427| 0.0414| 0.0481| 0.0678|
|2  |apply+anyMissing | 0.2587| 0.2702| 0.3606| 0.3422| 0.4494| 0.7591|


|   |expr             |   min|    lq|  mean| median|     uq|    max|
|:--|:----------------|-----:|-----:|-----:|------:|------:|------:|
|1  |rowAnyMissings   | 1.000| 1.000| 1.000|  1.000| 1.0000| 1.0000|
|3  |rowSums          | 1.137| 1.126| 1.047|  1.229| 0.9124| 0.7788|
|2  |apply+anyMissing | 9.205| 8.830| 8.845| 10.160| 8.5219| 8.7256|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings | 26.56| 29.45| 39.71|  31.95| 50.43| 117.8|
|rowAnyMissings | 28.10| 30.61| 40.76|  33.68| 52.74|  87.0|


|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowAnyMissings | 1.058| 1.039| 1.026|  1.054| 1.046| 0.7386|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648248 34.7    1168576  62.5  1168576  62.5
Vcells 12243314 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648242 34.7    1168576  62.5  1168576  62.5
Vcells 12253357 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |colSums          | 0.0200| 0.0316| 0.0752| 0.0514| 0.0674|  2.522|
|1  |colAnyMissings   | 0.0277| 0.0460| 0.0562| 0.0535| 0.0703|  0.127|
|2  |apply+anyMissing | 3.0970| 3.4946| 4.5242| 4.4514| 5.2810| 12.666|


|   |expr             |     min|      lq|   mean| median|     uq|    max|
|:--|:----------------|-------:|-------:|------:|------:|------:|------:|
|3  |colSums          |   1.000|   1.000|  1.000|  1.000|  1.000| 1.0000|
|1  |colAnyMissings   |   1.385|   1.457|  0.747|  1.041|  1.043| 0.0504|
|2  |apply+anyMissing | 154.701| 110.705| 60.139| 86.618| 78.390| 5.0227|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|1  |rowAnyMissings   | 0.0327| 0.0381| 0.0570| 0.0531| 0.0666| 0.1378|
|3  |rowSums          | 0.0366| 0.0408| 0.0627| 0.0606| 0.0778| 0.1497|
|2  |apply+anyMissing | 3.0442| 3.2983| 4.3310| 3.8118| 5.4712| 7.3314|


|   |expr             |    min|     lq|  mean| median|     uq|    max|
|:--|:----------------|------:|------:|-----:|------:|------:|------:|
|1  |rowAnyMissings   |  1.000|  1.000|  1.00|  1.000|  1.000|  1.000|
|3  |rowSums          |  1.118|  1.071|  1.10|  1.141|  1.168|  1.087|
|2  |apply+anyMissing | 93.030| 86.544| 75.95| 71.752| 82.152| 53.198|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|  mean| median|    uq|   max|
|:--|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowAnyMissings | 32.72| 38.11| 57.02|  53.12| 66.60| 137.8|
|1  |colAnyMissings | 27.72| 46.00| 56.19|  53.51| 70.25| 127.0|


|   |expr           |   min|    lq|   mean| median|    uq|    max|
|:--|:--------------|-----:|-----:|------:|------:|-----:|------:|
|2  |rowAnyMissings | 1.000| 1.000| 1.0000|  1.000| 1.000| 1.0000|
|1  |colAnyMissings | 0.847| 1.207| 0.9854|  1.007| 1.055| 0.9218|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648292 34.7    1168576  62.5  1168576  62.5
Vcells 12244344 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648286 34.7    1168576  62.5  1168576  62.5
Vcells 12344387 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|3  |colSums          | 0.0989| 0.1064| 0.1580| 0.1353| 0.2250|  0.3453|
|1  |colAnyMissings   | 0.2479| 0.2656| 0.3597| 0.3274| 0.3961|  2.1704|
|2  |apply+anyMissing | 5.0179| 6.0965| 7.7686| 7.3157| 8.7452| 19.0598|


|   |expr             |    min|     lq|   mean| median|    uq|    max|
|:--|:----------------|------:|------:|------:|------:|-----:|------:|
|3  |colSums          |  1.000|  1.000|  1.000|   1.00|  1.00|  1.000|
|1  |colAnyMissings   |  2.506|  2.495|  2.276|   2.42|  1.76|  6.285|
|2  |apply+anyMissing | 50.719| 57.276| 49.154|  54.07| 38.87| 55.197|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|3  |rowSums          | 0.2483| 0.2618| 0.3156| 0.3137| 0.3480|  0.5443|
|1  |rowAnyMissings   | 0.2749| 0.2928| 0.3810| 0.3597| 0.4644|  0.5462|
|2  |apply+anyMissing | 5.2053| 7.1601| 8.6252| 8.2721| 9.4522| 19.7193|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |rowSums          |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |rowAnyMissings   |  1.107|  1.118|  1.207|  1.147|  1.335|  1.004|
|2  |apply+anyMissing | 20.964| 27.353| 27.325| 26.366| 27.161| 36.227|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 247.9| 265.6| 359.7|  327.4| 396.1| 2170.4|
|rowAnyMissings | 274.9| 292.8| 381.0|  359.7| 464.4|  546.2|


|expr           |   min|    lq|  mean| median|    uq|    max|
|:--------------|-----:|-----:|-----:|------:|-----:|------:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowAnyMissings | 1.109| 1.102| 1.059|  1.099| 1.173| 0.2517|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648323 34.7    1168576  62.5  1168576  62.5
Vcells 12244363 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   648317 34.7    1168576  62.5  1168576  62.5
Vcells 12344406 94.2   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|3  |colSums          | 0.1086| 0.1147| 0.1636| 0.1367| 0.2339|  0.2552|
|1  |colAnyMissings   | 0.2425| 0.2566| 0.3032| 0.2802| 0.3299|  0.4804|
|2  |apply+anyMissing | 2.3879| 2.5559| 3.3741| 3.2567| 3.7009| 17.5042|


|   |expr             |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------|------:|------:|------:|------:|------:|------:|
|3  |colSums          |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colAnyMissings   |  2.234|  2.237|  1.853|  2.051|  1.411|  1.882|
|2  |apply+anyMissing | 21.997| 22.280| 20.619| 23.831| 15.825| 68.584|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|   mean| median|     uq|     max|
|:--|:----------------|------:|------:|------:|------:|------:|-------:|
|3  |rowSums          | 0.2514| 0.2623| 0.3077| 0.3151| 0.3316|  0.4893|
|1  |rowAnyMissings   | 0.2776| 0.2903| 0.3676| 0.3320| 0.4695|  0.5347|
|2  |apply+anyMissing | 2.3686| 2.9707| 4.0789| 3.9462| 4.7528| 12.2958|


|   |expr             |   min|     lq|   mean| median|     uq|    max|
|:--|:----------------|-----:|------:|------:|------:|------:|------:|
|3  |rowSums          | 1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |rowAnyMissings   | 1.104|  1.106|  1.194|  1.054|  1.416|  1.093|
|2  |apply+anyMissing | 9.423| 11.323| 13.254| 12.524| 14.331| 25.131|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings | 242.5| 256.6| 303.2|  280.2| 329.9| 480.4|
|rowAnyMissings | 277.6| 290.3| 367.6|  332.0| 469.5| 534.7|


|expr           |   min|    lq|  mean| median|    uq|   max|
|:--------------|-----:|-----:|-----:|------:|-----:|-----:|
|colAnyMissings | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowAnyMissings | 1.144| 1.131| 1.212|  1.185| 1.423| 1.113|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 38.69 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnyMissings')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 16:57:45 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



