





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
Ncells  654529 35.0    1168576 62.5  1168576  62.5
Vcells 1019404  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653082 34.9    1168576 62.5  1168576  62.5
Vcells 1015487  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |colMins         | 0.003081| 0.0053910| 0.0084776| 0.007315| 0.0094320| 0.107403|   100|a    |
|4  |lapply+pmin.int | 0.028487| 0.0342620| 0.0437894| 0.046966| 0.0492750| 0.092389|   100| b   |
|3  |lapply+pmin     | 0.041576| 0.0490825| 0.0656433| 0.073143| 0.0769915| 0.147439|   100|  c  |
|2  |apply+min       | 0.056974| 0.0648660| 0.0841057| 0.093352| 0.0968165| 0.203257|   100|   d |


|   |expr            |       min|        lq|     mean|    median|        uq|       max| neval|cld  |
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:----|
|1  |colMins         |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|   100|a    |
|4  |lapply+pmin.int |  9.246024|  6.355407| 5.165293|  6.420506|  5.224237| 0.8602087|   100| b   |
|3  |lapply+pmin     | 13.494320|  9.104526| 7.743123|  9.999043|  8.162797| 1.3727643|   100|  c  |
|2  |apply+min       | 18.492048| 12.032276| 9.920896| 12.761722| 10.264684| 1.8924704|   100|   d |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowMins         | 0.002695| 0.003851| 0.0074883| 0.0057750| 0.0069300| 0.170151|   100|a    |
|4  |lapply+pmin.int | 0.027333| 0.030027| 0.0335227| 0.0307970| 0.0332990| 0.097010|   100| b   |
|3  |lapply+pmin     | 0.043500| 0.046580| 0.0493521| 0.0483125| 0.0511995| 0.082766|   100|  c  |
|2  |apply+min       | 0.056589| 0.060823| 0.0657510| 0.0635180| 0.0665980| 0.138199|   100|   d |


|   |expr            |      min|        lq|     mean|    median|       uq|       max| neval|cld  |
|:--|:---------------|--------:|---------:|--------:|---------:|--------:|---------:|-----:|:----|
|1  |rowMins         |  1.00000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|   100|a    |
|4  |lapply+pmin.int | 10.14212|  7.797195| 4.476665|  5.332814| 4.805051| 0.5701406|   100| b   |
|3  |lapply+pmin     | 16.14100| 12.095560| 6.590540|  8.365801| 7.388095| 0.4864268|   100|  c  |
|2  |apply+min       | 20.99777| 15.794080| 8.780480| 10.998788| 9.610101| 0.8122139|   100|   d |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|     max| neval|cld |
|:--|:-------|-----:|-----:|-------:|------:|-----:|-------:|-----:|:---|
|2  |rowMins | 2.695| 3.851| 7.48832|  5.775| 6.930| 170.151|   100|a   |
|1  |colMins | 3.081| 5.391| 8.47763|  7.315| 9.432| 107.403|   100|a   |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colMins | 1.143228| 1.399896| 1.132114| 1.266667| 1.361039| 0.6312217|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653189 34.9    1168576 62.5  1168576  62.5
Vcells 1016827  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653183 34.9    1168576 62.5  1168576  62.5
Vcells 1021934  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         | 0.024638| 0.0383040| 0.0495022| 0.0471580| 0.0558200| 0.304885|   100|a   |
|4  |lapply+pmin.int | 0.366862| 0.5137215| 0.6442597| 0.6051485| 0.6215085| 8.640290|   100| b  |
|2  |apply+min       | 0.395734| 0.5250775| 0.6713258| 0.7110105| 0.7804955| 0.955072|   100| b  |
|3  |lapply+pmin     | 0.456556| 0.7429620| 0.8000852| 0.7756830| 0.7924285| 8.956337|   100| b  |


