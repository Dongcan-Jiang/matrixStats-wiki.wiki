





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks  on subsetted computation

This report benchmark the performance of colCumprods() and rowCumprods() on subsetted computation.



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells 612887 32.8    1168576 62.5  1168576  62.5
Vcells 945613  7.3    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612227 32.7    1168576 62.5  1168576  62.5
Vcells 944225  7.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.002601| 0.002820| 0.0032835| 0.0029515| 0.0032025| 0.025662|
|2  |colCumprods(X,rows,cols)  | 0.003013| 0.003190| 0.0033713| 0.0033200| 0.0034650| 0.004666|
|3  |colCumprods(X[rows,cols]) | 0.003817| 0.004039| 0.0042420| 0.0041680| 0.0043320| 0.007536|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.158401| 1.131206| 1.026737| 1.124852| 1.081967| 0.1818253|
|3  |colCumprods(X[rows,cols]) | 1.467512| 1.432270| 1.291933| 1.412163| 1.352693| 0.2936638|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.002614| 0.0029195| 0.0032623| 0.0030350| 0.0032180| 0.022122|
|2  |rowCumprods(X,cols,rows)  | 0.002956| 0.0032190| 0.0034220| 0.0033685| 0.0035130| 0.005145|
|3  |rowCumprods(X[cols,rows]) | 0.003833| 0.0040860| 0.0046030| 0.0042490| 0.0045125| 0.013202|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.130834| 1.102586| 1.048959| 1.109885| 1.091672| 0.2325739|
|3  |rowCumprods(X[cols,rows]) | 1.466335| 1.399555| 1.410957| 1.400000| 1.402268| 0.5967815|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods_X_S | 2.601| 2.8200| 3.28349| 2.9515| 3.2025| 25.662|
|2  |rowCumprods_X_S | 2.614| 2.9195| 3.26231| 3.0350| 3.2180| 22.122|


