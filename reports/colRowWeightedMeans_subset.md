





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMeans() and rowWeightedMeans() benchmarks on subsetted computation

This report benchmark the performance of colWeightedMeans() and rowWeightedMeans() on subsetted computation.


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
Ncells 1736868 92.8    2637877 140.9  2637877 140.9
Vcells 1842589 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735509 92.7    2637877 140.9  2637877 140.9
Vcells 1838835 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.012273| 0.0129325| 0.0132387| 0.0131445| 0.0134475| 0.018490|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.014558| 0.0150855| 0.0153269| 0.0153145| 0.0155210| 0.017424|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.015860| 0.0165485| 0.0171408| 0.0167865| 0.0170085| 0.051008|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.186181| 1.166480| 1.157733| 1.165088| 1.154192| 0.9423472|
|2  |colWeightedMeans(X,w,rows,cols)        | 1.292268| 1.279606| 1.294750| 1.277074| 1.264808| 2.7586804|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.029358| 0.0306235| 0.0318127| 0.0311250| 0.0315805| 0.066731|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.032013| 0.0329795| 0.0337856| 0.0335175| 0.0340090| 0.043617|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.033567| 0.0345545| 0.0359690| 0.0350065| 0.0355835| 0.106167|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.090435| 1.076934| 1.062016| 1.076868| 1.076899| 0.6536243|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.143368| 1.128365| 1.130649| 1.124707| 1.126755| 1.5909697|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x10 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,10x10,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colWeightedMeans_X_w_S | 12.273| 12.9325| 13.23871| 13.1445| 13.4475| 18.490|
|2  |rowWeightedMeans_X_w_S | 29.358| 30.6235| 31.81267| 31.1250| 31.5805| 66.731|


|   |expr                   |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 2.39208| 2.367949| 2.403004| 2.36791| 2.348429| 3.609032|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,10x10,benchmark.png)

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
Ncells 1735575 92.7    2637877 140.9  2637877 140.9
Vcells 1844990 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735569 92.7    2637877 140.9  2637877 140.9
Vcells 1855073 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.030089| 0.0313105| 0.0335898| 0.0319285| 0.0347165| 0.065662|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.049444| 0.0505610| 0.0738955| 0.0520220| 0.0574075| 2.052360|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.067454| 0.0686655| 0.0741396| 0.0717100| 0.0788980| 0.110480|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.643258| 1.614826| 2.199939| 1.629328| 1.653609| 31.256435|
|2  |colWeightedMeans(X,w,rows,cols)        | 2.241816| 2.193050| 2.207206| 2.245956| 2.272637|  1.682556|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.091303| 0.0923795| 0.1172911| 0.093203| 0.0956155| 2.246958|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.110041| 0.1109960| 0.1143631| 0.111846| 0.1148195| 0.184648|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.127858| 0.1288730| 0.1325473| 0.129926| 0.1331215| 0.167048|


|   |expr                                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.205229| 1.201522| 0.9750365| 1.200026| 1.200846| 0.0821769|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.400370| 1.395039| 1.1300718| 1.394011| 1.392259| 0.0743441|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x100 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,100x100,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|      mean|  median|      uq|      max|
|:--|:----------------------|------:|-------:|---------:|-------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S | 30.089| 31.3105|  33.58982| 31.9285| 34.7165|   65.662|
|2  |rowWeightedMeans_X_w_S | 91.303| 92.3795| 117.29107| 93.2030| 95.6155| 2246.958|


|   |expr                   |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |rowWeightedMeans_X_w_S | 3.034431| 2.950432| 3.491864| 2.919116| 2.75418| 34.22007|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,100x100,benchmark.png)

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
Ncells 1735607 92.7    2637877 140.9  2637877 140.9
Vcells 1847595 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735601 92.7    2637877 140.9  2637877 140.9
Vcells 1857678 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.068016| 0.0691710| 0.0715447| 0.0704250| 0.0712225| 0.117677|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.093572| 0.0945650| 0.0971456| 0.0969750| 0.0978495| 0.115399|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.126443| 0.1283535| 0.1712040| 0.1315665| 0.1326125| 2.074559|


