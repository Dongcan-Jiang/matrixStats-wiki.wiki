





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks on subsetted computation

This report benchmark the performance of colRanges() and rowRanges() on subsetted computation.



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
Ncells  778270 41.6    1442291 77.1  1442291  77.1
Vcells 1109870  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777142 41.6    1442291 77.1  1442291  77.1
Vcells 1107064  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.002545| 0.0027985| 0.0032376| 0.0029500| 0.0031575| 0.026747|
|2  |colRanges(X,rows,cols)  | 0.003010| 0.0032360| 0.0034516| 0.0033585| 0.0035255| 0.008604|
|3  |colRanges(X[rows,cols]) | 0.004098| 0.0043175| 0.0044974| 0.0044545| 0.0045855| 0.007524|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X,rows,cols)  | 1.182711| 1.156334| 1.066089| 1.138475| 1.116548| 0.3216809|
|3  |colRanges(X[rows,cols]) | 1.610216| 1.542791| 1.389126| 1.510000| 1.452257| 0.2813026|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges_X_S           | 0.002872| 0.0031020| 0.0034454| 0.0032325| 0.003387| 0.022795|
|2  |rowRanges(X,cols,rows)  | 0.003198| 0.0034235| 0.0036259| 0.0035885| 0.003731| 0.005830|
|3  |rowRanges(X[cols,rows]) | 0.004297| 0.0044815| 0.0048408| 0.0046540| 0.004812| 0.017367|