|   |expr            |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|   100|a   |
|4  |lapply+pmin.int | 14.89009| 13.41169| 13.01478| 12.83236| 11.13415| 28.339505|   100| b  |
|2  |apply+min       | 16.06194| 13.70816| 13.56155| 15.07720| 13.98236|  3.132565|   100| b  |
|3  |lapply+pmin     | 18.53056| 19.39646| 16.16264| 16.44860| 14.19614| 29.376116|   100| b  |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowMins         | 0.030027| 0.0413835| 0.0518003| 0.0498525| 0.0619785| 0.111253|   100|a   |
|4  |lapply+pmin.int | 0.395349| 0.4149810| 0.6543147| 0.6511500| 0.6815615| 8.538662|   100| b  |
|2  |apply+min       | 0.384185| 0.4861980| 0.7091784| 0.7004240| 0.7883865| 6.322483|   100| b  |
|3  |lapply+pmin     | 0.488507| 0.5171870| 0.7014639| 0.8151410| 0.8413175| 1.390070|   100| b  |


|   |expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |rowMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|4  |lapply+pmin.int | 13.16645| 10.02769| 12.63148| 13.06153| 10.99674| 76.74995|   100| b  |
|2  |apply+min       | 12.79465| 11.74860| 13.69061| 14.04993| 12.72032| 56.82978|   100| b  |
|3  |lapply+pmin     | 16.26892| 12.49742| 13.54169| 16.35106| 13.57434| 12.49467|   100| b  |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:-------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colMins | 24.638| 38.3040| 49.50215| 47.1580| 55.8200| 304.885|   100|a   |
|rowMins | 30.027| 41.3835| 51.80033| 49.8525| 61.9785| 111.253|   100|a   |


|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMins | 1.218727| 1.080396| 1.046426| 1.057138| 1.110328| 0.3649015|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653224 34.9    1168576 62.5  1168576  62.5
Vcells 1017623  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653218 34.9    1168576 62.5  1168576  62.5
Vcells 1022730  7.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |colMins         | 0.017709| 0.032337| 0.0466688| 0.0494675| 0.0590915| 0.066983|   100|a    |
|2  |apply+min       | 0.234823| 0.362820| 0.4598014| 0.4711845| 0.5325845| 1.171031|   100| b   |
|4  |lapply+pmin.int | 1.980588| 3.170095| 3.2721433| 3.4083820| 3.5789175| 7.231359|   100|  c  |
|3  |lapply+pmin     | 2.814398| 4.792099| 5.0029613| 5.0667635| 5.3689525| 9.381712|   100|   d |


