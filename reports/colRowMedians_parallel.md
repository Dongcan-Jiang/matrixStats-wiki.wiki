





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks on multicore processing

This report benchmark the performance of colMedians() and rowMedians() on multicore processing.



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
Ncells 621830 33.3    1168576 62.5  1168576  62.5
Vcells 953636  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620726 33.2    1168576 62.5  1168576  62.5
Vcells 950738  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMedians              | 0.006465| 0.0069845| 0.0072205| 0.007164| 0.007370| 0.010576|
|2  |colMedians(mc.cores=2L) | 0.006626| 0.0070215| 0.0077573| 0.007238| 0.007543| 0.047420|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.024903| 1.005297| 1.074344| 1.010329| 1.023473| 4.483737|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.006516| 0.0070475| 0.0073788| 0.0072745| 0.0075680| 0.011160|
|2  |rowMedians(mc.cores=2L) | 0.006703| 0.0071950| 0.0077722| 0.0073675| 0.0076115| 0.042537|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(mc.cores=2L) | 1.028699| 1.020929| 1.053309| 1.012784| 1.005748| 3.811559|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x10,benchmark.png)
![](figures/rowMedians,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|    uq|    max|
|:--|:----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colMedians | 6.465| 6.9845| 7.22047| 7.1640| 7.370| 10.576|
|2  |rowMedians | 6.516| 7.0475| 7.37884| 7.2745| 7.568| 11.160|


|   |expr       |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.007889| 1.00902| 1.021934| 1.015424| 1.026866| 1.055219|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620788 33.2    1168576 62.5  1168576  62.5
Vcells 951763  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620782 33.2    1168576 62.5  1168576  62.5
Vcells 956806  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.168601| 0.1694575| 0.1708533| 0.1698355| 0.1705115| 0.205196|
|1  |colMedians              | 0.168375| 0.1693065| 0.1707406| 0.1699620| 0.1705270| 0.211484|


|   |expr                    |       min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|---------:|---------:|---------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians              | 0.9986596| 0.9991089| 0.9993404| 1.000745| 1.000091| 1.030644|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.173457| 0.1748865| 0.1782577| 0.1758665| 0.1799755| 0.206670|
|2  |rowMedians(mc.cores=2L) | 0.173343| 0.1751130| 0.1794305| 0.1796045| 0.1804825| 0.234402|


|   |expr                    |       min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowMedians              | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(mc.cores=2L) | 0.9993428| 1.001295| 1.00658| 1.021255| 1.002817| 1.134185|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x100,benchmark.png)
![](figures/rowMedians,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 168.375| 169.3065| 170.7406| 169.9620| 170.5270| 211.484|
|2  |rowMedians | 173.457| 174.8865| 178.2577| 175.8665| 179.9755| 206.670|


|   |expr       |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMedians | 1.030183| 1.032958| 1.044027| 1.03474| 1.055408| 0.977237|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620823 33.2    1168576 62.5  1168576  62.5
Vcells 951997  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620817 33.2    1168576 62.5  1168576  62.5
Vcells 957040  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.157803| 0.1587345| 0.1595501| 0.159027| 0.1594465| 0.191508|
|1  |colMedians              | 0.157534| 0.1585920| 0.1596598| 0.159067| 0.1594475| 0.201309|


|   |expr                    |       min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians              | 0.9982953| 0.9991023| 1.000687| 1.000252| 1.000006| 1.051178|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMedians              | 0.159741| 0.1605815| 0.1616569| 0.161016| 0.1615755| 0.203974|
|2  |rowMedians(mc.cores=2L) | 0.159072| 0.1605925| 0.1618496| 0.161167| 0.1616960| 0.191806|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(mc.cores=2L) | 0.995812| 1.000069| 1.001192| 1.000938| 1.000746| 0.9403453|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x10,benchmark.png)
![](figures/rowMedians,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMedians | 157.534| 158.5920| 159.6598| 159.067| 159.4475| 201.309|
|2  |rowMedians | 159.741| 160.5815| 161.6569| 161.016| 161.5755| 203.974|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.01401| 1.012545| 1.012509| 1.012253| 1.013346| 1.013238|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620858 33.2    1168576 62.5  1168576  62.5
Vcells 952604  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620852 33.2    1168576 62.5  1168576  62.5
Vcells 957647  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colMedians              | 0.180676| 0.182213| 0.1835248| 0.182836| 0.1834215| 0.228843|
|2  |colMedians(mc.cores=2L) | 0.181614| 0.182684| 0.1839208| 0.183222| 0.1840150| 0.191655|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(mc.cores=2L) | 1.005192| 1.002585| 1.002158| 1.002111| 1.003236| 0.8374956|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.182119| 0.183013| 0.1848039| 0.183543| 0.184347| 0.233350|
|1  |rowMedians              | 0.181776| 0.182800| 0.1853730| 0.183834| 0.184758| 0.219674|


|   |expr                    |       min|        lq|    mean|   median|      uq|       max|
|:--|:-----------------------|---------:|---------:|-------:|--------:|-------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.00000| 1.0000000|
|1  |rowMedians              | 0.9981166| 0.9988361| 1.00308| 1.001586| 1.00223| 0.9413928|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x1000,benchmark.png)
![](figures/rowMedians,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|  median|       uq|     max|
|:--|:----------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colMedians | 180.676| 182.213| 183.5248| 182.836| 183.4215| 228.843|
|2  |rowMedians | 181.776| 182.800| 185.3731| 183.834| 184.7580| 219.674|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.006088| 1.003221| 1.010071| 1.005458| 1.007286| 0.9599332|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620895 33.2    1168576 62.5  1168576  62.5
Vcells 952993  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620889 33.2    1168576 62.5  1168576  62.5
Vcells 1003036  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.645526| 1.669770| 1.711197| 1.696791| 1.728368| 1.874738|
|2  |colMedians(mc.cores=2L) | 1.648153| 1.694103| 1.721019| 1.698108| 1.745963| 1.898563|


|   |expr                    |      min|       lq|    mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|-------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.001597| 1.014573| 1.00574| 1.000776| 1.01018| 1.012708|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.650872| 1.659390| 1.701060| 1.703194| 1.706819| 2.027803|
|1  |rowMedians              | 1.653331| 1.659511| 1.702605| 1.703461| 1.708061| 1.943135|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.001489| 1.000073| 1.000908| 1.000157| 1.000728| 0.9582464|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x1000,benchmark.png)
![](figures/rowMedians,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.645526| 1.669770| 1.711197| 1.696791| 1.728368| 1.874738|
|2  |rowMedians | 1.653331| 1.659511| 1.702605| 1.703461| 1.708061| 1.943135|


|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMedians | 1.004743| 0.993856| 0.9949793| 1.003931| 0.9882508| 1.036483|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620933 33.2    1168576 62.5  1168576  62.5
Vcells 953546  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620927 33.2    1168576 62.5  1168576  62.5
Vcells 1003589  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.533759| 1.535648| 1.540881| 1.536458| 1.538123| 1.675868|
|1  |colMedians              | 1.532478| 1.535502| 1.541862| 1.536827| 1.538395| 1.703552|


|   |expr                    |       min|        lq|     mean|  median|       uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|-------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colMedians              | 0.9991648| 0.9999049| 1.000636| 1.00024| 1.000177| 1.016519|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.55947| 1.565625| 1.652459| 1.656456| 1.707436| 1.810262|
|1  |rowMedians              | 1.56081| 1.564744| 1.661563| 1.704423| 1.708080| 2.050387|


|   |expr                    |      min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMedians              | 1.000859| 0.9994376| 1.005509| 1.028957| 1.000378| 1.132646|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x100,benchmark.png)
![](figures/rowMedians,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.532478| 1.535502| 1.541862| 1.536827| 1.538395| 1.703552|
|2  |rowMedians | 1.560810| 1.564744| 1.661563| 1.704423| 1.708080| 2.050387|


|   |expr       |      min|       lq|     mean|   median|     uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowMedians | 1.018488| 1.019045| 1.077634| 1.109053| 1.1103| 1.203595|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x100,benchmark.png)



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
Ncells  620977 33.2    1168576 62.5  1168576  62.5
Vcells 1069900  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620962 33.2    1168576 62.5  1168576  62.5
Vcells 1070028  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMedians              | 0.009020| 0.0094275| 0.0096882| 0.009659| 0.009863| 0.011029|
|2  |colMedians(mc.cores=2L) | 0.009107| 0.0095265| 0.0101588| 0.009767| 0.009992| 0.044899|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.009645| 1.010501| 1.048576| 1.011181| 1.013079| 4.070995|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMedians              | 0.009027| 0.0094440| 0.0097198| 0.009672| 0.0098875| 0.013504|
|2  |rowMedians(mc.cores=2L) | 0.009114| 0.0095175| 0.0101687| 0.009745| 0.0099735| 0.046082|


