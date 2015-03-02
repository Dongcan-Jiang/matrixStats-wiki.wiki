





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks

This report benchmark the performance of colQuantiles() and rowQuantiles() against alternative methods.

## Alternative methods

* apply() + quantile()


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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802195 42.9    1442291 77.1  1442291  77.1
Vcells 1279405  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  800630 42.8    1442291 77.1  1442291  77.1
Vcells 1273990  9.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles   | 0.576662| 0.723329| 0.8859607| 0.904065| 1.018589| 1.534042|   100|a   |
|apply+quantile | 2.026783| 2.186346| 2.7277454| 2.814014| 3.116202| 6.063409|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|apply+quantile | 3.514681| 3.022617| 3.078856| 3.112623| 3.059332| 3.95257|   100| b  |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 0.587441| 0.7196715| 0.9247409| 1.000304| 1.103664| 1.388529|   100|a   |
|apply+quantile | 2.050650| 2.2827775| 2.7975491| 2.877531| 3.129868| 5.865543|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 3.490819| 3.171972| 3.025225| 2.876658| 2.835888| 4.224286|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x10,benchmark.png)
![](figures/rowQuantiles,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles | 576.662| 723.3290| 885.9607|  904.065| 1018.589| 1534.042|   100|a   |
|rowQuantiles | 587.441| 719.6715| 924.7409| 1000.303| 1103.664| 1388.529|   100|a   |


|expr         |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:------------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|colQuantiles | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowQuantiles | 1.018692| 0.9949435| 1.043772| 1.106451| 1.083522| 0.9051441|   100|a   |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801296 42.8    1442291 77.1  1442291  77.1
Vcells 1276092  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801290 42.8    1442291 77.1  1442291  77.1
Vcells 1286135  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colQuantiles   |  4.55516|  6.381381|  7.201772|  7.219811|  7.456365| 20.58387|   100|a   |
|apply+quantile | 22.40662| 29.344263| 31.033791| 30.782450| 32.099185| 39.17598|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 4.918954| 4.598419| 4.309189| 4.263609| 4.304938| 1.903237|   100| b  |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowQuantiles   |  4.516279|  4.753411|  5.822024|  5.062144|  6.627943| 11.93665|   100|a   |
|apply+quantile | 21.273321| 22.483231| 25.436773| 24.986586| 27.369834| 37.72779|   100| b  |


|expr           |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 4.710365| 4.729915| 4.36906| 4.935968| 4.129461| 3.160668|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x100,benchmark.png)
![](figures/rowQuantiles,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 4.516279| 4.753411| 5.822024| 5.062144| 6.627943| 11.93665|   100|a   |
|1  |colQuantiles | 4.555160| 6.381381| 7.201772| 7.219811| 7.456365| 20.58387|   100| b  |


|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colQuantiles | 1.008609| 1.342485| 1.236988| 1.426236| 1.124989| 1.724426|   100| b  |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801322 42.8    1442291 77.1  1442291  77.1
Vcells 1276309  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801325 42.8    1442291 77.1  1442291  77.1
Vcells 1286367  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colQuantiles   | 2.306644| 3.180105| 3.794006| 3.455924| 3.740790|  8.717281|   100|a   |
|apply+quantile | 3.066543| 4.175211| 4.782656| 4.625799| 4.857156| 13.126158|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 1.329439| 1.312916| 1.260582| 1.338513| 1.298431| 1.505763|   100| b  |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowQuantiles   | 2.288936| 3.281925| 3.701186| 3.392215| 3.560055|  8.831228|   100|a   |
|apply+quantile | 3.171251| 4.383856| 4.759289| 4.534372| 4.753026| 10.836066|   100| b  |


|expr           |      min|       lq|     mean| median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 1.385469| 1.335757| 1.285882| 1.3367| 1.335099| 1.227017|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x10,benchmark.png)
![](figures/rowQuantiles,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 2.288936| 3.281925| 3.701186| 3.392215| 3.560055| 8.831228|   100|a   |
|1  |colQuantiles | 2.306644| 3.180105| 3.794006| 3.455924| 3.740790| 8.717281|   100|a   |


|   |expr         |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowQuantiles | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colQuantiles | 1.007736| 0.9689755| 1.025079| 1.018781| 1.050768| 0.9870973|   100|a   |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801369 42.8    1442291 77.1  1442291  77.1
Vcells 1277008  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801363 42.8    1442291 77.1  1442291  77.1
Vcells 1287051  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colQuantiles   |  23.97377|  26.95813|  33.73277|  31.39337|  37.01659| 166.4544|   100|a   |
|apply+quantile | 206.03000| 224.68216| 244.36094| 233.09745| 254.47875| 341.8910|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 8.593975| 8.334487| 7.244023| 7.425053| 6.874722| 2.053962|   100| b  |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowQuantiles   |  22.51788|  25.44872|  30.82132|  29.58197|  35.25735|  47.95139|   100|a   |
|apply+quantile | 196.51894| 215.90137| 237.87407| 235.16426| 250.16187| 350.98244|   100| b  |


|expr           |      min|      lq|     mean|  median|       uq|      max| neval|cld |
|:--------------|--------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 8.727241| 8.48378| 7.717841| 7.94958| 7.095312| 7.319546|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x1000,benchmark.png)
![](figures/rowQuantiles,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowQuantiles | 22.51788| 25.44872| 30.82132| 29.58197| 35.25735|  47.95139|   100|a   |
|1  |colQuantiles | 23.97377| 26.95813| 33.73277| 31.39337| 37.01659| 166.45443|   100|a   |


|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colQuantiles | 1.064655| 1.059312| 1.094462| 1.061233| 1.049897| 3.471316|   100|a   |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801404 42.8    1442291 77.1  1442291  77.1
Vcells 1277412  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801398 42.8    1442291 77.1  1442291  77.1
Vcells 1377455 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colQuantiles   |  41.47724|  57.00454|  74.01772|  63.68908|  72.47391| 236.5811|   100|a   |
|apply+quantile | 217.01003| 249.30189| 269.96961| 263.59619| 284.41295| 403.9086|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 5.232027| 4.373369| 3.647365| 4.138797| 3.924349| 1.707273|   100| b  |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowQuantiles   |  46.39002|  54.76527|  76.03172|  61.29736|  69.45742| 219.7340|   100|a   |
|apply+quantile | 230.64163| 243.38264| 262.68894| 252.81940| 267.72597| 441.2618|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 4.971794| 4.444106| 3.454992| 4.124475| 3.854534| 2.008164|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x1000,benchmark.png)
![](figures/rowQuantiles,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 46.39002| 54.76527| 76.03172| 61.29736| 69.45742| 219.7340|   100|a   |
|1  |colQuantiles | 41.47724| 57.00454| 74.01772| 63.68908| 72.47391| 236.5811|   100|a   |


|   |expr         |       min|       lq|      mean|   median|      uq|      max| neval|cld |
|:--|:------------|---------:|--------:|---------:|--------:|-------:|--------:|-----:|:---|
|2  |rowQuantiles | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |colQuantiles | 0.8940983| 1.040889| 0.9735111| 1.039018| 1.04343| 1.076671|   100|a   |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801441 42.9    1442291 77.1  1442291  77.1
Vcells 1277975  9.8    2742208 21.0 42431529 323.8
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801435 42.9    1442291 77.1  1442291  77.1
Vcells 1378018 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colQuantiles   | 20.40564| 26.29139| 39.41393| 29.76579| 34.58868| 175.50931|   100|a   |
|apply+quantile | 30.37478| 35.25253| 39.56422| 38.26730| 43.74500|  51.60576|   100|a   |


|expr           |      min|      lq|     mean|   median|      uq|       max| neval|cld |
|:--------------|--------:|-------:|--------:|--------:|-------:|---------:|-----:|:---|
|colQuantiles   | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|apply+quantile | 1.488549| 1.34084| 1.003813| 1.285614| 1.26472| 0.2940343|   100|a   |
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 21.36070| 27.29207| 36.13616| 29.58293| 33.15839| 160.9538|   100|a   |
|apply+quantile | 31.27173| 36.26554| 43.96938| 39.72839| 42.96374| 179.0852|   100| b  |


|expr           |      min|       lq|    mean|  median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|-------:|-------:|--------:|--------:|-----:|:---|
|rowQuantiles   | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|   100|a   |
|apply+quantile | 1.463984| 1.328794| 1.21677| 1.34295| 1.295713| 1.112649|   100| b  |
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x100,benchmark.png)
![](figures/rowQuantiles,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 21.36070| 27.29207| 36.13616| 29.58293| 33.15839| 160.9538|   100|a   |
|1  |colQuantiles | 20.40564| 26.29139| 39.41393| 29.76579| 34.58868| 175.5093|   100|a   |


|   |expr         |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowQuantiles | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colQuantiles | 0.9552885| 0.9633341| 1.090706| 1.006181| 1.043135| 1.090433|   100|a   |
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         BiocGenerics_0.13.6 splines_3.2.0      
 [4] MASS_7.3-39         munsell_0.4.2       lattice_0.20-30    
 [7] colorspace_1.2-4    R.cache_0.11.1-9000 multcomp_1.3-9     
[10] stringr_0.6.2       plyr_1.8.1          tools_3.2.0        
[13] parallel_3.2.0      grid_3.2.0          Biobase_2.27.2     
[16] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[19] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[22] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[25] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[28] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[31] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 2.75 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colQuantiles')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:28:32 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



