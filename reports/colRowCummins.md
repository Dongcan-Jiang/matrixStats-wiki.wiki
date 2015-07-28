





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks

This report benchmark the performance of colCummins() and rowCummins() against alternative methods.

## Alternative methods

* apply() + cummin()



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
Ncells 610655 32.7    1168576 62.5  1168576  62.5
Vcells 943444  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609350 32.6    1168576 62.5  1168576  62.5
Vcells 939919  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCummins   | 0.002612| 0.003298| 0.0049303| 0.004745| 0.005055| 0.076790|
|2  |apply+cummin | 0.035243| 0.036889| 0.0383950| 0.037800| 0.038717| 0.089826|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |apply+cummin | 13.49273| 11.18526| 7.787588| 7.96628| 7.659149| 1.169762|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|        lq|      mean|    median|        uq|      max|
|:--|:------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.00271| 0.0031655| 0.0047907| 0.0038515| 0.0050480| 0.070185|
|2  |apply+cummin | 0.03549| 0.0366205| 0.0384896| 0.0378195| 0.0390565| 0.088715|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 13.09594| 11.56863| 8.034172| 9.819421| 7.737025| 1.264017|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|    uq|    max|
|:--|:----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCummins | 2.710| 3.1655| 4.79074| 3.8515| 5.048| 70.185|
|1  |colCummins | 2.612| 3.2980| 4.93028| 4.7450| 5.055| 76.790|


|   |expr       |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 0.9638376| 1.041858| 1.029127| 1.231988| 1.001387| 1.094108|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609444 32.6    1168576 62.5  1168576  62.5
Vcells 941003  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609438 32.6    1168576 62.5  1168576  62.5
Vcells 946046  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.028480| 0.0300805| 0.0325277| 0.0319135| 0.032993| 0.050016|
|2  |apply+cummin | 0.351116| 0.3614590| 0.3924296| 0.3691820| 0.378283| 2.653171|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 12.32851| 12.01639| 12.06448| 11.56821| 11.46555| 53.04645|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.016195| 0.016750| 0.0183055| 0.017313| 0.0191065| 0.035582|
|2  |apply+cummin | 0.331175| 0.334367| 0.3609650| 0.336402| 0.3404450| 2.540045|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|2  |apply+cummin | 20.44921| 19.96221| 19.71897| 19.4306| 17.81828| 71.38567|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins | 16.195| 16.7500| 18.30547| 17.3130| 19.1065| 35.582|
|1  |colCummins | 28.480| 30.0805| 32.52769| 31.9135| 32.9930| 50.016|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.758568| 1.795851| 1.776938| 1.843326| 1.726795| 1.405655|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609470 32.6    1168576 62.5  1168576  62.5
Vcells 941222  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609473 32.6    1168576 62.5  1168576  62.5
Vcells 946280  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.028145| 0.0285075| 0.0299775| 0.030413| 0.0307405| 0.046086|
|2  |apply+cummin | 0.243292| 0.2498365| 0.2653285| 0.251196| 0.2524335| 1.612621|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cummin | 8.644235| 8.763887| 8.850913| 8.259494| 8.211756| 34.99156|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.019691| 0.0203860| 0.0357425| 0.0222590| 0.0227655| 1.390609|
|2  |apply+cummin | 0.245169| 0.2502485| 0.2537753| 0.2515795| 0.2534070| 0.298684|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cummin | 12.45082| 12.27551| 7.100094| 11.30237| 11.13119| 0.2147865|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|      max|
|:--|:----------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowCummins | 19.691| 20.3860| 35.74253| 22.259| 22.7655| 1390.609|
|1  |colCummins | 28.145| 28.5075| 29.97753| 30.413| 30.7405|   46.086|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.429333| 1.398386| 0.8387076| 1.366324| 1.350311| 0.0331409|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609517 32.6    1168576 62.5  1168576  62.5
Vcells 941828  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609511 32.6    1168576 62.5  1168576  62.5
Vcells 946871  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.020182| 0.0209405| 0.0241221| 0.023247| 0.0266495| 0.037763|
|2  |apply+cummin | 1.080040| 1.1009645| 1.1414700| 1.112022| 1.1332795| 2.357531|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 53.51501| 52.57585| 47.32041| 47.83508| 42.52536| 62.42965|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.014833| 0.015576| 0.0294915| 0.017166| 0.0183245| 1.203157|
|2  |apply+cummin | 1.078333| 1.102855| 1.1280010| 1.110664| 1.1221725| 2.364101|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 72.69824| 70.80473| 38.24834| 64.70136| 61.23892| 1.964915|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|      max|
|:--|:----------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowCummins | 14.833| 15.5760| 29.49150| 17.166| 18.3245| 1203.157|
|1  |colCummins | 20.182| 20.9405| 24.12215| 23.247| 26.6495|   37.763|


