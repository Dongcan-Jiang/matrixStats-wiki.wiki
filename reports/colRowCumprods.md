





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks

This report benchmark the performance of colCumprods() and rowCumprods() against alternative methods.

## Alternative methods

* apply() + cumprod()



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648621 34.7    1168576 62.5  1168576  62.5
Vcells 1009201  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648021 34.7    1168576 62.5  1168576  62.5
Vcells 1007619  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.001925| 0.003081| 0.0054481| 0.004428| 0.005390| 0.130886|   100|a   |
|apply+cumprod | 0.070062| 0.071988| 0.0747090| 0.073142| 0.074682| 0.187474|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumprod | 36.39584| 23.36514| 13.71292| 16.51807| 13.85566| 1.432346|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   | 0.002310| 0.003465| 0.0059062| 0.005390| 0.006160| 0.093545|   100|a   |
|apply+cumprod | 0.068523| 0.071987| 0.0798211| 0.073142| 0.075067| 0.189013|   100| b  |


|expr          |      min|       lq|    mean|   median|      uq|      max| neval|cld |
|:-------------|--------:|--------:|-------:|--------:|-------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.0000| 1.000000|   100|a   |
|apply+cumprod | 29.66364| 20.77547| 13.5148| 13.56994| 12.1862| 2.020557|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|    lq|    mean| median|   uq|     max| neval|cld |
|:-----------|-----:|-----:|-------:|------:|----:|-------:|-----:|:---|
|colCumprods | 1.925| 3.081| 5.44807|  4.428| 5.39| 130.886|   100|a   |
|rowCumprods | 2.310| 3.465| 5.90620|  5.390| 6.16|  93.545|   100|a   |


|expr        | min|       lq|    mean|   median|       uq|       max| neval|cld |
|:-----------|---:|--------:|-------:|--------:|--------:|---------:|-----:|:---|
|colCumprods | 1.0| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCumprods | 1.2| 1.124635| 1.08409| 1.217254| 1.142857| 0.7147059|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648115 34.7    1168576 62.5  1168576  62.5
Vcells 1008702  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648109 34.7    1168576 62.5  1168576  62.5
Vcells 1013745  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumprods   | 0.021559| 0.024638| 0.0679569| 0.0277180| 0.0290655| 3.855698|   100|a   |
|apply+cumprod | 0.499286| 0.541246| 0.6618213| 0.5712725| 0.6063030| 4.625991|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.00000|   100|a   |
|apply+cumprod | 23.15905| 21.96794| 9.738839| 20.61016| 20.85989| 1.19978|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.035416| 0.0367640| 0.0416722| 0.040036| 0.0427305| 0.087770|   100|a   |
|apply+cumprod | 0.495821| 0.5179565| 0.6680653| 0.551640| 0.5724275| 4.567863|   100| b  |


|expr          |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 13.99992| 14.08869| 16.03145| 13.7786| 13.39623| 52.04356|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |    min|     lq|     mean| median|      uq|      max| neval|cld |
|:-----------|------:|------:|--------:|------:|-------:|--------:|-----:|:---|
|colCumprods | 21.559| 24.638| 67.95690| 27.718| 29.0655| 3855.698|   100|a   |
|rowCumprods | 35.416| 36.764| 41.67218| 40.036| 42.7305|   87.770|   100|a   |


|expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCumprods | 1.642748| 1.492167| 0.6132148| 1.444404| 1.470145| 0.0227637|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648150 34.7    1168576 62.5  1168576  62.5
Vcells 1008932  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648144 34.7    1168576 62.5  1168576  62.5
Vcells 1013975  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumprods   | 0.021943| 0.0269480| 0.0411564| 0.044848| 0.0513925| 0.085076|   100|a   |
|apply+cumprod | 0.405742| 0.5025585| 0.6943113| 0.655385| 0.6852185| 3.871481|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 18.49073| 18.64919| 16.87009| 14.61347| 13.33304| 45.50615|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.038881| 0.0411910| 0.0520737| 0.0458110| 0.0658280| 0.096625|   100|a   |
|apply+cumprod | 0.403048| 0.4117085| 0.5709761| 0.4798455| 0.6124625| 2.924881|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|  1.00000|   100|a   |
|apply+cumprod | 10.36619| 9.995108| 10.96476| 10.47446| 9.303982| 30.27044|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |    min|     lq|     mean| median|      uq|    max| neval|cld |
|:-----------|------:|------:|--------:|------:|-------:|------:|-----:|:---|
|colCumprods | 21.943| 26.948| 41.15636| 44.848| 51.3925| 85.076|   100|a   |
|rowCumprods | 38.881| 41.191| 52.07372| 45.811| 65.8280| 96.625|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumprods | 1.771909| 1.528536| 1.265265| 1.021473| 1.280887| 1.135749|   100| b  |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648188 34.7    1168576 62.5  1168576  62.5
Vcells 1009523  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648182 34.7    1168576 62.5  1168576  62.5
Vcells 1014566  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.033107| 0.033877| 0.0422459| 0.038689| 0.048698| 0.072757|   100|a   |
|apply+cumprod | 1.766940| 1.851628| 2.0853691| 1.922268| 2.000221| 4.954357|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 53.37059| 54.65739| 49.36267| 49.68513| 41.07399| 68.09458|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.033877| 0.035609| 0.0441551| 0.040036| 0.0517775| 0.084306|   100|a   |
|apply+cumprod | 1.688023| 1.860291| 2.2315400| 1.943633| 2.1330300| 7.373022|   100| b  |