|   |expr            |      min|       lq|      mean|   median|      uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCumprods_X_S | 1.004998| 1.035284| 0.9935495| 1.028291| 1.00484| 0.8620528|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612293 32.7    1168576 62.5  1168576  62.5
Vcells 947858  7.3    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612287 32.7    1168576 62.5  1168576  62.5
Vcells 952941  7.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.014561| 0.0148350| 0.0154149| 0.0149705| 0.0151265| 0.025568|
|2  |colCumprods(X,rows,cols)  | 0.019350| 0.0196295| 0.0202661| 0.0197300| 0.0199045| 0.044385|
|3  |colCumprods(X[rows,cols]) | 0.030273| 0.0306250| 0.0316161| 0.0307520| 0.0310230| 0.050334|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.328892| 1.323188| 1.314709| 1.317925| 1.315870| 1.735959|
|3  |colCumprods(X[rows,cols]) | 2.079047| 2.064375| 2.051012| 2.054173| 2.050904| 1.968633|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.018102| 0.018383| 0.0188501| 0.018538| 0.0188625| 0.026782|
|2  |rowCumprods(X,cols,rows)  | 0.019998| 0.020395| 0.0209600| 0.020603| 0.0208705| 0.030770|
|3  |rowCumprods(X[cols,rows]) | 0.033699| 0.034142| 0.0351999| 0.034377| 0.0348990| 0.061559|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.104740| 1.109449| 1.111934| 1.111393| 1.106455| 1.148906|
|3  |rowCumprods(X[cols,rows]) | 1.861617| 1.857259| 1.867359| 1.854407| 1.850179| 2.298521|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCumprods_X_S | 14.561| 14.835| 15.41489| 14.9705| 15.1265| 25.568|
|2  |rowCumprods_X_S | 18.102| 18.383| 18.85009| 18.5380| 18.8625| 26.782|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.243184| 1.239164| 1.222849| 1.238302| 1.246984| 1.047481|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612327 32.8    1168576 62.5  1168576  62.5
Vcells 948628  7.3    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612321 32.8    1168576 62.5  1168576  62.5
Vcells 953711  7.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.014008| 0.0145660| 0.0149108| 0.0147800| 0.0150040| 0.023343|
|2  |colCumprods(X,rows,cols)  | 0.019483| 0.0198405| 0.0201541| 0.0200940| 0.0204525| 0.022018|
|3  |colCumprods(X[rows,cols]) | 0.034211| 0.0346565| 0.0355368| 0.0354405| 0.0356590| 0.057195|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.390848| 1.362110| 1.351644| 1.359540| 1.363136| 0.9432378|
|3  |colCumprods(X[rows,cols]) | 2.442247| 2.379274| 2.383293| 2.397869| 2.376633| 2.4501992|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.018174| 0.0186810| 0.0191608| 0.0189165| 0.019254| 0.037567|
|2  |rowCumprods(X,cols,rows)  | 0.022369| 0.0227465| 0.0233148| 0.0229980| 0.023482| 0.036431|
|3  |rowCumprods(X[cols,rows]) | 0.033635| 0.0341965| 0.0349634| 0.0346890| 0.035569| 0.039185|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.230824| 1.217628| 1.216792| 1.215764| 1.219591| 0.9697607|
|3  |rowCumprods(X[cols,rows]) | 1.850721| 1.830550| 1.824734| 1.833796| 1.847356| 1.0430697|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|     uq|    max|
|:--|:---------------|------:|------:|--------:|-------:|------:|------:|
|1  |colCumprods_X_S | 14.008| 14.566| 14.91081| 14.7800| 15.004| 23.343|
|2  |rowCumprods_X_S | 18.174| 18.681| 19.16085| 18.9165| 19.254| 37.567|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.297402| 1.282507| 1.285031| 1.279871| 1.283258| 1.609348|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612362 32.8    1168576 62.5  1168576  62.5
Vcells 949346  7.3    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612356 32.8    1168576 62.5  1168576  62.5
Vcells 954429  7.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S           | 0.015260| 0.0155070| 0.0157504| 0.0156500| 0.015782| 0.020401|
|2  |colCumprods(X,rows,cols)  | 0.021368| 0.0217115| 0.0218957| 0.0218255| 0.021956| 0.023887|
|3  |colCumprods(X[rows,cols]) | 0.030423| 0.0311470| 0.0319667| 0.0314380| 0.032255| 0.059109|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.400262| 1.400110| 1.390169| 1.394601| 1.391205| 1.170874|
|3  |colCumprods(X[rows,cols]) | 1.993643| 2.008577| 2.029585| 2.008818| 2.043784| 2.897358|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.016692| 0.0170225| 0.0173371| 0.0172050| 0.017383| 0.027068|
|2  |rowCumprods(X,cols,rows)  | 0.019195| 0.0195395| 0.0201636| 0.0197265| 0.019990| 0.038032|
|3  |rowCumprods(X[cols,rows]) | 0.036380| 0.0370765| 0.0376528| 0.0372660| 0.037479| 0.070990|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.149952| 1.147863| 1.163032| 1.146556| 1.149974| 1.405054|
|3  |rowCumprods(X[cols,rows]) | 2.179487| 2.178088| 2.171806| 2.165998| 2.156072| 2.622654|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean| median|     uq|    max|
|:--|:---------------|------:|-------:|--------:|------:|------:|------:|
|1  |colCumprods_X_S | 15.260| 15.5070| 15.75037| 15.650| 15.782| 20.401|
|2  |rowCumprods_X_S | 16.692| 17.0225| 17.33711| 17.205| 17.383| 27.068|


|   |expr            |     min|      lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.09384| 1.09773| 1.100743| 1.099361| 1.101445| 1.326798|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612399 32.8    1168576 62.5  1168576  62.5
Vcells 971900  7.5    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612393 32.8    1168576 62.5  1168576  62.5
Vcells 1021983  7.8    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|      uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|-------:|--------:|
|1  |colCumprods_X_S           | 0.120958| 0.1214325| 0.1581145| 0.121704| 0.12491| 1.330056|
|2  |colCumprods(X,rows,cols)  | 0.167893| 0.1684495| 0.1723459| 0.168765| 0.17330| 0.251573|
|3  |colCumprods(X[rows,cols]) | 0.281869| 0.2830735| 0.3124296| 0.283714| 0.29145| 1.509446|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.388027| 1.387186| 1.090007| 1.386684| 1.387399| 0.1891447|
|3  |colCumprods(X[rows,cols]) | 2.330305| 2.331118| 1.975971| 2.331181| 2.333280| 1.1348740|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.151971| 0.1526210| 0.1579701| 0.1532180| 0.157510| 0.213590|
|2  |rowCumprods(X,cols,rows)  | 0.167442| 0.1679795| 0.1744090| 0.1718105| 0.175745| 0.235477|
|3  |rowCumprods(X[cols,rows]) | 0.300089| 0.3009130| 0.3836715| 0.3094540| 0.314259| 1.485033|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.101802| 1.100632| 1.104063| 1.121347| 1.115770| 1.102472|
|3  |rowCumprods(X[cols,rows]) | 1.974646| 1.971636| 2.428759| 2.019697| 1.995169| 6.952727|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|       lq|     mean|  median|     uq|      max|
|:--|:---------------|-------:|--------:|--------:|-------:|------:|--------:|
|1  |colCumprods_X_S | 120.958| 121.4325| 158.1145| 121.704| 124.91| 1330.056|
|2  |rowCumprods_X_S | 151.971| 152.6210| 157.9701| 153.218| 157.51|  213.590|


