





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMedians() and rowWeightedMedians() benchmarks on subsetted computation

This report benchmark the performance of colWeightedMedians() and rowWeightedMedians on subsetted computation.


## Data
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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737767 92.9    2637877 140.9  2637877 140.9
Vcells 1842903 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736909 92.8    2637877 140.9  2637877 140.9
Vcells 1840690 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 0.085669| 0.0869400| 0.0877334| 0.0875365| 0.0881425| 0.098442|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.087097| 0.0887100| 0.0895418| 0.0893790| 0.0901745| 0.093478|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.087369| 0.0886935| 0.0907022| 0.0894270| 0.0900695| 0.178765|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.016669| 1.020359| 1.020613| 1.021048| 1.023054| 0.9495744|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.019844| 1.020169| 1.033839| 1.021597| 1.021862| 1.8159424|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.085016| 0.0866820| 0.0874134| 0.0872030| 0.0879125| 0.096767|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.087151| 0.0884245| 0.0892929| 0.0889710| 0.0899110| 0.097778|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.087122| 0.0887515| 0.0901743| 0.0892385| 0.0896665| 0.165456|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.025113| 1.020102| 1.021501| 1.020274| 1.022733| 1.010448|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.024772| 1.023875| 1.031584| 1.023342| 1.019952| 1.709839|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x10 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,10x10,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |    min|     lq|     mean|  median|      uq|    max|
|:--|:------------------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowWeightedMedians_X_w_S | 85.016| 86.682| 87.41343| 87.2030| 87.9125| 96.767|
|1  |colWeightedMedians_X_w_S | 85.669| 86.940| 87.73338| 87.5365| 88.1425| 98.442|


|   |expr                     |      min|       lq|    mean|   median|       uq|     max|
|:--|:------------------------|--------:|--------:|-------:|--------:|--------:|-------:|
|2  |rowWeightedMedians_X_w_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|1  |colWeightedMedians_X_w_S | 1.007681| 1.002976| 1.00366| 1.003824| 1.002616| 1.01731|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736975 92.8    2637877 140.9  2637877 140.9
Vcells 1846845 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736969 92.8    2637877 140.9  2637877 140.9
Vcells 1856928 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 0.879707| 0.8905565| 0.9725909| 0.8962340| 0.9104565| 4.048748|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.898637| 0.9103780| 0.9268248| 0.9159255| 0.9250010| 1.081219|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.899701| 0.9112795| 0.9680574| 0.9186625| 0.9386840| 3.893083|


|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.021518| 1.022257| 0.9529442| 1.021971| 1.015975| 0.2670502|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.022728| 1.023270| 0.9953388| 1.025025| 1.031004| 0.9615523|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.879948| 0.8888305| 0.9153504| 0.8945670| 0.9094865| 1.152015|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.898854| 0.9083625| 0.9596442| 0.9168165| 0.9333695| 3.894379|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.898250| 0.9088420| 0.9951961| 0.9175650| 0.9381945| 4.448737|


|   |expr                                     |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.021485| 1.021975| 1.04839| 1.024872| 1.026260| 3.380493|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.020799| 1.022514| 1.08723| 1.025708| 1.031565| 3.861701|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x100 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,100x100,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowWeightedMedians_X_w_S | 879.948| 888.8305| 915.3504| 894.567| 909.4865| 1152.015|
|1  |colWeightedMedians_X_w_S | 879.707| 890.5565| 972.5909| 896.234| 910.4565| 4048.748|


|   |expr                     |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowWeightedMedians_X_w_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians_X_w_S | 0.9997261| 1.001942| 1.062534| 1.001864| 1.001067| 3.514492|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737007 92.8    2637877 140.9  2637877 140.9
Vcells 1849489 14.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737001 92.8    2637877 140.9  2637877 140.9
Vcells 1859572 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 0.405299| 0.408982| 0.4132115| 0.4114210| 0.4159430| 0.438913|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.431834| 0.434695| 0.4994797| 0.4380815| 0.4435855| 2.432294|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.439080| 0.443137| 0.4488229| 0.4460165| 0.4510760| 0.544248|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.065470| 1.062871| 1.208775| 1.064801| 1.066457| 5.541631|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.083348| 1.083512| 1.086182| 1.084088| 1.084466| 1.239991|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.405600| 0.411193| 0.4352395| 0.4136230| 0.419230| 2.402366|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.429134| 0.434977| 0.4593747| 0.4374235| 0.441899| 2.410095|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.437967| 0.443648| 0.4677737| 0.4471245| 0.451733| 2.446013|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.058023| 1.057842| 1.055453| 1.057541| 1.054073| 1.003217|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.079800| 1.078929| 1.074750| 1.080995| 1.077530| 1.018168|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x10 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,1000x10,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |     min|      lq|     mean|  median|      uq|      max|
|:--|:------------------------|-------:|-------:|--------:|-------:|-------:|--------:|
|1  |colWeightedMedians_X_w_S | 405.299| 408.982| 413.2115| 411.421| 415.943|  438.913|
|2  |rowWeightedMedians_X_w_S | 405.600| 411.193| 435.2395| 413.623| 419.230| 2402.366|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians_X_w_S | 1.000743| 1.005406| 1.053309| 1.005352| 1.007902| 5.473445|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737047 92.8    2637877 140.9  2637877 140.9
Vcells 1848669 14.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737041 92.8    2637877 140.9  2637877 140.9
Vcells 1858752 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 5.922399| 6.039635| 6.383145| 6.097812| 6.359837| 10.141624|
|2  |colWeightedMedians(X,w,rows,cols)        | 5.932725| 6.024465| 6.261019| 6.135161| 6.296031|  8.095933|
|1  |colWeightedMedians_X_w_S                 | 5.919241| 6.014746| 6.285727| 6.136730| 6.368845|  8.112386|


