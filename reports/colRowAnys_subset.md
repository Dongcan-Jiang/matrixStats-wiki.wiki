





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks  on subsetted computation

This report benchmark the performance of colAnys() and rowAnys() on subsetted computation.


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
> data <- rmatrices(mode = "logical")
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
Ncells 606729 32.5    1168576 62.5  1168576  62.5
Vcells 938939  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606288 32.4    1168576 62.5  1168576  62.5
Vcells 938205  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.002974| 0.0032545| 0.0037652| 0.0034005| 0.0035345| 0.028924|
|2  |colAnys(X,rows,cols)  | 0.003464| 0.0036840| 0.0039189| 0.0038100| 0.0039915| 0.009127|
|3  |colAnys(X[rows,cols]) | 0.004556| 0.0048350| 0.0051436| 0.0050380| 0.0052140| 0.013259|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(X,rows,cols)  | 1.164761| 1.131971| 1.040815| 1.120424| 1.129297| 0.3155511|
|3  |colAnys(X[rows,cols]) | 1.531943| 1.485635| 1.366058| 1.481547| 1.475173| 0.4584082|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnys_X_S           | 0.003055| 0.0033085| 0.0036578| 0.003436| 0.003615| 0.023077|
|2  |rowAnys(X,cols,rows)  | 0.003563| 0.0038180| 0.0040452| 0.003969| 0.004244| 0.005889|
|3  |rowAnys(X[cols,rows]) | 0.004811| 0.0050780| 0.0052799| 0.005194| 0.005401| 0.009411|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.166285| 1.153997| 1.105902| 1.155122| 1.173997| 0.2551891|
|3  |rowAnys(X[cols,rows]) | 1.574795| 1.534835| 1.443467| 1.511641| 1.494053| 0.4078086|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x10 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,10x10,benchmark.png)
![](figures/rowAnys_X_S,10x10,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnys_X_S | 2.974| 3.2545| 3.76525| 3.4005| 3.5345| 28.924|
|2  |rowAnys_X_S | 3.055| 3.3085| 3.65781| 3.4360| 3.6150| 23.077|


|   |expr        |      min|       lq|      mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnys_X_S | 1.027236| 1.016592| 0.9714654| 1.01044| 1.022776| 0.7978495|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606355 32.4    1168576 62.5  1168576  62.5
Vcells 941839  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606349 32.4    1168576 62.5  1168576  62.5
Vcells 946922  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.003389| 0.0037120| 0.0039191| 0.0038635| 0.0040900| 0.006051|
|2  |colAnys(X,rows,cols)  | 0.004112| 0.0045245| 0.0049599| 0.0046490| 0.0048750| 0.028421|
|3  |colAnys(X[rows,cols]) | 0.019203| 0.0196875| 0.0200158| 0.0199065| 0.0201555| 0.026615|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(X,rows,cols)  | 1.213337| 1.218885| 1.265556| 1.203313| 1.191931| 4.696910|
|3  |colAnys(X[rows,cols]) | 5.666273| 5.303745| 5.107192| 5.152452| 4.927995| 4.398447|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.007920| 0.0082345| 0.0084184| 0.008399| 0.0085810| 0.009586|
|2  |rowAnys(X,cols,rows)  | 0.008588| 0.0089350| 0.0091646| 0.009125| 0.0093235| 0.012266|
|3  |rowAnys(X[cols,rows]) | 0.023885| 0.0242035| 0.0248770| 0.024417| 0.0247850| 0.053248|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(X,cols,rows)  | 1.084343| 1.085069| 1.088637| 1.086439| 1.086528| 1.279574|
|3  |rowAnys(X[cols,rows]) | 3.015783| 2.939280| 2.955064| 2.907132| 2.888358| 5.554767|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x100 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,100x100,benchmark.png)
![](figures/rowAnys_X_S,100x100,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|   max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colAnys_X_S | 3.389| 3.7120| 3.91914| 3.8635| 4.090| 6.051|
|2  |rowAnys_X_S | 7.920| 8.2345| 8.41843| 8.3990| 8.581| 9.586|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 2.336973| 2.218346| 2.14803| 2.173936| 2.098044| 1.584201|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606389 32.4    1168576 62.5  1168576  62.5
Vcells 942616  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606383 32.4    1168576 62.5  1168576  62.5
Vcells 947699  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys_X_S           | 0.002704| 0.0030210| 0.0032257| 0.003244| 0.0033520| 0.004482|
|2  |colAnys(X,rows,cols)  | 0.004193| 0.0045000| 0.0047380| 0.004728| 0.0049055| 0.007677|
|3  |colAnys(X[rows,cols]) | 0.023125| 0.0235425| 0.0241399| 0.023741| 0.0240190| 0.052384|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnys(X,rows,cols)  | 1.550666| 1.489573| 1.468858| 1.457460| 1.463455|  1.712851|
|3  |colAnys(X[rows,cols]) | 8.552145| 7.792949| 7.483673| 7.318434| 7.165573| 11.687639|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.007982| 0.008333| 0.0087693| 0.008469| 0.0086265| 0.029456|
|2  |rowAnys(X,cols,rows)  | 0.009401| 0.009657| 0.0099509| 0.009866| 0.0101615| 0.014184|
|3  |rowAnys(X[cols,rows]) | 0.023860| 0.024242| 0.0248680| 0.024500| 0.0248370| 0.035425|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.177775| 1.158886| 1.134746| 1.164954| 1.177940| 0.4815318|
|3  |rowAnys(X[cols,rows]) | 2.989226| 2.909156| 2.835805| 2.892904| 2.879151| 1.2026412|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x10 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,1000x10,benchmark.png)
![](figures/rowAnys_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|1  |colAnys_X_S | 2.704| 3.021| 3.22567|  3.244| 3.3520|  4.482|
|2  |rowAnys_X_S | 7.982| 8.333| 8.76929|  8.469| 8.6265| 29.456|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 2.951923| 2.758358| 2.718595| 2.610666| 2.573538| 6.572066|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606424 32.4    1168576 62.5  1168576  62.5
Vcells 943302  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606418 32.4    1168576 62.5  1168576  62.5
Vcells 948385  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colAnys_X_S           | 0.005600| 0.006037| 0.0062770| 0.006206| 0.0063975| 0.010536|
|2  |colAnys(X,rows,cols)  | 0.009146| 0.009419| 0.0097379| 0.009597| 0.0097995| 0.017313|
|3  |colAnys(X[rows,cols]) | 0.021444| 0.021900| 0.0225150| 0.022100| 0.0223225| 0.055273|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(X,rows,cols)  | 1.633214| 1.560212| 1.551364| 1.546407| 1.531770| 1.643223|
|3  |colAnys(X[rows,cols]) | 3.829286| 3.627630| 3.586892| 3.561070| 3.489254| 5.246109|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.011097| 0.0123150| 0.0131737| 0.0129945| 0.0135495| 0.021049|
|2  |rowAnys(X,cols,rows)  | 0.017367| 0.0193650| 0.0199528| 0.0200910| 0.0204815| 0.024766|
|3  |rowAnys(X[cols,rows]) | 0.032041| 0.0345855| 0.0358478| 0.0351610| 0.0361005| 0.072679|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(X,cols,rows)  | 1.565018| 1.572473| 1.514594| 1.546116| 1.511606| 1.176588|
|3  |rowAnys(X[cols,rows]) | 2.887357| 2.808404| 2.721162| 2.705837| 2.664342| 3.452848|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x1000 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,10x1000,benchmark.png)
![](figures/rowAnys_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys_X_S |  5.600|  6.037|  6.27701|  6.2060|  6.3975| 10.536|
|2  |rowAnys_X_S | 11.097| 12.315| 13.17372| 12.9945| 13.5495| 21.049|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 1.981607| 2.039921| 2.098725| 2.093861| 2.117937| 1.997817|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606461 32.4    1168576 62.5  1168576  62.5
Vcells 965850  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  606455 32.4    1168576 62.5  1168576  62.5
Vcells 1015933  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.006013| 0.0066695| 0.0072111| 0.0073015| 0.0075205| 0.016299|
|2  |colAnys(X,rows,cols)  | 0.009769| 0.0104130| 0.0114020| 0.0107045| 0.0111505| 0.057024|
|3  |colAnys(X[rows,cols]) | 0.177155| 0.1783720| 0.1976946| 0.1792560| 0.1969835| 1.410829|


|   |expr                  |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colAnys(X,rows,cols)  |  1.624647|  1.561287|  1.581163|  1.466069|  1.482681|  3.49862|
|3  |colAnys(X[rows,cols]) | 29.461999| 26.744434| 27.415242| 24.550572| 26.192873| 86.55924|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.048073| 0.0488685| 0.0501694| 0.0493340| 0.0498630| 0.098965|
|2  |rowAnys(X,cols,rows)  | 0.054240| 0.0564775| 0.0572568| 0.0571535| 0.0578230| 0.064645|
|3  |rowAnys(X[cols,rows]) | 0.205686| 0.2090570| 0.2235804| 0.2097020| 0.2105335| 1.433940|


|   |expr                  |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.128284| 1.155704| 1.141268| 1.158501| 1.159637|  0.6532107|
|3  |rowAnys(X[cols,rows]) | 4.278618| 4.277950| 4.456504| 4.250659| 4.222239| 14.4893649|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x1000 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,100x1000,benchmark.png)
![](figures/rowAnys_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys_X_S |  6.013|  6.6695|  7.21112|  7.3015|  7.5205| 16.299|
|2  |rowAnys_X_S | 48.073| 48.8685| 50.16945| 49.3340| 49.8630| 98.965|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 7.994845| 7.327161| 6.957234| 6.756694| 6.630277| 6.071845|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606496 32.4    1168576 62.5  1168576  62.5
Vcells 966398  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  606490 32.4    1168576 62.5  1168576  62.5
Vcells 1016481  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.003304| 0.003842| 0.0043372| 0.0040990| 0.0044325| 0.024400|
|2  |colAnys(X,rows,cols)  | 0.005128| 0.005590| 0.0059623| 0.0058720| 0.0061140| 0.013381|
|3  |colAnys(X[rows,cols]) | 0.161160| 0.164373| 0.1785673| 0.1646555| 0.1650745| 1.407191|


|   |expr                  |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnys_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |colAnys(X,rows,cols)  |  1.552058|  1.454971|  1.374696|  1.432545|  1.379357|  0.5484016|
|3  |colAnys(X[rows,cols]) | 48.777240| 42.783186| 41.171106| 40.169675| 37.241850| 57.6717623|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys_X_S           | 0.048999| 0.0494045| 0.0497124| 0.0496240| 0.049882| 0.053256|
|2  |rowAnys(X,cols,rows)  | 0.050849| 0.0515190| 0.0520792| 0.0518290| 0.052021| 0.078798|
|3  |rowAnys(X[cols,rows]) | 0.221267| 0.2225400| 0.2364980| 0.2231735| 0.223888| 1.445813|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnys(X,cols,rows)  | 1.037756| 1.042800| 1.047609| 1.044434| 1.042881|  1.479608|
|3  |rowAnys(X[cols,rows]) | 4.515745| 4.504448| 4.757322| 4.497290| 4.488353| 27.148359|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x100 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,1000x100,benchmark.png)
![](figures/rowAnys_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAnys_X_S |  3.304|  3.8420|  4.33720|  4.099|  4.4325| 24.400|
|2  |rowAnys_X_S | 48.999| 49.4045| 49.71243| 49.624| 49.8820| 53.256|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys_X_S | 14.83021| 12.85906| 11.46187| 12.10637| 11.25369| 2.182623|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,1000x100,benchmark.png)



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
Total processing time was 3.93 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnys_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:38:42 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



