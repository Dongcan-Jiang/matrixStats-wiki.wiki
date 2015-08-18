





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks on multicore processing

This report benchmark the performance of colMads() and rowMads() on multicore processing.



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
Ncells 619251 33.1    1168576 62.5  1168576  62.5
Vcells 951112  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618165 33.1    1168576 62.5  1168576  62.5
Vcells 948244  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads              | 0.007440| 0.0080785| 0.0095627| 0.0101095| 0.010553| 0.023768|
|2  |colMads(mc.cores=2L) | 0.017094| 0.0177800| 0.0277134| 0.0194515| 0.020576| 0.155413|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colMads(mc.cores=2L) | 2.297581| 2.200904| 2.898069| 1.924081| 1.949777| 6.53875|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.007486| 0.008069| 0.0094052| 0.0095045| 0.0105125| 0.016446|
|2  |rowMads(mc.cores=2L) | 0.017047| 0.017856| 0.0218699| 0.0192235| 0.0199340| 0.092883|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowMads              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 2.277184| 2.212914| 2.32531| 2.022568| 1.896219| 5.647756|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean|  median|      uq|    max|
|:--|:-------|-----:|------:|-------:|-------:|-------:|------:|
|2  |rowMads | 7.486| 8.0690| 9.40516|  9.5045| 10.5125| 16.446|
|1  |colMads | 7.440| 8.0785| 9.56271| 10.1095| 10.5530| 23.768|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9938552| 1.001177| 1.016751| 1.063654| 1.003853| 1.445215|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618216 33.1    1168576 62.5  1168576  62.5
Vcells 949252  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618219 33.1    1168576 62.5  1168576  62.5
Vcells 954310  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.299587| 0.3389065| 0.3861846| 0.3572905| 0.3789385| 1.261391|
|1  |colMads              | 0.520211| 0.5361205| 0.5514024| 0.5540960| 0.5585610| 0.622929|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads              | 1.736427| 1.581913| 1.427821| 1.550828| 1.474015| 0.4938429|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.355757| 0.4988555| 0.6072396| 0.5855145| 0.6679265| 1.298758|
|1  |rowMads              | 0.523999| 0.5991450| 0.7263407| 0.7547455| 0.7970255| 0.906779|


|   |expr                 |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |rowMads              | 1.472913| 1.201039| 1.196135| 1.28903| 1.193283| 0.6981893|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads | 520.211| 536.1205| 551.4024| 554.0960| 558.5610| 622.929|
|2  |rowMads | 523.999| 599.1450| 726.3407| 754.7455| 797.0255| 906.779|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads | 1.007282| 1.117557| 1.317261| 1.362121| 1.426926| 1.45567|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618260 33.1    1168576 62.5  1168576  62.5
Vcells 949506  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618254 33.1    1168576 62.5  1168576  62.5
Vcells 954549  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 0.223386| 0.3297525| 0.3606929| 0.3487475| 0.375337| 0.923620|
|1  |colMads              | 0.345354| 0.3990635| 0.5930232| 0.6676905| 0.721916| 0.823301|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 1.545997| 1.210191| 1.644122| 1.914538| 1.923381| 0.891385|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.334423| 0.3964055| 0.4484424| 0.4252175| 0.490865| 0.884937|
|1  |rowMads              | 0.473736| 0.4915190| 0.5008573| 0.5003430| 0.512505| 0.529412|


|   |expr                 |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMads              | 1.416577| 1.23994| 1.116882| 1.176675| 1.044085| 0.5982482|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMads | 473.736| 491.5190| 500.8573| 500.3430| 512.505| 529.412|
|1  |colMads | 345.354| 399.0635| 593.0231| 667.6905| 721.916| 823.301|


|   |expr    |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.729001| 0.8118984| 1.184016| 1.334466| 1.408603| 1.555123|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618295 33.1    1168576 62.5  1168576  62.5
Vcells 950084  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618289 33.1    1168576 62.5  1168576  62.5
Vcells 955127  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads              | 0.495974| 0.524119| 0.5425051| 0.5360400| 0.5659435| 0.590347|
|2  |colMads(mc.cores=2L) | 0.417054| 0.507904| 0.5780354| 0.5530915| 0.6211350| 1.081367|


|   |expr                 |       min|        lq|     mean|  median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|-------:|--------:|--------:|
|1  |colMads              | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colMads(mc.cores=2L) | 0.8408788| 0.9690624| 1.065493| 1.03181| 1.097521| 1.831748|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.319270| 0.4778665| 0.5585542| 0.5340375| 0.6029465| 1.263923|
|1  |rowMads              | 0.472231| 0.5231165| 0.5538802| 0.5409645| 0.5741415| 0.744684|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMads              | 1.479096| 1.094692| 0.9916321| 1.012971| 0.9522263| 0.5891846|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads | 495.974| 524.1190| 542.5051| 536.0400| 565.9435| 590.347|
|2  |rowMads | 472.231| 523.1165| 553.8802| 540.9645| 574.1415| 744.684|