|   |expr            |       min|        lq|       mean|     median|        uq|       max| neval|cld  |
|:--|:---------------|---------:|---------:|----------:|----------:|---------:|---------:|-----:|:----|
|1  |colMins         |   1.00000|   1.00000|   1.000000|   1.000000|  1.000000|   1.00000|   100|a    |
|2  |apply+min       |  13.26009|  11.21996|   9.852428|   9.525133|  9.012878|  17.48251|   100| b   |
|4  |lapply+pmin.int | 111.84076|  98.03307|  70.114092|  68.901440| 60.565691| 107.95812|   100|  c  |
|3  |lapply+pmin     | 158.92473| 148.19244| 107.201321| 102.426108| 90.858288| 140.06109|   100|   d |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowMins         | 0.036572| 0.0417685| 0.0616667| 0.0629415| 0.0714095| 0.190938|   100|a    |
|2  |apply+min       | 0.235208| 0.3326010| 0.4208979| 0.4170985| 0.5060230| 0.615542|   100| b   |
|4  |lapply+pmin.int | 1.926695| 2.1538180| 2.9591490| 2.5838115| 3.4976920| 7.411133|   100|  c  |
|3  |lapply+pmin     | 2.822482| 3.1364120| 4.3716254| 4.7262715| 5.2255570| 8.792347|   100|   d |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|2  |apply+min       |  6.431368|  7.962962|  6.825367|  6.626765|  7.086214|  3.223779|   100| b   |
|4  |lapply+pmin.int | 52.682243| 51.565606| 47.986166| 41.051000| 48.980766| 38.814343|   100|  c  |
|3  |lapply+pmin     | 77.176036| 75.090367| 70.891173| 75.089909| 73.177336| 46.048178|   100|   d |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:-------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colMins | 17.709| 32.3370| 46.66884| 49.4675| 59.0915|  66.983|   100|a   |
|rowMins | 36.572| 41.7685| 61.66671| 62.9415| 71.4095| 190.938|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMins | 2.065165| 1.291663| 1.321368| 1.272381| 1.208456| 2.850544|   100| b  |
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653266 34.9    1168576 62.5  1168576  62.5
Vcells 1018450  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653260 34.9    1168576 62.5  1168576  62.5
Vcells 1023557  7.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         | 0.053895| 0.0654435| 0.0770841| 0.0767990| 0.0875780| 0.125881|   100|a   |
|4  |lapply+pmin.int | 0.230973| 0.3295210| 0.3307341| 0.3445350| 0.3583930| 0.497362|   100| b  |
|3  |lapply+pmin     | 0.249066| 0.3541580| 0.3925961| 0.3801425| 0.4126715| 1.454356|   100| b  |
|2  |apply+min       | 1.925925| 2.1364955| 3.2570878| 3.5200185| 3.7307815| 7.729105|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|4  |lapply+pmin.int |  4.285611|  5.035198|  4.290563|  4.486191|  4.092272|  3.951049|   100| b  |
|3  |lapply+pmin     |  4.621319|  5.411660|  5.093090|  4.949837|  4.712045| 11.553420|   100| b  |
|2  |apply+min       | 35.734762| 32.646413| 42.253708| 45.834171| 42.599528| 61.400092|   100|  c |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowMins         | 0.048890| 0.0604385| 0.0754712| 0.0723720| 0.0833440| 0.312968|   100|a   |
|3  |lapply+pmin     | 0.286022| 0.2987255| 0.3840117| 0.3847620| 0.4607905| 0.560494|   100| b  |
|4  |lapply+pmin.int | 0.269854| 0.2912185| 0.3769824| 0.4013155| 0.4253745| 0.677520|   100| b  |
|2  |apply+min       | 1.951717| 2.1488135| 3.1466137| 3.4901845| 3.6470535| 7.313355|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |lapply+pmin     |  5.850317|  4.942636|  5.088191|  5.316448|  5.528778|  1.790899|   100| b  |
|4  |lapply+pmin.int |  5.519615|  4.818427|  4.995052|  5.545176|  5.103841|  2.164822|   100| b  |
|2  |apply+min       | 39.920577| 35.553720| 41.692929| 48.225619| 43.759041| 23.367741|   100|  c |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|------:|------:|-------:|-----:|:---|
|2  |rowMins | 48.890| 60.4385| 75.47116| 72.372| 83.344| 312.968|   100|a   |
|1  |colMins | 53.895| 65.4435| 77.08407| 76.799| 87.578| 125.881|   100|a   |


|   |expr    |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|1  |colMins | 1.102373| 1.082812| 1.021371| 1.06117| 1.050801| 0.4022168|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653290 34.9    1168576 62.5  1168576  62.5
Vcells 1018982  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653293 34.9    1168576 62.5  1168576  62.5
Vcells 1069104  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |colMins         | 0.224429| 0.2665815| 0.3098888| 0.300650| 0.340685|  0.475034|   100|a   |
|4  |lapply+pmin.int | 2.096075| 2.5091305| 3.6795285| 3.500964| 3.977536|  9.934890|   100| b  |
|3  |lapply+pmin     | 2.215411| 2.4946940| 3.7144515| 3.690361| 4.210241|  9.383636|   100| b  |
|2  |apply+min       | 3.764465| 4.9249080| 6.3937726| 6.313821| 7.282173| 12.306976|   100|  c |


