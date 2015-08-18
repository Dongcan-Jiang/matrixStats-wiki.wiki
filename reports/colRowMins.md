





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks

This report benchmark the performance of colMins() and rowMins() against alternative methods.

## Alternative methods

* apply() + min()
* lapply() + pmin()
* lapply() + pmin.int()

See also [StackOverflow:colMins?].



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
Ncells 623086 33.3    1168576 62.5  1168576  62.5
Vcells 956715  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622078 33.3    1168576 62.5  1168576  62.5
Vcells 954345  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.003217| 0.0042165| 0.0054911| 0.0052315| 0.0055115| 0.065373|
|4  |lapply+pmin.int | 0.017192| 0.0186655| 0.0197594| 0.0194205| 0.0202645| 0.050987|
|3  |lapply+pmin     | 0.027089| 0.0288705| 0.0307112| 0.0298770| 0.0311685| 0.064178|
|2  |apply+min       | 0.028824| 0.0312065| 0.0324602| 0.0321305| 0.0329930| 0.062123|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int | 5.344109| 4.426776| 3.598416| 3.712224| 3.676767| 0.7799397|
|3  |lapply+pmin     | 8.420578| 6.847029| 5.592882| 5.710982| 5.655176| 0.9817203|
|2  |apply+min       | 8.959900| 7.401044| 5.911390| 6.141738| 5.986211| 0.9502853|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.003183| 0.0038760| 0.0056493| 0.0050140| 0.0057365| 0.084463|
|4  |lapply+pmin.int | 0.016973| 0.0182255| 0.0192906| 0.0189610| 0.0198920| 0.032828|
|3  |lapply+pmin     | 0.027425| 0.0287340| 0.0298930| 0.0295425| 0.0304100| 0.038635|
|2  |apply+min       | 0.028040| 0.0300885| 0.0312614| 0.0309355| 0.0318310| 0.064590|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int | 5.332391| 4.702141| 3.414670| 3.781611| 3.467620| 0.3886672|
|3  |lapply+pmin     | 8.616086| 7.413313| 5.291413| 5.892002| 5.301142| 0.4574192|
|2  |apply+min       | 8.809299| 7.762771| 5.533643| 6.169824| 5.548854| 0.7647135|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMins | 3.183| 3.8760| 5.64934| 5.0140| 5.7365| 84.463|
|1  |colMins | 3.217| 4.2165| 5.49113| 5.2315| 5.5115| 65.373|


|   |expr    |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins | 1.010682| 1.087848| 0.971995| 1.043378| 0.9607775| 0.7739839|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622185 33.3    1168576 62.5  1168576  62.5
Vcells 955689  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622179 33.3    1168576 62.5  1168576  62.5
Vcells 960796  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.017816| 0.0190445| 0.0207108| 0.0205970| 0.0212985| 0.035256|
|2  |apply+min       | 0.226877| 0.2311155| 0.2683431| 0.2348555| 0.2404740| 3.214175|
|4  |lapply+pmin.int | 0.266859| 0.2703245| 0.3065865| 0.2719900| 0.2773990| 3.318899|
|3  |lapply+pmin     | 0.327036| 0.3322295| 0.3402974| 0.3396820| 0.3451100| 0.401967|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+min       | 12.73445| 12.13555| 12.95670| 11.40241| 11.29065| 91.16675|
|4  |lapply+pmin.int | 14.97861| 14.19436| 14.80324| 13.20532| 13.02434| 94.13714|
|3  |lapply+pmin     | 18.35631| 17.44491| 16.43094| 16.49182| 16.20349| 11.40138|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.027981| 0.0296435| 0.0317305| 0.0309990| 0.0317605| 0.049516|
|2  |apply+min       | 0.228064| 0.2318995| 0.2377488| 0.2347555| 0.2400165| 0.281599|
|4  |lapply+pmin.int | 0.292088| 0.2971650| 0.3339723| 0.3012080| 0.3063760| 3.297015|
|3  |lapply+pmin     | 0.353993| 0.3600235| 0.3967161| 0.3639360| 0.3715045| 3.366330|


