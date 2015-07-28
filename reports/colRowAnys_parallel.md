





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks on multicore processing

This report benchmark the performance of colAnys() and rowAnys() on multicore processing.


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
Ncells 606195 32.4    1168576 62.5  1168576  62.5
Vcells 936668  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605754 32.4    1168576 62.5  1168576  62.5
Vcells 935742  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys              | 0.002721| 0.0028470| 0.0029952| 0.002931| 0.0030475| 0.004207|
|2  |colAnys(mc.cores=2L) | 0.002875| 0.0029985| 0.0034035| 0.003092| 0.0032190| 0.028471|


|   |expr                 |      min|       lq|     mean|  median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|-------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |colAnys(mc.cores=2L) | 1.056597| 1.053214| 1.136326| 1.05493| 1.056276| 6.76753|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowAnys              | 0.002738| 0.002888| 0.0030609| 0.002986| 0.003129| 0.005099|
|2  |rowAnys(mc.cores=2L) | 0.002906| 0.003036| 0.0033623| 0.003114| 0.003266| 0.023853|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.061359| 1.051246| 1.098468| 1.042867| 1.043784| 4.677976|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x10 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|   max|
|:--|:-------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colAnys | 2.721| 2.847| 2.99517|  2.931| 3.0475| 4.207|
|2  |rowAnys | 2.738| 2.888| 3.06090|  2.986| 3.1290| 5.099|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 1.006248| 1.014401| 1.021945| 1.018765| 1.026743| 1.212028|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605814 32.4    1168576 62.5  1168576  62.5
Vcells 936765  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605808 32.4    1168576 62.5  1168576  62.5
Vcells 941808  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys              | 0.003316| 0.0035430| 0.0039111| 0.0036665| 0.0038240| 0.025008|
|2  |colAnys(mc.cores=2L) | 0.003461| 0.0036285| 0.0038518| 0.0037995| 0.0040145| 0.006005|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnys              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(mc.cores=2L) | 1.043727| 1.024132| 0.9848355| 1.036274| 1.049817| 0.2401232|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys              | 0.012247| 0.0124445| 0.0126808| 0.0126220| 0.012783| 0.017001|
|2  |rowAnys(mc.cores=2L) | 0.012377| 0.0126180| 0.0130164| 0.0127695| 0.012947| 0.034367|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.010615| 1.013942| 1.026465| 1.011686| 1.01283| 2.021469|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x100 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|    mean|  median|     uq|    max|
|:--|:-------|------:|-------:|-------:|-------:|------:|------:|
|1  |colAnys |  3.316|  3.5430|  3.9111|  3.6665|  3.824| 25.008|
|2  |rowAnys | 12.247| 12.4445| 12.6808| 12.6220| 12.783| 17.001|


|   |expr    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnys | 3.693305| 3.512419| 3.242259| 3.44252| 3.342835| 0.6798225|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605849 32.4    1168576 62.5  1168576  62.5
Vcells 936999  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605843 32.4    1168576 62.5  1168576  62.5
Vcells 942042  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys              | 0.002672| 0.0027645| 0.0030934| 0.0028205| 0.002946| 0.024138|
|2  |colAnys(mc.cores=2L) | 0.002841| 0.0029380| 0.0030511| 0.0029985| 0.003125| 0.003809|


|   |expr                 |      min|      lq|      mean|   median|      uq|      max|
|:--|:--------------------|--------:|-------:|---------:|--------:|-------:|--------:|
|1  |colAnys              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.00000| 1.000000|
|2  |colAnys(mc.cores=2L) | 1.063249| 1.06276| 0.9863097| 1.063109| 1.06076| 0.157801|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.013041| 0.0131430| 0.0135198| 0.0132105| 0.0133660| 0.033529|
|2  |rowAnys(mc.cores=2L) | 0.013185| 0.0133225| 0.0134573| 0.0134005| 0.0135675| 0.013937|


