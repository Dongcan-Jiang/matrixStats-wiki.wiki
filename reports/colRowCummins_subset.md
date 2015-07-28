





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks on subsetted computation

This report benchmark the performance of colCummins() and rowCummins() on subsetted computation.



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
Ncells 611533 32.7    1168576 62.5  1168576  62.5
Vcells 944862  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610651 32.7    1168576 62.5  1168576  62.5
Vcells 942815  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.002443| 0.002686| 0.0030920| 0.0028295| 0.0030530| 0.024490|
|2  |colCummins(X,rows,cols)  | 0.002813| 0.003023| 0.0032581| 0.0031875| 0.0033905| 0.006806|
|3  |colCummins(X[rows,cols]) | 0.003545| 0.003878| 0.0041012| 0.0040190| 0.0042210| 0.006826|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.151453| 1.125465| 1.053713| 1.126524| 1.110547| 0.2779094|
|3  |colCummins(X[rows,cols]) | 1.451085| 1.443783| 1.326395| 1.420392| 1.382575| 0.2787260|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.002521| 0.0027500| 0.0031073| 0.0029275| 0.0030890| 0.020064|
|2  |rowCummins(X,cols,rows)  | 0.002923| 0.0031880| 0.0033784| 0.0032975| 0.0034785| 0.006105|
|3  |rowCummins(X[cols,rows]) | 0.003587| 0.0039595| 0.0041707| 0.0040910| 0.0042750| 0.007674|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.159461| 1.159273| 1.087223| 1.126388| 1.126093| 0.3042763|
|3  |rowCummins(X[cols,rows]) | 1.422848| 1.439818| 1.342211| 1.397438| 1.383943| 0.3824761|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x10,benchmark.png)
![](figures/rowCummins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colCummins_X_S | 2.443| 2.686| 3.09202| 2.8295| 3.053| 24.490|
|2  |rowCummins_X_S | 2.521| 2.750| 3.10732| 2.9275| 3.089| 20.064|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins_X_S | 1.031928| 1.023827| 1.004948| 1.034635| 1.011792| 0.8192732|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610718 32.7    1168576 62.5  1168576  62.5
Vcells 946449  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610712 32.7    1168576 62.5  1168576  62.5
Vcells 951532  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.014247| 0.0146285| 0.0155054| 0.0149125| 0.0167495| 0.021561|
|2  |colCummins(X,rows,cols)  | 0.015878| 0.0164375| 0.0177140| 0.0167210| 0.0188605| 0.040333|
|3  |colCummins(X[rows,cols]) | 0.030176| 0.0306470| 0.0323682| 0.0309055| 0.0347350| 0.036359|


|   |expr                     |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.11448| 1.123663| 1.142439| 1.121274| 1.126034| 1.870646|
|3  |colCummins(X[rows,cols]) | 2.11806| 2.095020| 2.087538| 2.072456| 2.073793| 1.686332|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 0.009463| 0.0099445| 0.0101858| 0.010135| 0.010340| 0.012280|
|2  |rowCummins(X,cols,rows)  | 0.016862| 0.0171515| 0.0174486| 0.017282| 0.017509| 0.021767|
|3  |rowCummins(X[cols,rows]) | 0.025396| 0.0259980| 0.0267505| 0.026265| 0.026549| 0.052018|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.781887| 1.724722| 1.713044| 1.705180| 1.693327| 1.772557|
|3  |rowCummins(X[cols,rows]) | 2.683715| 2.614309| 2.626267| 2.591515| 2.567601| 4.235994|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x100,benchmark.png)
![](figures/rowCummins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S |  9.463|  9.9445| 10.18575| 10.1350| 10.3400| 12.280|
|1  |colCummins_X_S | 14.247| 14.6285| 15.50544| 14.9125| 16.7495| 21.561|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.505548| 1.471014| 1.522268| 1.471386| 1.619874| 1.755782|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610752 32.7    1168576 62.5  1168576  62.5
Vcells 947215  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610746 32.7    1168576 62.5  1168576  62.5
Vcells 952298  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.014823| 0.0152575| 0.0154582| 0.0154270| 0.0155995| 0.016628|
|2  |colCummins(X,rows,cols)  | 0.016427| 0.0171470| 0.0172875| 0.0172740| 0.0174115| 0.019982|
|3  |colCummins(X[rows,cols]) | 0.035000| 0.0354180| 0.0358900| 0.0355905| 0.0357775| 0.058580|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.108210| 1.123841| 1.118339| 1.119725| 1.116158| 1.201708|
|3  |colCummins(X[rows,cols]) | 2.361195| 2.321350| 2.321747| 2.307027| 2.293503| 3.522973|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins_X_S           | 0.011569| 0.0118745| 0.0123822| 0.0120430| 0.012325| 0.031319|
|2  |rowCummins(X,cols,rows)  | 0.019630| 0.0199290| 0.0203011| 0.0201165| 0.020344| 0.032416|
|3  |rowCummins(X[cols,rows]) | 0.026875| 0.0273250| 0.0277483| 0.0276190| 0.027929| 0.031408|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.696776| 1.678302| 1.639542| 1.670389| 1.650629| 1.035027|
|3  |rowCummins(X[cols,rows]) | 2.323018| 2.301150| 2.240988| 2.293365| 2.266045| 1.002842|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x10,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S | 11.569| 11.8745| 12.38216| 12.043| 12.3250| 31.319|
|1  |colCummins_X_S | 14.823| 15.2575| 15.45820| 15.427| 15.5995| 16.628|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCummins_X_S | 1.281269| 1.284896| 1.248425| 1.280993| 1.26568| 0.5309237|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610787 32.7    1168576 62.5  1168576  62.5
Vcells 947907  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610781 32.7    1168576 62.5  1168576  62.5
Vcells 952990  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins_X_S           | 0.010982| 0.0114570| 0.0117134| 0.011673| 0.0118265| 0.014366|
|2  |colCummins(X,rows,cols)  | 0.016152| 0.0166035| 0.0167882| 0.016735| 0.0169660| 0.018162|
|3  |colCummins(X[rows,cols]) | 0.026664| 0.0271325| 0.0279138| 0.027435| 0.0277190| 0.055206|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.470770| 1.449201| 1.433242| 1.433650| 1.434575| 1.264235|
|3  |colCummins(X[rows,cols]) | 2.427973| 2.368203| 2.383055| 2.350296| 2.343804| 3.842823|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.008690| 0.0091070| 0.0094498| 0.0092810| 0.0094780| 0.018747|
|2  |rowCummins(X,cols,rows)  | 0.020704| 0.0212105| 0.0217236| 0.0215205| 0.0218465| 0.027144|
|3  |rowCummins(X[cols,rows]) | 0.028920| 0.0293415| 0.0300638| 0.0295130| 0.0297570| 0.054417|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 2.382509| 2.329033| 2.298853| 2.318770| 2.304969| 1.447912|
|3  |rowCummins(X[cols,rows]) | 3.327963| 3.221862| 3.181437| 3.179937| 3.139586| 2.902704|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|      uq|    max|
|:--|:--------------|------:|------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S |  8.690|  9.107|  9.44977|  9.281|  9.4780| 18.747|
|1  |colCummins_X_S | 10.982| 11.457| 11.71345| 11.673| 11.8265| 14.366|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.263751| 1.258043| 1.239549| 1.257731| 1.247784| 0.7663093|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610824 32.7    1168576 62.5  1168576  62.5
Vcells 970455  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610818 32.7    1168576 62.5  1168576  62.5
Vcells 1020538  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins_X_S           | 0.118258| 0.1188470| 0.1439766| 0.119114| 0.1195105| 1.314551|
|2  |colCummins(X,rows,cols)  | 0.135753| 0.1365820| 0.1510726| 0.136872| 0.1374215| 1.341225|
|3  |colCummins(X[rows,cols]) | 0.288938| 0.2902655| 0.3184682| 0.290872| 0.2922275| 1.490917|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.147939| 1.149226| 1.049286| 1.149084| 1.149870| 1.020291|
|3  |colCummins(X[rows,cols]) | 2.443285| 2.442346| 2.211944| 2.441963| 2.445204| 1.134164|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.061999| 0.0625515| 0.0758892| 0.0627500| 0.0631380| 1.323534|
|2  |rowCummins(X,cols,rows)  | 0.139966| 0.1407765| 0.1539723| 0.1412745| 0.1420385| 1.343180|
|3  |rowCummins(X[cols,rows]) | 0.219310| 0.2219695| 0.2615240| 0.2225140| 0.2229115| 1.432502|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 2.257553| 2.250570| 2.028910| 2.251387| 2.249652| 1.014844|
|3  |rowCummins(X[cols,rows]) | 3.537315| 3.548588| 3.446129| 3.546040| 3.530544| 1.082331|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins_X_S |  61.999|  62.5515|  75.8892|  62.750|  63.1380| 1323.534|
|1  |colCummins_X_S | 118.258| 118.8470| 143.9766| 119.114| 119.5105| 1314.551|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.907418| 1.899986| 1.897195| 1.898231| 1.892846| 0.9932129|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610850 32.7    1168576 62.5  1168576  62.5
Vcells 971091  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610853 32.7    1168576 62.5  1168576  62.5
Vcells 1021189  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.126477| 0.1270480| 0.1403306| 0.1272875| 0.1275665| 1.315211|
|2  |colCummins(X,rows,cols)  | 0.131656| 0.1323460| 0.1577922| 0.1325380| 0.1328645| 1.342478|
|3  |colCummins(X[rows,cols]) | 0.285510| 0.2875645| 0.3133442| 0.2878705| 0.2885315| 1.498360|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.040948| 1.041701| 1.124432| 1.041249| 1.041531| 1.020732|
|3  |colCummins(X[rows,cols]) | 2.257407| 2.263432| 2.232899| 2.261577| 2.261813| 1.139255|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins_X_S           | 0.071914| 0.0725260| 0.0860234| 0.0733810| 0.074932| 1.271665|
|2  |rowCummins(X,cols,rows)  | 0.129164| 0.1295610| 0.1579078| 0.1298875| 0.136213| 1.363322|
|3  |rowCummins(X[cols,rows]) | 0.243407| 0.2452985| 0.2756308| 0.2467565| 0.255478| 1.451345|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.796090| 1.786408| 1.835638| 1.770043| 1.817821| 1.072076|
|3  |rowCummins(X[cols,rows]) | 3.384696| 3.382215| 3.204139| 3.362676| 3.409465| 1.141295|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x100,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|      mean|   median|       uq|      max|
|:--|:--------------|-------:|-------:|---------:|--------:|--------:|--------:|
|2  |rowCummins_X_S |  71.914|  72.526|  86.02338|  73.3810|  74.9320| 1271.665|
|1  |colCummins_X_S | 126.477| 127.048| 140.33065| 127.2875| 127.5665| 1315.211|


|   |expr           |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCummins_X_S | 1.758726| 1.751758| 1.631308| 1.734611| 1.70243| 1.034243|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x100,benchmark.png)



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
Ncells  610909 32.7    1168576 62.5  1168576  62.5
Vcells 1062093  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610894 32.7    1168576 62.5  1168576  62.5
Vcells 1062261  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 0.002857| 0.0030515| 0.0033568| 0.003154| 0.003289| 0.021203|
|2  |colCummins(X,rows,cols)  | 0.003172| 0.0034425| 0.0036106| 0.003559| 0.003790| 0.005305|
|3  |colCummins(X[rows,cols]) | 0.004133| 0.0043570| 0.0045640| 0.004516| 0.004681| 0.007642|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.110256| 1.128134| 1.075621| 1.128408| 1.152326| 0.2502004|
|3  |colCummins(X[rows,cols]) | 1.446622| 1.427822| 1.359637| 1.431833| 1.423229| 0.3604207|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.002709| 0.0029430| 0.0032610| 0.0030535| 0.0032165| 0.021049|
|2  |rowCummins(X,cols,rows)  | 0.003160| 0.0033475| 0.0035327| 0.0035280| 0.0036555| 0.005325|
|3  |rowCummins(X[cols,rows]) | 0.003885| 0.0041675| 0.0043318| 0.0042815| 0.0044045| 0.008331|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.166482| 1.137445| 1.083331| 1.155395| 1.136484| 0.2529811|
|3  |rowCummins(X[cols,rows]) | 1.434109| 1.416072| 1.328366| 1.402162| 1.369346| 0.3957908|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x10,benchmark.png)
![](figures/rowCummins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCummins_X_S | 2.709| 2.9430| 3.26097| 3.0535| 3.2165| 21.049|
|1  |colCummins_X_S | 2.857| 3.0515| 3.35675| 3.1540| 3.2890| 21.203|


|   |expr           |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCummins_X_S | 1.054633| 1.036867| 1.029372| 1.032913| 1.02254| 1.007316|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610934 32.7    1168576 62.5  1168576  62.5
Vcells 1067918  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610928 32.7    1168576 62.5  1168576  62.5
Vcells 1078001  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.025114| 0.0254305| 0.0258247| 0.0256145| 0.0258010| 0.030386|
|2  |colCummins(X,rows,cols)  | 0.025897| 0.0262450| 0.0394381| 0.0263590| 0.0265730| 1.264927|
|3  |colCummins(X[rows,cols]) | 0.041552| 0.0419020| 0.0427767| 0.0421295| 0.0425385| 0.052978|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCummins(X,rows,cols)  | 1.031178| 1.032029| 1.527150| 1.029066| 1.029921| 41.62861|
|3  |colCummins(X[rows,cols]) | 1.654535| 1.647706| 1.656427| 1.644752| 1.648715|  1.74350|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.023856| 0.0241960| 0.0244365| 0.0243420| 0.0245370| 0.027291|
|2  |rowCummins(X,cols,rows)  | 0.034534| 0.0348325| 0.0352085| 0.0350535| 0.0351855| 0.041180|
|3  |rowCummins(X[cols,rows]) | 0.040425| 0.0407875| 0.0540050| 0.0410630| 0.0413215| 1.298553|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X,cols,rows)  | 1.447602| 1.439598| 1.440817| 1.440042| 1.433977|  1.508922|
|3  |rowCummins(X[cols,rows]) | 1.694542| 1.685712| 2.210018| 1.686920| 1.684049| 47.581730|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x100,benchmark.png)
![](figures/rowCummins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowCummins_X_S | 23.856| 24.1960| 24.43646| 24.3420| 24.537| 27.291|
|1  |colCummins_X_S | 25.114| 25.4305| 25.82466| 25.6145| 25.801| 30.386|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.052733| 1.051021| 1.056809| 1.052276| 1.051514| 1.113407|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610968 32.7    1168576 62.5  1168576  62.5
Vcells 1069200  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610962 32.7    1168576 62.5  1168576  62.5
Vcells 1079283  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.024630| 0.025071| 0.0253728| 0.0251940| 0.0253615| 0.033569|
|2  |colCummins(X,rows,cols)  | 0.026243| 0.026570| 0.0270497| 0.0267300| 0.0268755| 0.035415|
|3  |colCummins(X[rows,cols]) | 0.046234| 0.046624| 0.0597251| 0.0468175| 0.0473300| 1.275465|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCummins(X,rows,cols)  | 1.065489| 1.059790| 1.066090| 1.060967| 1.059697|  1.054991|
|3  |colCummins(X[rows,cols]) | 1.877142| 1.859679| 2.353902| 1.858280| 1.866215| 37.995323|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.027222| 0.0279780| 0.0412958| 0.0282370| 0.0284680| 1.297350|
|2  |rowCummins(X,cols,rows)  | 0.037535| 0.0388045| 0.0394175| 0.0389225| 0.0391275| 0.058040|
|3  |rowCummins(X[cols,rows]) | 0.047451| 0.0483860| 0.0490432| 0.0488405| 0.0492780| 0.059851|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.378848| 1.386965| 0.9545167| 1.378422| 1.374438| 0.0447373|
|3  |rowCummins(X[cols,rows]) | 1.743112| 1.729430| 1.1876084| 1.729663| 1.730996| 0.0461333|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x10,benchmark.png)
![](figures/rowCummins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|    mean| median|      uq|      max|
|:--|:--------------|------:|------:|-------:|------:|-------:|--------:|
|1  |colCummins_X_S | 24.630| 25.071| 25.3728| 25.194| 25.3615|   33.569|
|2  |rowCummins_X_S | 27.222| 27.978| 41.2958| 28.237| 28.4680| 1297.350|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCummins_X_S | 1.105238| 1.115951| 1.627562| 1.120783| 1.122489| 38.64726|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611003 32.7    1168576 62.5  1168576  62.5
Vcells 1069223  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610997 32.7    1168576 62.5  1168576  62.5
Vcells 1079306  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.026030| 0.0263845| 0.0389553| 0.0264955| 0.0267105| 1.250628|
|2  |colCummins(X,rows,cols)  | 0.027840| 0.0281525| 0.0284456| 0.0282875| 0.0285055| 0.030354|
|3  |colCummins(X[rows,cols]) | 0.044209| 0.0450565| 0.0458784| 0.0455085| 0.0458950| 0.074727|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.069535| 1.067009| 0.7302115| 1.067634| 1.067202| 0.0242710|
|3  |colCummins(X[rows,cols]) | 1.698387| 1.707688| 1.1777213| 1.717594| 1.718238| 0.0597516|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.023353| 0.0237445| 0.0240530| 0.0239870| 0.0241865| 0.026095|
|2  |rowCummins(X,cols,rows)  | 0.040900| 0.0415480| 0.0420314| 0.0417185| 0.0420150| 0.052793|
|3  |rowCummins(X[cols,rows]) | 0.045546| 0.0459690| 0.0595235| 0.0461015| 0.0464640| 1.326391|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X,cols,rows)  | 1.751381| 1.749795| 1.747448| 1.739213| 1.737126|  2.023108|
|3  |rowCummins(X[cols,rows]) | 1.950328| 1.935985| 2.474682| 1.921937| 1.921072| 50.829316|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x1000,benchmark.png)
![](figures/rowCummins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|      max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins_X_S | 23.353| 23.7445| 24.05299| 23.9870| 24.1865|   26.095|
|1  |colCummins_X_S | 26.030| 26.3845| 38.95526| 26.4955| 26.7105| 1250.628|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|1  |colCummins_X_S | 1.114632| 1.111184| 1.61956| 1.104577| 1.104356| 47.92596|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611040 32.7    1168576 62.5  1168576  62.5
Vcells 1114549  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611034 32.7    1168576 62.5  1168576  62.5
Vcells 1214632  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.227277| 0.2278385| 0.2426350| 0.2281035| 0.2290170| 1.419278|
|2  |colCummins(X,rows,cols)  | 0.230077| 0.2307445| 0.2951443| 0.2311180| 0.2323095| 1.439713|
|3  |colCummins(X[rows,cols]) | 0.411532| 0.4127430| 0.4904708| 0.4134045| 0.4177895| 1.633424|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.012320| 1.012755| 1.216413| 1.013216| 1.014377| 1.014398|
|3  |colCummins(X[rows,cols]) | 1.810707| 1.811559| 2.021435| 1.812355| 1.824273| 1.150884|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.209193| 0.2098575| 0.2251916| 0.2102875| 0.2158085| 1.412900|
|2  |rowCummins(X,cols,rows)  | 0.313008| 0.3137980| 0.3803798| 0.3148365| 0.3229785| 1.555906|
|3  |rowCummins(X[cols,rows]) | 0.395461| 0.3967460| 0.4778906| 0.3982715| 0.4082870| 1.645014|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.496264| 1.495291| 1.689138| 1.497172| 1.496598| 1.101214|
|3  |rowCummins(X[cols,rows]) | 1.890412| 1.890550| 2.122151| 1.893938| 1.891895| 1.164282|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x1000,benchmark.png)
![](figures/rowCummins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 209.193| 209.8575| 225.1916| 210.2875| 215.8085| 1412.900|
|1  |colCummins_X_S | 227.277| 227.8385| 242.6350| 228.1035| 229.0170| 1419.278|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.086447| 1.085682| 1.07746| 1.084722| 1.061205| 1.004514|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611075 32.7    1168576 62.5  1168576  62.5
Vcells 1114572  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611069 32.7    1168576 62.5  1168576  62.5
Vcells 1214655  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.223446| 0.2238695| 0.2489533| 0.2241880| 0.2247455| 1.427308|
|2  |colCummins(X,rows,cols)  | 0.225206| 0.2258430| 0.2651815| 0.2261435| 0.2270710| 1.439790|
|3  |colCummins(X[rows,cols]) | 0.409577| 0.4106000| 0.4858883| 0.4112920| 0.4131770| 1.639449|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.007877| 1.008815| 1.065186| 1.008723| 1.010347| 1.008745|
|3  |colCummins(X[rows,cols]) | 1.833002| 1.834104| 1.951725| 1.834585| 1.838422| 1.148630|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.213987| 0.2147540| 0.2518042| 0.2150040| 0.2155445| 1.414618|
|2  |rowCummins(X,cols,rows)  | 0.301515| 0.3021895| 0.3302118| 0.3025690| 0.3043095| 1.528151|
|3  |rowCummins(X[cols,rows]) | 0.398106| 0.4007980| 0.5001172| 0.4017355| 0.4033450| 1.654328|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.409034| 1.407143| 1.311383| 1.407272| 1.411817| 1.080257|
|3  |rowCummins(X[cols,rows]) | 1.860421| 1.866312| 1.986135| 1.868502| 1.871284| 1.169452|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x100,benchmark.png)
![](figures/rowCummins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins_X_S | 213.987| 214.7540| 251.8042| 215.004| 215.5445| 1414.618|
|1  |colCummins_X_S | 223.446| 223.8695| 248.9533| 224.188| 224.7455| 1427.308|


|   |expr           |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.044204| 1.042446| 0.9886778| 1.042715| 1.042687| 1.008971|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x100,benchmark.png)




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
Total processing time was 8.41 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCummins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:40:01 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