|   |expr            |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  8.150674|  7.822946|  7.49275|  7.573002|  7.557076|  5.68703|
|4  |lapply+pmin.int | 10.438798| 10.024626| 10.52527|  9.716700|  9.646448| 66.58484|
|3  |lapply+pmin     | 12.651192| 12.145108| 12.50267| 11.740250| 11.697061| 67.98469|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins | 17.816| 19.0445| 20.71077| 20.597| 21.2985| 35.256|
|2  |rowMins | 27.981| 29.6435| 31.73051| 30.999| 31.7605| 49.516|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.570555| 1.556539| 1.532078| 1.505025| 1.491208| 1.40447|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622222 33.3    1168576 62.5  1168576  62.5
Vcells 956174  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622216 33.3    1168576 62.5  1168576  62.5
Vcells 961281  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.014748| 0.0164570| 0.0218116| 0.0189875| 0.026688| 0.050766|
|2  |apply+min       | 0.122847| 0.1303395| 0.1558490| 0.1386495| 0.155024| 1.417309|
|4  |lapply+pmin.int | 1.183755| 1.2201390| 1.3167982| 1.2592365| 1.303686| 2.641679|
|3  |lapply+pmin     | 1.738991| 1.7961745| 1.9364118| 1.8780915| 1.957308| 3.238969|


|   |expr            |       min|         lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|----------:|---------:|---------:|---------:|--------:|
|1  |colMins         |   1.00000|   1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |   8.32974|   7.920004|  7.145232|  7.302146|  5.808753| 27.91847|
|4  |lapply+pmin.int |  80.26546|  74.141034| 60.371435| 66.319236| 48.849127| 52.03638|
|3  |lapply+pmin     | 117.91368| 109.143495| 88.778951| 98.911995| 73.340378| 63.80193|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.041490| 0.0443985| 0.0499956| 0.0481805| 0.0557175| 0.064788|
|2  |apply+min       | 0.123449| 0.1298665| 0.1420599| 0.1367410| 0.1546815| 0.195385|
|4  |lapply+pmin.int | 1.187106| 1.2333620| 1.2973985| 1.2864655| 1.3245015| 2.677369|
|3  |lapply+pmin     | 1.735043| 1.8175610| 1.9910381| 1.8860190| 1.9721530| 3.397008|


|   |expr            |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  2.975392|  2.92502|  2.841449|  2.838098|  2.776175|  3.015759|
|4  |lapply+pmin.int | 28.611858| 27.77936| 25.950263| 26.700958| 23.771732| 41.325076|
|3  |lapply+pmin     | 41.818342| 40.93744| 39.824283| 39.144861| 35.395576| 52.432673|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins | 14.748| 16.4570| 21.81161| 18.9875| 26.6880| 50.766|
|2  |rowMins | 41.490| 44.3985| 49.99558| 48.1805| 55.7175| 64.788|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 2.813263| 2.697849| 2.292155| 2.537485| 2.087736| 1.276209|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622252 33.3    1168576 62.5  1168576  62.5
Vcells 956922  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622255 33.3    1168576 62.5  1168576  62.5
Vcells 962044  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.029851| 0.0321945| 0.0351465| 0.0336485| 0.035265| 0.091667|
|4  |lapply+pmin.int | 0.175356| 0.1784060| 0.1860359| 0.1824445| 0.189475| 0.245900|
|3  |lapply+pmin     | 0.186970| 0.1905315| 0.1958540| 0.1937115| 0.197049| 0.222163|
|2  |apply+min       | 1.098067| 1.1404320| 1.2285079| 1.1861055| 1.242631| 2.627802|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  5.874376|  5.541506|  5.293160|  5.422069|  5.372891|  2.682536|
|3  |lapply+pmin     |  6.263442|  5.918138|  5.572507|  5.756913|  5.587665|  2.423588|
|2  |apply+min       | 36.784932| 35.423193| 34.953937| 35.249877| 35.236949| 28.666827|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.045887| 0.0479430| 0.0505389| 0.0488075| 0.0498960| 0.080356|
|4  |lapply+pmin.int | 0.202784| 0.2057965| 0.2085280| 0.2074930| 0.2096015| 0.225432|
|3  |lapply+pmin     | 0.215504| 0.2178605| 0.2356541| 0.2200500| 0.2242430| 1.602480|
|2  |apply+min       | 1.097421| 1.1267600| 1.2010863| 1.1475575| 1.2173800| 2.644649|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  4.419204|  4.292524|  4.126092|  4.251252|  4.200768|  2.805416|
|3  |lapply+pmin     |  4.696406|  4.544157|  4.662829|  4.508528|  4.494208| 19.942257|
|2  |apply+min       | 23.915728| 23.502075| 23.765595| 23.511909| 24.398349| 32.911656|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins | 29.851| 32.1945| 35.14648| 33.6485| 35.265| 91.667|
|2  |rowMins | 45.887| 47.9430| 50.53887| 48.8075| 49.896| 80.356|