|   |expr                                     |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------------------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.0017436| 0.9974883| 0.9808674| 1.006125| 0.9899675| 0.7982876|
|1  |colWeightedMedians_X_w_S                 | 0.9994668| 0.9958791| 0.9847382| 1.006382| 1.0014165| 0.7999100|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 5.918397| 6.015693| 6.342049| 6.117845| 6.426771| 8.623069|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 5.934918| 6.030912| 6.275805| 6.151861| 6.271479| 8.852141|
|2  |rowWeightedMedians(X,w,cols,rows)        | 5.938171| 6.044843| 6.325450| 6.179031| 6.364359| 8.062029|


|   |expr                                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.002792| 1.002530| 0.9895548| 1.005560| 0.9758367| 1.0265650|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.003341| 1.004846| 0.9973828| 1.010001| 0.9902888| 0.9349373|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x1000 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,10x1000,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowWeightedMedians_X_w_S | 5.918397| 6.015693| 6.342049| 6.117845| 6.426771| 8.623069|
|1  |colWeightedMedians_X_w_S | 5.919241| 6.014746| 6.285727| 6.136730| 6.368845| 8.112386|


|   |expr                     |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowWeightedMedians_X_w_S | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colWeightedMedians_X_w_S | 1.000143| 0.9998427| 0.9911193| 1.003087| 0.9909868| 0.9407771|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737083 92.8    2637877 140.9  2637877 140.9
Vcells 1893513 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737077 92.8    2637877 140.9  2637877 140.9
Vcells 1993596 15.3    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 8.560204| 8.634655|  9.082712| 8.757901| 9.106373|  12.33869|
|2  |colWeightedMedians(X,w,rows,cols)        | 8.782336| 8.893382|  9.433505| 9.027619| 9.488183|  12.54706|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 8.803128| 8.931570| 10.810168| 9.091693| 9.656282| 129.99794|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.025949| 1.029964| 1.038622| 1.030797| 1.041928|  1.016887|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.028378| 1.034386| 1.190192| 1.038113| 1.060387| 10.535793|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 8.635900| 8.725786|  9.251286| 8.792948| 9.376755|  12.51916|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 8.821970| 8.889888|  9.439070| 8.958312| 9.465563|  12.47838|
|2  |rowWeightedMedians(X,w,cols,rows)        | 8.801743| 8.879577| 10.689079| 8.975799| 9.530679| 133.86770|


|   |expr                                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.021546| 1.018807| 1.020298| 1.018806| 1.009471|  0.9967425|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.019204| 1.017625| 1.155416| 1.020795| 1.016416| 10.6930226|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x1000 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,100x1000,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 8.560204| 8.634655| 9.082712| 8.757901| 9.106373| 12.33869|
|2  |rowWeightedMedians_X_w_S | 8.635900| 8.725786| 9.251286| 8.792948| 9.376755| 12.51916|


|   |expr                     |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians_X_w_S | 1.008843| 1.010554| 1.01856| 1.004002| 1.029691| 1.014626|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737120 92.8    2637877 140.9  2637877 140.9
Vcells 1895711 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737114 92.8    2637877 140.9  2637877 140.9
Vcells 1995794 15.3    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 3.671568| 3.713478| 4.029472| 3.754986| 4.033784| 6.070887|
|2  |colWeightedMedians(X,w,rows,cols)        | 3.872531| 3.920397| 4.269643| 3.982919| 4.272031| 6.215160|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 3.867319| 3.914426| 4.301430| 3.986208| 4.156312| 6.305255|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.054735| 1.055721| 1.059603| 1.060701| 1.059063| 1.023765|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.053315| 1.054113| 1.067492| 1.061577| 1.030375| 1.038605|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowWeightedMedians_X_w_S                 | 3.681707| 3.750491| 4.066044| 3.796171| 4.034730|   6.123746|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 3.867181| 3.921326| 5.490976| 3.964186| 4.248443| 124.160164|
|2  |rowWeightedMedians(X,w,cols,rows)        | 3.882599| 3.935328| 4.306469| 3.992589| 4.265461|   6.362407|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.050377| 1.045550| 1.350447| 1.044259| 1.052968| 20.275198|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.054565| 1.049283| 1.059130| 1.051741| 1.057186|  1.038973|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x100 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,1000x100,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 3.671568| 3.713478| 4.029472| 3.754986| 4.033784| 6.070887|
|2  |rowWeightedMedians_X_w_S | 3.681707| 3.750491| 4.066044| 3.796171| 4.034730| 6.123746|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians_X_w_S | 1.002762| 1.009967| 1.009076| 1.010968| 1.000234| 1.008707|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 19.07 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowWeightedMedians_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:55:45 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



