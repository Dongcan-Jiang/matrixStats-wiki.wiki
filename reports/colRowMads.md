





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
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618730 33.1    1168576 62.5  1168576  62.5
Vcells 953334  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617972 33.1    1168576 62.5  1168576  62.5
Vcells 951226  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.007098| 0.008099| 0.0105812| 0.0093745| 0.0109420| 0.110745|
|2  |colMads2  | 0.020406| 0.022423| 0.0261207| 0.0258670| 0.0288640| 0.073620|
|3  |apply+mad | 0.468100| 0.480384| 0.4925407| 0.4858775| 0.4951205| 0.716632|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colMads2  |  2.874894|  2.768613|  2.468599|  2.759294|  2.637909| 0.6647704|
|3  |apply+mad | 65.948154| 59.313989| 46.548751| 51.829698| 45.249543| 6.4710100|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.006698| 0.0082040| 0.0109475| 0.0090170| 0.0113750| 0.130930|
|2  |rowMads2  | 0.020609| 0.0223620| 0.0256638| 0.0243975| 0.0282945| 0.062446|
|3  |apply+mad | 0.471618| 0.4817405| 0.4937334| 0.4863455| 0.5001425| 0.587771|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowMads2  |  3.076889|  2.725744|  2.344249|  2.705722|  2.487429| 0.4769419|
|3  |apply+mad | 70.411765| 58.720197| 45.099944| 53.936509| 43.968571| 4.4892003|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|     mean| median|     uq|     max|
|:--|:-------|-----:|-----:|--------:|------:|------:|-------:|
|2  |rowMads | 6.698| 8.204| 10.94754| 9.0170| 11.375| 130.930|
|1  |colMads | 7.098| 8.099| 10.58118| 9.3745| 10.942| 110.745|


|   |expr    |      min|        lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowMads | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMads | 1.059719| 0.9872014| 0.9665349| 1.039647| 0.9619341| 0.8458337|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618270 33.1    1168576 62.5  1168576  62.5
Vcells 952829  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618264 33.1    1168576 62.5  1168576  62.5
Vcells 957872  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   | 0.506389| 0.5102235| 0.5227767| 0.5162130| 0.5249125|  0.598580|
|2  |colMads2  | 0.646297| 0.6510545| 0.6735013| 0.6597245| 0.6825410|  0.788091|
|3  |apply+mad | 5.496460| 5.5881430| 5.8828976| 5.6749795| 5.7443335| 10.412205|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.276286|  1.276018|  1.288316|  1.278008|  1.300295|  1.316601|
|3  |apply+mad | 10.854225| 10.952343| 11.253175| 10.993484| 10.943411| 17.394843|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.506953| 0.5110145| 0.5313319| 0.517997| 0.5550820| 0.651656|
|2  |rowMads2  | 0.643535| 0.6484415| 0.6781369| 0.657702| 0.7028345| 0.883695|
|3  |apply+mad | 5.510532| 5.5931645| 5.9237578| 5.706198| 5.9929390| 8.225264|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.269418|  1.26893|  1.276296|  1.269702|  1.266181|  1.356076|
|3  |apply+mad | 10.869907| 10.94522| 11.148885| 11.015889| 10.796493| 12.622095|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMads | 506.389| 510.2235| 522.7767| 516.213| 524.9125| 598.580|
|2  |rowMads | 506.953| 511.0145| 531.3319| 517.997| 555.0820| 651.656|