|   |expr    |      min|       lq|    mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|-------:|-------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|2  |rowMins | 1.537201| 1.489167| 1.43795| 1.45051| 1.414887| 0.8766077|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622294 33.3    1168576 62.5  1168576  62.5
Vcells 957411  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622288 33.3    1168576 62.5  1168576  62.5
Vcells 1007518  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colMins         | 0.152310| 0.166248| 0.1730775| 0.172008| 0.1823435| 0.205448|
|4  |lapply+pmin.int | 1.596393| 1.664045| 1.8076652| 1.748655| 1.8125870| 3.935892|
|3  |lapply+pmin     | 1.669602| 1.778093| 2.0320889| 1.857052| 1.9026915| 5.449032|
|2  |apply+min       | 2.126573| 2.271416| 2.6442440| 2.365073| 2.4904535| 4.952839|


|   |expr            |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|  1.00000|
|4  |lapply+pmin.int | 10.48121| 10.00941| 10.44425| 10.16613|  9.940508| 19.15761|
|3  |lapply+pmin     | 10.96187| 10.69543| 11.74092| 10.79631| 10.434655| 26.52268|
|2  |apply+min       | 13.96214| 13.66282| 15.27780| 13.74978| 13.658033| 24.10751|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins         | 0.240219| 0.2439295| 0.2561239| 0.255208| 0.2634755| 0.335501|
|4  |lapply+pmin.int | 1.856683| 1.8778000| 2.0539556| 1.910449| 1.9586120| 3.961564|
|3  |lapply+pmin     | 1.925958| 1.9462725| 2.1564879| 1.988838| 2.0491270| 4.161941|
|2  |apply+min       | 2.112688| 2.1635210| 2.4874667| 2.216442| 2.3134530| 4.368872|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|4  |lapply+pmin.int | 7.729126| 7.698126| 8.019383| 7.485851| 7.433754| 11.80791|
|3  |lapply+pmin     | 8.017509| 7.978832| 8.419706| 7.793006| 7.777296| 12.40515|
|2  |apply+min       | 8.794841| 8.869452| 9.711966| 8.684845| 8.780524| 13.02193|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMins | 152.310| 166.2480| 173.0775| 172.008| 182.3435| 205.448|
|2  |rowMins | 240.219| 243.9295| 256.1239| 255.208| 263.4755| 335.501|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMins | 1.577172| 1.467263| 1.479822| 1.483698| 1.44494| 1.633021|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622329 33.3    1168576 62.5  1168576  62.5
Vcells 958076  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622323 33.3    1168576 62.5  1168576  62.5
Vcells 1008183  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMins         | 0.119726| 0.1235665| 0.1322997| 0.133926| 0.137847| 0.172435|
|2  |apply+min       | 1.062023| 1.0912650| 1.3185418| 1.104502| 1.156802| 3.478198|
|4  |lapply+pmin.int | 2.721234| 2.7778870| 3.0940924| 2.832673| 2.894538| 8.156927|
|3  |lapply+pmin     | 3.330049| 3.3983935| 3.7181321| 3.463532| 3.532752| 6.653722|


