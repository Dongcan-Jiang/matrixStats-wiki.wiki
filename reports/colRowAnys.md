





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks

This report benchmark the performance of colAnys() and rowAnys() against alternative methods.

## Alternative methods

* apply() + any()
* colSums() > 0 or rowSums() > 0


## Data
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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646970 34.6    1168576 62.5  1168576  62.5
Vcells 1008045  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645842 34.5    1168576 62.5  1168576  62.5
Vcells 1005089  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |colAnys     | 0.005005| 0.005968| 0.0081004| 0.008855| 0.009625| 0.026948|   100|a   |
|3  |colSums > 0 | 0.011165| 0.012319| 0.0150719| 0.015399| 0.016169| 0.086231|   100| b  |
|2  |apply+any   | 0.084306| 0.088155| 0.0902071| 0.088925| 0.090080| 0.187088|   100|  c |


|   |expr        |       min|        lq|     mean|    median|       uq|      max| neval|cld |
|:--|:-----------|---------:|---------:|--------:|---------:|--------:|--------:|-----:|:---|
|1  |colAnys     |  1.000000|  1.000000|  1.00000|  1.000000| 1.000000| 1.000000|   100|a   |
|3  |colSums > 0 |  2.230769|  2.064176|  1.86063|  1.739018| 1.679896| 3.199904|   100| b  |
|2  |apply+any   | 16.844356| 14.771280| 11.13609| 10.042349| 9.358961| 6.942556|   100|  c |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAnys     | 0.002696| 0.004620| 0.0071919| 0.006160| 0.0073150| 0.030798|   100|a   |
|3  |rowSums > 0 | 0.005775| 0.007700| 0.0114726| 0.010395| 0.0121265| 0.080071|   100|a   |
|2  |apply+any   | 0.052740| 0.056974| 0.0709249| 0.060439| 0.0879625| 0.154367|   100| b  |


|   |expr        |       min|        lq|     mean|   median|        uq|      max| neval|cld |
|:--|:-----------|---------:|---------:|--------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAnys     |  1.000000|  1.000000| 1.000000| 1.000000|  1.000000| 1.000000|   100|a   |
|3  |rowSums > 0 |  2.142062|  1.666667| 1.595219| 1.687500|  1.657758| 2.599877|   100|a   |
|2  |apply+any   | 19.562314| 12.332035| 9.861811| 9.811526| 12.024949| 5.012241|   100| b  |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max| neval|cld |
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|-----:|:---|
|2  |rowAnys | 2.696| 4.620| 7.19187|  6.160| 7.315| 30.798|   100|a   |
|1  |colAnys | 5.005| 5.968| 8.10043|  8.855| 9.625| 26.948|   100|a   |


|   |expr    |      min|       lq|     mean| median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|------:|--------:|---------:|-----:|:---|
|2  |rowAnys | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000|   100|a   |
|1  |colAnys | 1.856454| 1.291775| 1.126332| 1.4375| 1.315789| 0.8749919|   100|a   |
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645904 34.5    1168576 62.5  1168576  62.5
Vcells 1006271  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645898 34.5    1168576 62.5  1168576  62.5
Vcells 1011314  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnys     | 0.003850| 0.0053905| 0.0089473| 0.0084700| 0.0107800| 0.025408|   100|a   |
|3  |colSums > 0 | 0.017709| 0.0200190| 0.0247419| 0.0240605| 0.0265620| 0.103553|   100| b  |
|2  |apply+any   | 0.360318| 0.3699420| 0.4173217| 0.4290320| 0.4440455| 0.677135|   100|  c |


|   |expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnys     |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums > 0 |  4.59974|  3.713756|  2.765292|  2.840673|  2.464007|  4.075606|   100| b  |
|2  |apply+any   | 93.58909| 68.628513| 46.642247| 50.653129| 41.191605| 26.650464|   100|  c |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnys     | 0.015399| 0.0173240| 0.0251269| 0.0217510| 0.0290645| 0.091235|   100|a   |
|3  |rowSums > 0 | 0.038881| 0.0413835| 0.0603579| 0.0465800| 0.0619785| 0.803399|   100|a   |
|2  |apply+any   | 0.364937| 0.4334590| 0.5697750| 0.4502045| 0.6521130| 1.810054|   100| b  |


|   |expr        |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowSums > 0 |  2.524904|  2.388796|  2.402123|  2.141511|  2.132447|  8.80582|   100|a   |
|2  |apply+any   | 23.698747| 25.020723| 22.675908| 20.698106| 22.436753| 19.83947|   100| b  |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:-------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|colAnys |  3.850|  5.3905|  8.94729|  8.470| 10.7800| 25.408|   100|a   |
|rowAnys | 15.399| 17.3240| 25.12689| 21.751| 29.0645| 91.235|   100| b  |


