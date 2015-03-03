





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks

This report benchmark the performance of colMads() and rowMads() against alternative methods.

## Alternative methods

* apply() + mad()
* colMads2() and rowMads2()

where `rowMads2()` and `colMads2()` are:

```r
> rowMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- rowMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- rowMedians(x, na.rm = FALSE)
+     const * mad
+ }
> colMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- colMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- colMedians(x, na.rm = FALSE)
+     const * mad
+ }
```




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
Ncells   655287 35.0    1168576  62.5  1168576  62.5
Vcells 12136280 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653409 34.9    1168576  62.5  1168576  62.5
Vcells 12130512 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colMads   | 0.0085| 0.0114| 0.0188| 0.0158| 0.0189| 0.1651|
|colMads2  | 0.0262| 0.0321| 0.0592| 0.0483| 0.0797| 0.1571|
|apply+mad | 0.9351| 0.9685| 1.1991| 1.0188| 1.4457| 4.0540|


|expr      |     min|    lq|   mean| median|     uq|    max|
|:---------|-------:|-----:|------:|------:|------:|------:|
|colMads   |   1.000|  1.00|  1.000|  1.000|  1.000|  1.000|
|colMads2  |   3.091|  2.83|  3.148|  3.061|  4.224|  0.951|
|apply+mad | 110.396| 85.28| 63.801| 64.545| 76.638| 24.548|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   | 0.0081| 0.0112| 0.0195| 0.0154| 0.0219| 0.1609|
|rowMads2  | 0.0250| 0.0287| 0.0528| 0.0454| 0.0718| 0.1105|
|apply+mad | 0.9755| 1.0251| 1.3447| 1.3248| 1.5591| 5.7027|


|expr      |     min|     lq|   mean| median|     uq|     max|
|:---------|-------:|------:|------:|------:|------:|-------:|
|rowMads   |   1.000|  1.000|  1.000|   1.00|  1.000|  1.0000|
|rowMads2  |   3.095|  2.569|  2.712|   2.95|  3.272|  0.6866|
|apply+mad | 120.652| 91.821| 69.017|  86.03| 71.049| 35.4401|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowMads | 8.085| 11.16| 19.48|  15.40| 21.94| 160.9|
|1  |colMads | 8.470| 11.36| 18.79|  15.78| 18.86| 165.1|


|   |expr    |   min|    lq|   mean| median|     uq|   max|
|:--|:-------|-----:|-----:|------:|------:|------:|-----:|
|2  |rowMads | 1.000| 1.000| 1.0000|  1.000| 1.0000| 1.000|
|1  |colMads | 1.048| 1.017| 0.9646|  1.025| 0.8597| 1.026|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653593 35.0    1168576  62.5  1168576  62.5
Vcells 12131905 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653587 35.0    1168576  62.5  1168576  62.5
Vcells 12136948 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|colMads   |  0.4773|  0.5051|  0.5735|  0.5857|  0.6111|  0.7738|
|colMads2  |  0.6409|  0.7052|  0.8280|  0.8400|  0.9077|  1.0821|
|apply+mad | 10.4257| 11.6593| 15.1786| 15.0496| 16.2400| 66.4734|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|colMads2  |  1.343|  1.396|  1.444|  1.434|  1.485|  1.399|
|apply+mad | 21.841| 23.085| 26.468| 25.695| 26.575| 85.910|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|rowMads   |  0.4785|  0.4881|  0.5308|  0.5151|  0.5849|  0.6906|
|rowMads2  |  0.6348|  0.6544|  0.7520|  0.7100|  0.8492|  1.0975|
|apply+mad | 10.0596| 10.8203| 13.0938| 11.8421| 15.0022| 21.6406|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowMads2  |  1.327|  1.341|  1.417|  1.379|  1.452|  1.589|
|apply+mad | 21.023| 22.167| 24.670| 22.991| 25.648| 31.335|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowMads | 478.5| 488.1| 530.8|  515.1| 584.9| 690.6|
|1  |colMads | 477.3| 505.1| 573.5|  585.7| 611.1| 773.8|


