





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks  on subsetted computation

This report benchmark the performance of colAnyMissings() and rowAnyMissings() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605851 32.4    1168576 62.5  1168576  62.5
Vcells 939061  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605188 32.4    1168576 62.5  1168576  62.5
Vcells 937668  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.003930| 0.0040980| 0.0046034| 0.0042700| 0.0045065| 0.029635|
|2  |colAnyMissings(X,rows,cols)  | 0.004184| 0.0045100| 0.0047292| 0.0047125| 0.0048825| 0.005590|
|3  |colAnyMissings(X[rows,cols]) | 0.005309| 0.0057465| 0.0060435| 0.0059175| 0.0061275| 0.014458|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.064631| 1.100537| 1.027319| 1.103630| 1.083435| 0.1886283|
|3  |colAnyMissings(X[rows,cols]) | 1.350891| 1.402269| 1.312831| 1.385831| 1.359703| 0.4878691|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 0.003900| 0.004142| 0.0045841| 0.0043035| 0.004585| 0.025690|
|2  |rowAnyMissings(X,cols,rows)  | 0.004180| 0.004587| 0.0048415| 0.0048085| 0.004988| 0.006771|
|3  |rowAnyMissings(X[cols,rows]) | 0.005397| 0.005731| 0.0060164| 0.0059090| 0.006154| 0.009940|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.071795| 1.107436| 1.056153| 1.117346| 1.087895| 0.2635656|
|3  |rowAnyMissings(X[cols,rows]) | 1.383846| 1.383631| 1.312458| 1.373068| 1.342203| 0.3869210|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |  min|    lq|    mean| median|     uq|    max|
|:--|:------------------|----:|-----:|-------:|------:|------:|------:|
|1  |colAnyMissings_X_S | 3.93| 4.098| 4.60344| 4.2700| 4.5065| 29.635|
|2  |rowAnyMissings_X_S | 3.90| 4.142| 4.58410| 4.3035| 4.5850| 25.690|


|   |expr               |       min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings_X_S | 0.9923664| 1.010737| 0.9957988| 1.007845| 1.017419| 0.8668804|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605255 32.4    1168576 62.5  1168576  62.5
Vcells 941302  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605249 32.4    1168576 62.5  1168576  62.5
Vcells 946385  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.007542| 0.007973| 0.0081510| 0.0080850| 0.0082840| 0.009498|
|2  |colAnyMissings(X,rows,cols)  | 0.011016| 0.011523| 0.0120080| 0.0117395| 0.0119565| 0.036055|
|3  |colAnyMissings(X[rows,cols]) | 0.023609| 0.024115| 0.0243968| 0.0242625| 0.0244950| 0.028790|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.460621| 1.445253| 1.473197| 1.452010| 1.443324| 3.796062|
|3  |colAnyMissings(X[rows,cols]) | 3.130337| 3.024583| 2.993095| 3.000928| 2.956905| 3.031165|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.010186| 0.0106340| 0.0108199| 0.0107995| 0.0109755| 0.012351|
|2  |rowAnyMissings(X,cols,rows)  | 0.015495| 0.0159855| 0.0162700| 0.0162165| 0.0164070| 0.019842|
|3  |rowAnyMissings(X[cols,rows]) | 0.028233| 0.0286520| 0.0292161| 0.0288490| 0.0291035| 0.057012|


|   |expr                         |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.521206| 1.503244| 1.50371| 1.501597| 1.494875| 1.606510|
|3  |rowAnyMissings(X[cols,rows]) | 2.771746| 2.694377| 2.70022| 2.671327| 2.651679| 4.615983|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|     lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S |  7.542|  7.973|  8.15101|  8.0850|  8.2840|  9.498|
|2  |rowAnyMissings_X_S | 10.186| 10.634| 10.81988| 10.7995| 10.9755| 12.351|