|   |expr                    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMedians(mc.cores=2L) | 1.009638| 1.007783| 1.046182| 1.007548| 1.008698| 3.41247|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x10,benchmark.png)
![](figures/rowMedians,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|    max|
|:--|:----------|-----:|------:|-------:|------:|------:|------:|
|1  |colMedians | 9.020| 9.4275| 9.68816|  9.659| 9.8630| 11.029|
|2  |rowMedians | 9.027| 9.4440| 9.71982|  9.672| 9.8875| 13.504|


|   |expr       |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.000776| 1.00175| 1.003268| 1.001346| 1.002484| 1.224408|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621004 33.2    1168576 62.5  1168576  62.5
Vcells 1069910  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620998 33.2    1168576 62.5  1168576  62.5
Vcells 1079953  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians              | 0.453528| 0.4542310| 0.4560197| 0.454659| 0.4556685| 0.491986|
|2  |colMedians(mc.cores=2L) | 0.453639| 0.4545275| 0.4566492| 0.454933| 0.4562450| 0.495461|


|   |expr                    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.000245| 1.000653| 1.00138| 1.000603| 1.001265| 1.007063|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.453861| 0.454665| 0.4569622| 0.4550385| 0.4561090| 0.500957|
|1  |rowMedians              | 0.453730| 0.454528| 0.4559346| 0.4551445| 0.4559995| 0.493880|


|   |expr                    |       min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |rowMedians              | 0.9997114| 0.9996987| 0.9977512| 1.000233| 0.9997599| 0.985873|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x100,benchmark.png)
![](figures/rowMedians,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 453.528| 454.231| 456.0197| 454.6590| 455.6685| 491.986|
|2  |rowMedians | 453.730| 454.528| 455.9346| 455.1445| 455.9995| 493.880|


|   |expr       |      min|       lq|      mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|-------:|
|1  |colMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000|
|2  |rowMedians | 1.000445| 1.000654| 0.9998134| 1.001068| 1.000726| 1.00385|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621039 33.2    1168576 62.5  1168576  62.5
Vcells 1070742  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621033 33.2    1168576 62.5  1168576  62.5
Vcells 1080785  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians              | 0.452308| 0.4673105| 0.4769226| 0.4803035| 0.4816210| 0.532836|
|2  |colMedians(mc.cores=2L) | 0.452312| 0.4662265| 0.4746931| 0.4803555| 0.4817355| 0.523395|


|   |expr                    |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colMedians              | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(mc.cores=2L) | 1.000009| 0.9976803| 0.9953253| 1.000108| 1.000238| 0.9822816|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.439779| 0.440266| 0.4423222| 0.4408485| 0.4417840| 0.481779|
|2  |rowMedians(mc.cores=2L) | 0.439714| 0.440472| 0.4415560| 0.4409470| 0.4418295| 0.466458|


|   |expr                    |       min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMedians              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(mc.cores=2L) | 0.9998522| 1.000468| 0.9982677| 1.000223| 1.000103| 0.9681991|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x10,benchmark.png)
![](figures/rowMedians,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMedians | 439.779| 440.2660| 442.3222| 440.8485| 441.784| 481.779|
|1  |colMedians | 452.308| 467.3105| 476.9226| 480.3035| 481.621| 532.836|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians | 1.028489| 1.061428| 1.078224| 1.089498| 1.090173| 1.105976|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621074 33.2    1168576 62.5  1168576  62.5
Vcells 1071734  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621068 33.2    1168576 62.5  1168576  62.5
Vcells 1081777  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.434362| 0.4362220| 0.4586794| 0.461076| 0.4752295| 0.539906|
|1  |colMedians              | 0.434252| 0.4361635| 0.4577618| 0.461324| 0.4751850| 0.499924|


|   |expr                    |       min|        lq|      mean|   median|        uq|       max|
|:--|:-----------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |colMedians(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMedians              | 0.9997468| 0.9998659| 0.9979994| 1.000538| 0.9999064| 0.9259464|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.474238| 0.4892225| 0.4883332| 0.4900025| 0.4910525| 0.540606|
|1  |rowMedians              | 0.474939| 0.4892410| 0.4888197| 0.4901095| 0.4913355| 0.494426|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.001478| 1.000038| 1.000996| 1.000218| 1.000576| 0.9145773|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x1000,benchmark.png)
![](figures/rowMedians,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 434.252| 436.1635| 457.7618| 461.3240| 475.1850| 499.924|
|2  |rowMedians | 474.939| 489.2410| 488.8197| 490.1095| 491.3355| 494.426|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.093694| 1.121692| 1.067847| 1.062398| 1.033988| 0.9890023|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621111 33.2    1168576 62.5  1168576  62.5
Vcells 1071759  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621105 33.2    1168576 62.5  1168576  62.5
Vcells 1171802  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 4.408202| 4.411479| 4.573723| 4.536386| 4.694863| 4.981482|
|2  |colMedians(mc.cores=2L) | 4.409366| 4.412725| 4.604084| 4.537652| 4.812789| 5.107297|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.000264| 1.000283| 1.006638| 1.000279| 1.025118| 1.025257|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 4.411357| 4.414033| 4.480336| 4.416342| 4.447172| 5.160162|
|1  |rowMedians              | 4.411108| 4.414733| 4.478455| 4.416968| 4.443914| 4.978090|


|   |expr                    |       min|       lq|    mean|   median|        uq|       max|
|:--|:-----------------------|---------:|--------:|-------:|--------:|---------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMedians              | 0.9999436| 1.000159| 0.99958| 1.000142| 0.9992674| 0.9647158|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x1000,benchmark.png)
![](figures/rowMedians,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 4.411108| 4.414733| 4.478455| 4.416968| 4.443914| 4.978090|
|1  |colMedians | 4.408202| 4.411479| 4.573723| 4.536386| 4.694863| 4.981482|


|   |expr       |       min|        lq|     mean|   median|      uq|      max|
|:--|:----------|---------:|---------:|--------:|--------:|-------:|--------:|
|2  |rowMedians | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMedians | 0.9993412| 0.9992629| 1.021273| 1.027036| 1.05647| 1.000681|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621140 33.2    1168576 62.5  1168576  62.5
Vcells 1072932  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621143 33.2    1168576 62.5  1168576  62.5
Vcells 1172990  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 4.335491| 4.338270| 4.384310| 4.340090| 4.362552| 5.062275|
|1  |colMedians              | 4.335723| 4.338208| 4.379304| 4.340157| 4.369185| 4.754667|


|   |expr                    |      min|        lq|      mean|   median|      uq|       max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|-------:|---------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|1  |colMedians              | 1.000053| 0.9999858| 0.9988583| 1.000015| 1.00152| 0.9392352|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 4.334716| 4.337040| 4.372071| 4.339150| 4.357361| 4.793423|
|1  |rowMedians              | 4.335106| 4.337622| 4.369119| 4.341605| 4.377612| 4.691700|


|   |expr                    |     min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.00009| 1.000134| 0.9993249| 1.000566| 1.004647| 0.9787786|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x100,benchmark.png)
![](figures/rowMedians,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 4.335723| 4.338208| 4.379304| 4.340157| 4.369185| 4.754667|
|2  |rowMedians | 4.335106| 4.337622| 4.369119| 4.341605| 4.377612| 4.691700|


|   |expr       |       min|        lq|      mean|   median|       uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |colMedians | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 0.9998577| 0.9998648| 0.9976742| 1.000334| 1.001929| 0.9867568|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x100,benchmark.png)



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
Total processing time was 13.21 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMedians_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:45:27 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



