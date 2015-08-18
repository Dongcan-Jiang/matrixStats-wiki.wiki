





[matrixStats]: Benchmark report

---------------------------------------



# anyMissing() benchmarks on subsetted computation

This report benchmark the performance of anyMissing() on subsetted computation.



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
Ncells  599339 32.1    1168576  62.5  1168576  62.5
Vcells 6368379 48.6   20339856 155.2 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.001806| 0.001954| 0.0023016| 0.002050| 0.0021460| 0.010461|
|2  |anyMissing(x,idxs)  | 0.003117| 0.003206| 0.0036175| 0.003339| 0.0034500| 0.011922|
|3  |anyMissing(x[idxs]) | 0.006037| 0.006203| 0.0067936| 0.006343| 0.0065675| 0.027539|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.725914| 1.640737| 1.571749| 1.628780| 1.607642| 1.139662|
|3  |anyMissing(x[idxs]) | 3.342746| 3.174514| 2.951746| 3.094146| 3.060345| 2.632540|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  598075 32.0    1168576  62.5  1168576  62.5
Vcells 6371378 48.7   20339856 155.2 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.005336| 0.0055285| 0.0057944| 0.0056815| 0.0058405| 0.015507|
|2  |anyMissing(x,idxs)  | 0.017155| 0.0173450| 0.0176024| 0.0174925| 0.0176690| 0.025794|
|3  |anyMissing(x[idxs]) | 0.036546| 0.0372300| 0.0385568| 0.0374860| 0.0379195| 0.059970|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 3.214955| 3.137379| 3.037828| 3.078852| 3.025255| 1.663378|
|3  |anyMissing(x[idxs]) | 6.848950| 6.734196| 6.654152| 6.597906| 6.492509| 3.867286|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  598087 32.0    1168576  62.5  1168576  62.5
Vcells 6434898 49.1   20339856 155.2 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.041344| 0.0427110| 0.0450620| 0.0430065| 0.0454060| 0.071624|
|2  |anyMissing(x,idxs)  | 0.179218| 0.1846195| 0.1909859| 0.1851825| 0.1958705| 0.258207|
|3  |anyMissing(x[idxs]) | 0.384839| 0.4645710| 0.4717564| 0.4765385| 0.4979685| 0.647212|


