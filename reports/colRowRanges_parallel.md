





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks on multicore processing

This report benchmark the performance of colRanges() and rowRanges() on multicore processing.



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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777458 41.6    1442291 77.1  1442291  77.1
Vcells 1107405  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776339 41.5    1442291 77.1  1442291  77.1
Vcells 1104422  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.003289| 0.0039495| 0.0051832| 0.0057650| 0.0060560| 0.014909|
|2  |colRanges(mc.cores=2L) | 0.014107| 0.0156080| 0.0220816| 0.0172415| 0.0191725| 0.135804|


|   |expr                   |      min|       lq|     mean|  median|       uq|     max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|-------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |colRanges(mc.cores=2L) | 4.289146| 3.951893| 4.260228| 2.99072| 3.165869| 9.10886|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.003580| 0.004090| 0.0052573| 0.0056375| 0.0062860| 0.009844|
|2  |rowRanges(mc.cores=2L) | 0.014376| 0.016911| 0.0202795| 0.0173775| 0.0190855| 0.089659|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 4.015643| 4.134719| 3.857396| 3.082483| 3.036192| 9.107985|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x10,benchmark.png)
![](figures/rowRanges,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|    uq|    max|
|:--|:---------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowRanges | 3.580| 4.0900| 5.25730| 5.6375| 6.286|  9.844|
|1  |colRanges | 3.289| 3.9495| 5.18319| 5.7650| 6.056| 14.909|


|   |expr      |       min|        lq|      mean|   median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowRanges | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colRanges | 0.9187151| 0.9656479| 0.9859034| 1.022616| 0.9634108| 1.514527|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776401 41.5    1442291 77.1  1442291  77.1
Vcells 1105447  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776395 41.5    1442291 77.1  1442291  77.1
Vcells 1110490  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.022210| 0.023813| 0.0258002| 0.0246240| 0.026213| 0.045068|
|2  |colRanges(mc.cores=2L) | 0.027286| 0.029611| 0.0349411| 0.0304605| 0.032435| 0.086759|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.228546| 1.24348| 1.354294| 1.237025| 1.237363| 1.925069|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.030586| 0.031584| 0.0352078| 0.0334475| 0.0339195| 0.078273|
|2  |rowRanges(mc.cores=2L) | 0.033813| 0.036862| 0.0476596| 0.0390805| 0.0430265| 0.145128|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowRanges              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.105506| 1.16711| 1.353667| 1.168413| 1.268489| 1.854126|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x100,benchmark.png)
![](figures/rowRanges,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|1  |colRanges | 22.210| 23.813| 25.80025| 24.6240| 26.2130| 45.068|
|2  |rowRanges | 30.586| 31.584| 35.20781| 33.4475| 33.9195| 78.273|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.377127| 1.326334| 1.364631| 1.358329| 1.293995| 1.736776|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776436 41.5    1442291 77.1  1442291  77.1
Vcells 1105676  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776430 41.5    1442291 77.1  1442291  77.1
Vcells 1110719  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.018339| 0.019442| 0.0210049| 0.0213035| 0.0216840| 0.039481|
|2  |colRanges(mc.cores=2L) | 0.025828| 0.027043| 0.0311992| 0.0284570| 0.0301115| 0.079010|


|   |expr                   |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.408365| 1.390958| 1.485327| 1.33579| 1.388651| 2.001216|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.030375| 0.0344465| 0.0363506| 0.0354990| 0.0369175| 0.053260|
|2  |rowRanges(mc.cores=2L) | 0.032048| 0.0344195| 0.0495081| 0.0438565| 0.0593600| 0.165813|


|   |expr                   |      min|        lq|    mean|   median|      uq|      max|
|:--|:----------------------|--------:|---------:|-------:|--------:|-------:|--------:|
|1  |rowRanges              | 1.000000| 1.0000000| 1.00000| 1.000000| 1.00000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.055078| 0.9992162| 1.36196| 1.235429| 1.60791| 3.113275|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x10,benchmark.png)
![](figures/rowRanges,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges | 18.339| 19.4420| 21.00493| 21.3035| 21.6840| 39.481|
|2  |rowRanges | 30.375| 34.4465| 36.35059| 35.4990| 36.9175| 53.260|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.656306| 1.771757| 1.730574| 1.666346| 1.702523| 1.349003|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776471 41.5    1442291 77.1  1442291  77.1
Vcells 1106267  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776465 41.5    1442291 77.1  1442291  77.1
Vcells 1111310  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colRanges(mc.cores=2L) | 0.034845| 0.0380100| 0.0528230| 0.0433525| 0.069387| 0.108606|
|1  |colRanges              | 0.044824| 0.0471575| 0.0494246| 0.0482230| 0.050228| 0.079552|


|   |expr                   |      min|      lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|2  |colRanges(mc.cores=2L) | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanges              | 1.286383| 1.24066| 0.9356643| 1.112346| 0.723882| 0.7324826|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.038482| 0.0423195| 0.0715647| 0.0447225| 0.0978710| 0.186804|
|1  |rowRanges              | 0.049623| 0.0516575| 0.0590876| 0.0537215| 0.0545215| 0.106556|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowRanges              | 1.289512| 1.220655| 0.8256524| 1.201219| 0.5570751| 0.5704161|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+10x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x1000,benchmark.png)
![](figures/rowRanges,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colRanges | 44.824| 47.1575| 49.42464| 48.2230| 50.2280|  79.552|
|2  |rowRanges | 49.623| 51.6575| 59.08755| 53.7215| 54.5215| 106.556|


|   |expr      |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowRanges | 1.107063| 1.095425| 1.195508| 1.114022| 1.08548| 1.339451|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776508 41.5    1442291 77.1  1442291  77.1
Vcells 1106661  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776502 41.5    1442291 77.1  1442291  77.1
Vcells 1156704  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.225029| 0.2405005| 0.2648589| 0.2618890| 0.285724| 0.298131|
|2  |colRanges(mc.cores=2L) | 0.162587| 0.2930295| 0.3272696| 0.3204605| 0.352145| 0.662642|


|   |expr                   |       min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanges              | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 0.7225158| 1.218415| 1.235638| 1.22365| 1.232466| 2.222654|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.275228| 0.3174425| 0.3273618| 0.3205705| 0.3462325| 0.368025|
|2  |rowRanges(mc.cores=2L) | 0.303332| 0.3774650| 0.4225724| 0.4038165| 0.4529795| 0.901882|


|   |expr                   |      min|       lq|     mean|   median|      uq|    max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000|
|2  |rowRanges(mc.cores=2L) | 1.102112| 1.189081| 1.290842| 1.259681| 1.30831| 2.4506|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+100x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x1000,benchmark.png)
![](figures/rowRanges,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges | 225.029| 240.5005| 264.8589| 261.8890| 285.7240| 298.131|
|2  |rowRanges | 275.228| 317.4425| 327.3617| 320.5705| 346.2325| 368.025|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowRanges | 1.223078| 1.319924| 1.235985| 1.22407| 1.211772| 1.234441|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776546 41.5    1442291 77.1  1442291  77.1
Vcells 1107195  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776540 41.5    1442291 77.1  1442291  77.1
Vcells 1157238  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.159287| 0.1816450| 0.1956584| 0.1943385| 0.2112440| 0.247192|
|2  |colRanges(mc.cores=2L) | 0.217980| 0.2482265| 0.2955261| 0.2862555| 0.3141885| 0.611462|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.368473| 1.366547| 1.510419| 1.472974| 1.487325| 2.473632|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges              | 0.238559| 0.2690985| 0.3553795| 0.291412| 0.4766335| 0.526831|
|2  |rowRanges(mc.cores=2L) | 0.278145| 0.3094910| 0.3628474| 0.356079| 0.3923705| 0.800550|


|   |expr                   |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 1.165938| 1.150103| 1.021014| 1.221909| 0.8232122| 1.519557|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on integer+1000x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x100,benchmark.png)
![](figures/rowRanges,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges | 159.287| 181.6450| 195.6584| 194.3385| 211.2440| 247.192|
|2  |rowRanges | 238.559| 269.0985| 355.3795| 291.4120| 476.6335| 526.831|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.497668| 1.481453| 1.816326| 1.499507| 2.256317| 2.131262|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x100,benchmark.png)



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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776590 41.5    1442291 77.1  1442291  77.1
Vcells 1223540  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776575 41.5    1442291 77.1  1442291  77.1
Vcells 1223668  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.003772| 0.0043620| 0.0058030| 0.0056175| 0.0068805| 0.023838|
|2  |colRanges(mc.cores=2L) | 0.014837| 0.0171935| 0.0232874| 0.0183615| 0.0197485| 0.185961|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 3.933457| 3.941655| 4.012995| 3.268625| 2.870213| 7.801032|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges              | 0.004011| 0.004545| 0.0056833| 0.0050640| 0.0067660| 0.010104|
|2  |rowRanges(mc.cores=2L) | 0.014714| 0.017070| 0.0204888| 0.0176675| 0.0194785| 0.084790|