|   |expr    |    min|    lq|  mean| median|    uq|  max|
|:--|:-------|------:|-----:|-----:|------:|-----:|----:|
|2  |rowMads | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.00|
|1  |colMads | 0.9976| 1.035| 1.081|  1.137| 1.045| 1.12|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653633 35.0    1168576  62.5  1168576  62.5
Vcells 12132138 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653627 35.0    1168576  62.5  1168576  62.5
Vcells 12137181 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colMads   | 0.3049| 0.3110| 0.3605| 0.3674| 0.3888| 0.4712|
|colMads2  | 0.6009| 0.6463| 0.7802| 0.8034| 0.8490| 1.1398|
|apply+mad | 1.8909| 2.5278| 2.7675| 2.8348| 2.9790| 8.8474|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colMads   | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|colMads2  | 1.971| 2.078| 2.164|  2.187| 2.184|  2.419|
|apply+mad | 6.202| 8.127| 7.676|  7.715| 7.662| 18.777|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   | 0.3083| 0.3801| 0.4205| 0.4117| 0.4313|  1.629|
|rowMads2  | 0.6159| 0.8429| 0.8669| 0.8952| 0.9352|  1.146|
|apply+mad | 1.8655| 2.8061| 3.1702| 3.0638| 3.2663| 12.118|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|rowMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowMads2  | 1.998| 2.217| 2.062|  2.174| 2.168| 0.7032|
|apply+mad | 6.050| 7.382| 7.540|  7.442| 7.572| 7.4386|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|  mean| median|    uq|    max|
|:-------|-----:|-----:|-----:|------:|-----:|------:|
|colMads | 304.9| 311.0| 360.5|  367.4| 388.8|  471.2|
|rowMads | 308.3| 380.1| 420.5|  411.7| 431.3| 1629.1|


|expr    |   min|    lq|  mean| median|    uq|   max|
|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|colMads | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMads | 1.011| 1.222| 1.166|  1.121| 1.109| 3.458|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653663 35.0    1168576  62.5  1168576  62.5
Vcells 12132732 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653657 35.0    1168576  62.5  1168576  62.5
Vcells 12137775 92.7   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|     max|
|:---------|--------:|--------:|--------:|--------:|--------:|-------:|
|colMads   |   0.5151|   0.5414|   0.6464|   0.6467|   0.6844|   1.579|
|colMads2  |   0.7037|   0.7959|   0.9893|   0.9720|   1.0180|   3.328|
|apply+mad | 100.8410| 126.5401| 158.5040| 147.1575| 178.0040| 531.354|


|expr      |     min|     lq|   mean|  median|      uq|     max|
|:---------|-------:|------:|------:|-------:|-------:|-------:|
|colMads   |   1.000|   1.00|   1.00|   1.000|   1.000|   1.000|
|colMads2  |   1.366|   1.47|   1.53|   1.503|   1.487|   2.108|
|apply+mad | 195.781| 233.71| 245.20| 227.543| 260.069| 336.578|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   |  0.5155|   0.5264|   0.6096|   0.5697|   0.6891|   0.7784|
|rowMads2  |  0.6979|   0.7197|   0.8544|   0.7707|   0.9888|   1.3812|
|apply+mad | 97.1185| 120.7789| 135.7048| 136.0571| 149.8435| 205.2659|


|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|rowMads   |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|rowMads2  |   1.354|   1.367|   1.402|   1.353|   1.435|   1.774|
|apply+mad | 188.413| 229.432| 222.625| 238.809| 217.458| 263.710|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowMads | 515.5| 526.4| 609.6|  569.7| 689.1|  778.4|
|1  |colMads | 515.1| 541.4| 646.4|  646.7| 684.4| 1578.7|