|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 4.334801|  4.322528|  4.238294|  4.305919|  4.313758| 3.605035|
|3  |anyMissing(x[idxs]) | 9.308219| 10.877081| 10.469060| 11.080616| 10.967020| 9.036245|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  598099   32    1168576  62.5  1168576  62.5
Vcells 7064906   54   20339856 155.2 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 0.393582| 0.4082325| 0.4261688| 0.418017| 0.433651| 0.516171|
|2  |anyMissing(x,idxs)  | 3.754075| 3.8670440| 3.9712257| 3.953500| 4.046695| 4.277697|
|3  |anyMissing(x[idxs]) | 6.674752| 6.9350135| 7.3215464| 7.180793| 7.640218| 8.909761|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |anyMissing(x,idxs)  |  9.538228|  9.472651|  9.318433|  9.457749|  9.331685|  8.287364|
|3  |anyMissing(x[idxs]) | 16.958987| 16.987901| 17.179921| 17.178232| 17.618358| 17.261258|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598111   32    1168576  62.5  1168576  62.5
Vcells 13365127  102   20339856 155.2 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |        min|         lq|      mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|---------:|----------:|----------:|----------:|
|1  |anyMissing_x_S      |   3.957035|   3.992678|   4.08291|   4.051025|   4.132895|   4.628117|
|2  |anyMissing(x,idxs)  |  67.988013|  68.264894|  68.84701|  68.655139|  69.209148|  71.399349|
|3  |anyMissing(x[idxs]) | 114.274910| 117.077826| 120.56242| 117.830371| 118.732840| 161.784463|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x,idxs)  | 17.18155| 17.09752| 16.86224| 16.94760| 16.74592| 15.42730|
|3  |anyMissing(x[idxs]) | 28.87892| 29.32313| 29.52855| 29.08656| 28.72873| 34.95687|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=10000000,benchmark.png)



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
Ncells   598132   32    1168576  62.5  1168576  62.5
Vcells 11921952   91   29729912 226.9 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |anyMissing_x_S      | 0.003386| 0.0035200| 0.0036536| 0.0036185| 0.003741| 0.004723|
|2  |anyMissing(x,idxs)  | 0.004425| 0.0046055| 0.0047536| 0.0047565| 0.004831| 0.005558|
|3  |anyMissing(x[idxs]) | 0.007573| 0.0078475| 0.0082425| 0.0079645| 0.008086| 0.026455|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.306852| 1.308381| 1.301061| 1.314495| 1.291366| 1.176794|
|3  |anyMissing(x[idxs]) | 2.236562| 2.229403| 2.255993| 2.201050| 2.161454| 5.601313|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598135 32.0    1168576  62.5  1168576  62.5
Vcells 11931699 91.1   29729912 226.9 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.020987| 0.0212185| 0.0220013| 0.021336| 0.0214470| 0.048354|
|2  |anyMissing(x,idxs)  | 0.030793| 0.0311365| 0.0317910| 0.031252| 0.0313900| 0.042949|
|3  |anyMissing(x[idxs]) | 0.053115| 0.0539285| 0.0566467| 0.054361| 0.0548645| 0.088354|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |anyMissing(x,idxs)  | 1.467242| 1.467422| 1.444961| 1.464754| 1.463608| 0.8882202|
|3  |anyMissing(x[idxs]) | 2.530852| 2.541579| 2.574699| 2.547853| 2.558143| 1.8272325|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598147 32.0    1168576  62.5  1168576  62.5
Vcells 12026570 91.8   29729912 226.9 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.197206| 0.1976805| 0.2011420| 0.1980045| 0.2031895| 0.265557|
|2  |anyMissing(x,idxs)  | 0.294840| 0.2951960| 0.3009918| 0.2957860| 0.3035295| 0.471962|
|3  |anyMissing(x[idxs]) | 0.543822| 0.6779480| 0.6823794| 0.6828260| 0.6978980| 0.762230|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.495086| 1.493299| 1.496414| 1.493835| 1.493825| 1.777253|
|3  |anyMissing(x[idxs]) | 2.757634| 3.429514| 3.392526| 3.448538| 3.434715| 2.870307|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598159   32    1168576  62.5  1168576  62.5
Vcells 12971578   99   29729912 226.9 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  1.959630|  1.973000|  2.008497|  1.984082|  2.030804|  2.160193|
|2  |anyMissing(x,idxs)  |  7.004442|  7.100381|  7.192789|  7.180701|  7.258971|  7.959076|
|3  |anyMissing(x[idxs]) | 12.034656| 12.123541| 12.439539| 12.188541| 12.576066| 14.104941|


|   |expr                |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 3.57437| 3.598773| 3.581179| 3.619154| 3.574431| 3.684428|
|3  |anyMissing(x[idxs]) | 6.14129| 6.144723| 6.193455| 6.143162| 6.192652| 6.529482|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598171  32.0    1168576  62.5  1168576  62.5
Vcells 22422021 171.1   35755894 272.8 46932326 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  19.69651|  19.84833|  20.11401|  19.94629|  20.21033|  21.76564|
|2  |anyMissing(x,idxs)  |  84.26762|  84.36942|  84.69868|  84.46656|  84.90103|  86.12288|
|3  |anyMissing(x[idxs]) | 138.28548| 139.58701| 143.81066| 140.03083| 141.36063| 182.73732|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 4.278303| 4.250707| 4.210930| 4.234699| 4.200874| 3.956827|
|3  |anyMissing(x[idxs]) | 7.020813| 7.032683| 7.149776| 7.020393| 6.994476| 8.395677|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=10000000,benchmark.png)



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
Total processing time was 51.67 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('anyMissing_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:05:27 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