|   |expr    |      min|      lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMads | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads | 1.001114| 1.00155| 1.016365| 1.003456| 1.057475| 1.08867|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618306 33.1    1168576 62.5  1168576  62.5
Vcells 953312  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618300 33.1    1168576 62.5  1168576  62.5
Vcells 958355  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colMads   | 0.339912| 0.342456| 0.3444739| 0.3439905| 0.346401| 0.354069|
|2  |colMads2  | 0.615850| 0.618820| 0.6388257| 0.6221380| 0.625555| 2.113799|
|3  |apply+mad | 1.297831| 1.313063| 1.3698719| 1.3228295| 1.331809| 2.829196|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.811792| 1.807006| 1.854497| 1.808591| 1.805870| 5.970020|
|3  |apply+mad | 3.818138| 3.834252| 3.976707| 3.845541| 3.844703| 7.990522|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.341679| 0.346135| 0.3513113| 0.3488285| 0.3541300| 0.446564|
|2  |rowMads2  | 0.632392| 0.636455| 0.6606739| 0.6406695| 0.6518655| 2.128152|
|3  |apply+mad | 1.299201| 1.315031| 1.3801595| 1.3297110| 1.3469730| 2.840734|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.850837| 1.838748| 1.880594| 1.836632| 1.840752| 4.765615|
|3  |apply+mad | 3.802402| 3.799187| 3.928594| 3.811933| 3.803612| 6.361314|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMads | 339.912| 342.456| 344.4739| 343.9905| 346.401| 354.069|
|2  |rowMads | 341.679| 346.135| 351.3113| 348.8285| 354.130| 446.564|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.005198| 1.010743| 1.019849| 1.014064| 1.022312| 1.261234|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618344 33.1    1168576 62.5  1168576  62.5
Vcells 953635  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618338 33.1    1168576 62.5  1168576  62.5
Vcells 958678  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|    median|         uq|       max|
|:--|:---------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |colMads   |  0.467482|  0.476899|  0.4987563|  0.492092|  0.5101940|  0.628409|
|2  |colMads2  |  0.661401|  0.670848|  0.7062775|  0.701727|  0.7215215|  0.852728|
|3  |apply+mad | 45.153473| 47.608720| 49.2451467| 48.780052| 49.4476775| 96.309252|


|   |expr      |       min|        lq|      mean|    median|       uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   1.000000|
|2  |colMads2  |  1.414816|  1.406688|  1.416077|  1.426008|  1.41421|   1.356963|
|3  |apply+mad | 96.588688| 99.829776| 98.735891| 99.127911| 96.91936| 153.258868|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowMads   |  0.467686|  0.4770705|  0.4940322|  0.4892115|  0.5071455|  0.554146|
|2  |rowMads2  |  0.661444|  0.6733775|  0.7071166|  0.7132585|  0.7218610|  0.806141|
|3  |apply+mad | 44.886185| 47.7217480| 49.4474348| 49.2066380| 49.7097140| 95.609053|


|   |expr      |       min|         lq|       mean|     median|       uq|        max|
|:--|:---------|---------:|----------:|----------:|----------:|--------:|----------:|
|1  |rowMads   |  1.000000|   1.000000|   1.000000|   1.000000|  1.00000|   1.000000|
|2  |rowMads2  |  1.414291|   1.411484|   1.431317|   1.457976|  1.42338|   1.454745|
|3  |apply+mad | 95.975045| 100.030809| 100.089504| 100.583568| 98.01864| 172.534049|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 467.686| 477.0705| 494.0322| 489.2115| 507.1455| 554.146|
|1  |colMads | 467.482| 476.8990| 498.7563| 492.0920| 510.1940| 628.409|


|   |expr    |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9995638| 0.9996405| 1.009562| 1.005888| 1.006011| 1.134013|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618377 33.1    1168576 62.5  1168576  62.5
Vcells 954571  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618371 33.1    1168576 62.5  1168576  62.5
Vcells 1004614  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  4.983531|  4.994377|  5.093388|  5.014902|  5.130086|  5.741088|
|2  |colMads2  |  6.271599|  6.296569|  6.526370|  6.337089|  6.466243| 12.624375|
|3  |apply+mad | 55.509071| 59.102974| 59.762557| 59.711021| 60.502088| 64.842058|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.258465|  1.260731|  1.281342|  1.263651|  1.260455|  2.198952|
|3  |apply+mad | 11.138502| 11.833902| 11.733361| 11.906716| 11.793581| 11.294385|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  4.990930|  5.025212|  5.117123|  5.060342|  5.095188|   5.828131|
|2  |rowMads2  |  6.272541|  6.339123|  6.478395|  6.391190|  6.456413|   8.229144|
|3  |apply+mad | 54.848702| 58.793370| 60.203791| 59.734629| 60.355609| 103.826491|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowMads2  |  1.256788|  1.261464|  1.266023|  1.262996|  1.267159|  1.41197|
|3  |apply+mad | 10.989676| 11.699680| 11.765164| 11.804465| 11.845610| 17.81471|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 4.983531| 4.994377| 5.093388| 5.014902| 5.130086| 5.741088|
|2  |rowMads | 4.990930| 5.025212| 5.117123| 5.060342| 5.095188| 5.828131|