|   |expr            |       min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|
|2  |apply+min       |  8.870446|  8.831399|  9.966324|  8.24711|  8.391931| 20.17107|
|4  |lapply+pmin.int | 22.728848| 22.480907| 23.386993| 21.15103| 20.998194| 47.30436|
|3  |lapply+pmin     | 27.813917| 27.502547| 28.103857| 25.86154| 25.628069| 38.58684|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMins         | 0.202911| 0.212449| 0.2187497| 0.2195565| 0.2237435|  0.252547|
|2  |apply+min       | 1.069221| 1.107349| 1.4288388| 1.1342535| 1.1759300|  4.013945|
|4  |lapply+pmin.int | 2.875251| 2.921685| 3.1754466| 2.9892730| 3.0701295|  6.027053|
|3  |lapply+pmin     | 3.455607| 3.510455| 4.2503881| 3.5881195| 3.6973185| 48.983768|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |  5.269409|  5.212305|  6.531843|  5.166112|  5.255706|  15.89385|
|4  |lapply+pmin.int | 14.170011| 13.752406| 14.516345| 13.615051| 13.721648|  23.86507|
|3  |lapply+pmin     | 17.030161| 16.523756| 19.430370| 16.342579| 16.524808| 193.95902|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 119.726| 123.5665| 132.2997| 133.9260| 137.8470| 172.435|
|2  |rowMins | 202.911| 212.4490| 218.7497| 219.5565| 223.7435| 252.547|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.694795| 1.719309| 1.653441| 1.639387| 1.623129| 1.464592|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x100,benchmark.png)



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
Ncells  622373 33.3    1168576 62.5  1168576  62.5
Vcells 1073892  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622358 33.3    1168576 62.5  1168576  62.5
Vcells 1074084  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.003382| 0.0043970| 0.0053642| 0.0053465| 0.0057390| 0.021053|
|4  |lapply+pmin.int | 0.017847| 0.0189355| 0.0198455| 0.0196240| 0.0203445| 0.029682|
|3  |lapply+pmin     | 0.026683| 0.0293440| 0.0305789| 0.0300460| 0.0311260| 0.050455|
|2  |apply+min       | 0.029233| 0.0312340| 0.0329636| 0.0322515| 0.0330590| 0.061453|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int | 5.277055| 4.306459| 3.699580| 3.670439| 3.544956| 1.409870|
|3  |lapply+pmin     | 7.889710| 6.673641| 5.700499| 5.619751| 5.423593| 2.396571|
|2  |apply+min       | 8.643702| 7.103480| 6.145062| 6.032264| 5.760411| 2.918966|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.003473| 0.0039610| 0.0051697| 0.0051045| 0.005874| 0.023392|
|4  |lapply+pmin.int | 0.017488| 0.0187670| 0.0197484| 0.0194960| 0.020408| 0.033631|
|3  |lapply+pmin     | 0.027569| 0.0292075| 0.0305444| 0.0301865| 0.031231| 0.049095|
|2  |apply+min       | 0.028707| 0.0307425| 0.0322783| 0.0319750| 0.032663| 0.063204|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int | 5.035416| 4.737945| 3.820023| 3.819375| 3.474293| 1.437714|
|3  |lapply+pmin     | 7.938094| 7.373769| 5.908324| 5.913704| 5.316820| 2.098794|
|2  |apply+min       | 8.265764| 7.761298| 6.243719| 6.264081| 5.560606| 2.701949|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowMins | 3.473| 3.961| 5.16972| 5.1045| 5.874| 23.392|
|1  |colMins | 3.382| 4.397| 5.36425| 5.3465| 5.739| 21.053|


|   |expr    |       min|       lq|     mean|   median|        uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins | 0.9737979| 1.110073| 1.037629| 1.047409| 0.9770174| 0.9000085|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622401 33.3    1168576 62.5  1168576  62.5
Vcells 1074826  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622395 33.3    1168576 62.5  1168576  62.5
Vcells 1084933  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.039802| 0.0417480| 0.0441324| 0.0430730| 0.0451050| 0.068317|
|2  |apply+min       | 0.263692| 0.2688055| 0.3343312| 0.2770580| 0.2929545| 2.913863|
|4  |lapply+pmin.int | 0.305327| 0.3141080| 0.3227691| 0.3194595| 0.3274900| 0.374758|
|3  |lapply+pmin     | 0.368540| 0.3763845| 0.4177019| 0.3853240| 0.4048395| 3.008363|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |apply+min       | 6.625094| 6.438764| 7.575642| 6.432289| 6.494945| 42.652093|
|4  |lapply+pmin.int | 7.671147| 7.523905| 7.313656| 7.416700| 7.260614|  5.485575|
|3  |lapply+pmin     | 9.259334| 9.015629| 9.464746| 8.945836| 8.975490| 44.035350|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.059471| 0.0614345| 0.0630124| 0.0620105| 0.0632780| 0.079802|
|2  |apply+min       | 0.264449| 0.2690425| 0.3034664| 0.2745490| 0.2811685| 2.908904|
|4  |lapply+pmin.int | 0.335902| 0.3409310| 0.3727566| 0.3457595| 0.3491455| 2.928327|
|3  |lapply+pmin     | 0.396382| 0.4008620| 0.4376313| 0.4085200| 0.4147825| 2.994705|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+min       | 4.446688| 4.379339| 4.815979| 4.427460| 4.443385| 36.45152|
|4  |lapply+pmin.int | 5.648165| 5.549504| 5.915606| 5.575822| 5.517644| 36.69491|
|3  |lapply+pmin     | 6.665131| 6.525031| 6.945162| 6.587917| 6.554924| 37.52669|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins | 39.802| 41.7480| 44.13239| 43.0730| 45.105| 68.317|
|2  |rowMins | 59.471| 61.4345| 63.01240| 62.0105| 63.278| 79.802|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.494171| 1.471556| 1.427804| 1.439661| 1.402904| 1.168113|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622438 33.3    1168576 62.5  1168576  62.5
Vcells 1075853  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622432 33.3    1168576 62.5  1168576  62.5
Vcells 1085960  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|     mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colMins         | 0.036657| 0.0394540| 0.044903| 0.041608| 0.0512565| 0.072652|
|2  |apply+min       | 0.158955| 0.1650415| 0.179762| 0.176704| 0.1918015| 0.233504|
|4  |lapply+pmin.int | 1.245011| 1.2928175| 1.393605| 1.340483| 1.3844065| 2.723257|
|3  |lapply+pmin     | 1.803835| 1.8716390| 2.005745| 1.934246| 2.0260835| 3.269197|


