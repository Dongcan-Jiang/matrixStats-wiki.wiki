





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks on multicore processing

This report benchmark the performance of colCumsums() and rowCumsums() on multicore processing.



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
> data <- rmatrices(mode = mode, scale = 20)
```

### Results

#### 20x20 integer matrix

```r
> X <- data[["20x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614644 32.9    1168576 62.5  1168576  62.5
Vcells 1292245  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613099 32.8    1168576 62.5  1168576  62.5
Vcells 1288184  9.9    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.003998| 0.004444| 0.0058959| 0.0049555| 0.006843| 0.020230|
|2  |colCumsums(mc.cores=2L) | 0.014900| 0.017980| 0.0271426| 0.0203610| 0.023802| 0.214232|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCumsums(mc.cores=2L) | 3.726863| 4.045905| 4.603617| 4.108768| 3.478299| 10.58982|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums              | 0.003952| 0.0045520| 0.0060020| 0.006520| 0.006712| 0.023433|
|2  |rowCumsums(mc.cores=2L) | 0.014724| 0.0172605| 0.0219885| 0.018829| 0.021925| 0.086702|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 3.725709| 3.79185| 3.663517| 2.887883| 3.266538| 3.699996|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+20x20 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,20x20,benchmark.png)
![](figures/rowCumsums,integer,20x20,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|    uq|    max|
|:--|:----------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colCumsums | 3.998| 4.444| 5.89592| 4.9555| 6.843| 20.230|
|2  |rowCumsums | 3.952| 4.552| 6.00202| 6.5200| 6.712| 23.433|


|   |expr       |       min|       lq|     mean|  median|        uq|      max|
|:--|:----------|---------:|--------:|--------:|-------:|---------:|--------:|
|1  |colCumsums | 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowCumsums | 0.9884942| 1.024302| 1.017996| 1.31571| 0.9808563| 1.158329|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,20x20,benchmark.png)

#### 200x200 integer matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613162 32.8    1168576 62.5  1168576  62.5
Vcells 1289060  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613156 32.8    1168576 62.5  1168576  62.5
Vcells 1309103 10.0    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.095671| 0.1076625| 0.1251098| 0.1137385| 0.1431230| 0.179542|
|2  |colCumsums(mc.cores=2L) | 0.088882| 0.1403545| 0.2038066| 0.1828805| 0.2037285| 1.375628|


|   |expr                    |       min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumsums              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 0.9290381| 1.303653| 1.629022| 1.607903| 1.42345| 7.661873|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.102353| 0.1117425| 0.1462346| 0.1151795| 0.1228995| 1.339436|
|2  |rowCumsums(mc.cores=2L) | 0.091542| 0.1101605| 0.1549944| 0.1352405| 0.1941955| 0.346713|


|   |expr                    |       min|        lq|     mean|   median|       uq|     max|
|:--|:-----------------------|---------:|---------:|--------:|--------:|--------:|-------:|
|1  |rowCumsums              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumsums(mc.cores=2L) | 0.8943753| 0.9858425| 1.059903| 1.174172| 1.580116| 0.25885|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+200x200 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,200x200,benchmark.png)
![](figures/rowCumsums,integer,200x200,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums |  95.671| 107.6625| 125.1098| 113.7385| 143.1230|  179.542|
|2  |rowCumsums | 102.353| 111.7425| 146.2346| 115.1795| 122.8995| 1339.436|


|   |expr       |      min|       lq|    mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|-------:|--------:|---------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowCumsums | 1.069843| 1.037896| 1.16885| 1.012669| 0.8586985| 7.460293|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,200x200,benchmark.png)

#### 2000x20 integer matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613192 32.8    1168576 62.5  1168576  62.5
Vcells 1289287  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613186 32.8    1168576 62.5  1168576  62.5
Vcells 1309330 10.0    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCumsums(mc.cores=2L) | 0.077574| 0.0814680| 0.1101265| 0.100658| 0.1323420| 0.209052|
|1  |colCumsums              | 0.093963| 0.1030695| 0.1325402| 0.103643| 0.1083215| 1.270432|


