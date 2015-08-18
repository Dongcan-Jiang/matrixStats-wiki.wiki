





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
Ncells 1738232 92.9    2637877 140.9  2637877 140.9
Vcells 1844456 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736873 92.8    2637877 140.9  2637877 140.9
Vcells 1840702 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|     mean|    median|       uq|      max|
|:--|:----------------------------------------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 0.083743| 0.0859770| 0.088565| 0.0871320| 0.088975| 0.120913|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.086248| 0.0877910| 0.090175| 0.0888270| 0.090249| 0.144916|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.085622| 0.0883135| 0.093774| 0.0900615| 0.094600| 0.174239|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.029913| 1.021099| 1.018179| 1.019453| 1.014319| 1.198515|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.022438| 1.027176| 1.058815| 1.033621| 1.063220| 1.441028|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.083720| 0.0855465| 0.0873899| 0.0860460| 0.0876695| 0.117034|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.085814| 0.0873135| 0.0899615| 0.0879650| 0.0890770| 0.175016|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.085650| 0.0874465| 0.0889940| 0.0881995| 0.0899870| 0.104884|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.025012| 1.020655| 1.029427| 1.022302| 1.016055| 1.495429|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.023053| 1.022210| 1.018356| 1.025027| 1.026434| 0.896184|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x10 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,10x10,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |    min|      lq|     mean| median|      uq|     max|
|:--|:------------------------|------:|-------:|--------:|------:|-------:|-------:|
|2  |rowWeightedMedians_X_w_S | 83.720| 85.5465| 87.38989| 86.046| 87.6695| 117.034|
|1  |colWeightedMedians_X_w_S | 83.743| 85.9770| 88.56496| 87.132| 88.9750| 120.913|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowWeightedMedians_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians_X_w_S | 1.000275| 1.005032| 1.013446| 1.012621| 1.014891| 1.033144|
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
Ncells 1736939 92.8    2637877 140.9  2637877 140.9
Vcells 1846857 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736933 92.8    2637877 140.9  2637877 140.9
Vcells 1856940 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 0.877101| 0.889354| 0.9501941| 0.9008665| 0.936669| 4.246888|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.896197| 0.910293| 0.9717546| 0.9276970| 0.955183| 4.242269|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.897900| 0.911644| 0.9437059| 0.9294215| 0.958844| 1.191162|


|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.021772| 1.023544| 1.0226905| 1.029783| 1.019766| 0.9989124|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.023713| 1.025063| 0.9931717| 1.031697| 1.023674| 0.2804788|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.880559| 0.8907365| 0.9134598| 0.901139| 0.9277480| 1.053718|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.896337| 0.9087130| 0.9979171| 0.920008| 0.9455725| 4.252283|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.898458| 0.9102725| 0.9322550| 0.921480| 0.9422720| 0.999201|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.017918| 1.020182| 1.092459| 1.020939| 1.019213| 4.0355038|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.020327| 1.021932| 1.020576| 1.022573| 1.015655| 0.9482622|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x100 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,100x100,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |     min|       lq|     mean|   median|      uq|      max|
|:--|:------------------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colWeightedMedians_X_w_S | 877.101| 889.3540| 950.1941| 900.8665| 936.669| 4246.888|
|2  |rowWeightedMedians_X_w_S | 880.559| 890.7365| 913.4598| 901.1390| 927.748| 1053.718|


|   |expr                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowWeightedMedians_X_w_S | 1.003942| 1.001554| 0.9613402| 1.000303| 0.9904758| 0.2481153|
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
Ncells 1736971 92.8    2637877 140.9  2637877 140.9
Vcells 1849500 14.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736965 92.8    2637877 140.9  2637877 140.9
Vcells 1859583 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|       uq|        max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |colWeightedMedians_X_w_S                 | 0.403333| 0.4083735| 1.5844257| 0.4154780| 0.421694| 117.087050|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 0.430785| 0.4382580| 0.4660122| 0.4438565| 0.451380|   2.409585|
|2  |colWeightedMedians(X,w,rows,cols)        | 0.439421| 0.4434500| 0.4517226| 0.4502970| 0.454927|   0.548398|


