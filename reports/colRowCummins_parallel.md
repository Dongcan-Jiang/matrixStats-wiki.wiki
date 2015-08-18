





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks on multicore processing

This report benchmark the performance of colCummins() and rowCummins() on multicore processing.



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
Ncells  610932 32.7    1168576 62.5  1168576  62.5
Vcells 1288306  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609834 32.6    1168576 62.5  1168576  62.5
Vcells 1285568  9.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.003863| 0.004441| 0.0057919| 0.0050655| 0.0066255| 0.024720|
|2  |colCummins(mc.cores=2L) | 0.014686| 0.016885| 0.0245933| 0.0177525| 0.0196255| 0.126499|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 3.801709| 3.802072| 4.246181| 3.50459| 2.962116| 5.117273|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins              | 0.003718| 0.0044775| 0.0058315| 0.0061565| 0.006543| 0.023393|
|2  |rowCummins(mc.cores=2L) | 0.014918| 0.0167060| 0.0200656| 0.0175555| 0.018756| 0.074095|


|   |expr                    |      min|     lq|     mean|   median|       uq|    max|
|:--|:-----------------------|--------:|------:|--------:|--------:|--------:|------:|
|1  |rowCummins              | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowCummins(mc.cores=2L) | 4.012372| 3.7311| 3.440917| 2.851539| 2.866575| 3.1674|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+20x20 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,20x20,benchmark.png)
![](figures/rowCummins,integer,20x20,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|    max|
|:--|:----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCummins | 3.863| 4.4410| 5.79187| 5.0655| 6.6255| 24.720|
|2  |rowCummins | 3.718| 4.4775| 5.83148| 6.1565| 6.5430| 23.393|


|   |expr       |       min|       lq|     mean|   median|        uq|       max|
|:--|:----------|---------:|--------:|--------:|--------:|---------:|---------:|
|1  |colCummins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCummins | 0.9624644| 1.008219| 1.006839| 1.215378| 0.9875481| 0.9463188|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,20x20,benchmark.png)

#### 200x200 integer matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609897 32.6    1168576 62.5  1168576  62.5
Vcells 1286444  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609891 32.6    1168576 62.5  1168576  62.5
Vcells 1306487 10.0    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins              | 0.090857| 0.0993775| 0.1372395| 0.1035645| 0.133572| 1.281074|
|2  |colCummins(mc.cores=2L) | 0.070902| 0.0974220| 0.1385752| 0.1255940| 0.167512| 0.330092|


|   |expr                    |       min|        lq|     mean|   median|       uq|       max|
|:--|:-----------------------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |colCummins              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(mc.cores=2L) | 0.7803692| 0.9803225| 1.009733| 1.212713| 1.254095| 0.2576682|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.069205| 0.0724585| 0.1215206| 0.109141| 0.1307285| 1.925565|
|2  |rowCummins(mc.cores=2L) | 0.080438| 0.1038145| 0.1609811| 0.129031| 0.1679225| 1.465734|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(mc.cores=2L) | 1.162315| 1.432744| 1.324723| 1.182241| 1.284513| 0.7611968|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+200x200 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,200x200,benchmark.png)
![](figures/rowCummins,integer,200x200,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|   median|       uq|      max|
|:--|:----------|------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCummins | 90.857| 99.3775| 137.2395| 103.5645| 133.5720| 1281.074|
|2  |rowCummins | 69.205| 72.4585| 121.5206| 109.1410| 130.7285| 1925.565|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCummins | 0.7616914| 0.7291238| 0.8854643| 1.053846| 0.9787119| 1.503086|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,200x200,benchmark.png)

#### 2000x20 integer matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609927 32.6    1168576 62.5  1168576  62.5
Vcells 1286673  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609921 32.6    1168576 62.5  1168576  62.5
Vcells 1306716 10.0    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.068878| 0.0900220| 0.1415748| 0.1188830| 0.1469825| 1.946603|
|1  |colCummins              | 0.084329| 0.1077175| 0.1558290| 0.1377575| 0.1871025| 1.329010|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins              | 1.224324| 1.196569| 1.100683| 1.158765| 1.272958| 0.6827329|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.083677| 0.0847385| 0.1278202| 0.100803| 0.1203705| 1.302234|
|2  |rowCummins(mc.cores=2L) | 0.097627| 0.1388705| 0.1639253| 0.160270| 0.1892475| 0.271103|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 1.166713| 1.638812| 1.282468| 1.589933| 1.572208| 0.208183|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+2000x20 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,2000x20,benchmark.png)
![](figures/rowCummins,integer,2000x20,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|       lq|     mean|   median|       uq|      max|
|:--|:----------|------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 83.677|  84.7385| 127.8202| 100.8030| 120.3705| 1302.234|
|1  |colCummins | 84.329| 107.7175| 155.8289| 137.7575| 187.1025| 1329.010|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.007792| 1.271175| 1.219126| 1.366601| 1.554388| 1.020562|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,2000x20,benchmark.png)

