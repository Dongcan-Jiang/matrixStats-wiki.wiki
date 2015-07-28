





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks on multicore processing

This report benchmark the performance of colVars() and rowVars() on multicore processing.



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733122 92.6    2637877 140.9  2637877 140.9
Vcells 1718718 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732705 92.6    2637877 140.9  2637877 140.9
Vcells 1717704 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.003284| 0.003464| 0.0035664| 0.0035300| 0.0036280| 0.004216|
|2  |colVars(mc.cores=2L) | 0.003459| 0.003601| 0.0040006| 0.0036645| 0.0038195| 0.029088|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 1.053289| 1.03955| 1.121735| 1.038102| 1.052784| 6.899431|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowVars              | 0.003323| 0.0034865| 0.0036538| 0.003586| 0.003772| 0.005288|
|2  |rowVars(mc.cores=2L) | 0.003491| 0.0036325| 0.0040758| 0.003755| 0.003934| 0.024416|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.050557| 1.041876| 1.115484| 1.047128| 1.042948| 4.617247|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|   max|
|:--|:-------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colVars | 3.284| 3.4640| 3.56642|  3.530| 3.628| 4.216|
|2  |rowVars | 3.323| 3.4865| 3.65384|  3.586| 3.772| 5.288|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.011876| 1.006495| 1.024512| 1.015864| 1.039691| 1.254269|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732767 92.6    2637877 140.9  2637877 140.9
Vcells 1718729 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732761 92.6    2637877 140.9  2637877 140.9
Vcells 1723772 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colVars              | 0.057733| 0.0580590| 0.0588836| 0.058247| 0.058492| 0.091850|
|2  |colVars(mc.cores=2L) | 0.057672| 0.0582535| 0.0588392| 0.058445| 0.058688| 0.067617|


|   |expr                 |       min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|---------:|-------:|---------:|--------:|--------:|---------:|
|1  |colVars              | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 0.9989434| 1.00335| 0.9992456| 1.003399| 1.003351| 0.7361677|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.057451| 0.0577845| 0.0581410| 0.057999| 0.0581490| 0.071884|
|2  |rowVars(mc.cores=2L) | 0.057691| 0.0580080| 0.0585681| 0.058140| 0.0583185| 0.083317|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.004177| 1.003868| 1.007345| 1.002431| 1.002915| 1.159048|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|2  |rowVars | 57.451| 57.7845| 58.14102| 57.999| 58.149| 71.884|
|1  |colVars | 57.733| 58.0590| 58.88361| 58.247| 58.492| 91.850|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.004908| 1.00475| 1.012772| 1.004276| 1.005899| 1.277753|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732802 92.6    2637877 140.9  2637877 140.9
Vcells 1718968 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732796 92.6    2637877 140.9  2637877 140.9
Vcells 1724011 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars              | 0.057317| 0.0576050| 0.0581278| 0.057744| 0.0578850| 0.080026|
|2  |colVars(mc.cores=2L) | 0.057459| 0.0577265| 0.0580851| 0.057850| 0.0580825| 0.069689|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 1.002477| 1.002109| 0.9992649| 1.001836| 1.003412| 0.8708295|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.058366| 0.0587625| 0.0592136| 0.0588745| 0.0590555| 0.084147|
|2  |rowVars(mc.cores=2L) | 0.058431| 0.0589305| 0.0591296| 0.0590615| 0.0592870| 0.061295|