|   |expr            |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |colMins         |  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|4  |lapply+pmin.int |  9.339591|  9.412245| 11.87371| 11.64465| 11.67511| 20.91406|   100| b  |
|3  |lapply+pmin     |  9.871322|  9.358091| 11.98640| 12.27461| 12.35816| 19.75361|   100| b  |
|2  |apply+min       | 16.773523| 18.474305| 20.63248| 21.00057| 21.37509| 25.90757|   100|  c |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|1  |rowMins         | 0.271778| 0.3127755| 0.3255102| 0.317588| 0.3466515|  0.414981|   100|a   |
|3  |lapply+pmin     | 2.584966| 2.6492535| 3.5886216| 2.765124| 4.0094880|  8.769635|   100| b  |
|4  |lapply+pmin.int | 2.468710| 2.5227955| 3.3207784| 2.789762| 3.8031520|  8.601794|   100| b  |
|2  |apply+min       | 3.990433| 5.5213940| 6.3991234| 5.723109| 7.1713065| 12.108724|   100|  c |


|   |expr            |       min|        lq|     mean|    median|       uq|      max| neval|cld |
|:--|:---------------|---------:|---------:|--------:|---------:|--------:|--------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|  1.00000|   100|a   |
|3  |lapply+pmin     |  9.511314|  8.470144| 11.02461|  8.706639| 11.56634| 21.13262|   100| b  |
|4  |lapply+pmin.int |  9.083554|  8.065835| 10.20176|  8.784216| 10.97111| 20.72816|   100| b  |
|2  |apply+min       | 14.682693| 17.652898| 19.65875| 18.020547| 20.68737| 29.17898|   100|  c |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:-------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colMins | 224.429| 266.5815| 309.8888| 300.650| 340.6850| 475.034|   100|a   |
|rowMins | 271.778| 312.7755| 325.5102| 317.588| 346.6515| 414.981|   100| b  |


|expr    |      min|       lq|    mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|-------:|--------:|--------:|---------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMins | 1.210975| 1.173283| 1.05041| 1.056338| 1.017513| 0.8735817|   100| b  |
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653334 34.9    1168576 62.5  1168576  62.5
Vcells 1019646  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653328 34.9    1168576 62.5  1168576  62.5
Vcells 1069753  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |colMins         | 0.149363| 0.200562| 0.2375098| 0.2286635| 0.276013|  0.34184|   100|a    |
|2  |apply+min       | 2.034867| 2.565911| 3.8243327| 3.6880515| 3.921526| 11.18214|   100| b   |
|4  |lapply+pmin.int | 3.924990| 4.442368| 6.3854037| 6.6924240| 7.057746| 13.72053|   100|  c  |
|3  |lapply+pmin     | 4.825012| 5.765648| 7.6879952| 8.1999035| 8.644524| 15.27459|   100|   d |


|   |expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a    |
|2  |apply+min       | 13.62364| 12.79360| 16.10179| 16.12873| 14.20776| 32.71162|   100| b   |
|4  |lapply+pmin.int | 26.27819| 22.14960| 26.88481| 29.26757| 25.57034| 40.13727|   100|  c  |
|3  |lapply+pmin     | 32.30393| 28.74746| 32.36918| 35.86013| 31.31927| 44.68343|   100|   d |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|       max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:----|
|1  |rowMins         | 0.226354| 0.2706235| 0.2947832| 0.282172| 0.330869|  0.393039|   100|a    |
|2  |apply+min       | 2.135340| 3.0249685| 3.8619696| 3.236501| 4.058377| 11.154808|   100| b   |
|4  |lapply+pmin.int | 4.020074| 4.3359290| 5.6003942| 4.609246| 6.478774| 18.589422|   100|  c  |
|3  |lapply+pmin     | 4.941653| 5.3231430| 6.7766362| 5.719260| 7.734109| 18.335353|   100|   d |


