





[matrixStats]: Benchmark report

---------------------------------------



# colSums() and rowSums() benchmarks

This report benchmark the performance of colSums() and rowSums() against alternative methods.

## Alternative methods

* .colSums() and .rowSums()
* apply() + sum()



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
Ncells  780685 41.7    1442291 77.1  1442291  77.1
Vcells 1111621  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779333 41.7    1442291 77.1  1442291  77.1
Vcells 1108099  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.002053| 0.0024865| 0.0030039| 0.0028400| 0.003145| 0.013724|
|1  |colSums   | 0.004390| 0.0050545| 0.0057252| 0.0057000| 0.006291| 0.011945|
|3  |apply+sum | 0.027371| 0.0290210| 0.0303158| 0.0295335| 0.030245| 0.074463|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000| 1.0000000|
|1  |colSums   |  2.138334|  2.032777|  1.905951|  2.007042| 2.000318| 0.8703731|
|3  |apply+sum | 13.332197| 11.671426| 10.092244| 10.399120| 9.616852| 5.4257505|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.001813| 0.0021890| 0.0024526| 0.0024400| 0.0026040| 0.007311|
|1  |rowSums   | 0.003894| 0.0044985| 0.0050663| 0.0050370| 0.0055735| 0.010296|
|3  |apply+sum | 0.026519| 0.0281000| 0.0290007| 0.0285395| 0.0289200| 0.068774|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|1  |rowSums   |  2.147821|  2.055048|  2.065672|  2.064344|  2.140361| 1.408289|
|3  |apply+sum | 14.627137| 12.836912| 11.824327| 11.696516| 11.105991| 9.406921|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x10,benchmark.png)
![](figures/rowSums,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowSums | 3.894| 4.4985| 5.06633|  5.037| 5.5735| 10.296|
|1  |colSums | 4.390| 5.0545| 5.72523|  5.700| 6.2910| 11.945|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.127375| 1.123597| 1.130055| 1.131626| 1.128734| 1.160159|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779394 41.7    1442291 77.1  1442291  77.1
Vcells 1109279  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779388 41.7    1442291 77.1  1442291  77.1
Vcells 1114322  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.010644| 0.011299| 0.0122340| 0.0117230| 0.0122460| 0.038894|
|1  |colSums   | 0.013420| 0.014005| 0.0155256| 0.0153575| 0.0159610| 0.031258|
|3  |apply+sum | 0.224891| 0.229292| 0.2614747| 0.2335850| 0.2370585| 2.865253|


|   |expr      |       min|       lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colSums   |  1.260804|  1.23949|  1.269053|  1.310032|  1.303364|  0.8036715|
|3  |apply+sum | 21.128429| 20.29312| 21.372839| 19.925360| 19.358035| 73.6682522|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.027552| 0.0282105| 0.0288581| 0.0287275| 0.0289950| 0.043765|
|1  |rowSums   | 0.029889| 0.0308005| 0.0319696| 0.0315160| 0.0323045| 0.041276|
|3  |apply+sum | 0.224453| 0.2281755| 0.2604512| 0.2303720| 0.2364840| 2.871015|


|   |expr      |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |rowSums   | 1.084821| 1.091810| 1.107817| 1.097067| 1.114140|  0.9431281|
|3  |apply+sum | 8.146523| 8.088318| 9.025224| 8.019215| 8.156027| 65.6007083|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x100,benchmark.png)
![](figures/rowSums,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 13.420| 14.0050| 15.52556| 15.3575| 15.9610| 31.258|
|2  |rowSums | 29.889| 30.8005| 31.96955| 31.5160| 32.3045| 41.276|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.227198| 2.19925| 2.059156| 2.052157| 2.023965| 1.320494|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779430 41.7    1442291 77.1  1442291  77.1
Vcells 1109519  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779424 41.7    1442291 77.1  1442291  77.1
Vcells 1114562  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.010321| 0.0108255| 0.0117637| 0.0112105| 0.0118045| 0.038428|
|1  |colSums   | 0.012753| 0.0134745| 0.0143284| 0.0139245| 0.0152665| 0.020068|
|3  |apply+sum | 0.122856| 0.1243095| 0.1418146| 0.1253795| 0.1273380| 1.656168|


|   |expr      |       min|       lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colSums   |  1.235636|  1.24470|  1.218019|  1.242095|  1.293278|  0.5222234|
|3  |apply+sum | 11.903498| 11.48303| 12.055299| 11.184113| 10.787242| 43.0979494|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.028074| 0.028782| 0.0292874| 0.0291355| 0.0295010| 0.037554|
|1  |rowSums   | 0.030451| 0.031154| 0.0322477| 0.0320625| 0.0328210| 0.044307|
|3  |apply+sum | 0.121776| 0.124021| 0.1416097| 0.1248520| 0.1270095| 1.630322|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.084669| 1.082413| 1.101077| 1.100462| 1.112539|  1.179821|
|3  |apply+sum | 4.337679| 4.308978| 4.835173| 4.285219| 4.305261| 43.412739|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x10,benchmark.png)
![](figures/rowSums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 12.753| 13.4745| 14.32837| 13.9245| 15.2665| 20.068|
|2  |rowSums | 30.451| 31.1540| 32.24769| 32.0625| 32.8210| 44.307|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.387752| 2.312071| 2.250618| 2.302596| 2.149871| 2.207843|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779468 41.7    1442291 77.1  1442291  77.1
Vcells 1110208  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779462 41.7    1442291 77.1  1442291  77.1
Vcells 1115251  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012991| 0.0135920| 0.0146591| 0.0140605| 0.0147670| 0.031464|
|1  |colSums   | 0.015612| 0.0165085| 0.0181733| 0.0178245| 0.0190375| 0.029290|
|3  |apply+sum | 1.090027| 1.1284540| 1.2027017| 1.1561420| 1.2141575| 2.656277|


|   |expr      |       min|        lq|      mean|   median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.0000000|
|1  |colSums   |  1.201755|  1.214575|  1.239733|  1.26770|  1.289192|  0.9309052|
|3  |apply+sum | 83.906320| 83.023396| 82.044884| 82.22624| 82.221000| 84.4227371|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.028372| 0.0290430| 0.0297964| 0.0294070| 0.0298950| 0.039992|
|1  |rowSums   | 0.030589| 0.0314755| 0.0328490| 0.0326645| 0.0335545| 0.045244|
|3  |apply+sum | 1.085147| 1.1319960| 1.2022986| 1.1606270| 1.2166930| 2.507782|


|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  1.07814|  1.083755|  1.102446|  1.110773|  1.122412|  1.131326|
|3  |apply+sum | 38.24711| 38.976552| 40.350396| 39.467712| 40.698879| 62.707091|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x1000,benchmark.png)
![](figures/rowSums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 15.612| 16.5085| 18.17333| 17.8245| 19.0375| 29.290|
|2  |rowSums | 30.589| 31.4755| 32.84899| 32.6645| 33.5545| 45.244|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 1.959326| 1.906624| 1.807538| 1.832562| 1.762548| 1.544691|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779501 41.7    1442291 77.1  1442291  77.1
Vcells 1110617  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779495 41.7    1442291 77.1  1442291  77.1
Vcells 1160660  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.087620| 0.0882745| 0.0898465| 0.0889575| 0.0905625| 0.103209|
|1  |colSums   | 0.091489| 0.0921555| 0.0943290| 0.0932080| 0.0954800| 0.117141|
|3  |apply+sum | 2.063036| 2.0982525| 2.4807855| 2.1269745| 2.1789250| 5.054964|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.044157|  1.043965|  1.049891|  1.047781|  1.054299|  1.134988|
|3  |apply+sum | 23.545264| 23.769633| 27.611379| 23.910008| 24.059903| 48.977938|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.254866| 0.255942| 0.2627914| 0.2605575| 0.2636005| 0.318463|
|1  |rowSums   | 0.258534| 0.259794| 0.2669538| 0.2649905| 0.2680630| 0.328673|
|3  |apply+sum | 2.075074| 2.112560| 2.5113711| 2.1612215| 2.2975210| 5.447862|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowSums   | 1.014392| 1.01505| 1.015839| 1.017014| 1.016929|  1.03206|
|3  |apply+sum | 8.141823| 8.25406| 9.556520| 8.294605| 8.715920| 17.10673|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x1000,benchmark.png)
![](figures/rowSums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|---------:|--------:|-------:|-------:|
|1  |colSums |  91.489|  92.1555|  94.32898|  93.2080|  95.480| 117.141|
|2  |rowSums | 258.534| 259.7940| 266.95377| 264.9905| 268.063| 328.673|


|   |expr    |      min|       lq|     mean|   median|      uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowSums | 2.825848| 2.819083| 2.830029| 2.843002| 2.80753| 2.80579|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779538 41.7    1442291 77.1  1442291  77.1
Vcells 1111178  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779532 41.7    1442291 77.1  1442291  77.1
Vcells 1161221  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |.colSums  | 0.086471| 0.0872125| 0.0893065| 0.087593| 0.0895520|  0.135439|
|1  |colSums   | 0.090543| 0.0910545| 0.0934196| 0.091791| 0.0941325|  0.114925|
|3  |apply+sum | 1.051206| 1.0570455| 1.7783655| 1.069935| 1.0942630| 54.775923|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colSums   |  1.047091|  1.044053|  1.046056|  1.047926|  1.051149|   0.848537|
|3  |apply+sum | 12.156746| 12.120344| 19.913055| 12.214846| 12.219303| 404.432424|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.260217| 0.2612045| 0.2694001| 0.2674075| 0.2696485| 0.326906|
|1  |rowSums   | 0.263586| 0.2644910| 0.2728918| 0.2679755| 0.2744760| 0.335701|
|3  |apply+sum | 1.057421| 1.0690310| 1.3021965| 1.0963220| 1.1602335| 2.818512|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.012947| 1.012582| 1.012961| 1.002124| 1.017903| 1.026904|
|3  |apply+sum | 4.063612| 4.092697| 4.833689| 4.099818| 4.302763| 8.621781|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x100,benchmark.png)
![](figures/rowSums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colSums |  90.543|  91.0545|  93.41963|  91.7910|  94.1325| 114.925|
|2  |rowSums | 263.586| 264.4910| 272.89184| 267.9755| 274.4760| 335.701|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.911169| 2.904755| 2.92114| 2.919409| 2.915847| 2.921044|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x100,benchmark.png)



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
Ncells  779583 41.7    1442291 77.1  1442291  77.1
Vcells 1227576  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779568 41.7    1442291 77.1  1442291  77.1
Vcells 1227704  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.001961| 0.0024370| 0.0028106| 0.0027400| 0.0031180| 0.009464|
|1  |colSums   | 0.004303| 0.0049010| 0.0057142| 0.0054120| 0.0061810| 0.015027|
|3  |apply+sum | 0.027212| 0.0287975| 0.0304675| 0.0291455| 0.0295565| 0.069667|


