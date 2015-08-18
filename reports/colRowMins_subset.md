





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks on subsetted computation

This report benchmark the performance of colMins() and rowMins() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 624656 33.4    1168576 62.5  1168576  62.5
Vcells 958667  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623123 33.3    1168576 62.5  1168576  62.5
Vcells 954668  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.002481| 0.0026660| 0.0030416| 0.0027795| 0.0029205| 0.025616|
|2  |colMins(X,rows,cols)  | 0.002863| 0.0030415| 0.0031976| 0.0031870| 0.0033050| 0.004589|
|3  |colMins(X[rows,cols]) | 0.003982| 0.0041410| 0.0043283| 0.0042650| 0.0044490| 0.007014|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X,rows,cols)  | 1.153970| 1.140848| 1.051291| 1.146609| 1.131655| 0.1791458|
|3  |colMins(X[rows,cols]) | 1.604998| 1.553263| 1.423018| 1.534449| 1.523369| 0.2738132|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.002754| 0.0030320| 0.0035169| 0.0031525| 0.0033005| 0.029479|
|2  |rowMins(X,cols,rows)  | 0.003050| 0.0033050| 0.0035766| 0.0034340| 0.0036215| 0.012663|
|3  |rowMins(X[cols,rows]) | 0.004274| 0.0045095| 0.0047222| 0.0046425| 0.0048125| 0.010350|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X,cols,rows)  | 1.107480| 1.090040| 1.016984| 1.089294| 1.097258| 0.4295600|
|3  |rowMins(X[cols,rows]) | 1.551924| 1.487302| 1.342729| 1.472641| 1.458112| 0.3510974|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x10,benchmark.png)
![](figures/rowMins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|1  |colMins_X_S | 2.481| 2.666| 3.04164| 2.7795| 2.9205| 25.616|
|2  |rowMins_X_S | 2.754| 3.032| 3.51686| 3.1525| 3.3005| 29.479|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.110036| 1.137284| 1.156238| 1.134197| 1.130115| 1.150804|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623190 33.3    1168576 62.5  1168576  62.5
Vcells 958302  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623184 33.3    1168576 62.5  1168576  62.5
Vcells 963385  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.010477| 0.0109375| 0.0111751| 0.0111585| 0.0113445| 0.013691|
|2  |colMins(X,rows,cols)  | 0.015461| 0.0160560| 0.0164858| 0.0162530| 0.0164250| 0.040486|
|3  |colMins(X[rows,cols]) | 0.026571| 0.0268730| 0.0274078| 0.0270800| 0.0274185| 0.032624|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.475709| 1.467977| 1.475222| 1.456558| 1.447838| 2.957125|
|3  |colMins(X[rows,cols]) | 2.536127| 2.456960| 2.452573| 2.426849| 2.416898| 2.382879|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins_X_S           | 0.016367| 0.0168015| 0.0170461| 0.016983| 0.0172390| 0.018629|
|2  |rowMins(X,cols,rows)  | 0.016866| 0.0173345| 0.0177221| 0.017507| 0.0178050| 0.025638|
|3  |rowMins(X[cols,rows]) | 0.032317| 0.0328640| 0.0336602| 0.033230| 0.0338835| 0.059420|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X,cols,rows)  | 1.030488| 1.031723| 1.039657| 1.030854| 1.032833| 1.376241|
|3  |rowMins(X[cols,rows]) | 1.974522| 1.956016| 1.974656| 1.956662| 1.965514| 3.189650|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x100,benchmark.png)
![](figures/rowMins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 10.477| 10.9375| 11.17512| 11.1585| 11.3445| 13.691|
|2  |rowMins_X_S | 16.367| 16.8015| 17.04613| 16.9830| 17.2390| 18.629|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.562184| 1.536137| 1.525364| 1.521979| 1.519591| 1.360675|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623224 33.3    1168576 62.5  1168576  62.5
Vcells 959082  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623218 33.3    1168576 62.5  1168576  62.5
Vcells 964165  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.008268| 0.0084600| 0.0086434| 0.0086210| 0.0087785| 0.009606|
|2  |colMins(X,rows,cols)  | 0.013556| 0.0137935| 0.0140051| 0.0139715| 0.0141685| 0.016323|
|3  |colMins(X[rows,cols]) | 0.028433| 0.0287855| 0.0292088| 0.0288990| 0.0291000| 0.053298|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.639574| 1.630437| 1.620320| 1.620636| 1.614000| 1.699250|
|3  |colMins(X[rows,cols]) | 3.438921| 3.402541| 3.379317| 3.352163| 3.314917| 5.548407|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.017481| 0.0177210| 0.0181166| 0.0178985| 0.0180755| 0.029788|
|1  |rowMins_X_S           | 0.020802| 0.0209950| 0.0215912| 0.0211890| 0.0213570| 0.040607|
|3  |rowMins(X[cols,rows]) | 0.036490| 0.0368405| 0.0375081| 0.0370695| 0.0372980| 0.055454|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.189978| 1.184753| 1.191787| 1.183842| 1.181544| 1.363200|
|3  |rowMins(X[cols,rows]) | 2.087409| 2.078918| 2.070371| 2.071095| 2.063456| 1.861622|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x10,benchmark.png)
![](figures/rowMins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean| median|      uq|    max|
|:--|:-----------|------:|------:|--------:|------:|-------:|------:|
|1  |colMins_X_S |  8.268|  8.460|  8.64341|  8.621|  8.7785|  9.606|
|2  |rowMins_X_S | 20.802| 20.995| 21.59115| 21.189| 21.3570| 40.607|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 2.515965| 2.481679| 2.49799| 2.457835| 2.432876| 4.227254|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623259 33.3    1168576 62.5  1168576  62.5
Vcells 959782  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623253 33.3    1168576 62.5  1168576  62.5
Vcells 964865  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.017752| 0.018626| 0.0190434| 0.0188035| 0.0190520| 0.028408|
|2  |colMins(X,rows,cols)  | 0.024577| 0.024989| 0.0255479| 0.0253055| 0.0257175| 0.034518|
|3  |colMins(X[rows,cols]) | 0.033533| 0.034435| 0.0358223| 0.0346810| 0.0354095| 0.063850|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.384464| 1.341619| 1.341562| 1.345787| 1.349858| 1.215080|
|3  |colMins(X[rows,cols]) | 1.888970| 1.848760| 1.881090| 1.844391| 1.858571| 2.247606|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.020611| 0.0215470| 0.0223826| 0.0221865| 0.0227335| 0.030110|
|1  |rowMins_X_S           | 0.024691| 0.0252555| 0.0256417| 0.0254805| 0.0259940| 0.028430|
|3  |rowMins(X[cols,rows]) | 0.045091| 0.0457105| 0.0466418| 0.0459990| 0.0469510| 0.074642|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins_X_S           | 1.197952| 1.172112| 1.145608| 1.148469| 1.143423| 0.9442046|
|3  |rowMins(X[cols,rows]) | 2.187715| 2.121432| 2.083839| 2.073288| 2.065278| 2.4789771|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x1000,benchmark.png)
![](figures/rowMins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins_X_S | 17.752| 18.6260| 19.04338| 18.8035| 19.052| 28.408|
|2  |rowMins_X_S | 24.691| 25.2555| 25.64171| 25.4805| 25.994| 28.430|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.390885| 1.355927| 1.346489| 1.355093| 1.364371| 1.000774|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623296 33.3    1168576 62.5  1168576  62.5
Vcells 982323  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623290 33.3    1168576 62.5  1168576  62.5
Vcells 1032406  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.083438| 0.0840820| 0.0875954| 0.0843370| 0.0860730| 0.143744|
|2  |colMins(X,rows,cols)  | 0.133728| 0.1343785| 0.1381404| 0.1346985| 0.1382965| 0.227678|
|3  |colMins(X[rows,cols]) | 0.245781| 0.2468225| 0.2660636| 0.2476430| 0.2535535| 1.532860|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMins(X,rows,cols)  | 1.602723| 1.598184| 1.577028| 1.597146| 1.606735|  1.583913|
|3  |colMins(X[rows,cols]) | 2.945672| 2.935497| 3.037415| 2.936351| 2.945796| 10.663819|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins_X_S           | 0.129836| 0.1342740| 0.1393822| 0.1413925| 0.142599| 0.158317|
|2  |rowMins(X,cols,rows)  | 0.147848| 0.1524505| 0.1580947| 0.1590435| 0.162019| 0.184548|
|3  |rowMins(X[cols,rows]) | 0.279867| 0.2884630| 0.3114062| 0.2969425| 0.305869| 1.593695|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMins(X,cols,rows)  | 1.138729| 1.135369| 1.134253| 1.124837| 1.136186|  1.165687|
|3  |rowMins(X[cols,rows]) | 2.155542| 2.148316| 2.234190| 2.100129| 2.144959| 10.066481|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x1000,benchmark.png)
![](figures/rowMins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|      mean|   median|      uq|     max|
|:--|:-----------|-------:|-------:|---------:|--------:|-------:|-------:|
|1  |colMins_X_S |  83.438|  84.082|  87.59539|  84.3370|  86.073| 143.744|
|2  |rowMins_X_S | 129.836| 134.274| 139.38217| 141.3925| 142.599| 158.317|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.556078| 1.596941| 1.591204| 1.676518| 1.656722| 1.101382|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623331 33.3    1168576 62.5  1168576  62.5
Vcells 982925  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623325 33.3    1168576 62.5  1168576  62.5
Vcells 1033008  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.060931| 0.061535| 0.0626244| 0.0618745| 0.0629935| 0.084741|
|2  |colMins(X,rows,cols)  | 0.105372| 0.105766| 0.1075620| 0.1059950| 0.1081355| 0.147932|
|3  |colMins(X[rows,cols]) | 0.211180| 0.212038| 0.2286539| 0.2123350| 0.2177335| 1.507613|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMins(X,rows,cols)  | 1.729366| 1.718794| 1.717573| 1.713064| 1.716614|  1.745696|
|3  |colMins(X[rows,cols]) | 3.465888| 3.445811| 3.651194| 3.431704| 3.456444| 17.790833|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.107705| 0.1081600| 0.1093929| 0.1084230| 0.1108780| 0.118970|
|2  |rowMins(X,cols,rows)  | 0.137931| 0.1384610| 0.1416472| 0.1387790| 0.1422305| 0.234794|
|3  |rowMins(X[cols,rows]) | 0.270699| 0.2718235| 0.2878325| 0.2723985| 0.2792155| 1.551212|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMins(X,cols,rows)  | 1.280637| 1.280150| 1.294848| 1.279977| 1.282766|  1.973556|
|3  |rowMins(X[cols,rows]) | 2.513337| 2.513161| 2.631181| 2.512368| 2.518223| 13.038682|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x100,benchmark.png)
![](figures/rowMins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|      mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colMins_X_S |  60.931|  61.535|  62.62441|  61.8745|  62.9935|  84.741|
|2  |rowMins_X_S | 107.705| 108.160| 109.39290| 108.4230| 110.8780| 118.970|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMins_X_S | 1.767655| 1.757699| 1.746809| 1.752305| 1.76015| 1.403925|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623381 33.3    1168576 62.5  1168576  62.5
Vcells 1073901  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623366 33.3    1168576 62.5  1168576  62.5
Vcells 1074069  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.002603| 0.0028325| 0.0032766| 0.0029965| 0.0031315| 0.022108|
|2  |colMins(X,rows,cols)  | 0.002966| 0.0032305| 0.0036586| 0.0033645| 0.0034685| 0.012195|
|3  |colMins(X[rows,cols]) | 0.004128| 0.0043670| 0.0048777| 0.0044840| 0.0046540| 0.021741|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X,rows,cols)  | 1.139455| 1.140512| 1.116569| 1.122810| 1.107616| 0.5516103|
|3  |colMins(X[rows,cols]) | 1.585862| 1.541748| 1.488647| 1.496412| 1.486189| 0.9833997|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.003019| 0.0031955| 0.0035515| 0.0033215| 0.0034965| 0.022414|
|2  |rowMins(X,cols,rows)  | 0.003230| 0.0034705| 0.0038020| 0.0035975| 0.0037935| 0.011803|
|3  |rowMins(X[cols,rows]) | 0.004459| 0.0047245| 0.0048878| 0.0048590| 0.0049515| 0.008252|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X,cols,rows)  | 1.069891| 1.086059| 1.070537| 1.083095| 1.084942| 0.5265905|
|3  |rowMins(X[cols,rows]) | 1.476979| 1.478485| 1.376270| 1.462893| 1.416130| 0.3681628|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x10,benchmark.png)
![](figures/rowMins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colMins_X_S | 2.603| 2.8325| 3.27660| 2.9965| 3.1315| 22.108|
|2  |rowMins_X_S | 3.019| 3.1955| 3.55147| 3.3215| 3.4965| 22.414|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.159816| 1.128155| 1.083889| 1.10846| 1.116558| 1.013841|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623406 33.3    1168576 62.5  1168576  62.5
Vcells 1079716  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623400 33.3    1168576 62.5  1168576  62.5
Vcells 1089799  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.021419| 0.021799| 0.0220949| 0.0219370| 0.0221145| 0.031266|
|2  |colMins(X,rows,cols)  | 0.027213| 0.027510| 0.0283722| 0.0277340| 0.0279335| 0.056791|
|3  |colMins(X[rows,cols]) | 0.037807| 0.038333| 0.0395146| 0.0385915| 0.0388515| 0.059296|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.270507| 1.261985| 1.284105| 1.264257| 1.263130| 1.816382|
|3  |colMins(X[rows,cols]) | 1.765115| 1.758475| 1.788404| 1.759197| 1.756834| 1.896501|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.027979| 0.0282905| 0.0288851| 0.0285490| 0.0291100| 0.037477|
|1  |rowMins_X_S           | 0.031058| 0.0314245| 0.0325828| 0.0316435| 0.0324555| 0.050699|
|3  |rowMins(X[cols,rows]) | 0.047414| 0.0479165| 0.0499376| 0.0483815| 0.0494875| 0.082024|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.110047| 1.110779| 1.128014| 1.108393| 1.114926| 1.352803|
|3  |rowMins(X[cols,rows]) | 1.694628| 1.693731| 1.728835| 1.694683| 1.700017| 2.188649|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x100,benchmark.png)
![](figures/rowMins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 21.419| 21.7990| 22.09489| 21.9370| 22.1145| 31.266|
|2  |rowMins_X_S | 31.058| 31.4245| 32.58281| 31.6435| 32.4555| 50.699|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.450021| 1.441557| 1.474676| 1.442472| 1.467612| 1.621538|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623440 33.3    1168576 62.5  1168576  62.5
Vcells 1080993  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623434 33.3    1168576 62.5  1168576  62.5
Vcells 1091076  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.019168| 0.0195785| 0.0205322| 0.0198110| 0.0201765| 0.038721|
|2  |colMins(X,rows,cols)  | 0.024611| 0.0250500| 0.0258360| 0.0252860| 0.0258905| 0.044225|
|3  |colMins(X[rows,cols]) | 0.040989| 0.0414355| 0.0425391| 0.0422005| 0.0428070| 0.075146|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.283963| 1.279465| 1.258316| 1.276362| 1.283201| 1.142145|
|3  |colMins(X[rows,cols]) | 2.138408| 2.116378| 2.071820| 2.130155| 2.121627| 1.940704|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.027792| 0.0281165| 0.0284939| 0.0282215| 0.0283595| 0.047081|
|1  |rowMins_X_S           | 0.029068| 0.0293305| 0.0296450| 0.0294060| 0.0295810| 0.049768|
|3  |rowMins(X[cols,rows]) | 0.046662| 0.0474465| 0.0481421| 0.0480235| 0.0483425| 0.057566|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.045913| 1.043178| 1.040399| 1.041972| 1.043072| 1.057072|
|3  |rowMins(X[cols,rows]) | 1.678972| 1.687497| 1.689556| 1.701664| 1.704632| 1.222701|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x10,benchmark.png)
![](figures/rowMins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins_X_S | 19.168| 19.5785| 20.53225| 19.811| 20.1765| 38.721|
|2  |rowMins_X_S | 29.068| 29.3305| 29.64503| 29.406| 29.5810| 49.768|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.516486| 1.498097| 1.443828| 1.484327| 1.466112| 1.285297|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623466 33.3    1168576 62.5  1168576  62.5
Vcells 1081001  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623469 33.3    1168576 62.5  1168576  62.5
Vcells 1091099  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.028052| 0.0284250| 0.0285930| 0.0285780| 0.0287040| 0.030888|
|2  |colMins(X,rows,cols)  | 0.037175| 0.0376105| 0.0380524| 0.0380210| 0.0382355| 0.042570|
|3  |colMins(X[rows,cols]) | 0.045392| 0.0466765| 0.0475157| 0.0472255| 0.0476505| 0.076836|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.325217| 1.323149| 1.330832| 1.330429| 1.332062| 1.378205|
|3  |colMins(X[rows,cols]) | 1.618138| 1.642093| 1.661798| 1.652512| 1.660065| 2.487568|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.037365| 0.0377605| 0.0385835| 0.0381215| 0.0387990| 0.055513|
|2  |rowMins(X,cols,rows)  | 0.037478| 0.0380305| 0.0387859| 0.0383035| 0.0391375| 0.048917|
|3  |rowMins(X[cols,rows]) | 0.058923| 0.0596030| 0.0617124| 0.0604010| 0.0613855| 0.108162|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X,cols,rows)  | 1.003024| 1.007150| 1.005246| 1.004774| 1.008725| 0.881181|
|3  |rowMins(X[cols,rows]) | 1.576957| 1.578448| 1.599449| 1.584434| 1.582141| 1.948408|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x1000,benchmark.png)
![](figures/rowMins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins_X_S | 28.052| 28.4250| 28.59297| 28.5780| 28.704| 30.888|
|2  |rowMins_X_S | 37.365| 37.7605| 38.58354| 38.1215| 38.799| 55.513|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.331991| 1.328426| 1.349406| 1.333946| 1.351693| 1.797235|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623512 33.3    1168576 62.5  1168576  62.5
Vcells 1126327  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623506 33.3    1168576 62.5  1168576  62.5
Vcells 1226410  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins_X_S           | 0.190317| 0.1911030| 0.1980203| 0.196163| 0.1973285| 0.257630|
|2  |colMins(X,rows,cols)  | 0.246814| 0.2476665| 0.2566495| 0.254216| 0.2561280| 0.417343|
|3  |colMins(X[rows,cols]) | 0.361721| 0.3637250| 0.4157356| 0.373052| 0.3932935| 1.656201|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.296857| 1.295984| 1.296077| 1.295943| 1.297978| 1.619932|
|3  |colMins(X[rows,cols]) | 1.900624| 1.903293| 2.099460| 1.901745| 1.993090| 6.428603|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.251106| 0.251829| 0.2543935| 0.2521005| 0.2530405| 0.276024|
|1  |rowMins_X_S           | 0.281494| 0.282263| 0.2856321| 0.2825890| 0.2850855| 0.349472|
|3  |rowMins(X[cols,rows]) | 0.458001| 0.458893| 0.5084551| 0.4603450| 0.4735310| 1.763565|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.121017| 1.120852| 1.122797| 1.120938| 1.126640| 1.266093|
|3  |rowMins(X[cols,rows]) | 1.823935| 1.822240| 1.998696| 1.826038| 1.871365| 6.389173|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x1000,benchmark.png)
![](figures/rowMins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|  median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colMins_X_S | 190.317| 191.103| 198.0203| 196.163| 197.3285| 257.630|
|2  |rowMins_X_S | 281.494| 282.263| 285.6322| 282.589| 285.0855| 349.472|


|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.47908| 1.47702| 1.442439| 1.440583| 1.444725| 1.356488|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623547 33.4    1168576 62.5  1168576  62.5
Vcells 1126350  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623541 33.4    1168576 62.5  1168576  62.5
Vcells 1226433  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins_X_S           | 0.171278| 0.1763865| 0.1811990| 0.1766335| 0.186966| 0.226119|
|2  |colMins(X,rows,cols)  | 0.215838| 0.2223705| 0.2277264| 0.2228580| 0.235892| 0.285936|
|3  |colMins(X[rows,cols]) | 0.347190| 0.3576955| 0.4117113| 0.3619405| 0.384211| 1.775413|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.260162| 1.260700| 1.256775| 1.261697| 1.261684| 1.264538|
|3  |colMins(X[rows,cols]) | 2.027055| 2.027907| 2.272150| 2.049104| 2.054978| 7.851675|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.232839| 0.2335140| 0.2467494| 0.2398895| 0.254465| 0.546266|
|1  |rowMins_X_S           | 0.269690| 0.2703670| 0.2827151| 0.2779305| 0.294552| 0.339328|
|3  |rowMins(X[cols,rows]) | 0.441672| 0.4441135| 0.4999320| 0.4564970| 0.481277| 1.716653|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins_X_S           | 1.158268| 1.157819| 1.145758| 1.158577| 1.157534| 0.6211772|
|3  |rowMins(X[cols,rows]) | 1.896899| 1.901871| 2.026072| 1.902947| 1.891329| 3.1425221|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x100,benchmark.png)
![](figures/rowMins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMins_X_S | 171.278| 176.3865| 181.1990| 176.6335| 186.966| 226.119|
|2  |rowMins_X_S | 269.690| 270.3670| 282.7151| 277.9305| 294.552| 339.328|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.574575| 1.53281| 1.560246| 1.573487| 1.575431| 1.500661|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x100,benchmark.png)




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
Total processing time was 8.27 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:15:37 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