|   |expr    |      min|       lq|    mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|---------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads | 1.001485| 1.006174| 1.00466| 1.009061| 0.9931973| 1.015161|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618414 33.1    1168576 62.5  1168576  62.5
Vcells 955152  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618408 33.1    1168576 62.5  1168576  62.5
Vcells 1005195  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  3.816922|  3.825909|  3.933433|  3.846802|  3.951757|  4.467823|
|2  |colMads2  |  5.943705|  5.973988|  6.206973|  6.002658|  6.172446|  7.829707|
|3  |apply+mad | 12.802649| 12.941285| 14.334125| 13.991442| 14.533247| 58.157071|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMads2  | 1.557198| 1.561456| 1.578004| 1.560428| 1.561950|  1.752466|
|3  |apply+mad | 3.354182| 3.382539| 3.644176| 3.637163| 3.677667| 13.016870|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  3.845310|  3.852658|  3.943331|  3.891340|  3.921897|  4.55819|
|2  |rowMads2  |  5.933033|  5.990043|  6.238221|  6.047945|  6.208060|  8.07423|
|3  |apply+mad | 12.854297| 12.980818| 13.897911| 13.833996| 14.637740| 15.99712|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.542927| 1.554782| 1.581967| 1.554206| 1.582923| 1.771368|
|3  |apply+mad | 3.342851| 3.369315| 3.524409| 3.555072| 3.732311| 3.509532|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.816922| 3.825909| 3.933433| 3.846802| 3.951757| 4.467823|
|2  |rowMads | 3.845310| 3.852658| 3.943331| 3.891340| 3.921897| 4.558190|


|   |expr    |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads | 1.007437| 1.006992| 1.002516| 1.011578| 0.9924439| 1.020226|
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
Ncells  618459 33.1    1168576 62.5  1168576  62.5
Vcells 1070900  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618444 33.1    1168576 62.5  1168576  62.5
Vcells 1071028  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMads   | 0.010808| 0.0122720| 0.0137616| 0.013234| 0.0153265| 0.023802|
|2  |colMads2  | 0.022901| 0.0248430| 0.0284160| 0.028486| 0.0310600| 0.062401|
|3  |apply+mad | 0.468602| 0.4792035| 0.4881844| 0.483847| 0.4958050| 0.552063|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colMads2  |  2.118893|  2.024364|  2.064887|  2.152486|  2.026555|  2.62167|
|3  |apply+mad | 43.356958| 39.048525| 35.474523| 36.560904| 32.349525| 23.19398|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.011411| 0.0122570| 0.0137578| 0.013075| 0.0153685| 0.019371|
|2  |rowMads2  | 0.022678| 0.0246265| 0.0279666| 0.027680| 0.0305810| 0.064753|
|3  |apply+mad | 0.468289| 0.4791365| 0.4881842| 0.483870| 0.4963945| 0.551482|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowMads2  |  1.987381|  2.009178|  2.032779|  2.117017|  1.989849|  3.34278|
|3  |apply+mad | 41.038384| 39.090846| 35.484101| 37.007266| 32.299476| 28.46946|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|2  |rowMads | 11.411| 12.257| 13.75783| 13.075| 15.3685| 19.371|
|1  |colMads | 10.808| 12.272| 13.76155| 13.234| 15.3265| 23.802|


