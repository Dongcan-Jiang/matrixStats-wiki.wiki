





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
Ncells 619349 33.1    1168576 62.5  1168576  62.5
Vcells 951575  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618926 33.1    1168576 62.5  1168576  62.5
Vcells 950871  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads_X_S           | 0.004347| 0.0046345| 0.0051610| 0.0048550| 0.005070| 0.030857|
|2  |colMads(X,rows,cols)  | 0.004917| 0.0051975| 0.0054770| 0.0053355| 0.005575| 0.010687|
|3  |colMads(X[rows,cols]) | 0.005798| 0.0061175| 0.0063908| 0.0062940| 0.006568| 0.008853|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.131125| 1.121480| 1.061226| 1.098970| 1.099606| 0.3463396|
|3  |colMads(X[rows,cols]) | 1.333793| 1.319991| 1.238268| 1.296396| 1.295464| 0.2869041|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.004299| 0.0046680| 0.0051790| 0.0048485| 0.0050575| 0.027044|
|2  |rowMads(X,cols,rows)  | 0.004816| 0.0051630| 0.0054278| 0.0053810| 0.0055945| 0.008069|
|3  |rowMads(X[cols,rows]) | 0.005790| 0.0061245| 0.0063928| 0.0063000| 0.0065035| 0.009659|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.120261| 1.106041| 1.048040| 1.109828| 1.106179| 0.2983656|
|3  |rowMads(X[cols,rows]) | 1.346825| 1.312018| 1.234371| 1.299371| 1.285912| 0.3571587|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x10,benchmark.png)
![](figures/rowMads_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMads_X_S | 4.299| 4.6680| 5.17901| 4.8485| 5.0575| 27.044|
|1  |colMads_X_S | 4.347| 4.6345| 5.16104| 4.8550| 5.0700| 30.857|


|   |expr        |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colMads_X_S | 1.011165| 0.9928235| 0.9965302| 1.001341| 1.002472| 1.140993|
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
Ncells 618993 33.1    1168576 62.5  1168576  62.5
Vcells 954505  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618987 33.1    1168576 62.5  1168576  62.5
Vcells 959588  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.246213| 0.2468655| 0.2502955| 0.2474740| 0.2520550| 0.296451|
|2  |colMads(X,rows,cols)  | 0.250478| 0.2517790| 0.2567310| 0.2524845| 0.2586860| 0.311554|
|3  |colMads(X[rows,cols]) | 0.262171| 0.2631105| 0.2668504| 0.2639270| 0.2706155| 0.327323|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.017322| 1.019904| 1.025712| 1.020247| 1.026308| 1.050946|
|3  |colMads(X[rows,cols]) | 1.064814| 1.065805| 1.066141| 1.066484| 1.073637| 1.104139|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.246261| 0.2468825| 0.2498969| 0.2474710| 0.2511850| 0.298929|
|2  |rowMads(X,cols,rows)  | 0.250470| 0.2517175| 0.2550785| 0.2521745| 0.2538265| 0.311934|
|3  |rowMads(X[cols,rows]) | 0.262056| 0.2630790| 0.2669550| 0.2637495| 0.2684945| 0.311775|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.017092| 1.019584| 1.020735| 1.019006| 1.010516| 1.043505|
|3  |rowMads(X[cols,rows]) | 1.064139| 1.065604| 1.068260| 1.065779| 1.068911| 1.042973|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x100,benchmark.png)
![](figures/rowMads_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowMads_X_S | 246.261| 246.8825| 249.8969| 247.471| 251.185| 298.929|
|1  |colMads_X_S | 246.213| 246.8655| 250.2955| 247.474| 252.055| 296.451|


|   |expr        |       min|        lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowMads_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads_X_S | 0.9998051| 0.9999311| 1.001595| 1.000012| 1.003464| 0.9917104|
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
Ncells 619027 33.1    1168576 62.5  1168576  62.5
Vcells 955287  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619021 33.1    1168576 62.5  1168576  62.5
Vcells 960370  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads_X_S           | 0.217445| 0.2184935| 0.2219725| 0.2191655| 0.224840| 0.251259|
|2  |colMads(X,rows,cols)  | 0.222853| 0.2239095| 0.2277447| 0.2247590| 0.230183| 0.275222|
|3  |colMads(X[rows,cols]) | 0.238506| 0.2393260| 0.2441115| 0.2400780| 0.246246| 0.301267|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.024871| 1.024788| 1.026004| 1.025522| 1.023764| 1.095372|
|3  |colMads(X[rows,cols]) | 1.096857| 1.095346| 1.099737| 1.095419| 1.095206| 1.199030|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.217845| 0.2247990| 0.2343048| 0.2325995| 0.2451925| 0.326570|
|2  |rowMads(X,cols,rows)  | 0.223270| 0.2300475| 0.2358057| 0.2338485| 0.2436935| 0.255433|
|3  |rowMads(X[cols,rows]) | 0.234118| 0.2417275| 0.2529439| 0.2490415| 0.2587140| 0.355315|


|   |expr                  |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.024903| 1.023348| 1.006406| 1.005370| 0.9938864| 0.7821692|
|3  |rowMads(X[cols,rows]) | 1.074700| 1.075305| 1.079551| 1.070688| 1.0551465| 1.0880209|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x10,benchmark.png)
![](figures/rowMads_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 217.445| 218.4935| 221.9725| 219.1655| 224.8400| 251.259|
|2  |rowMads_X_S | 217.845| 224.7990| 234.3048| 232.5995| 245.1925| 326.570|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMads_X_S | 1.001839| 1.028859| 1.055557| 1.061296| 1.09052| 1.299735|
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
Ncells 619062 33.1    1168576 62.5  1168576  62.5
Vcells 955974  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619056 33.1    1168576 62.5  1168576  62.5
Vcells 961057  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.127785| 0.1292180| 0.1314697| 0.1307615| 0.1321160| 0.154398|
|2  |colMads(X,rows,cols)  | 0.135577| 0.1375855| 0.1403992| 0.1393625| 0.1413395| 0.180457|
|3  |colMads(X[rows,cols]) | 0.143290| 0.1451085| 0.1475465| 0.1459990| 0.1476965| 0.194413|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.060977| 1.064755| 1.067921| 1.065776| 1.069814| 1.168778|
|3  |colMads(X[rows,cols]) | 1.121337| 1.122974| 1.122285| 1.116529| 1.117930| 1.259168|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads_X_S           | 0.127862| 0.129479| 0.1332294| 0.131274| 0.1337435| 0.177536|
|2  |rowMads(X,cols,rows)  | 0.134849| 0.137295| 0.1408384| 0.140050| 0.1424350| 0.186325|
|3  |rowMads(X[cols,rows]) | 0.148511| 0.149921| 0.1528384| 0.151179| 0.1539105| 0.183868|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.054645| 1.060365| 1.057111| 1.066852| 1.064986| 1.049505|
|3  |rowMads(X[cols,rows]) | 1.161494| 1.157879| 1.147182| 1.151629| 1.150789| 1.035666|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+10x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x1000,benchmark.png)
![](figures/rowMads_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 127.785| 129.218| 131.4697| 130.7615| 132.1160| 154.398|
|2  |rowMads_X_S | 127.862| 129.479| 133.2295| 131.2740| 133.7435| 177.536|


|   |expr        |      min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads_X_S | 1.000603| 1.00202| 1.013385| 1.003919| 1.012319| 1.14986|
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
Ncells 619099 33.1    1168576 62.5  1168576  62.5
Vcells 978523  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619093 33.1    1168576 62.5  1168576  62.5
Vcells 1028606  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 2.512336| 2.517565| 2.569463| 2.560545| 2.591557| 2.831811|
|2  |colMads(X,rows,cols)  | 2.555620| 2.562022| 2.610752| 2.595973| 2.633275| 3.068520|
|3  |colMads(X[rows,cols]) | 2.673830| 2.680211| 2.742801| 2.699902| 2.754993| 3.998430|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.017229| 1.017659| 1.016069| 1.013836| 1.016098| 1.083589|
|3  |colMads(X[rows,cols]) | 1.064280| 1.064604| 1.067461| 1.054425| 1.063065| 1.411969|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 2.513855| 2.518833| 2.569362| 2.557866| 2.587986| 2.929329|
|2  |rowMads(X,cols,rows)  | 2.558089| 2.563557| 2.603145| 2.597690| 2.630427| 2.788733|
|3  |rowMads(X[cols,rows]) | 2.663545| 2.668159| 2.726818| 2.691941| 2.742138| 3.899551|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.017596| 1.017756| 1.013148| 1.015569| 1.016399| 0.952004|
|3  |rowMads(X[cols,rows]) | 1.059546| 1.059284| 1.061282| 1.052417| 1.059564| 1.331210|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+100x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x1000,benchmark.png)
![](figures/rowMads_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 2.513855| 2.518833| 2.569362| 2.557866| 2.587986| 2.929329|
|1  |colMads_X_S | 2.512336| 2.517565| 2.569463| 2.560545| 2.591557| 2.831811|


|   |expr        |       min|        lq|     mean|   median|      uq|       max|
|:--|:-----------|---------:|---------:|--------:|--------:|-------:|---------:|
|2  |rowMads_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colMads_X_S | 0.9993957| 0.9994968| 1.000039| 1.001048| 1.00138| 0.9667098|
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
Ncells 619134 33.1    1168576 62.5  1168576  62.5
Vcells 979138  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619128 33.1    1168576 62.5  1168576  62.5
Vcells 1029221  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.980580| 1.983769| 2.027607| 1.997494| 2.046544| 2.235226|
|2  |colMads(X,rows,cols)  | 2.019038| 2.023563| 2.070693| 2.063995| 2.080239| 2.540368|
|3  |colMads(X[rows,cols]) | 2.131533| 2.135123| 2.199941| 2.156546| 2.204550| 3.361470|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.019418| 1.020059| 1.021249| 1.033292| 1.016464| 1.136515|
|3  |colMads(X[rows,cols]) | 1.076217| 1.076296| 1.084993| 1.079626| 1.077206| 1.503861|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.995750| 1.999629| 2.033642| 2.016992| 2.057127| 2.284185|
|2  |rowMads(X,cols,rows)  | 2.025434| 2.029002| 2.061584| 2.046620| 2.086528| 2.230678|
|3  |rowMads(X[cols,rows]) | 2.160855| 2.164236| 2.217065| 2.196162| 2.226117| 3.414286|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.014874| 1.014690| 1.013740| 1.014690| 1.014292| 0.976575|
|3  |rowMads(X[cols,rows]) | 1.082728| 1.082319| 1.090194| 1.088831| 1.082148| 1.494750|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on integer+1000x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x100,benchmark.png)
![](figures/rowMads_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.98058| 1.983769| 2.027607| 1.997494| 2.046544| 2.235226|
|2  |rowMads_X_S | 1.99575| 1.999629| 2.033642| 2.016992| 2.057127| 2.284185|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.007659| 1.007994| 1.002976| 1.009761| 1.005171| 1.021903|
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
Ncells  619184 33.1    1168576 62.5  1168576  62.5
Vcells 1070110  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619169 33.1    1168576 62.5  1168576  62.5
Vcells 1070278  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.005934| 0.0062205| 0.0066950| 0.0064360| 0.0066720| 0.028880|
|2  |colMads(X,rows,cols)  | 0.006470| 0.0067615| 0.0071365| 0.0070150| 0.0072940| 0.015546|
|3  |colMads(X[rows,cols]) | 0.007516| 0.0078365| 0.0081142| 0.0080155| 0.0082395| 0.011831|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.090327| 1.086971| 1.065940| 1.089963| 1.093225| 0.5382964|
|3  |colMads(X[rows,cols]) | 1.266599| 1.259786| 1.211987| 1.245416| 1.234937| 0.4096607|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.006068| 0.006442| 0.0069324| 0.0066340| 0.0068800| 0.029711|
|2  |rowMads(X,cols,rows)  | 0.006602| 0.006955| 0.0071856| 0.0071145| 0.0072775| 0.009379|
|3  |rowMads(X[cols,rows]) | 0.007560| 0.007975| 0.0082596| 0.0081595| 0.0084305| 0.012167|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.088003| 1.079634| 1.036526| 1.072430| 1.057776| 0.3156743|
|3  |rowMads(X[cols,rows]) | 1.245880| 1.237970| 1.191459| 1.229952| 1.225363| 0.4095116|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x10,benchmark.png)
![](figures/rowMads_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colMads_X_S | 5.934| 6.2205| 6.69499|  6.436| 6.672| 28.880|
|2  |rowMads_X_S | 6.068| 6.4420| 6.93235|  6.634| 6.880| 29.711|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.022582| 1.035608| 1.035453| 1.030764| 1.031175| 1.028774|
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
Ncells  619209 33.1    1168576 62.5  1168576  62.5
Vcells 1075919  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619203 33.1    1168576 62.5  1168576  62.5
Vcells 1086002  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.459857| 0.4606880| 0.4740108| 0.4622955| 0.4743945| 0.585972|
|2  |colMads(X,rows,cols)  | 0.464173| 0.4651350| 0.4769156| 0.4690940| 0.4788885| 0.562470|
|3  |colMads(X[rows,cols]) | 0.476528| 0.4778755| 0.4912730| 0.4861315| 0.4919240| 0.646554|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X,rows,cols)  | 1.009386| 1.009653| 1.006128| 1.014706| 1.009473| 0.9598923|
|3  |colMads(X[rows,cols]) | 1.036253| 1.037308| 1.036417| 1.051560| 1.036951| 1.1033872|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.459924| 0.4608755| 0.4691119| 0.4619805| 0.4745355| 0.523739|
|2  |rowMads(X,cols,rows)  | 0.463953| 0.4647265| 0.4724692| 0.4654300| 0.4779850| 0.527727|
|3  |rowMads(X[cols,rows]) | 0.476512| 0.4776715| 0.4858623| 0.4787190| 0.4910425| 0.570338|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.008760| 1.008356| 1.007157| 1.007467| 1.007269| 1.007615|
|3  |rowMads(X[cols,rows]) | 1.036067| 1.036444| 1.035707| 1.036232| 1.034786| 1.088974|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x100,benchmark.png)
![](figures/rowMads_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads_X_S | 459.924| 460.8755| 469.1119| 461.9805| 474.5355| 523.739|
|1  |colMads_X_S | 459.857| 460.6880| 474.0108| 462.2955| 474.3945| 585.972|


|   |expr        |       min|        lq|     mean|   median|        uq|      max|
|:--|:-----------|---------:|---------:|--------:|--------:|---------:|--------:|
|2  |rowMads_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colMads_X_S | 0.9998543| 0.9995932| 1.010443| 1.000682| 0.9997029| 1.118825|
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
Ncells  619243 33.1    1168576 62.5  1168576  62.5
Vcells 1077197  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619237 33.1    1168576 62.5  1168576  62.5
Vcells 1087280  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads_X_S           | 0.454232| 0.4555200| 0.4719609| 0.4668260| 0.476176| 0.518301|
|2  |colMads(X,rows,cols)  | 0.459000| 0.4600850| 0.4800631| 0.4691275| 0.501574| 0.678392|
|3  |colMads(X[rows,cols]) | 0.476752| 0.4776655| 0.4949310| 0.4797860| 0.498367| 0.597541|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.010497| 1.010021| 1.017167| 1.004930| 1.053337| 1.308876|
|3  |colMads(X[rows,cols]) | 1.049578| 1.048616| 1.048669| 1.027762| 1.046603| 1.152884|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMads_X_S           | 0.454573| 0.4555365| 0.4624773| 0.4563070| 0.468313| 0.516851|
|2  |rowMads(X,cols,rows)  | 0.459204| 0.4603700| 0.4686581| 0.4614290| 0.473711| 0.508407|
|3  |rowMads(X[cols,rows]) | 0.473126| 0.4744885| 0.4836724| 0.4756845| 0.487576| 0.614211|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.010188| 1.010611| 1.013365| 1.011225| 1.011526| 0.9836626|
|3  |rowMads(X[cols,rows]) | 1.040814| 1.041604| 1.045829| 1.042466| 1.041133| 1.1883715|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x10 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x10,benchmark.png)
![](figures/rowMads_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowMads_X_S | 454.573| 455.5365| 462.4773| 456.307| 468.313| 516.851|
|1  |colMads_X_S | 454.232| 455.5200| 471.9609| 466.826| 476.176| 518.301|


|   |expr        |       min|        lq|     mean|   median|      uq|      max|
|:--|:-----------|---------:|---------:|--------:|--------:|-------:|--------:|
|2  |rowMads_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMads_X_S | 0.9992498| 0.9999638| 1.020506| 1.023052| 1.01679| 1.002806|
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
Ncells  619278 33.1    1168576 62.5  1168576  62.5
Vcells 1077220  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619272 33.1    1168576 62.5  1168576  62.5
Vcells 1087303  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S           | 0.317721| 0.3190905| 0.3278271| 0.3248385| 0.3286765| 0.373395|
|2  |colMads(X,rows,cols)  | 0.321936| 0.3240045| 0.3335028| 0.3287970| 0.3336070| 0.434550|
|3  |colMads(X[rows,cols]) | 0.336615| 0.3376675| 0.3509021| 0.3467795| 0.3519085| 0.446101|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.013266| 1.015400| 1.017313| 1.012186| 1.015001| 1.163781|
|3  |colMads(X[rows,cols]) | 1.059467| 1.058219| 1.070388| 1.067544| 1.070683| 1.194716|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S           | 0.318201| 0.3202875| 0.3377532| 0.3372585| 0.3478450| 0.415625|
|2  |rowMads(X,cols,rows)  | 0.321963| 0.3319920| 0.3433946| 0.3414875| 0.3536115| 0.429881|
|3  |rowMads(X[cols,rows]) | 0.340100| 0.3502635| 0.3635620| 0.3611790| 0.3745925| 0.466010|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.011823| 1.036544| 1.016703| 1.012539| 1.016578| 1.034300|
|3  |rowMads(X[cols,rows]) | 1.068821| 1.093591| 1.076413| 1.070926| 1.076895| 1.121227|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+10x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x1000,benchmark.png)
![](figures/rowMads_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 317.721| 319.0905| 327.8271| 324.8385| 328.6765| 373.395|
|2  |rowMads_X_S | 318.201| 320.2875| 337.7532| 337.2585| 347.8450| 415.625|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMads_X_S | 1.001511| 1.003751| 1.030278| 1.038234| 1.05832| 1.113097|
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
Ncells  619306 33.1    1168576 62.5  1168576  62.5
Vcells 1122522  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619309 33.1    1168576 62.5  1168576  62.5
Vcells 1222620  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(X,rows,cols)  | 4.597176| 4.600346| 4.692994| 4.648884| 4.727580| 5.489324|
|1  |colMads_X_S           | 4.561619| 4.579533| 4.679255| 4.651628| 4.704804| 5.139430|
|3  |colMads(X[rows,cols]) | 4.733333| 4.754468| 4.898530| 4.819082| 4.881094| 6.048900|


|   |expr                  |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |colMads(X,rows,cols)  | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMads_X_S           | 0.9922655| 0.9954758| 0.9970725| 1.000590| 0.9951825| 0.9362592|
|3  |colMads(X[rows,cols]) | 1.0296175| 1.0335023| 1.0437964| 1.036611| 1.0324722| 1.1019390|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 4.561350| 4.583742| 4.688509| 4.643275| 4.706126| 5.409756|
|2  |rowMads(X,cols,rows)  | 4.604595| 4.624797| 4.695538| 4.668559| 4.732636| 5.407037|
|3  |rowMads(X[cols,rows]) | 4.737832| 4.758755| 4.873035| 4.819823| 4.878121| 5.988481|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X,cols,rows)  | 1.009481| 1.008957| 1.001499| 1.005445| 1.005633| 0.9994974|
|3  |rowMads(X[cols,rows]) | 1.038691| 1.038181| 1.039357| 1.038022| 1.036547| 1.1069780|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+100x1000 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x1000,benchmark.png)
![](figures/rowMads_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 4.561350| 4.583742| 4.688509| 4.643275| 4.706126| 5.409756|
|1  |colMads_X_S | 4.561619| 4.579533| 4.679255| 4.651628| 4.704804| 5.139430|


|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowMads_X_S | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMads_X_S | 1.000059| 0.9990819| 0.9980262| 1.001799| 0.9997191| 0.9500299|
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
Ncells  619350 33.1    1168576 62.5  1168576  62.5
Vcells 1122560  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X,rows,cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows,cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619344 33.1    1168576 62.5  1168576  62.5
Vcells 1222643  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X,cols,rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols,rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 4.576168| 4.597576| 4.671281| 4.638922| 4.713260| 5.034484|
|2  |colMads(X,rows,cols)  | 4.607538| 4.627508| 4.719345| 4.695230| 4.744369| 5.460077|
|3  |colMads(X[rows,cols]) | 4.751977| 4.770770| 4.908870| 4.837517| 4.916050| 6.185390|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X,rows,cols)  | 1.006855| 1.006510| 1.010289| 1.012138| 1.006600| 1.084536|
|3  |colMads(X[rows,cols]) | 1.038418| 1.037671| 1.050862| 1.042811| 1.043025| 1.228605|
_Table: Benchmarking of rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 4.577546| 4.583788| 4.686211| 4.660422| 4.712452| 5.171381|
|2  |rowMads(X,cols,rows)  | 4.618106| 4.624784| 4.715450| 4.682848| 4.738282| 5.295245|
|3  |rowMads(X[cols,rows]) | 4.750875| 4.757184| 4.891575| 4.813073| 4.891043| 6.447931|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X,cols,rows)  | 1.008861| 1.008944| 1.006239| 1.004812| 1.005481| 1.023952|
|3  |rowMads(X[cols,rows]) | 1.037865| 1.037828| 1.043823| 1.032755| 1.037898| 1.246849|
_Figure: Benchmarking of colMads_X_S(), colMads(X,rows,cols)() and colMads(X[rows,cols])() on double+1000x100 data  as well as rowMads_X_S(), rowMads(X,cols,rows)() and rowMads(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x100,benchmark.png)
![](figures/rowMads_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 4.576168| 4.597576| 4.671281| 4.638922| 4.713260| 5.034484|
|2  |rowMads_X_S | 4.577546| 4.583788| 4.686211| 4.660422| 4.712452| 5.171381|


|   |expr        |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads_X_S | 1.000301| 0.997001| 1.003196| 1.004635| 0.9998285| 1.027192|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,1000x100,benchmark.png)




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
Total processing time was 17.23 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:13:40 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