|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.35057| 1.333751| 1.327428| 1.335745| 1.324903| 1.300379|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605289 32.4    1168576 62.5  1168576  62.5
Vcells 942082  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605283 32.4    1168576 62.5  1168576  62.5
Vcells 947165  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 0.006656| 0.007072| 0.0074666| 0.0072725| 0.007544| 0.016287|
|2  |colAnyMissings(X,rows,cols)  | 0.010569| 0.011055| 0.0114239| 0.0113185| 0.011517| 0.021135|
|3  |colAnyMissings(X[rows,cols]) | 0.027067| 0.027518| 0.0285389| 0.0277260| 0.028066| 0.055641|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.587891| 1.563207| 1.530009| 1.556342| 1.526644| 1.297661|
|3  |colAnyMissings(X[rows,cols]) | 4.066556| 3.891120| 3.822225| 3.812444| 3.720308| 3.416283|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.008481| 0.0088435| 0.0092624| 0.0090485| 0.0092135| 0.030655|
|2  |rowAnyMissings(X,cols,rows)  | 0.014586| 0.0150505| 0.0153786| 0.0152905| 0.0154830| 0.025352|
|3  |rowAnyMissings(X[cols,rows]) | 0.024367| 0.0248470| 0.0251902| 0.0250855| 0.0253090| 0.030539|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.719844| 1.701871| 1.660324| 1.689838| 1.680469| 0.8270103|
|3  |rowAnyMissings(X[cols,rows]) | 2.873128| 2.809634| 2.719609| 2.772338| 2.746947| 0.9962160|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|     uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings_X_S | 6.656| 7.0720| 7.46656| 7.2725| 7.5440| 16.287|
|2  |rowAnyMissings_X_S | 8.481| 8.8435| 9.26242| 9.0485| 9.2135| 30.655|


|   |expr               |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.274189| 1.250495| 1.24052| 1.244208| 1.221302| 1.882176|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605324 32.4    1168576 62.5  1168576  62.5
Vcells 942855  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605318 32.4    1168576 62.5  1168576  62.5
Vcells 947938  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.008485| 0.009249| 0.0102292| 0.0095065| 0.0097765| 0.037379|
|2  |colAnyMissings(X,rows,cols)  | 0.014140| 0.014679| 0.0154830| 0.0151845| 0.0155810| 0.024075|
|3  |colAnyMissings(X[rows,cols]) | 0.025021| 0.025619| 0.0273632| 0.0259920| 0.0269755| 0.053338|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.666470| 1.587090| 1.513606| 1.597276| 1.593720| 0.6440782|
|3  |colAnyMissings(X[rows,cols]) | 2.948851| 2.769921| 2.674991| 2.734129| 2.759218| 1.4269510|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.009698| 0.0101080| 0.0106259| 0.010335| 0.0105380| 0.019749|
|2  |rowAnyMissings(X,cols,rows)  | 0.015051| 0.0156415| 0.0161166| 0.015905| 0.0161905| 0.024369|
|3  |rowAnyMissings(X[cols,rows]) | 0.029826| 0.0307745| 0.0316697| 0.031264| 0.0315290| 0.058460|