|   |expr    |       min|       lq|    mean|   median|        uq|      max|
|:--|:-------|---------:|--------:|-------:|--------:|---------:|--------:|
|2  |rowMads | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|1  |colMads | 0.9471563| 1.001224| 1.00027| 1.012161| 0.9972671| 1.228744|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618486 33.1    1168576 62.5  1168576  62.5
Vcells 1071693  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618480 33.1    1168576 62.5  1168576  62.5
Vcells 1081736  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.917318| 0.9211835| 0.9344083| 0.9243645| 0.9390025| 1.055746|
|2  |colMads2  | 0.924533| 0.9280860| 0.9470587| 0.9360035| 0.9541340| 1.054976|
|3  |apply+mad | 5.741204| 5.8452440| 6.0958561| 5.9268145| 5.9976625| 8.116645|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads2  | 1.007865| 1.007493| 1.013538| 1.012591| 1.016114| 0.9992707|
|3  |apply+mad | 6.258685| 6.345363| 6.523760| 6.411772| 6.387270| 7.6880661|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.917208| 0.920636| 0.9469384| 0.925822| 0.9512535| 1.060843|
|2  |rowMads2  | 0.919555| 0.925294| 0.9580286| 0.940077| 0.9740915| 1.091128|
|3  |apply+mad | 5.763696| 5.855770| 6.1778830| 5.956095| 6.1611905| 8.853004|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.002559| 1.005059| 1.011712| 1.015397| 1.024008| 1.028548|
|3  |apply+mad | 6.283957| 6.360570| 6.524060| 6.433305| 6.476918| 8.345254|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 917.318| 921.1835| 934.4083| 924.3645| 939.0025| 1055.746|
|2  |rowMads | 917.208| 920.6360| 946.9384| 925.8220| 951.2535| 1060.843|


|   |expr    |       min|        lq|    mean|   median|       uq|      max|
|:--|:-------|---------:|---------:|-------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9998801| 0.9994057| 1.01341| 1.001577| 1.013047| 1.004828|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618522 33.1    1168576 62.5  1168576  62.5
Vcells 1071717  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618516 33.1    1168576 62.5  1168576  62.5
Vcells 1081760  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colMads   | 0.883254| 0.885259| 0.9113222| 0.887108| 0.890300| 2.311211|
|2  |colMads2  | 0.890119| 0.892615| 0.9195507| 0.896275| 0.901390| 2.331937|
|3  |apply+mad | 1.590080| 1.607119| 1.6697006| 1.614774| 1.628024| 3.069432|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.007772| 1.008309| 1.009029| 1.010334| 1.012457| 1.008968|
|3  |apply+mad | 1.800252| 1.815422| 1.832174| 1.820267| 1.828623| 1.328062|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.882417| 0.8859640| 0.9146921| 0.890264| 0.9375815| 1.007867|
|2  |rowMads2  | 0.917144| 0.9218355| 0.9689988| 0.926309| 0.9748545| 2.582100|
|3  |apply+mad | 1.599761| 1.6129955| 1.7389190| 1.650876| 1.7479715| 3.250120|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.039354| 1.040489| 1.059372| 1.040488| 1.039754| 2.561945|
|3  |apply+mad | 1.812931| 1.820611| 1.901098| 1.854367| 1.864341| 3.224751|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|--------:|
|1  |colMads | 883.254| 885.259| 911.3222| 887.108| 890.3000| 2311.211|
|2  |rowMads | 882.417| 885.964| 914.6921| 890.264| 937.5815| 1007.867|


