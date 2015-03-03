





[matrixStats]: Benchmark report

---------------------------------------



# colMeans() and rowMeans() benchmarks

This report benchmark the performance of colMeans() and rowMeans() against alternative methods.

## Alternative methods

* .colMeans() and .rowMeans()
* apply() + mean()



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
Ncells   656623 35.1    1168576  62.5  1168576  62.5
Vcells 12137051 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654060 35.0    1168576  62.5  1168576  62.5
Vcells 12129439 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0027| 0.0039| 0.0052| 0.0050| 0.0065| 0.0146|
|1  |colMeans   | 0.0050| 0.0073| 0.0102| 0.0100| 0.0131| 0.0231|
|3  |apply+mean | 0.1282| 0.1370| 0.1633| 0.1453| 0.1881| 0.2987|


|   |expr       |    min|     lq|   mean| median|    uq|    max|
|:--|:----------|------:|------:|------:|------:|-----:|------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|   1.00|  1.00|  1.000|
|1  |colMeans   |  1.857|  1.899|  1.948|   2.00|  2.00|  1.579|
|3  |apply+mean | 47.548| 35.587| 31.205|  29.03| 28.73| 20.420|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0031| 0.0039| 0.0053| 0.0052| 0.0058| 0.0192|
|1  |rowMeans   | 0.0062| 0.0075| 0.0105| 0.0104| 0.0114| 0.0308|
|3  |apply+mean | 0.1313| 0.1367| 0.1642| 0.1403| 0.2002| 0.3761|