|   |expr                 |      min|       lq|      mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|-------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnys(mc.cores=2L) | 1.011042| 1.013658| 0.9953801| 1.014382| 1.015076| 0.41567|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x10 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnys |  2.672|  2.7645|  3.09344|  2.8205|  2.946| 24.138|
|2  |rowAnys | 13.041| 13.1430| 13.51978| 13.2105| 13.366| 33.529|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 4.880614| 4.754205| 4.370468| 4.683744| 4.536999| 1.389055|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605884 32.4    1168576 62.5  1168576  62.5
Vcells 937574  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605878 32.4    1168576 62.5  1168576  62.5
Vcells 942617  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys              | 0.007294| 0.0075840| 0.0080673| 0.0077605| 0.008003| 0.034851|
|2  |colAnys(mc.cores=2L) | 0.007257| 0.0076705| 0.0079881| 0.0078480| 0.008054| 0.013024|


|   |expr                 |       min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnys              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(mc.cores=2L) | 0.9949273| 1.011406| 0.9901715| 1.011275| 1.006373| 0.3737052|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.019588| 0.020033| 0.0206869| 0.0204205| 0.0208785| 0.025966|
|2  |rowAnys(mc.cores=2L) | 0.019730| 0.020305| 0.0211371| 0.0205380| 0.0208765| 0.053947|


|   |expr                 |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 1.007249| 1.013578| 1.021762| 1.005754| 0.9999042| 2.077602|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 10x1000 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys |  7.294|  7.584|  8.06735|  7.7605|  8.0030| 34.851|
|2  |rowAnys | 19.588| 20.033| 20.68692| 20.4205| 20.8785| 25.966|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys | 2.685495| 2.641482| 2.564277| 2.631338| 2.608834| 0.7450575|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605921 32.4    1168576 62.5  1168576  62.5
Vcells 937959  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605915 32.4    1168576 62.5  1168576  62.5
Vcells 988002  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys              | 0.008401| 0.0089735| 0.0093037| 0.009189| 0.0094435| 0.013173|
|2  |colAnys(mc.cores=2L) | 0.008590| 0.0090255| 0.0097002| 0.009281| 0.0095045| 0.043120|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colAnys(mc.cores=2L) | 1.022497| 1.005795| 1.042619| 1.010012| 1.00646| 3.273362|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.094233| 0.0948105| 0.0957507| 0.0950615| 0.0956060| 0.128528|
|2  |rowAnys(mc.cores=2L) | 0.094138| 0.0949405| 0.0958682| 0.0951450| 0.0957155| 0.116597|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys(mc.cores=2L) | 0.9989919| 1.001371| 1.001227| 1.000878| 1.001145| 0.907172|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 100x1000 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnys |  8.401|  8.9735|  9.30366|  9.1890|  9.4435|  13.173|
|2  |rowAnys | 94.233| 94.8105| 95.75069| 95.0615| 95.6060| 128.528|


|   |expr    |      min|       lq|     mean|   median|     uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.000| 1.000000|
|2  |rowAnys | 11.21688| 10.56561| 10.29172| 10.34514| 10.124| 9.756927|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605959 32.4    1168576 62.5  1168576  62.5
Vcells 938418  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `colAnys(mc.cores=2L)` = colAnys(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605953 32.4    1168576 62.5  1168576  62.5
Vcells 988461  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `rowAnys(mc.cores=2L)` = rowAnys(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys              | 0.003866| 0.0040740| 0.0045371| 0.004212| 0.0043745| 0.026568|
|2  |colAnys(mc.cores=2L) | 0.004024| 0.0042125| 0.0043896| 0.004343| 0.0045235| 0.005675|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnys              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnys(mc.cores=2L) | 1.040869| 1.033996| 0.9674902| 1.031102| 1.034061| 0.2136028|
_Table: Benchmarking of rowAnys() and rowAnys(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys              | 0.096032| 0.0964055| 0.0966915| 0.0965825| 0.0967420| 0.100420|
|2  |rowAnys(mc.cores=2L) | 0.096184| 0.0965255| 0.0970838| 0.0967060| 0.0969995| 0.118107|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowAnys              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnys(mc.cores=2L) | 1.001583| 1.001245| 1.004057| 1.001279| 1.002662| 1.17613|
_Figure: Benchmarking of colAnys() and colAnys(mc.cores=2L)() on 1000x100 data  as well as rowAnys() and rowAnys(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnys |  3.866|  4.0740|  4.53710|  4.2120|  4.3745|  26.568|
|2  |rowAnys | 96.032| 96.4055| 96.69153| 96.5825| 96.7420| 100.420|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys | 24.84014| 23.6636| 21.31131| 22.93032| 22.11498| 3.779735|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
Total processing time was 3.69 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnys_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:38:37 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



