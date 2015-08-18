





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMedians() and rowWeightedMedians() benchmarks

This report benchmark the performance of colWeightedMedians() and rowWeightedMedians() against alternative methods.

## Alternative methods

* apply() + weightedMedian()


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
Ncells 1736873 92.8    2637877 140.9  2637877 140.9
Vcells 1840408 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735980 92.8    2637877 140.9  2637877 140.9
Vcells 1837271 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.099662| 0.1010045| 0.1053028| 0.1024855| 0.1042470| 0.326744|
|1  |colWeightedMedians   | 0.109585| 0.1115195| 0.1154121| 0.1125665| 0.1149455| 0.245152|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colWeightedMedians   | 1.099566| 1.104104| 1.096002| 1.098365| 1.102626| 0.7502877|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.098622| 0.100843| 0.1029861| 0.1017945| 0.1029515| 0.181175|
|1  |rowWeightedMedians   | 0.109589| 0.111769| 0.1155171| 0.1126495| 0.1144375| 0.277782|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.111202| 1.108347| 1.121677| 1.106636| 1.111567| 1.533225|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x10,benchmark.png)
![](figures/rowWeightedMedians,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colWeightedMedians | 109.585| 111.5195| 115.4121| 112.5665| 114.9455| 245.152|
|2  |rowWeightedMedians | 109.589| 111.7690| 115.5171| 112.6495| 114.4375| 277.782|


|   |expr               |      min|       lq|    mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|-------:|--------:|---------:|--------:|
|1  |colWeightedMedians | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowWeightedMedians | 1.000036| 1.002237| 1.00091| 1.000737| 0.9955805| 1.133101|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736329 92.8    2637877 140.9  2637877 140.9
Vcells 1838855 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736323 92.8    2637877 140.9  2637877 140.9
Vcells 1848898 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.341554| 1.356210| 1.380884| 1.369012| 1.399362| 1.497253|
|1  |colWeightedMedians   | 1.402738| 1.414049| 1.499783| 1.428527| 1.452404| 4.624174|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.045607| 1.042647| 1.086104| 1.043473| 1.037904| 3.088439|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.345688| 1.360317| 1.400700| 1.380800| 1.418683| 1.681740|
|1  |rowWeightedMedians   | 1.401385| 1.420077| 1.524813| 1.451546| 1.472854| 5.204892|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.041389| 1.043931| 1.088607| 1.051235| 1.038184| 3.094944|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x100,benchmark.png)
![](figures/rowWeightedMedians,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 1.402738| 1.414049| 1.499783| 1.428527| 1.452404| 4.624174|
|2  |rowWeightedMedians | 1.401385| 1.420077| 1.524813| 1.451546| 1.472854| 5.204892|


|   |expr               |       min|       lq|     mean|   median|      uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |colWeightedMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowWeightedMedians | 0.9990355| 1.004263| 1.016689| 1.016114| 1.01408| 1.125583|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736363 92.8    2637877 140.9  2637877 140.9
Vcells 1839989 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736357 92.8    2637877 140.9  2637877 140.9
Vcells 1850032 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.735657| 0.7496235| 0.7885777| 0.7655765| 0.7776560| 2.660386|
|1  |colWeightedMedians   | 0.778710| 0.7862825| 0.8250538| 0.7983770| 0.8097955| 2.685721|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.058523| 1.048903| 1.046256| 1.042844| 1.041329| 1.009523|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |apply+weigthedMedian | 0.738029| 0.7445620| 0.7747335| 0.7496165| 0.764476| 2.612881|
|1  |rowWeightedMedians   | 0.779336| 0.7866085| 0.8223407| 0.7976000| 0.810851| 2.682491|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.055969| 1.056472| 1.06145| 1.064011| 1.060663| 1.026641|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x10,benchmark.png)
![](figures/rowWeightedMedians,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowWeightedMedians | 779.336| 786.6085| 822.3407| 797.600| 810.8510| 2682.491|
|1  |colWeightedMedians | 778.710| 786.2825| 825.0538| 798.377| 809.7955| 2685.721|


|   |expr               |       min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|---------:|--------:|
|2  |rowWeightedMedians | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colWeightedMedians | 0.9991968| 0.9995856| 1.003299| 1.000974| 0.9986983| 1.001204|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736399 92.8    2637877 140.9  2637877 140.9
Vcells 1839695 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736393 92.8    2637877 140.9  2637877 140.9
Vcells 1849738 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 8.099116| 8.246899| 8.569366| 8.369535| 8.641334| 10.86176|
|1  |colWeightedMedians   | 8.605059| 8.822280| 9.218782| 8.957504| 9.295163| 11.51133|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.062469| 1.069769| 1.075783| 1.070251| 1.075663| 1.059803|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 8.097863| 8.310374| 8.672284| 8.434602| 8.800076| 12.25222|
|1  |rowWeightedMedians   | 8.568047| 8.812739| 9.173966| 8.964071| 9.304966| 11.36107|


|   |expr                 |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowWeightedMedians   | 1.058063| 1.06045| 1.057849| 1.062774| 1.057373| 0.9272665|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x1000,benchmark.png)
![](figures/rowWeightedMedians,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 8.605059| 8.822280| 9.218782| 8.957504| 9.295163| 11.51133|
|2  |rowWeightedMedians | 8.568047| 8.812739| 9.173966| 8.964071| 9.304966| 11.36107|


|   |expr               |       min|        lq|      mean|   median|       uq|       max|
|:--|:------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians | 0.9956988| 0.9989185| 0.9951386| 1.000733| 1.001055| 0.9869469|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736442 92.8    2637877 140.9  2637877 140.9
Vcells 1840199 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736430 92.8    2637877 140.9  2637877 140.9
Vcells 1940232 14.9    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 13.37135| 13.49993| 15.39302| 13.62123| 14.05310| 131.80804|
|1  |colWeightedMedians   | 13.86453| 14.00170| 14.65935| 14.08117| 14.43471|  18.75921|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colWeightedMedians   | 1.036883| 1.037168| 0.9523375| 1.033767| 1.027155| 0.1423222|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |apply+weigthedMedian | 13.51486| 13.66946| 14.24677| 13.7608| 13.99215| 17.76816|
|1  |rowWeightedMedians   | 14.00517| 14.27115| 15.06426| 14.4336| 15.17156| 18.09834|


|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.03628| 1.044017| 1.057381| 1.048892| 1.084291| 1.018582|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x1000,benchmark.png)
![](figures/rowWeightedMedians,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 13.86453| 14.00170| 14.65935| 14.08117| 14.43471| 18.75921|
|2  |rowWeightedMedians | 14.00517| 14.27115| 15.06426| 14.43360| 15.17156| 18.09834|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians | 1.010144| 1.019244| 1.027621| 1.025028| 1.051047| 0.9647705|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736473 92.8    2637877 140.9  2637877 140.9
Vcells 1841653 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1736467 92.8    2637877 140.9  2637877 140.9
Vcells 1941696 14.9    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 7.174585| 7.281917| 7.696911| 7.358452| 7.490966|  10.19955|
|1  |colWeightedMedians   | 7.277696| 7.370940| 8.850926| 7.447163| 7.581215| 122.94365|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colWeightedMedians   | 1.014372| 1.012225| 1.149932| 1.012056| 1.012048| 12.05383|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 7.218355| 7.360036| 7.798463| 7.445085| 7.620367| 10.01217|
|1  |rowWeightedMedians   | 7.347927| 7.480721| 7.853224| 7.547011| 7.676403| 10.42564|


|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.01795| 1.016397| 1.007022| 1.013691| 1.007354| 1.041297|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x100,benchmark.png)
![](figures/rowWeightedMedians,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 7.277696| 7.370940| 8.850926| 7.447163| 7.581215| 122.94365|
|2  |rowWeightedMedians | 7.347927| 7.480721| 7.853224| 7.547011| 7.676403|  10.42564|


|   |expr               |     min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians | 1.00965| 1.014894| 0.8872771| 1.013408| 1.012556| 0.0848002|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x100,benchmark.png)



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
Total processing time was 19.23 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colWeightedMedians')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:24:34 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



