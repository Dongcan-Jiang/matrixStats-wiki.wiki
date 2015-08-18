





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks

This report benchmark the performance of colCumprods() and rowCumprods() against alternative methods.

## Alternative methods

* apply() + cumprod()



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611996 32.7    1168576 62.5  1168576  62.5
Vcells 944170  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610923 32.7    1168576 62.5  1168576  62.5
Vcells 941322  7.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.002917| 0.0034715| 0.0050903| 0.0044370| 0.0051165| 0.075639|
|2  |apply+cumprod | 0.036214| 0.0378590| 0.0395336| 0.0385425| 0.0396495| 0.088082|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+cumprod | 12.41481| 10.90566| 7.766408| 8.686613| 7.74934| 1.164505|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.002945| 0.0035620| 0.0050443| 0.0044405| 0.0052565| 0.063524|
|2  |apply+cumprod | 0.035992| 0.0375625| 0.0395168| 0.0385475| 0.0397490| 0.090913|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCumprods   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |apply+cumprod | 12.22139| 10.54534| 7.834015| 8.680892| 7.561876| 1.43116|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods | 2.917| 3.4715| 5.09033| 4.4370| 5.1165| 75.639|
|2  |rowCumprods | 2.945| 3.5620| 5.04426| 4.4405| 5.2565| 63.524|


|   |expr        |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.009599| 1.026069| 0.9909495| 1.000789| 1.027362| 0.8398313|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611018 32.7    1168576 62.5  1168576  62.5
Vcells 942409  7.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611012 32.7    1168576 62.5  1168576  62.5
Vcells 947452  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.026681| 0.0273930| 0.0520887| 0.0291405| 0.0300055| 2.235949|
|2  |apply+cumprod | 0.351296| 0.3600225| 0.4143503| 0.3662360| 0.3761320| 2.548967|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 13.16652| 13.14287| 7.954706| 12.56794| 12.53544| 1.139993|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.033755| 0.034258| 0.0366990| 0.0359245| 0.0374530| 0.053088|
|2  |apply+cumprod | 0.352841| 0.357319| 0.4340724| 0.3654660| 0.3739545| 2.616052|


|   |expr          |    min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.000|  1.00000|  1.0000|  1.00000| 1.000000|  1.00000|
|2  |apply+cumprod | 10.453| 10.43024| 11.8279| 10.17317| 9.984634| 49.27765|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colCumprods | 26.681| 27.393| 52.08870| 29.1405| 30.0055| 2235.949|
|2  |rowCumprods | 33.755| 34.258| 36.69904| 35.9245| 37.4530|   53.088|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.265132| 1.250611| 0.704549| 1.232803| 1.248204| 0.0237429|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611053 32.7    1168576 62.5  1168576  62.5
Vcells 942641  7.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611047 32.7    1168576 62.5  1168576  62.5
Vcells 947684  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.026163| 0.0269680| 0.0413512| 0.0286065| 0.0292205| 1.286438|
|2  |apply+cumprod | 0.259461| 0.2625225| 0.2953733| 0.2642190| 0.2717155| 1.525027|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumprod | 9.917097| 9.734593| 7.143036| 9.236327| 9.298797| 1.185465|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods   | 0.034096| 0.0346625| 0.0497285| 0.036518| 0.0368565| 1.320907|
|2  |apply+cumprod | 0.258842| 0.2622075| 0.2914865| 0.264139| 0.2688140| 1.527170|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+cumprod | 7.591565| 7.564587| 5.861559| 7.233118| 7.29353| 1.156153|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|1  |colCumprods | 26.163| 26.9680| 41.35123| 28.6065| 29.2205| 1286.438|
|2  |rowCumprods | 34.096| 34.6625| 49.72849| 36.5180| 36.8565| 1320.907|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.303214| 1.28532| 1.202588| 1.276563| 1.261323| 1.026794|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611091 32.7    1168576 62.5  1168576  62.5
Vcells 943227  7.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611085 32.7    1168576 62.5  1168576  62.5
Vcells 948270  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.027578| 0.028261| 0.0422336| 0.0302565| 0.0317785| 1.146247|
|2  |apply+cumprod | 1.140884| 1.177034| 1.2356114| 1.1922060| 1.2173845| 2.351560|


|   |expr          |      min|      lq|     mean|  median|       uq|     max|
|:--|:-------------|--------:|-------:|--------:|-------:|--------:|-------:|
|1  |colCumprods   |  1.00000|  1.0000|  1.00000|  1.0000|  1.00000| 1.00000|
|2  |apply+cumprod | 41.36935| 41.6487| 29.25661| 39.4033| 38.30843| 2.05153|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods   | 0.031731| 0.0326585| 0.0358714| 0.0346845| 0.037048| 0.050756|
|2  |apply+cumprod | 1.151711| 1.1782060| 1.2603124| 1.2014890| 1.237787| 2.476092|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 36.29608| 36.07655| 35.13415| 34.64052| 33.41036| 48.78422|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|1  |colCumprods | 27.578| 28.2610| 42.23358| 30.2565| 31.7785| 1146.247|
|2  |rowCumprods | 31.731| 32.6585| 35.87143| 34.6845| 37.0480|   50.756|


