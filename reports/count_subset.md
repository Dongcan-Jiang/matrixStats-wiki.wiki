





[matrixStats]: Benchmark report

---------------------------------------



# count() benchmarks on subsetted computation

This report benchmark the performance of count() on subsetted computation.



## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738173 92.9    2637877 140.9  2637877 140.9
Vcells 7166051 54.7   21490468 164.0 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004019| 0.0043555| 0.0045805| 0.0045215| 0.0047070| 0.006219|
|2  |count(x,idxs)  | 0.006507| 0.0068520| 0.0071204| 0.0070030| 0.0073095| 0.008580|
|3  |count(x[idxs]) | 0.008638| 0.0088650| 0.0094718| 0.0090610| 0.0093855| 0.040247|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |count(x,idxs)  | 1.619060| 1.573183| 1.554478| 1.548822| 1.552900| 1.379643|
|3  |count(x[idxs]) | 2.149291| 2.035358| 2.067841| 2.003981| 1.993945| 6.471619|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736849 92.8    2637877 140.9  2637877 140.9
Vcells 7168774 54.7   21490468 164.0 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004045| 0.0045885| 0.0048162| 0.0048020| 0.0049645| 0.006043|
|2  |count(x,idxs)  | 0.028150| 0.0285020| 0.0287891| 0.0286805| 0.0289465| 0.033745|
|3  |count(x[idxs]) | 0.036497| 0.0371305| 0.0400933| 0.0375100| 0.0443240| 0.069692|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |count_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |count(x,idxs)  | 6.959209| 6.211616| 5.977615| 5.972616| 5.830698|  5.584147|
|3  |count(x[idxs]) | 9.022744| 8.092078| 8.324761| 7.811329| 8.928190| 11.532682|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736861 92.8    2637877 140.9  2637877 140.9
Vcells 7232294 55.2   21490468 164.0 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004489| 0.0051515| 0.0063264| 0.0055605| 0.0070130| 0.030527|
|2  |count(x,idxs)  | 0.257679| 0.2622680| 0.2737568| 0.2676335| 0.2814255| 0.383388|
|3  |count(x[idxs]) | 0.360794| 0.3725720| 0.4133943| 0.3943275| 0.4593605| 0.580635|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |count(x,idxs)  | 57.40232| 50.91100| 43.27233| 48.13119| 40.12912| 12.55898|
|3  |count(x[idxs]) | 80.37291| 72.32301| 65.34463| 70.91583| 65.50128| 19.02038|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736873 92.8    2637877 140.9  2637877 140.9
Vcells 7862302 60.0   21490468 164.0 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |count_x_S      | 0.004201| 0.006110| 0.0140218| 0.006952| 0.0264155|  0.028092|
|2  |count(x,idxs)  | 3.771742| 3.898776| 4.1424382| 4.171142| 4.2640660|  5.754989|
|3  |count(x[idxs]) | 5.724493| 6.076621| 7.1600717| 6.935308| 7.6536425| 15.717767|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |    1.00|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |count(x,idxs)  |  897.82| 638.0975| 295.4278| 599.9916| 161.4229| 204.8622|
|3  |count(x[idxs]) | 1362.65| 994.5371| 510.6375| 997.5989| 289.7406| 559.5104|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736885  92.8    2637877 140.9  2637877 140.9
Vcells 14162310 108.1   21490468 164.0 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|       mean|      median|          uq|        max|
|:--|:--------------|----------:|-----------:|----------:|-----------:|-----------:|----------:|
|1  |count_x_S      |   0.004539|   0.0054485|   0.015824|   0.0075335|   0.0321985|   0.034199|
|2  |count(x,idxs)  |  91.685257|  91.8327625|  92.272900|  91.9405335|  92.5613700|  95.533948|
|3  |count(x[idxs]) | 109.221961| 111.4819340| 122.354023| 113.2815145| 114.1317905| 235.845123|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |     1.00|     1.00|    1.000|     1.00|    1.000|    1.000|
|2  |count(x,idxs)  | 20199.44| 16854.69| 5831.203| 12204.23| 2874.711| 2793.472|
|3  |count(x[idxs]) | 24063.00| 20461.03| 7732.185| 15037.04| 3544.631| 6896.258|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=10000000,benchmark.png)



## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736906 92.8    2637877 140.9  2637877 140.9
Vcells 12719462 97.1   31122273 237.5 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004011| 0.004330| 0.0045255| 0.0044735| 0.0046735| 0.006297|
|2  |count(x,idxs)  | 0.008126| 0.008461| 0.0087223| 0.0087000| 0.0089065| 0.010056|
|3  |count(x[idxs]) | 0.008433| 0.008939| 0.0094409| 0.0091255| 0.0094000| 0.036760|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |count(x,idxs)  | 2.025929| 1.954042| 1.927359| 1.944786| 1.905745| 1.596951|
|3  |count(x[idxs]) | 2.102468| 2.064434| 2.086147| 2.039902| 2.011341| 5.837701|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736909 92.8    2637877 140.9  2637877 140.9
Vcells 12728905 97.2   31122273 237.5 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |count_x_S      | 0.004079| 0.0046190| 0.0048867| 0.004876| 0.0051290| 0.006116|
|3  |count(x[idxs]) | 0.037246| 0.0381920| 0.0391159| 0.038522| 0.0388260| 0.076257|
|2  |count(x,idxs)  | 0.045202| 0.0457775| 0.0461367| 0.045992| 0.0461835| 0.048024|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |count_x_S      |  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |count(x[idxs]) |  9.13116| 8.268456| 8.004525| 7.900328| 7.569897| 12.468443|
|2  |count(x,idxs)  | 11.08164| 9.910695| 9.441245| 9.432322| 9.004387|  7.852191|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736921 92.8    2637877 140.9  2637877 140.9
Vcells 12823738 97.9   31122273 237.5 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004263| 0.0049420| 0.0059044| 0.0052955| 0.0066625| 0.030162|
|2  |count(x,idxs)  | 0.441036| 0.4416205| 0.4477258| 0.4421815| 0.4432165| 0.749211|
|3  |count(x[idxs]) | 0.367287| 0.5342280| 0.5279492| 0.5361820| 0.5387380| 0.577413|


|   |expr           |       min|        lq|     mean|    median|       uq|      max|
|:--|:--------------|---------:|---------:|--------:|---------:|--------:|--------:|
|1  |count_x_S      |   1.00000|   1.00000|  1.00000|   1.00000|  1.00000|  1.00000|
|2  |count(x,idxs)  | 103.45672|  89.36068| 75.82930|  83.50137| 66.52405| 24.83957|
|3  |count(x[idxs]) |  86.15693| 108.09955| 89.41638| 101.25238| 80.86124| 19.14372|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736933  92.8    2637877 140.9  2637877 140.9
Vcells 13769135 105.1   31122273 237.5 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |count_x_S      |  0.004237|  0.006729|  0.0164077|  0.0086785|  0.0306695|   0.039489|
|3  |count(x[idxs]) | 10.630522| 10.957027| 12.5212090| 11.0109885| 11.4478660| 132.296069|
|2  |count(x,idxs)  | 11.494646| 11.768674| 11.9372330| 11.8310270| 12.0018080|  13.629444|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |count_x_S      |    1.000|    1.000|   1.0000|    1.000|   1.0000|    1.0000|
|3  |count(x[idxs]) | 2508.974| 1628.329| 763.1305| 1268.766| 373.2655| 3350.2005|
|2  |count(x,idxs)  | 2712.921| 1748.948| 727.5389| 1363.257| 391.3271|  345.1453|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736945  92.8    2637877 140.9  2637877 140.9
Vcells 23219143 177.2   37426727 285.6 46931553 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|        mean|      median|         uq|        max|
|:--|:--------------|----------:|----------:|-----------:|-----------:|----------:|----------:|
|1  |count_x_S      |   0.004684|   0.005475|   0.0157024|   0.0075755|   0.031343|   0.040827|
|3  |count(x[idxs]) | 117.669388| 118.728454| 136.6350372| 120.1098385| 121.528801| 243.703701|
|2  |count(x,idxs)  | 128.139712| 128.291201| 129.0934141| 128.4971160| 129.381738| 133.403645|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |     1.00|     1.00|    1.000|     1.00|    1.000|    1.000|
|3  |count(x[idxs]) | 25121.56| 21685.56| 8701.544| 15855.04| 3877.383| 5969.180|
|2  |count(x,idxs)  | 27356.90| 23432.18| 8221.259| 16962.20| 4127.931| 3267.535|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=10000000,benchmark.png)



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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 57.33 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('count_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:57:11 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



