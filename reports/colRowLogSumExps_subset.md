





[matrixStats]: Benchmark report

---------------------------------------



# colLogSumExps() and rowLogSumExps() benchmarks on subsetted computation

This report benchmark the performance of colLogSumExps() and rowLogSumExps() on subsetted computation.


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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617467 33.0    1168576 62.5  1168576  62.5
Vcells 1064574  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616825 33.0    1168576 62.5  1168576  62.5
Vcells 1063266  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.006434| 0.0068690| 0.0074398| 0.0070630| 0.0073765| 0.039118|
|2  |colLogSumExps(X,rows,cols)  | 0.006939| 0.0073450| 0.0075904| 0.0075195| 0.0077985| 0.009472|
|3  |colLogSumExps(X[rows,cols]) | 0.008327| 0.0087485| 0.0090456| 0.0089900| 0.0091960| 0.012525|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(X,rows,cols)  | 1.078489| 1.069297| 1.020242| 1.064633| 1.057209| 0.2421392|
|3  |colLogSumExps(X[rows,cols]) | 1.294218| 1.273621| 1.215834| 1.272830| 1.246662| 0.3201851|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.005883| 0.006484| 0.0070605| 0.0066775| 0.0069725| 0.034624|
|2  |rowLogSumExps(X,cols,rows)  | 0.006385| 0.006841| 0.0074180| 0.0070510| 0.0073415| 0.026511|
|3  |rowLogSumExps(X[cols,rows]) | 0.007556| 0.008062| 0.0087049| 0.0083440| 0.0086995| 0.018575|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.085331| 1.055059| 1.050627| 1.055934| 1.052922| 0.7656828|
|3  |rowLogSumExps(X[cols,rows]) | 1.284379| 1.243368| 1.232898| 1.249569| 1.247687| 0.5364776|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x10 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,10x10,benchmark.png)
![](figures/rowLogSumExps_X_S,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowLogSumExps_X_S | 5.883| 6.484| 7.06052| 6.6775| 6.9725| 34.624|
|1  |colLogSumExps_X_S | 6.434| 6.869| 7.43983| 7.0630| 7.3765| 39.118|


|   |expr              |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colLogSumExps_X_S | 1.09366| 1.059377| 1.053723| 1.057731| 1.057942| 1.129794|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616892 33.0    1168576 62.5  1168576  62.5
Vcells 1069276  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616886 33.0    1168576 62.5  1168576  62.5
Vcells 1079359  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 0.116765| 0.1175100| 0.1200466| 0.1178365| 0.120312| 0.166596|
|2  |colLogSumExps(X,rows,cols)  | 0.120937| 0.1214620| 0.1235328| 0.1218235| 0.124631| 0.174770|
|3  |colLogSumExps(X[rows,cols]) | 0.133557| 0.1343845| 0.1369739| 0.1347380| 0.138073| 0.178207|


|   |expr                        |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.03573| 1.033631| 1.029040| 1.033835| 1.035898| 1.049065|
|3  |colLogSumExps(X[rows,cols]) | 1.14381| 1.143601| 1.141006| 1.143432| 1.147625| 1.069696|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowLogSumExps(X,cols,rows)  | 0.121168| 0.1217370| 0.1238666| 0.1220070| 0.124907| 0.167466|
|1  |rowLogSumExps_X_S           | 0.121380| 0.1220260| 0.1238230| 0.1223115| 0.122969| 0.163393|
|3  |rowLogSumExps(X[cols,rows]) | 0.138488| 0.1390295| 0.1410658| 0.1394085| 0.142606| 0.177694|


|   |expr                        |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowLogSumExps(X,cols,rows)  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowLogSumExps_X_S           | 1.001750| 1.002374| 0.9996485| 1.002496| 0.9844845| 0.9756786|
|3  |rowLogSumExps(X[cols,rows]) | 1.142942| 1.142048| 1.1388528| 1.142627| 1.1416974| 1.0610751|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x100 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,100x100,benchmark.png)
![](figures/rowLogSumExps_X_S,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|   median|      uq|     max|
|:--|:-----------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colLogSumExps_X_S | 116.765| 117.510| 120.0466| 117.8365| 120.312| 166.596|
|2  |rowLogSumExps_X_S | 121.380| 122.026| 123.8230| 122.3115| 122.969| 163.393|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps_X_S | 1.039524| 1.038431| 1.031458| 1.037976| 1.022084| 0.9807738|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616926 33.0    1168576 62.5  1168576  62.5
Vcells 1070042  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616920 33.0    1168576 62.5  1168576  62.5
Vcells 1080125  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.113231| 0.1137825| 0.1148723| 0.1140805| 0.1149615| 0.124256|
|2  |colLogSumExps(X,rows,cols)  | 0.118235| 0.1187695| 0.1199370| 0.1190210| 0.1200645| 0.131104|
|3  |colLogSumExps(X[rows,cols]) | 0.135500| 0.1360870| 0.1389525| 0.1364390| 0.1398165| 0.186908|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.044193| 1.043829| 1.044090| 1.043307| 1.044389| 1.055112|
|3  |colLogSumExps(X[rows,cols]) | 1.196669| 1.196028| 1.209626| 1.195989| 1.216203| 1.504217|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowLogSumExps(X,cols,rows)  | 0.118331| 0.118767| 0.1213342| 0.1190805| 0.1221275| 0.144337|
|1  |rowLogSumExps_X_S           | 0.118943| 0.119661| 0.1230295| 0.1200220| 0.1229720| 0.194623|
|3  |rowLogSumExps(X[cols,rows]) | 0.138181| 0.138943| 0.1411152| 0.1394855| 0.1426185| 0.168551|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowLogSumExps_X_S           | 1.005172| 1.007527| 1.013972| 1.007906| 1.006915| 1.348393|
|3  |rowLogSumExps(X[cols,rows]) | 1.167750| 1.169879| 1.163029| 1.171355| 1.167784| 1.167760|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x10 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,1000x10,benchmark.png)
![](figures/rowLogSumExps_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps_X_S | 113.231| 113.7825| 114.8723| 114.0805| 114.9615| 124.256|
|2  |rowLogSumExps_X_S | 118.943| 119.6610| 123.0295| 120.0220| 122.9720| 194.623|


|   |expr              |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowLogSumExps_X_S | 1.050445| 1.051664| 1.071011| 1.052082| 1.06968| 1.566307|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616961 33.0    1168576 62.5  1168576  62.5
Vcells 1070835  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616955 33.0    1168576 62.5  1168576  62.5
Vcells 1080918  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 0.129784| 0.133802| 0.1400689| 0.1351975| 0.143914| 0.234001|
|2  |colLogSumExps(X,rows,cols)  | 0.138229| 0.142146| 0.1481148| 0.1438345| 0.152054| 0.192830|
|3  |colLogSumExps(X[rows,cols]) | 0.148915| 0.153605| 0.1586719| 0.1543935| 0.163010| 0.201629|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(X,rows,cols)  | 1.065070| 1.062361| 1.057443| 1.063884| 1.056562| 0.8240563|
|3  |colLogSumExps(X[rows,cols]) | 1.147406| 1.148002| 1.132814| 1.141985| 1.132690| 0.8616587|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.134675| 0.1355810| 0.1396591| 0.1365780| 0.1400530| 0.180216|
|2  |rowLogSumExps(X,cols,rows)  | 0.140500| 0.1419175| 0.1466013| 0.1427890| 0.1465165| 0.220066|
|3  |rowLogSumExps(X[cols,rows]) | 0.156911| 0.1579040| 0.1623621| 0.1588605| 0.1625995| 0.199324|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.043252| 1.046736| 1.049708| 1.045476| 1.046150| 1.221124|
|3  |rowLogSumExps(X[cols,rows]) | 1.165109| 1.164647| 1.162560| 1.163148| 1.160986| 1.106028|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x1000 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,10x1000,benchmark.png)
![](figures/rowLogSumExps_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|   median|      uq|     max|
|:--|:-----------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colLogSumExps_X_S | 129.784| 133.802| 140.0689| 135.1975| 143.914| 234.001|
|2  |rowLogSumExps_X_S | 134.675| 135.581| 139.6591| 136.5780| 140.053| 180.216|


|   |expr              |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowLogSumExps_X_S | 1.037686| 1.013296| 0.9970744| 1.010211| 0.9731715| 0.7701506|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616998 33.0    1168576 62.5  1168576  62.5
Vcells 1115443  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616992 33.0    1168576 62.5  1168576  62.5
Vcells 1215526  9.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.117594| 1.118570| 1.144430| 1.122224| 1.153221| 1.293603|
|2  |colLogSumExps(X,rows,cols)  | 1.157901| 1.158980| 1.185623| 1.161985| 1.192383| 1.327463|
|3  |colLogSumExps(X[rows,cols]) | 1.288795| 1.291151| 1.354337| 1.294245| 1.330689| 2.828530|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.036066| 1.036126| 1.035995| 1.035431| 1.033958| 1.026175|
|3  |colLogSumExps(X[rows,cols]) | 1.153187| 1.154286| 1.183416| 1.153287| 1.153889| 2.186552|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowLogSumExps_X_S           | 1.170379| 1.171956| 1.199697| 1.176325| 1.206020|  1.454018|
|2  |rowLogSumExps(X,cols,rows)  | 1.174280| 1.176777| 1.205107| 1.180174| 1.213153|  1.367347|
|3  |rowLogSumExps(X[cols,rows]) | 1.347511| 1.352116| 1.835470| 1.375458| 1.431030| 43.059199|


|   |expr                        |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.003333| 1.004114| 1.004509| 1.003273| 1.005915|  0.9403921|
|3  |rowLogSumExps(X[cols,rows]) | 1.151346| 1.153726| 1.529944| 1.169284| 1.186572| 29.6139381|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x1000 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,100x1000,benchmark.png)
![](figures/rowLogSumExps_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.117594| 1.118570| 1.144430| 1.122224| 1.153221| 1.293603|
|2  |rowLogSumExps_X_S | 1.170379| 1.171956| 1.199697| 1.176325| 1.206020| 1.454018|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps_X_S | 1.047231| 1.047727| 1.048293| 1.048209| 1.045784| 1.124006|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617033 33.0    1168576 62.5  1168576  62.5
Vcells 1116143  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617027 33.0    1168576 62.5  1168576  62.5
Vcells 1216226  9.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.085148| 1.086151| 1.108024| 1.089762| 1.117515| 1.202490|
|2  |colLogSumExps(X,rows,cols)  | 1.123195| 1.124256| 1.144000| 1.124939| 1.157102| 1.246156|
|3  |colLogSumExps(X[rows,cols]) | 1.261302| 1.262758| 1.326420| 1.270892| 1.305392| 2.569798|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.035062| 1.035082| 1.032468| 1.032279| 1.035424| 1.036313|
|3  |colLogSumExps(X[rows,cols]) | 1.162332| 1.162599| 1.197103| 1.166211| 1.168121| 2.137064|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps(X,cols,rows)  | 1.124183| 1.126119| 1.151802| 1.144102| 1.160521| 1.376869|
|1  |rowLogSumExps_X_S           | 1.147555| 1.148672| 1.172877| 1.155176| 1.182383| 1.338275|
|3  |rowLogSumExps(X[cols,rows]) | 1.321087| 1.324078| 1.388566| 1.340480| 1.361431| 2.618636|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowLogSumExps(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowLogSumExps_X_S           | 1.020790| 1.020027| 1.018297| 1.009679| 1.018838| 0.9719697|
|3  |rowLogSumExps(X[cols,rows]) | 1.175153| 1.175789| 1.205559| 1.171643| 1.173121| 1.9018774|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x100 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,1000x100,benchmark.png)
![](figures/rowLogSumExps_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.085148| 1.086151| 1.108024| 1.089762| 1.117515| 1.202490|
|2  |rowLogSumExps_X_S | 1.147555| 1.148672| 1.172877| 1.155176| 1.182383| 1.338275|


|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowLogSumExps_X_S | 1.05751| 1.057562| 1.058529| 1.060026| 1.058047| 1.11292|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,1000x100,benchmark.png)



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
Total processing time was 5.5 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowLogSumExps_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:11:45 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