|   |expr                   |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowRanges              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowRanges(mc.cores=2L) | 3.668412| 3.755776| 3.605081| 3.488843| 2.87888| 8.391726|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x10,benchmark.png)
![](figures/rowRanges,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|     uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowRanges | 4.011| 4.545| 5.68332| 5.0640| 6.7660| 10.104|
|1  |colRanges | 3.772| 4.362| 5.80299| 5.6175| 6.8805| 23.838|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanges | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanges | 0.9404139| 0.959736| 1.021056| 1.109301| 1.016923| 2.359264|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776617 41.5    1442291 77.1  1442291  77.1
Vcells 1223550  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776611 41.5    1442291 77.1  1442291  77.1
Vcells 1233593  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.050664| 0.0551315| 0.0648537| 0.0569435| 0.068712| 0.109064|
|2  |colRanges(mc.cores=2L) | 0.051409| 0.0539300| 0.0804574| 0.0738610| 0.099159| 0.183644|


|   |expr                   |      min|        lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|---------:|--------:|--------:|-------:|--------:|
|1  |colRanges              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colRanges(mc.cores=2L) | 1.014705| 0.9782067| 1.240599| 1.297093| 1.44311| 1.683819|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.045646| 0.0490065| 0.0638779| 0.0576895| 0.076111| 0.121111|
|1  |rowRanges              | 0.057641| 0.0612340| 0.0677566| 0.0633100| 0.064186| 0.113324|


|   |expr                   |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowRanges              | 1.262783| 1.249508| 1.060719| 1.097427| 0.8433209| 0.9357036|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x100,benchmark.png)
![](figures/rowRanges,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colRanges | 50.664| 55.1315| 64.85373| 56.9435| 68.712| 109.064|
|2  |rowRanges | 57.641| 61.2340| 67.75655| 63.3100| 64.186| 113.324|


|   |expr      |      min|      lq|    mean|   median|        uq|     max|
|:--|:---------|--------:|-------:|-------:|--------:|---------:|-------:|
|1  |colRanges | 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000| 1.00000|
|2  |rowRanges | 1.137711| 1.11069| 1.04476| 1.111804| 0.9341309| 1.03906|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776652 41.5    1442291 77.1  1442291  77.1
Vcells 1224360  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776646 41.5    1442291 77.1  1442291  77.1
Vcells 1234403  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colRanges(mc.cores=2L) | 0.046685| 0.0487880| 0.0568434| 0.050523| 0.0655375| 0.103622|
|1  |colRanges              | 0.046907| 0.0503275| 0.0538883| 0.052375| 0.0527435| 0.094049|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |colRanges(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colRanges              | 1.004755| 1.031555| 0.9480125| 1.036657| 0.8047835| 0.9076161|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.043200| 0.0450995| 0.0686730| 0.0587580| 0.0818265| 0.150771|
|1  |rowRanges              | 0.053348| 0.0583355| 0.0638016| 0.0602575| 0.0608550| 0.106842|


|   |expr                   |      min|       lq|     mean|  median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|-------:|---------:|---------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|1  |rowRanges              | 1.234907| 1.293484| 0.929064| 1.02552| 0.7437077| 0.7086376|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x10 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x10,benchmark.png)
![](figures/rowRanges,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colRanges | 46.907| 50.3275| 53.88830| 52.3750| 52.7435|  94.049|
|2  |rowRanges | 53.348| 58.3355| 63.80165| 60.2575| 60.8550| 106.842|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.137314| 1.159118| 1.183961| 1.150501| 1.153792| 1.136025|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776687 41.5    1442291 77.1  1442291  77.1
Vcells 1225329  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776681 41.5    1442291 77.1  1442291  77.1
Vcells 1235372  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges              | 0.076387| 0.0813975| 0.0961346| 0.0834080| 0.1241770| 0.143968|
|2  |colRanges(mc.cores=2L) | 0.062833| 0.0827400| 0.1165123| 0.1124555| 0.1369175| 0.202534|


|   |expr                   |       min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |colRanges              | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 0.8225614| 1.016493| 1.21197| 1.348258| 1.102599| 1.406799|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.060412| 0.0641485| 0.0970422| 0.0856805| 0.127500| 0.221595|
|1  |rowRanges              | 0.078620| 0.0833245| 0.0952150| 0.0859725| 0.094956| 0.140516|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowRanges              | 1.301397| 1.298931| 0.9811716| 1.003408| 0.7447529| 0.6341118|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+10x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x1000,benchmark.png)
![](figures/rowRanges,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colRanges | 76.387| 81.3975| 96.13463| 83.4080| 124.177| 143.968|
|2  |rowRanges | 78.620| 83.3245| 95.21501| 85.9725|  94.956| 140.516|


|   |expr      |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanges | 1.029233| 1.023674| 0.990434| 1.030747| 0.7646827| 0.9760224|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776724 41.5    1442291 77.1  1442291  77.1
Vcells 1225354  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776718 41.5    1442291 77.1  1442291  77.1
Vcells 1325397 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges              | 0.512102| 0.5358430| 0.6946345| 0.5782665| 0.962801| 1.116912|
|2  |colRanges(mc.cores=2L) | 0.365723| 0.5261715| 0.6832165| 0.6909080| 0.771484| 1.498432|


|   |expr                   |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanges              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |colRanges(mc.cores=2L) | 0.7141605| 0.9819509| 0.9835626| 1.194792| 0.8012912| 1.341585|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.431194| 0.497185| 0.6034540| 0.5606725| 0.6547805| 1.108708|
|1  |rowRanges              | 0.565436| 0.602009| 0.6156532| 0.6112445| 0.6330755| 0.654093|


|   |expr                   |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowRanges              | 1.311326| 1.210835| 1.020216| 1.090199| 0.9668515| 0.5899597|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+100x1000 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x1000,benchmark.png)
![](figures/rowRanges,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 512.102| 535.843| 694.6345| 578.2665| 962.8010| 1116.912|
|2  |rowRanges | 565.436| 602.009| 615.6532| 611.2445| 633.0755|  654.093|


|   |expr      |      min|      lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|-------:|--------:|--------:|---------:|---------:|
|1  |colRanges | 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanges | 1.104147| 1.12348| 0.886298| 1.057029| 0.6575352| 0.5856263|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776763 41.5    1442291 77.1  1442291  77.1
Vcells 1226531  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `colRanges(mc.cores=2L)` = colRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776757 41.5    1442291 77.1  1442291  77.1
Vcells 1326574 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `rowRanges(mc.cores=2L)` = rowRanges(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colRanges(mc.cores=2L) | 0.336479| 0.3976805| 0.4681129| 0.4251030| 0.518179| 1.291809|
|1  |colRanges              | 0.433696| 0.4973525| 0.5676281| 0.5746265| 0.612072| 0.996933|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanges(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanges              | 1.288924| 1.250633| 1.212588| 1.351735| 1.181198| 0.7717341|
_Table: Benchmarking of rowRanges() and rowRanges(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(mc.cores=2L) | 0.32171| 0.3942875| 0.4466937| 0.4132720| 0.4359535| 0.742939|
|1  |rowRanges              | 0.52277| 0.8075720| 0.8929493| 0.9265785| 1.0097785| 1.140235|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanges(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowRanges              | 1.624973| 2.048181| 1.999019| 2.242055| 2.316253| 1.534763|
_Figure: Benchmarking of colRanges() and colRanges(mc.cores=2L)() on double+1000x100 data  as well as rowRanges() and rowRanges(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x100,benchmark.png)
![](figures/rowRanges,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 433.696| 497.3525| 567.6281| 574.6265|  612.072|  996.933|
|2  |rowRanges | 522.770| 807.5720| 892.9493| 926.5785| 1009.779| 1140.235|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges | 1.205383| 1.623742| 1.573124| 1.612488| 1.649771| 1.143743|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 8.93 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanges_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:20:42 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