|   |expr    |    min|    lq| mean| median|     uq|   max|
|:--|:-------|------:|-----:|----:|------:|------:|-----:|
|2  |rowMads | 1.0000| 1.000| 1.00|  1.000| 1.0000| 1.000|
|1  |colMads | 0.9993| 1.028| 1.06|  1.135| 0.9933| 2.028|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653698 35.0    1168576  62.5  1168576  62.5
Vcells 12133124 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653701   35    1168576  62.5  1168576  62.5
Vcells 12183182   93   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|    mean|  median|      uq|    max|
|:---------|-------:|-------:|-------:|-------:|-------:|------:|
|colMads   |   4.736|   4.795|   5.644|   5.550|   6.170|  12.86|
|colMads2  |   6.271|   6.416|   7.747|   7.865|   8.582|  12.34|
|apply+mad | 114.209| 136.155| 152.808| 145.976| 162.247| 279.43|


|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|colMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|colMads2  |  1.324|  1.338|  1.373|  1.417|  1.391|  0.9597|
|apply+mad | 24.115| 28.398| 27.076| 26.303| 26.297| 21.7286|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|rowMads   |   4.842|   4.864|   5.341|   4.919|   5.844|   7.449|
|rowMads2  |   6.495|   6.655|   7.963|   7.452|   8.720|  36.242|
|apply+mad | 114.283| 130.673| 140.876| 136.146| 148.951| 223.632|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowMads2  |  1.341|  1.368|  1.491|  1.515|  1.492|  4.865|
|apply+mad | 23.601| 26.867| 26.377| 27.678| 25.487| 30.022|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowMads | 4.842| 4.864| 5.341|  4.919| 5.844|  7.449|
|1  |colMads | 4.736| 4.795| 5.644|  5.550| 6.170| 12.860|


|   |expr    |    min|     lq|  mean| median|    uq|   max|
|:--|:-------|------:|------:|-----:|------:|-----:|-----:|
|2  |rowMads | 1.0000| 1.0000| 1.000|  1.000| 1.000| 1.000|
|1  |colMads | 0.9781| 0.9858| 1.057|  1.128| 1.056| 1.726|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653738 35.0    1168576  62.5  1168576  62.5
Vcells 12133601 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653732   35    1168576  62.5  1168576  62.5
Vcells 12183644   93   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colMads   |  3.463|  3.494|  3.879|  3.547|  4.173|  5.403|
|colMads2  |  5.841|  5.942|  7.312|  7.193|  7.832| 36.339|
|apply+mad | 18.577| 19.698| 23.611| 23.236| 27.128| 38.496|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|colMads2  | 1.687| 1.701| 1.885|  2.028| 1.877| 6.725|
|apply+mad | 5.365| 5.638| 6.088|  6.551| 6.501| 7.125|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   |  3.620|  3.658|  4.032|  3.739|  4.344|  7.885|
|rowMads2  |  6.172|  6.250|  7.505|  6.857|  8.561| 11.165|
|apply+mad | 18.115| 20.274| 24.241| 24.076| 26.946| 51.384|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|rowMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMads2  | 1.705| 1.708| 1.861|  1.834| 1.971| 1.416|
|apply+mad | 5.003| 5.543| 6.012|  6.438| 6.203| 6.517|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|  mean| median|    uq|   max|
|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|colMads | 3.463| 3.494| 3.879|  3.547| 4.173| 5.403|
|rowMads | 3.620| 3.658| 4.032|  3.739| 4.344| 7.885|


|expr    |   min|    lq| mean| median|    uq|   max|
|:-------|-----:|-----:|----:|------:|-----:|-----:|
|colMads | 1.000| 1.000| 1.00|  1.000| 1.000| 1.000|
|rowMads | 1.046| 1.047| 1.04|  1.054| 1.041| 1.459|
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
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653784 35.0    1168576  62.5  1168576  62.5
Vcells 12249216 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653769 35.0    1168576  62.5  1168576  62.5
Vcells 12249344 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colMads   | 0.0119| 0.0166| 0.0219| 0.0196| 0.0225| 0.0474|
|colMads2  | 0.0277| 0.0339| 0.0612| 0.0489| 0.0847| 0.1632|
|apply+mad | 0.9451| 0.9870| 1.3796| 1.4470| 1.5568| 5.1472|