|   |expr                         |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.55197| 1.547438| 1.516727| 1.538945| 1.536392| 1.233936|
|3  |rowAnyMissings(X[cols,rows]) | 3.07548| 3.044569| 2.980428| 3.025060| 2.991934| 2.960150|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|     mean|  median|      uq|    max|
|:--|:------------------|-----:|------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 8.485|  9.249| 10.22925|  9.5065|  9.7765| 37.379|
|2  |rowAnyMissings_X_S | 9.698| 10.108| 10.62589| 10.3350| 10.5380| 19.749|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings_X_S | 1.142958| 1.092875| 1.038775| 1.087151| 1.077891| 0.5283448|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605361 32.4    1168576 62.5  1168576  62.5
Vcells 965422  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605355 32.4    1168576 62.5  1168576  62.5
Vcells 1015505  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.038221| 0.0387395| 0.0394708| 0.0389770| 0.0395505| 0.047269|
|2  |colAnyMissings(X,rows,cols)  | 0.071570| 0.0719445| 0.0743431| 0.0721685| 0.0741670| 0.149312|
|3  |colAnyMissings(X[rows,cols]) | 0.201624| 0.2028185| 0.2175604| 0.2034865| 0.2082805| 1.325190|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.872531| 1.857136| 1.883497| 1.851566| 1.875248|  3.158772|
|3  |colAnyMissings(X[rows,cols]) | 5.275215| 5.235444| 5.511931| 5.220681| 5.266191| 28.035076|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.048360| 0.0488875| 0.0507311| 0.049187| 0.0500585| 0.087262|
|2  |rowAnyMissings(X,cols,rows)  | 0.091783| 0.0922700| 0.0936143| 0.092568| 0.0946420| 0.120681|
|3  |rowAnyMissings(X[cols,rows]) | 0.198427| 0.1991980| 0.2135110| 0.199658| 0.2043215| 1.329159|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.897911| 1.887395| 1.845305| 1.881961| 1.890628|  1.382973|
|3  |rowAnyMissings(X[cols,rows]) | 4.103122| 4.074620| 4.208682| 4.059162| 4.081654| 15.231819|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean| median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAnyMissings_X_S | 38.221| 38.7395| 39.47081| 38.977| 39.5505| 47.269|
|2  |rowAnyMissings_X_S | 48.360| 48.8875| 50.73108| 49.187| 50.0585| 87.262|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.265273| 1.261955| 1.285281| 1.261949| 1.265686| 1.846073|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605396 32.4    1168576 62.5  1168576  62.5
Vcells 966102  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605390 32.4    1168576 62.5  1168576  62.5
Vcells 1016185  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.033512| 0.033998| 0.0345883| 0.0342295| 0.0345335| 0.057271|
|2  |colAnyMissings(X,rows,cols)  | 0.063850| 0.064297| 0.0656081| 0.0644740| 0.0659585| 0.094185|
|3  |colAnyMissings(X[rows,cols]) | 0.184605| 0.185194| 0.1996239| 0.1856805| 0.1905945| 1.304355|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colAnyMissings(X,rows,cols)  | 1.905288| 1.891199| 1.896832| 1.883580| 1.909986|  1.64455|
|3  |colAnyMissings(X[rows,cols]) | 5.508624| 5.447203| 5.771435| 5.424575| 5.519119| 22.77514|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.051644| 0.0521550| 0.0528045| 0.0524090| 0.0527920| 0.062221|
|2  |rowAnyMissings(X,cols,rows)  | 0.097103| 0.0975225| 0.0998917| 0.0977985| 0.0984305| 0.188369|
|3  |rowAnyMissings(X[cols,rows]) | 0.215823| 0.2169130| 0.2323402| 0.2176580| 0.2228880| 1.356143|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.880238| 1.869859| 1.891726| 1.866063| 1.864497|  3.027418|
|3  |rowAnyMissings(X[cols,rows]) | 4.179053| 4.159007| 4.400007| 4.153065| 4.222003| 21.795583|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|     lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 33.512| 33.998| 34.58827| 34.2295| 34.5335| 57.271|
|2  |rowAnyMissings_X_S | 51.644| 52.155| 52.80451| 52.4090| 52.7920| 62.221|


|   |expr               |     min|       lq|    mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.54106| 1.534061| 1.52666| 1.531106| 1.528719| 1.086431|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605446 32.4    1168576 62.5  1168576  62.5
Vcells 1057122  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605431 32.4    1168576 62.5  1168576  62.5
Vcells 1057290  8.1    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 0.004046| 0.0042635| 0.0046942| 0.0044230| 0.004684| 0.026277|
|2  |colAnyMissings(X,rows,cols)  | 0.004371| 0.0045510| 0.0048331| 0.0047385| 0.005008| 0.006025|
|3  |colAnyMissings(X[rows,cols]) | 0.005545| 0.0058710| 0.0060593| 0.0059820| 0.006151| 0.008763|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.080326| 1.067433| 1.029603| 1.071332| 1.069172| 0.2292880|
|3  |colAnyMissings(X[rows,cols]) | 1.370489| 1.377038| 1.290802| 1.352476| 1.313194| 0.3334856|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.004080| 0.0043600| 0.0048197| 0.004538| 0.0047890| 0.026758|
|2  |rowAnyMissings(X,cols,rows)  | 0.004434| 0.0047025| 0.0050023| 0.004983| 0.0052230| 0.007697|
|3  |rowAnyMissings(X[cols,rows]) | 0.005732| 0.0060650| 0.0063148| 0.006242| 0.0064605| 0.010852|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.086765| 1.078555| 1.037890| 1.098061| 1.090624| 0.2876523|
|3  |rowAnyMissings(X[cols,rows]) | 1.404902| 1.391055| 1.310205| 1.375496| 1.349029| 0.4055610|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 4.046| 4.2635| 4.69419|  4.423| 4.684| 26.277|
|2  |rowAnyMissings_X_S | 4.080| 4.3600| 4.81971|  4.538| 4.789| 26.758|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.008403| 1.022634| 1.026739| 1.026001| 1.022417| 1.018305|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605471 32.4    1168576 62.5  1168576  62.5
Vcells 1062978  8.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605465 32.4    1168576 62.5  1168576  62.5
Vcells 1073061  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 0.017283| 0.0176885| 0.0179181| 0.0178550| 0.018023| 0.021162|
|2  |colAnyMissings(X,rows,cols)  | 0.020601| 0.0209700| 0.0215980| 0.0211350| 0.021349| 0.052177|
|3  |colAnyMissings(X[rows,cols]) | 0.033742| 0.0343060| 0.0346596| 0.0345645| 0.034759| 0.045339|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.191981| 1.185516| 1.205375| 1.183702| 1.184542| 2.465599|
|3  |colAnyMissings(X[rows,cols]) | 1.952323| 1.939452| 1.934336| 1.935844| 1.928591| 2.142472|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.021429| 0.0217175| 0.0219877| 0.0219065| 0.0221135| 0.026229|
|2  |rowAnyMissings(X,cols,rows)  | 0.024516| 0.0249620| 0.0251666| 0.0250885| 0.0253265| 0.027171|
|3  |rowAnyMissings(X[cols,rows]) | 0.037885| 0.0385265| 0.0391985| 0.0387805| 0.0391165| 0.069061|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.144057| 1.149396| 1.144578| 1.145254| 1.145296| 1.035914|
|3  |rowAnyMissings(X[cols,rows]) | 1.767931| 1.773984| 1.782746| 1.770274| 1.768897| 2.633002|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 17.283| 17.6885| 17.91807| 17.8550| 18.0230| 21.162|
|2  |rowAnyMissings_X_S | 21.429| 21.7175| 21.98770| 21.9065| 22.1135| 26.229|