|   |expr                    |      min|       lq|     mean|   median|        uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|---------:|-------:|
|2  |colCumsums(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|
|1  |colCumsums              | 1.211269| 1.265153| 1.203527| 1.029655| 0.8184968| 6.07711|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCumsums(mc.cores=2L) | 0.089859| 0.1186950| 0.1796566| 0.1374175| 0.1824700| 1.640635|
|1  |rowCumsums              | 0.108870| 0.1203515| 0.1581736| 0.1433745| 0.1902945| 0.257613|


|   |expr                    |      min|       lq|      mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|2  |rowCumsums(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|1  |rowCumsums              | 1.211565| 1.013956| 0.8804217| 1.04335| 1.042881| 0.1570203|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+2000x20 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,2000x20,benchmark.png)
![](figures/rowCumsums,integer,2000x20,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums |  93.963| 103.0695| 132.5402| 103.6430| 108.3215| 1270.432|
|2  |rowCumsums | 108.870| 120.3515| 158.1736| 143.3745| 190.2945|  257.613|


|   |expr       |      min|       lq|   mean|  median|       uq|       max|
|:--|:----------|--------:|--------:|------:|-------:|--------:|---------:|
|1  |colCumsums | 1.000000| 1.000000| 1.0000| 1.00000| 1.000000| 1.0000000|
|2  |rowCumsums | 1.158648| 1.167673| 1.1934| 1.38335| 1.756757| 0.2027759|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,2000x20,benchmark.png)

#### 20x2000 integer matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613230 32.8    1168576 62.5  1168576  62.5
Vcells 1289874  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613224 32.8    1168576 62.5  1168576  62.5
Vcells 1309917 10.0    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.098076| 0.1129870| 0.1377071| 0.1166290| 0.1437315| 1.334191|
|2  |colCumsums(mc.cores=2L) | 0.109634| 0.1771535| 0.2236474| 0.2069425| 0.2454975| 1.475691|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.117847| 1.56791| 1.624081| 1.774366| 1.708028| 1.106057|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.104271| 0.111816| 0.1534006| 0.1226055| 0.1495105| 1.347346|
|2  |rowCumsums(mc.cores=2L) | 0.092499| 0.164655| 0.2139121| 0.1869800| 0.2234440| 1.412399|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 0.8871019| 1.472553| 1.394467| 1.525054| 1.494504| 1.048282|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+20x2000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,20x2000,benchmark.png)
![](figures/rowCumsums,integer,20x2000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums |  98.076| 112.987| 137.7071| 116.6290| 143.7315| 1334.191|
|2  |rowCumsums | 104.271| 111.816| 153.4006| 122.6055| 149.5105| 1347.346|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumsums | 1.063165| 0.989636| 1.113963| 1.051244| 1.040207| 1.00986|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,20x2000,benchmark.png)