|expr          |    min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 49.828| 52.24216| 50.53865| 48.54713| 41.19608| 87.45548|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |    min|     lq|     mean| median|      uq|    max| neval|cld |
|:-----------|------:|------:|--------:|------:|-------:|------:|-----:|:---|
|colCumprods | 33.107| 33.877| 42.24587| 38.689| 48.6980| 72.757|   100|a   |
|rowCumprods | 33.877| 35.609| 44.15512| 40.036| 51.7775| 84.306|   100|a   |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumprods | 1.023258| 1.051126| 1.045194| 1.034816| 1.063237| 1.158734|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648223 34.7    1168576 62.5  1168576  62.5
Vcells 1009908  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648217 34.7    1168576 62.5  1168576  62.5
Vcells 1059951  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|---------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.201332| 0.218847| 1.376253| 0.2400195| 0.282557|  92.5583|   100|a   |
|apply+cumprod | 4.651013| 5.494255| 8.190175| 6.8254250| 8.846818| 104.1304|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumprod | 23.10121| 25.10546| 5.951067| 28.43696| 31.30985| 1.125025|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|       mean|   median|        uq|        max| neval|cld |
|:-------------|--------:|--------:|----------:|--------:|---------:|----------:|-----:|:---|
|rowCumprods   | 0.338761| 0.373791|  0.5299861| 0.405550|  0.433844|   6.133856|   100|a   |
|apply+cumprod | 5.186099| 6.658163| 10.7837516| 8.898979| 10.055765| 122.201290|   100| b  |


|expr          |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|   100|a   |
|apply+cumprod | 15.30902| 17.81253| 20.34723| 21.94299| 23.1783| 19.92243|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|      lq|      mean|   median|      uq|       max| neval|cld |
|:-----------|-------:|-------:|---------:|--------:|-------:|---------:|-----:|:---|
|colCumprods | 201.332| 218.847| 1376.2533| 240.0195| 282.557| 92558.304|   100|a   |
|rowCumprods | 338.761| 373.791|  529.9861| 405.5500| 433.844|  6133.856|   100|a   |


|expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCumprods | 1.682599| 1.708001| 0.3850935| 1.689654| 1.535421| 0.0662702|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648260 34.7    1168576 62.5  1168576  62.5
Vcells 1010436  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648254 34.7    1168576 62.5  1168576  62.5
Vcells 1060479  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|        max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|----------:|-----:|:---|
|colCumprods   | 0.190168| 0.209223| 0.3712774| 0.245024| 0.267544|   2.980699|   100|a   |
|apply+cumprod | 3.457656| 4.111501| 6.4192411| 4.970140| 6.669518| 100.210801|   100| b  |


|expr          |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:-------------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.0000|   100|a   |
|apply+cumprod | 18.18211| 19.65128| 17.28961| 20.2843| 24.92868| 33.6199|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.342225| 0.3707115| 0.5184414| 0.3795655| 0.4115165|  3.50770|   100|a   |
|apply+cumprod | 3.498846| 3.8857250| 7.0938611| 5.7388935| 6.4666480| 94.32755|   100| b  |


