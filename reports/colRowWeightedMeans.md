





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMeans() and rowWeightedMeans() benchmarks

This report benchmark the performance of colWeightedMeans() and rowWeightedMeans() against alternative methods.

## Alternative methods

* apply() + weighted.mean()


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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734559 92.7    2637877 140.9  2637877 140.9
Vcells 1836140 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734267 92.7    2637877 140.9  2637877 140.9
Vcells 1834783 14.0    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colWeightedMeans    | 0.012962| 0.014062| 0.0172593| 0.015446| 0.0161875| 0.221955|
|2  |apply+weigthed.mean | 0.083833| 0.086006| 0.0898605| 0.087078| 0.0883490| 0.307005|


|   |expr                |      min|     lq|    mean|   median|       uq|      max|
|:--|:-------------------|--------:|------:|-------:|--------:|--------:|--------:|
|1  |colWeightedMeans    | 1.000000| 1.0000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+weigthed.mean | 6.467598| 6.1162| 5.20649| 5.637576| 5.457853| 1.383186|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowWeightedMeans    | 0.030379| 0.032190| 0.0377451| 0.033940| 0.0348665| 0.380557|
|2  |apply+weigthed.mean | 0.084217| 0.086025| 0.0889376| 0.087795| 0.0895040| 0.148026|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+weigthed.mean | 2.772211| 2.672414| 2.356268| 2.586771| 2.567049| 0.388972|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x10,benchmark.png)
![](figures/rowWeightedMeans,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |    min|     lq|     mean| median|      uq|     max|
|:--|:----------------|------:|------:|--------:|------:|-------:|-------:|
|1  |colWeightedMeans | 12.962| 14.062| 17.25933| 15.446| 16.1875| 221.955|
|2  |rowWeightedMeans | 30.379| 32.190| 37.74511| 33.940| 34.8665| 380.557|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans | 2.343697| 2.289148| 2.186939| 2.197333| 2.153915| 1.714568|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734963 92.7    2637877 140.9  2637877 140.9
Vcells 1836995 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734957 92.7    2637877 140.9  2637877 140.9
Vcells 1847038 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colWeightedMeans    | 0.042440| 0.0440155| 0.0469605| 0.0453085| 0.048171| 0.080829|
|2  |apply+weigthed.mean | 0.920572| 0.9353240| 1.0647600| 0.9568015| 0.990784| 4.339762|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+weigthed.mean | 21.69114| 21.24988| 22.67351| 21.11748| 20.56806| 53.69066|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowWeightedMeans    | 0.152237| 0.1568495| 0.1651599| 0.160784| 0.1710905| 0.271441|
|2  |apply+weigthed.mean | 0.923370| 0.9518030| 1.0964791| 0.984655| 1.0379830| 4.369397|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+weigthed.mean | 6.065346| 6.068257| 6.638895| 6.124086| 6.066865| 16.09704|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x100,benchmark.png)
![](figures/rowWeightedMeans,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|      mean|   median|       uq|     max|
|:--|:----------------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colWeightedMeans |  42.440|  44.0155|  46.96052|  45.3085|  48.1710|  80.829|
|2  |rowWeightedMeans | 152.237| 156.8495| 165.15988| 160.7840| 171.0905| 271.441|


|   |expr             |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowWeightedMeans | 3.587111| 3.563506| 3.516994| 3.54865| 3.551732| 3.358213|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734997 92.7    2637877 140.9  2637877 140.9
Vcells 1838123 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734991 92.7    2637877 140.9  2637877 140.9
Vcells 1848166 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans    | 0.096539| 0.0987605| 0.1225554| 0.1010115| 0.1065470| 2.087547|
|2  |apply+weigthed.mean | 0.313629| 0.3224375| 0.3713039| 0.3255530| 0.3371675| 2.293869|


|   |expr                |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |apply+weigthed.mean | 3.248728| 3.264843| 3.029683| 3.22293| 3.164496| 1.098835|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans    | 0.201933| 0.2050910| 0.2146524| 0.2080650| 0.2215525| 0.292941|
|2  |apply+weigthed.mean | 0.316865| 0.3235245| 0.3935097| 0.3269745| 0.3362020| 2.703498|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+weigthed.mean | 1.569159| 1.577468| 1.833241| 1.571502| 1.517482| 9.228814|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x10 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x10,benchmark.png)
![](figures/rowWeightedMeans,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans |  96.539|  98.7605| 122.5554| 101.0115| 106.5470| 2087.547|
|2  |rowWeightedMeans | 201.933| 205.0910| 214.6524| 208.0650| 221.5525|  292.941|


|   |expr             |      min|      lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMeans | 2.091725| 2.07665| 1.751473| 2.059815| 2.079388| 0.1403279|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735033 92.7    2637877 140.9  2637877 140.9
Vcells 1837800 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735027 92.7    2637877 140.9  2637877 140.9
Vcells 1847843 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colWeightedMeans    | 0.037379| 0.0391755| 0.0472165| 0.0445955| 0.055926| 0.082689|
|2  |apply+weigthed.mean | 6.642826| 6.8085535| 7.0440828| 6.8832970| 7.001221| 9.065576|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans    |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+weigthed.mean | 177.7155| 173.7962| 149.1868| 154.3496| 125.1872| 109.6346|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowWeightedMeans    | 0.147216| 0.1520575| 0.1662874| 0.1606135| 0.179746| 0.206833|
|2  |apply+weigthed.mean | 6.667173| 6.8042295| 7.0645766| 6.8960205| 7.077516| 8.964781|


|   |expr                |      min|       lq|     mean|  median|      uq|      max|
|:--|:-------------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |rowWeightedMeans    |  1.00000|  1.00000|  1.00000|  1.0000|  1.0000|  1.00000|
|2  |apply+weigthed.mean | 45.28837| 44.74774| 42.48415| 42.9355| 39.3751| 43.34309|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 10x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,10x1000,benchmark.png)
![](figures/rowWeightedMeans,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|      mean|   median|      uq|     max|
|:--|:----------------|-------:|--------:|---------:|--------:|-------:|-------:|
|1  |colWeightedMeans |  37.379|  39.1755|  47.21653|  44.5955|  55.926|  82.689|
|2  |rowWeightedMeans | 147.216| 152.0575| 166.28735| 160.6135| 179.746| 206.833|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans | 3.938468| 3.881444| 3.521804| 3.601563| 3.213997| 2.501336|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735070 92.7    2637877 140.9  2637877 140.9
Vcells 1838288 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735064 92.7    2637877 140.9  2637877 140.9
Vcells 1938331 14.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|         uq|        max|
|:--|:-------------------|--------:|--------:|---------:|---------:|----------:|----------:|
|1  |colWeightedMeans    | 0.240370| 0.250776|  0.468687| 0.2610245|  0.2699405|   3.597773|
|2  |apply+weigthed.mean | 9.151683| 9.395341| 11.914211| 9.7819215| 12.4767160| 128.328076|


|   |expr                |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colWeightedMeans    |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|2  |apply+weigthed.mean | 38.07332| 37.46507| 25.4204| 37.47511| 46.22024| 35.66875|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowWeightedMeans    | 1.182478| 1.200592|  1.461321|  1.217868|  1.274567|  4.580082|
|2  |apply+weigthed.mean | 9.315061| 9.596102| 11.036136| 10.059985| 12.810793| 13.544612|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000| 1.000000|
|2  |apply+weigthed.mean | 7.877577| 7.992812| 7.552166| 8.260328| 10.05109| 2.957286|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 100x1000 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,100x1000,benchmark.png)
![](figures/rowWeightedMeans,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|---------:|---------:|--------:|
|1  |colWeightedMeans |  240.370|  250.776|  468.687|  261.0245|  269.9405| 3597.773|
|2  |rowWeightedMeans | 1182.478| 1200.591| 1461.321| 1217.8675| 1274.5670| 4580.082|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans | 4.919408| 4.787506| 3.117903| 4.665721| 4.721659| 1.273033|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735107 92.7    2637877 140.9  2637877 140.9
Vcells 1839739 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMeans = colWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 2L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735101 92.7    2637877 140.9  2637877 140.9
Vcells 1939782 14.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMeans = rowWeightedMeans(X, w = w, na.rm = FALSE), `apply+weigthed.mean` = apply(X, 
+     MARGIN = 1L, FUN = weighted.mean, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|     mean|    median|        uq|        max|
|:--|:-------------------|--------:|--------:|--------:|---------:|---------:|----------:|
|1  |colWeightedMeans    | 0.295509| 0.305510| 0.532816| 0.3172765| 0.3320005|   2.289244|
|2  |apply+weigthed.mean | 3.013458| 3.111556| 4.921292| 3.1689095| 4.9001635| 118.392136|


|   |expr                |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colWeightedMeans    |  1.00000|  1.00000| 1.000000| 1.000000|  1.00000|  1.0000|
|2  |apply+weigthed.mean | 10.19752| 10.18479| 9.236383| 9.987848| 14.75951| 51.7167|
_Table: Benchmarking of rowWeightedMeans() and apply+weigthed.mean() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans    | 1.226100| 1.261173| 1.440808| 1.279087| 1.320617|   3.13927|
|2  |apply+weigthed.mean | 3.073879| 3.193370| 5.054373| 3.274402| 4.958646| 118.33432|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+weigthed.mean | 2.507038| 2.532064| 3.508013| 2.559953| 3.754793| 37.69485|
_Figure: Benchmarking of colWeightedMeans() and apply+weigthed.mean() on 1000x100 data  as well as rowWeightedMeans() and apply+weigthed.mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans,1000x100,benchmark.png)
![](figures/rowWeightedMeans,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|---------:|---------:|--------:|
|1  |colWeightedMeans |  295.509|  305.510|  532.816|  317.2765|  332.0005| 2289.244|
|2  |rowWeightedMeans | 1226.100| 1261.173| 1440.808| 1279.0865| 1320.6175| 3139.270|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans | 4.149112| 4.128091| 2.704138| 4.031457| 3.977758| 1.371313|
_Figure: Benchmarking of colWeightedMeans() and rowWeightedMeans() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_vs_rowWeightedMeans,1000x100,benchmark.png)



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
Total processing time was 11.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colWeightedMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:24:05 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