|   |expr                    |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.11351| 1.103643| 1.052371| 1.110132| 1.101565| 0.2557578|
|3  |rowRanges(X[cols,rows]) | 1.49617| 1.444713| 1.405000| 1.439752| 1.420726| 0.7618776|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x10,benchmark.png)
![](figures/rowRanges_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colRanges_X_S | 2.545| 2.7985| 3.23759| 2.9500| 3.1575| 26.747|
|2  |rowRanges_X_S | 2.872| 3.1020| 3.44543| 3.2325| 3.3870| 22.795|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.128487| 1.108451| 1.064196| 1.095763| 1.072684| 0.8522451|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777209 41.6    1442291 77.1  1442291  77.1
Vcells 1110698  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777203 41.6    1442291 77.1  1442291  77.1
Vcells 1115781  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanges_X_S           | 0.011638| 0.0119990| 0.0122751| 0.012126| 0.0122855| 0.016980|
|2  |colRanges(X,rows,cols)  | 0.016954| 0.0174355| 0.0180557| 0.017699| 0.0179325| 0.046326|
|3  |colRanges(X[rows,cols]) | 0.027411| 0.0278610| 0.0282201| 0.028057| 0.0283565| 0.032425|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.456779| 1.453079| 1.470921| 1.459591| 1.459648| 2.728269|
|3  |colRanges(X[rows,cols]) | 2.355302| 2.321944| 2.298975| 2.313789| 2.308127| 1.909599|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges_X_S           | 0.017766| 0.0181315| 0.0184286| 0.0183985| 0.018603| 0.020438|
|2  |rowRanges(X,cols,rows)  | 0.019827| 0.0203545| 0.0207297| 0.0205905| 0.020849| 0.028283|
|3  |rowRanges(X[cols,rows]) | 0.034006| 0.0346745| 0.0356049| 0.0350255| 0.035379| 0.066417|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.116008| 1.122604| 1.124863| 1.119140| 1.120733| 1.383844|
|3  |rowRanges(X[cols,rows]) | 1.914106| 1.912390| 1.932039| 1.903715| 1.901790| 3.249682|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x100,benchmark.png)
![](figures/rowRanges_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 11.638| 11.9990| 12.27509| 12.1260| 12.2855| 16.980|
|2  |rowRanges_X_S | 17.766| 18.1315| 18.42865| 18.3985| 18.6030| 20.438|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.526551| 1.511084| 1.501305| 1.517277| 1.514224| 1.203651|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777243 41.6    1442291 77.1  1442291  77.1
Vcells 1111474  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777237 41.6    1442291 77.1  1442291  77.1
Vcells 1116557  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.009612| 0.009953| 0.0101783| 0.0101265| 0.0103095| 0.013929|
|2  |colRanges(X,rows,cols)  | 0.015237| 0.015490| 0.0157165| 0.0157060| 0.0158845| 0.019005|
|3  |colRanges(X[rows,cols]) | 0.030069| 0.030458| 0.0309378| 0.0306800| 0.0308475| 0.056274|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colRanges(X,rows,cols)  | 1.585206| 1.556315| 1.544114| 1.550980| 1.540763| 1.36442|
|3  |colRanges(X[rows,cols]) | 3.128277| 3.060183| 3.039577| 3.029675| 2.992143| 4.04006|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.017815| 0.0181095| 0.0184540| 0.0182440| 0.0184265| 0.037934|
|2  |rowRanges(X,cols,rows)  | 0.018986| 0.0192660| 0.0197033| 0.0194795| 0.0196900| 0.035416|
|3  |rowRanges(X[cols,rows]) | 0.033449| 0.0339920| 0.0343899| 0.0342420| 0.0346085| 0.039144|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.065731| 1.063862| 1.067695| 1.067721| 1.068570| 0.9336216|
|3  |rowRanges(X[cols,rows]) | 1.877575| 1.877026| 1.863542| 1.876891| 1.878192| 1.0318975|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x10,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S |  9.612|  9.9530| 10.17833| 10.1265| 10.3095| 13.929|
|2  |rowRanges_X_S | 17.815| 18.1095| 18.45404| 18.2440| 18.4265| 37.934|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.853412| 1.819502| 1.813071| 1.80161| 1.787332| 2.723383|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777278 41.6    1442291 77.1  1442291  77.1
Vcells 1112188  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777272 41.6    1442291 77.1  1442291  77.1
Vcells 1117271  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.015132| 0.0162560| 0.0170499| 0.0169955| 0.0175620| 0.026867|
|3  |colRanges(X[rows,cols]) | 0.030670| 0.0320965| 0.0331913| 0.0327200| 0.0331555| 0.073250|
|2  |colRanges(X,rows,cols)  | 0.031851| 0.0328615| 0.0334268| 0.0331745| 0.0335635| 0.044359|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colRanges(X[rows,cols]) | 2.026831| 1.97444| 1.946722| 1.925215| 1.887911| 2.726393|
|2  |colRanges(X,rows,cols)  | 2.104877| 2.02150| 1.960533| 1.951958| 1.911143| 1.651059|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.028605| 0.0290050| 0.0293055| 0.029240| 0.0294660| 0.034484|
|2  |rowRanges(X,cols,rows)  | 0.029936| 0.0308435| 0.0317438| 0.031399| 0.0321340| 0.040817|
|3  |rowRanges(X[cols,rows]) | 0.048470| 0.0493770| 0.0503684| 0.049769| 0.0501905| 0.079655|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.046530| 1.063386| 1.083203| 1.073837| 1.090545| 1.183650|
|3  |rowRanges(X[cols,rows]) | 1.694459| 1.702362| 1.718734| 1.702086| 1.703336| 2.309912|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|------:|------:|
|1  |colRanges_X_S | 15.132| 16.256| 17.04986| 16.9955| 17.562| 26.867|
|2  |rowRanges_X_S | 28.605| 29.005| 29.30553| 29.2400| 29.466| 34.484|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.890365| 1.784264| 1.718813| 1.720455| 1.677827| 1.283508|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777315 41.6    1442291 77.1  1442291  77.1
Vcells 1134742  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777309 41.6    1442291 77.1  1442291  77.1
Vcells 1184825  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.107541| 0.1087025| 0.1096521| 0.1093885| 0.1099545| 0.117152|
|2  |colRanges(X,rows,cols)  | 0.166292| 0.1677540| 0.1694421| 0.1683125| 0.1687760| 0.271355|
|3  |colRanges(X[rows,cols]) | 0.277090| 0.2787475| 0.3004445| 0.2796245| 0.2884860| 1.782041|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanges(X,rows,cols)  | 1.546313| 1.543240| 1.545270| 1.538667| 1.534962|  2.316264|
|3  |colRanges(X[rows,cols]) | 2.576599| 2.564315| 2.739979| 2.556251| 2.623685| 15.211358|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.144625| 0.1456680| 0.1463443| 0.146078| 0.1464835| 0.167755|
|2  |rowRanges(X,cols,rows)  | 0.180884| 0.1817825| 0.1823161| 0.182069| 0.1824000| 0.186568|
|3  |rowRanges(X[cols,rows]) | 0.300047| 0.3027755| 0.3207986| 0.303358| 0.3040570| 1.813039|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowRanges(X,cols,rows)  | 1.250711| 1.247923| 1.245803| 1.246382| 1.245191|  1.112146|
|3  |rowRanges(X[cols,rows]) | 2.074655| 2.078531| 2.192082| 2.076685| 2.075708| 10.807660|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 107.541| 108.7025| 109.6521| 109.3885| 109.9545| 117.152|
|2  |rowRanges_X_S | 144.625| 145.6680| 146.3443| 146.0780| 146.4835| 167.755|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.344836| 1.340061| 1.334623| 1.335406| 1.332219| 1.431943|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777350 41.6    1442291 77.1  1442291  77.1
Vcells 1135398  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777344 41.6    1442291 77.1  1442291  77.1
Vcells 1185481  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.077590| 0.0784590| 0.0809304| 0.0790045| 0.0833765| 0.106515|
|2  |colRanges(X,rows,cols)  | 0.124042| 0.1247605| 0.1287618| 0.1253385| 0.1324885| 0.176325|
|3  |colRanges(X[rows,cols]) | 0.238424| 0.2417985| 0.2648669| 0.2475915| 0.2569300| 1.776248|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanges(X,rows,cols)  | 1.598685| 1.590136| 1.591019| 1.586473| 1.589039|  1.655401|
|3  |colRanges(X[rows,cols]) | 3.072870| 3.081845| 3.272776| 3.133891| 3.081564| 16.676036|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.115991| 0.1165720| 0.1179188| 0.1169865| 0.1176515| 0.139127|
|2  |rowRanges(X,cols,rows)  | 0.154028| 0.1548670| 0.1577346| 0.1551940| 0.1559195| 0.275608|
|3  |rowRanges(X[cols,rows]) | 0.285646| 0.2868285| 0.3049459| 0.2877135| 0.2896680| 1.798415|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowRanges(X,cols,rows)  | 1.327931| 1.328509| 1.337654| 1.326598| 1.325266|  1.980981|
|3  |rowRanges(X[cols,rows]) | 2.462657| 2.460526| 2.586066| 2.459373| 2.462085| 12.926427|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x100,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|      mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colRanges_X_S |  77.590|  78.459|  80.93036|  79.0045|  83.3765| 106.515|
|2  |rowRanges_X_S | 115.991| 116.572| 117.91882| 116.9865| 117.6515| 139.127|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.494922| 1.48577| 1.457041| 1.480757| 1.411087| 1.306173|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x100,benchmark.png)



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
Ncells  777400 41.6    1442291 77.1  1442291  77.1
Vcells 1226393  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777385 41.6    1442291 77.1  1442291  77.1
Vcells 1226561  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.002745| 0.0029855| 0.0033676| 0.0031165| 0.0032885| 0.022665|
|2  |colRanges(X,rows,cols)  | 0.003235| 0.0033880| 0.0035975| 0.0035340| 0.0037170| 0.006484|
|3  |colRanges(X[rows,cols]) | 0.004246| 0.0045385| 0.0047234| 0.0046605| 0.0048595| 0.008969|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X,rows,cols)  | 1.178506| 1.134818| 1.068278| 1.133964| 1.130303| 0.2860799|
|3  |colRanges(X[rows,cols]) | 1.546812| 1.520181| 1.402615| 1.495428| 1.477725| 0.3957203|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.003160| 0.0034190| 0.0037688| 0.0035365| 0.0036700| 0.025228|
|2  |rowRanges(X,cols,rows)  | 0.003616| 0.0038495| 0.0040547| 0.0040095| 0.0041775| 0.007219|
|3  |rowRanges(X[cols,rows]) | 0.004805| 0.0050880| 0.0052946| 0.0052425| 0.0053815| 0.010597|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.144304| 1.125914| 1.075851| 1.133748| 1.138283| 0.2861503|
|3  |rowRanges(X[cols,rows]) | 1.520570| 1.488154| 1.404830| 1.482398| 1.466349| 0.4200492|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x10,benchmark.png)
![](figures/rowRanges_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colRanges_X_S | 2.745| 2.9855| 3.36756| 3.1165| 3.2885| 22.665|
|2  |rowRanges_X_S | 3.160| 3.4190| 3.76884| 3.5365| 3.6700| 25.228|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowRanges_X_S | 1.151184| 1.145202| 1.119161| 1.134767| 1.11601| 1.113082|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777425 41.6    1442291 77.1  1442291  77.1
Vcells 1232227  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777419 41.6    1442291 77.1  1442291  77.1
Vcells 1242310  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.026503| 0.026945| 0.0271665| 0.0270490| 0.027259| 0.030643|
|2  |colRanges(X,rows,cols)  | 0.031919| 0.032209| 0.0328158| 0.0324240| 0.032624| 0.064558|
|3  |colRanges(X[rows,cols]) | 0.042882| 0.043433| 0.0440660| 0.0436355| 0.044094| 0.053545|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.204354| 1.195361| 1.207951| 1.198713| 1.196816| 2.106778|
|3  |colRanges(X[rows,cols]) | 1.618005| 1.611913| 1.622074| 1.613202| 1.617594| 1.747381|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.032906| 0.0332315| 0.0334568| 0.033349| 0.0335875| 0.037354|
|2  |rowRanges(X,cols,rows)  | 0.033352| 0.0339290| 0.0342470| 0.034133| 0.0343065| 0.043881|
|3  |rowRanges(X[cols,rows]) | 0.049198| 0.0498600| 0.0510562| 0.050192| 0.0508605| 0.098449|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.013554| 1.020989| 1.023618| 1.023509| 1.021407| 1.174734|
|3  |rowRanges(X[cols,rows]) | 1.495107| 1.500384| 1.526033| 1.505053| 1.514269| 2.635568|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x100,benchmark.png)
![](figures/rowRanges_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colRanges_X_S | 26.503| 26.9450| 27.16648| 27.049| 27.2590| 30.643|
|2  |rowRanges_X_S | 32.906| 33.2315| 33.45683| 33.349| 33.5875| 37.354|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.241595| 1.233309| 1.231548| 1.232911| 1.232162| 1.219006|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777459 41.6    1442291 77.1  1442291  77.1
Vcells 1233526  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777453 41.6    1442291 77.1  1442291  77.1
Vcells 1243609  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanges_X_S           | 0.023596| 0.0240170| 0.0242933| 0.024170| 0.0243455| 0.028884|
|2  |colRanges(X,rows,cols)  | 0.028084| 0.0284470| 0.0286530| 0.028567| 0.0287230| 0.034630|
|3  |colRanges(X[rows,cols]) | 0.045316| 0.0458715| 0.0467662| 0.046043| 0.0464700| 0.092442|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.190202| 1.184453| 1.179462| 1.181920| 1.179807| 1.198934|
|3  |colRanges(X[rows,cols]) | 1.920495| 1.909960| 1.925070| 1.904965| 1.908772| 3.200457|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.030447| 0.0307050| 0.0314239| 0.0308845| 0.0310120| 0.052202|
|2  |rowRanges(X,cols,rows)  | 0.031163| 0.0314765| 0.0320308| 0.0316565| 0.0318230| 0.056960|
|3  |rowRanges(X[cols,rows]) | 0.048360| 0.0493615| 0.0501426| 0.0497895| 0.0502015| 0.066525|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.023516| 1.025126| 1.019314| 1.024996| 1.026151| 1.091146|
|3  |rowRanges(X[cols,rows]) | 1.588334| 1.607605| 1.595685| 1.612119| 1.618777| 1.274377|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x10,benchmark.png)
![](figures/rowRanges_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 23.596| 24.017| 24.29327| 24.1700| 24.3455| 28.884|
|2  |rowRanges_X_S | 30.447| 30.705| 31.42386| 30.8845| 31.0120| 52.202|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.290346| 1.278469| 1.293521| 1.277803| 1.273829| 1.807298|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777494 41.6    1442291 77.1  1442291  77.1
Vcells 1233549  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777488 41.6    1442291 77.1  1442291  77.1
Vcells 1243632  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.037642| 0.0382145| 0.0385078| 0.0383915| 0.038782| 0.043409|
|2  |colRanges(X,rows,cols)  | 0.047413| 0.0489010| 0.0496328| 0.0495795| 0.050089| 0.057197|
|3  |colRanges(X[rows,cols]) | 0.056088| 0.0569425| 0.0579424| 0.0573370| 0.057612| 0.100696|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.259577| 1.279645| 1.288902| 1.291419| 1.291553| 1.317630|
|3  |colRanges(X[rows,cols]) | 1.490038| 1.490076| 1.504691| 1.493482| 1.485534| 2.319703|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.042702| 0.0441600| 0.0445474| 0.0444710| 0.0447815| 0.050652|
|2  |rowRanges(X,cols,rows)  | 0.049067| 0.0507160| 0.0510133| 0.0510040| 0.0512755| 0.057632|
|3  |rowRanges(X[cols,rows]) | 0.064085| 0.0665475| 0.0676455| 0.0670385| 0.0676425| 0.107746|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.149056| 1.148460| 1.145146| 1.146905| 1.145015| 1.137803|
|3  |rowRanges(X[cols,rows]) | 1.500749| 1.506963| 1.518505| 1.507465| 1.510501| 2.127182|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x1000,benchmark.png)
![](figures/rowRanges_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 37.642| 38.2145| 38.50781| 38.3915| 38.7820| 43.409|
|2  |rowRanges_X_S | 42.702| 44.1600| 44.54742| 44.4710| 44.7815| 50.652|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.134424| 1.155582| 1.156841| 1.158355| 1.154698| 1.166855|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777531 41.6    1442291 77.1  1442291  77.1
Vcells 1278889  9.8    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777525 41.6    1442291 77.1  1442291  77.1
Vcells 1378972 10.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.245948| 0.2466525| 0.2475074| 0.2471390| 0.2476295| 0.254892|
|2  |colRanges(X,rows,cols)  | 0.299009| 0.3005195| 0.3046163| 0.3011015| 0.3017890| 0.515373|
|3  |colRanges(X[rows,cols]) | 0.427714| 0.4308080| 0.4787443| 0.4316160| 0.4326470| 1.913003|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.215741| 1.218392| 1.230736| 1.218349| 1.218712| 2.021927|
|3  |colRanges(X[rows,cols]) | 1.739042| 1.746619| 1.934263| 1.746450| 1.747154| 7.505151|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.300612| 0.319228| 0.3241625| 0.3279345| 0.3283250| 0.400436|
|2  |rowRanges(X,cols,rows)  | 0.302914| 0.329982| 0.3273675| 0.3305945| 0.3310525| 0.351287|
|3  |rowRanges(X[cols,rows]) | 0.477874| 0.507645| 0.5625622| 0.5218965| 0.5226390| 2.064302|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.007658| 1.033688| 1.009887| 1.008111| 1.008307| 0.8772613|
|3  |rowRanges(X[cols,rows]) | 1.589670| 1.590227| 1.735433| 1.591466| 1.591834| 5.1551359|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x1000,benchmark.png)
![](figures/rowRanges_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 245.948| 246.6525| 247.5074| 247.1390| 247.6295| 254.892|
|2  |rowRanges_X_S | 300.612| 319.2280| 324.1625| 327.9345| 328.3250| 400.436|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.222258| 1.294242| 1.309708| 1.326923| 1.325872| 1.571003|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777566 41.6    1442291 77.1  1442291  77.1
Vcells 1278912  9.8    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777560 41.6    1442291 77.1  1442291  77.1
Vcells 1378995 10.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.214380| 0.2149725| 0.2162823| 0.2151875| 0.2155505| 0.245646|
|2  |colRanges(X,rows,cols)  | 0.248619| 0.2491895| 0.2509868| 0.2494200| 0.2498390| 0.341809|
|3  |colRanges(X[rows,cols]) | 0.398902| 0.4008980| 0.4486810| 0.4017730| 0.4023810| 1.911659|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colRanges(X,rows,cols)  | 1.159712| 1.159169| 1.160459| 1.159082| 1.159074| 1.39147|
|3  |colRanges(X[rows,cols]) | 1.860724| 1.864880| 2.074516| 1.867083| 1.866760| 7.78217|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(X,cols,rows)  | 0.265206| 0.2657900| 0.2690314| 0.2660580| 0.2665105| 0.451675|
|1  |rowRanges_X_S           | 0.273576| 0.2741825| 0.2758434| 0.2744335| 0.2747890| 0.372106|
|3  |rowRanges(X[cols,rows]) | 0.456991| 0.4598800| 0.5073516| 0.4606735| 0.4616430| 1.952768|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanges(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanges_X_S           | 1.031560| 1.031576| 1.025320| 1.031480| 1.031063| 0.8238357|
|3  |rowRanges(X[cols,rows]) | 1.723155| 1.730238| 1.885846| 1.731478| 1.732176| 4.3233918|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x100,benchmark.png)
![](figures/rowRanges_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 214.380| 214.9725| 216.2823| 215.1875| 215.5505| 245.646|
|2  |rowRanges_X_S | 273.576| 274.1825| 275.8434| 274.4335| 274.7890| 372.106|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.276126| 1.275431| 1.275386| 1.275323| 1.274824| 1.514806|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 9.21 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanges_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:51:37 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



