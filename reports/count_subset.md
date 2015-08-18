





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
Ncells 1738350 92.9    2637877 140.9  2637877 140.9
Vcells 7166771 54.7   21490480 164.0 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |count_x_S      | 0.004000| 0.0042835| 0.0044807| 0.004428| 0.0046220| 0.007813|
|2  |count(x,idxs)  | 0.006543| 0.0067630| 0.0069658| 0.006927| 0.0070710| 0.009753|
|3  |count(x[idxs]) | 0.008500| 0.0087955| 0.0094022| 0.008962| 0.0091745| 0.040568|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |count(x,idxs)  | 1.63575| 1.578849| 1.554628| 1.564363| 1.529857| 1.248304|
|3  |count(x[idxs]) | 2.12500| 2.053344| 2.098373| 2.023939| 1.984963| 5.192372|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736813 92.8    2637877 140.9  2637877 140.9
Vcells 7168786 54.7   21490480 164.0 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004246| 0.0046585| 0.0049252| 0.0047975| 0.0049410| 0.013300|
|2  |count(x,idxs)  | 0.028066| 0.0286575| 0.0294914| 0.0291195| 0.0294200| 0.040508|
|3  |count(x[idxs]) | 0.036838| 0.0380715| 0.0422925| 0.0436525| 0.0447175| 0.071946|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |count(x,idxs)  | 6.609986| 6.151658| 5.987919| 6.069724| 5.954260| 3.045714|
|3  |count(x[idxs]) | 8.675930| 8.172480| 8.587050| 9.099010| 9.050294| 5.409474|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736825 92.8    2637877 140.9  2637877 140.9
Vcells 7232306 55.2   21490480 164.0 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004245| 0.0047425| 0.0058413| 0.0051420| 0.0066045| 0.029773|
|2  |count(x,idxs)  | 0.257188| 0.2578070| 0.2637374| 0.2589150| 0.2655940| 0.412480|
|3  |count(x[idxs]) | 0.349814| 0.3532675| 0.3898866| 0.3636105| 0.4403585| 0.525833|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |count(x,idxs)  | 60.58610| 54.36099| 45.15038| 50.35298| 40.21410| 13.85416|
|3  |count(x[idxs]) | 82.40612| 74.48972| 66.74643| 70.71383| 66.67552| 17.66140|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736837 92.8    2637877 140.9  2637877 140.9
Vcells 7862314 60.0   21490480 164.0 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |count_x_S      | 0.004113| 0.0060145| 0.0147892| 0.007018| 0.026027|  0.052217|
|2  |count(x,idxs)  | 4.685853| 4.8507830| 5.0852218| 5.051316| 5.262331|  7.067041|
|3  |count(x[idxs]) | 6.456501| 7.2037870| 7.6776182| 7.612563| 8.004311| 12.957661|


|   |expr           |      min|        lq|     mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |count_x_S      |    1.000|    1.0000|   1.0000|    1.0000|   1.0000|   1.0000|
|2  |count(x,idxs)  | 1139.279|  806.5148| 343.8472|  719.7657| 202.1874| 135.3399|
|3  |count(x[idxs]) | 1569.779| 1197.7366| 519.1372| 1084.7196| 307.5387| 248.1502|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736849  92.8    2637877 140.9  2637877 140.9
Vcells 14162322 108.1   21490480 164.0 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|     median|          uq|        max|
|:--|:--------------|----------:|-----------:|-----------:|----------:|-----------:|----------:|
|1  |count_x_S      |   0.004521|   0.0053325|   0.0164508|   0.007511|   0.0336215|   0.049466|
|2  |count(x,idxs)  |  93.172493|  93.3513895|  93.6608876|  93.474805|  93.9505810|  95.236484|
|3  |count(x[idxs]) | 111.396207| 113.3336945| 124.7045641| 114.585598| 115.5587770| 230.107654|