|expr    |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colAnys | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowAnys | 3.99974| 3.213802| 2.808324| 2.568005| 2.69615| 3.590798|   100| b  |
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645944 34.5    1168576 62.5  1168576  62.5
Vcells 1006757  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645938 34.5    1168576 62.5  1168576  62.5
Vcells 1011800  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colAnys     | 0.002310| 0.003850| 0.0066799| 0.0065450| 0.007893| 0.056589|   100|a   |
|3  |colSums > 0 | 0.015399| 0.018094| 0.0207962| 0.0215580| 0.022329| 0.035802|   100| b  |
|2  |apply+any   | 0.220579| 0.227124| 0.2663390| 0.2908335| 0.294876| 0.414211|   100|  c |


|   |expr        |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnys     |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|3  |colSums > 0 |  6.666234|  4.69974|  3.113258|  3.293812|  2.828962| 0.6326671|   100| b  |
|2  |apply+any   | 95.488745| 58.99325| 39.871888| 44.435982| 37.359179| 7.3196381|   100|  c |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnys     | 0.020018| 0.0234830| 0.0320175| 0.0257925| 0.0284870| 0.384955|   100|a   |
|3  |rowSums > 0 | 0.039266| 0.0444630| 0.0560040| 0.0529315| 0.0648655| 0.092005|   100| b  |
|2  |apply+any   | 0.222504| 0.2919885| 0.3246403| 0.3008425| 0.3462670| 0.700617|   100|  c |


|   |expr        |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|   100|a   |
|3  |rowSums > 0 |  1.961535|  1.893412|  1.749169|  2.052205|  2.277021| 0.239002|   100| b  |
|2  |apply+any   | 11.115196| 12.434037| 10.139462| 11.663953| 12.155264| 1.819997|   100|  c |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colAnys |  2.310|  3.850|  6.67987|  6.5450|  7.893|  56.589|   100|a   |
|rowAnys | 20.018| 23.483| 32.01751| 25.7925| 28.487| 384.955|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAnys | 8.665801| 6.099481| 4.793134| 3.940794| 3.609147| 6.802647|   100| b  |
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645965 34.5    1168576 62.5  1168576  62.5
Vcells 1007421  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645968 34.5    1168576 62.5  1168576  62.5
Vcells 1012479  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |colAnys     | 0.015784| 0.0238680| 0.0365100| 0.036764| 0.0483125| 0.074297|   100|a   |
|3  |colSums > 0 | 0.027717| 0.0454255| 0.0738505| 0.055819| 0.0823810| 1.319237|   100|a   |
|2  |apply+any   | 1.749232| 2.1413065| 3.0974935| 3.281156| 3.6460915| 6.340191|   100| b  |


|   |expr        |        min|        lq|     mean|    median|       uq|      max| neval|cld |
|:--|:-----------|----------:|---------:|--------:|---------:|--------:|--------:|-----:|:---|
|1  |colAnys     |   1.000000|  1.000000|  1.00000|  1.000000|  1.00000|  1.00000|   100|a   |
|3  |colSums > 0 |   1.756019|  1.903197|  2.02275|  1.518306|  1.70517| 17.75626|   100|a   |
|2  |apply+any   | 110.823112| 89.714534| 84.83969| 89.249143| 75.46891| 85.33576|   100| b  |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |rowAnys     | 0.035032| 0.039266| 0.0531746| 0.0529320| 0.064288| 0.101629|   100|a   |
|3  |rowSums > 0 | 0.047351| 0.050430| 0.0769687| 0.0756445| 0.099319| 0.167456|   100|a   |
|2  |apply+any   | 1.798505| 2.108970| 2.9457371| 3.1296760| 3.395872| 6.428731|   100| b  |


|   |expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnys     |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums > 0 |  1.35165|  1.284317|  1.447471|  1.429088|  1.544907|  1.647719|   100|a   |
|2  |apply+any   | 51.33892| 53.709838| 55.397457| 59.126351| 52.822790| 63.256856|   100| b  |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|      uq|     max| neval|cld |
|:-------|------:|------:|--------:|------:|-------:|-------:|-----:|:---|
|colAnys | 15.784| 23.868| 36.50996| 36.764| 48.3125|  74.297|   100|a   |
|rowAnys | 35.032| 39.266| 53.17459| 52.932| 64.2880| 101.629|   100| b  |