|   |expr            |      min|       lq|      mean|  median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.256395| 1.256838| 0.9990871| 1.25894| 1.260988| 0.1605872|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612434 32.8    1168576 62.5  1168576  62.5
Vcells 972555  7.5    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612428 32.8    1168576 62.5  1168576  62.5
Vcells 1022638  7.9    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.117482| 0.1180620| 0.1352619| 0.1212410| 0.1284610| 1.258494|
|2  |colCumprods(X,rows,cols)  | 0.160477| 0.1610965| 0.1801489| 0.1653505| 0.1750860| 1.315834|
|3  |colCumprods(X[rows,cols]) | 0.266214| 0.2673220| 0.3129003| 0.2742805| 0.2862175| 1.482248|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.365971| 1.364508| 1.331852| 1.363817| 1.362951| 1.045562|
|3  |colCumprods(X[rows,cols]) | 2.265998| 2.264251| 2.313292| 2.262275| 2.228050| 1.177795|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.156047| 0.1563670| 0.1701778| 0.1566445| 0.160709| 1.334819|
|2  |rowCumprods(X,cols,rows)  | 0.177985| 0.1787870| 0.2091824| 0.1817455| 0.184986| 1.380223|
|3  |rowCumprods(X[cols,rows]) | 0.315696| 0.3178275| 0.3594894| 0.3186970| 0.327549| 1.558760|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.140586| 1.143381| 1.229199| 1.160242| 1.151062| 1.034015|
|3  |rowCumprods(X[cols,rows]) | 2.023083| 2.032574| 2.112434| 2.034524| 2.038150| 1.167769|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|      lq|     mean|   median|      uq|      max|
|:--|:---------------|-------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCumprods_X_S | 117.482| 118.062| 135.2619| 121.2410| 128.461| 1258.494|
|2  |rowCumprods_X_S | 156.047| 156.367| 170.1779| 156.6445| 160.709| 1334.819|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.328263| 1.324448| 1.258136| 1.292009| 1.251033| 1.060648|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells  612484 32.8    1168576 62.5  1168576  62.5
Vcells 1063549  8.2    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612469 32.8    1168576 62.5  1168576  62.5
Vcells 1063717  8.2    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.002531| 0.0026890| 0.0030065| 0.0027670| 0.0029315| 0.020610|
|2  |colCumprods(X,rows,cols)  | 0.002854| 0.0030655| 0.0032112| 0.0031720| 0.0033225| 0.004479|
|3  |colCumprods(X[rows,cols]) | 0.003717| 0.0039325| 0.0040809| 0.0040225| 0.0041800| 0.006591|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.127617| 1.140015| 1.068072| 1.146368| 1.133379| 0.2173217|
|3  |colCumprods(X[rows,cols]) | 1.468589| 1.462440| 1.357339| 1.453741| 1.425891| 0.3197962|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.002595| 0.0027335| 0.0031732| 0.0028230| 0.0030125| 0.020985|
|2  |rowCumprods(X,cols,rows)  | 0.002826| 0.0030975| 0.0034371| 0.0032320| 0.0034025| 0.012109|
|3  |rowCumprods(X[cols,rows]) | 0.003770| 0.0039800| 0.0041895| 0.0041075| 0.0043085| 0.008933|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.089017| 1.133163| 1.083172| 1.144881| 1.129461| 0.5770312|
|3  |rowCumprods(X[cols,rows]) | 1.452794| 1.456009| 1.320281| 1.455012| 1.430208| 0.4256850|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x10,benchmark.png)
![](figures/rowCumprods_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods_X_S | 2.531| 2.6890| 3.00653|  2.767| 2.9315| 20.610|
|2  |rowCumprods_X_S | 2.595| 2.7335| 3.17318|  2.823| 3.0125| 20.985|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.025286| 1.016549| 1.055429| 1.020239| 1.027631| 1.018195|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612509 32.8    1168576 62.5  1168576  62.5
Vcells 1069386  8.2    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612503 32.8    1168576 62.5  1168576  62.5
Vcells 1079469  8.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.009196| 0.0095090| 0.0096717| 0.0096095| 0.0097350| 0.011968|
|2  |colCumprods(X,rows,cols)  | 0.012450| 0.0127275| 0.0132837| 0.0129265| 0.0131245| 0.039522|
|3  |colCumprods(X[rows,cols]) | 0.025363| 0.0257980| 0.0376458| 0.0260095| 0.0262865| 1.175780|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X,rows,cols)  | 1.353849| 1.338469| 1.373462| 1.345179| 1.348177|  3.302306|
|3  |colCumprods(X[rows,cols]) | 2.758047| 2.713009| 3.892368| 2.706644| 2.700205| 98.243650|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.007766| 0.0082115| 0.0085517| 0.008305| 0.0084700| 0.017796|
|2  |rowCumprods(X,cols,rows)  | 0.012370| 0.0128125| 0.0130208| 0.012951| 0.0131405| 0.015079|
|3  |rowCumprods(X[cols,rows]) | 0.024002| 0.0244335| 0.0366054| 0.024665| 0.0249790| 1.174008|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.592841| 1.560312| 1.522611| 1.559422| 1.551417|  0.8473252|
|3  |rowCumprods(X[cols,rows]) | 3.090652| 2.975522| 4.280502| 2.969898| 2.949114| 65.9703304|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x100,benchmark.png)
![](figures/rowCumprods_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCumprods_X_S | 7.766| 8.2115| 8.55166| 8.3050| 8.470| 17.796|
|1  |colCumprods_X_S | 9.196| 9.5090| 9.67169| 9.6095| 9.735| 11.968|


|   |expr            |      min|      lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods_X_S | 1.184136| 1.15801| 1.130972| 1.157074| 1.149351| 0.6725107|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612543 32.8    1168576 62.5  1168576  62.5
Vcells 1070682  8.2    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612537 32.8    1168576 62.5  1168576  62.5
Vcells 1080765  8.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.010752| 0.0111230| 0.0228788| 0.0112475| 0.0114195| 1.160003|
|2  |colCumprods(X,rows,cols)  | 0.013707| 0.0141740| 0.0143960| 0.0143760| 0.0145110| 0.016898|
|3  |colCumprods(X[rows,cols]) | 0.032374| 0.0326155| 0.0332508| 0.0327370| 0.0330075| 0.059323|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.274833| 1.274296| 0.6292287| 1.278151| 1.270721| 0.0145672|
|3  |colCumprods(X[rows,cols]) | 3.010975| 2.932257| 1.4533414| 2.910602| 2.890451| 0.0511404|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.011178| 0.011790| 0.0124459| 0.0121075| 0.0123860| 0.031371|
|2  |rowCumprods(X,cols,rows)  | 0.016952| 0.017510| 0.0181803| 0.0180260| 0.0183660| 0.033463|
|3  |rowCumprods(X[cols,rows]) | 0.029493| 0.030927| 0.0438398| 0.0316495| 0.0327525| 1.192727|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.516550| 1.485157| 1.460741| 1.488829| 1.482803|  1.066686|
|3  |rowCumprods(X[cols,rows]) | 2.638486| 2.623155| 3.522419| 2.614041| 2.644316| 38.020050|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|      max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colCumprods_X_S | 10.752| 11.123| 22.87885| 11.2475| 11.4195| 1160.003|
|2  |rowCumprods_X_S | 11.178| 11.790| 12.44593| 12.1075| 12.3860|   31.371|


|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.039621| 1.059966| 0.5439928| 1.076461| 1.084636| 0.0270439|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612578 32.8    1168576 62.5  1168576  62.5
Vcells 1070705  8.2    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612572 32.8    1168576 62.5  1168576  62.5
Vcells 1080788  8.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.008564| 0.0090180| 0.0092765| 0.0091730| 0.0093790| 0.014873|
|2  |colCumprods(X,rows,cols)  | 0.014361| 0.0146385| 0.0264797| 0.0147965| 0.0149600| 1.178545|
|3  |colCumprods(X[rows,cols]) | 0.026635| 0.0274535| 0.0282420| 0.0278180| 0.0284085| 0.055356|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X,rows,cols)  | 1.676903| 1.623253| 2.854480| 1.613049| 1.595053| 79.240570|
|3  |colCumprods(X[rows,cols]) | 3.110112| 3.044300| 3.044453| 3.032596| 3.028948|  3.721912|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.006993| 0.0074425| 0.0077974| 0.007588| 0.0077710| 0.016161|
|2  |rowCumprods(X,cols,rows)  | 0.012155| 0.0125600| 0.0129082| 0.012756| 0.0128915| 0.020810|
|3  |rowCumprods(X[cols,rows]) | 0.028404| 0.0288285| 0.0410745| 0.029021| 0.0292880| 1.185404|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.738167| 1.687605| 1.655455| 1.681075| 1.658924|  1.287668|
|3  |rowCumprods(X[cols,rows]) | 4.061776| 3.873497| 5.267746| 3.824591| 3.768884| 73.349669|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCumprods_X_S | 6.993| 7.4425| 7.79736|  7.588| 7.771| 16.161|
|1  |colCumprods_X_S | 8.564| 9.0180| 9.27654|  9.173| 9.379| 14.873|