|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.068063| 1.073179| 0.2941206| 1.068303| 1.070397| 0.0205794|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.089474| 1.085893| 0.2851018| 1.083805| 1.078808| 0.0046837|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 0.403549| 0.4074110| 0.4157186| 0.4123375| 0.4173830| 0.484166|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 0.426737| 0.4315185| 0.4607183| 0.4364445| 0.4427350| 2.402229|
|2  |rowWeightedMedians(X,w,cols,rows)        | 0.435973| 0.4409095| 0.4695447| 0.4469595| 0.4536855| 2.401837|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.057460| 1.059172| 1.108245| 1.058464| 1.060740| 4.961581|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.080347| 1.082223| 1.129477| 1.083965| 1.086977| 4.960772|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x10 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,1000x10,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |     min|       lq|      mean|   median|      uq|        max|
|:--|:------------------------|-------:|--------:|---------:|--------:|-------:|----------:|
|2  |rowWeightedMedians_X_w_S | 403.549| 407.4110|  415.7187| 412.3375| 417.383|    484.166|
|1  |colWeightedMedians_X_w_S | 403.333| 408.3735| 1584.4257| 415.4780| 421.694| 117087.050|


|   |expr                     |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowWeightedMedians_X_w_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|1  |colWeightedMedians_X_w_S | 0.9994647| 1.002363| 3.811293| 1.007616| 1.010329| 241.8324|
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
Ncells 1737011 92.8    2637877 140.9  2637877 140.9
Vcells 1848687 14.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737005 92.8    2637877 140.9  2637877 140.9
Vcells 1858770 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 5.914783| 6.044302| 6.293382| 6.112138| 6.360290| 9.703080|
|2  |colWeightedMedians(X,w,rows,cols)        | 5.930734| 6.077216| 6.270070| 6.149896| 6.311805| 8.379127|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 5.932828| 6.059644| 6.356215| 6.164981| 6.327610| 8.308343|


|   |expr                                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.002697| 1.005446| 0.9962958| 1.006178| 0.9923768| 0.8635533|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.003051| 1.002538| 1.0099839| 1.008646| 0.9948619| 0.8562583|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMedians_X_w_S                 | 5.931103| 6.055541| 6.349434| 6.144602| 6.415438| 8.694423|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 5.934624| 6.067137| 6.312399| 6.185861| 6.396272| 8.541602|
|2  |rowWeightedMedians(X,w,cols,rows)        | 5.942875| 6.101204| 6.394765| 6.204957| 6.485998| 8.486418|


|   |expr                                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.000594| 1.001915| 0.9941672| 1.006715| 0.9970124| 0.9824231|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.001985| 1.007541| 1.0071393| 1.009823| 1.0109985| 0.9760760|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 10x1000 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,10x1000,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 5.914783| 6.044302| 6.293382| 6.112138| 6.360290| 9.703080|
|2  |rowWeightedMedians_X_w_S | 5.931103| 6.055541| 6.349434| 6.144602| 6.415438| 8.694423|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians_X_w_S | 1.002759| 1.001859| 1.008906| 1.005311| 1.008671| 0.8960477|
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
Ncells 1737047 92.8    2637877 140.9  2637877 140.9
Vcells 1893531 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737041 92.8    2637877 140.9  2637877 140.9
Vcells 1993614 15.3    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 8.527706| 8.653596| 9.146429| 8.733220| 8.883840| 12.30587|
|2  |colWeightedMedians(X,w,rows,cols)        | 8.760092| 8.935253| 9.352616| 9.020625| 9.137735| 12.76523|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 8.800416| 8.960399| 9.412599| 9.072237| 9.402246| 12.33668|


