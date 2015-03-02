





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks

This report benchmark the performance of colCumsums() and rowCumsums() against alternative methods.

## Alternative methods

* apply() + cumsum()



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
Ncells  650269 34.8    1168576 62.5  1168576  62.5
Vcells 1012905  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648586 34.7    1168576 62.5  1168576  62.5
Vcells 1007903  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   | 0.004235| 0.0057750| 0.0098750| 0.008085| 0.010010| 0.172075|   100|a   |
|apply+cumsum | 0.108558| 0.1237635| 0.1286795| 0.127035| 0.130308| 0.318358|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 25.63353| 21.43091| 13.03079| 15.71243| 13.01778| 1.850112|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|rowCumsums   | 0.002311| 0.003465| 0.005937| 0.005005| 0.0057750| 0.121262|   100|a   |
|apply+cumsum | 0.067368| 0.070832| 0.077519| 0.071988| 0.0744895| 0.294875|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 29.15102| 20.44214| 13.05702| 14.38322| 12.89861| 2.431718|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x10,benchmark.png)
![](figures/rowCumsums,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|     uq|     max| neval|cld |
|:--|:----------|-----:|-----:|-------:|------:|------:|-------:|-----:|:---|
|2  |rowCumsums | 2.311| 3.465| 5.93696|  5.005|  5.775| 121.262|   100|a   |
|1  |colCumsums | 4.235| 5.775| 9.87503|  8.085| 10.010| 172.075|   100|a   |


|   |expr       |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowCumsums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colCumsums | 1.83254| 1.666667| 1.663314| 1.615385| 1.733333| 1.419035|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648680 34.7    1168576 62.5  1168576  62.5
Vcells 1008986  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648674 34.7    1168576 62.5  1168576  62.5
Vcells 1014029  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.026947| 0.0273330| 0.0311244| 0.030412| 0.0315670| 0.080457|   100|a   |
|apply+cumsum | 0.510835| 0.5289275| 0.6579180| 0.584361| 0.5899425| 4.755335|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 18.95703| 19.35124| 21.13831| 19.21482| 18.68858| 59.10406|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCumsums   | 0.035031| 0.0373420| 0.0490094| 0.0444635| 0.058899| 0.093545|   100|a   |
|apply+cumsum | 0.511219| 0.5841685| 0.8462180| 0.8024380| 0.938519| 6.285527|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 14.59333| 15.64374| 17.26643| 18.04712| 15.93438| 67.19255|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x100,benchmark.png)
![](figures/rowCumsums,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|     lq|     mean|  median|     uq|    max| neval|cld |
|:----------|------:|------:|--------:|-------:|------:|------:|-----:|:---|
|colCumsums | 26.947| 27.333| 31.12444| 30.4120| 31.567| 80.457|   100|a   |
|rowCumsums | 35.031| 37.342| 49.00943| 44.4635| 58.899| 93.545|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumsums | 1.299996| 1.366187| 1.574628| 1.462038| 1.865841| 1.162671|   100| b  |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648715 34.7    1168576 62.5  1168576  62.5
Vcells 1009232  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648709 34.7    1168576 62.5  1168576  62.5
Vcells 1014275  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.025023| 0.026178| 0.0298965| 0.0292570| 0.0300270| 0.077762|   100|a   |
|apply+cumsum | 0.379180| 0.383030| 0.4753997| 0.3893825| 0.4561715| 3.940004|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 15.15326| 14.63175| 15.90154| 13.30904| 15.19204| 50.66747|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   | 0.046195| 0.047735| 0.0543641| 0.050815| 0.052354| 0.118566|   100|a   |
|apply+cumsum | 0.379181| 0.383030| 0.4989821| 0.395349| 0.465795| 2.948748|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|rowCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|   100|a   |
|apply+cumsum | 8.208269| 8.024091| 9.178528| 7.780163| 8.897028| 24.8701|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x10,benchmark.png)
![](figures/rowCumsums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|     lq|     mean| median|     uq|     max| neval|cld |
|:----------|------:|------:|--------:|------:|------:|-------:|-----:|:---|
|colCumsums | 25.023| 26.178| 29.89646| 29.257| 30.027|  77.762|   100|a   |
|rowCumsums | 46.195| 47.735| 54.36406| 50.815| 52.354| 118.566|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumsums | 1.846102| 1.823478| 1.818411| 1.736849| 1.743564| 1.524729|   100| b  |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648744 34.7    1168576 62.5  1168576  62.5
Vcells 1009803  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648747 34.7    1168576 62.5  1168576  62.5
Vcells 1014861  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.042345| 0.043308| 0.0537751| 0.052740| 0.0583215| 0.140124|   100|a   |
|apply+cumsum | 1.757700| 1.847395| 2.3957266| 1.949215| 3.2682595| 4.131710|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cumsum | 41.50903| 42.65712| 44.55084| 36.95895| 56.03867| 29.4861|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumsums   | 0.033492| 0.035224| 0.0429272| 0.0409985| 0.0456185| 0.075837|   100|a   |
|apply+cumsum | 1.694953| 1.802355| 2.2143017| 1.8756885| 2.0741325| 4.276838|   100| b  |


|expr         |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 50.6077| 51.16837| 51.58273| 45.75017| 45.46692| 56.39514|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x1000,benchmark.png)
![](figures/rowCumsums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:--|:----------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowCumsums | 33.492| 35.224| 42.92719| 40.9985| 45.6185|  75.837|   100|a   |
|1  |colCumsums | 42.345| 43.308| 53.77512| 52.7400| 58.3215| 140.124|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|    max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|------:|-----:|:---|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|   100|a   |
|1  |colCumsums | 1.264332| 1.229503| 1.252705| 1.286388| 1.278462| 1.8477|   100| b  |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648788 34.7    1168576 62.5  1168576  62.5
Vcells 1010211  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648782 34.7    1168576 62.5  1168576  62.5
Vcells 1060254  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.255226| 0.258305| 0.4920566| 0.3004575| 0.4373085|  4.93126|   100|a   |
|apply+cumsum | 4.953587| 5.969480| 7.6577685| 6.7605600| 9.3817115| 13.68627|   100| b  |


|expr         |      min|      lq|     mean|   median|      uq|      max| neval|cld |
|:------------|--------:|-------:|--------:|--------:|-------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.0000|  1.00000|  1.00000|  1.0000| 1.000000|   100|a   |
|apply+cumsum | 19.40863| 23.1102| 15.56278| 22.50089| 21.4533| 2.775409|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|        max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|----------:|-----:|:---|
|rowCumsums   | 0.321437| 0.378026| 0.6630224| 0.451744| 0.5618405|   5.072152|   100|a   |
|apply+cumsum | 5.051365| 6.034923| 9.5122452| 7.187089| 9.7135420| 135.039501|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 15.71495| 15.96431| 14.34679| 15.90965| 17.28879| 26.62371|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x1000,benchmark.png)
![](figures/rowCumsums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|      lq|     mean|   median|       uq|      max| neval|cld |
|:----------|-------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 255.226| 258.305| 492.0566| 300.4575| 437.3085| 4931.260|   100|a   |
|rowCumsums | 321.437| 378.026| 663.0224| 451.7440| 561.8405| 5072.152|   100|a   |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumsums | 1.259421| 1.463487| 1.347451| 1.503521| 1.284769| 1.028571|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648825 34.7    1168576 62.5  1168576  62.5
Vcells 1010699  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648819 34.7    1168576 62.5  1168576  62.5
Vcells 1060742  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.247526| 0.255226| 0.4120864| 0.286022| 0.4781135| 2.881380|   100|a   |
|apply+cumsum | 3.498077| 3.586038| 5.1960811| 4.496646| 6.1767780| 9.626156|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 14.13216| 14.05044| 12.6092| 15.72133| 12.91906| 3.340815|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|rowCumsums   | 0.336451| 0.3816825| 0.7199224| 0.3905365| 0.636907|   4.26067|   100|a   |
|apply+cumsum | 3.574297| 3.7681215| 6.0890739| 4.5445740| 6.160033| 108.46460|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000| 1.000000| 1.000000|  1.00000| 1.000000|  1.00000|   100|a   |
|apply+cumsum | 10.62353| 9.872398| 8.457959| 11.63675| 9.671793| 25.45717|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x100,benchmark.png)
![](figures/rowCumsums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:----------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCumsums | 247.526| 255.2260| 412.0864| 286.0220| 478.1135| 2881.38|   100|a   |
|rowCumsums | 336.451| 381.6825| 719.9224| 390.5365| 636.9070| 4260.67|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCumsums | 1.359255| 1.495469| 1.747018| 1.365407| 1.332125| 1.478691|   100| b  |
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x100,benchmark.png)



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
Ncells  648868 34.7    1168576 62.5  1168576  62.5
Vcells 1127037  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648853 34.7    1168576 62.5  1168576  62.5
Vcells 1127165  8.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.003850| 0.005006| 0.0099905| 0.0078925| 0.0092400| 0.242137|   100|a   |
|apply+cumsum | 0.107018| 0.111253| 0.1251148| 0.1204915| 0.1262655| 0.375716|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000| 1.000000|   100|a   |
|apply+cumsum | 27.79688| 22.22393| 12.52335| 15.26658| 13.6651| 1.551667|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCumsums   | 0.004235| 0.0053910| 0.0078425| 0.007316| 0.0088550| 0.037726|   100|a   |
|apply+cumsum | 0.107018| 0.1104825| 0.1212999| 0.112408| 0.1253035| 0.381876|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 25.26989| 20.49388| 15.46698| 15.36468| 14.15059| 10.12236|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x10,benchmark.png)
![](figures/rowCumsums,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|    uq|     max| neval|cld |
|:--|:----------|-----:|-----:|-------:|------:|-----:|-------:|-----:|:---|
|2  |rowCumsums | 4.235| 5.391| 7.84251| 7.3160| 8.855|  37.726|   100|a   |
|1  |colCumsums | 3.850| 5.006| 9.99052| 7.8925| 9.240| 242.137|   100|a   |


|   |expr       |       min|        lq|     mean| median|       uq|      max| neval|cld |
|:--|:----------|---------:|---------:|--------:|------:|--------:|--------:|-----:|:---|
|2  |rowCumsums | 1.0000000| 1.0000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|1  |colCumsums | 0.9090909| 0.9285847| 1.273893| 1.0788| 1.043478| 6.418306|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648896 34.7    1168576 62.5  1168576  62.5
Vcells 1127048  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648890 34.7    1168576 62.5  1168576  62.5
Vcells 1137091  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.018094| 0.019634| 0.0296077| 0.0269480| 0.0340690| 0.110867|   100|a   |
|apply+cumsum | 0.543556| 0.608420| 0.8893406| 0.6886835| 0.9106095| 4.592115|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 30.04068| 30.98808| 30.03744| 25.55602| 26.72839| 41.42003|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumsums   | 0.018094| 0.019441| 0.0722337| 0.0211730| 0.0338765| 4.504731|   100|a   |
|apply+cumsum | 0.542016| 0.579549| 0.7432659| 0.6263205| 0.6457615| 4.277223|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.0000000|   100|a   |
|apply+cumsum | 29.95557| 29.81066| 10.28974| 29.58109| 19.06223| 0.9494958|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x100,benchmark.png)
![](figures/rowCumsums,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean| median|      uq|      max| neval|cld |
|:--|:----------|------:|------:|--------:|------:|-------:|--------:|-----:|:---|
|2  |rowCumsums | 18.094| 19.441| 72.23370| 21.173| 33.8765| 4504.731|   100|a   |
|1  |colCumsums | 18.094| 19.634| 29.60774| 26.948| 34.0690|  110.867|   100|a   |


|   |expr       | min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:----------|---:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCumsums |   1| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCumsums |   1| 1.009928| 0.4098882| 1.272753| 1.005682| 0.0246112|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648931 34.7    1168576 62.5  1168576  62.5
Vcells 1127856  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648925 34.7    1168576 62.5  1168576  62.5
Vcells 1137899  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.018094| 0.019634| 0.0526973| 0.025215| 0.0327220| 2.570338|   100|a   |
|apply+cumsum | 0.410746| 0.420178| 0.5486372| 0.452899| 0.4962065| 3.096185|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 22.70067| 21.40053| 10.4111| 17.96149| 15.16431| 1.204583|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCumsums   | 0.026562| 0.0317600| 0.0393278| 0.0342620| 0.0390735| 0.260229|   100|a   |
|apply+cumsum | 0.411901| 0.4388485| 0.6851495| 0.6340195| 0.6646235| 4.173671|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 15.50715| 13.81765| 17.4215| 18.50503| 17.00957| 16.03845|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x10,benchmark.png)
![](figures/rowCumsums,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|     lq|     mean| median|      uq|      max| neval|cld |
|:----------|------:|------:|--------:|------:|-------:|--------:|-----:|:---|
|colCumsums | 18.094| 19.634| 52.69733| 25.215| 32.7220| 2570.338|   100|a   |
|rowCumsums | 26.562| 31.760| 39.32782| 34.262| 39.0735|  260.229|   100|a   |


|expr       |   min|       lq|      mean|   median|       uq|       max| neval|cld |
|:----------|-----:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colCumsums | 1.000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCumsums | 1.468| 1.617602| 0.7462963| 1.358794| 1.194105| 0.1012431|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648969 34.7    1168576 62.5  1168576  62.5
Vcells 1128828  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648963 34.7    1168576 62.5  1168576  62.5
Vcells 1138871  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.020789| 0.027910| 0.0522777| 0.0552415| 0.0652505| 0.445778|   100|a   |
|apply+cumsum | 2.065663| 2.715658| 3.4778627| 3.4994240| 3.7892940| 8.179501|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 99.36327| 97.30054| 66.52675| 63.34774| 58.07303| 18.34882|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   | 0.017709| 0.020019| 0.0390853| 0.029450| 0.054857| 0.093160|   100|a   |
|apply+cumsum | 1.960956| 2.121481| 2.7965482| 2.249287| 3.513090| 6.875276|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |   1.0000|   1.0000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 110.7322| 105.9734| 71.54982| 76.37645| 64.04087| 73.80073|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x1000,benchmark.png)
![](figures/rowCumsums,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:--|:----------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowCumsums | 17.709| 20.019| 39.08533| 29.4500| 54.8570|  93.160|   100|a   |
|1  |colCumsums | 20.789| 27.910| 52.27766| 55.2415| 65.2505| 445.778|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colCumsums | 1.173923| 1.394176| 1.337526| 1.875773| 1.189465| 4.785079|   100| b  |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649004 34.7    1168576 62.5  1168576  62.5
Vcells 1128851  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  648998 34.7    1168576 62.5  1168576  62.5
Vcells 1228894  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCumsums   | 0.165916| 0.1984445|  1.680051| 0.2621545|  0.359933| 103.1580|   100|a   |
|apply+cumsum | 5.570284| 7.1693815| 10.162086| 9.1316840| 10.194734| 120.8528|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 33.57292| 36.12789| 6.048677| 34.83321| 28.32398| 1.171531|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|         uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|----------:|--------:|-----:|:---|
|rowCumsums   | 0.170921| 0.2076835|  1.448748| 0.345689|  0.3597405| 101.1201|   100|a   |
|apply+cumsum | 5.813189| 8.2224225| 12.264145| 9.850585| 12.2598190| 115.0015|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cumsum | 34.01097| 39.59112| 8.465342| 28.49551| 34.07962| 1.137277|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x1000,benchmark.png)
![](figures/rowCumsums,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCumsums | 165.916| 198.4445| 1680.051| 262.1545| 359.9330| 103158.0|   100|a   |
|rowCumsums | 170.921| 207.6835| 1448.748| 345.6890| 359.7405| 101120.1|   100|a   |


|expr       |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:----------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowCumsums | 1.030166| 1.046557| 0.8623236| 1.318646| 0.9994652| 0.9802444|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649041 34.7    1168576 62.5  1168576  62.5
Vcells 1130007  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649035 34.7    1168576 62.5  1168576  62.5
Vcells 1230050  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|     mean|   median|        uq|        max| neval|cld |
|:------------|--------:|---------:|--------:|--------:|---------:|----------:|-----:|:---|
|colCumsums   | 0.163606| 0.2053735| 0.524335| 0.340685| 0.3685945|   4.000056|   100|a   |
|apply+cumsum | 3.906512| 5.5841415| 8.880136| 6.488398| 8.1733405| 120.678028|   100| b  |


|expr         |      min|       lq|   mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|------:|--------:|--------:|--------:|-----:|:---|
|colCumsums   |  1.00000|  1.00000|  1.000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 23.87756| 27.19018| 16.936| 19.04515| 22.17434| 30.16908|   100| b  |
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|       mean|   median|       uq|        max| neval|cld |
|:------------|--------:|---------:|----------:|--------:|--------:|----------:|-----:|:---|
|rowCumsums   | 0.167841| 0.2130725|  0.5316453| 0.354544| 0.375523|   3.767544|   100|a   |
|apply+cumsum | 4.000056| 6.1636890| 10.3943438| 7.168611| 8.656073| 112.481975|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cumsum | 23.83241| 28.92766| 19.55127| 20.21924| 23.05071| 29.85552|   100| b  |
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x100,benchmark.png)
![](figures/rowCumsums,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|  median|       uq|      max| neval|cld |
|:----------|-------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colCumsums | 163.606| 205.3735| 524.3350| 340.685| 368.5945| 4000.056|   100|a   |
|rowCumsums | 167.841| 213.0725| 531.6453| 354.544| 375.5230| 3767.544|   100|a   |


|expr       |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:----------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|rowCumsums | 1.025885| 1.037488| 1.013942| 1.04068| 1.018797| 0.9418728|   100|a   |
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x100,benchmark.png)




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
Total processing time was 38.4 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumsums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:11:42 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