#### 200x2000 integer matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613269 32.8    1168576 62.5  1168576  62.5
Vcells 1290273  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613263 32.8    1168576 62.5  1168576  62.5
Vcells 1490316 11.4    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |colCumsums(mc.cores=2L) | 0.742914| 0.8582775| 1.794760| 1.072936| 1.417803| 49.241646|
|1  |colCumsums              | 0.916931| 1.2238670| 1.593415| 1.393241| 1.916486|  3.622389|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCumsums(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums              | 1.234236| 1.425957| 0.887815| 1.298532| 1.351729| 0.0735635|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums(mc.cores=2L) | 0.728216| 0.7811115| 1.237853| 0.861931| 1.526671| 3.311515|
|1  |rowCumsums              | 0.993716| 1.0561580| 1.510735| 1.091080| 1.943691| 3.578853|


|   |expr                    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCumsums(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |rowCumsums              | 1.36459| 1.352122| 1.220447| 1.265855| 1.273156| 1.08073|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+200x2000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,200x2000,benchmark.png)
![](figures/rowCumsums,integer,200x2000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums | 993.716| 1056.158| 1510.735| 1091.080| 1943.691| 3578.853|
|1  |colCumsums | 916.931| 1223.867| 1593.415| 1393.241| 1916.486| 3622.389|


|   |expr       |       min|       lq|     mean|   median|        uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowCumsums | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colCumsums | 0.9227294| 1.158792| 1.054729| 1.276938| 0.9860037| 1.012165|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,200x2000,benchmark.png)

#### 2000x200 integer matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613303 32.8    1168576 62.5  1168576  62.5
Vcells 1290800  9.9    2684522 20.5 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613297 32.8    1168576 62.5  1168576  62.5
Vcells 1490843 11.4    2684522 20.5 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|    median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|---------:|--------:|--------:|
|2  |colCumsums(mc.cores=2L) | 0.660573| 0.745233| 1.088695| 0.7720255| 1.123800| 3.947338|
|1  |colCumsums              | 0.917944| 1.086059| 1.539146| 1.3501005| 1.696974| 3.452884|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCumsums(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums              | 1.389618| 1.457342| 1.413753| 1.748777| 1.510033| 0.8747374|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|    median|       uq|       max|
|:--|:-----------------------|--------:|---------:|--------:|---------:|--------:|---------:|
|2  |rowCumsums(mc.cores=2L) | 0.726496| 0.7926645| 1.067662| 0.8027795| 0.835919|  2.767691|
|1  |rowCumsums              | 0.980581| 1.0141445| 1.729896| 1.0323995| 1.091112| 44.674329|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowCumsums              | 1.34974| 1.279412| 1.620266| 1.286031| 1.305285| 16.14137|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+2000x200 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,2000x200,benchmark.png)
![](figures/rowCumsums,integer,2000x200,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums | 980.581| 1014.144| 1729.895| 1032.399| 1091.112| 44674.329|
|1  |colCumsums | 917.944| 1086.059| 1539.146| 1350.101| 1696.974|  3452.884|


|   |expr       |       min|       lq|      mean|   median|      uq|       max|
|:--|:----------|---------:|--------:|---------:|--------:|-------:|---------:|
|2  |rowCumsums | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|1  |colCumsums | 0.9361226| 1.070912| 0.8897334| 1.307731| 1.55527| 0.0772901|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,2000x200,benchmark.png)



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
> data <- rmatrices(mode = mode, scale = 20)
```

### Results

#### 20x20 double matrix

```r
> X <- data[["20x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613350 32.8    1168576 62.5  1168576  62.5
Vcells 1752305 13.4    3301426 25.2 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613335 32.8    1168576 62.5  1168576  62.5
Vcells 1752733 13.4    3301426 25.2 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums              | 0.003401| 0.0038505| 0.0054355| 0.005002| 0.0063760| 0.017023|
|2  |colCumsums(mc.cores=2L) | 0.014714| 0.0171455| 0.0234682| 0.018392| 0.0229685| 0.099144|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colCumsums(mc.cores=2L) | 4.326375| 4.452798| 4.317605| 3.676929| 3.602337| 5.82412|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.003485| 0.0040290| 0.0057458| 0.0060065| 0.0063835| 0.022392|
|2  |rowCumsums(mc.cores=2L) | 0.014787| 0.0177345| 0.0228434| 0.0200555| 0.0243955| 0.073977|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 4.243042| 4.401713| 3.975643| 3.338966| 3.82165| 3.303724|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+20x20 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,20x20,benchmark.png)
![](figures/rowCumsums,double,20x20,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|    max|
|:--|:----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums | 3.401| 3.8505| 5.43546| 5.0020| 6.3760| 17.023|
|2  |rowCumsums | 3.485| 4.0290| 5.74584| 6.0065| 6.3835| 22.392|


|   |expr       |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCumsums | 1.024699| 1.046358| 1.057103| 1.20082| 1.001176| 1.315397|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,20x20,benchmark.png)

#### 200x200 double matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613378 32.8    1168576 62.5  1168576  62.5
Vcells 1752316 13.4    3301426 25.2 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613372 32.8    1168576 62.5  1168576  62.5
Vcells 1792359 13.7    3301426 25.2 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.042545| 0.0442435| 0.0838993| 0.0453415| 0.0466035| 1.304125|
|2  |colCumsums(mc.cores=2L) | 0.050377| 0.0526575| 0.0910185| 0.0616770| 0.0772055| 1.311399|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.184087| 1.190175| 1.084854| 1.360277| 1.656646| 1.005578|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.043101| 0.0442090| 0.0804171| 0.0448500| 0.0745835| 1.479423|
|2  |rowCumsums(mc.cores=2L) | 0.051302| 0.0670705| 0.1425219| 0.0958785| 0.1399040| 1.448948|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.190274| 1.517123| 1.772283| 2.137759| 1.875804| 0.9794008|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+200x200 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,200x200,benchmark.png)
![](figures/rowCumsums,double,200x200,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumsums | 43.101| 44.2090| 80.41711| 44.8500| 74.5835| 1479.423|
|1  |colCumsums | 42.545| 44.2435| 83.89932| 45.3415| 46.6035| 1304.125|


|   |expr       |       min|      lq|     mean|   median|      uq|       max|
|:--|:----------|---------:|-------:|--------:|--------:|-------:|---------:|
|2  |rowCumsums | 1.0000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCumsums | 0.9871001| 1.00078| 1.043302| 1.010959| 0.62485| 0.8815092|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,200x200,benchmark.png)

#### 2000x20 double matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613408 32.8    1168576 62.5  1168576  62.5
Vcells 1753125 13.4    3301426 25.2 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613402 32.8    1168576 62.5  1168576  62.5
Vcells 1793168 13.7    3301426 25.2 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|-------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.03961| 0.0429695| 0.0974283| 0.0682435| 0.086300| 1.969243|
|2  |colCumsums(mc.cores=2L) | 0.04855| 0.0677180| 0.1498053| 0.0902895| 0.126253| 2.033051|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.225701| 1.575955| 1.537596| 1.323049| 1.462955| 1.032402|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.059541| 0.080433| 0.1392162| 0.0919370| 0.0994770| 2.049090|
|2  |rowCumsums(mc.cores=2L) | 0.076795| 0.102085| 0.1632457| 0.1239565| 0.1534085| 1.998702|


|   |expr                    |      min|       lq|     mean|   median|      uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.289783| 1.269193| 1.172606| 1.348277| 1.54215| 0.9754096|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+2000x20 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,2000x20,benchmark.png)
![](figures/rowCumsums,double,2000x20,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|      mean|  median|     uq|      max|
|:--|:----------|------:|-------:|---------:|-------:|------:|--------:|
|1  |colCumsums | 39.610| 42.9695|  97.42826| 68.2435| 86.300| 1969.243|
|2  |rowCumsums | 59.541| 80.4330| 139.21621| 91.9370| 99.477| 2049.090|


|   |expr       |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.503181| 1.871863| 1.42891| 1.347191| 1.152688| 1.040547|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,2000x20,benchmark.png)