|expr      |    min|     lq|   mean| median|    uq|     max|
|:---------|------:|------:|------:|------:|-----:|-------:|
|colMads   |  1.000|  1.000|  1.000|   1.00|  1.00|   1.000|
|colMads2  |  2.322|  2.046|  2.793|   2.49|  3.76|   3.447|
|apply+mad | 79.184| 59.624| 62.937|  73.70| 69.12| 108.706|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   | 0.0127| 0.0200| 0.0280| 0.0219| 0.0304| 0.1728|
|rowMads2  | 0.0281| 0.0458| 0.0694| 0.0589| 0.0914| 0.3823|
|apply+mad | 0.9424| 0.9940| 1.3444| 1.4661| 1.5452| 3.5166|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowMads2  |  2.212|  2.288|  2.481|  2.684|  3.006|  2.212|
|apply+mad | 74.179| 49.653| 48.069| 66.812| 50.808| 20.345|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|  mean| median|    uq|    max|
|:-------|-----:|-----:|-----:|------:|-----:|------:|
|colMads | 11.94| 16.55| 21.92|  19.63| 22.52|  47.35|
|rowMads | 12.70| 20.02| 27.97|  21.94| 30.41| 172.85|


|expr    |   min|    lq|  mean| median|   uq|  max|
|:-------|-----:|-----:|-----:|------:|----:|----:|
|colMads | 1.000| 1.000| 1.000|  1.000| 1.00| 1.00|
|rowMads | 1.064| 1.209| 1.276|  1.118| 1.35| 3.65|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653809 35.0    1168576  62.5  1168576  62.5
Vcells 12249921 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653803 35.0    1168576  62.5  1168576  62.5
Vcells 12259964 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|     lq|   mean| median|     uq|    max|
|:---------|-------:|------:|------:|------:|------:|------:|
|colMads   |  0.8592|  0.891|  1.158|  1.174|  1.314|  1.694|
|colMads2  |  0.9004|  1.210|  1.286|  1.282|  1.406|  2.803|
|apply+mad | 10.6274| 15.118| 16.545| 16.711| 17.495| 26.344|


|expr      |    min|     lq|   mean| median|    uq|    max|
|:---------|------:|------:|------:|------:|-----:|------:|
|colMads   |  1.000|  1.000|  1.000|  1.000|  1.00|  1.000|
|colMads2  |  1.048|  1.358|  1.111|  1.092|  1.07|  1.655|
|apply+mad | 12.369| 16.968| 14.293| 14.230| 13.32| 15.553|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|     lq|   mean|  median|     uq|     max|
|:---------|-------:|------:|------:|-------:|------:|-------:|
|rowMads   |  0.8604|  0.881|  1.074|  0.9123|  1.247|   1.469|
|rowMads2  |  0.8946|  0.916|  1.115|  0.9762|  1.317|   1.832|
|apply+mad | 10.6586| 11.288| 15.656| 15.0623| 16.847| 123.379|


|expr      |   min|    lq|   mean| median|     uq|    max|
|:---------|-----:|-----:|------:|------:|------:|------:|
|rowMads   |  1.00|  1.00|  1.000|   1.00|  1.000|  1.000|
|rowMads2  |  1.04|  1.04|  1.038|   1.07|  1.056|  1.247|
|apply+mad | 12.39| 12.81| 14.578|  16.51| 13.512| 83.989|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|  lq| mean| median|   uq|  max|
|:--|:-------|-----:|---:|----:|------:|----:|----:|
|2  |rowMads | 860.4| 881| 1074|  912.3| 1247| 1469|
|1  |colMads | 859.2| 891| 1158| 1174.3| 1314| 1694|