|   |expr                                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.375735| 1.367119| 1.357830| 1.376997| 1.373857|  0.9806419|
|2  |colWeightedMeans(X,w,rows,cols)        | 1.859018| 1.855597| 2.392964| 1.868179| 1.861947| 17.6292649|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.128517| 0.1295090| 0.1321292| 0.1309810| 0.1335050| 0.154127|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.152215| 0.1536255| 0.1577657| 0.1546205| 0.1572730| 0.241354|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.181153| 0.1831685| 0.2269365| 0.1852240| 0.1882795| 2.215318|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.184396| 1.186215| 1.194025| 1.180480| 1.178031|  1.565942|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.409565| 1.414330| 1.717534| 1.414129| 1.410281| 14.373328|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x10 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,1000x10,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|      lq|      mean|  median|       uq|     max|
|:--|:----------------------|-------:|-------:|---------:|-------:|--------:|-------:|
|1  |colWeightedMeans_X_w_S |  68.016|  69.171|  71.54474|  70.425|  71.2225| 117.677|
|2  |rowWeightedMeans_X_w_S | 128.517| 129.509| 132.12924| 130.981| 133.5050| 154.127|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 1.889511| 1.872302| 1.846806| 1.859865| 1.874478| 1.309746|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,1000x10,benchmark.png)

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
Ncells 1735647 92.7    2637877 140.9  2637877 140.9
Vcells 1846760 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735641 92.7    2637877 140.9  2637877 140.9
Vcells 1856843 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.025290| 0.0260870| 0.0269811| 0.0264225| 0.026852| 0.037404|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.045924| 0.0464980| 0.0479600| 0.0467985| 0.047160| 0.090371|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.061891| 0.0631435| 0.0821845| 0.0634420| 0.064298| 1.857903|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.815896| 1.782420| 1.777539| 1.771161| 1.756294|  2.416078|
|2  |colWeightedMeans(X,w,rows,cols)        | 2.447252| 2.420497| 3.045999| 2.401060| 2.394533| 49.671238|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.087628| 0.088421| 0.0901588| 0.0890015| 0.0904520| 0.144398|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.110860| 0.111502| 0.1320675| 0.1121885| 0.1142985| 1.913061|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.131687| 0.132823| 0.1355473| 0.1333165| 0.1359235| 0.214378|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.265121| 1.261035| 1.464832| 1.260524| 1.263637| 13.248528|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.502796| 1.502166| 1.503429| 1.497913| 1.502714|  1.484633|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x1000 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,10x1000,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|     mean|  median|     uq|     max|
|:--|:----------------------|------:|------:|--------:|-------:|------:|-------:|
|1  |colWeightedMeans_X_w_S | 25.290| 26.087| 26.98114| 26.4225| 26.852|  37.404|
|2  |rowWeightedMeans_X_w_S | 87.628| 88.421| 90.15879| 89.0015| 90.452| 144.398|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 3.464927| 3.389466| 3.341549| 3.368398| 3.368539| 3.860496|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,10x1000,benchmark.png)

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
Ncells 1735683 92.7    2637877 140.9  2637877 140.9
Vcells 1891588 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735677 92.7    2637877 140.9  2637877 140.9
Vcells 1991671 15.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.122073| 0.1261445| 0.1657181| 0.1297710| 0.1348015| 1.910196|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.306011| 0.3111060| 0.4315928| 0.3189205| 0.3344290| 2.090904|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.463738| 0.4725310| 0.6512494| 0.4830285| 0.4997205| 2.847082|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 2.506787| 2.466267| 2.604379| 2.457564| 2.480900| 1.094602|
|2  |colWeightedMeans(X,w,rows,cols)        | 3.798858| 3.745950| 3.929863| 3.722161| 3.707084| 1.490466|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.588765| 0.5906335| 0.6504662| 0.5917595| 0.607374| 2.344797|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.780916| 0.7847555| 0.9241337| 0.7912235| 0.812785| 2.639290|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.956809| 0.9719830| 1.1497138| 0.9808630| 1.001625| 2.775420|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.326363| 1.328667| 1.420725| 1.337069| 1.338195| 1.125594|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.625112| 1.645662| 1.767523| 1.657536| 1.649107| 1.183650|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x1000 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,100x1000,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 122.073| 126.1445| 165.7181| 129.7710| 134.8015| 1910.196|
|2  |rowWeightedMeans_X_w_S | 588.765| 590.6335| 650.4662| 591.7595| 607.3740| 2344.797|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 4.823057| 4.682198| 3.925137| 4.560029| 4.505692| 1.227516|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,100x1000,benchmark.png)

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
Ncells 1735720 92.7    2637877 140.9  2637877 140.9
Vcells 1893780 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735714 92.7    2637877 140.9  2637877 140.9
Vcells 1993863 15.3    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|        max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colWeightedMeans_X_w_S                 | 0.166415| 0.1682100| 0.1895020| 0.1708965| 0.1759645|   1.834438|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.360881| 0.3640750| 1.6188666| 0.3675200| 0.3797380| 116.124508|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.547999| 0.5616855| 0.7688042| 0.5698700| 0.5995670|   2.353002|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 2.168560| 2.164408| 8.542742| 2.150541| 2.158038| 63.302498|
|2  |colWeightedMeans(X,w,rows,cols)        | 3.292966| 3.339192| 4.056972| 3.334591| 3.407318|  1.282683|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.627641| 0.6319450| 0.7552106| 0.6472025| 0.6775055| 2.425367|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.815273| 0.8234345| 0.9774347| 0.8446045| 0.8917765| 2.723912|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.986491| 0.9955810| 1.1601916| 1.0214070| 1.0797565| 2.842281|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.298948| 1.303016| 1.294255| 1.305008| 1.316265| 1.123093|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.571744| 1.575424| 1.536249| 1.578188| 1.593724| 1.171897|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x100 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,1000x100,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 166.415| 168.210| 189.5020| 170.8965| 175.9645| 1834.438|
|2  |rowWeightedMeans_X_w_S | 627.641| 631.945| 755.2106| 647.2025| 677.5055| 2425.367|


|   |expr                   |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 3.771541| 3.756881| 3.985238| 3.787102| 3.85024| 1.322131|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,1000x100,benchmark.png)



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
Total processing time was 6.82 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowWeightedMeans_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:24:13 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



