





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
Ncells  617753 33.0    1168576 62.5  1168576  62.5
Vcells 1065296  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616880 33.0    1168576 62.5  1168576  62.5
Vcells 1063314  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.007175| 0.0076100| 0.0081874| 0.0077750| 0.0079975| 0.043504|
|2  |colLogSumExps(X,rows,cols)  | 0.007509| 0.0079495| 0.0081562| 0.0081045| 0.0082975| 0.009612|
|3  |colLogSumExps(X[rows,cols]) | 0.008959| 0.0093775| 0.0096729| 0.0096580| 0.0099060| 0.012280|


|   |expr                        |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(X,rows,cols)  | 1.046550| 1.044612| 0.9961795| 1.042379| 1.037512| 0.2209452|
|3  |colLogSumExps(X[rows,cols]) | 1.248641| 1.232260| 1.1814291| 1.242187| 1.238637| 0.2822729|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.005686| 0.0059710| 0.0066007| 0.0062310| 0.0063885| 0.033466|
|2  |rowLogSumExps(X,cols,rows)  | 0.005977| 0.0063995| 0.0069926| 0.0065665| 0.0068555| 0.023824|
|3  |rowLogSumExps(X[cols,rows]) | 0.007336| 0.0076915| 0.0080485| 0.0078705| 0.0080375| 0.016193|