#### 20x2000 double matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613446 32.8    1168576 62.5  1168576  62.5
Vcells 1754103 13.4    3301426 25.2 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613440 32.8    1168576 62.5  1168576  62.5
Vcells 1794146 13.7    3301426 25.2 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.043012| 0.0464155| 0.0756390| 0.0477330| 0.085914| 1.366918|
|2  |colCumsums(mc.cores=2L) | 0.061528| 0.0844870| 0.1759041| 0.1277145| 0.141667| 1.531483|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.430484| 1.820232| 2.325575| 2.675602| 1.64894| 1.120391|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums              | 0.043420| 0.0442150| 0.1008753| 0.0451085| 0.053467| 1.339044|
|2  |rowCumsums(mc.cores=2L) | 0.050141| 0.0538205| 0.0884927| 0.0664855| 0.090028| 1.403654|


|   |expr                    |     min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.15479| 1.217245| 0.8772487| 1.473902| 1.683805| 1.048251|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+20x2000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,20x2000,benchmark.png)
![](figures/rowCumsums,double,20x2000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|      mean|  median|     uq|      max|
|:--|:----------|------:|-------:|---------:|-------:|------:|--------:|
|2  |rowCumsums | 43.420| 44.2150| 100.87531| 45.1085| 53.467| 1339.044|
|1  |colCumsums | 43.012| 46.4155|  75.63895| 47.7330| 85.914| 1366.918|


|   |expr       |       min|       lq|      mean|   median|      uq|      max|
|:--|:----------|---------:|--------:|---------:|--------:|-------:|--------:|
|2  |rowCumsums | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.000000|
|1  |colCumsums | 0.9906034| 1.049768| 0.7498262| 1.058182| 1.60686| 1.020816|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,20x2000,benchmark.png)