|   |expr                 |      min|       lq|      mean|   median|      uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |rowVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowVars(mc.cores=2L) | 1.001114| 1.002859| 0.9985824| 1.003176| 1.00392| 0.7284276|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 57.317| 57.6050| 58.12783| 57.7440| 57.8850| 80.026|
|2  |rowVars | 58.366| 58.7625| 59.21356| 58.8745| 59.0555| 84.147|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.018302| 1.020094| 1.018678| 1.019578| 1.020221| 1.051496|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732837 92.6    2637877 140.9  2637877 140.9
Vcells 1719542 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732831 92.6    2637877 140.9  2637877 140.9
Vcells 1724585 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.061607| 0.0620340| 0.0631385| 0.0623135| 0.0639315| 0.082562|
|2  |colVars(mc.cores=2L) | 0.061824| 0.0621585| 0.0629785| 0.0623755| 0.0641065| 0.066737|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 1.003522| 1.002007| 0.9974657| 1.000995| 1.002737| 0.8083259|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.059860| 0.0602950| 0.0605229| 0.0604525| 0.0605860| 0.063615|
|2  |rowVars(mc.cores=2L) | 0.060003| 0.0604005| 0.0608279| 0.0605635| 0.0606985| 0.084736|


|   |expr                 |      min|      lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|-------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.002389| 1.00175| 1.00504| 1.001836| 1.001857| 1.332013|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars | 59.860| 60.295| 60.52291| 60.4525| 60.5860| 63.615|
|1  |colVars | 61.607| 62.034| 63.13853| 62.3135| 63.9315| 82.562|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.029185| 1.028841| 1.043217| 1.030784| 1.055219| 1.297839|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732874 92.6    2637877 140.9  2637877 140.9
Vcells 1719926 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732868 92.6    2637877 140.9  2637877 140.9
Vcells 1769969 13.6    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars              | 0.545288| 0.5462105| 0.5564259| 0.561184| 0.5620610| 0.566271|
|2  |colVars(mc.cores=2L) | 0.545386| 0.5462530| 0.5576826| 0.561280| 0.5619875| 0.587880|


|   |expr                 |     min|       lq|     mean|   median|        uq|     max|
|:--|:--------------------|-------:|--------:|--------:|--------:|---------:|-------:|
|1  |colVars              | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|
|2  |colVars(mc.cores=2L) | 1.00018| 1.000078| 1.002258| 1.000171| 0.9998692| 1.03816|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.553479| 0.5543905| 0.5585480| 0.555504| 0.5572020| 0.627024|
|2  |rowVars(mc.cores=2L) | 0.553712| 0.5551475| 0.5568395| 0.555633| 0.5570155| 0.579976|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowVars(mc.cores=2L) | 1.000421| 1.001365| 0.9969413| 1.000232| 0.9996653| 0.9249662|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowVars | 553.479| 554.3905| 558.5480| 555.504| 557.202| 627.024|
|1  |colVars | 545.288| 546.2105| 556.4259| 561.184| 562.061| 566.271|


|   |expr    |       min|        lq|      mean|   median|      uq|      max|
|:--|:-------|---------:|---------:|---------:|--------:|-------:|--------:|
|2  |rowVars | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000|
|1  |colVars | 0.9852009| 0.9852451| 0.9962008| 1.010225| 1.00872| 0.903109|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732912 92.6    2637877 140.9  2637877 140.9
Vcells 1720418 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732906 92.6    2637877 140.9  2637877 140.9
Vcells 1770461 13.6    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colVars(mc.cores=2L) | 0.536211| 0.5368385| 0.5545239| 0.5374545| 0.568795| 0.697701|
|1  |colVars              | 0.536158| 0.5366270| 0.5554472| 0.5387320| 0.568292| 0.648794|