|   |expr    |    min|    lq|  mean| median|    uq|   max|
|:--|:-------|------:|-----:|-----:|------:|-----:|-----:|
|2  |rowMads | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colMads | 0.9987| 1.011| 1.078|  1.287| 1.054| 1.153|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653849 35.0    1168576  62.5  1168576  62.5
Vcells 12250718 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653843 35.0    1168576  62.5  1168576  62.5
Vcells 12260761 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|    uq|   max|
|:---------|------:|------:|------:|------:|-----:|-----:|
|colMads   | 0.8065| 0.8161| 0.9784| 0.8352| 1.102| 1.342|
|colMads2  | 0.8511| 0.8810| 1.0509| 0.9066| 1.207| 1.430|
|apply+mad | 2.1292| 2.2939| 2.8524| 2.4246| 3.383| 6.652|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|colMads2  | 1.055| 1.079| 1.074|  1.085| 1.096| 1.066|
|apply+mad | 2.640| 2.811| 2.916|  2.903| 3.070| 4.958|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|  mean| median|    uq|   max|
|:---------|------:|------:|-----:|------:|-----:|-----:|
|rowMads   | 0.8142| 0.8471| 1.063|  1.104| 1.139| 1.877|
|rowMads2  | 0.8731| 1.0105| 1.201|  1.246| 1.301| 1.479|
|apply+mad | 2.2081| 2.8916| 3.279|  3.370| 3.548| 9.296|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|rowMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowMads2  | 1.072| 1.193| 1.130|  1.128| 1.142| 0.7879|
|apply+mad | 2.712| 3.413| 3.084|  3.052| 3.115| 4.9534|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|   mean| median|   uq|  max|
|:-------|-----:|-----:|------:|------:|----:|----:|
|colMads | 806.5| 816.1|  978.4|  835.2| 1102| 1342|
|rowMads | 814.2| 847.1| 1063.1| 1104.0| 1139| 1877|


|expr    |  min|    lq|  mean| median|    uq|   max|
|:-------|----:|-----:|-----:|------:|-----:|-----:|
|colMads | 1.00| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMads | 1.01| 1.038| 1.087|  1.322| 1.034| 1.399|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653879 35.0    1168576  62.5  1168576  62.5
Vcells 12250736 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653873 35.0    1168576  62.5  1168576  62.5
Vcells 12260779 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|    mean|   median|       uq|     max|
|:---------|-------:|--------:|-------:|--------:|--------:|-------:|
|colMads   |  0.7930|   0.8613|   0.965|   0.8783|   0.9632|   5.144|
|colMads2  |  0.8442|   0.9197|   1.028|   0.9770|   1.0867|   1.774|
|apply+mad | 92.5791| 101.3851| 116.780| 111.9527| 128.4539| 213.052|


|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|colMads   |   1.000|   1.000|   1.000|   1.000|   1.000|  1.0000|
|colMads2  |   1.065|   1.068|   1.065|   1.112|   1.128|  0.3447|
|apply+mad | 116.745| 117.707| 121.022| 127.469| 133.368| 41.4133|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|   median|      uq|     max|
|:---------|-------:|-------:|--------:|--------:|-------:|-------:|
|rowMads   |  0.7880|  0.8479|   0.9142|   0.8677|   0.906|   1.392|
|rowMads2  |  0.8404|  0.9166|   1.0276|   0.9593|   1.098|   1.517|
|apply+mad | 91.3368| 98.1859| 112.3327| 105.1236| 121.849| 186.205|


|expr      |     min|      lq|    mean|  median|      uq|     max|
|:---------|-------:|-------:|-------:|-------:|-------:|-------:|
|rowMads   |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|rowMads2  |   1.066|   1.081|   1.124|   1.106|   1.212|   1.089|
|apply+mad | 115.909| 115.804| 122.879| 121.154| 134.493| 133.732|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    | min|    lq|  mean| median|    uq|  max|
|:--|:-------|---:|-----:|-----:|------:|-----:|----:|
|2  |rowMads | 788| 847.9| 914.2|  867.7| 906.0| 1392|
|1  |colMads | 793| 861.3| 965.0|  878.3| 963.2| 5145|


|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowMads | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colMads | 1.006| 1.016| 1.056|  1.012| 1.063| 3.695|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653923 35.0    1168576  62.5  1168576  62.5
Vcells 12251694 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653917 35.0    1168576  62.5  1168576  62.5
Vcells 12351737 94.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|   mean| median|     uq|    max|
|:--|:---------|-------:|-------:|------:|------:|------:|------:|
|2  |colMads2  |   8.634|   9.098|  10.65|  10.02|  11.87|  19.66|
|1  |colMads   |   8.673|   9.120|  10.69|  10.54|  11.65|  18.76|
|3  |apply+mad | 115.421| 137.270| 153.04| 148.19| 165.42| 260.66|