|   |expr            |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.224653| 1.21169| 1.189703| 1.208882| 1.206923| 0.920302|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612615 32.8    1168576 62.5  1168576  62.5
Vcells 1116046  8.6    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612609 32.8    1168576 62.5  1168576  62.5
Vcells 1216129  9.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.067095| 0.0680155| 0.1059362| 0.0686470| 0.0702910| 1.276861|
|2  |colCumprods(X,rows,cols)  | 0.098784| 0.0994750| 0.1503627| 0.1000465| 0.1026440| 1.324868|
|3  |colCumprods(X[rows,cols]) | 0.231541| 0.2394145| 0.3285421| 0.2445110| 0.2502715| 1.489925|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.472301| 1.462534| 1.419370| 1.457405| 1.460272| 1.037598|
|3  |colCumprods(X[rows,cols]) | 3.450943| 3.519999| 3.101319| 3.561860| 3.560506| 1.166866|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.046439| 0.0483750| 0.1003720| 0.050120| 0.0529940| 1.329434|
|2  |rowCumprods(X,cols,rows)  | 0.092951| 0.0939225| 0.1475738| 0.096270| 0.0981905| 1.370794|
|3  |rowCumprods(X[cols,rows]) | 0.222588| 0.2323635| 0.3178590| 0.238039| 0.2550495| 1.629180|