|   |expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|1  |rowMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a    |
|2  |apply+min       |  9.43363| 11.17777| 13.10105| 11.46996| 12.26581| 28.38092|   100| b   |
|4  |lapply+pmin.int | 17.76012| 16.02200| 18.99835| 16.33488| 19.58109| 47.29663|   100|  c  |
|3  |lapply+pmin     | 21.83152| 19.66992| 22.98854| 20.26870| 23.37514| 46.65021|   100|   d |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|      uq|     max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colMins | 149.363| 200.5620| 237.5098| 228.6635| 276.013| 341.840|   100|a   |
|rowMins | 226.354| 270.6235| 294.7832| 282.1720| 330.869| 393.039|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMins | 1.515462| 1.349326| 1.241141| 1.234005| 1.198744| 1.149775|   100| b  |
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
Ncells  653384 34.9    1168576 62.5  1168576  62.5
Vcells 1135498  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653369 34.9    1168576 62.5  1168576  62.5
Vcells 1135690  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |colMins         | 0.002695| 0.006160| 0.0077423| 0.007700| 0.0092400| 0.024253|   100|a    |
|4  |lapply+pmin.int | 0.027717| 0.031567| 0.0433083| 0.045426| 0.0504300| 0.208261|   100| b   |
|3  |lapply+pmin     | 0.043115| 0.049275| 0.0668328| 0.074682| 0.0775695| 0.169765|   100|  c  |
|2  |apply+min       | 0.060054| 0.064673| 0.0857533| 0.093159| 0.0956620| 0.297955|   100|   d |


|   |expr            |      min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |colMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|4  |lapply+pmin.int | 10.28460|  5.124513|  5.593725|  5.899481|  5.457792|  8.587020|   100| b   |
|3  |lapply+pmin     | 15.99814|  7.999188|  8.632164|  9.698961|  8.394967|  6.999753|   100|  c  |
|2  |apply+min       | 22.28349| 10.498864| 11.075945| 12.098571| 10.353030| 12.285284|   100|   d |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |rowMins         | 0.003465| 0.0048130| 0.0074497| 0.006545| 0.0080850| 0.058514|   100|a    |
|4  |lapply+pmin.int | 0.026948| 0.0315670| 0.0405751| 0.034262| 0.0504295| 0.094315|   100| b   |
|3  |lapply+pmin     | 0.045811| 0.0494675| 0.0613626| 0.054087| 0.0777615| 0.097779|   100|  c  |
|2  |apply+min       | 0.057744| 0.0631330| 0.0758292| 0.066598| 0.0933525| 0.190168|   100|   d |


|   |expr            |       min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|   100|a    |
|4  |lapply+pmin.int |  7.777201|  6.558695|  5.446510|  5.234836|  6.237415| 1.611836|   100| b   |
|3  |lapply+pmin     | 13.221068| 10.277893|  8.236881|  8.263865|  9.617996| 1.671036|   100|  c  |
|2  |apply+min       | 16.664935| 13.117183| 10.178765| 10.175401| 11.546382| 3.249957|   100|   d |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max| neval|cld |
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|-----:|:---|
|2  |rowMins | 3.465| 4.813| 7.44974|  6.545| 8.085| 58.514|   100|a   |
|1  |colMins | 2.695| 6.160| 7.74230|  7.700| 9.240| 24.253|   100|a   |


|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMins | 0.7777778| 1.279867| 1.039271| 1.176471| 1.142857| 0.414482|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653396 34.9    1168576 62.5  1168576  62.5
Vcells 1136396  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653399 34.9    1168576 62.5  1168576  62.5
Vcells 1146518  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         | 0.040036| 0.0542790| 0.0694813| 0.0706405| 0.0866160| 0.099704|   100|a   |
|4  |lapply+pmin.int | 0.440003| 0.4684900| 0.6692625| 0.6948425| 0.7308365| 5.648044|   100| b  |
|2  |apply+min       | 0.408822| 0.5219980| 0.7770303| 0.7652895| 0.8671095| 7.626707|   100| b  |
|3  |lapply+pmin     | 0.536242| 0.5749295| 0.8128579| 0.8622975| 0.9186935| 5.565278|   100| b  |