|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  4.33628|  4.183137|  4.003344|  4.246876|  3.741994|  3.214006|
|4  |lapply+pmin.int | 33.96380| 32.767717| 31.035925| 32.216941| 27.009384| 37.483579|
|3  |lapply+pmin     | 49.20847| 47.438511| 44.668436| 46.487358| 39.528323| 44.998032|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.060779| 0.0629710| 0.0699180| 0.0672845| 0.076804| 0.088995|
|2  |apply+min       | 0.160619| 0.1659455| 0.1800221| 0.1744520| 0.191950| 0.257215|
|4  |lapply+pmin.int | 1.244870| 1.2937900| 1.3732324| 1.3564300| 1.385853| 2.674471|
|3  |lapply+pmin     | 1.799290| 1.8548620| 2.0701906| 1.9417025| 2.026755| 7.257097|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |  2.642673|  2.635269|  2.574761|  2.592752|  2.499219|  2.890219|
|4  |lapply+pmin.int | 20.481910| 20.545807| 19.640613| 20.159621| 18.044021| 30.051924|
|3  |lapply+pmin     | 29.603811| 29.455813| 29.608836| 28.858095| 26.388665| 81.544997|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins | 36.657| 39.454| 44.90296| 41.6080| 51.2565| 72.652|
|2  |rowMins | 60.779| 62.971| 69.91800| 67.2845| 76.8040| 88.995|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.658046| 1.596061| 1.557091| 1.617105| 1.498425| 1.224949|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622477 33.3    1168576 62.5  1168576  62.5
Vcells 1075880  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622471 33.3    1168576 62.5  1168576  62.5
Vcells 1085987  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.055926| 0.0586015| 0.0629215| 0.0607980| 0.0644670| 0.088121|
|4  |lapply+pmin.int | 0.213121| 0.2162685| 0.2374752| 0.2186285| 0.2263055| 1.573107|
|3  |lapply+pmin     | 0.224982| 0.2280205| 0.2495901| 0.2324230| 0.2396265| 1.528203|
|2  |apply+min       | 1.153299| 1.1943345| 1.2526968| 1.2119930| 1.2359325| 2.595184|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |lapply+pmin.int |  3.810768|  3.690494|  3.774152|  3.595982|  3.510408| 17.85167|
|3  |lapply+pmin     |  4.022852|  3.891035|  3.966692|  3.822872|  3.717041| 17.34210|
|2  |apply+min       | 20.621875| 20.380613| 19.908893| 19.934751| 19.171553| 29.45023|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.070275| 0.0725655| 0.0759858| 0.0738035| 0.0766230| 0.110220|
|4  |lapply+pmin.int | 0.244801| 0.2466775| 0.2515918| 0.2487050| 0.2555595| 0.309047|
|3  |lapply+pmin     | 0.255875| 0.2585340| 0.2652236| 0.2614580| 0.2663170| 0.333283|
|2  |apply+min       | 1.158679| 1.1830375| 1.2661338| 1.2050075| 1.2335480| 2.615153|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  3.483472|  3.399377|  3.311037|  3.369827|  3.335284|  2.803910|
|3  |lapply+pmin     |  3.641053|  3.562767|  3.490436|  3.542623|  3.475680|  3.023798|
|2  |apply+min       | 16.487784| 16.303030| 16.662767| 16.327241| 16.098926| 23.726665|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMins | 55.926| 58.6015| 62.92147| 60.7980| 64.467|  88.121|
|2  |rowMins | 70.275| 72.5655| 75.98581| 73.8035| 76.623| 110.220|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.256571| 1.238287| 1.207629| 1.213913| 1.188562| 1.25078|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622510 33.3    1168576 62.5  1168576  62.5
Vcells 1077097  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622504 33.3    1168576 62.5  1168576  62.5
Vcells 1177204  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|     mean|    median|       uq|       max|
|:--|:---------------|--------:|---------:|--------:|---------:|--------:|---------:|
|1  |colMins         | 0.373109| 0.3846665| 0.394217| 0.3904845| 0.401240|  0.526060|
|4  |lapply+pmin.int | 1.996555| 2.0261520| 2.770227| 2.0952420| 2.189077| 46.293983|
|3  |lapply+pmin     | 2.058510| 2.0944920| 2.412064| 2.1435640| 2.215073|  5.579033|
|2  |apply+min       | 2.471552| 2.5786120| 3.052742| 2.6440065| 3.097849|  6.346103|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|4  |lapply+pmin.int | 5.351131| 5.267295| 7.027161| 5.365749| 5.455781| 88.00134|
|3  |lapply+pmin     | 5.517181| 5.444956| 6.118619| 5.489498| 5.520568| 10.60532|
|2  |apply+min       | 6.624209| 6.703500| 7.743811| 6.771092| 7.720688| 12.06346|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMins         | 0.562274| 0.5737845| 0.5827378| 0.579169| 0.5895595|  0.651889|
|4  |lapply+pmin.int | 2.301637| 2.3175335| 2.5779968| 2.374536| 2.4304395|  4.293490|
|3  |lapply+pmin     | 2.359689| 2.3834515| 2.7319208| 2.423237| 2.4904170|  6.080699|
|2  |apply+min       | 2.538714| 2.6499520| 3.6142724| 2.693178| 4.0880460| 47.298988|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int | 4.093444| 4.039031| 4.423939| 4.099902| 4.122467|  6.586229|
|3  |lapply+pmin     | 4.196689| 4.153914| 4.688079| 4.183990| 4.224200|  9.327813|
|2  |apply+min       | 4.515083| 4.618375| 6.202227| 4.650072| 6.934069| 72.556813|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 373.109| 384.6665| 394.2170| 390.4845| 401.2400| 526.060|
|2  |rowMins | 562.274| 573.7845| 582.7378| 579.1690| 589.5595| 651.889|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.506997| 1.491642| 1.478216| 1.483206| 1.469344| 1.239191|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622545 33.3    1168576 62.5  1168576  62.5
Vcells 1077120  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622539 33.3    1168576 62.5  1168576  62.5
Vcells 1177227  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins         | 0.342841| 0.354352| 0.3667518| 0.361070| 0.371270|  0.464971|
|2  |apply+min       | 1.409570| 1.455782| 1.9848303| 1.495606| 2.219059|  5.903304|
|4  |lapply+pmin.int | 3.141774| 3.261868| 4.0381950| 3.338112| 3.426352| 48.553539|
|3  |lapply+pmin     | 3.779762| 3.878204| 4.2783429| 3.945028| 4.082324|  8.397698|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |  4.111439|  4.108293|  5.411916|  4.142150|  5.976940|  12.69607|
|4  |lapply+pmin.int |  9.163939|  9.205163| 11.010701|  9.245054|  9.228734| 104.42273|
|3  |lapply+pmin     | 11.024825| 10.944496| 11.665498| 10.925938| 10.995565|  18.06069|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMins         | 0.542672| 0.558417| 0.5701162| 0.560779| 0.575280|  0.640180|
|2  |apply+min       | 1.442421| 1.496589| 2.4840956| 1.551522| 2.992084| 46.513586|
|4  |lapply+pmin.int | 3.308440| 3.392044| 3.7030551| 3.428360| 3.520226|  6.034784|
|3  |lapply+pmin     | 3.911501| 4.024089| 4.4435097| 4.086938| 4.237960|  8.451275|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |apply+min       | 2.657998| 2.680055| 4.357174| 2.766727| 5.201091| 72.657043|
|4  |lapply+pmin.int | 6.096574| 6.074391| 6.495264| 6.113566| 6.119152|  9.426699|
|3  |lapply+pmin     | 7.207855| 7.206243| 7.794042| 7.287965| 7.366779| 13.201404|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|     uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|------:|-------:|
|1  |colMins | 342.841| 354.352| 366.7518| 361.070| 371.27| 464.971|
|2  |rowMins | 542.672| 558.417| 570.1162| 560.779| 575.28| 640.180|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.582868| 1.575882| 1.554501| 1.553103| 1.549492| 1.376817|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
Total processing time was 17.41 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:15:18 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