|   |expr       |   min|    lq|   mean| median|     uq|   max|
|:--|:----------|-----:|-----:|------:|------:|------:|-----:|
|2  |.rowMeans  |  1.00|  1.00|  1.000|   1.00|  1.000|  1.00|
|1  |rowMeans   |  2.00|  1.95|  1.957|   2.00|  1.966|  1.60|
|3  |apply+mean | 42.62| 35.49| 30.707|  26.99| 34.657| 19.54|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x10,benchmark.png)
![](figures/rowMeans,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|  max|
|:--------|-----:|-----:|-----:|------:|-----:|----:|
|colMeans | 5.005| 7.315| 10.19|  10.01| 13.09| 23.1|
|rowMeans | 6.160| 7.508| 10.46|  10.39| 11.36| 30.8|


|expr     |   min|    lq|  mean| median|     uq|   max|
|:--------|-----:|-----:|-----:|------:|------:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.0000| 1.000|
|rowMeans | 1.231| 1.026| 1.027|  1.038| 0.8676| 1.333|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654124 35.0    1168576  62.5  1168576  62.5
Vcells 12130621 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654118 35.0    1168576  62.5  1168576  62.5
Vcells 12135664 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0135| 0.0162| 0.0290| 0.0264| 0.0368| 0.2056|
|1  |colMeans   | 0.0162| 0.0194| 0.0374| 0.0346| 0.0502| 0.0693|
|3  |apply+mean | 1.1987| 1.2686| 1.7721| 1.8882| 1.9808| 8.7373|


|   |expr       |   min|     lq|   mean| median|     uq|     max|
|:--|:----------|-----:|------:|------:|------:|------:|-------:|
|2  |.colMeans  |  1.00|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |colMeans   |  1.20|  1.202|  1.289|  1.314|  1.367|  0.3371|
|3  |apply+mean | 88.97| 78.460| 61.142| 71.604| 53.877| 42.5034|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0358| 0.0524| 0.0560| 0.0547| 0.0595| 0.0955|
|1  |rowMeans   | 0.0400| 0.0601| 0.0693| 0.0620| 0.0801| 0.0916|
|3  |apply+mean | 1.1352| 1.7498| 1.8863| 1.8397| 1.9315| 7.8123|


|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.rowMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |rowMeans   |  1.118|  1.147|  1.238|  1.134|  1.346|  0.9597|
|3  |apply+mean | 31.709| 33.422| 33.712| 33.654| 32.475| 81.8294|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x100,benchmark.png)
![](figures/rowMeans,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 16.17| 19.44| 37.37|  34.65| 50.24| 69.29|
|rowMeans | 40.04| 60.05| 69.25|  61.98| 80.07| 91.62|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.476| 3.089| 1.853|  1.789| 1.594| 1.322|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654164 35.0    1168576  62.5  1168576  62.5
Vcells 12130854 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654158 35.0    1168576  62.5  1168576  62.5
Vcells 12135897 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0119| 0.0135| 0.0187| 0.0156| 0.0246| 0.0354|
|1  |colMeans   | 0.0150| 0.0169| 0.0234| 0.0200| 0.0250| 0.0882|
|3  |apply+mean | 0.3187| 0.3869| 0.4378| 0.3921| 0.5287| 0.6667|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colMeans   |  1.258|  1.257|  1.252|  1.284|  1.016|  2.489|
|3  |apply+mean | 26.709| 28.711| 23.450| 25.147| 21.460| 18.826|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0358| 0.0525| 0.0532| 0.0539| 0.0554| 0.0801|
|1  |rowMeans   | 0.0381| 0.0593| 0.0611| 0.0620| 0.0651| 0.1497|
|3  |apply+mean | 0.3880| 0.4756| 0.5051| 0.4877| 0.5349| 0.6741|


|   |expr       |    min|    lq|  mean| median|    uq|   max|
|:--|:----------|------:|-----:|-----:|------:|-----:|-----:|
|2  |.rowMeans  |  1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|1  |rowMeans   |  1.064| 1.128| 1.148|   1.15| 1.174| 1.870|
|3  |apply+mean | 10.838| 9.051| 9.489|   9.05| 9.649| 8.418|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x10,benchmark.png)
![](figures/rowMeans,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|    max|
|:--------|-----:|-----:|-----:|------:|-----:|------:|
|colMeans | 15.01| 16.94| 23.36|  20.02| 25.02|  88.16|
|rowMeans | 38.11| 59.28| 61.12|  61.98| 65.06| 149.75|


|expr     |   min|  lq|  mean| median|  uq|   max|
|:--------|-----:|---:|-----:|------:|---:|-----:|
|colMeans | 1.000| 1.0| 1.000|  1.000| 1.0| 1.000|
|rowMeans | 2.538| 3.5| 2.616|  3.096| 2.6| 1.699|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654194 35.0    1168576  62.5  1168576  62.5
Vcells 12131420 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654188 35.0    1168576  62.5  1168576  62.5
Vcells 12136463 92.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|    mean|  median|      uq|     max|
|:--|:----------|------:|-------:|-------:|-------:|-------:|-------:|
|2  |.colMeans  | 0.0166|  0.0285|  0.0341|  0.0327|  0.0464|  0.0520|
|1  |colMeans   | 0.0200|  0.0373|  0.0456|  0.0393|  0.0589|  0.0735|
|3  |apply+mean | 8.9633| 12.3601| 13.9952| 14.4862| 15.4526| 23.3167|


|   |expr       |     min|      lq|    mean| median|     uq|     max|
|:--|:----------|-------:|-------:|-------:|------:|------:|-------:|
|2  |.colMeans  |   1.000|   1.000|   1.000|    1.0|   1.00|   1.000|
|1  |colMeans   |   1.209|   1.311|   1.339|    1.2|   1.27|   1.415|
|3  |apply+mean | 541.456| 433.870| 410.692|  442.7| 333.12| 448.656|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|    mean|  median|      uq|     max|
|:--|:----------|------:|------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  | 0.0443| 0.0485|  0.0622|  0.0612|  0.0687|  0.2225|
|1  |rowMeans   | 0.0477| 0.0499|  0.0719|  0.0708|  0.0912|  0.1051|
|3  |apply+mean | 8.9856| 9.8864| 12.8427| 13.1048| 14.8423| 19.0298|


|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  |   1.000|   1.000|   1.000|   1.000|   1.000|  1.0000|
|1  |rowMeans   |   1.078|   1.028|   1.155|   1.157|   1.328|  0.4723|
|3  |apply+mean | 202.972| 203.822| 206.367| 214.099| 215.996| 85.5257|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x1000,benchmark.png)
![](figures/rowMeans,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|    max|
|:--------|-----:|-----:|-----:|------:|-----:|------:|
|colMeans | 20.02| 37.34| 45.64|  39.27| 58.90|  73.53|
|rowMeans | 47.73| 49.85| 71.90|  70.83| 91.23| 105.09|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.385| 1.335| 1.575|  1.804| 1.549| 1.429|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654229 35.0    1168576  62.5  1168576  62.5
Vcells 12131792 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654232   35    1168576  62.5  1168576  62.5
Vcells 12181850   93   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.colMeans  |  0.1151|  0.1501|  0.2006|  0.2212|  0.2437|  0.3272|
|1  |colMeans   |  0.1205|  0.1659|  0.2169|  0.2302|  0.2647|  0.3118|
|3  |apply+mean | 11.3315| 13.4801| 16.8900| 17.6979| 18.4106| 26.2388|


|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |colMeans   |  1.047|  1.105|  1.081|  1.041|  1.086|  0.9529|
|3  |apply+mean | 98.448| 89.788| 84.180| 80.024| 75.553| 80.1891|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  |  0.3295|  0.3336|  0.3972|  0.3574|  0.4750|  0.5174|
|1  |rowMeans   |  0.3345|  0.3442|  0.4061|  0.3759|  0.4858|  0.5309|
|3  |apply+mean | 11.2868| 12.8403| 15.6622| 14.9762| 17.9837| 26.2804|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |rowMeans   |  1.015|  1.032|  1.022|  1.052|  1.023|  1.026|
|3  |apply+mean | 34.252| 38.494| 39.436| 41.900| 37.858| 50.795|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x1000,benchmark.png)
![](figures/rowMeans,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 120.5| 165.9| 216.9|  230.2| 264.7| 311.8|
|rowMeans | 334.5| 344.1| 406.1|  375.9| 485.8| 530.9|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.776| 2.074| 1.872|  1.633| 1.836| 1.702|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654269 35.0    1168576  62.5  1168576  62.5
Vcells 12132314 92.6   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654263   35    1168576  62.5  1168576  62.5
Vcells 12182357   93   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.1062| 0.1769| 0.2975| 0.2154| 0.2572|  7.246|
|1  |colMeans   | 0.1116| 0.1986| 0.2603| 0.2562| 0.2777|  1.234|
|3  |apply+mean | 3.4911| 5.1667| 6.1878| 5.4810| 5.6783| 28.072|


|   |expr       |    min|     lq|   mean| median|    uq|    max|
|:--|:----------|------:|------:|------:|------:|-----:|------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|   1.00|  1.00| 1.0000|
|1  |colMeans   |  1.051|  1.123|  0.875|   1.19|  1.08| 0.1703|
|3  |apply+mean | 32.858| 29.209| 20.800|  25.45| 22.08| 3.8742|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.rowMeans  | 0.3257| 0.4525| 0.4670| 0.4691| 0.4874|  0.8126|
|1  |rowMeans   | 0.3338| 0.4621| 0.6991| 0.4904| 0.5116| 20.1827|
|3  |apply+mean | 2.8437| 5.3728| 6.0340| 5.7589| 6.2361| 19.8444|


|   |expr       |   min|     lq|   mean| median|    uq|   max|
|:--|:----------|-----:|------:|------:|------:|-----:|-----:|
|2  |.rowMeans  | 1.000|  1.000|  1.000|  1.000|  1.00|  1.00|
|1  |rowMeans   | 1.025|  1.021|  1.497|  1.046|  1.05| 24.84|
|3  |apply+mean | 8.732| 11.873| 12.920| 12.277| 12.80| 24.42|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x100,benchmark.png)
![](figures/rowMeans,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 111.6| 198.6| 260.3|  256.2| 277.7|  1234|
|rowMeans | 333.8| 462.1| 699.1|  490.4| 511.6| 20183|


|expr     |  min|    lq|  mean| median|    uq|   max|
|:--------|----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.00| 1.000| 1.000|  1.000| 1.000|  1.00|
|rowMeans | 2.99| 2.326| 2.686|  1.914| 1.842| 16.35|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x100,benchmark.png)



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
Ncells   654315 35.0    1168576  62.5  1168576  62.5
Vcells 12247979 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654300 35.0    1168576  62.5  1168576  62.5
Vcells 12248107 93.5   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0042| 0.0054| 0.0064| 0.0062| 0.0073| 0.0142|
|1  |colMeans   | 0.0089| 0.0104| 0.0131| 0.0127| 0.0150| 0.0262|
|3  |apply+mean | 0.1952| 0.2006| 0.2066| 0.2025| 0.2048| 0.3742|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colMeans   |  2.091|  1.929|  2.066|  2.062|  2.053|  1.838|
|3  |apply+mean | 46.086| 37.210| 32.497| 32.871| 27.997| 26.269|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0027| 0.0035| 0.0054| 0.0042| 0.0054| 0.0939|
|1  |rowMeans   | 0.0050| 0.0069| 0.0089| 0.0085| 0.0104| 0.0208|
|3  |apply+mean | 0.1282| 0.1359| 0.1400| 0.1372| 0.1397| 0.3053|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  |  1.000|  1.000|  1.000|    1.0|  1.000| 1.0000|
|1  |rowMeans   |  1.857|  1.999|  1.636|    2.0|  1.929| 0.2213|
|3  |apply+mean | 47.548| 39.207| 25.726|   32.4| 25.926| 3.2500|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x10,benchmark.png)
![](figures/rowMeans,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|    lq|   mean| median|    uq|   max|
|:--|:--------|-----:|-----:|------:|------:|-----:|-----:|
|2  |rowMeans | 5.005|  6.93|  8.901|   8.47| 10.39| 20.79|
|1  |colMeans | 8.855| 10.39| 13.132|  12.71| 15.01| 26.18|


|   |expr     |   min|  lq|  mean| median|    uq|   max|
|:--|:--------|-----:|---:|-----:|------:|-----:|-----:|
|2  |rowMeans | 1.000| 1.0| 1.000|    1.0| 1.000| 1.000|
|1  |colMeans | 1.769| 1.5| 1.475|    1.5| 1.444| 1.259|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654340 35.0    1168576  62.5  1168576  62.5
Vcells 12248732 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654334 35.0    1168576  62.5  1168576  62.5
Vcells 12258775 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0108| 0.0152| 0.0211| 0.0191| 0.0256| 0.0439|
|1  |colMeans   | 0.0146| 0.0173| 0.0316| 0.0291| 0.0410| 0.0654|
|3  |apply+mean | 1.1884| 1.2738| 1.6618| 1.4120| 1.9317| 9.2947|


|   |expr       |     min|     lq|   mean| median|     uq|     max|
|:--|:----------|-------:|------:|------:|------:|------:|-------:|
|2  |.colMeans  |   1.000|  1.000|  1.000|  1.000|  1.000|   1.000|
|1  |colMeans   |   1.357|  1.139|  1.499|  1.525|  1.601|   1.491|
|3  |apply+mean | 110.237| 83.768| 78.714| 74.098| 75.456| 211.792|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0277| 0.0373| 0.0418| 0.0393| 0.0458| 0.0766|
|1  |rowMeans   | 0.0316| 0.0454| 0.0550| 0.0475| 0.0681| 0.0912|
|3  |apply+mean | 1.1468| 1.4898| 1.8466| 1.8187| 2.0430| 7.4708|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |rowMeans   |  1.139|  1.216|  1.316|  1.211|  1.487|  1.191|
|3  |apply+mean | 41.373| 39.896| 44.145| 46.318| 44.595| 97.521|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x100,benchmark.png)
![](figures/rowMeans,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 14.63| 17.32| 31.65|  29.07| 41.00| 65.44|
|rowMeans | 31.57| 45.42| 55.03|  47.54| 68.14| 91.23|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.158| 2.622| 1.739|  1.636| 1.662| 1.394|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654380 35.0    1168576  62.5  1168576  62.5
Vcells 12249552 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654374 35.0    1168576  62.5  1168576  62.5
Vcells 12259595 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  | 0.0119| 0.0131| 0.0150| 0.0146| 0.0158| 0.0300|
|1  |colMeans   | 0.0150| 0.0169| 0.0213| 0.0198| 0.0227| 0.0912|
|3  |apply+mean | 0.3380| 0.4073| 0.4320| 0.4107| 0.4175| 0.7842|


|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.colMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|1  |colMeans   |  1.258|  1.294|  1.424|  1.355|  1.439|  3.038|
|3  |apply+mean | 28.319| 31.116| 28.848| 28.078| 26.448| 26.115|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|    max|
|:--|:----------|------:|------:|------:|------:|------:|------:|
|2  |.rowMeans  | 0.0273| 0.0296| 0.0358| 0.0318| 0.0410| 0.0743|
|1  |rowMeans   | 0.0312| 0.0327| 0.0415| 0.0373| 0.0495| 0.0701|
|3  |apply+mean | 0.3276| 0.3347| 0.4476| 0.4209| 0.5507| 0.7407|


|   |expr       |    min|     lq|  mean| median|     uq|   max|
|:--|:----------|------:|------:|-----:|------:|------:|-----:|
|2  |.rowMeans  |  1.000|  1.000|  1.00|  1.000|  1.000| 1.000|
|1  |rowMeans   |  1.141|  1.104|  1.16|  1.176|  1.207| 0.943|
|3  |apply+mean | 11.986| 11.292| 12.51| 13.254| 13.432| 9.969|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x10,benchmark.png)
![](figures/rowMeans,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 15.01| 16.94| 21.33|  19.83| 22.71| 91.23|
|rowMeans | 31.18| 32.72| 41.50|  37.34| 49.47| 70.06|


|expr     |   min|    lq|  mean| median|    uq|    max|
|:--------|-----:|-----:|-----:|------:|-----:|------:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowMeans | 2.077| 1.932| 1.946|  1.883| 2.178| 0.7679|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654410 35.0    1168576  62.5  1168576  62.5
Vcells 12249570 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654404 35.0    1168576  62.5  1168576  62.5
Vcells 12259613 93.6   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|    mean|  median|      uq|     max|
|:--|:----------|------:|-------:|-------:|-------:|-------:|-------:|
|2  |.colMeans  | 0.0131|  0.0200|  0.0289|  0.0277|  0.0385|  0.0570|
|1  |colMeans   | 0.0177|  0.0273|  0.0396|  0.0316|  0.0550|  0.0774|
|3  |apply+mean | 9.3582| 10.4207| 13.7384| 14.4696| 15.7086| 26.1237|


|   |expr       |     min|      lq|    mean|  median|     uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|------:|-------:|
|2  |.colMeans  |   1.000|   1.000|   1.000|   1.000|   1.00|   1.000|
|1  |colMeans   |   1.353|   1.365|   1.373|   1.139|   1.43|   1.358|
|3  |apply+mean | 714.969| 520.554| 476.021| 522.049| 408.06| 458.512|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|    mean|  median|      uq|     max|
|:--|:----------|------:|-------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  | 0.0362|  0.0470|  0.0528|  0.0497|  0.0593|  0.0805|
|1  |rowMeans   | 0.0404|  0.0558|  0.0679|  0.0606|  0.0847|  0.1174|
|3  |apply+mean | 9.2774| 11.8214| 14.2177| 14.5561| 15.7265| 40.3231|


|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  |   1.000|   1.000|   1.000|   1.000|   1.000|   1.000|
|1  |rowMeans   |   1.117|   1.188|   1.285|   1.221|   1.429|   1.459|
|3  |apply+mean | 256.381| 251.706| 269.210| 293.115| 265.274| 501.183|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x1000,benchmark.png)
![](figures/rowMeans,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|    max|
|:--------|-----:|-----:|-----:|------:|-----:|------:|
|colMeans | 17.71| 27.33| 39.62|  31.57| 55.05|  77.38|
|rowMeans | 40.42| 55.82| 67.88|  60.63| 84.69| 117.41|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.283| 2.042| 1.713|  1.921| 1.538| 1.517|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654454 35.0    1168576  62.5  1168576  62.5
Vcells 12250551 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654448 35.0    1168576  62.5  1168576  62.5
Vcells 12350594 94.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.colMeans  |  0.0912|  0.1176|  0.1550|  0.1359|  0.1977|  0.3969|
|1  |colMeans   |  0.0974|  0.1270|  0.1663|  0.1501|  0.2098|  0.4146|
|3  |apply+mean | 12.2877| 16.1386| 18.9192| 18.5040| 21.4327| 30.3074|


|   |expr       |     min|     lq|    mean|  median|      uq|    max|
|:--|:----------|-------:|------:|-------:|-------:|-------:|------:|
|2  |.colMeans  |   1.000|   1.00|   1.000|   1.000|   1.000|  1.000|
|1  |colMeans   |   1.067|   1.08|   1.073|   1.105|   1.061|  1.045|
|3  |apply+mean | 134.682| 137.23| 122.097| 136.169| 108.424| 76.363|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|    mean|  median|      uq|     max|
|:--|:----------|-------:|-------:|-------:|-------:|-------:|-------:|
|2  |.rowMeans  |  0.2468|  0.3114|  0.3279|  0.3241|  0.3572|  0.5470|
|1  |rowMeans   |  0.2514|  0.3153|  0.3386|  0.3438|  0.3817|  0.4369|
|3  |apply+mean | 12.3328| 16.4856| 18.7379| 19.0213| 20.4693| 27.9661|


|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.rowMeans  |  1.000|  1.000|  1.000|  1.000|  1.000|  1.0000|
|1  |rowMeans   |  1.019|  1.012|  1.033|  1.061|  1.068|  0.7987|
|3  |apply+mean | 49.980| 52.935| 57.144| 58.684| 57.299| 51.1245|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x1000,benchmark.png)
![](figures/rowMeans,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|    lq|  mean| median|    uq|   max|
|:--------|------:|-----:|-----:|------:|-----:|-----:|
|colMeans |  97.39| 127.0| 166.3|  150.1| 209.8| 414.6|
|rowMeans | 251.38| 315.3| 338.6|  343.8| 381.7| 436.9|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|rowMeans | 2.581| 2.482| 2.037|   2.29| 1.819| 1.054|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654485 35.0    1168576  62.5  1168576  62.5
Vcells 12250570 93.5   35610798 271.7 68120027 519.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   654479 35.0    1168576  62.5  1168576  62.5
Vcells 12350613 94.3   35610798 271.7 68120027 519.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.colMeans  | 0.1012| 0.1095| 0.1414| 0.1138| 0.1948|  0.2248|
|1  |colMeans   | 0.1074| 0.1193| 0.1647| 0.1424| 0.2185|  0.2579|
|3  |apply+mean | 2.9476| 4.4468| 5.0127| 5.1871| 5.3682| 13.6224|


|   |expr       |    min|    lq|   mean| median|     uq|    max|
|:--|:----------|------:|-----:|------:|------:|------:|------:|
|2  |.colMeans  |  1.000|  1.00|  1.000|  1.000|  1.000|  1.000|
|1  |colMeans   |  1.061|  1.09|  1.165|  1.252|  1.121|  1.147|
|3  |apply+mean | 29.114| 40.60| 35.457| 45.599| 27.559| 60.594|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|   mean| median|     uq|     max|
|:--|:----------|------:|------:|------:|------:|------:|-------:|
|2  |.rowMeans  | 0.2433| 0.3203| 0.3297| 0.3291| 0.3570|  0.4481|
|1  |rowMeans   | 0.2506| 0.3314| 0.3523| 0.3545| 0.3857|  0.4516|
|3  |apply+mean | 4.2545| 5.6317| 6.3919| 6.4797| 6.9740| 14.3149|


|   |expr       |   min|     lq|   mean| median|    uq|    max|
|:--|:----------|-----:|------:|------:|------:|-----:|------:|
|2  |.rowMeans  |  1.00|  1.000|  1.000|  1.000|  1.00|  1.000|
|1  |rowMeans   |  1.03|  1.035|  1.068|  1.077|  1.08|  1.008|
|3  |apply+mean | 17.49| 17.584| 19.384| 19.687| 19.53| 31.947|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x100,benchmark.png)
![](figures/rowMeans,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 107.4| 119.3| 164.7|  142.4| 218.5| 257.9|
|rowMeans | 250.6| 331.4| 352.3|  354.5| 385.7| 451.6|


|expr     |   min|    lq|  mean| median|    uq|   max|
|:--------|-----:|-----:|-----:|------:|-----:|-----:|
|colMeans | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowMeans | 2.333| 2.777| 2.138|  2.489| 1.766| 1.751|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x100,benchmark.png)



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
Total processing time was 49.3 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:07:34 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