|   |expr                      |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 2.001572| 1.94155| 1.470269| 1.920790| 1.852861| 1.031111|
|3  |rowCumprods(X[cols,rows]) | 4.793126| 4.80338| 3.166809| 4.749382| 4.812800| 1.225469|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean| median|     uq|      max|
|:--|:---------------|------:|-------:|--------:|------:|------:|--------:|
|2  |rowCumprods_X_S | 46.439| 48.3750| 100.3720| 50.120| 52.994| 1329.434|
|1  |colCumprods_X_S | 67.095| 68.0155| 105.9362| 68.647| 70.291| 1276.861|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods_X_S | 1.444799| 1.406005| 1.055436| 1.369653| 1.326395| 0.9604546|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612650 32.8    1168576 62.5  1168576  62.5
Vcells 1116069  8.6    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612644 32.8    1168576 62.5  1168576  62.5
Vcells 1216152  9.3    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colCumprods_X_S           | 0.091922| 0.0930415| 0.1657128| 0.095025| 0.1005235|  1.293370|
|2  |colCumprods(X,rows,cols)  | 0.114394| 0.1155370| 0.1334368| 0.118368| 0.1253675|  1.301253|
|3  |colCumprods(X[rows,cols]) | 0.266601| 0.2683110| 0.7580535| 0.276445| 0.2912480| 42.163367|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X,rows,cols)  | 1.244468| 1.241779| 0.805229| 1.245651| 1.247146|  1.006095|
|3  |colCumprods(X[rows,cols]) | 2.900296| 2.883778| 4.574501| 2.909182| 2.897313| 32.599617|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.072460| 0.074211| 0.1384813| 0.0758710| 0.0816240| 1.291555|
|2  |rowCumprods(X,cols,rows)  | 0.119298| 0.121224| 0.1853448| 0.1223025| 0.1254255| 1.348621|
|3  |rowCumprods(X[cols,rows]) | 0.244085| 0.249091| 0.3034822| 0.2536270| 0.2604160| 1.446072|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.646398| 1.633504| 1.338410| 1.611979| 1.536625| 1.044184|
|3  |rowCumprods(X[cols,rows]) | 3.368548| 3.356524| 2.191504| 3.342872| 3.190434| 1.119636|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean| median|       uq|      max|
|:--|:---------------|------:|-------:|--------:|------:|--------:|--------:|
|2  |rowCumprods_X_S | 72.460| 74.2110| 138.4813| 75.871|  81.6240| 1291.555|
|1  |colCumprods_X_S | 91.922| 93.0415| 165.7128| 95.025| 100.5235| 1293.370|


|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.26859| 1.253743| 1.196644| 1.252455| 1.231543| 1.001405|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x100,benchmark.png)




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
Total processing time was 7.99 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumprods_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:09:56 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



