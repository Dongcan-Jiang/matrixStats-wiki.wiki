





[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks

This report benchmark the performance of colProds() and rowProds() against alternative methods.

## Alternative methods

* colProds()/rowProds() using method="expSumLog"
* apply() + prod()
* apply() + product()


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
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.013132| 0.0146945| 0.0153066| 0.0152870| 0.0159525| 0.017609|
|3  |apply+prod            | 0.027440| 0.0293895| 0.0309337| 0.0305305| 0.0316690| 0.074500|
|2  |colProds w/ expSumLog | 0.037687| 0.0390575| 0.0416071| 0.0404335| 0.0414360| 0.129607|
|4  |apply+product         | 0.059063| 0.0608680| 0.0633000| 0.0622945| 0.0634755| 0.129912|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 2.089552| 2.000034| 2.020945| 1.997154| 1.985206| 4.230791|
|2  |colProds w/ expSumLog | 2.869860| 2.657967| 2.718252| 2.644960| 2.597461| 7.360270|
|4  |apply+product         | 4.497639| 4.142230| 4.135482| 4.074998| 3.979032| 7.377591|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.012505| 0.0142710| 0.0165957| 0.0151155| 0.0160815| 0.127865|
|3  |apply+prod            | 0.027897| 0.0300480| 0.0312607| 0.0311825| 0.0321220| 0.048715|
|2  |rowProds w/ expSumLog | 0.038087| 0.0394095| 0.0414131| 0.0407925| 0.0422950| 0.062879|
|4  |apply+product         | 0.059088| 0.0611990| 0.0646173| 0.0623445| 0.0652495| 0.113763|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 2.230868| 2.105529| 1.883670| 2.062949| 1.997451| 0.3809878|
|2  |rowProds w/ expSumLog | 3.045742| 2.761509| 2.495419| 2.698720| 2.630041| 0.4917608|
|4  |apply+product         | 4.725150| 4.288347| 3.893629| 4.124541| 4.057426| 0.8897118|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowProds w/ direct | 12.505| 14.2710| 16.59566| 15.1155| 16.0815| 127.865|
|1  |colProds w/ direct | 13.132| 14.6945| 15.30656| 15.2870| 15.9525|  17.609|


|   |expr               |     min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|-------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowProds w/ direct | 1.00000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colProds w/ direct | 1.05014| 1.029676| 0.9223231| 1.011346| 0.9919784| 0.1377156|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.177648| 0.1809035| 0.2096775| 0.1834690| 0.1889320| 2.587324|
|3  |apply+prod            | 0.232236| 0.2398090| 0.2728388| 0.2462110| 0.2544405| 2.662983|
|2  |colProds w/ expSumLog | 0.778933| 0.7903610| 0.8090894| 0.7960080| 0.8141775| 0.937709|
|4  |apply+product         | 0.902699| 0.9167580| 1.0377562| 0.9288995| 0.9520740| 3.538284|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.307282| 1.325618| 1.301231| 1.341976| 1.346731| 1.0292422|
|2  |colProds w/ expSumLog | 4.384699| 4.368965| 3.858732| 4.338651| 4.309368| 0.3624243|
|4  |apply+product         | 5.081391| 5.067663| 4.949296| 5.062978| 5.039242| 1.3675458|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.150206| 0.1551640| 0.1862431| 0.1589670| 0.1642730| 2.595456|
|3  |apply+prod            | 0.233818| 0.2391260| 0.2982674| 0.2466360| 0.2544190| 2.737169|
|2  |rowProds w/ expSumLog | 0.765510| 0.7741350| 0.8224308| 0.7848505| 0.7988885| 3.557684|
|4  |apply+product         | 0.903000| 0.9123525| 0.9863512| 0.9235065| 0.9476305| 3.483741|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.556649| 1.541118| 1.601496| 1.551492| 1.548757| 1.054600|
|2  |rowProds w/ expSumLog | 5.096401| 4.989141| 4.415900| 4.937191| 4.863176| 1.370736|
|4  |apply+product         | 6.011744| 5.879924| 5.296043| 5.809423| 5.768632| 1.342246|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|      uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|-------:|--------:|
|2  |rowProds w/ direct | 150.206| 155.1640| 186.2431| 158.967| 164.273| 2595.456|
|1  |colProds w/ direct | 177.648| 180.9035| 209.6775| 183.469| 188.932| 2587.324|


|   |expr               |      min|       lq|     mean|   median|      uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colProds w/ direct | 1.182696| 1.165886| 1.125827| 1.154133| 1.15011| 0.9968668|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colProds w/ direct    | 0.092832| 0.0945410| 0.1127632| 0.096011| 0.1020755|  1.581087|
|3  |apply+prod            | 0.135166| 0.1379395| 0.6825141| 0.143583| 0.1511575| 53.806645|
|2  |colProds w/ expSumLog | 0.487675| 0.4914220| 0.5262774| 0.502297| 0.5348160|  1.957624|
|4  |apply+product         | 0.538068| 0.5421125| 0.5876112| 0.550909| 0.5677665|  2.003534|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.456028| 1.459044| 6.052632| 1.495485| 1.480840| 34.031426|
|2  |colProds w/ expSumLog | 5.253307| 5.197978| 4.667103| 5.231661| 5.239416|  1.238151|
|4  |apply+product         | 5.796148| 5.734152| 5.211020| 5.737978| 5.562221|  1.267188|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.060412| 0.0636835| 0.0957656| 0.065544| 0.0685860| 1.571991|
|3  |apply+prod            | 0.136595| 0.1397540| 0.1601768| 0.143196| 0.1496000| 1.597687|
|2  |rowProds w/ expSumLog | 0.459247| 0.4640655| 0.4844053| 0.477021| 0.5012135| 0.545192|
|4  |apply+product         | 0.538609| 0.5429880| 0.6005162| 0.570554| 0.5913370| 2.065011|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 2.261057| 2.194509| 1.672592| 2.184731| 2.181203| 1.0163461|
|2  |rowProds w/ expSumLog | 7.601917| 7.287060| 5.058237| 7.277874| 7.307811| 0.3468162|
|4  |apply+product         | 8.915596| 8.526353| 6.270685| 8.704901| 8.621832| 1.3136277|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|      mean| median|       uq|      max|
|:--|:------------------|------:|-------:|---------:|------:|--------:|--------:|
|2  |rowProds w/ direct | 60.412| 63.6835|  95.76565| 65.544|  68.5860| 1571.991|
|1  |colProds w/ direct | 92.832| 94.5410| 112.76319| 96.011| 102.0755| 1581.087|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.536648| 1.484545| 1.177491| 1.464833| 1.488285| 1.005786|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 0.898568| 0.9732365| 1.045024| 0.998286| 1.029209| 2.454334|
|3  |apply+prod            | 1.118558| 1.1530410| 1.210347| 1.176304| 1.228806| 2.612663|
|2  |colProds w/ expSumLog | 3.396035| 3.5289050| 3.661254| 3.583938| 3.666456| 5.093127|
|4  |apply+product         | 4.137446| 4.2507335| 4.392459| 4.308191| 4.363602| 6.156927|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.244823| 1.184749| 1.158200| 1.178324| 1.193932| 1.064510|
|2  |colProds w/ expSumLog | 3.779386| 3.625948| 3.503510| 3.590091| 3.562402| 2.075156|
|4  |apply+product         | 4.604489| 4.367627| 4.203212| 4.315587| 4.239763| 2.508594|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 0.896414| 0.965832| 1.023332| 0.995551| 1.020622| 2.349598|
|3  |apply+prod            | 1.078938| 1.162359| 1.231720| 1.203688| 1.243046| 2.492409|
|2  |rowProds w/ expSumLog | 3.418898| 3.524475| 3.655152| 3.585861| 3.670643| 5.030818|
|4  |apply+product         | 4.110537| 4.271013| 4.428987| 4.342809| 4.417353| 6.056694|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.203616| 1.203480| 1.203637| 1.209067| 1.217930| 1.060781|
|2  |rowProds w/ expSumLog | 3.813972| 3.649159| 3.571813| 3.601886| 3.596478| 2.141140|
|4  |apply+product         | 4.585534| 4.422107| 4.328005| 4.362216| 4.328102| 2.577758|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowProds w/ direct | 896.414| 965.8320| 1023.332| 995.551| 1020.621| 2349.598|
|1  |colProds w/ direct | 898.568| 973.2365| 1045.024| 998.286| 1029.209| 2454.334|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.002403| 1.007666| 1.021197| 1.002747| 1.008414| 1.044576|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.731247| 1.758475|  2.132096| 1.803436| 1.876505|  4.756389|
|3  |apply+prod            | 2.152251| 2.226557|  2.789188| 2.278668| 2.456929|  5.316820|
|2  |colProds w/ expSumLog | 7.856884| 7.984617|  8.672901| 8.086493| 8.669387| 10.989419|
|4  |apply+product         | 8.883113| 9.089740| 10.239138| 9.153777| 9.784437| 65.128725|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.243180| 1.266186| 1.308191| 1.263515| 1.309311|  1.117827|
|2  |colProds w/ expSumLog | 4.538280| 4.540649| 4.067782| 4.483937| 4.619964|  2.310454|
|4  |apply+product         | 5.131049| 5.169104| 4.802381| 5.075743| 5.214180| 13.692893|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowProds w/ direct    | 1.542975| 1.650824| 2.005843| 1.689947|  1.761564|  4.418006|
|3  |apply+prod            | 2.208008| 2.315636| 2.939578| 2.380107|  3.408818|  5.320003|
|2  |rowProds w/ expSumLog | 7.681384| 7.885337| 9.052181| 7.992110|  8.628247| 63.676900|
|4  |apply+product         | 8.978809| 9.130740| 9.925831| 9.268864| 11.082904| 12.681429|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.431007| 1.402715| 1.465507| 1.408392| 1.935108|  1.204164|
|2  |rowProds w/ expSumLog | 4.978294| 4.776605| 4.512906| 4.729208| 4.898059| 14.413041|
|4  |apply+product         | 5.819154| 5.531018| 4.948458| 5.484707| 6.291512|  2.870397|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.542975| 1.650824| 2.005843| 1.689947| 1.761564| 4.418006|
|1  |colProds w/ direct | 1.731247| 1.758475| 2.132096| 1.803436| 1.876505| 4.756389|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.122019| 1.06521| 1.062943| 1.067155| 1.065249| 1.076592|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|     mean|    median|        uq|       max|
|:--|:---------------------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |colProds w/ direct    | 0.878406| 0.8948435| 1.667687| 0.9162445| 0.9478635| 55.031943|
|3  |apply+prod            | 1.184245| 1.2169335| 2.143762| 1.2495495| 1.4966680| 57.141811|
|2  |colProds w/ expSumLog | 4.866817| 4.9093350| 5.222492| 4.9835595| 5.1148705|  6.669669|
|4  |apply+product         | 5.239001| 5.2981155| 5.709763| 5.3976170| 5.7866205|  7.047020|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.348175| 1.359940| 1.285470| 1.363773| 1.578991| 1.0383390|
|2  |colProds w/ expSumLog | 5.540510| 5.486250| 3.131577| 5.439115| 5.396210| 0.1211963|
|4  |apply+product         | 5.964214| 5.920717| 3.423761| 5.891023| 6.104909| 0.1280533|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 0.594257| 0.613151| 0.8620683| 0.637804| 0.664548|  2.406345|
|3  |apply+prod            | 1.219726| 1.243297| 1.7652268| 1.286620| 2.702090|  2.919237|
|2  |rowProds w/ expSumLog | 4.620673| 4.674298| 4.9988505| 4.742614| 4.926601|  6.771937|
|4  |apply+product         | 5.271298| 5.333806| 6.2650156| 5.425356| 5.699490| 60.190338|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 2.052523| 2.027717| 2.047665| 2.017266| 4.066057|  1.213142|
|2  |rowProds w/ expSumLog | 7.775547| 7.623404| 5.798671| 7.435848| 7.413462|  2.814200|
|4  |apply+product         | 8.870401| 8.699010| 7.267423| 8.506305| 8.576491| 25.013179|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 594.257| 613.1510|  862.0683| 637.8040| 664.5480|  2406.345|
|1  |colProds w/ direct | 878.406| 894.8435| 1667.6874| 916.2445| 947.8635| 55031.943|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colProds w/ direct | 1.478158| 1.459418| 1.934519| 1.436561| 1.426328| 22.86951|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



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
Total processing time was 14.69 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colProds')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:18:16 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