|   |expr        |      min|       lq|     mean|   median|      uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCumprods | 1.150591| 1.155603| 0.849358| 1.146349| 1.16582| 0.0442802|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611126 32.7    1168576 62.5  1168576  62.5
Vcells 943619  7.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611120 32.7    1168576 62.5  1168576  62.5
Vcells 993662  7.6    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |colCumprods   | 0.239948| 0.243135| 0.3801948| 0.2546785| 0.263964|  2.272118|
|2  |apply+cumprod | 3.317391| 3.460707| 4.7405500| 3.5687590| 5.391057| 45.462320|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|2  |apply+cumprod | 13.82546| 14.23368| 12.46874| 14.0128| 20.42345| 20.00878|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.306570| 0.3101465| 0.7758788| 0.3218715| 0.3276845| 43.38916|
|2  |apply+cumprod | 3.368203| 3.5526585| 4.8749630| 4.0131005| 5.4319430| 45.00163|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000| 1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 10.98673| 11.45478| 6.28315| 12.46802| 16.57675| 1.037163|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 239.948| 243.1350| 380.1947| 254.6785| 263.9640|  2272.118|
|2  |rowCumprods | 306.570| 310.1465| 775.8788| 321.8715| 327.6845| 43389.161|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|2  |rowCumprods | 1.277652| 1.275614| 2.04074| 1.263835| 1.241398| 19.09635|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611164 32.7    1168576 62.5  1168576  62.5
Vcells 944091  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611158 32.7    1168576 62.5  1168576  62.5
Vcells 994134  7.6    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCumprods   | 0.235220| 0.2363895| 0.3423871| 0.2434375| 0.2521075|  1.579923|
|2  |apply+cumprod | 2.365622| 2.4032455| 3.3347367| 2.4712265| 3.5929780| 43.526015|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 10.05706| 10.16646| 9.739669| 10.15138| 14.25177| 27.54945|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowCumprods   | 0.312010| 0.321597| 0.4058554| 0.3278975| 0.3387125|  1.668927|
|2  |apply+cumprod | 2.386914| 2.460240| 3.3960895| 2.5660815| 3.6440465| 43.296066|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   | 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|
|2  |apply+cumprod | 7.65012| 7.650073| 8.367732| 7.825865| 10.75852| 25.94246|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 235.22| 236.3895| 342.3870| 243.4375| 252.1075| 1579.923|
|2  |rowCumprods | 312.01| 321.5970| 405.8554| 327.8975| 338.7125| 1668.927|


|   |expr        |     min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCumprods | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.32646| 1.360454| 1.18537| 1.346947| 1.343524| 1.056334|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611199 32.7    1168576 62.5  1168576  62.5
Vcells 1060335  8.1    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611193 32.7    1168576 62.5  1168576  62.5
Vcells 1060478  8.1    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.002797| 0.0033680| 0.0043533| 0.0042855| 0.0050665| 0.018749|
|2  |apply+cumprod | 0.035824| 0.0373845| 0.0389796| 0.0382545| 0.0392700| 0.086193|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumprod | 12.80801| 11.09991| 8.954129| 8.926496| 7.750913| 4.597205|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods   | 0.003027| 0.003468| 0.0044838| 0.004136| 0.0051920| 0.020020|
|2  |apply+cumprod | 0.036652| 0.037805| 0.0399448| 0.038823| 0.0398805| 0.087758|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumprod | 12.10836| 10.9011| 8.908685| 9.386605| 7.681144| 4.383516|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowCumprods | 3.027| 3.468| 4.48380| 4.1360| 5.1920| 20.020|
|1  |colCumprods | 2.797| 3.368| 4.35326| 4.2855| 5.0665| 18.749|


|   |expr        |       min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowCumprods | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods | 0.9240172| 0.9711649| 0.9708863| 1.036146| 0.9758282| 0.9365135|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611236 32.7    1168576 62.5  1168576  62.5
Vcells 1060361  8.1    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611230 32.7    1168576 62.5  1168576  62.5
Vcells 1070404  8.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.016627| 0.0175390| 0.0193144| 0.0187385| 0.0192385| 0.036411|
|2  |apply+cumprod | 0.344516| 0.3481535| 0.4096872| 0.3532110| 0.3592665| 2.180588|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 20.72027| 19.85025| 21.21149| 18.84948| 18.67435| 59.88817|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods   | 0.012723| 0.0132920| 0.0150997| 0.014263| 0.015343| 0.034946|
|2  |apply+cumprod | 0.347257| 0.3500905| 0.4203759| 0.358295| 0.365936| 2.343957|