|   |expr      |    min|     lq|   mean| median|     uq|     max|
|:--|:---------|------:|------:|------:|------:|------:|-------:|
|2  |colMads2  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |colMads   |  1.004|  1.002|  1.003|  1.052|  0.982|  0.9544|
|3  |apply+mad | 13.367| 15.088| 14.365| 14.783| 13.938| 13.2614|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|   mean| median|     uq|    max|
|:---------|-------:|-------:|------:|------:|------:|------:|
|rowMads   |   9.021|   9.129|  10.74|  10.41|  11.89|  18.96|
|rowMads2  |   9.338|   9.476|  11.09|  10.79|  12.53|  19.44|
|apply+mad | 115.912| 132.864| 150.79| 147.24| 162.74| 268.57|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowMads   |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowMads2  |  1.035|  1.038|  1.032|  1.037|  1.054|  1.025|
|apply+mad | 12.848| 14.554| 14.034| 14.141| 13.693| 14.167|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|  mean| median|    uq|   max|
|:--|:-------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowMads | 9.021| 9.129| 10.74|  10.41| 11.89| 18.96|
|1  |colMads | 8.673| 9.120| 10.69|  10.54| 11.65| 18.76|


|   |expr    |    min|    lq|   mean| median|     uq|    max|
|:--|:-------|------:|-----:|------:|------:|------:|------:|
|2  |rowMads | 1.0000| 1.000| 1.0000|  1.000| 1.0000| 1.0000|
|1  |colMads | 0.9613| 0.999| 0.9947|  1.013| 0.9806| 0.9895|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653954 35.0    1168576  62.5  1168576  62.5
Vcells 12251713 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   653948 35.0    1168576  62.5  1168576  62.5
Vcells 12351756 94.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|  mean| median|    uq|   max|
|:---------|------:|------:|-----:|------:|-----:|-----:|
|colMads   |  8.527|  9.422| 10.83|  10.73| 11.68| 17.82|
|colMads2  |  8.674|  9.431| 10.69|  10.73| 11.63| 14.00|
|apply+mad | 21.155| 26.150| 29.85|  29.81| 32.89| 45.91|


|expr      |   min|    lq|   mean| median|     uq|    max|
|:---------|-----:|-----:|------:|------:|------:|------:|
|colMads   | 1.000| 1.000| 1.0000|  1.000| 1.0000| 1.0000|
|colMads2  | 1.017| 1.001| 0.9873|  1.000| 0.9959| 0.7858|
|apply+mad | 2.481| 2.776| 2.7569|  2.777| 2.8164| 2.5763|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|    uq|   max|
|:---------|------:|------:|------:|------:|-----:|-----:|
|rowMads   |  8.735|  8.840|  9.891|  9.106| 10.51| 13.40|
|rowMads2  |  9.021|  9.105| 10.274|  9.368| 11.73| 13.42|
|apply+mad | 21.964| 23.986| 26.833| 26.334| 28.77| 40.30|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|rowMads   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMads2  | 1.033| 1.030| 1.039|  1.029| 1.116| 1.002|
|apply+mad | 2.515| 2.713| 2.713|  2.892| 2.737| 3.006|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|   mean| median|    uq|   max|
|:--|:-------|-----:|-----:|------:|------:|-----:|-----:|
|2  |rowMads | 8.735| 8.840|  9.891|  9.106| 10.51| 13.40|
|1  |colMads | 8.527| 9.422| 10.826| 10.735| 11.68| 17.82|


|   |expr    |    min|    lq|  mean| median|    uq|  max|
|:--|:-------|------:|-----:|-----:|------:|-----:|----:|
|2  |rowMads | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.00|
|1  |colMads | 0.9762| 1.066| 1.095|  1.179| 1.111| 1.33|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.0-9000
[4] ggplot2_1.0.0           knitr_1.9.3             R.devices_2.13.0       
[7] R.utils_2.0.0           R.oo_1.19.0             R.methodsS3_1.7.0      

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
Total processing time was 2.97 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMads')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:06:39 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