|   |expr    |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9521285| 0.9980873| 1.020968| 1.009187| 1.014485| 1.261434|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618332 33.1    1168576 62.5  1168576  62.5
Vcells 950479  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618326 33.1    1168576 62.5  1168576  62.5
Vcells 1000522  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |colMads(mc.cores=2L) | 2.724985| 2.779139| 3.007908| 2.821230| 2.90011| 5.339443|
|1  |colMads              | 4.987916| 5.037906| 5.184597| 5.146308| 5.25802| 6.050086|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 1.830438| 1.812758| 1.723656| 1.824136| 1.813042| 1.133093|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads(mc.cores=2L) | 2.728139| 2.855361| 3.461799| 2.969101| 3.823339|  8.076558|
|1  |rowMads              | 4.985137| 5.087997| 5.836044| 5.237361| 6.388358| 11.051131|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMads              | 1.827303| 1.78191| 1.685841| 1.763956| 1.670885| 1.368297|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads | 4.987916| 5.037906| 5.184597| 5.146308| 5.258020|  6.050086|
|2  |rowMads | 4.985137| 5.087997| 5.836044| 5.237361| 6.388358| 11.051131|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9994429| 1.009943| 1.125651| 1.017693| 1.214974| 1.826607|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618370 33.1    1168576 62.5  1168576  62.5
Vcells 950963  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618364 33.1    1168576 62.5  1168576  62.5
Vcells 1001006  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 2.129784| 2.202949| 2.682266| 2.326808| 2.811285| 8.371483|
|1  |colMads              | 3.838524| 3.926353| 4.248351| 4.000693| 4.214833| 6.181200|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads              | 1.802307| 1.782317| 1.583866| 1.719391| 1.499255| 0.7383638|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 2.164240| 2.198716| 2.631251| 2.234771| 2.594968| 6.178606|
|1  |rowMads              | 3.860066| 3.928339| 4.068907| 3.985785| 4.188234| 4.660435|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMads              | 1.783567| 1.786651| 1.546377| 1.783532| 1.613983| 0.7542858|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 3.860066| 3.928339| 4.068907| 3.985785| 4.188234| 4.660435|
|1  |colMads | 3.838524| 3.926353| 4.248351| 4.000693| 4.214833| 6.181200|


|   |expr    |       min|        lq|     mean|  median|       uq|      max|
|:--|:-------|---------:|---------:|--------:|-------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colMads | 0.9944193| 0.9994944| 1.044101| 1.00374| 1.006351| 1.326314|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
Ncells  618414 33.1    1168576 62.5  1168576  62.5
Vcells 1067280  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618399 33.1    1168576 62.5  1168576  62.5
Vcells 1067408  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|     mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMads              | 0.011830| 0.0125230| 0.013905| 0.0137530| 0.0148995| 0.038267|
|2  |colMads(mc.cores=2L) | 0.019003| 0.0211515| 0.031315| 0.0221645| 0.0302915| 0.182807|


|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(mc.cores=2L) | 1.60634| 1.689012| 2.252067| 1.611612| 2.033055| 4.777145|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.011796| 0.013057| 0.0196877| 0.0153870| 0.0252725| 0.044892|
|2  |rowMads(mc.cores=2L) | 0.019062| 0.021452| 0.0330064| 0.0234585| 0.0398530| 0.118574|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 1.615971| 1.64295| 1.676498| 1.524566| 1.576931| 2.641317|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colMads | 11.830| 12.523| 13.90501| 13.753| 14.8995| 38.267|
|2  |rowMads | 11.796| 13.057| 19.68769| 15.387| 25.2725| 44.892|


|   |expr    |      min|       lq|    mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |rowMads | 0.997126| 1.042641| 1.41587| 1.11881| 1.696198| 1.173126|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618441 33.1    1168576 62.5  1168576  62.5
Vcells 1067290  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618435 33.1    1168576 62.5  1168576  62.5
Vcells 1077333  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.536933| 0.5872115| 0.7408563| 0.7139215| 0.8414535| 1.639099|
|1  |colMads              | 0.939941| 0.9723920| 1.1360460| 1.0075065| 1.0521135| 2.119731|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 1.750574| 1.655949| 1.533423| 1.411229| 1.250352| 1.293229|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.573747| 0.6687835| 0.7802669| 0.7072435| 0.7952675| 2.188151|
|1  |rowMads              | 0.997583| 1.0609725| 1.2635642| 1.0796465| 1.5663025| 2.092343|


|   |expr                 |      min|       lq|   mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|------:|--------:|--------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|1  |rowMads              | 1.738716| 1.586421| 1.6194| 1.526556| 1.969529| 0.9562151|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 939.941|  972.392| 1136.046| 1007.506| 1052.113| 2119.731|
|2  |rowMads | 997.583| 1060.973| 1263.564| 1079.647| 1566.303| 2092.343|