|   |expr      |       min|        lq|      mean|    median|       uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|1  |colSums   |  2.194289|  2.011079|  2.033129|  1.975183| 1.982360| 1.587806|
|3  |apply+sum | 13.876594| 11.816783| 10.840416| 10.637044| 9.479314| 7.361264|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.001942| 0.0022860| 0.0026157| 0.0024490| 0.0026590| 0.011212|
|1  |rowSums   | 0.003963| 0.0045350| 0.0050802| 0.0050445| 0.0055995| 0.010367|
|3  |apply+sum | 0.027770| 0.0286855| 0.0295333| 0.0290550| 0.0295620| 0.069725|


|   |expr      |      min|        lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|--------:|--------:|---------:|---------:|
|2  |.rowSums  |  1.00000|  1.000000|  1.00000|  1.00000|  1.000000| 1.0000000|
|1  |rowSums   |  2.04068|  1.983815|  1.94221|  2.05982|  2.105867| 0.9246343|
|3  |apply+sum | 14.29969| 12.548338| 11.29096| 11.86403| 11.117713| 6.2187834|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x10,benchmark.png)
![](figures/rowSums,double,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowSums | 3.963| 4.535| 5.08016| 5.0445| 5.5995| 10.367|
|1  |colSums | 4.303| 4.901| 5.71421| 5.4120| 6.1810| 15.027|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.085794| 1.080706| 1.124809| 1.072852| 1.103849| 1.449503|
_Figure: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779610 41.7    1442291 77.1  1442291  77.1
Vcells 1227586  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779604 41.7    1442291 77.1  1442291  77.1
Vcells 1237629  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.009662| 0.0104900| 0.0110813| 0.0110440| 0.0114230| 0.014270|
|1  |colSums   | 0.012822| 0.0138835| 0.0148034| 0.0145980| 0.0151110| 0.032987|
|3  |apply+sum | 0.233808| 0.2362225| 0.2701046| 0.2414585| 0.2568705| 2.548203|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colSums   |  1.327054|  1.323499|  1.335895|  1.321804|  1.322857|   2.311633|
|3  |apply+sum | 24.198717| 22.518828| 24.374811| 21.863319| 22.487131| 178.570638|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.027641| 0.0281800| 0.0290472| 0.0286570| 0.0289965| 0.047911|
|1  |rowSums   | 0.030137| 0.0307675| 0.0321926| 0.0318655| 0.0322965| 0.058173|
|3  |apply+sum | 0.228291| 0.2335055| 0.2615049| 0.2367385| 0.2402865| 2.511626|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.090301| 1.091820| 1.108287| 1.111962| 1.113807|  1.214189|
|3  |apply+sum | 8.259144| 8.286214| 9.002764| 8.261105| 8.286741| 52.422742|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x100,benchmark.png)
![](figures/rowSums,double,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 12.822| 13.8835| 14.80345| 14.5980| 15.1110| 32.987|
|2  |rowSums | 30.137| 30.7675| 32.19262| 31.8655| 32.2965| 58.173|


|   |expr    |      min|      lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|-------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.350413| 2.21612| 2.17467| 2.182867| 2.137284| 1.763513|
_Figure: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779646 41.7    1442291 77.1  1442291  77.1
Vcells 1228441  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779640 41.7    1442291 77.1  1442291  77.1
Vcells 1238484  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.010300| 0.0106240| 0.0113555| 0.0109055| 0.0118325| 0.020283|
|1  |colSums   | 0.012881| 0.0135465| 0.0144869| 0.0139690| 0.0152550| 0.021950|
|3  |apply+sum | 0.128978| 0.1307965| 0.1494076| 0.1317860| 0.1348615| 1.596310|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.250582|  1.275085|  1.275757|  1.280913|  1.289246|  1.082187|
|3  |apply+sum | 12.522136| 12.311417| 13.157241| 12.084361| 11.397549| 78.701869|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.025825| 0.0283485| 0.0289339| 0.0288015| 0.0294910| 0.036902|
|1  |rowSums   | 0.030274| 0.0312005| 0.0324277| 0.0319015| 0.0326780| 0.058047|
|3  |apply+sum | 0.129593| 0.1314285| 0.1491341| 0.1325240| 0.1348245| 1.576795|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.172275| 1.100605| 1.120753| 1.107633| 1.108067|  1.573004|
|3  |apply+sum | 5.018122| 4.636171| 5.154302| 4.601288| 4.571717| 42.729256|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x10,benchmark.png)
![](figures/rowSums,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colSums | 12.881| 13.5465| 14.48691| 13.9690| 15.255| 21.950|
|2  |rowSums | 30.274| 31.2005| 32.42774| 31.9015| 32.678| 58.047|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowSums | 2.350283| 2.303215| 2.238417| 2.283735| 2.142117| 2.64451|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779684 41.7    1442291 77.1  1442291  77.1
Vcells 1229470  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779678 41.7    1442291 77.1  1442291  77.1
Vcells 1239513  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.010206| 0.0108135| 0.0119843| 0.011303| 0.0123125| 0.021442|
|1  |colSums   | 0.013205| 0.0138650| 0.0156750| 0.015285| 0.0163190| 0.025206|
|3  |apply+sum | 1.067046| 1.1401715| 1.2145307| 1.159093| 1.2023700| 2.574840|


|   |expr      |        min|         lq|       mean|     median|        uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|---------:|----------:|
|2  |.colSums  |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|
|1  |colSums   |   1.293847|   1.282194|   1.307956|   1.352296|  1.325401|   1.175543|
|3  |apply+sum | 104.550852| 105.439636| 101.343232| 102.547333| 97.654416| 120.083947|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.rowSums  | 0.028171| 0.028903| 0.0301368| 0.029521| 0.0303085| 0.050113|
|1  |rowSums   | 0.031294| 0.032084| 0.0338125| 0.032888| 0.0338525| 0.073325|
|3  |apply+sum | 1.065522| 1.140930| 1.2121195| 1.165483| 1.2083755| 2.596234|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  1.110859|  1.110058|  1.121968|  1.114054|  1.116931|  1.463193|
|3  |apply+sum | 37.823364| 39.474449| 40.220565| 39.479794| 39.869195| 51.807595|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x1000,benchmark.png)
![](figures/rowSums,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colSums | 13.205| 13.865| 15.67498| 15.285| 16.3190| 25.206|
|2  |rowSums | 31.294| 32.084| 33.81255| 32.888| 33.8525| 73.325|


|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowSums | 2.36986| 2.314028| 2.157103| 2.151652| 2.074422| 2.90903|
_Figure: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779717 41.7    1442291 77.1  1442291  77.1
Vcells 1229491  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779711 41.7    1442291 77.1  1442291  77.1
Vcells 1329534 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.076286| 0.078158| 0.0821641| 0.0802025| 0.0847625| 0.130201|
|1  |colSums   | 0.081080| 0.083536| 0.0880990| 0.0865505| 0.0901945| 0.148394|
|3  |apply+sum | 2.109099| 2.193131| 2.8768683| 2.3116635| 4.1330670| 5.251689|


|   |expr      |       min|        lq|      mean|   median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|
|1  |colSums   |  1.062842|  1.068809|  1.072232|  1.07915|  1.064085|  1.13973|
|3  |apply+sum | 27.647262| 28.060231| 35.013702| 28.82284| 48.760560| 40.33524|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  | 0.255012| 0.255975| 0.2608236| 0.2575635| 0.2627965|  0.304027|
|1  |rowSums   | 0.258699| 0.259552| 0.2651716| 0.2619480| 0.2665790|  0.312194|
|3  |apply+sum | 2.118633| 2.201922| 3.4276747| 2.2644880| 4.2189890| 59.212131|


|   |expr      |      min|       lq|     mean|   median|        uq|        max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|----------:|
|2  |.rowSums  | 1.000000| 1.000000|  1.00000| 1.000000|  1.000000|   1.000000|
|1  |rowSums   | 1.014458| 1.013974|  1.01667| 1.017023|  1.014393|   1.026863|
|3  |apply+sum | 8.307974| 8.602098| 13.14173| 8.791960| 16.054205| 194.759449|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x1000,benchmark.png)
![](figures/rowSums,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colSums |  81.080|  83.536|  88.09895|  86.5505|  90.1945| 148.394|
|2  |rowSums | 258.699| 259.552| 265.17161| 261.9480| 266.5790| 312.194|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 3.190663| 3.107068| 3.009929| 3.026534| 2.955602| 2.103818|
_Figure: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779754 41.7    1442291 77.1  1442291  77.1
Vcells 1230712  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779748 41.7    1442291 77.1  1442291  77.1
Vcells 1330755 10.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |.colSums  | 0.085417| 0.0863105| 0.0898240| 0.0884265| 0.091550|  0.118220|
|1  |colSums   | 0.089205| 0.0905005| 0.0944723| 0.0926835| 0.096801|  0.119298|
|3  |apply+sum | 1.116546| 1.1404710| 2.0972298| 1.1796765| 2.485203| 56.246738|


|   |expr      |       min|        lq|     mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|1  |colSums   |  1.044347|  1.048546|  1.05175|  1.048142|  1.057357|   1.009119|
|3  |apply+sum | 13.071707| 13.213584| 23.34822| 13.340758| 27.145849| 475.780223|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.rowSums  | 0.260023| 0.260850| 0.2653290| 0.261822| 0.2675825| 0.327705|
|1  |rowSums   | 0.263317| 0.264240| 0.2704907| 0.265994| 0.2712365| 0.342811|
|3  |apply+sum | 1.125968| 1.156738| 1.5903964| 1.190516| 2.5257065| 2.755785|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.012668| 1.012996| 1.019454| 1.015934| 1.013656| 1.046096|
|3  |apply+sum | 4.330263| 4.434497| 5.994054| 4.547041| 9.438982| 8.409347|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x100,benchmark.png)
![](figures/rowSums,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colSums |  89.205|  90.5005|  94.47231|  92.6835|  96.8010| 119.298|
|2  |rowSums | 263.317| 264.2400| 270.49070| 265.9940| 271.2365| 342.811|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.951819| 2.919763| 2.863174| 2.869918| 2.802001| 2.873569|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x100,benchmark.png)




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
Total processing time was 10.92 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:22:30 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