#### 200x2000 double matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613485 32.8    1168576 62.5  1168576  62.5
Vcells 1754130 13.4    3301426 25.2 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613479 32.8    1168576 62.5  1168576  62.5
Vcells 2154173 16.5    4041711 30.9 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|1  |colCumsums              | 0.406404| 0.4904915| 1.399083| 0.570053| 1.738212| 44.854958|
|2  |colCumsums(mc.cores=2L) | 0.402471| 0.4654390| 1.027086| 0.653432| 1.792744|  2.762038|


|   |expr                    |       min|        lq|      mean|   median|       uq|       max|
|:--|:-----------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 0.9903224| 0.9489237| 0.7341138| 1.146265| 1.031373| 0.0615771|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums              | 0.426003| 0.5126275| 0.9544432| 0.6019210| 1.272474| 2.720818|
|2  |rowCumsums(mc.cores=2L) | 0.443851| 0.5365245| 1.0384649| 0.6438365| 1.455270| 3.304128|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.041896| 1.046617| 1.088032| 1.069636| 1.143654| 1.214388|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+200x2000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,200x2000,benchmark.png)
![](figures/rowCumsums,double,200x2000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|      mean|  median|       uq|       max|
|:--|:----------|-------:|--------:|---------:|-------:|--------:|---------:|
|1  |colCumsums | 406.404| 490.4915| 1399.0829| 570.053| 1738.213| 44854.958|
|2  |rowCumsums | 426.003| 512.6275|  954.4432| 601.921| 1272.474|  2720.818|


|   |expr       |      min|      lq|     mean|   median|        uq|       max|
|:--|:----------|--------:|-------:|--------:|--------:|---------:|---------:|
|1  |colCumsums | 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCumsums | 1.048225| 1.04513| 0.682192| 1.055904| 0.7320589| 0.0606581|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,200x2000,benchmark.png)

#### 2000x200 double matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613519 32.8    1168576 62.5  1168576  62.5
Vcells 1755293 13.4    4041711 30.9 46932326 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613513 32.8    1168576 62.5  1168576  62.5
Vcells 2155336 16.5    4041711 30.9 46932326 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.397067| 0.4601135| 0.8929526| 0.6017065| 0.7821665| 2.689713|
|2  |colCumsums(mc.cores=2L) | 0.438856| 0.4863585| 0.8852791| 0.6325685| 0.8431315| 2.686253|


|   |expr                    |      min|      lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.105244| 1.05704| 0.9914065| 1.051291| 1.077944| 0.9987136|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowCumsums              | 0.401105| 0.446678| 0.8615914| 0.5705445| 0.853020|  2.737564|
|2  |rowCumsums(mc.cores=2L) | 0.497142| 0.573361| 1.4451873| 0.6111770| 1.530855| 45.693559|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |rowCumsums(mc.cores=2L) | 1.239431| 1.283611| 1.677347| 1.071217| 1.79463| 16.69132|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+2000x200 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,2000x200,benchmark.png)
![](figures/rowCumsums,double,2000x200,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums | 401.105| 446.6780| 861.5914| 570.5445| 853.0200| 2737.564|
|1  |colCumsums | 397.067| 460.1135| 892.9526| 601.7065| 782.1665| 2689.713|


|   |expr       |       min|       lq|     mean|   median|        uq|       max|
|:--|:----------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowCumsums | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumsums | 0.9899328| 1.030079| 1.036399| 1.054618| 0.9169381| 0.9825206|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,2000x200,benchmark.png)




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
Total processing time was 9.82 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumsums_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:10:20 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