#### 20x2000 integer matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609965 32.6    1168576 62.5  1168576  62.5
Vcells 1287261  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609959 32.6    1168576 62.5  1168576  62.5
Vcells 1307304 10.0    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins              | 0.138927| 0.1617545| 0.1859446| 0.1683670| 0.191267| 1.373173|
|2  |colCummins(mc.cores=2L) | 0.129705| 0.2005160| 0.2364368| 0.2135445| 0.254262| 1.488469|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 0.9336198| 1.239632| 1.271545| 1.268328| 1.329356| 1.083963|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.061300| 0.068689| 0.1037659| 0.112075| 0.1220525| 0.153298|
|2  |rowCummins(mc.cores=2L) | 0.093946| 0.112261| 0.1898782| 0.145265| 0.1893785| 2.018973|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCummins(mc.cores=2L) | 1.532561| 1.634337| 1.829871| 1.296141| 1.551615| 13.17025|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+20x2000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,20x2000,benchmark.png)
![](figures/rowCummins,integer,20x2000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins |  61.300|  68.6890| 103.7659| 112.075| 122.0525|  153.298|
|1  |colCummins | 138.927| 161.7545| 185.9446| 168.367| 191.2670| 1373.173|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins | 2.266346| 2.354882| 1.791962| 1.502271| 1.567088| 8.95754|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,20x2000,benchmark.png)

#### 200x2000 integer matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610004 32.6    1168576 62.5  1168576  62.5
Vcells 1287660  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609998 32.6    1168576 62.5  1168576  62.5
Vcells 1487703 11.4    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.574811| 0.6299730| 0.9787068| 0.6782975| 1.109778| 4.064884|
|1  |colCummins              | 0.874737| 0.9561705| 1.3558890| 1.0182520| 1.575228| 3.775788|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins              | 1.521782| 1.517796| 1.385388| 1.501188| 1.419409| 0.9288796|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins              | 0.601404| 0.6211485| 0.8066563| 0.6427515| 0.654780| 1.902068|
|2  |rowCummins(mc.cores=2L) | 0.679554| 0.8207625| 1.1569678| 0.9340595| 1.126326| 2.857649|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 1.129946| 1.321363| 1.434276| 1.45322| 1.720159| 1.502391|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+200x2000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,200x2000,benchmark.png)
![](figures/rowCummins,integer,200x2000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|      mean|    median|       uq|      max|
|:--|:----------|-------:|--------:|---------:|---------:|--------:|--------:|
|2  |rowCummins | 601.404| 621.1485|  806.6563|  642.7515|  654.780| 1902.068|
|1  |colCummins | 874.737| 956.1705| 1355.8890| 1018.2520| 1575.228| 3775.788|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.454492| 1.539359| 1.680876| 1.584208| 2.405736| 1.985096|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,200x2000,benchmark.png)

#### 2000x200 integer matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610038 32.6    1168576 62.5  1168576  62.5
Vcells 1288187  9.9    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610032 32.6    1168576 62.5  1168576  62.5
Vcells 1488230 11.4    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 0.520221| 0.6286205| 1.046887| 0.833315| 1.094959|  3.357635|
|1  |colCummins              | 0.812049| 0.9063365| 1.762927| 1.164543| 1.474679| 43.795019|


|   |expr                    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|1  |colCummins              | 1.560969| 1.441786| 1.68397| 1.397482| 1.346789| 13.04341|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on integer+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.650387| 0.6723670| 0.9154648| 0.6938145| 0.7767995| 2.150272|
|2  |rowCummins(mc.cores=2L) | 0.641703| 0.7927475| 1.1682242| 0.9215955| 1.3231870| 3.047004|