|   |expr            |      min|        lq|     mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|--------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         |  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|   100|a   |
|4  |lapply+pmin.int | 10.99018|  8.631146|  9.63227|  9.836319|  8.437662| 56.64812|   100| b  |
|2  |apply+min       | 10.21136|  9.616942| 11.18330| 10.833580| 10.010962| 76.49349|   100| b  |
|3  |lapply+pmin     | 13.39400| 10.592117| 11.69895| 12.206843| 10.606510| 55.81800|   100| b  |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowMins         | 0.043116| 0.0454255| 0.0671677| 0.0606315| 0.0927745| 0.108558|   100|a   |
|2  |apply+min       | 0.411132| 0.4415430| 0.7384079| 0.5117970| 0.7826125| 7.761440|   100| b  |
|4  |lapply+pmin.int | 0.461945| 0.4781140| 0.6366337| 0.7316060| 0.7616320| 0.935438|   100| b  |
|3  |lapply+pmin     | 0.561648| 0.5816660| 0.8243911| 0.8850095| 0.9323590| 6.763255|   100| b  |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |apply+min       |  9.535486|  9.720157| 10.993497|  8.441107|  8.435642| 71.495790|   100| b  |
|4  |lapply+pmin.int | 10.714004| 10.525234|  9.478272| 12.066434|  8.209497|  8.616942|   100| b  |
|3  |lapply+pmin     | 13.026440| 12.804834| 12.273624| 14.596530| 10.049734| 62.300844|   100| b  |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowMins | 43.116| 45.4255| 67.16770| 60.6315| 92.7745| 108.558|   100|a   |
|1  |colMins | 40.036| 54.2790| 69.48128| 70.6405| 86.6160|  99.704|   100|a   |


|   |expr    |       min|       lq|     mean|   median|        uq|       max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|2  |rowMins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|1  |colMins | 0.9285648| 1.194902| 1.034445| 1.165079| 0.9336186| 0.9184399|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653440 34.9    1168576 62.5  1168576  62.5
Vcells 1137524  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653434 34.9    1168576 62.5  1168576  62.5
Vcells 1147631  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |colMins         | 0.035417| 0.055050| 0.0687345| 0.0679455| 0.0827660| 0.131655|   100|a    |
|2  |apply+min       | 0.255995| 0.362820| 0.4640936| 0.4421205| 0.5641515| 1.186428|   100| b   |
|4  |lapply+pmin.int | 2.138035| 2.332437| 2.9967666| 2.5410810| 3.6397395| 7.057359|   100|  c  |
|3  |lapply+pmin     | 3.030742| 3.398759| 4.5565610| 4.3515190| 5.2781035| 9.183845|   100|   d |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|2  |apply+min       |  7.228026|  6.590736|  6.751978|  6.506987|  6.816223|  9.011644|   100| b   |
|4  |lapply+pmin.int | 60.367479| 42.369419| 43.599187| 37.398812| 43.976264| 53.604945|   100|  c  |
|3  |lapply+pmin     | 85.573086| 61.739482| 66.292235| 64.044256| 63.771398| 69.756902|   100|   d |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowMins         | 0.041191| 0.0714100| 0.0832664| 0.0806490| 0.1000890| 0.108943|   100|a    |
|2  |apply+min       | 0.253301| 0.4552085| 0.5269566| 0.5321995| 0.5980275| 0.702926|   100| b   |
|4  |lapply+pmin.int | 1.956721| 2.2410095| 3.1847857| 3.4794065| 3.5854610| 7.943909|   100|  c  |
|3  |lapply+pmin     | 2.868677| 3.4287850| 4.7478677| 5.0555995| 5.2024595| 9.439454|   100|   d |