|   |expr           |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |count_x_S      |     1.00|     1.00|    1.000|     1.00|    1.00|    1.000|
|2  |count(x,idxs)  | 20608.82| 17506.12| 5693.384| 12445.05| 2794.36| 1925.292|
|3  |count(x[idxs]) | 24639.73| 21253.39| 7580.442| 15255.70| 3437.05| 4651.835|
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
Ncells  1736870 92.8    2637877 140.9  2637877 140.9
Vcells 12719473 97.1   31122291 237.5 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004001| 0.0043585| 0.0045756| 0.0045645| 0.0047130| 0.006941|
|2  |count(x,idxs)  | 0.008503| 0.0087335| 0.0089390| 0.0088795| 0.0091285| 0.011133|
|3  |count(x[idxs]) | 0.008863| 0.0092650| 0.0098209| 0.0094290| 0.0096495| 0.039054|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |count(x,idxs)  | 2.125219| 2.003786| 1.953600| 1.945339| 1.936877| 1.603948|
|3  |count(x[idxs]) | 2.215196| 2.125731| 2.146342| 2.065725| 2.047422| 5.626567|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736873 92.8    2637877 140.9  2637877 140.9
Vcells 12728916 97.2   31122291 237.5 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |count_x_S      | 0.004091| 0.0046125| 0.0048696| 0.004749| 0.0049185| 0.013418|
|3  |count(x[idxs]) | 0.037687| 0.0383875| 0.0399094| 0.038806| 0.0395580| 0.077007|
|2  |count(x,idxs)  | 0.045284| 0.0457400| 0.0465343| 0.045919| 0.0460700| 0.092464|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |count(x[idxs]) |  9.212173| 8.322493| 8.195633| 8.171404| 8.042696| 5.739082|
|2  |count(x,idxs)  | 11.069176| 9.916531| 9.556096| 9.669194| 9.366677| 6.891042|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736885 92.8    2637877 140.9  2637877 140.9
Vcells 12823750 97.9   31122291 237.5 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |count_x_S      | 0.004096| 0.0048215| 0.0059980| 0.0051285| 0.0068075| 0.029376|
|2  |count(x,idxs)  | 0.419872| 0.4207480| 0.4341819| 0.4222300| 0.4338320| 0.764538|
|3  |count(x[idxs]) | 0.369437| 0.5053215| 0.5114390| 0.5107725| 0.5234495| 0.763124|


|   |expr           |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |   1.00000|   1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |count(x,idxs)  | 102.50781|  87.26496| 72.38789| 82.33012| 63.72853| 26.02594|
|3  |count(x[idxs]) |  90.19458| 104.80587| 85.26839| 99.59491| 76.89306| 25.97781|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736897  92.8    2637877 140.9  2637877 140.9
Vcells 13769146 105.1   31122291 237.5 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|   median|        uq|       max|
|:--|:--------------|---------:|----------:|----------:|--------:|---------:|---------:|
|1  |count_x_S      |  0.004218|  0.0049945|  0.0157631|  0.00685|  0.031527|  0.040381|
|3  |count(x[idxs]) | 10.610305| 10.7722785| 11.1069904| 10.84052| 11.474734| 13.026292|
|2  |count(x,idxs)  | 11.422631| 11.5846715| 11.7109135| 11.65885| 11.765111| 13.079259|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |    1.000|    1.000|   1.0000|    1.000|   1.0000|   1.0000|
|3  |count(x[idxs]) | 2515.482| 2156.828| 704.6192| 1582.558| 363.9653| 322.5847|
|2  |count(x,idxs)  | 2708.068| 2319.486| 742.9317| 1702.022| 373.1757| 323.8964|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1736909  92.8    2637877 140.9  2637877 140.9
Vcells 23219154 177.2   37426749 285.6 46932326 358.1
> stats <- microbenchmark(count_x_S = count(x_S, value), `count(x,idxs)` = count(x, idxs = idxs, value), 
+     `count(x[idxs])` = count(x[idxs], value), unit = "ms")
```

_Table: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|     median|        uq|        max|
|:--|:--------------|----------:|-----------:|-----------:|----------:|---------:|----------:|
|1  |count_x_S      |   0.004376|   0.0053385|   0.0157531|   0.007539|   0.03232|   0.033842|
|3  |count(x[idxs]) | 119.271484| 120.3128305| 133.9538605| 121.707347| 122.19649| 239.254703|
|2  |count(x,idxs)  | 129.181221| 129.4235535| 129.8965324| 129.770612| 130.15965| 131.869358|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |count_x_S      |     1.00|     1.00|    1.000|     1.00|    1.000|    1.000|
|3  |count(x[idxs]) | 27255.82| 22536.82| 8503.312| 16143.70| 3780.832| 7069.757|
|2  |count(x,idxs)  | 29520.39| 24243.43| 8245.755| 17213.24| 4027.217| 3896.618|
_Figure: Benchmarking of count_x_S(), count(x,idxs)() and count(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count_x_S,double,n=10000000,benchmark.png)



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
Total processing time was 57.38 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:26:19 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