|   |expr                    |       min|      lq|   mean|   median|       uq|      max|
|:--|:-----------------------|---------:|-------:|------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.00000| 1.0000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.9866479| 1.17904| 1.2761| 1.328302| 1.703383| 1.417032|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on integer+2000x200 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,2000x200,benchmark.png)
![](figures/rowCummins,integer,2000x200,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|      mean|    median|        uq|       max|
|:--|:----------|-------:|--------:|---------:|---------:|---------:|---------:|
|2  |rowCummins | 650.387| 672.3670|  915.4647|  693.8145|  776.7995|  2150.272|
|1  |colCummins | 812.049| 906.3365| 1762.9271| 1164.5430| 1474.6785| 43795.019|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|1  |colCummins | 1.248563| 1.347979| 1.925718| 1.678465| 1.898403| 20.3672|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,2000x200,benchmark.png)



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
Ncells  610085 32.6    1168576 62.5  1168576  62.5
Vcells 1749693 13.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610070 32.6    1168576 62.5  1168576  62.5
Vcells 1750121 13.4    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins              | 0.005242| 0.0057465| 0.0070281| 0.0062640| 0.0080175| 0.017143|
|2  |colCummins(mc.cores=2L) | 0.015533| 0.0177610| 0.0214246| 0.0184295| 0.0192795| 0.114822|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colCummins(mc.cores=2L) | 2.963182| 3.090751| 3.048443| 2.94213| 2.404677| 6.697894|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.005060| 0.0054945| 0.0068099| 0.007422| 0.0076605| 0.022999|
|2  |rowCummins(mc.cores=2L) | 0.015319| 0.0163675| 0.0200503| 0.017828| 0.0186955| 0.067780|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 3.02747| 2.978888| 2.944275| 2.402048| 2.440507| 2.947085|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+20x20 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,20x20,benchmark.png)
![](figures/rowCummins,double,20x20,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|    max|
|:--|:----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCummins | 5.242| 5.7465| 7.02806|  6.264| 8.0175| 17.143|
|2  |rowCummins | 5.060| 5.4945| 6.80993|  7.422| 7.6605| 22.999|


|   |expr       |       min|        lq|     mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|--------:|--------:|---------:|--------:|
|1  |colCummins | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCummins | 0.9652804| 0.9561472| 0.968963| 1.184866| 0.9554724| 1.341597|
_Figure: Benchmarking of colCummins() and rowCummins() on double+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,20x20,benchmark.png)

#### 200x200 double matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610113 32.6    1168576 62.5  1168576  62.5
Vcells 1749704 13.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610107 32.6    1168576 62.5  1168576  62.5
Vcells 1789747 13.7    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.164579| 0.1765850| 0.2534401| 0.189332| 0.2028740| 1.457621|
|1  |colCummins              | 0.201507| 0.2078655| 0.2377972| 0.209012| 0.2178895| 1.446005|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins              | 1.224379| 1.177141| 0.9382777| 1.103944| 1.074014| 0.9920309|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins              | 0.178803| 0.189525| 0.2478489| 0.190333| 0.2148855| 1.435756|
|2  |rowCummins(mc.cores=2L) | 0.160887| 0.195320| 0.2807124| 0.243507| 0.2888255| 1.497251|


|   |expr                    |       min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCummins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.8998003| 1.030576| 1.132595| 1.279373| 1.34409| 1.042831|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+200x200 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,200x200,benchmark.png)
![](figures/rowCummins,double,200x200,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins | 178.803| 189.5250| 247.8489| 190.333| 214.8855| 1435.756|
|1  |colCummins | 201.507| 207.8655| 237.7972| 209.012| 217.8895| 1446.005|


|   |expr       |      min|       lq|      mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|-------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.000000|
|1  |colCummins | 1.126978| 1.096771| 0.9594444| 1.098138| 1.01398| 1.007138|
_Figure: Benchmarking of colCummins() and rowCummins() on double+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,200x200,benchmark.png)

#### 2000x20 double matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610145 32.6    1168576 62.5  1168576  62.5
Vcells 1750533 13.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610139 32.6    1168576 62.5  1168576  62.5
Vcells 1790576 13.7    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.178796| 0.2085685| 0.3172915| 0.235145| 0.2964255| 1.648665|
|1  |colCummins              | 0.189871| 0.2404505| 0.3295783| 0.254569| 0.3305845| 2.265961|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins              | 1.061942| 1.152861| 1.038724| 1.082604| 1.115236| 1.374422|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.19875| 0.2050525| 0.2609437| 0.2064405| 0.2166525| 1.521899|
|2  |rowCummins(mc.cores=2L) | 0.15901| 0.1925725| 0.2757853| 0.2352575| 0.2587085| 1.684589|


|   |expr                    |       min|        lq|     mean|  median|       uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|-------:|--------:|--------:|
|1  |rowCummins              | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.8000503| 0.9391375| 1.056877| 1.13959| 1.194117| 1.106899|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+2000x20 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,2000x20,benchmark.png)
![](figures/rowCummins,double,2000x20,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 198.750| 205.0525| 260.9437| 206.4405| 216.6525| 1521.899|
|1  |colCummins | 189.871| 240.4505| 329.5783| 254.5690| 330.5845| 2265.961|


|   |expr       |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 0.9553258| 1.172629| 1.263025| 1.233135| 1.525874| 1.488904|
_Figure: Benchmarking of colCummins() and rowCummins() on double+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,2000x20,benchmark.png)

#### 20x2000 double matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610183 32.6    1168576 62.5  1168576  62.5
Vcells 1751515 13.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610177 32.6    1168576 62.5  1168576  62.5
Vcells 1791558 13.7    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCummins(mc.cores=2L) | 0.189452| 0.2364545| 0.3591764| 0.295540| 0.4008240| 2.367066|
|1  |colCummins              | 0.251360| 0.2925680| 0.3855094| 0.312619| 0.3956015| 1.628369|


