





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks on subsetted computation

This report benchmark the performance of colMads() and rowMads() on subsetted computation.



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
Ncells 620271 33.2    1168576 62.5  1168576  62.5
Vcells 954219  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618972 33.1    1168576 62.5  1168576  62.5
Vcells 950899  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.004289| 0.0045895| 0.0051057| 0.0047385| 0.0049890| 0.031089|
|2  |colMads(X,rows,cols)  | 0.004798| 0.0051130| 0.0053431| 0.0053005| 0.0054745| 0.007509|
|3  |colMads(X[rows,cols]) | 0.005915| 0.0062625| 0.0064871| 0.0063840| 0.0066070| 0.009775|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.118676| 1.114065| 1.046489| 1.118603| 1.097314| 0.2415324|
|3  |colMads(X[rows,cols]) | 1.379109| 1.364528| 1.270559| 1.347262| 1.324313| 0.3144199|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.004050| 0.0042280| 0.0046355| 0.0043660| 0.0046070| 0.026793|
|2  |rowMads(X,cols,rows)  | 0.004345| 0.0046695| 0.0049041| 0.0048260| 0.0050395| 0.007278|
|3  |rowMads(X[cols,rows]) | 0.005361| 0.0056995| 0.0059582| 0.0058655| 0.0060665| 0.010117|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.072839| 1.104423| 1.057938| 1.105360| 1.093879| 0.2716381|
|3  |rowMads(X[cols,rows]) | 1.323704| 1.348037| 1.285338| 1.343449| 1.316801| 0.3775986|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x10,benchmark.png)
![](figures/rowMads_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowMads_X_S | 4.050| 4.2280| 4.63549| 4.3660| 4.607| 26.793|
|1  |colMads_X_S | 4.289| 4.5895| 5.10573| 4.7385| 4.989| 31.089|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colMads_X_S | 1.059012| 1.085501| 1.101443| 1.085318| 1.082917| 1.16034|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619039 33.1    1168576 62.5  1168576  62.5
Vcells 954533  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619033 33.1    1168576 62.5  1168576  62.5
Vcells 959616  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.245518| 0.2463910| 0.2472234| 0.2467365| 0.2472935| 0.264710|
|2  |colMads(X,rows,cols)  | 0.249508| 0.2502285| 0.2523406| 0.2507750| 0.2515020| 0.291668|
|3  |colMads(X[rows,cols]) | 0.261708| 0.2624815| 0.2640445| 0.2629575| 0.2636775| 0.300826|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.016251| 1.015575| 1.020699| 1.016368| 1.017018| 1.101840|
|3  |colMads(X[rows,cols]) | 1.065942| 1.065305| 1.068040| 1.065742| 1.066253| 1.136436|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.245803| 0.2465815| 0.2500040| 0.2471485| 0.2481915| 0.308902|
|2  |rowMads(X,cols,rows)  | 0.249765| 0.2505125| 0.2543310| 0.2509155| 0.2518925| 0.301877|
|3  |rowMads(X[cols,rows]) | 0.262000| 0.2626450| 0.2645761| 0.2632215| 0.2640385| 0.302131|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.016119| 1.015942| 1.017308| 1.015242| 1.014912| 0.9772582|
|3  |rowMads(X[cols,rows]) | 1.065894| 1.065145| 1.058288| 1.065034| 1.063850| 0.9780804|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x100,benchmark.png)
![](figures/rowMads_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 245.518| 246.3910| 247.2234| 246.7365| 247.2935| 264.710|
|2  |rowMads_X_S | 245.803| 246.5815| 250.0040| 247.1485| 248.1915| 308.902|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.001161| 1.000773| 1.011247| 1.00167| 1.003631| 1.166945|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619073 33.1    1168576 62.5  1168576  62.5
Vcells 955314  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619067 33.1    1168576 62.5  1168576  62.5
Vcells 960397  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.217846| 0.2186590| 0.2225257| 0.2191805| 0.2196925| 0.300508|
|2  |colMads(X,rows,cols)  | 0.222147| 0.2229525| 0.2252700| 0.2233800| 0.2239540| 0.254938|
|3  |colMads(X[rows,cols]) | 0.238380| 0.2394265| 0.2426700| 0.2399220| 0.2403580| 0.283238|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.019743| 1.019636| 1.012332| 1.019160| 1.019398| 0.8483568|
|3  |colMads(X[rows,cols]) | 1.094259| 1.094977| 1.090525| 1.094632| 1.094066| 0.9425306|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.218202| 0.2192420| 0.2305961| 0.2252295| 0.2389310| 0.366340|
|2  |rowMads(X,cols,rows)  | 0.222927| 0.2243640| 0.2377924| 0.2364685| 0.2445135| 0.308236|
|3  |rowMads(X[cols,rows]) | 0.234192| 0.2354535| 0.2463911| 0.2418540| 0.2566200| 0.295328|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.021654| 1.023362| 1.031207| 1.049900| 1.023365| 0.8413932|
|3  |rowMads(X[cols,rows]) | 1.073281| 1.073943| 1.068496| 1.073811| 1.074034| 0.8061582|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x10,benchmark.png)
![](figures/rowMads_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 217.846| 218.659| 222.5257| 219.1805| 219.6925| 300.508|
|2  |rowMads_X_S | 218.202| 219.242| 230.5961| 225.2295| 238.9310| 366.340|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMads_X_S | 1.001634| 1.002666| 1.036267| 1.027598| 1.08757| 1.219069|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619108 33.1    1168576 62.5  1168576  62.5
Vcells 956017  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619102 33.1    1168576 62.5  1168576  62.5
Vcells 961100  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.128470| 0.1291955| 0.1310387| 0.1300200| 0.1313815| 0.154476|
|2  |colMads(X,rows,cols)  | 0.133755| 0.1356125| 0.1372485| 0.1370385| 0.1385080| 0.145818|
|3  |colMads(X[rows,cols]) | 0.143627| 0.1451525| 0.1473798| 0.1460290| 0.1473740| 0.188429|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.041138| 1.049669| 1.047389| 1.053980| 1.054243| 0.9439525|
|3  |colMads(X[rows,cols]) | 1.117981| 1.123511| 1.124705| 1.123127| 1.121726| 1.2197947|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.127237| 0.1290305| 0.1304009| 0.1296310| 0.1308950| 0.156312|
|2  |rowMads(X,cols,rows)  | 0.132802| 0.1354105| 0.1375849| 0.1369730| 0.1388070| 0.159321|
|3  |rowMads(X[cols,rows]) | 0.147804| 0.1498300| 0.1517606| 0.1506045| 0.1520345| 0.186761|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.043737| 1.049446| 1.055091| 1.056638| 1.060445| 1.019250|
|3  |rowMads(X[cols,rows]) | 1.161643| 1.161198| 1.163801| 1.161794| 1.161500| 1.194796|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x1000,benchmark.png)
![](figures/rowMads_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowMads_X_S | 127.237| 129.0305| 130.4009| 129.631| 130.8950| 156.312|
|1  |colMads_X_S | 128.470| 129.1955| 131.0387| 130.020| 131.3815| 154.476|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads_X_S | 1.009691| 1.001279| 1.004891| 1.003001| 1.003717| 0.9882543|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619145 33.1    1168576 62.5  1168576  62.5
Vcells 978562  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619139 33.1    1168576 62.5  1168576  62.5
Vcells 1028645  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 2.509966| 2.514706| 2.564052| 2.516768| 2.537529| 2.933071|
|2  |colMads(X,rows,cols)  | 2.547365| 2.550408| 2.601305| 2.552109| 2.580464| 2.969752|
|3  |colMads(X[rows,cols]) | 2.681963| 2.684435| 2.767162| 2.689043| 2.806301| 4.082370|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.014900| 1.014197| 1.014529| 1.014042| 1.016920| 1.012506|
|3  |colMads(X[rows,cols]) | 1.068526| 1.067494| 1.079215| 1.068451| 1.105919| 1.391841|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 2.512321| 2.515983| 2.570103| 2.517648| 2.558571| 2.965206|
|2  |rowMads(X,cols,rows)  | 2.554916| 2.559312| 2.607121| 2.561155| 2.582334| 2.894183|
|3  |rowMads(X[cols,rows]) | 2.668757| 2.674396| 2.750638| 2.678097| 2.724212| 4.105639|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.016954| 1.017221| 1.014404| 1.017281| 1.009288| 0.9760479|
|3  |rowMads(X[cols,rows]) | 1.062267| 1.062963| 1.070244| 1.063730| 1.064739| 1.3846050|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x1000,benchmark.png)
![](figures/rowMads_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 2.509966| 2.514706| 2.564052| 2.516768| 2.537529| 2.933071|
|2  |rowMads_X_S | 2.512321| 2.515983| 2.570103| 2.517648| 2.558571| 2.965206|


|   |expr        |      min|       lq|    mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.000938| 1.000508| 1.00236| 1.00035| 1.008293| 1.010956|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619180 33.1    1168576 62.5  1168576  62.5
Vcells 979168  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619174 33.1    1168576 62.5  1168576  62.5
Vcells 1029251  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.981080| 1.983450| 2.001068| 1.985084| 1.987492| 2.449011|
|2  |colMads(X,rows,cols)  | 2.010473| 2.013590| 2.034148| 2.014975| 2.017924| 2.303413|
|3  |colMads(X[rows,cols]) | 2.139188| 2.142797| 2.172658| 2.143794| 2.146582| 3.511171|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.014837| 1.015196| 1.016531| 1.015057| 1.015311| 0.9405482|
|3  |colMads(X[rows,cols]) | 1.079809| 1.080339| 1.085749| 1.079951| 1.080046| 1.4337098|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.996118| 1.999874| 2.053581| 2.002431| 2.057587| 2.320652|
|2  |rowMads(X,cols,rows)  | 2.023041| 2.025871| 2.060164| 2.027039| 2.044541| 2.422096|
|3  |rowMads(X[cols,rows]) | 2.167025| 2.169588| 2.230833| 2.171689| 2.198396| 3.599506|


|   |expr                  |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.013488| 1.013000| 1.003206| 1.012289| 0.9936591| 1.043714|
|3  |rowMads(X[cols,rows]) | 1.085620| 1.084862| 1.086313| 1.084526| 1.0684335| 1.551075|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x100,benchmark.png)
![](figures/rowMads_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.981080| 1.983450| 2.001068| 1.985084| 1.987492| 2.449011|
|2  |rowMads_X_S | 1.996118| 1.999874| 2.053581| 2.002431| 2.057587| 2.320652|


|   |expr        |      min|      lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads_X_S | 1.007591| 1.00828| 1.026242| 1.008738| 1.035268| 0.9475874|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,1000x100,benchmark.png)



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
Ncells  619230 33.1    1168576 62.5  1168576  62.5
Vcells 1070138  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619215 33.1    1168576 62.5  1168576  62.5
Vcells 1070306  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.005580| 0.005896| 0.0063302| 0.0061070| 0.0062635| 0.027359|
|2  |colMads(X,rows,cols)  | 0.006052| 0.006424| 0.0066667| 0.0065925| 0.0068205| 0.008318|
|3  |colMads(X[rows,cols]) | 0.007088| 0.007431| 0.0079632| 0.0076075| 0.0078665| 0.017537|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.084588| 1.089552| 1.053154| 1.079499| 1.088928| 0.3040316|
|3  |colMads(X[rows,cols]) | 1.270251| 1.260346| 1.257957| 1.245702| 1.255927| 0.6409957|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.005583| 0.0058670| 0.0063093| 0.0059905| 0.0062690| 0.028400|
|2  |rowMads(X,cols,rows)  | 0.006059| 0.0063460| 0.0066244| 0.0065340| 0.0067345| 0.009153|
|3  |rowMads(X[cols,rows]) | 0.007097| 0.0074425| 0.0077003| 0.0076030| 0.0078460| 0.011166|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.085259| 1.081643| 1.049942| 1.090727| 1.074254| 0.3222887|
|3  |rowMads(X[cols,rows]) | 1.271180| 1.268536| 1.220471| 1.269176| 1.251555| 0.3931690|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x10,benchmark.png)
![](figures/rowMads_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowMads_X_S | 5.583| 5.867| 6.30932| 5.9905| 6.2690| 28.400|
|1  |colMads_X_S | 5.580| 5.896| 6.33024| 6.1070| 6.2635| 27.359|


|   |expr        |       min|       lq|     mean|   median|        uq|       max|
|:--|:-----------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMads_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMads_X_S | 0.9994627| 1.004943| 1.003316| 1.019448| 0.9991227| 0.9633451|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619255 33.1    1168576 62.5  1168576  62.5
Vcells 1075950  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619249 33.1    1168576 62.5  1168576  62.5
Vcells 1086033  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads_X_S           | 0.461818| 0.4623745| 0.4640387| 0.4627830| 0.463641| 0.489505|
|2  |colMads(X,rows,cols)  | 0.465440| 0.4662335| 0.4679714| 0.4665665| 0.467000| 0.514250|
|3  |colMads(X[rows,cols]) | 0.478388| 0.4790455| 0.4813064| 0.4795200| 0.480537| 0.517431|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.007843| 1.008346| 1.008475| 1.008175| 1.007245| 1.050551|
|3  |colMads(X[rows,cols]) | 1.035880| 1.036055| 1.037212| 1.036166| 1.036442| 1.057049|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMads_X_S           | 0.462347| 0.4726545| 0.4927314| 0.4901045| 0.505696| 0.651087|
|2  |rowMads(X,cols,rows)  | 0.465730| 0.4670150| 0.4924158| 0.4935825| 0.509331| 0.537308|
|3  |rowMads(X[cols,rows]) | 0.478315| 0.4824310| 0.5125606| 0.5080860| 0.526401| 0.599690|


|   |expr                  |      min|        lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.007317| 0.9880685| 0.9993595| 1.007096| 1.007188| 0.8252476|
|3  |rowMads(X[cols,rows]) | 1.034537| 1.0206842| 1.0402433| 1.036689| 1.040944| 0.9210597|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x100,benchmark.png)
![](figures/rowMads_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMads_X_S | 461.818| 462.3745| 464.0387| 462.7830| 463.641| 489.505|
|2  |rowMads_X_S | 462.347| 472.6545| 492.7314| 490.1045| 505.696| 651.087|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.001146| 1.022233| 1.061833| 1.059037| 1.090706| 1.330093|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619289 33.1    1168576 62.5  1168576  62.5
Vcells 1077227  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619283 33.1    1168576 62.5  1168576  62.5
Vcells 1087310  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.456129| 0.4568420| 0.4580510| 0.4572925| 0.4580790| 0.482355|
|2  |colMads(X,rows,cols)  | 0.460139| 0.4612275| 0.4625946| 0.4616705| 0.4623395| 0.486036|
|3  |colMads(X[rows,cols]) | 0.477477| 0.4786370| 0.4801680| 0.4790725| 0.4798245| 0.519035|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.008791| 1.009600| 1.009920| 1.009574| 1.009301| 1.007631|
|3  |colMads(X[rows,cols]) | 1.046803| 1.047708| 1.048285| 1.047628| 1.047471| 1.076044|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.456298| 0.4572345| 0.4756641| 0.4582085| 0.5136725| 0.573728|
|2  |rowMads(X,cols,rows)  | 0.460408| 0.4615025| 0.4768146| 0.4621065| 0.4951115| 0.523348|
|3  |rowMads(X[cols,rows]) | 0.474836| 0.4759115| 0.4957299| 0.4769775| 0.5346855| 0.634144|


|   |expr                  |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.009007| 1.009334| 1.002419| 1.008507| 0.9638661| 0.9121884|
|3  |rowMads(X[cols,rows]) | 1.040627| 1.040848| 1.042185| 1.040962| 1.0409074| 1.1053043|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x10,benchmark.png)
![](figures/rowMads_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 456.129| 456.8420| 458.0510| 457.2925| 458.0790| 482.355|
|2  |rowMads_X_S | 456.298| 457.2345| 475.6641| 458.2085| 513.6725| 573.728|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.000371| 1.000859| 1.038452| 1.002003| 1.121362| 1.189431|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619324 33.1    1168576 62.5  1168576  62.5
Vcells 1077250  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619318 33.1    1168576 62.5  1168576  62.5
Vcells 1087333  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMads_X_S           | 0.317320| 0.3181060| 0.3194997| 0.318469| 0.3193790| 0.359017|
|2  |colMads(X,rows,cols)  | 0.324311| 0.3253985| 0.3273728| 0.326449| 0.3268725| 0.360885|
|3  |colMads(X[rows,cols]) | 0.336018| 0.3370245| 0.3385156| 0.337535| 0.3380840| 0.375346|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.022031| 1.022925| 1.024642| 1.025057| 1.023463| 1.005203|
|3  |colMads(X[rows,cols]) | 1.058925| 1.059472| 1.059518| 1.059868| 1.058567| 1.045483|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.318105| 0.3189875| 0.3204026| 0.3195500| 0.3203375| 0.340972|
|2  |rowMads(X,cols,rows)  | 0.323590| 0.3250590| 0.3269529| 0.3257175| 0.3266270| 0.356057|
|3  |rowMads(X[cols,rows]) | 0.339834| 0.3408015| 0.3426513| 0.3412150| 0.3421690| 0.376993|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.017243| 1.019034| 1.020444| 1.019301| 1.019634| 1.044241|
|3  |rowMads(X[cols,rows]) | 1.068308| 1.068385| 1.069440| 1.067799| 1.068152| 1.105642|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x1000,benchmark.png)
![](figures/rowMads_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMads_X_S | 317.320| 318.1060| 319.4997| 318.469| 319.3790| 359.017|
|2  |rowMads_X_S | 318.105| 318.9875| 320.4026| 319.550| 320.3375| 340.972|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads_X_S | 1.002474| 1.002771| 1.002826| 1.003394| 1.003001| 0.9497378|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619361 33.1    1168576 62.5  1168576  62.5
Vcells 1122560  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619355 33.1    1168576 62.5  1168576  62.5
Vcells 1222643  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 4.576228| 4.578479| 4.635225| 4.580114| 4.612515| 5.196792|
|2  |colMads(X,rows,cols)  | 4.605377| 4.607610| 4.659515| 4.608493| 4.644761| 5.201032|
|3  |colMads(X[rows,cols]) | 4.760871| 4.764689| 4.880115| 4.783334| 4.832949| 6.274050|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.006370| 1.006363| 1.005240| 1.006196| 1.006991| 1.000816|
|3  |colMads(X[rows,cols]) | 1.040348| 1.040671| 1.052832| 1.044370| 1.047791| 1.207293|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 4.576369| 4.579896| 4.658643| 4.594106| 4.712827| 5.254805|
|2  |rowMads(X,cols,rows)  | 4.607075| 4.610136| 4.715225| 4.628652| 4.742640| 5.353245|
|3  |rowMads(X[cols,rows]) | 4.764597| 4.772235| 4.881152| 4.783150| 4.908029| 6.282418|


|   |expr                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.00671| 1.006603| 1.012145| 1.007520| 1.006326| 1.018733|
|3  |rowMads(X[cols,rows]) | 1.04113| 1.041996| 1.047763| 1.041149| 1.041419| 1.195557|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x1000,benchmark.png)
![](figures/rowMads_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 4.576228| 4.578479| 4.635225| 4.580114| 4.612515| 5.196792|
|2  |rowMads_X_S | 4.576369| 4.579896| 4.658643| 4.594106| 4.712827| 5.254805|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.000031| 1.000309| 1.005052| 1.003055| 1.021748| 1.011163|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619396 33.1    1168576 62.5  1168576  62.5
Vcells 1122583  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619390 33.1    1168576 62.5  1168576  62.5
Vcells 1222666  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 4.591629| 4.594708| 4.664393| 4.595842| 4.633760| 5.427398|
|2  |colMads(X,rows,cols)  | 4.620985| 4.623399| 4.668917| 4.624656| 4.644695| 5.202371|
|3  |colMads(X[rows,cols]) | 4.778947| 4.781625| 4.911661| 4.785264| 4.887020| 6.212090|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.006393| 1.006244| 1.000970| 1.006269| 1.002360| 0.9585387|
|3  |colMads(X[rows,cols]) | 1.040795| 1.040681| 1.053012| 1.041216| 1.054655| 1.1445798|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 4.592878| 4.596207| 4.689542| 4.616499| 4.728412| 5.438524|
|2  |rowMads(X,cols,rows)  | 4.624268| 4.626858| 4.697688| 4.630493| 4.758431| 5.295465|
|3  |rowMads(X[cols,rows]) | 4.779024| 4.782527| 4.890111| 4.788744| 4.918114| 6.264984|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.006835| 1.006669| 1.001737| 1.003031| 1.006349| 0.9736953|
|3  |rowMads(X[cols,rows]) | 1.040529| 1.040538| 1.042769| 1.037311| 1.040120| 1.1519640|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x100,benchmark.png)
![](figures/rowMads_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 4.591629| 4.594708| 4.664393| 4.595842| 4.633760| 5.427398|
|2  |rowMads_X_S | 4.592878| 4.596207| 4.689542| 4.616499| 4.728412| 5.438524|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads_X_S | 1.000272| 1.000326| 1.005392| 1.004495| 1.020427| 1.00205|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,1000x100,benchmark.png)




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
Total processing time was 17.36 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMads_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:44:18 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