|   |expr            |       min|        lq|      mean|   median|        uq|       max| neval|cld  |
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:----|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a    |
|2  |apply+min       |  6.149426|  6.374576|  6.328559|  6.59896|  5.974957|  6.452236|   100| b   |
|4  |lapply+pmin.int | 47.503605| 31.382292| 38.248131| 43.14259| 35.822728| 72.918031|   100|  c  |
|3  |lapply+pmin     | 69.643296| 48.015474| 57.020183| 62.68645| 51.978334| 86.645806|   100|   d |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|    lq|     mean|  median|      uq|     max| neval|cld |
|:-------|------:|-----:|--------:|-------:|-------:|-------:|-----:|:---|
|colMins | 35.417| 55.05| 68.73446| 67.9455|  82.766| 131.655|   100|a   |
|rowMins | 41.191| 71.41| 83.26644| 80.6490| 100.089| 108.943|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMins | 1.163029| 1.297184| 1.211422| 1.186966| 1.209301| 0.8274885|   100| b  |
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653482 34.9    1168576 62.5  1168576  62.5
Vcells 1137554  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653476 34.9    1168576 62.5  1168576  62.5
Vcells 1147661  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         | 0.066213| 0.0856535| 0.0981641| 0.0966245| 0.1158720| 0.198253|   100|a   |
|4  |lapply+pmin.int | 0.280632| 0.3077715| 0.4519560| 0.4217180| 0.4348060| 4.147879|   100| b  |
|3  |lapply+pmin     | 0.304499| 0.3322160| 0.4447112| 0.4561710| 0.4740715| 3.126981|   100| b  |
|2  |apply+min       | 1.944787| 2.2363905| 3.2700645| 3.6385850| 3.8474225| 8.112518|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|4  |lapply+pmin.int |  4.238322|  3.593216|  4.604084|  4.364504|  3.752468| 20.92215|   100| b  |
|3  |lapply+pmin     |  4.598780|  3.878604|  4.530281|  4.721070|  4.091338| 15.77268|   100| b  |
|2  |apply+min       | 29.371679| 26.109739| 33.312211| 37.656961| 33.204074| 40.92003|   100|  c |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |rowMins         | 0.063903| 0.068138| 0.0922705| 0.0885405| 0.109905| 0.187088|   100|a   |
|4  |lapply+pmin.int | 0.323747| 0.333371| 0.4446727| 0.4294170| 0.490817| 3.197428|   100| b  |
|3  |lapply+pmin     | 0.342995| 0.360318| 0.4807237| 0.4960145| 0.536242| 2.971075|   100| b  |
|2  |apply+min       | 1.965190| 2.206749| 3.2593475| 3.5400365| 3.837221| 7.318743|   100|  c |


|   |expr            |       min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|   100|a   |
|4  |lapply+pmin.int |  5.066225|  4.892586|  4.819227|  4.84995|  4.465830| 17.09050|   100| b  |
|3  |lapply+pmin     |  5.367432|  5.288062|  5.209937|  5.60212|  4.879141| 15.88063|   100| b  |
|2  |apply+min       | 30.752703| 32.386473| 35.323815| 39.98212| 34.913980| 39.11925|   100|  c |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowMins | 63.903| 68.1380| 92.27054| 88.5405| 109.905| 187.088|   100|a   |
|1  |colMins | 66.213| 85.6535| 98.16414| 96.6245| 115.872| 198.253|   100|a   |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMins | 1.036148| 1.257059| 1.063873| 1.091303| 1.054292| 1.059678|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653515 35.0    1168576 62.5  1168576  62.5
Vcells 1138877  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653509 35.0    1168576 62.5  1168576  62.5
Vcells 1238984  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|     mean|   median|        uq|       max| neval|cld |
|:--|:---------------|--------:|---------:|--------:|--------:|---------:|---------:|-----:|:---|
|1  |colMins         | 0.379951| 0.4413505| 0.572127| 0.630555| 0.6900305|   0.75143|   100|a   |
|4  |lapply+pmin.int | 2.983393| 3.4982690| 5.927516| 4.982074| 5.2284445| 105.66252|   100| bc |
|3  |lapply+pmin     | 3.062309| 3.5939300| 4.885808| 4.990350| 5.4214990|  10.45073|   100| b  |
|2  |apply+min       | 3.954632| 5.0860115| 7.367506| 7.124534| 9.0683585|  12.64882|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|4  |lapply+pmin.int |  7.852047|  7.926283| 10.360490|  7.901093|  7.577121| 140.61525|   100| bc |
|3  |lapply+pmin     |  8.059747|  8.143029|  8.539727|  7.914219|  7.856898|  13.90779|   100| b  |
|2  |apply+min       | 10.408268| 11.523747| 12.877395| 11.298830| 13.141968|  16.83299|   100|  c |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|        max| neval|cld |
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|----------:|-----:|:---|
|1  |rowMins         | 0.414596| 0.475034| 0.6025807| 0.637292|  0.691571|   1.383910|   100|a   |
|4  |lapply+pmin.int | 3.168171| 3.260368| 4.6457510| 4.341895|  4.832519|  11.319953|   100| b  |
|3  |lapply+pmin     | 3.320613| 3.479984| 4.6821254| 4.564399|  4.935880|   9.283163|   100| b  |
|2  |apply+min       | 4.709527| 6.684147| 9.7032209| 8.458784| 10.239774| 115.795658|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|4  |lapply+pmin.int |  7.641586|  6.863440|  7.709757|  6.813039|  6.987741|  8.179689|   100| b  |
|3  |lapply+pmin     |  8.009274|  7.325758|  7.770121|  7.162178|  7.137199|  6.707924|   100| b  |
|2  |apply+min       | 11.359316| 14.070882| 16.102773| 13.273011| 14.806540| 83.672824|   100|  c |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:-------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colMins | 379.951| 441.3505| 572.1270| 630.555| 690.0305|  751.43|   100|a   |
|rowMins | 414.596| 475.0340| 602.5807| 637.292| 691.5710| 1383.91|   100|a   |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMins | 1.091183| 1.076319| 1.053229| 1.010684| 1.002233| 1.841702|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653550 35.0    1168576 62.5  1168576  62.5
Vcells 1138900  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  653544 35.0    1168576 62.5  1168576  62.5
Vcells 1239007  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colMins         | 0.334141| 0.3963115| 0.5343708| 0.5939845| 0.6478785|   0.80263|   100|a   |
|2  |apply+min       | 2.273924| 3.4919175| 4.8848112| 4.1994620| 5.8855605|  10.03536|   100| b  |
|4  |lapply+pmin.int | 4.876597| 5.4921375| 8.8153863| 7.8775040| 8.1621775| 123.05358|   100|  c |
|3  |lapply+pmin     | 5.831282| 6.3538565| 8.5686694| 8.5563705| 9.7218175|  15.87434|   100|  c |


