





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
Ncells 1743042 93.1    2637877 140.9  2637877 140.9
Vcells 2170796 16.6   16695890 127.4 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.003946| 0.0041250| 0.0042995| 0.0042470| 0.0044045| 0.006941|
|2  |weightedMean(x,w,idxs)        | 0.005089| 0.0052425| 0.0054226| 0.0053855| 0.0055865| 0.006484|
|3  |weightedMean(x[idxs],w[idxs]) | 0.011846| 0.0122310| 0.0127526| 0.0123775| 0.0125820| 0.040125|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |weightedMean(x,w,idxs)        | 1.289660| 1.270909| 1.261221| 1.268072| 1.268362| 0.9341593|
|3  |weightedMean(x[idxs],w[idxs]) | 3.002027| 2.965091| 2.966080| 2.914410| 2.856624| 5.7808673|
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
Ncells 1743062 93.1    2637877 140.9  2637877 140.9
Vcells 2192969 16.8   10685369  81.6 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.020000| 0.0203105| 0.0207697| 0.0204710| 0.0207615| 0.038298|
|2  |weightedMean(x,w,idxs)        | 0.030160| 0.0305155| 0.0315422| 0.0309905| 0.0313680| 0.062936|
|3  |weightedMean(x[idxs],w[idxs]) | 0.083699| 0.0846845| 0.0897614| 0.0852355| 0.0972210| 0.105530|


|   |expr                          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean_x_w_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMean(x,w,idxs)        | 1.50800| 1.502449| 1.518669| 1.513873| 1.510873| 1.643323|
|3  |weightedMean(x[idxs],w[idxs]) | 4.18495| 4.169494| 4.321754| 4.163719| 4.682754| 2.755496|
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
Ncells 1743074 93.1    2637877 140.9  2637877 140.9
Vcells 2409489 18.4    8548295  65.3 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.178927| 0.1796670| 0.1816211| 0.1804505| 0.1824640| 0.201550|
|2  |weightedMean(x,w,idxs)        | 0.366369| 0.3673640| 0.3790573| 0.3695730| 0.3816365| 0.625024|
|3  |weightedMean(x[idxs],w[idxs]) | 0.884877| 0.8924965| 0.9588220| 0.9052260| 0.9407320| 2.997442|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |weightedMean(x,w,idxs)        | 2.047589| 2.044694| 2.087077| 2.048058| 2.091572|  3.101087|
|3  |weightedMean(x[idxs],w[idxs]) | 4.945464| 4.967504| 5.279242| 5.016478| 5.155713| 14.871952|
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
Ncells 1743086 93.1    2637877 140.9  2637877 140.9
Vcells 4569497 34.9    8548295  65.3 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.782249|  1.789039|  1.836564|  1.799613|  1.860001|   2.056353|
|2  |weightedMean(x,w,idxs)        | 10.108098| 10.190070| 10.278669| 10.214463| 10.332088|  11.272983|
|3  |weightedMean(x[idxs],w[idxs]) | 16.987642| 17.172340| 25.587520| 18.845287| 18.984110| 139.609734|


|   |expr                          |      min|       lq|      mean|    median|        uq|       max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |weightedMean(x,w,idxs)        | 5.671541| 5.695833|  5.596683|  5.675924|  5.554883|  5.482027|
|3  |weightedMean(x[idxs],w[idxs]) | 9.531576| 9.598637| 13.932275| 10.471858| 10.206506| 67.891911|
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
Ncells 1743098 93.1    2637877 140.9  2637877 140.9
Vcells 2728309 20.9   15267457 116.5 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.003301| 0.0034600| 0.0036492| 0.0035955| 0.0037645| 0.006602|
|2  |weightedMean(x,w,idxs)        | 0.004742| 0.0049175| 0.0051295| 0.0051185| 0.0052530| 0.006280|
|3  |weightedMean(x[idxs],w[idxs]) | 0.011103| 0.0115880| 0.0120624| 0.0117455| 0.0119630| 0.036296|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |weightedMean(x,w,idxs)        | 1.436534| 1.421243| 1.405657| 1.423585| 1.395404| 0.9512269|
|3  |weightedMean(x[idxs],w[idxs]) | 3.363526| 3.349133| 3.305532| 3.266722| 3.177846| 5.4977280|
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
Ncells 1743110 93.1    2637877 140.9  2637877 140.9
Vcells 2753383 21.1    9771172  74.6 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.012674| 0.0132500| 0.0136112| 0.0135265| 0.0136950| 0.018648|
|2  |weightedMean(x,w,idxs)        | 0.028781| 0.0292715| 0.0302851| 0.0297655| 0.0303085| 0.071226|
|3  |weightedMean(x[idxs],w[idxs]) | 0.077427| 0.0786025| 0.0796378| 0.0790780| 0.0795490| 0.089463|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |weightedMean(x,w,idxs)        | 2.270869| 2.209170| 2.225022| 2.200532| 2.213107| 3.819498|
|3  |weightedMean(x[idxs],w[idxs]) | 6.109121| 5.932264| 5.850920| 5.846154| 5.808616| 4.797458|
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
Ncells 1743122 93.1    2637877 140.9  2637877 140.9
Vcells 3000891 22.9    7816937  59.7 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |weightedMean_x_w_S            | 0.106997| 0.111360| 0.1145948| 0.1134190| 0.1174205| 0.132319|
|2  |weightedMean(x,w,idxs)        | 0.343933| 0.353790| 0.3850148| 0.3651675| 0.3933460| 0.628085|
|3  |weightedMean(x[idxs],w[idxs]) | 0.839428| 0.873627| 1.0213387| 0.9018325| 0.9815450| 3.868646|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean_x_w_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |weightedMean(x,w,idxs)        | 3.214417| 3.176994| 3.359793| 3.219632| 3.349892|  4.746748|
|3  |weightedMean(x[idxs],w[idxs]) | 7.845341| 7.845070| 8.912610| 7.951335| 8.359230| 29.237268|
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
Ncells 1743134 93.1    2637877 140.9  2637877 140.9
Vcells 5476303 41.8    9460324  72.2 86222569 657.9
> stats <- microbenchmark(weightedMean_x_w_S = weightedMean(x_S, w = w_S, na.rm = FALSE), `weightedMean(x,w,idxs)` = weightedMean(x, 
+     w = w, idxs = idxs, na.rm = FALSE), `weightedMean(x[idxs],w[idxs])` = weightedMean(x[idxs], w = w[idxs], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.065477|  1.075684|  1.095861|  1.087235|  1.103446|   1.218739|
|2  |weightedMean(x,w,idxs)        | 10.684728| 10.754516| 10.847710| 10.780727| 10.862110|  11.707442|
|3  |weightedMean(x[idxs],w[idxs]) | 21.239427| 21.527946| 27.460282| 23.120053| 23.294577| 145.842398|


|   |expr                          |      min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean_x_w_S            |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |weightedMean(x,w,idxs)        | 10.02812|  9.997844|  9.898805|  9.915733|  9.843808|   9.606193|
|3  |weightedMean(x[idxs],w[idxs]) | 19.93420| 20.013272| 25.058189| 21.265010| 21.110754| 119.666637|
_Figure: Benchmarking of weightedMean_x_w_S(), weightedMean(x,w,idxs)() and weightedMean(x[idxs],w[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean_x_w_S,double,n=1000000,benchmark.png)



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
Total processing time was 12.61 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-28 00:13:51 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