|expr    |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowAnys | 2.219463| 1.645132| 1.456441| 1.439778| 1.33067| 1.367875|   100| b  |
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646018 34.6    1168576 62.5  1168576  62.5
Vcells 1007903  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646012 34.6    1168576 62.5  1168576  62.5
Vcells 1057946  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnys     | 0.016939| 0.024638| 0.0493289| 0.0402285| 0.0656355|  0.220964|   100|a   |
|3  |colSums > 0 | 0.128191| 0.172460| 0.2200444| 0.2121105| 0.2625400|  0.644029|   100|a   |
|2  |apply+any   | 3.367962| 4.138255| 5.6519087| 5.5183140| 6.1900585| 13.144250|   100| b  |


|   |expr        |        min|         lq|       mean|     median|       uq|       max| neval|cld |
|:--|:-----------|----------:|----------:|----------:|----------:|--------:|---------:|-----:|:---|
|1  |colAnys     |   1.000000|   1.000000|   1.000000|   1.000000|  1.00000|  1.000000|   100|a   |
|3  |colSums > 0 |   7.567802|   6.999757|   4.460759|   5.272642|  3.99997|  2.914633|   100|a   |
|2  |apply+any   | 198.828857| 167.962274| 114.575967| 137.174242| 94.30961| 59.485934|   100| b  |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnys     | 0.125111| 0.1560995| 0.1782538| 0.1753475| 0.1919005|  0.478498|   100|a   |
|3  |rowSums > 0 | 0.336450| 0.3851470| 0.4927919| 0.4904320| 0.5304675|  2.556095|   100|a   |
|2  |apply+any   | 3.772934| 5.9433035| 7.1392548| 6.5790540| 7.3662850| 15.335407|   100| b  |


|   |expr        |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums > 0 |  2.689212|  2.467317|  2.764552|  2.796915|  2.764284|  5.341914|   100|a   |
|2  |apply+any   | 30.156693| 38.073815| 40.051055| 37.520090| 38.385960| 32.049051|   100| b  |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|   median|       uq|     max| neval|cld |
|:-------|-------:|--------:|---------:|--------:|--------:|-------:|-----:|:---|
|colAnys |  16.939|  24.6380|  49.32892|  40.2285|  65.6355| 220.964|   100|a   |
|rowAnys | 125.111| 156.0995| 178.25385| 175.3475| 191.9005| 478.498|   100| b  |


|expr    |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowAnys | 7.385973| 6.335721| 3.613577| 4.358788| 2.92373| 2.165502|   100| b  |
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646049 34.6    1168576 62.5  1168576  62.5
Vcells 1008442  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646043 34.6    1168576 62.5  1168576  62.5
Vcells 1058485  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnys     | 0.005005| 0.0098175| 0.0242146| 0.0275250| 0.0361865| 0.069293|   100|a   |
|3  |colSums > 0 | 0.114332| 0.1680330| 0.2044422| 0.2001775| 0.2307810| 0.712550|   100|a   |
|2  |apply+any   | 1.957107| 2.8215200| 3.4383471| 3.1175495| 3.5906580| 7.478499|   100| b  |


|   |expr        |       min|        lq|       mean|    median|        uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|----------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnys     |   1.00000|   1.00000|   1.000000|   1.00000|  1.000000|   1.00000|   100|a   |
|3  |colSums > 0 |  22.84356|  17.11566|   8.442933|   7.27257|  6.377544|  10.28315|   100|a   |
|2  |apply+any   | 391.03037| 287.39700| 141.994852| 113.26247| 99.226452| 107.92575|   100| b  |
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnys     | 0.115872| 0.1380065| 0.1586674| 0.1541745| 0.1755400|  0.256765|   100|a   |
|3  |rowSums > 0 | 0.332986| 0.3811050| 0.4933732| 0.4552090| 0.4967845|  5.025959|   100| b  |
|2  |apply+any   | 1.983668| 3.1431490| 3.9591589| 3.6730385| 4.3386235| 10.045371|   100|  c |


|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnys     |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowSums > 0 |  2.87374|  2.76150|  3.109482|  2.952557|  2.830036| 19.57416|   100| b  |
|2  |apply+any   | 17.11948| 22.77537| 24.952573| 23.823904| 24.715868| 39.12282|   100|  c |
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|   median|       uq|     max| neval|cld |
|:-------|-------:|--------:|---------:|--------:|--------:|-------:|-----:|:---|
|colAnys |   5.005|   9.8175|  24.21459|  27.5250|  36.1865|  69.293|   100|a   |
|rowAnys | 115.872| 138.0065| 158.66736| 154.1745| 175.5400| 256.765|   100| b  |


|expr    |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colAnys |  1.00000|  1.00000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowAnys | 23.15125| 14.05719| 6.552552| 5.601253| 4.85098| 3.705497|   100| b  |
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 19.99 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnys')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:08:27 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