|   |expr       |      min|       lq|      mean|   median|      uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|-------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|1  |colCummins | 1.360615| 1.344408| 0.8179357| 1.354247| 1.45431| 0.0313866|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609552 32.6    1168576 62.5  1168576  62.5
Vcells 942221  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609546 32.6    1168576 62.5  1168576  62.5
Vcells 992264  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.243277| 0.245312| 0.3583607| 0.250738| 0.2578175| 2.713023|
|2  |apply+cummin | 3.064138| 3.151591| 3.6018897| 3.212834| 3.2878790| 5.503556|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.00000|
|2  |apply+cummin | 12.59526| 12.84727| 10.05102| 12.81351| 12.75274| 2.02857|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins   | 0.121035| 0.125258| 0.1922033| 0.129527| 0.135242|  2.248654|
|2  |apply+cummin | 3.096204| 3.187940| 4.1961238| 3.268562| 3.545850| 48.853991|


|   |expr         |      min|       lq|    mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.0000|  1.0000|  1.00000|  1.00000|
|2  |apply+cummin | 25.58106| 25.45099| 21.8317| 25.2346| 26.21855| 21.72588|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|-------:|--------:|--------:|
|2  |rowCummins | 121.035| 125.258| 192.2033| 129.527| 135.2420| 2248.654|
|1  |colCummins | 243.277| 245.312| 358.3607| 250.738| 257.8175| 2713.023|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins | 2.009972| 1.958454| 1.864488| 1.935797| 1.906342| 1.20651|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609588 32.6    1168576 62.5  1168576  62.5
Vcells 942684  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609582 32.6    1168576 62.5  1168576  62.5
Vcells 992727  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|     mean|  median|        uq|      max|
|:--|:------------|--------:|---------:|--------:|-------:|---------:|--------:|
|1  |colCummins   | 0.254649| 0.2560645| 0.316904| 0.25911| 0.2691845| 1.593221|
|2  |apply+cummin | 2.228274| 2.2433005| 2.570289| 2.25673| 2.5316950| 3.975047|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 8.750374| 8.760685| 8.110622| 8.709542| 9.405055| 2.494975|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins   | 0.136242| 0.1390275| 0.2127125| 0.1444635| 0.151738| 1.499161|
|2  |apply+cummin | 2.243065| 2.2665560| 2.6265386| 2.3229395| 2.591500| 4.228681|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 16.46383| 16.30293| 12.34783| 16.07977| 17.07878| 2.820698|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 136.242| 139.0275| 212.7125| 144.4635| 151.7380| 1499.161|
|1  |colCummins | 254.649| 256.0645| 316.9040| 259.1100| 269.1845| 1593.221|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.869093| 1.841826| 1.489823| 1.793602| 1.774009| 1.062742|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x100,benchmark.png)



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
Ncells  609632 32.6    1168576 62.5  1168576  62.5
Vcells 1058297  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609617 32.6    1168576 62.5  1168576  62.5
Vcells 1058425  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.002966| 0.003519| 0.0045458| 0.0044195| 0.005334| 0.019664|
|2  |apply+cummin | 0.036511| 0.037870| 0.0392665| 0.0387290| 0.039525| 0.087706|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 12.30984| 10.76158| 8.638018| 8.763208| 7.410011| 4.460232|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.003137| 0.0038160| 0.0051184| 0.0045735| 0.0058045| 0.035769|
|2  |apply+cummin | 0.038221| 0.0405895| 0.0425955| 0.0417735| 0.0427320| 0.091728|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 12.18393| 10.63666| 8.32204| 9.133814| 7.361874| 2.564455|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|     uq|    max|
|:--|:----------|-----:|-----:|-------:|------:|------:|------:|
|1  |colCummins | 2.966| 3.519| 4.54578| 4.4195| 5.3340| 19.664|
|2  |rowCummins | 3.137| 3.816| 5.11840| 4.5735| 5.8045| 35.769|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins | 1.057653| 1.084399| 1.125967| 1.034846| 1.088208| 1.819009|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609660 32.6    1168576 62.5  1168576  62.5
Vcells 1058984  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609654 32.6    1168576 62.5  1168576  62.5
Vcells 1069027  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.048566| 0.0492685| 0.0509412| 0.050812| 0.0511925| 0.067945|
|2  |apply+cummin | 0.390146| 0.3950000| 0.4577685| 0.398046| 0.4050570| 2.291387|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cummin | 8.033316| 8.017293| 8.986209| 7.833701| 7.912429| 33.72414|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.045777| 0.046523| 0.0482004| 0.0475790| 0.0485925| 0.065701|
|2  |apply+cummin | 0.389924| 0.394395| 0.4559796| 0.3968815| 0.4023325| 2.331837|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cummin | 8.517902| 8.47742| 9.460082| 8.341527| 8.279724| 35.49165|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|    max|
|:--|:----------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins | 45.777| 46.5230| 48.20039| 47.579| 48.5925| 65.701|
|1  |colCummins | 48.566| 49.2685| 50.94123| 50.812| 51.1925| 67.945|


