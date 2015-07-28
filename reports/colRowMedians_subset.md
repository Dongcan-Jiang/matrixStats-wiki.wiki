





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks on subsetted computation

This report benchmark the performance of colMedians() and rowMedians() on subsetted computation.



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
Ncells 622821 33.3    1168576 62.5  1168576  62.5
Vcells 956756  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621489 33.2    1168576 62.5  1168576  62.5
Vcells 953381  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.005964| 0.0064635| 0.0070641| 0.0066345| 0.0068805| 0.046603|
|2  |colMedians(X,rows,cols)  | 0.006376| 0.0067830| 0.0070066| 0.0069665| 0.0071495| 0.010533|
|3  |colMedians(X[rows,cols]) | 0.007619| 0.0079580| 0.0082132| 0.0081730| 0.0083775| 0.011528|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.069081| 1.049431| 0.991856| 1.050041| 1.039096| 0.2260155|
|3  |colMedians(X[rows,cols]) | 1.277498| 1.231221| 1.162674| 1.231894| 1.217571| 0.2473660|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.006482| 0.007005| 0.0075880| 0.0072015| 0.0074345| 0.044872|
|2  |rowMedians(X,cols,rows)  | 0.006835| 0.007378| 0.0077500| 0.0076165| 0.0078565| 0.016564|
|3  |rowMedians(X[cols,rows]) | 0.008142| 0.008704| 0.0092003| 0.0089440| 0.0092175| 0.017811|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.054458| 1.053248| 1.021348| 1.057627| 1.056762| 0.3691389|
|3  |rowMedians(X[cols,rows]) | 1.256094| 1.242541| 1.212488| 1.241963| 1.239828| 0.3969290|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x10,benchmark.png)
![](figures/rowMedians_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMedians_X_S | 5.964| 6.4635| 7.06408| 6.6345| 6.8805| 46.603|
|2  |rowMedians_X_S | 6.482| 7.0050| 7.58797| 7.2015| 7.4345| 44.872|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians_X_S | 1.086855| 1.083778| 1.074162| 1.085462| 1.080517| 0.9628565|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621556 33.2    1168576 62.5  1168576  62.5
Vcells 957015  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621550 33.2    1168576 62.5  1168576  62.5
Vcells 962098  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.087626| 0.0885215| 0.0935641| 0.0909785| 0.0964425| 0.155114|
|2  |colMedians(X,rows,cols)  | 0.091378| 0.0921580| 0.0986642| 0.0946635| 0.1008215| 0.141793|
|3  |colMedians(X[rows,cols]) | 0.104080| 0.1054735| 0.1114482| 0.1084820| 0.1148625| 0.140750|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.042818| 1.041080| 1.054509| 1.040504| 1.045405| 0.9141212|
|3  |colMedians(X[rows,cols]) | 1.187775| 1.191501| 1.191142| 1.192392| 1.190995| 0.9073971|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.084844| 0.085760| 0.0866012| 0.0861480| 0.0866875| 0.105152|
|2  |rowMedians(X,cols,rows)  | 0.088733| 0.089472| 0.0903532| 0.0898355| 0.0905525| 0.103719|
|3  |rowMedians(X[cols,rows]) | 0.101227| 0.102072| 0.1035869| 0.1026530| 0.1032540| 0.148570|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.045837| 1.043284| 1.043325| 1.042804| 1.044585| 0.9863721|
|3  |rowMedians(X[cols,rows]) | 1.193096| 1.190205| 1.196137| 1.191589| 1.191106| 1.4129070|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x100,benchmark.png)
![](figures/rowMedians_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowMedians_X_S | 84.844| 85.7600| 86.60118| 86.1480| 86.6875| 105.152|
|1  |colMedians_X_S | 87.626| 88.5215| 93.56413| 90.9785| 96.4425| 155.114|


|   |expr           |     min|     lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.00000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 1.03279| 1.0322| 1.080402| 1.056072| 1.112531| 1.475141|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621590 33.2    1168576 62.5  1168576  62.5
Vcells 957786  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621584 33.2    1168576 62.5  1168576  62.5
Vcells 962869  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.077985| 0.079038| 0.0795081| 0.0793810| 0.079729| 0.084394|
|2  |colMedians(X,rows,cols)  | 0.082584| 0.083454| 0.0840560| 0.0838430| 0.084270| 0.092126|
|3  |colMedians(X[rows,cols]) | 0.098974| 0.099563| 0.1004843| 0.0999695| 0.100347| 0.142743|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.058973| 1.055872| 1.057201| 1.056210| 1.056955| 1.091618|
|3  |colMedians(X[rows,cols]) | 1.269141| 1.259685| 1.263824| 1.259363| 1.258601| 1.691388|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMedians_X_S           | 0.078143| 0.0794520| 0.0803035| 0.0798600| 0.080173| 0.119000|
|2  |rowMedians(X,cols,rows)  | 0.082889| 0.0840535| 0.0848116| 0.0843675| 0.084672| 0.095862|
|3  |rowMedians(X[cols,rows]) | 0.095023| 0.0957195| 0.0963454| 0.0959755| 0.096602| 0.101640|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.060735| 1.057916| 1.056138| 1.056442| 1.056116| 0.8055630|
|3  |rowMedians(X[cols,rows]) | 1.216014| 1.204746| 1.199766| 1.201797| 1.204919| 0.8541176|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x10,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|     uq|     max|
|:--|:--------------|------:|------:|--------:|------:|------:|-------:|
|1  |colMedians_X_S | 77.985| 79.038| 79.50810| 79.381| 79.729|  84.394|
|2  |rowMedians_X_S | 78.143| 79.452| 80.30352| 79.860| 80.173| 119.000|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.002026| 1.005238| 1.010004| 1.006034| 1.005569| 1.410053|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621625 33.2    1168576 62.5  1168576  62.5
Vcells 958528  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621619 33.2    1168576 62.5  1168576  62.5
Vcells 963611  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians_X_S           | 0.068626| 0.0692485| 0.0713105| 0.069911| 0.0722745| 0.089814|
|2  |colMedians(X,rows,cols)  | 0.073523| 0.0750615| 0.0781746| 0.076158| 0.0789770| 0.106826|
|3  |colMedians(X[rows,cols]) | 0.084401| 0.0856385| 0.0883966| 0.086409| 0.0880080| 0.134187|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.071358| 1.083944| 1.096256| 1.089357| 1.092737| 1.189414|
|3  |colMedians(X[rows,cols]) | 1.229869| 1.236684| 1.239601| 1.235986| 1.217691| 1.494054|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.070143| 0.0712290| 0.0724672| 0.0716535| 0.0723135| 0.093215|
|2  |rowMedians(X,cols,rows)  | 0.075300| 0.0764305| 0.0775471| 0.0771195| 0.0784395| 0.084131|
|3  |rowMedians(X[cols,rows]) | 0.091491| 0.0925980| 0.0939006| 0.0930760| 0.0935775| 0.141838|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.073521| 1.073025| 1.070099| 1.076284| 1.084715| 0.9025479|
|3  |rowMedians(X[cols,rows]) | 1.304350| 1.300004| 1.295767| 1.298974| 1.294053| 1.5216221|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMedians_X_S | 68.626| 69.2485| 71.31051| 69.9110| 72.2745| 89.814|
|2  |rowMedians_X_S | 70.143| 71.2290| 72.46723| 71.6535| 72.3135| 93.215|


|   |expr           |      min|     lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|------:|--------:|--------:|-------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.0000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMedians_X_S | 1.022105| 1.0286| 1.016221| 1.024925| 1.00054| 1.037867|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621662 33.3    1168576 62.5  1168576  62.5
Vcells 981086  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621656 33.3    1168576 62.5  1168576  62.5
Vcells 1031169  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.833634| 0.8354365| 0.8410267| 0.8365605| 0.8388060| 0.918736|
|2  |colMedians(X,rows,cols)  | 0.866755| 0.8691160| 0.8893263| 0.8704165| 0.8723315| 2.271704|
|3  |colMedians(X[rows,cols]) | 1.003524| 1.0065590| 1.0157513| 1.0080765| 1.0154340| 1.151726|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.039731| 1.040314| 1.057429| 1.040471| 1.039968| 2.472641|
|3  |colMedians(X[rows,cols]) | 1.203795| 1.204830| 1.207752| 1.205025| 1.210571| 1.253598|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.833902| 0.840326| 0.8730983| 0.862113| 0.8889535| 0.983555|
|2  |rowMedians(X,cols,rows)  | 0.874365| 0.879753| 0.9129836| 0.902358| 0.9288125| 0.994837|
|3  |rowMedians(X[cols,rows]) | 0.993873| 0.998438| 1.0570463| 1.024712| 1.0722730| 2.472967|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.048523| 1.046919| 1.045683| 1.046682| 1.044838| 1.011471|
|3  |rowMedians(X[cols,rows]) | 1.191834| 1.188155| 1.210684| 1.188606| 1.206219| 2.514315|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians_X_S | 833.634| 835.4365| 841.0267| 836.5605| 838.8060| 918.736|
|2  |rowMedians_X_S | 833.902| 840.3260| 873.0983| 862.1130| 888.9535| 983.555|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.000322| 1.005853| 1.038134| 1.030545| 1.059784| 1.070552|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621697 33.3    1168576 62.5  1168576  62.5
Vcells 981751  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621691 33.3    1168576 62.5  1168576  62.5
Vcells 1031834  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.744857| 0.7474710| 0.7739489| 0.7670920| 0.8040385| 0.880922|
|2  |colMedians(X,rows,cols)  | 0.775339| 0.7780035| 0.8125468| 0.7997365| 0.8476485| 0.933860|
|3  |colMedians(X[rows,cols]) | 0.905065| 0.9069180| 0.9554702| 0.9310165| 0.9860165| 2.407366|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.040923| 1.040848| 1.049871| 1.042556| 1.054239| 1.060094|
|3  |colMedians(X[rows,cols]) | 1.215086| 1.213315| 1.234539| 1.213696| 1.226330| 2.732780|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 0.760240| 0.7625950| 0.7915811| 0.766208| 0.831522| 0.842571|
|2  |rowMedians(X,cols,rows)  | 0.784841| 0.7872950| 0.8162509| 0.789820| 0.858010| 0.984539|
|3  |rowMedians(X[cols,rows]) | 0.929971| 0.9331485| 0.9800536| 0.936726| 1.015908| 2.323526|


|   |expr                     |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.03236| 1.032389| 1.031165| 1.030817| 1.031855| 1.168494|
|3  |rowMedians(X[cols,rows]) | 1.22326| 1.223649| 1.238096| 1.222548| 1.221745| 2.757662|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x100,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|  median|       uq|     max|
|:--|:--------------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowMedians_X_S | 760.240| 762.595| 791.5811| 766.208| 831.5220| 842.571|
|1  |colMedians_X_S | 744.857| 747.471| 773.9489| 767.092| 804.0385| 880.922|


|   |expr           |       min|        lq|      mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 0.9797656| 0.9801677| 0.9777254| 1.001154| 0.966948| 1.045517|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x100,benchmark.png)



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
Ncells  621747 33.3    1168576 62.5  1168576  62.5
Vcells 1072753  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621732 33.3    1168576 62.5  1168576  62.5
Vcells 1072921  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.007183| 0.0078425| 0.0085835| 0.0080040| 0.0081800| 0.042826|
|2  |colMedians(X,rows,cols)  | 0.007748| 0.0082260| 0.0085184| 0.0085105| 0.0087365| 0.010660|
|3  |colMedians(X[rows,cols]) | 0.009121| 0.0095275| 0.0097411| 0.0096730| 0.0098580| 0.012936|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.078658| 1.048900| 0.9924145| 1.063281| 1.068032| 0.2489142|
|3  |colMedians(X[rows,cols]) | 1.269804| 1.214855| 1.1348627| 1.208521| 1.205134| 0.3020595|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.006811| 0.0074735| 0.0080075| 0.0076600| 0.0078325| 0.043992|
|2  |rowMedians(X,cols,rows)  | 0.007343| 0.0078670| 0.0081275| 0.0080175| 0.0082640| 0.014705|
|3  |rowMedians(X[cols,rows]) | 0.008481| 0.0090155| 0.0093973| 0.0092765| 0.0094935| 0.017555|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.078109| 1.052653| 1.014985| 1.046671| 1.055091| 0.3342653|
|3  |rowMedians(X[cols,rows]) | 1.245192| 1.206329| 1.173561| 1.211031| 1.212065| 0.3990498|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x10,benchmark.png)
![](figures/rowMedians_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMedians_X_S | 6.811| 7.4735| 8.00751|  7.660| 7.8325| 43.992|
|1  |colMedians_X_S | 7.183| 7.8425| 8.58347|  8.004| 8.1800| 42.826|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S | 1.054617| 1.049375| 1.071927| 1.044909| 1.044366| 0.9734952|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621772 33.3    1168576 62.5  1168576  62.5
Vcells 1078593  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621766 33.3    1168576 62.5  1168576  62.5
Vcells 1088676  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians_X_S           | 0.227704| 0.2286165| 0.2306657| 0.228995| 0.2297075| 0.266367|
|2  |colMedians(X,rows,cols)  | 0.230152| 0.2307430| 0.2332342| 0.231151| 0.2316910| 0.276593|
|3  |colMedians(X[rows,cols]) | 0.244555| 0.2458415| 0.2511255| 0.247436| 0.2509560| 0.343863|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.010751| 1.009302| 1.011136| 1.009415| 1.008635| 1.038391|
|3  |colMedians(X[rows,cols]) | 1.074004| 1.075344| 1.088699| 1.080530| 1.092502| 1.290937|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMedians_X_S           | 0.227639| 0.2287260| 0.2315354| 0.2291935| 0.229838| 0.321145|
|2  |rowMedians(X,cols,rows)  | 0.229924| 0.2307805| 0.2331774| 0.2312200| 0.231725| 0.273650|
|3  |rowMedians(X[cols,rows]) | 0.245213| 0.2459955| 0.2488474| 0.2464550| 0.247597| 0.298511|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.010038| 1.008982| 1.007092| 1.008842| 1.008210| 0.8521073|
|3  |rowMedians(X[cols,rows]) | 1.077201| 1.075503| 1.074771| 1.075314| 1.077268| 0.9295209|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x100,benchmark.png)
![](figures/rowMedians_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians_X_S | 227.704| 228.6165| 230.6657| 228.9950| 229.7075| 266.367|
|2  |rowMedians_X_S | 227.639| 228.7260| 231.5353| 229.1935| 229.8380| 321.145|


|   |expr           |       min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 0.9997145| 1.000479| 1.00377| 1.000867| 1.000568| 1.205649|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621806 33.3    1168576 62.5  1168576  62.5
Vcells 1079894  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621800 33.3    1168576 62.5  1168576  62.5
Vcells 1089977  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.194697| 0.195524| 0.1962869| 0.1958465| 0.1964310| 0.204859|
|2  |colMedians(X,rows,cols)  | 0.197977| 0.198607| 0.1992368| 0.1990485| 0.1995060| 0.205653|
|3  |colMedians(X[rows,cols]) | 0.216732| 0.217792| 0.2188252| 0.2181820| 0.2188165| 0.263277|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.016847| 1.015768| 1.015029| 1.016350| 1.015654| 1.003876|
|3  |colMedians(X[rows,cols]) | 1.113176| 1.113889| 1.114823| 1.114046| 1.113961| 1.285162|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.194975| 0.195823| 0.1972944| 0.1962550| 0.1966140| 0.238221|
|2  |rowMedians(X,cols,rows)  | 0.198263| 0.199095| 0.2006187| 0.1995205| 0.1999945| 0.231407|
|3  |rowMedians(X[cols,rows]) | 0.214566| 0.215406| 0.2163045| 0.2157930| 0.2163765| 0.226524|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.016864| 1.016709| 1.016849| 1.016639| 1.017194| 0.9713963|
|3  |rowMedians(X[cols,rows]) | 1.100480| 1.100004| 1.096354| 1.099554| 1.100514| 0.9508985|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x10,benchmark.png)
![](figures/rowMedians_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|      uq|     max|
|:--|:--------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMedians_X_S | 194.697| 195.524| 196.2869| 195.8465| 196.431| 204.859|
|2  |rowMedians_X_S | 194.975| 195.823| 197.2944| 196.2550| 196.614| 238.221|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.001428| 1.001529| 1.005133| 1.002086| 1.000932| 1.162853|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621841 33.3    1168576 62.5  1168576  62.5
Vcells 1079917  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621835 33.3    1168576 62.5  1168576  62.5
Vcells 1090000  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.175188| 0.1762375| 0.1772347| 0.1768080| 0.1780815| 0.185452|
|2  |colMedians(X,rows,cols)  | 0.180101| 0.1811360| 0.1822047| 0.1822415| 0.1827980| 0.192091|
|3  |colMedians(X[rows,cols]) | 0.196474| 0.1972595| 0.1988437| 0.1978615| 0.1984845| 0.246592|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.028044| 1.027795| 1.028042| 1.030731| 1.026485| 1.035799|
|3  |colMedians(X[rows,cols]) | 1.121504| 1.119282| 1.121923| 1.119075| 1.114571| 1.329681|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.161247| 0.1661515| 0.1669569| 0.1668290| 0.1680710| 0.181291|
|2  |rowMedians(X,cols,rows)  | 0.164276| 0.1704345| 0.1712633| 0.1714465| 0.1721435| 0.186093|
|3  |rowMedians(X[cols,rows]) | 0.184218| 0.1893915| 0.1902791| 0.1898200| 0.1908110| 0.238045|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.018785| 1.025778| 1.025793| 1.027678| 1.024231| 1.026488|
|3  |rowMedians(X[cols,rows]) | 1.142459| 1.139872| 1.139690| 1.137812| 1.135300| 1.313055|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x1000,benchmark.png)
![](figures/rowMedians_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowMedians_X_S | 161.247| 166.1515| 166.9569| 166.829| 168.0710| 181.291|
|1  |colMedians_X_S | 175.188| 176.2375| 177.2347| 176.808| 178.0815| 185.452|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 1.086457| 1.060704| 1.06156| 1.059816| 1.059561| 1.022952|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621878 33.3    1168576 62.5  1168576  62.5
Vcells 1125277  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621872 33.3    1168576 62.5  1168576  62.5
Vcells 1225360  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 2.165866| 2.168950| 2.239887| 2.171674| 2.298217| 2.535239|
|2  |colMedians(X,rows,cols)  | 2.182351| 2.184620| 2.241080| 2.186936| 2.274275| 2.472453|
|3  |colMedians(X[rows,cols]) | 2.351021| 2.354681| 2.484846| 2.398162| 2.564378| 4.095134|


|   |expr                     |      min|       lq|     mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.007611| 1.007224| 1.000532| 1.007027| 0.9895821| 0.9752347|
|3  |colMedians(X[rows,cols]) | 1.085488| 1.085632| 1.109362| 1.104291| 1.1158117| 1.6152852|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 2.167308| 2.169861| 2.231653| 2.173628| 2.296686| 2.517562|
|2  |rowMedians(X,cols,rows)  | 2.185038| 2.187210| 2.279157| 2.189989| 2.384628| 3.597058|
|3  |rowMedians(X[cols,rows]) | 2.353981| 2.361785| 2.460768| 2.372243| 2.505927| 3.717048|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.008181| 1.007996| 1.021287| 1.007527| 1.038291| 1.428786|
|3  |rowMedians(X[cols,rows]) | 1.086131| 1.088450| 1.102666| 1.091375| 1.091106| 1.476447|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x1000,benchmark.png)
![](figures/rowMedians_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 2.165866| 2.168950| 2.239887| 2.171674| 2.298217| 2.535239|
|2  |rowMedians_X_S | 2.167308| 2.169861| 2.231653| 2.173628| 2.296686| 2.517562|


|   |expr           |      min|      lq|      mean| median|        uq|       max|
|:--|:--------------|--------:|-------:|---------:|------:|---------:|---------:|
|1  |colMedians_X_S | 1.000000| 1.00000| 1.0000000| 1.0000| 1.0000000| 1.0000000|
|2  |rowMedians_X_S | 1.000666| 1.00042| 0.9963236| 1.0009| 0.9993338| 0.9930275|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621913 33.3    1168576 62.5  1168576  62.5
Vcells 1125300  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621907 33.3    1168576 62.5  1168576  62.5
Vcells 1225383  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(X,rows,cols)  | 2.152420| 2.156296| 2.225203| 2.176737| 2.239419| 2.682896|
|1  |colMedians_X_S           | 2.137422| 2.140745| 2.216946| 2.190274| 2.288638| 2.423166|
|3  |colMedians(X[rows,cols]) | 2.324401| 2.327657| 2.449716| 2.346253| 2.464644| 4.104969|


|   |expr                     |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |colMedians(X,rows,cols)  | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S           | 0.993032| 0.9927883| 0.9962894| 1.006219| 1.021978| 0.9031904|
|3  |colMedians(X[rows,cols]) | 1.079901| 1.0794703| 1.1008954| 1.077876| 1.100572| 1.5300515|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 2.138246| 2.141344| 2.220421| 2.158177| 2.249278| 3.489952|
|2  |rowMedians(X,cols,rows)  | 2.155297| 2.158840| 2.227873| 2.166035| 2.285468| 2.468913|
|3  |rowMedians(X[cols,rows]) | 2.324111| 2.327942| 2.414979| 2.344281| 2.393444| 3.681512|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.007974| 1.008171| 1.003356| 1.003641| 1.016089| 0.7074347|
|3  |rowMedians(X[cols,rows]) | 1.086924| 1.087140| 1.087622| 1.086232| 1.064094| 1.0548890|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x100,benchmark.png)
![](figures/rowMedians_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 2.138246| 2.141344| 2.220421| 2.158177| 2.249278| 3.489952|
|1  |colMedians_X_S | 2.137422| 2.140745| 2.216946| 2.190274| 2.288638| 2.423166|


|   |expr           |       min|        lq|     mean|   median|       uq|       max|
|:--|:--------------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowMedians_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S | 0.9996146| 0.9997203| 0.998435| 1.014872| 1.017499| 0.6943265|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 12.1 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMedians_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:45:40 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