|   |expr    |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads | 0.9990524| 1.000796| 1.003698| 1.003558| 1.053107| 0.4360775|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618561 33.1    1168576 62.5  1168576  62.5
Vcells 1072696  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618555 33.1    1168576 62.5  1168576  62.5
Vcells 1082739  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|        uq|       max|
|:--|:---------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |colMads   |  0.839348|  0.844269|  0.8676055|  0.8502755|  0.870298|  0.956625|
|2  |colMads2  |  0.902513|  0.909049|  0.9418131|  0.9346190|  0.956340|  1.071101|
|3  |apply+mad | 45.202424| 48.224246| 49.6758934| 49.2996760| 49.956882| 90.763803|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.075255|  1.076729|  1.085532|  1.099195|  1.098865|  1.119666|
|3  |apply+mad | 53.854211| 57.119527| 57.256315| 57.980826| 57.402041| 94.879188|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowMads   |  0.840032|  0.8458460|  0.8865291|  0.8686995|  0.8748135|  2.232633|
|2  |rowMads2  |  0.900646|  0.9111375|  0.9618701|  0.9533420|  0.9888030|  1.240610|
|3  |apply+mad | 45.033880| 48.1003290| 49.3226783| 48.7451830| 49.3540165| 97.567523|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowMads2  |  1.072157|  1.077191|  1.084984|  1.097436|  1.130302|  0.5556713|
|3  |apply+mad | 53.609720| 56.866532| 55.635712| 56.112825| 56.416615| 43.7006543|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMads | 839.348| 844.269| 867.6055| 850.2755| 870.2980|  956.625|
|2  |rowMads | 840.032| 845.846| 886.5291| 868.6995| 874.8135| 2232.633|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.000815| 1.001868| 1.021811| 1.021668| 1.005189| 2.333864|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618594 33.1    1168576 62.5  1168576  62.5
Vcells 1072717  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618588 33.1    1168576 62.5  1168576  62.5
Vcells 1172760  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |colMads2  |  8.991022|  9.022700|  9.316478|  9.057949|  9.310202|  14.46966|
|1  |colMads   |  9.299470|  9.315777|  9.409568|  9.335529|  9.382124|  10.48729|
|3  |apply+mad | 57.947222| 61.445846| 62.897954| 62.225206| 62.992083| 106.38696|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads   | 1.034306| 1.032482| 1.009992| 1.030645| 1.007725| 0.7247783|
|3  |apply+mad | 6.445010| 6.810140| 6.751259| 6.869680| 6.765920| 7.3524172|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |rowMads2  |  9.028797|  9.073047|  9.376199|  9.200691|  9.316755|  11.77311|
|1  |rowMads   |  9.310614|  9.335593|  9.559744|  9.434663|  9.536440|  10.76607|
|3  |apply+mad | 57.159461| 61.353414| 63.568489| 61.824695| 63.405149| 111.15295|


|   |expr      |      min|       lq|     mean|  median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowMads2  | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |rowMads   | 1.031213| 1.028937| 1.019576| 1.02543| 1.023580| 0.9144628|
|3  |apply+mad | 6.330795| 6.762162| 6.779771| 6.71957| 6.805498| 9.4412580|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.299470| 9.315777| 9.409568| 9.335529| 9.382124| 10.48729|
|2  |rowMads | 9.310614| 9.335593| 9.559744| 9.434663| 9.536440| 10.76607|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.001198| 1.002127| 1.01596| 1.010619| 1.016448| 1.026582|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618631 33.1    1168576 62.5  1168576  62.5
Vcells 1073882  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618625 33.1    1168576 62.5  1168576  62.5
Vcells 1173925  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMads2  |  8.880219|  8.914991|  9.141500|  8.939971|  8.974423| 10.61382|
|1  |colMads   |  9.211216|  9.229354|  9.394165|  9.241811|  9.349911| 10.76067|
|3  |apply+mad | 15.815089| 15.916628| 17.507713| 17.393535| 17.587736| 60.92643|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads   | 1.037273| 1.035262| 1.027639| 1.033763| 1.041840| 1.013836|
|3  |apply+mad | 1.780935| 1.785378| 1.915190| 1.945592| 1.959762| 5.740292|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads2  |  8.763628|  8.888417|  9.156682|  9.028666|  9.233296| 10.69822|
|1  |rowMads   |  9.209103|  9.252770|  9.461220|  9.386466|  9.465493| 10.60353|
|3  |apply+mad | 15.862270| 16.297708| 17.732418| 17.457758| 17.633900| 60.99185|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMads   | 1.050832| 1.040992| 1.033259| 1.039629| 1.025148| 0.9911491|
|3  |apply+mad | 1.810012| 1.833589| 1.936555| 1.933592| 1.909817| 5.7011198|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.211216| 9.229354| 9.394165| 9.241811| 9.349911| 10.76067|
|2  |rowMads | 9.209103| 9.252770| 9.461220| 9.386466| 9.465493| 10.60353|


|   |expr    |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads | 0.9997706| 1.002537| 1.007138| 1.015652| 1.012362| 0.9853971|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 1.26 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:43:38 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