|   |expr    |      min|       lq|     mean|   median|      uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowMads | 1.061325| 1.091095| 1.112247| 1.071603| 1.48872| 0.9870795|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618476 33.1    1168576 62.5  1168576  62.5
Vcells 1068094  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618470 33.1    1168576 62.5  1168576  62.5
Vcells 1078137  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.527952| 0.6258585| 0.7875485| 0.756217| 0.8841795| 2.116784|
|1  |colMads              | 0.931920| 0.9818820| 1.2379897| 1.017634| 1.5868325| 2.021131|


|   |expr                 |     min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads              | 1.76516| 1.568856| 1.571954| 1.345691| 1.794695| 0.9548121|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.511253| 0.579911| 0.6341022| 0.6039815| 0.630107| 1.225418|
|1  |rowMads              | 0.883509| 1.130623| 1.2937112| 1.2482625| 1.356008| 2.027299|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMads              | 1.728125| 1.949648| 2.040225| 2.066723| 2.152027| 1.654373|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 931.920|  981.882| 1237.990| 1017.635| 1586.832| 2021.131|
|2  |rowMads | 883.509| 1130.622| 1293.711| 1248.263| 1356.007| 2027.299|


|   |expr    |       min|       lq|    mean|   median|        uq|      max|
|:--|:-------|---------:|--------:|-------:|--------:|---------:|--------:|
|1  |colMads | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads | 0.9480524| 1.151485| 1.04501| 1.226632| 0.8545373| 1.003052|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618511 33.1    1168576 62.5  1168576  62.5
Vcells 1069047  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618505 33.1    1168576 62.5  1168576  62.5
Vcells 1079090  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.485877| 0.5358785| 0.5829366| 0.553434| 0.5837270| 1.073991|
|1  |colMads              | 0.860580| 0.8905805| 0.9670714| 0.921248| 0.9408825| 1.931298|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 1.771189| 1.661908| 1.658965| 1.664603| 1.611854| 1.798244|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads(mc.cores=2L) | 0.489296| 0.6856460| 0.8252123| 0.7664530| 0.9511885| 1.629343|
|1  |rowMads              | 0.863062| 0.9122625| 0.9302680| 0.9265335| 0.9502850| 1.011412|


|   |expr                 |      min|       lq|     mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMads              | 1.763885| 1.330515| 1.127308| 1.208859| 0.9990501| 0.6207484|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 860.580| 890.5805| 967.0714| 921.2480| 940.8825| 1931.298|
|2  |rowMads | 863.062| 912.2625| 930.2680| 926.5335| 950.2850| 1011.412|


|   |expr    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMads | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads | 1.002884| 1.024346| 0.9619435| 1.005737| 1.009993| 0.5236955|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618548 33.1    1168576 62.5  1168576  62.5
Vcells 1069072  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618542 33.1    1168576 62.5  1168576  62.5
Vcells 1169115  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 4.940574| 5.062468|  6.777094|  6.015246|  8.44249| 12.50244|
|1  |colMads              | 9.275005| 9.603608| 13.213057| 12.252579| 16.20462| 20.65941|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colMads              | 1.877313| 1.897021| 1.949664| 2.036921| 1.919412| 1.65243|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 4.904816| 5.000820|  6.08980| 5.204183|  6.17027| 13.27209|
|1  |rowMads              | 9.328711| 9.473644| 11.01638| 9.883798| 12.04935| 20.01738|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |rowMads              | 1.901949| 1.894418| 1.80899| 1.899203| 1.952808| 1.508231|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|    median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|---------:|--------:|--------:|
|2  |rowMads | 9.328711| 9.473644| 11.01638|  9.883798| 12.04935| 20.01738|
|1  |colMads | 9.275005| 9.603608| 13.21306| 12.252579| 16.20462| 20.65941|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9942429| 1.013718| 1.199401| 1.239663| 1.344854| 1.032074|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618586 33.1    1168576 62.5  1168576  62.5
Vcells 1070216  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618580 33.1    1168576 62.5  1168576  62.5
Vcells 1170259  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 4.890202| 4.954410|  5.715871| 5.128266|  6.031403| 11.23459|
|1  |colMads              | 9.185702| 9.358104| 10.450722| 9.458407| 10.100827| 19.96892|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 1.878389| 1.888843| 1.828369| 1.844367| 1.674706| 1.777449|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMads(mc.cores=2L) | 4.900213| 4.994320|  6.509687|  5.714628|  7.708413| 11.02441|
|1  |rowMads              | 9.182881| 9.391239| 11.587894| 10.027415| 12.936744| 20.53154|


|   |expr                 |      min|       lq|   mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|
|1  |rowMads              | 1.873976| 1.880384| 1.7801| 1.754692| 1.678263| 1.862371|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|    median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|---------:|--------:|--------:|
|1  |colMads | 9.185702| 9.358104| 10.45072|  9.458407| 10.10083| 19.96892|
|2  |rowMads | 9.182881| 9.391239| 11.58789| 10.027415| 12.93674| 20.53154|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9996929| 1.003541| 1.108813| 1.060159| 1.280761| 1.028175|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 19.53 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMads_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:13:21 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



