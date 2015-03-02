





[matrixStats]: Benchmark report

---------------------------------------



# sumOver() benchmarks

This report benchmark the performance of sumOver() against alternative methods.

## Alternative methods

* sum() + [()

as below

```r
> sumOver_R <- function(x, na.rm = FALSE, idxs) {
+     sum(x[idxs], na.rm = na.rm)
+ }
```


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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753491 93.7    2637877 140.9  2637877 140.9
Vcells 7221107 55.1   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 0.001155| 0.001156| 0.0014561| 0.001541| 0.001541| 0.005390|   100|a   |
|1  |sumOver | 0.005390| 0.006160| 0.0095786| 0.006545| 0.006930| 0.311429|   100| b  |


|   |expr    |      min|      lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------|--------:|-------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |sum     | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|  1.00000|   100|a   |
|1  |sumOver | 4.666667| 5.32872| 6.578205| 4.247242| 4.49708| 57.77904|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753775 93.7    2637877 140.9  2637877 140.9
Vcells 7222275 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 0.005390| 0.006545| 0.0084006| 0.006930| 0.007700| 0.074682|   100|a   |
|1  |sumOver | 0.009625| 0.010587| 0.0150834| 0.011742| 0.013474| 0.078916|   100| b  |


|   |expr    |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |sumOver | 1.785714| 1.617571| 1.795508| 1.694372| 1.74987| 1.056694|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753790 93.7    2637877 140.9  2637877 140.9
Vcells 7222903 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 0.008085| 0.008470| 0.0097865| 0.009047| 0.009625| 0.055820|   100|a   |
|1  |sumOver | 0.008854| 0.010394| 0.0120153| 0.011164| 0.011934| 0.078531|   100| b  |


|   |expr    |      min|       lq|     mean| median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 1.000000| 1.000000| 1.000000|  1.000| 1.000000| 1.000000|   100|a   |
|1  |sumOver | 1.095114| 1.227155| 1.227744|  1.234| 1.239896| 1.406861|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753802 93.7    2637877 140.9  2637877 140.9
Vcells 7223111 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.010780| 0.012897| 0.0155532| 0.0144370| 0.015784| 0.065443|   100|a   |
|sum+[() | 0.011165| 0.014629| 0.0166001| 0.0159765| 0.016939| 0.065058|   100|a   |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 1.035714| 1.134295| 1.067316| 1.106636| 1.073175| 0.994117|   100|a   |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753753 93.7    2637877 140.9  2637877 140.9
Vcells 7222705 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 0.015014| 0.018864| 0.0218509| 0.019634| 0.025407| 0.047350|   100|a   |
|1  |sumOver | 0.023868| 0.028102| 0.0302121| 0.028872| 0.030220| 0.086615|   100| b  |


|   |expr    |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:--|:-------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |sum     | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|   100|a   |
|1  |sumOver | 1.589716| 1.489716| 1.382649| 1.47051| 1.189436| 1.82925|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753826 93.7    2637877 140.9  2637877 140.9
Vcells 7223935 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.013474| 0.015014| 0.0174008| 0.0159765| 0.018094| 0.087385|   100|a   |
|sum+[() | 0.025793| 0.027718| 0.0287647| 0.0284870| 0.029257| 0.044270|   100| b  |


|expr    |      min|       lq|    mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|-------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|sum+[() | 1.914279| 1.846144| 1.65307| 1.783056| 1.616945| 0.5066087|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753838 93.7    2637877 140.9  2637877 140.9
Vcells 7225190 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.018864| 0.021173| 0.0234716| 0.0232905| 0.024638| 0.069677|   100|a   |
|sum+[() | 0.042731| 0.051200| 0.0552650| 0.0523540| 0.058899| 0.113562|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 2.265214| 2.418174| 2.354547| 2.247869| 2.390576| 1.629835|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753850 93.7    2637877 140.9  2637877 140.9
Vcells 7227198 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.027333| 0.031567| 0.0361866| 0.0348390| 0.038304| 0.103553|   100|a   |
|sum+[() | 0.079686| 0.099319| 0.1060249| 0.1035535| 0.115487| 0.118951|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 2.915377| 3.146292| 2.929946| 2.972344| 3.015011| 1.148697|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753801 93.7    2637877 140.9  2637877 140.9
Vcells 7227088 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.140509| 0.177657| 0.1905146| 0.1992150| 0.2080685| 0.241752|   100|a   |
|sum     | 0.132040| 0.178234| 0.2086767| 0.2432915| 0.2469490| 0.251376|   100| b  |


|expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum     | 0.9397263| 1.003248| 1.095332| 1.221251| 1.186864| 1.039809|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753874 93.7    2637877 140.9  2637877 140.9
Vcells 7233510 55.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.044270| 0.0458105| 0.0664478| 0.0708325| 0.0821885| 0.120492|   100|a   |
|sum+[() | 0.150132| 0.1522505| 0.2223696| 0.2303955| 0.2852520| 0.361088|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|sum+[() | 3.391281| 3.323485| 3.346532| 3.252681| 3.470705| 2.99678|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753886 93.7    2637877 140.9  2637877 140.9
Vcells 7243928 55.3   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.098549| 0.125111| 0.1455135| 0.1435890| 0.1591795| 0.239057|   100|a   |
|sum+[() | 0.427684| 0.496014| 0.5456923| 0.5608785| 0.5720430| 0.892709|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 4.339811| 3.964591| 3.750115| 3.906138| 3.593698| 3.734294|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753898 93.7    2637877 140.9  2637877 140.9
Vcells 7263936 55.5   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.180929| 0.2323205| 0.2549482| 0.2573425| 0.2767825| 0.339531|   100|a   |
|sum+[() | 0.804555| 0.9579585| 1.0781719| 1.0474605| 1.1771895| 1.420866|   100| b  |


|expr    |    min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|sumOver | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|sum+[() | 4.4468| 4.123435| 4.228984| 4.070297| 4.253121| 4.18479|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753849 93.7    2637877 140.9  2637877 140.9
Vcells 7263973 55.5   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 1.461670| 1.469369| 1.995359| 1.972312| 2.388832| 3.245932|   100| b  |
|1  |sumOver | 1.507095| 1.520761| 1.849958| 1.973852| 2.112436| 2.195008|   100|a   |


|   |expr    |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |sum     | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100| b  |
|1  |sumOver | 1.031078| 1.034975| 0.9271305| 1.000781| 0.8842964| 0.6762335|   100|a   |
_Figure: Benchmarking of sumOver() and sum() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753922 93.7    2637877 140.9  2637877 140.9
Vcells 7324395 55.9   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 0.833426| 0.9294715| 1.051160| 1.037259| 1.133112|  1.667621|   100|a   |
|sum+[() | 2.010615| 2.4590865| 3.087219| 3.063849| 3.350640| 16.630392|   100| b  |


|expr    |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 2.41247| 2.645682| 2.936965| 2.953794| 2.957023| 9.972525|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753934 93.7    2637877 140.9  2637877 140.9
Vcells 7424930 56.7   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 1.038992| 1.137539| 1.390038| 1.417786| 1.621427|  2.922955|   100|a   |
|sum+[() | 3.559284| 4.345360| 5.909747| 5.710021| 6.823116| 18.744559|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|sum+[() | 3.425709| 3.819964| 4.251499| 4.027421| 4.208093| 6.41288|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753946 93.7    2637877 140.9  2637877 140.9
Vcells 7624938 58.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|sumOver | 1.671471| 1.708811|  2.254637|  2.407503|  2.657338|  3.128136|   100|a   |
|sum+[() | 6.876431| 9.146119| 11.719309| 11.832135| 12.684615| 25.532835|   100| b  |


|expr    |   min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------|-----:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|sumOver | 1.000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|sum+[() | 4.114| 5.352329| 5.197869| 4.914693| 4.77343| 8.162316|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753897 93.7    2637877 140.9  2637877 140.9
Vcells 7624532 58.2   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 14.47234| 14.55780| 15.80640| 14.91215| 16.61172| 21.40266|   100|a   |
|1  |sumOver | 14.52354| 14.62113| 15.80692| 15.02783| 16.90102| 19.75968|   100|a   |


|   |expr    |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |sum     | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |sumOver | 1.003538| 1.00435| 1.000033| 1.007757| 1.017415| 0.9232347|   100|a   |
_Figure: Benchmarking of sumOver() and sum() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753970 93.7    2637877 140.9  2637877 140.9
Vcells 8225587 62.8   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |       min|        lq|      mean|   median|       uq|       max| neval|cld |
|:-------|---------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|sumOver |  8.333482|  9.553208|  9.970941| 10.02728| 10.55986|  13.38331|   100|a   |
|sum+[() | 25.041634| 31.211289| 37.831621| 33.60782| 38.15316| 334.52220|   100| b  |


|expr    |      min|     lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 3.004942| 3.2671| 3.794188| 3.351639| 3.613036| 24.99548|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753982 93.7    2637877 140.9  2637877 140.9
Vcells 9225595 70.4   20933925 159.8 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 10.40376| 12.10257| 13.22966| 12.98276| 13.91531|  22.36351|   100|a   |
|sum+[() | 46.34305| 54.07505| 66.12513| 58.70412| 65.75358| 335.33137|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 4.454451| 4.468065| 4.998247| 4.521697| 4.725268| 14.99458|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753994 93.7    2637877 140.9  2637877 140.9
Vcells 11225603 85.7   25739448 196.4 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|sumOver | 16.41520|  18.15019|  21.62635|  21.40497|  23.64906|  35.15745|   100|a   |
|sum+[() | 86.04065| 110.27157| 129.18727| 122.95176| 132.83910| 439.47717|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 5.241522| 6.075505| 5.973606| 5.744074| 5.617098| 12.50026|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on integer+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,integer,n=10000000,0.8,benchmark.png)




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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753945  93.7    2637877 140.9  2637877 140.9
Vcells 16781571 128.1   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 0.001540| 0.001925| 0.0021067| 0.001926| 0.002311| 0.008085|   100|a   |
|1  |sumOver | 0.009624| 0.010395| 0.0114841| 0.010779| 0.011165| 0.078147|   100| b  |


|   |expr    |      min|  lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|---:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 1.000000| 1.0| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |sumOver | 6.249351| 5.4| 5.451335| 5.596573| 4.831242| 9.665677|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754018 93.7    2637877 140.9  2637877 140.9
Vcells 12782093 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|-------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 0.00539| 0.006545| 0.0072458| 0.006931| 0.007700| 0.025793|   100|a   |
|1  |sumOver | 0.00847| 0.010010| 0.0112993| 0.010587| 0.011164| 0.080071|   100| b  |


|   |expr    |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |sumOver | 1.571429| 1.529412| 1.559439| 1.527485| 1.44987| 3.104369|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754030 93.7    2637877 140.9  2637877 140.9
Vcells 12782201 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 0.007700| 0.0082775| 0.0093554| 0.008855| 0.009625| 0.051969|   100|a   |
|1  |sumOver | 0.009625| 0.0103950| 0.0116766| 0.010780| 0.011934| 0.054279|   100| b  |


|   |expr    |  min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-------|----:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |sum+[() | 1.00| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |sumOver | 1.25| 1.255814| 1.248118| 1.217391| 1.239896| 1.04445|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754042 93.7    2637877 140.9  2637877 140.9
Vcells 12782409 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 0.011165| 0.013859| 0.0155916| 0.0148215| 0.015784| 0.079686|   100|a   |
|1  |sumOver | 0.010009| 0.013859| 0.0171929| 0.0152065| 0.017324| 0.114717|   100|a   |


|   |expr    |       min| lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |sum+[() | 1.0000000|  1| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |sumOver | 0.8964622|  1| 1.102708| 1.025976| 1.097567| 1.439613|   100|a   |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753993 93.7    2637877 140.9  2637877 140.9
Vcells 12782003 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 0.012704| 0.014245| 0.0167696| 0.015014| 0.019248| 0.057744|   100|a   |
|1  |sumOver | 0.019249| 0.020789| 0.0231482| 0.021943| 0.023868| 0.099704|   100| b  |


|   |expr    |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |sum     | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |sumOver | 1.515192| 1.459389| 1.38037| 1.461503| 1.240025| 1.726656|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754066 93.7    2637877 140.9  2637877 140.9
Vcells 12783964 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 0.015399| 0.019248| 0.0213890| 0.020403| 0.022328| 0.100474|   100|a   |
|sum+[() | 0.025023| 0.028295| 0.0320483| 0.030028| 0.031952| 0.167841|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 1.624976| 1.470023| 1.498359| 1.471744| 1.431028| 1.670492|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754078 93.7    2637877 140.9  2637877 140.9
Vcells 12784972 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:-------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 0.019633| 0.0254080| 0.0327297| 0.027333| 0.029258|  0.468489|   100|a   |
|sum+[() | 0.044271| 0.0556265| 0.1989259| 0.060246| 0.063518| 13.662783|   100|a   |


|expr    |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 2.254928| 2.18933| 6.077837| 2.204149| 2.170962| 29.16351|   100|a   |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754090 93.7    2637877 140.9  2637877 140.9
Vcells 12786980 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.016554| 0.0192490| 0.0219164| 0.0209815| 0.023483| 0.062364|   100|a   |
|sum+[() | 0.060823| 0.0639035| 0.0659782| 0.0654430| 0.066213| 0.117796|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 3.674218| 3.319835| 3.010451| 3.119081| 2.819614| 1.888846|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754041 93.7    2637877 140.9  2637877 140.9
Vcells 12786574 97.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|sumOver | 0.118567| 0.1220320| 0.1253035| 0.1235710| 0.125111| 0.167841|   100|a   |
|sum     | 0.130500| 0.1432035| 0.1444664| 0.1439735| 0.144936| 0.205182|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum     | 1.100644| 1.173491| 1.152932| 1.165107| 1.158459| 1.222478|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754114 93.7    2637877 140.9  2637877 140.9
Vcells 12792996 97.7   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.066983| 0.0754520| 0.0835206| 0.0791090| 0.0881560| 0.137430|   100|a   |
|sum+[() | 0.226738| 0.2704315| 0.2814869| 0.2873695| 0.2939135| 0.421141|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 3.385008| 3.584153| 3.370271| 3.632577| 3.334016| 3.064404|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754126 93.7    2637877 140.9  2637877 140.9
Vcells 12804127 97.7   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.066213| 0.075837| 0.0998580| 0.1050935| 0.1120225| 0.160912|   100|a   |
|sum+[() | 0.298726| 0.315278| 0.3898822| 0.3247095| 0.4740715| 0.618621|   100| b  |


|expr    |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|sum+[() | 4.511591| 4.157311| 3.904366| 3.08972| 4.231931| 3.844468|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754138 93.7    2637877 140.9  2637877 140.9
Vcells 12824135 97.9   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|sumOver | 0.123571| 0.196905| 0.2294142| 0.2184625| 0.2629245| 0.468105|   100|a   |
|sum+[() | 0.640179| 0.995684| 1.1327585| 1.0659380| 1.2718885| 4.341510|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|sum+[() | 5.180657| 5.056672| 4.937612| 4.879272| 4.837467| 9.27465|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754089 93.7    2637877 140.9  2637877 140.9
Vcells 12823729 97.9   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 1.833921| 2.027553| 2.352388| 2.101079| 2.333784| 12.364719|   100|a   |
|sum     | 2.036792| 2.244282| 2.620532| 2.322620| 2.538387|  5.361638|   100| b  |


|expr    |      min|       lq|     mean|   median|      uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|sum     | 1.110621| 1.106892| 1.113988| 1.105441| 1.08767| 0.4336239|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754162 93.7    2637877 140.9  2637877 140.9
Vcells 12884151 98.3   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 1.412397| 1.682249| 1.864398| 1.803317| 1.904560|  4.036242|   100|a   |
|sum+[() | 2.912562| 3.732899| 4.682137| 4.207546| 4.720497| 22.869724|   100| b  |


|expr    |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 2.062141| 2.218992| 2.51134| 2.333225| 2.478524| 5.666093|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754174 93.7    2637877 140.9  2637877 140.9
Vcells 12984159 99.1   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 1.510560| 1.893204| 2.124554| 1.996563| 2.434449|  3.120822|   100|a   |
|sum+[() | 4.487793| 6.588679| 7.776885| 7.261386| 8.084801| 21.531625|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 2.970947| 3.480174| 3.660479| 3.636942| 3.320998| 6.899344|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754186  93.7    2637877 140.9  2637877 140.9
Vcells 13184167 100.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|        uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|sumOver | 1.709966| 1.754043| 1.965032| 1.820447|  1.964805|  3.367193|   100|a   |
|sum+[() | 7.427685| 8.224733| 9.908509| 9.284126| 10.045756| 23.941820|   100| b  |


|expr    |      min|       lq|     mean|   median|      uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|   100|a   |
|sum+[() | 4.343762| 4.689014| 5.042415| 5.099914| 5.11285| 7.11032|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754137  93.7    2637877 140.9  2637877 140.9
Vcells 13185116 100.6   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sumOver() and sum() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 13.74824| 15.72229| 17.40334| 17.37509| 18.20293| 35.33799|   100|a   |
|sum     | 13.84179| 17.65514| 19.40693| 19.71099| 21.18805| 26.88171|   100| b  |


|expr    |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|sum     | 1.006804| 1.122937| 1.115127| 1.13444| 1.163991| 0.7607029|   100| b  |
_Figure: Benchmarking of sumOver() and sum() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754210  93.7    2637877 140.9  2637877 140.9
Vcells 13785538 105.2   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 12.31852| 12.96428| 14.21786| 13.79290| 15.37679|  17.47383|   100|a   |
|sum+[() | 28.01271| 33.10180| 40.14527| 36.78811| 41.93264| 301.81922|   100| b  |


|expr    |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 2.274031| 2.553307| 2.82358| 2.667178| 2.727009| 17.27265|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754222  93.7    2637877 140.9  2637877 140.9
Vcells 14785546 112.9   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|sumOver | 14.21789| 16.11898| 17.40892| 17.11004| 18.04490|  65.16576|   100|a   |
|sum+[() | 51.68545| 64.34350| 76.90620| 70.20615| 77.03042| 348.62691|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum+[() | 3.635241| 3.991784| 4.417633| 4.103212| 4.268818| 5.349848|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1754234  93.7    2637877 140.9  2637877 140.9
Vcells 16785554 128.1   30967337 236.3 42431529 323.8
> stats <- microbenchmark(sumOver = sumOver(x, idxs = idxs), `sum+[()` = sumOver_R(x, idxs = idxs), 
+     unit = "ms")
```

_Table: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:-------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|sumOver |  17.24362|  22.04111|  23.46034|  22.47014|  23.66003|  39.41196|   100|a   |
|sum+[() | 109.28031| 122.80336| 131.55329| 125.98462| 132.88030| 396.99829|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|sumOver | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|sum+[() | 6.337433| 5.571559| 5.607477| 5.606757| 5.616234| 10.07304|   100| b  |
_Figure: Benchmarking of sumOver() and sum+[()() on double+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sumOver,double,n=10000000,0.8,benchmark.png)




## Appendix

### Session information
```r
R Under development (unstable) (2015-02-27 r67909)
Platform: x86_64-w64-mingw32/x64 (64-bit)
Running under: Windows 7 x64 (build 7601) Service Pack 1

locale:
[1] LC_COLLATE=English_United States.1252 
[2] LC_CTYPE=English_United States.1252   
[3] LC_MONETARY=English_United States.1252
[4] LC_NUMERIC=C                          
[5] LC_TIME=English_United States.1252    

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 2.39 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('sumOver')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:47:39 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



