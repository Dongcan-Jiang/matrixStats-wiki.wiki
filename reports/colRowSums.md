





[matrixStats]: Benchmark report

---------------------------------------



# colSums() and rowSums() benchmarks

This report benchmark the performance of colSums() and rowSums() against alternative methods.

## Alternative methods

* .colSums() and .rowSums()
* apply() + sum()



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
Ncells  780446 41.7    1442291 77.1  1442291  77.1
Vcells 1110848  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779370 41.7    1442291 77.1  1442291  77.1
Vcells 1108087  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.001905| 0.0024195| 0.0028700| 0.002695| 0.0031235| 0.015108|
|1  |colSums   | 0.004196| 0.0048400| 0.0055973| 0.005512| 0.0062010| 0.010564|
|3  |apply+sum | 0.027786| 0.0291130| 0.0300990| 0.029578| 0.0300625| 0.070997|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000| 1.0000000|
|1  |colSums   |  2.202625|  2.000413|  1.950265|  2.045269| 1.985273| 0.6992322|
|3  |apply+sum | 14.585827| 12.032651| 10.487387| 10.975139| 9.624620| 4.6992984|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.001709| 0.002214| 0.0024854| 0.0024155| 0.0026635| 0.008122|
|1  |rowSums   | 0.003767| 0.004523| 0.0050767| 0.0050970| 0.0055300| 0.009547|
|3  |apply+sum | 0.028035| 0.028871| 0.0304443| 0.0293860| 0.0300055| 0.071541|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|1  |rowSums   |  2.204213|  2.042909|  2.042666|  2.110122|  2.076215| 1.175449|
|3  |apply+sum | 16.404330| 13.040199| 12.249518| 12.165597| 11.265440| 8.808298|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x10,benchmark.png)
![](figures/rowSums,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowSums | 3.767| 4.523| 5.07674|  5.097| 5.530|  9.547|
|1  |colSums | 4.196| 4.840| 5.59730|  5.512| 6.201| 10.564|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colSums | 1.113884| 1.070086| 1.102538| 1.08142| 1.121338| 1.106526|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779431 41.7    1442291 77.1  1442291  77.1
Vcells 1109267  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779425 41.7    1442291 77.1  1442291  77.1
Vcells 1114310  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.010696| 0.0110910| 0.0116659| 0.0115080| 0.0122685| 0.014168|
|1  |colSums   | 0.013150| 0.0139035| 0.0150319| 0.0151885| 0.0157525| 0.031588|
|3  |apply+sum | 0.223775| 0.2293270| 0.2342633| 0.2325670| 0.2369355| 0.290706|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.229432|  1.253584|  1.288535|  1.319821|  1.283979|  2.229531|
|3  |apply+sum | 20.921373| 20.676855| 20.081015| 20.209159| 19.312508| 20.518492|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.027527| 0.0280535| 0.0284713| 0.0282625| 0.0287945| 0.034047|
|1  |rowSums   | 0.029895| 0.0303975| 0.0312548| 0.0310425| 0.0320555| 0.035645|
|3  |apply+sum | 0.225077| 0.2288475| 0.2332079| 0.2312005| 0.2348570| 0.296967|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.086025| 1.083555| 1.097767| 1.098364| 1.113251| 1.046935|
|3  |apply+sum | 8.176590| 8.157538| 8.190989| 8.180469| 8.156315| 8.722266|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x100,benchmark.png)
![](figures/rowSums,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 13.150| 13.9035| 15.03193| 15.1885| 15.7525| 31.588|
|2  |rowSums | 29.895| 30.3975| 31.25482| 31.0425| 32.0555| 35.645|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.273384| 2.18632| 2.079229| 2.043816| 2.034947| 1.128435|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779467 41.7    1442291 77.1  1442291  77.1
Vcells 1109504  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779461 41.7    1442291 77.1  1442291  77.1
Vcells 1114547  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.010211| 0.0106735| 0.0112641| 0.0109330| 0.011811| 0.021577|
|1  |colSums   | 0.012655| 0.0133100| 0.0142441| 0.0136455| 0.015283| 0.019424|
|3  |apply+sum | 0.123591| 0.1248130| 0.1267173| 0.1256805| 0.127006| 0.169830|


|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|1  |colSums   |  1.23935|  1.247014|  1.264554|  1.248102|  1.293963| 0.9002178|
|3  |apply+sum | 12.10371| 11.693727| 11.249637| 11.495518| 10.753196| 7.8708810|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.031583| 0.0322775| 0.0326017| 0.0325765| 0.0329390| 0.034995|
|1  |rowSums   | 0.034195| 0.0348595| 0.0358864| 0.0360150| 0.0366115| 0.049960|
|3  |apply+sum | 0.138281| 0.1395395| 0.1419608| 0.1408380| 0.1426975| 0.180859|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.082703| 1.079994| 1.100752| 1.105552| 1.111494| 1.427633|
|3  |apply+sum | 4.378336| 4.323120| 4.354402| 4.323301| 4.332175| 5.168138|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x10,benchmark.png)
![](figures/rowSums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums | 12.655| 13.3100| 14.24409| 13.6455| 15.2830| 19.424|
|2  |rowSums | 34.195| 34.8595| 35.88637| 36.0150| 36.6115| 49.960|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowSums | 2.702094| 2.619046| 2.519387| 2.639332| 2.39557| 2.572076|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779505 41.7    1442291 77.1  1442291  77.1
Vcells 1110191  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779499 41.7    1442291 77.1  1442291  77.1
Vcells 1115234  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.013101| 0.0141025| 0.0149741| 0.0147825| 0.015379| 0.025247|
|1  |colSums   | 0.015680| 0.0172385| 0.0186999| 0.0182490| 0.020042| 0.029427|
|3  |apply+sum | 1.109673| 1.1658890| 1.2511494| 1.2258660| 1.268926| 2.689299|


|   |expr      |       min|        lq|      mean|   median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|1  |colSums   |  1.196855|  1.222372|  1.248822|  1.23450|  1.303206|   1.165564|
|3  |apply+sum | 84.701397| 82.672505| 83.554456| 82.92684| 82.510306| 106.519547|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.028259| 0.0288910| 0.0301374| 0.0296590| 0.0305195| 0.038069|
|1  |rowSums   | 0.030755| 0.0319235| 0.0336357| 0.0330545| 0.0341020| 0.044949|
|3  |apply+sum | 1.106041| 1.1465585| 1.2343575| 1.1720680| 1.2119665| 2.737133|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  1.088326|  1.104963|  1.116077|  1.114485|  1.117384|  1.180724|
|3  |apply+sum | 39.139425| 39.685663| 40.957692| 39.518123| 39.711217| 71.899262|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x1000,benchmark.png)
![](figures/rowSums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colSums | 15.680| 17.2385| 18.69994| 18.2490| 20.042| 29.427|
|2  |rowSums | 30.755| 31.9235| 33.63565| 33.0545| 34.102| 44.949|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 1.961416| 1.851872| 1.798704| 1.811305| 1.701527| 1.527475|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779538 41.7    1442291 77.1  1442291  77.1
Vcells 1110599  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779532 41.7    1442291 77.1  1442291  77.1
Vcells 1160642  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.087690| 0.0883515| 0.1192276| 0.0895890| 0.092392| 2.904384|
|1  |colSums   | 0.091659| 0.0922550| 0.0959013| 0.0938235| 0.099716| 0.111349|
|3  |apply+sum | 2.056600| 2.1027505| 2.4018371| 2.1235005| 2.193611| 7.727769|


|   |expr      |       min|        lq|       mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|----------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000| 1.0000000|
|1  |colSums   |  1.045262|  1.044182|  0.8043543|  1.047266|  1.079271| 0.0383383|
|3  |apply+sum | 23.453073| 23.799828| 20.1449691| 23.702692| 23.742434| 2.6607256|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums   | 0.258630| 0.2593010| 0.2714417| 0.2652600| 0.2829975| 0.309465|
|2  |.rowSums  | 0.254867| 0.2561955| 0.2701204| 0.2678965| 0.2851350| 0.303650|
|3  |apply+sum | 2.084967| 2.1223760| 2.5013553| 2.2437985| 2.3292870| 5.751093|


|   |expr      |       min|        lq|      mean|   median|       uq|        max|
|:--|:---------|---------:|---------:|---------:|--------:|--------:|----------:|
|1  |rowSums   | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000|  1.0000000|
|2  |.rowSums  | 0.9854503| 0.9880236| 0.9951322| 1.009939| 1.007553|  0.9812095|
|3  |apply+sum | 8.0615822| 8.1849896| 9.2150741| 8.458865| 8.230769| 18.5839853|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x1000,benchmark.png)
![](figures/rowSums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colSums |  91.659|  92.255|  95.90127|  93.8235|  99.7160| 111.349|
|2  |rowSums | 258.630| 259.301| 271.44169| 265.2600| 282.9975| 309.465|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.821654| 2.810699| 2.830429| 2.827224| 2.838035| 2.779235|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779575 41.7    1442291 77.1  1442291  77.1
Vcells 1111160  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779569 41.7    1442291 77.1  1442291  77.1
Vcells 1161203  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.086109| 0.0871315| 0.0891407| 0.087631| 0.0893895| 0.120352|
|1  |colSums   | 0.090413| 0.0910775| 0.0940619| 0.091885| 0.0941815| 0.144119|
|3  |apply+sum | 1.058227| 1.0650725| 1.2532743| 1.069928| 1.0983335| 3.011390|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.049983|  1.045288|  1.055206|  1.048544|  1.053608|  1.197479|
|3  |apply+sum | 12.289389| 12.223736| 14.059505| 12.209469| 12.287053| 25.021520|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowSums  | 0.260297| 0.2609400| 0.2640326| 0.261403| 0.2623990| 0.309608|
|1  |rowSums   | 0.263708| 0.2642485| 0.2673421| 0.264970| 0.2673085| 0.304275|
|3  |apply+sum | 1.069348| 1.0780080| 1.2574910| 1.083415| 1.1017170| 2.777312|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.013104| 1.012679| 1.012535| 1.013646| 1.018710| 0.982775|
|3  |apply+sum | 4.108184| 4.131249| 4.762636| 4.144616| 4.198633| 8.970414|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x100,benchmark.png)
![](figures/rowSums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|-------:|--------:|-------:|
|1  |colSums |  90.413|  91.0775|  94.06186|  91.885|  94.1815| 144.119|
|2  |rowSums | 263.708| 264.2485| 267.34213| 264.970| 267.3085| 304.275|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.916704| 2.901359| 2.842195| 2.883713| 2.838227| 2.111276|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x100,benchmark.png)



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
Ncells  779611 41.7    1442291 77.1  1442291  77.1
Vcells 1226860  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779605 41.7    1442291 77.1  1442291  77.1
Vcells 1227003  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.001835| 0.0023575| 0.0027872| 0.0026750| 0.003115| 0.009823|
|1  |colSums   | 0.004160| 0.0048715| 0.0055245| 0.0054045| 0.006169| 0.009909|
|3  |apply+sum | 0.027893| 0.0289985| 0.0301609| 0.0295925| 0.030241| 0.071594|