|   |expr       |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colCummins | 1.060926| 1.059014| 1.056863| 1.06795| 1.053506| 1.034155|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609695 32.6    1168576 62.5  1168576  62.5
Vcells 1059776  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609689 32.6    1168576 62.5  1168576  62.5
Vcells 1069819  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.048025| 0.0488895| 0.0668556| 0.050680| 0.0561945| 1.487764|
|2  |apply+cummin | 0.304104| 0.3094520| 0.3551909| 0.323717| 0.3460430| 1.688246|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |apply+cummin | 6.332202| 6.329621| 5.312804| 6.38747| 6.157951| 1.134754|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowCummins   | 0.049101| 0.0500165| 0.4771872| 0.051532| 0.052031| 42.606166|
|2  |apply+cummin | 0.314259| 0.3172895| 0.3474602| 0.318990| 0.322054|  1.624934|


|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |apply+cummin | 6.400257| 6.343697| 0.7281422| 6.190134| 6.189656| 0.0381385|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|      mean| median|      uq|       max|
|:--|:----------|------:|-------:|---------:|------:|-------:|---------:|
|1  |colCummins | 48.025| 48.8895|  66.85564| 50.680| 56.1945|  1487.764|
|2  |rowCummins | 49.101| 50.0165| 477.18722| 51.532| 52.0310| 42606.166|


|   |expr       |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|  1.00000|
|2  |rowCummins | 1.022405| 1.023052| 7.137576| 1.016811| 0.9259091| 28.63772|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609733 32.6    1168576 62.5  1168576  62.5
Vcells 1059802  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609727 32.6    1168576 62.5  1168576  62.5
Vcells 1069845  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCummins   | 0.049942| 0.0518535| 0.0547848| 0.053784| 0.056591| 0.069856|
|2  |apply+cummin | 1.164017| 1.2105270| 1.2838322| 1.229956| 1.281662| 2.472081|


|   |expr         |      min|       lq|    mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|-------:|--------:|
|1  |colCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.0000|  1.00000|
|2  |apply+cummin | 23.30738| 23.34514| 23.4341| 22.86845| 22.6478| 35.38824|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.044271| 0.045314| 0.0611019| 0.047587| 0.0511145| 1.247254|
|2  |apply+cummin | 1.170419| 1.196959| 1.2651110| 1.209775| 1.2391875| 2.549278|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 26.4376| 26.41478| 20.70494| 25.42239| 24.24337| 2.043912|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|      max|
|:--|:----------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowCummins | 44.271| 45.3140| 61.10190| 47.587| 51.1145| 1247.254|
|1  |colCummins | 49.942| 51.8535| 54.78479| 53.784| 56.5910|   69.856|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.128097| 1.144315| 0.8966135| 1.130225| 1.107142| 0.0560078|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609768 32.6    1168576 62.5  1168576  62.5
Vcells 1060753  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609762 32.6    1168576 62.5  1168576  62.5
Vcells 1160796  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |colCummins   | 0.456794| 0.460424| 0.6112511| 0.4750715| 0.498903|  2.348677|
|2  |apply+cummin | 3.682078| 3.808993| 5.0696630| 4.2736345| 5.442064| 46.917382|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|
|2  |apply+cummin | 8.060697| 8.272793| 8.293912| 8.995771| 10.90806| 19.97609|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins   | 0.423069| 0.427499| 0.6149439| 0.440062| 0.463021|  2.126211|
|2  |apply+cummin | 3.769103| 3.877971| 5.5984079| 4.908975| 5.562019| 48.176967|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|  1.0000|
|2  |apply+cummin | 8.908956| 9.071298| 9.103933| 11.15519| 12.01246| 22.6586|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|      uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|-------:|--------:|
|2  |rowCummins | 423.069| 427.499| 614.9439| 440.0620| 463.021| 2126.211|
|1  |colCummins | 456.794| 460.424| 611.2511| 475.0715| 498.903| 2348.677|


|   |expr       |      min|       lq|      mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins | 1.079715| 1.077018| 0.9939949| 1.079556| 1.077495| 1.10463|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609804 32.6    1168576 62.5  1168576  62.5
Vcells 1060777  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609798 32.6    1168576 62.5  1168576  62.5
Vcells 1160820  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|     mean|   median|        uq|       max|
|:--|:------------|--------:|---------:|--------:|--------:|---------:|---------:|
|1  |colCummins   | 0.452196| 0.4559255| 1.424998| 0.464752| 0.4724375| 45.054757|
|2  |apply+cummin | 2.817907| 2.8468165| 3.495240| 3.172591| 4.1450235|  4.677557|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |apply+cummin | 6.231605| 6.244039| 2.452804| 6.826418| 8.773697| 0.1038194|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCummins   | 0.431914| 0.438968| 0.9451482| 0.4477755| 0.471633| 44.48009|
|2  |apply+cummin | 2.856747| 2.968682| 4.1337190| 4.1521690| 4.307084| 46.38773|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 6.614157| 6.762868| 4.37362| 9.272881| 9.132278| 1.042888|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|      mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowCummins | 431.914| 438.9680|  945.1482| 447.7755| 471.6330| 44480.08|
|1  |colCummins | 452.196| 455.9255| 1424.9976| 464.7520| 472.4375| 45054.76|


|   |expr       |      min|      lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins | 1.046958| 1.03863| 1.507697| 1.037913| 1.001706| 1.01292|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 11.89 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCummins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:39:42 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



