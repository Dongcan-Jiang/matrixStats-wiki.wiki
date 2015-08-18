





[matrixStats]: Benchmark report

---------------------------------------



# weightedMean() benchmarks on subsetted computation

This report benchmark the performance of weightedMean() on subsetted computation.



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
> data <- data[1:4]
```

## Results

### n=1000 vector


```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743006 93.1    2637877 140.9  2637877 140.9
Vcells 2170808 16.6   16695911 127.4 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.003982| 0.0041240| 0.0043440| 0.0042855| 0.0044645| 0.007513|
|2  |weightedMean(x,w,idxs)        | 0.005086| 0.0052915| 0.0054983| 0.0054665| 0.0056150| 0.006768|
|3  |weightedMean(x[idxs],w[idxs]) | 0.012114| 0.0124310| 0.0130058| 0.0126265| 0.0128120| 0.040425|


|   |expr                          |      min|       lq|     mean|   median|      uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |weightedMean(x,w,idxs)        | 1.277248| 1.283099| 1.265711| 1.275580| 1.25770| 0.9008385|
|3  |weightedMean(x[idxs],w[idxs]) | 3.042190| 3.014306| 2.993964| 2.946331| 2.86975| 5.3806735|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,integer,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743026 93.1    2637877 140.9  2637877 140.9
Vcells 2192981 16.8   10685382  81.6 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.020174| 0.0207615| 0.0218193| 0.0215895| 0.0227875| 0.023712|
|2  |weightedMean(x,w,idxs)        | 0.030196| 0.0312070| 0.0332411| 0.0322830| 0.0343590| 0.061954|
|3  |weightedMean(x[idxs],w[idxs]) | 0.083555| 0.0936875| 0.1019982| 0.1005615| 0.1109155| 0.152594|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMean(x,w,idxs)        | 1.496778| 1.503119| 1.523473| 1.495310| 1.507800| 2.612770|
|3  |weightedMean(x[idxs],w[idxs]) | 4.141717| 4.512559| 4.674682| 4.657889| 4.867383| 6.435307|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,integer,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743038 93.1    2637877 140.9  2637877 140.9
Vcells 2409501 18.4    8548305  65.3 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.178927| 0.1800230| 0.1831104| 0.1814400| 0.1845765| 0.200253|
|2  |weightedMean(x,w,idxs)        | 0.366193| 0.3672285| 0.3793289| 0.3699730| 0.3796790| 0.709793|
|3  |weightedMean(x[idxs],w[idxs]) | 0.882895| 0.8933725| 0.9541188| 0.9036835| 0.9262260| 2.995989|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |weightedMean(x,w,idxs)        | 2.046606| 2.039898| 2.071585| 2.039093| 2.057028|  3.544481|
|3  |weightedMean(x[idxs],w[idxs]) | 4.934387| 4.962547| 5.210619| 4.980619| 5.018114| 14.961019|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,integer,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743050 93.1    2637877 140.9  2637877 140.9
Vcells 4569509 34.9    8548305  65.3 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.777028|  1.792988|  1.830502|  1.808678|  1.848378|   2.019111|
|2  |weightedMean(x,w,idxs)        | 10.272387| 10.415460| 10.560236| 10.507561| 10.565490|  11.513112|
|3  |weightedMean(x[idxs],w[idxs]) | 17.692661| 18.009531| 24.815563| 19.515300| 19.778742| 134.938718|


|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |weightedMean(x,w,idxs)        | 5.780656|  5.808996|  5.769037|  5.809525|  5.716086|  5.70207|
|3  |weightedMean(x[idxs],w[idxs]) | 9.956321| 10.044423| 13.556694| 10.789815| 10.700591| 66.83076|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,integer,n=1000000,benchmark.png)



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
> data <- data[1:4]
```

## Results

### n=1000 vector


```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743062 93.1    2637877 140.9  2637877 140.9
Vcells 2728321 20.9   15267468 116.5 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.003381| 0.0035805| 0.0037586| 0.0037170| 0.0038555| 0.006629|
|2  |weightedMean(x,w,idxs)        | 0.004718| 0.0049295| 0.0051355| 0.0051315| 0.0052665| 0.006432|
|3  |weightedMean(x[idxs],w[idxs]) | 0.011298| 0.0116965| 0.0121827| 0.0118670| 0.0120285| 0.035804|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |weightedMean(x,w,idxs)        | 1.395445| 1.376763| 1.366320| 1.380549| 1.365971| 0.9702821|
|3  |weightedMean(x[idxs],w[idxs]) | 3.341615| 3.266723| 3.241269| 3.192629| 3.119829| 5.4011163|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,double,n=1000,benchmark.png)

### n=10000 vector


```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743074 93.1    2637877 140.9  2637877 140.9
Vcells 2753395 21.1    9771179  74.6 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.012769| 0.0132215| 0.0135943| 0.0134850| 0.0138140| 0.018228|
|2  |weightedMean(x,w,idxs)        | 0.028531| 0.0291860| 0.0304978| 0.0298820| 0.0303765| 0.069152|
|3  |weightedMean(x[idxs],w[idxs]) | 0.077401| 0.0790090| 0.0806471| 0.0796585| 0.0811485| 0.108984|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMean(x,w,idxs)        | 2.234396| 2.207465| 2.243424| 2.215944| 2.198965| 3.793724|
|3  |weightedMean(x[idxs],w[idxs]) | 6.061634| 5.975797| 5.932407| 5.907193| 5.874367| 5.978934|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,double,n=10000,benchmark.png)

### n=100000 vector


```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743086 93.1    2637877 140.9  2637877 140.9
Vcells 3000903 22.9    7816943  59.7 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.106964| 0.1092160| 0.1163100| 0.1129105| 0.1203925| 0.167742|
|2  |weightedMean(x,w,idxs)        | 0.343517| 0.3494445| 0.3674184| 0.3547610| 0.3669605| 0.648495|
|3  |weightedMean(x[idxs],w[idxs]) | 0.832128| 0.8518860| 0.9817650| 0.8733830| 0.9316240| 2.966949|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |weightedMean(x,w,idxs)        | 3.211520| 3.199572| 3.158956| 3.141966| 3.048035|  3.866026|
|3  |weightedMean(x[idxs],w[idxs]) | 7.779515| 7.800011| 8.440930| 7.735180| 7.738223| 17.687574|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,double,n=100000,benchmark.png)

### n=1000000 vector


```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> w <- runif(length(x))
> w_S <- w[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1743098 93.1    2637877 140.9  2637877 140.9
Vcells 5476315 41.8    9460331  72.2 86222577 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.086832|  1.094583|  1.121855|  1.108654|  1.129944|   1.247708|
|2  |weightedMean(x,w,idxs)        | 10.646828| 10.772716| 10.863096| 10.831590| 10.884557|  11.735707|
|3  |weightedMean(x[idxs],w[idxs]) | 21.275222| 21.549489| 27.232190| 23.047344| 23.304534| 137.608263|


|   |expr                          |       min|       lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |weightedMean(x,w,idxs)        |  9.796204|  9.84185|  9.683155|  9.770036|  9.632829|   9.405812|
|3  |weightedMean(x[idxs],w[idxs]) | 19.575447| 19.68740| 24.274251| 20.788581| 20.624503| 110.288836|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,double,n=1000000,benchmark.png)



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
Total processing time was 12.41 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMean_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:42:40 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