|   |expr                        |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.051178| 1.071764| 1.059379| 1.053844| 1.07310| 0.7118867|
|3  |rowLogSumExps(X[cols,rows]) | 1.290186| 1.288143| 1.219347| 1.263120| 1.25812| 0.4838642|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x10 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,10x10,benchmark.png)
![](figures/rowLogSumExps_X_S,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowLogSumExps_X_S | 5.686| 5.971| 6.60069|  6.231| 6.3885| 33.466|
|1  |colLogSumExps_X_S | 7.175| 7.610| 8.18744|  7.775| 7.9975| 43.504|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colLogSumExps_X_S | 1.261871| 1.274493| 1.240392| 1.247793| 1.251859| 1.299946|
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
Ncells  616938 33.0    1168576 62.5  1168576  62.5
Vcells 1069309  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616941 33.0    1168576 62.5  1168576  62.5
Vcells 1079407  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.126905| 0.1349175| 0.1382569| 0.1353130| 0.1361815| 0.193885|
|2  |colLogSumExps(X,rows,cols)  | 0.129895| 0.1379810| 0.1399679| 0.1383025| 0.1389395| 0.178807|
|3  |colLogSumExps(X[rows,cols]) | 0.144795| 0.1536895| 0.1573721| 0.1543680| 0.1596890| 0.191778|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colLogSumExps(X,rows,cols)  | 1.023561| 1.022706| 1.012375| 1.022093| 1.020252| 0.9222323|
|3  |colLogSumExps(X[rows,cols]) | 1.140972| 1.139137| 1.138258| 1.140822| 1.172619| 0.9891327|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.122593| 0.1232900| 0.1238700| 0.1236000| 0.1238465| 0.132277|
|2  |rowLogSumExps(X,cols,rows)  | 0.126399| 0.1269675| 0.1275386| 0.1271545| 0.1274065| 0.137241|
|3  |rowLogSumExps(X[cols,rows]) | 0.139749| 0.1404015| 0.1416030| 0.1406520| 0.1410945| 0.181115|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.031046| 1.029828| 1.029616| 1.028758| 1.028745| 1.037527|
|3  |rowLogSumExps(X[cols,rows]) | 1.139943| 1.138791| 1.143158| 1.137961| 1.139269| 1.369210|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x100 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,100x100,benchmark.png)
![](figures/rowLogSumExps_X_S,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowLogSumExps_X_S | 122.593| 123.2900| 123.8700| 123.600| 123.8465| 132.277|
|1  |colLogSumExps_X_S | 126.905| 134.9175| 138.2569| 135.313| 136.1815| 193.885|


|   |expr              |      min|      lq|     mean|   median|       uq|     max|
|:--|:-----------------|--------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowLogSumExps_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colLogSumExps_X_S | 1.035173| 1.09431| 1.116145| 1.094765| 1.099599| 1.46575|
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
Ncells  616981 33.0    1168576 62.5  1168576  62.5
Vcells 1070092  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616975 33.0    1168576 62.5  1168576  62.5
Vcells 1080175  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.119041| 0.1196695| 0.1199912| 0.1199035| 0.1201605| 0.123853|
|2  |colLogSumExps(X,rows,cols)  | 0.123152| 0.1235535| 0.1241097| 0.1237965| 0.1239965| 0.144811|
|3  |colLogSumExps(X[rows,cols]) | 0.141565| 0.1419735| 0.1428172| 0.1422645| 0.1425230| 0.180978|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.034534| 1.032456| 1.034324| 1.032468| 1.031924| 1.169217|
|3  |colLogSumExps(X[rows,cols]) | 1.189212| 1.186380| 1.190231| 1.186492| 1.186105| 1.461232|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.119843| 0.120570| 0.1212133| 0.1208865| 0.1210845| 0.150573|
|2  |rowLogSumExps(X,cols,rows)  | 0.123211| 0.123674| 0.1245302| 0.1238570| 0.1242235| 0.145708|
|3  |rowLogSumExps(X[cols,rows]) | 0.138975| 0.139958| 0.1406863| 0.1402075| 0.1406360| 0.162342|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.028103| 1.025744| 1.027364| 1.024573| 1.025924| 0.9676901|
|3  |rowLogSumExps(X[cols,rows]) | 1.159642| 1.160803| 1.160651| 1.159828| 1.161470| 1.0781614|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x10 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,1000x10,benchmark.png)
![](figures/rowLogSumExps_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colLogSumExps_X_S | 119.041| 119.6695| 119.9912| 119.9035| 120.1605| 123.853|
|2  |rowLogSumExps_X_S | 119.843| 120.5700| 121.2133| 120.8865| 121.0845| 150.573|


|   |expr              |      min|       lq|     mean|   median|      uq|     max|
|:--|:-----------------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowLogSumExps_X_S | 1.006737| 1.007525| 1.010185| 1.008198| 1.00769| 1.21574|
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
Ncells  617016 33.0    1168576 62.5  1168576  62.5
Vcells 1070884  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617010 33.0    1168576 62.5  1168576  62.5
Vcells 1080967  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colLogSumExps_X_S           | 0.137612| 0.138269| 0.1389104| 0.1385540| 0.1390230| 0.147504|
|2  |colLogSumExps(X,rows,cols)  | 0.143103| 0.144046| 0.1447105| 0.1445605| 0.1449140| 0.154722|
|3  |colLogSumExps(X[rows,cols]) | 0.157201| 0.157836| 0.1589562| 0.1581670| 0.1585385| 0.202322|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.039902| 1.041781| 1.041754| 1.043351| 1.042374| 1.048934|
|3  |colLogSumExps(X[rows,cols]) | 1.142349| 1.141514| 1.144308| 1.141555| 1.140376| 1.371637|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowLogSumExps_X_S           | 0.138658| 0.1391770| 0.1399037| 0.1395950| 0.1400240| 0.146044|
|2  |rowLogSumExps(X,cols,rows)  | 0.146420| 0.1474080| 0.1483233| 0.1482885| 0.1486985| 0.152631|
|3  |rowLogSumExps(X[cols,rows]) | 0.160919| 0.1616695| 0.1630346| 0.1619495| 0.1624695| 0.205074|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.055980| 1.059141| 1.060182| 1.062277| 1.061950| 1.045103|
|3  |rowLogSumExps(X[cols,rows]) | 1.160546| 1.161611| 1.165334| 1.160138| 1.160297| 1.404193|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 10x1000 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,10x1000,benchmark.png)
![](figures/rowLogSumExps_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|  median|      uq|     max|
|:--|:-----------------|-------:|-------:|--------:|-------:|-------:|-------:|
|1  |colLogSumExps_X_S | 137.612| 138.269| 138.9104| 138.554| 139.023| 147.504|
|2  |rowLogSumExps_X_S | 138.658| 139.177| 139.9037| 139.595| 140.024| 146.044|


|   |expr              |      min|       lq|     mean|   median|     uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowLogSumExps_X_S | 1.007601| 1.006567| 1.007151| 1.007513| 1.0072| 0.990102|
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
Ncells  617053 33.0    1168576 62.5  1168576  62.5
Vcells 1115493  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617047 33.0    1168576 62.5  1168576  62.5
Vcells 1215576  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.181236| 1.182327| 1.193926| 1.183185| 1.186503| 1.293061|
|2  |colLogSumExps(X,rows,cols)  | 1.209388| 1.211178| 1.232702| 1.212720| 1.231513| 1.460773|
|3  |colLogSumExps(X[rows,cols]) | 1.367303| 1.369406| 1.429431| 1.372186| 1.407677| 2.671880|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.023833| 1.024401| 1.032478| 1.024963| 1.037935| 1.129701|
|3  |colLogSumExps(X[rows,cols]) | 1.157519| 1.158229| 1.197253| 1.159739| 1.186408| 2.066322|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.194402| 1.195777| 1.230844| 1.199131| 1.232074| 1.597299|
|2  |rowLogSumExps(X,cols,rows)  | 1.238280| 1.239712| 1.258991| 1.240716| 1.243518| 1.451751|
|3  |rowLogSumExps(X[cols,rows]) | 1.381520| 1.386365| 1.454320| 1.389593| 1.415209| 2.854283|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.036736| 1.036742| 1.022868| 1.034680| 1.009288| 0.9088787|
|3  |rowLogSumExps(X[cols,rows]) | 1.156662| 1.159384| 1.181564| 1.158834| 1.148640| 1.7869435|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 100x1000 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,100x1000,benchmark.png)
![](figures/rowLogSumExps_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.181236| 1.182327| 1.193926| 1.183185| 1.186503| 1.293061|
|2  |rowLogSumExps_X_S | 1.194402| 1.195777| 1.230844| 1.199131| 1.232074| 1.597299|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps_X_S | 1.011146| 1.011375| 1.030922| 1.013477| 1.038408| 1.235285|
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
Ncells  617088 33.0    1168576 62.5  1168576  62.5
Vcells 1116189  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colLogSumExps_X_S = colLogSumExps(X_S, na.rm = FALSE), `colLogSumExps(X,rows,cols)` = colLogSumExps(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colLogSumExps(X[rows,cols])` = colLogSumExps(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617082 33.0    1168576 62.5  1168576  62.5
Vcells 1216272  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowLogSumExps_X_S = rowLogSumExps(X_S, na.rm = FALSE), `rowLogSumExps(X,cols,rows)` = rowLogSumExps(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowLogSumExps(X[cols,rows])` = rowLogSumExps(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.145275| 1.145791| 1.151410| 1.146259| 1.149010| 1.204335|
|2  |colLogSumExps(X,rows,cols)  | 1.172643| 1.173471| 1.180233| 1.173968| 1.176755| 1.242420|
|3  |colLogSumExps(X[rows,cols]) | 1.331838| 1.333139| 1.366178| 1.333723| 1.336960| 2.631620|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colLogSumExps(X,rows,cols)  | 1.023896| 1.024158| 1.025033| 1.024173| 1.024146| 1.031623|
|3  |colLogSumExps(X[rows,cols]) | 1.162898| 1.163510| 1.186526| 1.163545| 1.163576| 2.185123|
_Table: Benchmarking of rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.161501| 1.162345| 1.190304| 1.164721| 1.197248| 1.323624|
|2  |rowLogSumExps(X,cols,rows)  | 1.180464| 1.181533| 1.221459| 1.191242| 1.254343| 1.526207|
|3  |rowLogSumExps(X[cols,rows]) | 1.348508| 1.351284| 1.428051| 1.355276| 1.430257| 2.799698|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowLogSumExps_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowLogSumExps(X,cols,rows)  | 1.016326| 1.016508| 1.026174| 1.022770| 1.047688| 1.153052|
|3  |rowLogSumExps(X[cols,rows]) | 1.161005| 1.162549| 1.199736| 1.163605| 1.194620| 2.115176|
_Figure: Benchmarking of colLogSumExps_X_S(), colLogSumExps(X,rows,cols)() and colLogSumExps(X[rows,cols])() on 1000x100 data  as well as rowLogSumExps_X_S(), rowLogSumExps(X,cols,rows)() and rowLogSumExps(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps_X_S,1000x100,benchmark.png)
![](figures/rowLogSumExps_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colLogSumExps_X_S | 1.145275| 1.145791| 1.151410| 1.146259| 1.149010| 1.204335|
|2  |rowLogSumExps_X_S | 1.161501| 1.162345| 1.190304| 1.164721| 1.197248| 1.323624|


|   |expr              |      min|       lq|    mean|   median|       uq|     max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |colLogSumExps_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowLogSumExps_X_S | 1.014168| 1.014448| 1.03378| 1.016107| 1.041982| 1.09905|
_Figure: Benchmarking of colLogSumExps_X_S() and rowLogSumExps_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_X_S_vs_rowLogSumExps_X_S,1000x100,benchmark.png)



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
Total processing time was 5.67 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:42:22 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