|   |expr               |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnyMissings_X_S | 1.239889| 1.227775| 1.227124| 1.226911| 1.22696| 1.239439|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605505 32.4    1168576 62.5  1168576  62.5
Vcells 1064306  8.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605499 32.4    1168576 62.5  1168576  62.5
Vcells 1074389  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.016860| 0.0172835| 0.0177822| 0.0175145| 0.0182030| 0.025603|
|2  |colAnyMissings(X,rows,cols)  | 0.021025| 0.0214030| 0.0218613| 0.0216270| 0.0223205| 0.025540|
|3  |colAnyMissings(X[rows,cols]) | 0.039471| 0.0398235| 0.0412779| 0.0402480| 0.0412295| 0.074272|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.247034| 1.238349| 1.229389| 1.234805| 1.226199| 0.9975394|
|3  |colAnyMissings(X[rows,cols]) | 2.341103| 2.304134| 2.321300| 2.297982| 2.264984| 2.9009100|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 0.020648| 0.0211105| 0.0214683| 0.0212440| 0.021407| 0.041795|
|2  |rowAnyMissings(X,cols,rows)  | 0.025492| 0.0258825| 0.0263440| 0.0260365| 0.026207| 0.043885|
|3  |rowAnyMissings(X[cols,rows]) | 0.038840| 0.0396015| 0.0402778| 0.0401560| 0.040691| 0.049221|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.234599| 1.226049| 1.227113| 1.225593| 1.224226| 1.050006|
|3  |rowAnyMissings(X[cols,rows]) | 1.881054| 1.875915| 1.876150| 1.890228| 1.900827| 1.177677|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|     uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings_X_S | 16.860| 17.2835| 17.78224| 17.5145| 18.203| 25.603|
|2  |rowAnyMissings_X_S | 20.648| 21.1105| 21.46830| 21.2440| 21.407| 41.795|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.224674| 1.221425| 1.207289| 1.212938| 1.176015| 1.632426|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605540 32.4    1168576 62.5  1168576  62.5
Vcells 1064329  8.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605534 32.4    1168576 62.5  1168576  62.5
Vcells 1074412  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 0.019406| 0.0197025| 0.0202321| 0.0199605| 0.020250| 0.028715|
|2  |colAnyMissings(X,rows,cols)  | 0.023739| 0.0241115| 0.0246040| 0.0243610| 0.024578| 0.033222|
|3  |colAnyMissings(X[rows,cols]) | 0.037433| 0.0387720| 0.0397518| 0.0391725| 0.039653| 0.070684|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.223281| 1.223779| 1.216089| 1.220460| 1.213728| 1.156956|
|3  |colAnyMissings(X[rows,cols]) | 1.928940| 1.967872| 1.964786| 1.962501| 1.958173| 2.461571|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.022110| 0.0227765| 0.0231532| 0.022994| 0.0233805| 0.031134|
|2  |rowAnyMissings(X,cols,rows)  | 0.026115| 0.0268500| 0.0271877| 0.027201| 0.0274385| 0.028845|
|3  |rowAnyMissings(X[cols,rows]) | 0.043931| 0.0454430| 0.0463495| 0.045780| 0.0461940| 0.074754|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.181140| 1.178847| 1.174254| 1.182961| 1.173563| 0.9264791|
|3  |rowAnyMissings(X[cols,rows]) | 1.986929| 1.995170| 2.001864| 1.990954| 1.975749| 2.4010407|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 19.406| 19.7025| 20.23210| 19.9605| 20.2500| 28.715|
|2  |rowAnyMissings_X_S | 22.110| 22.7765| 23.15316| 22.9940| 23.3805| 31.134|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.139338| 1.156021| 1.144378| 1.151975| 1.154593| 1.084242|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605577 32.4    1168576 62.5  1168576  62.5
Vcells 1109711  8.5    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605571 32.4    1168576 62.5  1168576  62.5
Vcells 1209794  9.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.134314| 0.1346875| 0.1377530| 0.1348520| 0.1384460| 0.200910|
|2  |colAnyMissings(X,rows,cols)  | 0.164048| 0.1644580| 0.1685700| 0.1646825| 0.1690920| 0.291247|
|3  |colAnyMissings(X[rows,cols]) | 0.306356| 0.3082470| 0.3493675| 0.3095935| 0.3169395| 1.509353|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.221377| 1.221034| 1.223712| 1.221209| 1.221357| 1.449639|
|3  |colAnyMissings(X[rows,cols]) | 2.280894| 2.288609| 2.536187| 2.295802| 2.289264| 7.512583|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.171354| 0.1718645| 0.1768429| 0.1720630| 0.1769495| 0.240559|
|2  |rowAnyMissings(X,cols,rows)  | 0.200160| 0.2007035| 0.2069516| 0.2027020| 0.2065755| 0.268913|
|3  |rowAnyMissings(X[cols,rows]) | 0.348183| 0.3491305| 0.3970795| 0.3583245| 0.3657940| 1.468626|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.168108| 1.167801| 1.170257| 1.178068| 1.167426| 1.117867|
|3  |rowAnyMissings(X[cols,rows]) | 2.031951| 2.031429| 2.245380| 2.082519| 2.067223| 6.105055|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colAnyMissings_X_S | 134.314| 134.6875| 137.7530| 134.852| 138.4460| 200.910|
|2  |rowAnyMissings_X_S | 171.354| 171.8645| 176.8429| 172.063| 176.9495| 240.559|