|   |expr                 |       min|       lq|     mean|   median|        uq|       max|
|:--|:--------------------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |colVars(mc.cores=2L) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars              | 0.9999012| 0.999606| 1.001665| 1.002377| 0.9991157| 0.9299026|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|     max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|-------:|
|1  |rowVars              | 0.563823| 0.564749| 0.5816169| 0.565741| 0.6124145| 0.65217|
|2  |rowVars(mc.cores=2L) | 0.563844| 0.564814| 0.5836784| 0.565952| 0.6156935| 0.79254|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.000037| 1.000115| 1.003544| 1.000373| 1.005354| 1.215235|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colVars | 536.158| 536.627| 555.4471| 538.732| 568.2920| 648.794|
|2  |rowVars | 563.823| 564.749| 581.6169| 565.741| 612.4145| 652.170|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.051599| 1.052405| 1.047115| 1.050134| 1.077641| 1.005203|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732956 92.6    2637877 140.9  2637877 140.9
Vcells 1836739 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732941 92.6    2637877 140.9  2637877 140.9
Vcells 1836867 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.003271| 0.0033460| 0.0034404| 0.0033975| 0.0034955| 0.004244|
|2  |colVars(mc.cores=2L) | 0.003353| 0.0035115| 0.0038348| 0.0035885| 0.0036895| 0.024608|


|   |expr                 |      min|       lq|     mean|   median|     uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |colVars(mc.cores=2L) | 1.025069| 1.049462| 1.114652| 1.056218| 1.0555| 5.798304|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowVars              | 0.003219| 0.0033935| 0.0036838| 0.0034760| 0.003575| 0.011922|
|2  |rowVars(mc.cores=2L) | 0.003363| 0.0035225| 0.0038700| 0.0036155| 0.003768| 0.024960|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.044734| 1.038014| 1.050543| 1.040132| 1.053986| 2.093609|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colVars | 3.271| 3.3460| 3.44040| 3.3975| 3.4955|  4.244|
|2  |rowVars | 3.219| 3.3935| 3.68377| 3.4760| 3.5750| 11.922|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 0.9841027| 1.014196| 1.070739| 1.023105| 1.022744| 2.809142|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732983 92.6    2637877 140.9  2637877 140.9
Vcells 1836749 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732977 92.6    2637877 140.9  2637877 140.9
Vcells 1846792 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.053142| 0.0534040| 0.0538549| 0.0535050| 0.0536725| 0.075076|
|2  |colVars(mc.cores=2L) | 0.053170| 0.0535235| 0.0540308| 0.0536595| 0.0538170| 0.082561|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 1.000527| 1.002238| 1.003266| 1.002888| 1.002692| 1.099699|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.051563| 0.051858| 0.0520449| 0.0519485| 0.0520985| 0.055407|
|2  |rowVars(mc.cores=2L) | 0.051856| 0.052064| 0.0525591| 0.0521865| 0.0523325| 0.080785|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.005682| 1.003972| 1.00988| 1.004582| 1.004492| 1.458029|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars | 51.563| 51.858| 52.04493| 51.9485| 52.0985| 55.407|
|1  |colVars | 53.142| 53.404| 53.85489| 53.5050| 53.6725| 75.076|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.030623| 1.029812| 1.034777| 1.029962| 1.030212| 1.354991|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733018 92.6    2637877 140.9  2637877 140.9
Vcells 1837543 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733012 92.6    2637877 140.9  2637877 140.9
Vcells 1847586 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.051558| 0.0517675| 0.0522100| 0.0519615| 0.0521210| 0.073656|
|2  |colVars(mc.cores=2L) | 0.051723| 0.0519200| 0.0521758| 0.0520570| 0.0522715| 0.054993|


|   |expr                 |    min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|------:|--------:|---------:|--------:|--------:|---------:|
|1  |colVars              | 1.0000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 1.0032| 1.002946| 0.9993444| 1.001838| 1.002887| 0.7466194|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.051663| 0.0519480| 0.0524303| 0.052086| 0.0522535| 0.076881|
|2  |rowVars(mc.cores=2L) | 0.051845| 0.0521025| 0.0523546| 0.052271| 0.0524975| 0.055126|


