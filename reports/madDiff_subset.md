





[matrixStats]: Benchmark report

---------------------------------------



# madDiff() benchmarks on subsetted computation

This report benchmark the performance of madDiff() on subsetted computation.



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
Ncells 1738585 92.9    2637877 140.9  2637877 140.9
Vcells 7164107 54.7   20864490 159.2 46931553 358.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.063711| 0.0650155| 0.0662643| 0.0656210| 0.0662700| 0.085776|
|2  |madDiff(x,idxs)  | 0.068559| 0.0696100| 0.0707878| 0.0702055| 0.0709725| 0.081866|
|3  |madDiff(x[idxs]) | 0.068438| 0.0698305| 0.0718225| 0.0704875| 0.0713415| 0.151476|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |madDiff(x,idxs)  | 1.076094| 1.070668| 1.068264| 1.069863| 1.070960| 0.9544162|
|3  |madDiff(x[idxs]) | 1.074194| 1.074059| 1.083880| 1.074161| 1.076528| 1.7659485|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738605 92.9    2637877 140.9  2637877 140.9
Vcells 7170980 54.8   20864490 159.2 46931553 358.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.308215| 0.3131815| 0.3325244| 0.3198015| 0.3530655| 0.394008|
|3  |madDiff(x[idxs]) | 0.342839| 0.3482715| 0.3742490| 0.3747085| 0.3964130| 0.424130|
|2  |madDiff(x,idxs)  | 0.342341| 0.3457885| 0.3768582| 0.3941025| 0.3971710| 0.444012|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.112337| 1.112044| 1.125479| 1.171691| 1.122775| 1.076450|
|2  |madDiff(x,idxs)  | 1.110721| 1.104115| 1.133325| 1.232335| 1.124922| 1.126911|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738617 92.9    2637877 140.9  2637877 140.9
Vcells 7234500 55.2   20864490 159.2 46931553 358.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 2.817798| 2.830012| 2.947855| 2.864327| 2.920473| 4.674021|
|3  |madDiff(x[idxs]) | 3.201851| 3.225046| 3.440867| 3.280527| 3.412570| 5.212639|
|2  |madDiff(x,idxs)  | 3.187636| 3.231393| 3.438794| 3.296539| 3.410006| 5.661170|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.136295| 1.139588| 1.167244| 1.145305| 1.168499| 1.115236|
|2  |madDiff(x,idxs)  | 1.131251| 1.141830| 1.166541| 1.150895| 1.167621| 1.211199|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738629 92.9    2637877 140.9  2637877 140.9
Vcells 7864508 60.1   20864490 159.2 46931553 358.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 26.53072| 26.61358| 28.13082| 27.91813| 28.93237|  33.09363|
|2  |madDiff(x,idxs)  | 31.93125| 32.61496| 36.57812| 33.83775| 35.26872| 155.93446|
|3  |madDiff(x[idxs]) | 31.96129| 32.21584| 35.07058| 33.86937| 34.73188| 153.78509|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.203558| 1.225501| 1.300286| 1.212035| 1.219006| 4.711918|
|3  |madDiff(x[idxs]) | 1.204690| 1.210504| 1.246696| 1.213167| 1.200450| 4.646970|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector


```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738641  92.9    2637877 140.9  2637877 140.9
Vcells 14164516 108.1   20864490 159.2 46931553 358.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 269.9837| 275.9566| 307.0194| 279.7749| 291.3737| 415.1179|
|2  |madDiff(x,idxs)  | 379.8524| 386.3937| 414.3109| 390.6740| 397.4219| 763.0706|
|3  |madDiff(x[idxs]) | 381.2203| 388.8524| 425.3723| 391.9045| 505.0003| 523.5262|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.406945| 1.400197| 1.349462| 1.396387| 1.363959| 1.838202|
|3  |madDiff(x[idxs]) | 1.412012| 1.409107| 1.385490| 1.400785| 1.733170| 1.261151|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=10000000,benchmark.png)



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
Ncells  1738662 92.9    2637877 140.9  2637877 140.9
Vcells 12721673 97.1   42922891 327.5 53137628 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |madDiff_x_S      | 0.094074| 0.0954330| 0.0963669| 0.0959540| 0.096797| 0.104139|
|2  |madDiff(x,idxs)  | 0.099170| 0.1003575| 0.1014431| 0.1008760| 0.101682| 0.111561|
|3  |madDiff(x[idxs]) | 0.099241| 0.1002970| 0.1022688| 0.1010965| 0.102063| 0.174687|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.054170| 1.051602| 1.052676| 1.051295| 1.050466| 1.071270|
|3  |madDiff(x[idxs]) | 1.054925| 1.050968| 1.061244| 1.053593| 1.054402| 1.677441|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738665 92.9    2637877 140.9  2637877 140.9
Vcells 12731116 97.2   42922891 327.5 53137628 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |madDiff_x_S      | 0.658034| 0.7229470| 0.7265521| 0.726198| 0.7287445| 0.871415|
|2  |madDiff(x,idxs)  | 0.691027| 0.7733875| 0.7812373| 0.775896| 0.7790605| 0.849480|
|3  |madDiff(x[idxs]) | 0.690457| 0.7743725| 0.7785832| 0.777476| 0.7816005| 0.850996|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |madDiff(x,idxs)  | 1.050139| 1.069771| 1.075267| 1.068436| 1.069045| 0.9748283|
|3  |madDiff(x[idxs]) | 1.049273| 1.071133| 1.071614| 1.070612| 1.072530| 0.9765680|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738677 92.9    2637877 140.9  2637877 140.9
Vcells 12825952 97.9   42922891 327.5 53137628 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 6.122527| 6.156308| 6.385744| 6.198816| 6.655074| 7.504922|
|3  |madDiff(x[idxs]) | 6.633331| 6.669980| 6.988486| 6.771024| 7.353036| 9.165811|
|2  |madDiff(x,idxs)  | 6.628818| 6.671985| 7.015243| 6.801202| 7.366720| 8.778717|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.083430| 1.083438| 1.094389| 1.092309| 1.104877| 1.221307|
|2  |madDiff(x,idxs)  | 1.082693| 1.083764| 1.098579| 1.097177| 1.106933| 1.169728|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738689  92.9    2637877 140.9  2637877 140.9
Vcells 13771351 105.1   42922891 327.5 53137628 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 57.51039| 57.69068| 59.01979| 58.44771| 59.68475|  68.08262|
|3  |madDiff(x[idxs]) | 67.57506| 68.01125| 69.93213| 69.43226| 71.20681|  80.18560|
|2  |madDiff(x,idxs)  | 67.62971| 67.84040| 70.85143| 69.43258| 71.11486| 188.59174|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.175006| 1.178895| 1.184893| 1.187938| 1.193049| 1.177769|
|2  |madDiff(x,idxs)  | 1.175956| 1.175933| 1.200469| 1.187944| 1.191508| 2.770042|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector


```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738701  92.9    2637877 140.9  2637877 140.9
Vcells 23221359 177.2   42922891 327.5 53137628 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |madDiff_x_S      | 746.9134| 786.2137| 819.1747| 806.7911|  839.5007|  941.610|
|2  |madDiff(x,idxs)  | 866.3070| 913.2177| 950.8897| 939.5141|  983.1240| 1070.637|
|3  |madDiff(x[idxs]) | 874.8307| 918.3443| 961.5991| 945.9214| 1012.1477| 1114.784|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.159849| 1.161539| 1.160790| 1.164507| 1.171082| 1.137028|
|3  |madDiff(x[idxs]) | 1.171261| 1.168059| 1.173863| 1.172449| 1.205654| 1.183913|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=10000000,benchmark.png)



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
Total processing time was 7.12 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('madDiff_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-28 00:05:49 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