|   |expr               |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.275772| 1.276024| 1.283767| 1.27594| 1.278112| 1.197347|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605603 32.4    1168576 62.5  1168576  62.5
Vcells 1109719  8.5    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605606 32.4    1168576 62.5  1168576  62.5
Vcells 1209817  9.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.129683| 0.129977| 0.1336606| 0.1303450| 0.1341725| 0.166936|
|2  |colAnyMissings(X,rows,cols)  | 0.158368| 0.158766| 0.1636090| 0.1591525| 0.1637000| 0.233014|
|3  |colAnyMissings(X[rows,cols]) | 0.306828| 0.307672| 0.3399021| 0.3158045| 0.3252990| 1.446570|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.221193| 1.221493| 1.224063| 1.221010| 1.220071| 1.395828|
|3  |colAnyMissings(X[rows,cols]) | 2.365985| 2.367126| 2.543024| 2.422836| 2.424483| 8.665417|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.173807| 0.1742315| 0.1777991| 0.1745090| 0.1792755| 0.209781|
|2  |rowAnyMissings(X,cols,rows)  | 0.203155| 0.2037125| 0.2106426| 0.2039395| 0.2096305| 0.336441|
|3  |rowAnyMissings(X[cols,rows]) | 0.347176| 0.3495285| 0.3902193| 0.3513375| 0.3601010| 1.473173|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.168854| 1.169206| 1.184722| 1.168648| 1.169320| 1.603773|
|3  |rowAnyMissings(X[cols,rows]) | 1.997480| 2.006115| 2.194721| 2.013292| 2.008646| 7.022433|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colAnyMissings_X_S | 129.683| 129.9770| 133.6606| 130.345| 134.1725| 166.936|
|2  |rowAnyMissings_X_S | 173.807| 174.2315| 177.7991| 174.509| 179.2755| 209.781|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.340245| 1.34048| 1.330228| 1.338824| 1.336157| 1.256655|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 7.8 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnyMissings_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:07:45 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