|   |expr                 |      min|       lq|      mean|   median|      uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |rowVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowVars(mc.cores=2L) | 1.003523| 1.002974| 0.9985548| 1.003552| 1.00467| 0.7170302|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 51.558| 51.7675| 52.20999| 51.9615| 52.1210| 73.656|
|2  |rowVars | 51.663| 51.9480| 52.43033| 52.0860| 52.2535| 76.881|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.002036| 1.003487| 1.00422| 1.002396| 1.002542| 1.043785|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733053 92.6    2637877 140.9  2637877 140.9
Vcells 1838502 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733047 92.6    2637877 140.9  2637877 140.9
Vcells 1848545 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.049474| 0.0497065| 0.0507265| 0.0499190| 0.0502270| 0.072363|
|2  |colVars(mc.cores=2L) | 0.049589| 0.0499295| 0.0510229| 0.0500735| 0.0529865| 0.054370|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 1.002325| 1.004486| 1.005843| 1.003095| 1.054941| 0.7513508|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.049708| 0.0499355| 0.0507737| 0.0500905| 0.0507005| 0.055111|
|2  |rowVars(mc.cores=2L) | 0.049602| 0.0500735| 0.0517424| 0.0502945| 0.0531785| 0.076680|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 0.9978675| 1.002764| 1.019079| 1.004073| 1.048875| 1.391374|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 49.474| 49.7065| 50.72647| 49.9190| 50.2270| 72.363|
|2  |rowVars | 49.708| 49.9355| 50.77366| 50.0905| 50.7005| 55.111|


|   |expr    |     min|       lq|    mean|   median|       uq|       max|
|:--|:-------|-------:|--------:|-------:|--------:|--------:|---------:|
|1  |colVars | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.00473| 1.004607| 1.00093| 1.003436| 1.009427| 0.7615909|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733090 92.6    2637877 140.9  2637877 140.9
Vcells 1838527 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733084 92.6    2637877 140.9  2637877 140.9
Vcells 1938570 14.8    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.483271| 0.484803| 0.4856763| 0.4850050| 0.4854565| 0.508326|
|2  |colVars(mc.cores=2L) | 0.483549| 0.484981| 0.4866363| 0.4852265| 0.4858080| 0.514846|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 1.000575| 1.000367| 1.001977| 1.000457| 1.000724| 1.012826|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.486415| 0.4877715| 0.4903519| 0.4882435| 0.4890290| 0.629763|
|2  |rowVars(mc.cores=2L) | 0.486416| 0.4874795| 0.4901017| 0.4884010| 0.4902325| 0.516919|


|   |expr                 |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowVars              | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(mc.cores=2L) | 1.000002| 0.9994014| 0.9994897| 1.000323| 1.002461| 0.8208151|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 483.271| 484.8030| 485.6763| 485.0050| 485.4565| 508.326|
|2  |rowVars | 486.415| 487.7715| 490.3519| 488.2435| 489.0290| 629.763|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.006506| 1.006123| 1.009627| 1.006677| 1.007359| 1.238896|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733128 92.6    2637877 140.9  2637877 140.9
Vcells 1839672 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733122 92.6    2637877 140.9  2637877 140.9
Vcells 1939715 14.8    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.479558| 0.4801330| 0.4829627| 0.4803835| 0.4808355| 0.564774|
|2  |colVars(mc.cores=2L) | 0.479946| 0.4802695| 0.4823216| 0.4805080| 0.4810225| 0.513154|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colVars              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(mc.cores=2L) | 1.000809| 1.000284| 0.9986727| 1.000259| 1.000389| 0.9086006|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.480295| 0.4951345| 0.5176493| 0.5245495| 0.5406750| 0.550717|
|2  |rowVars(mc.cores=2L) | 0.480528| 0.4957260| 0.5208938| 0.5249870| 0.5409215| 0.694420|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 1.000485| 1.001195| 1.006268| 1.000834| 1.000456| 1.260938|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 479.558| 480.1330| 482.9627| 480.3835| 480.8355| 564.774|
|2  |rowVars | 480.295| 495.1345| 517.6493| 524.5495| 540.6750| 550.717|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.001537| 1.031244| 1.071821| 1.091939| 1.124449| 0.9751104|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
Total processing time was 12.3 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowVars_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:54:28 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