|   |expr            |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|2  |apply+min       |  6.805283|  8.811043|  9.141238|  7.069986|  9.084358|  12.50310|   100| b  |
|4  |lapply+pmin.int | 14.594429| 13.858133| 16.496758| 13.262137| 12.598315| 153.31296|   100|  c |
|3  |lapply+pmin     | 17.451561| 16.032481| 16.035062| 14.405040| 15.005618|  19.77791|   100|  c |
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|        max| neval|cld |
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|----------:|-----:|:---|
|1  |rowMins         | 0.356853| 0.4145965| 0.4998289| 0.428262| 0.637677|   0.707546|   100|a   |
|2  |apply+min       | 2.400573| 3.1033065| 6.1357803| 4.438711| 6.715713| 104.701289|   100| b  |
|4  |lapply+pmin.int | 4.707217| 5.0659940| 6.4111263| 5.407447| 7.758361|  12.794712|   100| b  |
|3  |lapply+pmin     | 5.663826| 6.0416595| 7.6043639| 6.343463| 9.272577|  14.313355|   100| b  |


|   |expr            |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowMins         |  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|   1.00000|   100|a   |
|2  |apply+min       |  6.727064|  7.485125| 12.27576| 10.36448| 10.53153| 147.97807|   100| b  |
|4  |lapply+pmin.int | 13.190913| 12.219095| 12.82664| 12.62649| 12.16660|  18.08322|   100| b  |
|3  |lapply+pmin     | 15.871594| 14.572384| 15.21393| 14.81211| 14.54118|  20.22958|   100| b  |
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowMins | 356.853| 414.5965| 499.8289| 428.2620| 637.6770| 707.546|   100|a   |
|1  |colMins | 334.141| 396.3115| 534.3708| 593.9845| 647.8785| 802.630|   100|a   |


|   |expr    |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMins | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMins | 0.9363547| 0.9558969| 1.069108| 1.386965| 1.015998| 1.134386|   100|a   |
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
Total processing time was 59.77 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:20:21 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