|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  |  1.00000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|1  |colSums   |  2.26703|  2.066384|  1.982111|  2.020374| 1.980417| 1.008755|
|3  |apply+sum | 15.20054| 12.300530| 10.821374| 11.062617| 9.708186| 7.288405|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.001792| 0.0022880| 0.0025045| 0.0024480| 0.0026260| 0.005815|
|1  |rowSums   | 0.003969| 0.0046550| 0.0052356| 0.0052530| 0.0056235| 0.011444|
|3  |apply+sum | 0.028411| 0.0294445| 0.0306228| 0.0299985| 0.0306080| 0.072636|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |rowSums   |  2.214844|  2.034528|  2.090476|  2.145833|  2.14147|  1.968014|
|3  |apply+sum | 15.854353| 12.869100| 12.227002| 12.254289| 11.65575| 12.491144|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x10,benchmark.png)
![](figures/rowSums,double,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowSums | 3.969| 4.6550| 5.23564| 5.2530| 5.6235| 11.444|
|1  |colSums | 4.160| 4.8715| 5.52446| 5.4045| 6.1690|  9.909|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colSums | 1.048123| 1.046509| 1.055164| 1.028841| 1.097004| 0.8658686|
_Figure: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779647 41.7    1442291 77.1  1442291  77.1
Vcells 1227690  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779641 41.7    1442291 77.1  1442291  77.1
Vcells 1237733  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.009457| 0.0100415| 0.0106070| 0.010449| 0.0110220| 0.014552|
|1  |colSums   | 0.012368| 0.0130510| 0.0141525| 0.014083| 0.0147680| 0.032843|
|3  |apply+sum | 0.230297| 0.2336050| 0.2680988| 0.239207| 0.2430135| 2.991474|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colSums   |  1.307814|  1.299706|  1.334257|  1.347784|  1.339866|   2.256941|
|3  |apply+sum | 24.352014| 23.263955| 25.275596| 22.892813| 22.048040| 205.571330|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.027439| 0.0281155| 0.0284921| 0.0283635| 0.0287465| 0.035246|
|1  |rowSums   | 0.029808| 0.0305905| 0.0315108| 0.0312210| 0.0321340| 0.037932|
|3  |apply+sum | 0.230598| 0.2353190| 0.2706525| 0.2403990| 0.2455270| 3.040013|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.086337| 1.088030| 1.105948| 1.100746| 1.117840|  1.076207|
|3  |apply+sum | 8.404023| 8.369725| 9.499200| 8.475646| 8.541109| 86.251291|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x100,benchmark.png)
![](figures/rowSums,double,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|1  |colSums | 12.368| 13.0510| 14.15249| 14.083| 14.768| 32.843|
|2  |rowSums | 29.808| 30.5905| 31.51081| 31.221| 32.134| 37.932|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.410091| 2.34392| 2.226521| 2.216928| 2.175921| 1.154949|
_Figure: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779683 41.7    1442291 77.1  1442291  77.1
Vcells 1228567  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779677 41.7    1442291 77.1  1442291  77.1
Vcells 1238610  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.009975| 0.0106305| 0.0113273| 0.010948| 0.0118640| 0.021974|
|1  |colSums   | 0.012721| 0.0134160| 0.0148047| 0.013904| 0.0153705| 0.053304|
|3  |apply+sum | 0.130720| 0.1325965| 0.1513293| 0.133760| 0.1352455| 1.761510|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.275288|  1.262029|  1.306986|  1.270004|  1.295558|  2.425776|
|3  |apply+sum | 13.104762| 12.473214| 13.359663| 12.217757| 11.399654| 80.163375|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.028959| 0.0309235| 0.0314002| 0.0313630| 0.0317750| 0.036305|
|1  |rowSums   | 0.032700| 0.0334810| 0.0347331| 0.0346110| 0.0351575| 0.048823|
|3  |apply+sum | 0.142533| 0.1449080| 0.1652696| 0.1464245| 0.1487395| 1.908305|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.129183| 1.082704| 1.106140| 1.103562| 1.106452|  1.344801|
|3  |apply+sum | 4.921890| 4.686015| 5.263326| 4.668702| 4.681023| 52.563146|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x10,benchmark.png)
![](figures/rowSums,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colSums | 12.721| 13.416| 14.80466| 13.904| 15.3705| 53.304|
|2  |rowSums | 32.700| 33.481| 34.73306| 34.611| 35.1575| 48.823|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.570553| 2.495602| 2.34609| 2.489284| 2.287336| 0.915935|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779721 41.7    1442291 77.1  1442291  77.1
Vcells 1228593  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779715 41.7    1442291 77.1  1442291  77.1
Vcells 1238636  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.010014| 0.010746| 0.0118836| 0.0114395| 0.0122525| 0.021991|
|1  |colSums   | 0.013122| 0.013909| 0.0155095| 0.0148080| 0.0160535| 0.026505|
|3  |apply+sum | 1.100230| 1.152117| 1.2093126| 1.1706635| 1.1964265| 2.851798|


|   |expr      |        min|         lq|       mean|     median|        uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|---------:|----------:|
|2  |.colSums  |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|
|1  |colSums   |   1.310366|   1.294342|   1.305119|   1.294462|  1.310222|   1.205266|
|3  |apply+sum | 109.869183| 107.213614| 101.763240| 102.335198| 97.647541| 129.680233|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.028175| 0.0290705| 0.0301376| 0.0294675| 0.0311455| 0.039557|
|1  |rowSums   | 0.030761| 0.0317005| 0.0331681| 0.0329620| 0.0336100| 0.046938|
|3  |apply+sum | 1.086800| 1.1515535| 1.2155725| 1.1820095| 1.2235600| 2.688010|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  1.091784|  1.09047|  1.100553|  1.118588|  1.079129|  1.186592|
|3  |apply+sum | 38.573203| 39.61244| 40.334018| 40.112310| 39.285290| 67.952828|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x1000,benchmark.png)
![](figures/rowSums,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colSums | 13.122| 13.9090| 15.50950| 14.808| 16.0535| 26.505|
|2  |rowSums | 30.761| 31.7005| 33.16809| 32.962| 33.6100| 46.938|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.344231| 2.279136| 2.138566| 2.225959| 2.093624| 1.770911|
_Figure: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779754 41.7    1442291 77.1  1442291  77.1
Vcells 1229647  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779748 41.7    1442291 77.1  1442291  77.1
Vcells 1329690 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.076036| 0.0774665| 0.0798331| 0.078533| 0.0808305| 0.094202|
|1  |colSums   | 0.080693| 0.0818875| 0.0858771| 0.083326| 0.0875185| 0.125964|
|3  |apply+sum | 2.108947| 2.1614290| 2.7357473| 2.216827| 2.2986675| 6.801433|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.061247|  1.05707|  1.075708|  1.061032|  1.082741|  1.337169|
|3  |apply+sum | 27.736164| 27.90147| 34.268334| 28.227968| 28.438121| 72.200516|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |.rowSums  | 0.255035| 0.262779| 0.2674528| 0.2637885| 0.271629| 0.310559|
|1  |rowSums   | 0.258980| 0.266426| 0.2714091| 0.2681870| 0.277091| 0.294700|
|3  |apply+sum | 2.182533| 2.257716| 2.9042332| 2.3307310| 2.581419| 6.759499|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.015469| 1.013879|  1.014792| 1.016674| 1.020108|  0.948934|
|3  |apply+sum | 8.557778| 8.591693| 10.858862| 8.835605| 9.503474| 21.765587|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x1000,benchmark.png)
![](figures/rowSums,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|-------:|--------:|-------:|
|1  |colSums |  80.693|  81.8875|  85.87712|  83.326|  87.5185| 125.964|
|2  |rowSums | 258.980| 266.4260| 271.40910| 268.187| 277.0910| 294.700|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 3.209448| 3.253561| 3.160436| 3.218527| 3.166085| 2.339557|
_Figure: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779791 41.7    1442291 77.1  1442291  77.1
Vcells 1229672  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779785 41.7    1442291 77.1  1442291  77.1
Vcells 1329715 10.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |.colSums  | 0.085373| 0.0869240| 0.0895129| 0.0885920| 0.090506|  0.102836|
|1  |colSums   | 0.089162| 0.0916965| 0.0940184| 0.0930865| 0.095760|  0.111610|
|3  |apply+sum | 1.131480| 1.1563995| 2.1517801| 1.1782555| 1.266831| 62.506872|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|1  |colSums   |  1.044382|  1.054904|  1.050334|  1.050733|  1.058051|   1.08532|
|3  |apply+sum | 13.253371| 13.303570| 24.038782| 13.299796| 13.997205| 607.83064|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.260057| 0.261148| 0.2697548| 0.2624550| 0.2791510| 0.330267|
|1  |rowSums   | 0.263591| 0.264534| 0.2757404| 0.2689095| 0.2870905| 0.415804|
|3  |apply+sum | 1.151927| 1.176212| 1.6175446| 1.2013580| 1.6032645| 5.201148|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.013589| 1.012966| 1.022189| 1.024593| 1.028442|  1.258994|
|3  |apply+sum | 4.429517| 4.504005| 5.996351| 4.577387| 5.743359| 15.748313|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x100,benchmark.png)
![](figures/rowSums,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colSums |  89.162|  91.6965|  94.01837|  93.0865|  95.7600| 111.610|
|2  |rowSums | 263.591| 264.5340| 275.74036| 268.9095| 287.0905| 415.804|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums | 2.956316| 2.884887| 2.932835| 2.888813| 2.998021| 3.725509|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 11.28 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:53:17 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