|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.027251| 1.032548| 1.022543| 1.032909| 1.028579| 1.037329|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.031979| 1.035454| 1.029101| 1.038819| 1.058354| 1.002504|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 8.604653| 8.765646|  9.200659| 8.862851| 8.962227|  12.52224|
|2  |rowWeightedMedians(X,w,cols,rows)        | 8.779170| 8.928152| 10.512249| 9.017096| 9.256516| 125.81312|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 8.789321| 8.956996|  9.343640| 9.036447| 9.155907|  12.65558|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.020282| 1.018539| 1.142554| 1.017404| 1.032837| 10.047177|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.021461| 1.021829| 1.015540| 1.019587| 1.021611|  1.010649|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 100x1000 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,100x1000,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 8.527706| 8.653596| 9.146429| 8.733220| 8.883840| 12.30587|
|2  |rowWeightedMedians_X_w_S | 8.604653| 8.765646| 9.200659| 8.862851| 8.962227| 12.52224|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians_X_w_S | 1.009023| 1.012948| 1.005929| 1.014843| 1.008824| 1.017583|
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
Ncells 1737084 92.8    2637877 140.9  2637877 140.9
Vcells 1895743 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians_X_w_S = colWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMedians(X,w,rows,cols)` = colWeightedMedians(X, w = w, rows = rows, cols = cols, 
+         na.rm = FALSE), `colWeightedMedians(X[rows,cols],w[rows])` = colWeightedMedians(X[rows, cols], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737078 92.8    2637877 140.9  2637877 140.9
Vcells 1995826 15.3    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians_X_w_S = rowWeightedMedians(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMedians(X,w,cols,rows)` = rowWeightedMedians(X, w = w, rows = cols, cols = rows, 
+         na.rm = FALSE), `rowWeightedMedians(X[cols,rows],w[rows])` = rowWeightedMedians(X[cols, rows], 
+         w = w[rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S                 | 3.665919| 3.715682| 3.948262| 3.761124| 3.831498| 6.144969|
|2  |colWeightedMedians(X,w,rows,cols)        | 3.879966| 3.939213| 4.249126| 4.012156| 4.104311| 6.112121|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 3.871660| 3.972522| 4.260014| 4.032820| 4.153507| 6.149980|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colWeightedMedians(X,w,rows,cols)        | 1.058388| 1.060159| 1.076202| 1.066744| 1.071203| 0.9946545|
|3  |colWeightedMedians(X[rows,cols],w[rows]) | 1.056123| 1.069123| 1.078959| 1.072238| 1.084043| 1.0008155|
_Table: Benchmarking of rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowWeightedMedians_X_w_S                 | 3.695433| 3.761285| 3.914571| 3.805998| 3.872902|   6.081854|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 3.885120| 3.967160| 5.388149| 4.014537| 4.128574| 120.709161|
|2  |rowWeightedMedians(X,w,cols,rows)        | 3.886404| 3.980883| 4.330582| 4.028655| 4.130722|   6.814950|


|   |expr                                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMedians_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMedians(X[cols,rows],w[rows]) | 1.051330| 1.054735| 1.376434| 1.054792| 1.066016| 19.847428|
|2  |rowWeightedMedians(X,w,cols,rows)        | 1.051678| 1.058384| 1.106272| 1.058501| 1.066570|  1.120538|
_Figure: Benchmarking of colWeightedMedians_X_w_S(), colWeightedMedians(X,w,rows,cols)() and colWeightedMedians(X[rows,cols],w[rows])() on 1000x100 data  as well as rowWeightedMedians_X_w_S(), rowWeightedMedians(X,w,cols,rows)() and rowWeightedMedians(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S,1000x100,benchmark.png)
![](figures/rowWeightedMedians_X_w_S,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 3.665919| 3.715682| 3.948262| 3.761124| 3.831498| 6.144969|
|2  |rowWeightedMedians_X_w_S | 3.695433| 3.761285| 3.914571| 3.805998| 3.872902| 6.081854|


|   |expr                     |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colWeightedMedians_X_w_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians_X_w_S | 1.008051| 1.012273| 0.9914668| 1.011931| 1.010806| 0.989729|
_Figure: Benchmarking of colWeightedMedians_X_w_S() and rowWeightedMedians_X_w_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_X_w_S_vs_rowWeightedMedians_X_w_S,1000x100,benchmark.png)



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
Total processing time was 18.81 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:24:54 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