|   |expr                    |      min|       lq|     mean|   median|        uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCummins              | 1.326774| 1.237312| 1.073315| 1.057789| 0.9869706| 0.6879272|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins              | 0.175376| 0.2291660| 0.3304143| 0.2782635| 0.2922535| 1.835649|
|2  |rowCummins(mc.cores=2L) | 0.208891| 0.2621905| 0.3657412| 0.2897110| 0.3971110| 1.964769|


|   |expr                    |      min|       lq|     mean|   median|      uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |rowCummins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowCummins(mc.cores=2L) | 1.191104| 1.144107| 1.106917| 1.041139| 1.35879| 1.07034|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+20x2000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,20x2000,benchmark.png)
![](figures/rowCummins,double,20x2000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 175.376| 229.166| 330.4143| 278.2635| 292.2535| 1835.649|
|1  |colCummins | 251.360| 292.568| 385.5094| 312.6190| 395.6015| 1628.369|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.433263| 1.276664| 1.166746| 1.123464| 1.353625| 0.8870808|
_Figure: Benchmarking of colCummins() and rowCummins() on double+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,20x2000,benchmark.png)

#### 200x2000 double matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610222 32.6    1168576 62.5  1168576  62.5
Vcells 1751542 13.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610216 32.6    1168576 62.5  1168576  62.5
Vcells 2151585 16.5    3488340 26.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.380658| 1.430800| 2.460189| 1.511301| 2.689662| 44.506717|
|1  |colCummins              | 1.874161| 1.946314| 2.482765| 2.039430| 3.152371|  5.756181|


|   |expr                    |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins              | 1.35744| 1.360298| 1.009176| 1.349453| 1.172032| 0.1293329|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins              | 1.688849| 1.746846| 2.106196| 1.797792| 2.903584| 3.147229|
|2  |rowCummins(mc.cores=2L) | 1.404400| 1.468992| 2.200556| 1.951199| 2.684519| 5.367157|


|   |expr                    |       min|        lq|     mean|  median|        uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|-------:|---------:|--------:|
|1  |rowCummins              | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowCummins(mc.cores=2L) | 0.8315723| 0.8409399| 1.044801| 1.08533| 0.9245538| 1.705359|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+200x2000 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,200x2000,benchmark.png)
![](figures/rowCummins,double,200x2000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.688849| 1.746846| 2.106196| 1.797792| 2.903584| 3.147229|
|1  |colCummins | 1.874161| 1.946314| 2.482765| 2.039430| 3.152371| 5.756181|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.109727| 1.114188| 1.178791| 1.134408| 1.085683| 1.828968|
_Figure: Benchmarking of colCummins() and rowCummins() on double+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,200x2000,benchmark.png)

#### 2000x200 double matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610256 32.6    1168576 62.5  1168576  62.5
Vcells 1752704 13.4    3488340 26.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `colCummins(mc.cores=2L)` = colCummins(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610250 32.6    1168576 62.5  1168576  62.5
Vcells 2152747 16.5    3488340 26.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `rowCummins(mc.cores=2L)` = rowCummins(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.363981| 1.445866| 2.540213| 1.529891| 2.704831| 46.976004|
|1  |colCummins              | 1.806786| 1.904332| 2.531938| 2.109323| 3.117537|  5.824374|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colCummins(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins              | 1.324642| 1.317087| 0.9967425| 1.378741| 1.152581| 0.1239862|
_Table: Benchmarking of rowCummins() and rowCummins(mc.cores=2L)() on double+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins(mc.cores=2L) | 1.415109| 1.506225| 2.272694| 1.743033| 2.815656| 7.496791|
|1  |rowCummins              | 1.707309| 1.791228| 2.491429| 2.213287| 3.045364| 5.499228|


|   |expr                    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowCummins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |rowCummins              | 1.206486| 1.189217| 1.096245| 1.26979| 1.081582| 0.7335443|
_Figure: Benchmarking of colCummins() and colCummins(mc.cores=2L)() on double+2000x200 data  as well as rowCummins() and rowCummins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,2000x200,benchmark.png)
![](figures/rowCummins,double,2000x200,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins | 1.806786| 1.904332| 2.531938| 2.109323| 3.117537| 5.824374|
|2  |rowCummins | 1.707309| 1.791228| 2.491429| 2.213287| 3.045364| 5.499228|


|   |expr       |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colCummins | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCummins | 0.9449426| 0.9406075| 0.9840008| 1.049288| 0.9768495| 0.9441749|
_Figure: Benchmarking of colCummins() and rowCummins() on double+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,2000x200,benchmark.png)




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
Total processing time was 10.78 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCummins_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:09:13 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



