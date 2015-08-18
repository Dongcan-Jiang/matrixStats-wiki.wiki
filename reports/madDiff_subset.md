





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
Ncells 1738549 92.9    2637877 140.9  2637877 140.9
Vcells 7164119 54.7   20864613 159.2 47720390 364.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.062956| 0.0643460| 0.0658982| 0.0650625| 0.0658085| 0.092678|
|2  |madDiff(x,idxs)  | 0.068198| 0.0692995| 0.0715330| 0.0697330| 0.0711885| 0.107066|
|3  |madDiff(x[idxs]) | 0.068318| 0.0693405| 0.0715126| 0.0699050| 0.0717670| 0.148994|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.083265| 1.076982| 1.085508| 1.071785| 1.081752| 1.155247|
|3  |madDiff(x[idxs]) | 1.085171| 1.077619| 1.085198| 1.074428| 1.090543| 1.607652|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738569 92.9    2637877 140.9  2637877 140.9
Vcells 7170992 54.8   20864613 159.2 47720390 364.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.298167| 0.3061875| 0.3267530| 0.3225570| 0.3439155| 0.408522|
|3  |madDiff(x[idxs]) | 0.331820| 0.3404345| 0.3650656| 0.3654855| 0.3851060| 0.411244|
|2  |madDiff(x,idxs)  | 0.331088| 0.3401785| 0.3668750| 0.3686935| 0.3852470| 0.455574|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.112866| 1.111850| 1.117252| 1.133088| 1.119769| 1.006663|
|2  |madDiff(x,idxs)  | 1.110411| 1.111014| 1.122790| 1.143034| 1.120179| 1.115176|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738581 92.9    2637877 140.9  2637877 140.9
Vcells 7234512 55.2   20864613 159.2 47720390 364.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 2.807744| 2.837017| 2.966662| 2.893682| 2.953374| 4.696024|
|2  |madDiff(x,idxs)  | 3.172456| 3.248257| 3.386378| 3.307446| 3.411455| 5.115633|
|3  |madDiff(x[idxs]) | 3.175411| 3.249868| 3.445811| 3.311260| 3.421064| 5.037395|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.129895| 1.144955| 1.141477| 1.142989| 1.155104| 1.089354|
|3  |madDiff(x[idxs]) | 1.130947| 1.145523| 1.161511| 1.144307| 1.158358| 1.072694|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1738593 92.9    2637877 140.9  2637877 140.9
Vcells 7864520 60.1   20864613 159.2 47720390 364.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 26.68094| 26.94092| 27.84465| 27.19229| 28.58536|  31.87161|
|2  |madDiff(x,idxs)  | 32.72403| 33.28285| 35.71638| 34.52737| 34.96935| 151.00566|
|3  |madDiff(x[idxs]) | 32.61152| 33.10717| 35.71728| 34.57095| 35.09829| 148.86889|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.226495| 1.235402| 1.282702| 1.269748| 1.223331| 4.737937|
|3  |madDiff(x[idxs]) | 1.222278| 1.228881| 1.282734| 1.271351| 1.227841| 4.670894|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector


```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738605  92.9    2637877 140.9  2637877 140.9
Vcells 14164528 108.1   20864613 159.2 47720390 364.1
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 272.0143| 276.0326| 301.4926| 278.4720| 285.1594| 404.3043|
|2  |madDiff(x,idxs)  | 383.5959| 387.3257| 412.9318| 390.1331| 394.1663| 636.1966|
|3  |madDiff(x[idxs]) | 384.4192| 388.1615| 428.7860| 392.6557| 504.2488| 515.9096|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x,idxs)  | 1.410205| 1.403188| 1.369625| 1.400978| 1.382267| 1.573559|
|3  |madDiff(x[idxs]) | 1.413231| 1.406216| 1.422211| 1.410037| 1.768305| 1.276043|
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
Ncells  1738626 92.9    2637877 140.9  2637877 140.9
Vcells 12721684 97.1   42922915 327.5 53137650 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |madDiff_x_S      | 0.092588| 0.093967| 0.0954808| 0.0946625| 0.095304| 0.114942|
|3  |madDiff(x[idxs]) | 0.098205| 0.099043| 0.1013032| 0.0995695| 0.100867| 0.182222|
|2  |madDiff(x,idxs)  | 0.098056| 0.099165| 0.1010845| 0.0996490| 0.100706| 0.139357|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.060667| 1.054019| 1.060979| 1.051837| 1.058371| 1.585339|
|2  |madDiff(x,idxs)  | 1.059057| 1.055317| 1.058690| 1.052677| 1.056682| 1.212411|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738629 92.9    2637877 140.9  2637877 140.9
Vcells 12731127 97.2   42922915 327.5 53137650 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.654139| 0.656623| 0.6757497| 0.6710465| 0.6790005| 0.778540|
|3  |madDiff(x[idxs]) | 0.687013| 0.688695| 0.7066175| 0.6954980| 0.7113685| 0.818528|
|2  |madDiff(x,idxs)  | 0.686016| 0.689955| 0.7085346| 0.7019175| 0.7105605| 1.026575|


|   |expr             |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|3  |madDiff(x[idxs]) | 1.050255| 1.048844| 1.045679| 1.036438| 1.04767| 1.051363|
|2  |madDiff(x,idxs)  | 1.048731| 1.050763| 1.048516| 1.046004| 1.04648| 1.318590|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738641 92.9    2637877 140.9  2637877 140.9
Vcells 12825962 97.9   42922915 327.5 53137650 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 6.120283| 6.161400| 6.279231| 6.255547| 6.325213| 6.923867|
|3  |madDiff(x[idxs]) | 6.558433| 6.701587| 6.839363| 6.766352| 6.863601| 8.502687|
|2  |madDiff(x,idxs)  | 6.585110| 6.714434| 6.875394| 6.784597| 6.907337| 9.409115|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.071590| 1.087673| 1.089204| 1.081656| 1.085118| 1.228026|
|2  |madDiff(x,idxs)  | 1.075949| 1.089758| 1.094942| 1.084573| 1.092032| 1.358939|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738653  92.9    2637877 140.9  2637877 140.9
Vcells 13771360 105.1   42922915 327.5 53137650 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 58.01604| 58.29780| 59.27473| 58.64436| 60.02601|  63.33328|
|3  |madDiff(x[idxs]) | 67.95864| 68.31652| 69.38518| 68.92504| 70.02460|  73.90937|
|2  |madDiff(x,idxs)  | 68.04414| 68.29697| 70.50148| 69.02176| 70.15372| 185.71266|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.171377| 1.171854| 1.170569| 1.175306| 1.166571| 1.166991|
|2  |madDiff(x,idxs)  | 1.172850| 1.171519| 1.189402| 1.176955| 1.168722| 2.932308|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector


```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1738665  92.9    2637877 140.9  2637877 140.9
Vcells 23221368 177.2   42922915 327.5 53137650 405.5
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x,idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 747.2136| 753.2368| 775.1688| 755.1882| 757.9392| 874.8181|
|3  |madDiff(x[idxs]) | 865.4893| 872.7726| 896.4228| 875.7547| 878.9520| 994.5818|
|2  |madDiff(x,idxs)  | 866.0509| 872.8762| 906.6220| 876.5655| 985.4756| 995.1953|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.158289| 1.158696| 1.156423| 1.159651| 1.159660| 1.136901|
|2  |madDiff(x,idxs)  | 1.159041| 1.158834| 1.169580| 1.160725| 1.300204| 1.137603|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x,idxs)() and madDiff(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n=10000000,benchmark.png)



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
Total processing time was 6.85 mins.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:34:40 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