|expr          |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 10.22382| 10.4818| 13.68305| 15.11964| 15.71419| 26.89157|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods | 190.168| 209.2230| 371.2774| 245.0240| 267.5440| 2980.699|   100|a   |
|rowCumprods | 342.225| 370.7115| 518.4414| 379.5655| 411.5165| 3507.700|   100|a   |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumprods | 1.799593| 1.771849| 1.396372| 1.549095| 1.538126| 1.176805|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648303 34.7    1168576 62.5  1168576  62.5
Vcells 1126792  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648288 34.7    1168576 62.5  1168576  62.5
Vcells 1126920  8.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.001925| 0.0030805| 0.0050092| 0.0046205| 0.005775| 0.020404|   100|a   |
|apply+cumprod | 0.068907| 0.0712175| 0.0865655| 0.0739120| 0.100666| 0.224044|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cumprod | 35.79584| 23.11881| 17.28133| 15.99654| 17.43134| 10.9804|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.001926| 0.0046200| 0.0065644| 0.005775| 0.0092400| 0.026947|   100|a   |
|apply+cumprod | 0.067367| 0.0739125| 0.1072068| 0.115872| 0.1245335| 0.328752|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 34.97767| 15.99838| 16.33142| 20.06442| 13.47765| 12.19995|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|     lq|    mean| median|    uq|    max| neval|cld |
|:-----------|-----:|------:|-------:|------:|-----:|------:|-----:|:---|
|colCumprods | 1.925| 3.0805| 5.00919| 4.6205| 5.775| 20.404|   100|a   |
|rowCumprods | 1.926| 4.6200| 6.56445| 5.7750| 9.240| 26.947|   100| b  |


|expr        |     min|       lq|     mean|   median|  uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|---:|--------:|-----:|:---|
|colCumprods | 1.00000| 1.000000| 1.000000| 1.000000| 1.0| 1.000000|   100|a   |
|rowCumprods | 1.00052| 1.499756| 1.310481| 1.249865| 1.6| 1.320672|   100| b  |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648331 34.7    1168576 62.5  1168576  62.5
Vcells 1126803  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648325 34.7    1168576 62.5  1168576  62.5
Vcells 1136846  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumprods   | 0.019633| 0.0215580| 0.0321792| 0.0273325| 0.0375345| 0.083921|   100|a   |
|apply+cumprod | 0.517764| 0.5720425| 0.8991300| 0.6447985| 0.9096470| 5.218436|   100| b  |


|expr          |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 26.37213| 26.53505| 27.9413| 23.59091| 24.23496| 62.18272|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumprods   | 0.016939| 0.0188630| 0.0557615| 0.0217505| 0.0246380| 3.145074|   100|a   |
|apply+cumprod | 0.479269| 0.5142995| 0.6612477| 0.5366270| 0.5941775| 4.269139|   100| b  |


|expr          |      min|       lq|    mean|   median|      uq|      max| neval|cld |
|:-------------|--------:|--------:|-------:|--------:|-------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.0000| 1.000000|   100|a   |
|apply+cumprod | 28.29382| 27.26499| 11.8585| 24.67194| 24.1163| 1.357405|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|      max| neval|cld |
|:--|:-----------|------:|------:|--------:|-------:|-------:|--------:|-----:|:---|
|2  |rowCumprods | 16.939| 18.863| 55.76150| 21.7505| 24.6380| 3145.074|   100|a   |
|1  |colCumprods | 19.633| 21.558| 32.17924| 27.3325| 37.5345|   83.921|   100|a   |


|   |expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCumprods | 1.159041| 1.142872| 0.5770871| 1.256638| 1.523439| 0.0266833|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648366 34.7    1168576 62.5  1168576  62.5
Vcells 1127612  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648360 34.7    1168576 62.5  1168576  62.5
Vcells 1137655  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.038496| 0.039651| 0.0668674| 0.0423460| 0.045426| 2.373627|   100|a   |
|apply+cumprod | 0.531622| 0.539514| 0.6755526| 0.5475985| 0.612655| 3.978114|   100| b  |


|expr          |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumprod | 13.8098| 13.60657| 10.10286| 12.93153| 13.48688| 1.675964|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCumprods   | 0.044655| 0.051007| 0.0620978| 0.0604380| 0.063518| 0.331061|   100|a   |
|apply+cumprod | 0.534317| 0.555874| 0.8639143| 0.8085965| 0.836121| 4.044711|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 11.96545| 10.89799| 13.91215| 13.37894| 13.16353| 12.21742|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |    min|     lq|     mean| median|     uq|      max| neval|cld |
|:-----------|------:|------:|--------:|------:|------:|--------:|-----:|:---|
|colCumprods | 38.496| 39.651| 66.86745| 42.346| 45.426| 2373.627|   100|a   |
|rowCumprods | 44.655| 51.007| 62.09784| 60.438| 63.518|  331.061|   100|a   |


|expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCumprods | 1.159991| 1.286399| 0.9286707| 1.427242| 1.398274| 0.1394747|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648404 34.7    1168576 62.5  1168576  62.5
Vcells 1128583  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648398 34.7    1168576 62.5  1168576  62.5
Vcells 1138626  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   | 0.018479| 0.020018| 0.0261817| 0.022521| 0.031182| 0.077376|   100|a   |
|apply+cumprod | 1.603334| 1.709388| 1.8845117| 1.753465| 1.822373| 4.127476|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cumprod | 86.76519| 85.39257| 71.97826| 77.85913| 58.44311| 53.3431|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCumprods   | 0.016938| 0.018478| 0.0238373| 0.0215585| 0.026948| 0.054279|   100|a   |
|apply+cumprod | 1.671471| 1.723246| 1.8869100| 1.7736755| 1.836231| 4.049331|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 98.68172| 93.25936| 79.15784| 82.27268| 68.13979| 74.60217|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|     uq|    max| neval|cld |
|:--|:-----------|------:|------:|--------:|-------:|------:|------:|-----:|:---|
|2  |rowCumprods | 16.938| 18.478| 23.83731| 21.5585| 26.948| 54.279|   100|a   |
|1  |colCumprods | 18.479| 20.018| 26.18168| 22.5210| 31.182| 77.376|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colCumprods | 1.090979| 1.083342| 1.098349| 1.044646| 1.157117| 1.425524|   100| b  |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648430 34.7    1168576 62.5  1168576  62.5
Vcells 1128591  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648433 34.7    1168576 62.5  1168576  62.5
Vcells 1228649  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|---------:|---------:|--------:|-----:|:---|
|colCumprods   | 0.159757| 0.176117| 1.558756| 0.2737035| 0.3241325| 86.45833|   100|a   |
|apply+cumprod | 4.557854| 5.313519| 7.065914| 7.6251665| 8.3253980| 12.23653|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumprod | 28.52992| 30.17039| 4.533046| 27.85922| 25.68517| 0.141531|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCumprods   | 0.154368| 0.1761175|  1.553821| 0.2894865|  0.323555|  87.01689|   100|a   |
|apply+cumprod | 4.630225| 6.9593890| 10.400807| 8.3767890| 10.074820| 104.98153|   100| b  |


|expr          |      min|      lq|     mean|   median|       uq|     max| neval|cld |
|:-------------|--------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|rowCumprods   |  1.00000|  1.0000| 1.000000|  1.00000|  1.00000| 1.00000|   100|a   |
|apply+cumprod | 29.99472| 39.5156| 6.693697| 28.93672| 31.13789| 1.20645|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods | 159.757| 176.1170| 1558.756| 273.7035| 324.1325| 86458.32|   100|a   |
|rowCumprods | 154.368| 176.1175| 1553.821| 289.4865| 323.5550| 87016.89|   100|a   |


|expr        |       min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|---------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumprods | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|rowCumprods | 0.9662675| 1.000003| 0.9968339| 1.057665| 0.9982183| 1.006461|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648476 34.7    1168576 62.5  1168576  62.5
Vcells 1129774  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648470 34.7    1168576 62.5  1168576  62.5
Vcells 1229817  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|        max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|--------:|----------:|-----:|:---|
|colCumprods   | 0.348769| 0.390537| 0.6516739| 0.4625225| 0.545865|   3.531953|   100|a   |
|apply+cumprod | 4.648319| 6.034344| 9.2029963| 7.4532845| 8.331364| 105.701013|   100| b  |


|expr          |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumprods   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 13.32779| 15.4514| 14.12209| 16.11443| 15.26268| 29.92707|   100| b  |
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|rowCumprods   | 0.335680| 0.4111315| 0.6126012| 0.4833105| 0.526233|  3.381436|   100|a   |
|apply+cumprod | 4.967445| 6.8812430| 9.4621782| 7.6990780| 8.693221| 95.631775|   100| b  |


|expr          |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumprod | 14.79816| 16.73733| 15.4459| 15.92988| 16.51972| 28.28141|   100| b  |
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colCumprods | 348.769| 390.5370| 651.6739| 462.5225| 545.865| 3531.953|   100|a   |
|rowCumprods | 335.680| 411.1315| 612.6011| 483.3105| 526.233| 3381.436|   100|a   |


|expr        |       min|       lq|      mean|   median|        uq|       max| neval|cld |
|:-----------|---------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colCumprods | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowCumprods | 0.9624709| 1.052734| 0.9400424| 1.044945| 0.9640351| 0.9573842|   100|a   |
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
Total processing time was 35 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumprods')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:11:00 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



