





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
Ncells 606659 32.4    1168576 62.5  1168576  62.5
Vcells 938825  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606218 32.4    1168576 62.5  1168576  62.5
Vcells 938091  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys_X_S           | 0.002880| 0.0030820| 0.0035287| 0.003255| 0.0034255| 0.026670|
|2  |colAnys(X,rows,cols)  | 0.003309| 0.0034985| 0.0036825| 0.003645| 0.0037975| 0.005293|
|3  |colAnys(X[rows,cols]) | 0.004325| 0.0046605| 0.0048497| 0.004756| 0.0049795| 0.008014|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(X,rows,cols)  | 1.148958| 1.135139| 1.043586| 1.119816| 1.108597| 0.1984627|
|3  |colAnys(X[rows,cols]) | 1.501736| 1.512167| 1.374362| 1.461137| 1.453656| 0.3004874|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.003110| 0.0032570| 0.0035746| 0.0033390| 0.0034945| 0.022914|
|2  |rowAnys(X,cols,rows)  | 0.003420| 0.0036115| 0.0037998| 0.0037600| 0.0038895| 0.005854|
|3  |rowAnys(X[cols,rows]) | 0.004482| 0.0046955| 0.0049099| 0.0048715| 0.0050225| 0.008321|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.099679| 1.108842| 1.062997| 1.126086| 1.113035| 0.2554770|
|3  |rowAnys(X[cols,rows]) | 1.441158| 1.441664| 1.373554| 1.458970| 1.437258| 0.3631404|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x10 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,10x10,benchmark.png)
![](figures/rowAnys_X_S,10x10,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |  min|    lq|    mean| median|     uq|    max|
|:--|:-----------|----:|-----:|-------:|------:|------:|------:|
|1  |colAnys_X_S | 2.88| 3.082| 3.52870|  3.255| 3.4255| 26.670|
|2  |rowAnys_X_S | 3.11| 3.257| 3.57461|  3.339| 3.4945| 22.914|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys_X_S | 1.079861| 1.056781| 1.013011| 1.025807| 1.020143| 0.8591676|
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
Ncells 606285 32.4    1168576 62.5  1168576  62.5
Vcells 941725  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606279 32.4    1168576 62.5  1168576  62.5
Vcells 946808  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys_X_S           | 0.003415| 0.0038075| 0.0039536| 0.003904| 0.0041010| 0.005516|
|2  |colAnys(X,rows,cols)  | 0.004097| 0.0045420| 0.0049190| 0.004714| 0.0048645| 0.025923|
|3  |colAnys(X[rows,cols]) | 0.019494| 0.0199415| 0.0202312| 0.020082| 0.0202465| 0.028219|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(X,rows,cols)  | 1.199707| 1.192909| 1.244162| 1.207480| 1.186174| 4.699601|
|3  |colAnys(X[rows,cols]) | 5.708346| 5.237426| 5.117120| 5.143955| 4.936967| 5.115845|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.007885| 0.0082995| 0.0089591| 0.008424| 0.0085980| 0.034518|
|2  |rowAnys(X,cols,rows)  | 0.008692| 0.0090295| 0.0092312| 0.009164| 0.0093510| 0.012109|
|3  |rowAnys(X[cols,rows]) | 0.023815| 0.0242320| 0.0250354| 0.024398| 0.0247815| 0.050935|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.102346| 1.087957| 1.030372| 1.087844| 1.087579| 0.3508025|
|3  |rowAnys(X[cols,rows]) | 3.020292| 2.919694| 2.794414| 2.896249| 2.882240| 1.4756069|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x100 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,100x100,benchmark.png)
![](figures/rowAnys_X_S,100x100,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnys_X_S | 3.415| 3.8075| 3.95364|  3.904| 4.101|  5.516|
|2  |rowAnys_X_S | 7.885| 8.2995| 8.95908|  8.424| 8.598| 34.518|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 2.308931| 2.179777| 2.266033| 2.157787| 2.096562| 6.257796|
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
Ncells 606319 32.4    1168576 62.5  1168576  62.5
Vcells 942491  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606313 32.4    1168576 62.5  1168576  62.5
Vcells 947574  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.002810| 0.0030585| 0.0032562| 0.0032060| 0.0033005| 0.007939|
|2  |colAnys(X,rows,cols)  | 0.004163| 0.0044010| 0.0046696| 0.0046405| 0.0048570| 0.007556|
|3  |colAnys(X[rows,cols]) | 0.023119| 0.0234205| 0.0238420| 0.0235605| 0.0237885| 0.048105|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(X,rows,cols)  | 1.481495| 1.438941| 1.434031| 1.447442| 1.471595| 0.9517571|
|3  |colAnys(X[rows,cols]) | 8.227402| 7.657512| 7.321933| 7.348877| 7.207544| 6.0593274|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.008206| 0.0084770| 0.0088194| 0.0086380| 0.0087745| 0.027966|
|2  |rowAnys(X,cols,rows)  | 0.009947| 0.0102365| 0.0104360| 0.0104035| 0.0105565| 0.013764|
|3  |rowAnys(X[cols,rows]) | 0.024044| 0.0243000| 0.0246659| 0.0244325| 0.0246210| 0.032339|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.212162| 1.207562| 1.183303| 1.204388| 1.203089| 0.4921691|
|3  |rowAnys(X[cols,rows]) | 2.930051| 2.866580| 2.796791| 2.828490| 2.805972| 1.1563684|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x10 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,1000x10,benchmark.png)
![](figures/rowAnys_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnys_X_S | 2.810| 3.0585| 3.25624|  3.206| 3.3005|  7.939|
|2  |rowAnys_X_S | 8.206| 8.4770| 8.81935|  8.638| 8.7745| 27.966|


|   |expr        |      min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colAnys_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnys_X_S | 2.920285| 2.77162| 2.708446| 2.694323| 2.658537| 3.52261|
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
Ncells 606354 32.4    1168576 62.5  1168576  62.5
Vcells 943182  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606348 32.4    1168576 62.5  1168576  62.5
Vcells 948265  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.005832| 0.0064240| 0.0066246| 0.0065970| 0.0067470| 0.010529|
|2  |colAnys(X,rows,cols)  | 0.009934| 0.0114875| 0.0117825| 0.0117005| 0.0120130| 0.017260|
|3  |colAnys(X[rows,cols]) | 0.021440| 0.0234135| 0.0239197| 0.0236480| 0.0238785| 0.051754|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnys(X,rows,cols)  | 1.703361| 1.788216| 1.778585| 1.773609| 1.780495| 1.639282|
|3  |colAnys(X[rows,cols]) | 3.676269| 3.644692| 3.610719| 3.584660| 3.539128| 4.915377|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.010821| 0.011400| 0.0126172| 0.0117705| 0.0122670| 0.029042|
|2  |rowAnys(X,cols,rows)  | 0.013468| 0.014068| 0.0146996| 0.0145100| 0.0149965| 0.023336|
|3  |rowAnys(X[cols,rows]) | 0.031052| 0.031692| 0.0332437| 0.0322845| 0.0337990| 0.062827|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys(X,cols,rows)  | 1.244617| 1.234035| 1.165043| 1.232743| 1.222508| 0.8035259|
|3  |rowAnys(X[cols,rows]) | 2.869605| 2.780000| 2.634789| 2.742832| 2.755278| 2.1633152|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 10x1000 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,10x1000,benchmark.png)
![](figures/rowAnys_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|------:|------:|
|1  |colAnys_X_S |  5.832|  6.424|  6.62463|  6.5970|  6.747| 10.529|
|2  |rowAnys_X_S | 10.821| 11.400| 12.61722| 11.7705| 12.267| 29.042|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 1.855453| 1.774595| 1.904592| 1.78422| 1.818141| 2.758287|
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
Ncells 606391 32.4    1168576 62.5  1168576  62.5
Vcells 965725  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  606385 32.4    1168576 62.5  1168576  62.5
Vcells 1015808  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.006404| 0.0072050| 0.0077449| 0.0074835| 0.0077895| 0.017535|
|2  |colAnys(X,rows,cols)  | 0.010949| 0.0123010| 0.0141333| 0.0131330| 0.0138460| 0.056014|
|3  |colAnys(X[rows,cols]) | 0.168565| 0.1694315| 0.1843332| 0.1699950| 0.1737785| 1.348268|


|   |expr                  |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colAnys(X,rows,cols)  |  1.709713|  1.707287|  1.824851|  1.754927|  1.777521|  3.194411|
|3  |colAnys(X[rows,cols]) | 26.321830| 23.515822| 23.800498| 22.715975| 22.309327| 76.890106|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.047929| 0.0485820| 0.0495548| 0.0490675| 0.0499675| 0.076527|
|2  |rowAnys(X,cols,rows)  | 0.050735| 0.0521475| 0.0536816| 0.0527455| 0.0535740| 0.094237|
|3  |rowAnys(X[cols,rows]) | 0.196919| 0.1983070| 0.2146300| 0.1991065| 0.2043050| 1.389007|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnys(X,cols,rows)  | 1.058545| 1.073391| 1.083279| 1.074958| 1.072177|  1.231422|
|3  |rowAnys(X[cols,rows]) | 4.108556| 4.081903| 4.331169| 4.057808| 4.088758| 18.150548|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 100x1000 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,100x1000,benchmark.png)
![](figures/rowAnys_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys_X_S |  6.404|  7.205|  7.74493|  7.4835|  7.7895| 17.535|
|2  |rowAnys_X_S | 47.929| 48.582| 49.55476| 49.0675| 49.9675| 76.527|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys_X_S | 7.484229| 6.742818| 6.398348| 6.556758| 6.414725| 4.364243|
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
Ncells 606426 32.4    1168576 62.5  1168576  62.5
Vcells 966273  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys_X_S = colAnys(X_S), `colAnys(X,rows,cols)` = colAnys(X, rows = rows, 
+     cols = cols), `colAnys(X[rows,cols])` = colAnys(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  606420 32.4    1168576 62.5  1168576  62.5
Vcells 1016356  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys_X_S = rowAnys(X_S), `rowAnys(X,cols,rows)` = rowAnys(X, rows = cols, 
+     cols = rows), `rowAnys(X[cols,rows])` = rowAnys(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys_X_S           | 0.003521| 0.0039245| 0.0044140| 0.0041050| 0.0043170| 0.024069|
|2  |colAnys(X,rows,cols)  | 0.005174| 0.0056285| 0.0059296| 0.0058715| 0.0060875| 0.011752|
|3  |colAnys(X[rows,cols]) | 0.153782| 0.1541900| 0.1686696| 0.1545095| 0.1584810| 1.299620|


|   |expr                  |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnys_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |colAnys(X,rows,cols)  |  1.469469|  1.434195|  1.343367|  1.430329|  1.410123|  0.4882629|
|3  |colAnys(X[rows,cols]) | 43.675660| 39.289081| 38.212759| 37.639342| 36.710910| 53.9955960|
_Table: Benchmarking of rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys_X_S           | 0.049250| 0.049561| 0.0506768| 0.0498395| 0.0508125| 0.077923|
|2  |rowAnys(X,cols,rows)  | 0.051045| 0.051549| 0.0533370| 0.0519955| 0.0529840| 0.089078|
|3  |rowAnys(X[cols,rows]) | 0.211881| 0.212853| 0.2285312| 0.2133780| 0.2185875| 1.391180|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnys(X,cols,rows)  | 1.036447| 1.040112| 1.052493| 1.043259| 1.042736|  1.143154|
|3  |rowAnys(X[cols,rows]) | 4.302152| 4.294768| 4.509579| 4.281303| 4.301845| 17.853265|
_Figure: Benchmarking of colAnys_X_S(), colAnys(X,rows,cols)() and colAnys(X[rows,cols])() on 1000x100 data  as well as rowAnys_X_S(), rowAnys(X,cols,rows)() and rowAnys(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys_X_S,1000x100,benchmark.png)
![](figures/rowAnys_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys_X_S |  3.521|  3.9245|  4.41396|  4.1050|  4.3170| 24.069|
|2  |rowAnys_X_S | 49.250| 49.5610| 50.67684| 49.8395| 50.8125| 77.923|


|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys_X_S |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys_X_S | 13.9875| 12.62862| 11.48104| 12.14117| 11.77033| 3.237484|
_Figure: Benchmarking of colAnys_X_S() and rowAnys_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_X_S_vs_rowAnys_X_S,1000x100,benchmark.png)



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
Total processing time was 3.78 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:08:01 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