|   |expr          |      min|       lq|  mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-----:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 27.29364| 26.33844| 27.84| 25.12059| 23.85036| 67.07369|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCumprods | 12.723| 13.292| 15.09971| 14.2630| 15.3430| 34.946|
|1  |colCumprods | 16.627| 17.539| 19.31440| 18.7385| 19.2385| 36.411|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.306846| 1.319516| 1.279124| 1.313784| 1.253894| 1.041922|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611271 32.7    1168576 62.5  1168576  62.5
Vcells 1061141  8.1    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611265 32.7    1168576 62.5  1168576  62.5
Vcells 1071184  8.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumprods   | 0.030880| 0.0318965| 0.0461302| 0.033005| 0.0339065| 1.247171|
|2  |apply+cumprod | 0.459833| 0.4620585| 0.4937714| 0.463959| 0.4751075| 1.691159|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 14.89096| 14.48618| 10.70387| 14.05723| 14.01228| 1.355996|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.030447| 0.0312140| 0.0445079| 0.0324415| 0.0334245| 1.226548|
|2  |apply+cumprod | 0.459925| 0.4633765| 0.4954768| 0.4650415| 0.4765045| 1.680105|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 15.10576| 14.84515| 11.13233| 14.33477| 14.25614| 1.369783|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods | 30.447| 31.2140| 44.50793| 32.4415| 33.4245| 1226.548|
|1  |colCumprods | 30.880| 31.8965| 46.13019| 33.0050| 33.9065| 1247.171|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colCumprods | 1.014221| 1.021865| 1.036449| 1.01737| 1.014421| 1.016814|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611309 32.7    1168576 62.5  1168576  62.5
Vcells 1062080  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611303 32.7    1168576 62.5  1168576  62.5
Vcells 1072123  8.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.014781| 0.015329| 0.0294329| 0.0168215| 0.0184445| 1.155780|
|2  |apply+cumprod | 1.115558| 1.142919| 1.2053606| 1.1639060| 1.1979155| 2.440349|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.00000|
|2  |apply+cumprod | 75.47243| 74.55927| 40.95287| 69.19157| 64.94703| 2.11143|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   | 0.012041| 0.0129875| 0.015950| 0.014331| 0.015944| 0.042537|
|2  |apply+cumprod | 1.102402| 1.1342665| 1.204142| 1.147422| 1.174373| 2.439277|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|2  |apply+cumprod | 91.55402| 87.33525| 75.49478| 80.0657| 73.65614| 57.34483|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods | 12.041| 12.9875| 15.95000| 14.3310| 15.9440|   42.537|
|1  |colCumprods | 14.781| 15.3290| 29.43287| 16.8215| 18.4445| 1155.780|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|1  |colCumprods | 1.227556| 1.180289| 1.845321| 1.173784| 1.15683| 27.17117|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611344 32.7    1168576 62.5  1168576  62.5
Vcells 1062103  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611338 32.7    1168576 62.5  1168576  62.5
Vcells 1162146  8.9    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCumprods   | 0.138661| 0.1429735| 0.3318922| 0.1488725| 0.1619235|  2.301838|
|2  |apply+cumprod | 3.218306| 3.3682240| 5.0513451| 3.8520510| 5.0974545| 46.601824|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 23.20989| 23.55838| 15.21984| 25.87483| 31.48063| 20.24548|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods   | 0.096657| 0.104029| 0.2708215| 0.1108175| 0.126341|  1.91963|
|2  |apply+cumprod | 3.296592| 3.437770| 5.1766820| 4.8992610| 5.180935| 46.26076|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 34.10609| 33.04627| 19.11474| 44.21017| 41.00755| 24.09879|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods |  96.657| 104.0290| 270.8215| 110.8175| 126.3410| 1919.630|
|1  |colCumprods | 138.661| 142.9735| 331.8922| 148.8725| 161.9235| 2301.838|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.434568| 1.374362| 1.225502| 1.343402| 1.281639| 1.199105|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611380 32.7    1168576 62.5  1168576  62.5
Vcells 1063214  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611374 32.7    1168576 62.5  1168576  62.5
Vcells 1163257  8.9    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|    median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|---------:|--------:|---------:|
|1  |colCumprods   | 0.287125| 0.291096| 0.424441| 0.3048475| 0.316165|  1.594602|
|2  |apply+cumprod | 4.362810| 4.423388| 5.853276| 4.7848005| 5.657201| 46.138338|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 15.19481| 15.19563| 13.79055| 15.69572| 17.89319| 28.93408|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowCumprods   | 0.244982| 0.254489| 0.3793186| 0.2622855| 0.2732075|  1.480776|
|2  |apply+cumprod | 4.405616| 4.554481| 5.9887486| 5.6017235| 5.7169685| 47.050963|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 17.98343| 17.89658| 15.78817| 21.35735| 20.92537| 31.77453|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 244.982| 254.489| 379.3186| 262.2855| 273.2075| 1480.776|
|1  |colCumprods | 287.125| 291.096| 424.4410| 304.8475| 316.1650| 1594.602|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.172025| 1.143845| 1.118956| 1.162274| 1.157234| 1.076869|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
Total processing time was 12.34 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumprods')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:09:36 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



