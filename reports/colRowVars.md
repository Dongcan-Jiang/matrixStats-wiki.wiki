





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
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
Ncells 1732513 92.6    2637877 140.9  2164898 115.7
Vcells 1722317 13.2    2840179  21.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732621 92.6    2637877 140.9  2164898 115.7
Vcells 1722799 13.2    2840179  21.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.004162| 0.0054615| 0.0080745| 0.0068575| 0.0072680| 0.178415|
|2  |colVarColMeans            | 0.013895| 0.0156675| 0.0170560| 0.0167265| 0.0183730| 0.030549|
|4  |genefilter::rowVars(t(.)) | 0.026662| 0.0288890| 0.0310449| 0.0311330| 0.0325680| 0.061819|
|3  |apply+var                 | 0.191140| 0.1954495| 0.1999693| 0.1978115| 0.2011655| 0.254874|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colVarColMeans            |  3.338539|  2.868717|  2.112329|  2.439154|  2.527931| 0.1712244|
|4  |genefilter::rowVars(t(.)) |  6.406055|  5.289573|  3.844798|  4.539993|  4.481013| 0.3464899|
|3  |apply+var                 | 45.925036| 35.786780| 24.765472| 28.846008| 27.678247| 1.4285458|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.003643| 0.0042285| 0.0073507| 0.0058260| 0.0070295| 0.173554|
|2  |rowVarRowMeans      | 0.012352| 0.0140260| 0.0155343| 0.0153360| 0.0170670| 0.021939|
|4  |genefilter::rowVars | 0.020953| 0.0223990| 0.0241309| 0.0238545| 0.0252515| 0.052303|
|3  |apply+var           | 0.190271| 0.1936475| 0.1966849| 0.1957040| 0.1982820| 0.245036|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowVarRowMeans      |  3.390612|  3.317016|  2.113306|  2.632338|  2.427911| 0.1264102|
|4  |genefilter::rowVars |  5.751578|  5.297150|  3.282796|  4.094490|  3.592218| 0.3013644|
|3  |apply+var           | 52.229207| 45.795791| 26.757271| 33.591486| 28.207127| 1.4118718|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|     max|
|:--|:-------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowVars | 3.643| 4.2285| 7.35071| 5.8260| 7.0295| 173.554|
|1  |colVars | 4.162| 5.4615| 8.07452| 6.8575| 7.2680| 178.415|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.142465| 1.291593| 1.098468| 1.177051| 1.033928| 1.028009|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733080 92.6    2637877 140.9  2637877 140.9
Vcells 1724403 13.2    2840179  21.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733074 92.6    2637877 140.9  2637877 140.9
Vcells 1729446 13.2    2840179  21.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colVars                   | 0.058049| 0.0621965| 0.0655013| 0.064284| 0.067974| 0.081976|
|2  |colVarColMeans            | 0.067476| 0.0718165| 0.0756080| 0.075567| 0.078263| 0.094943|
|4  |genefilter::rowVars(t(.)) | 0.170243| 0.1859060| 0.2772932| 0.190097| 0.202373| 2.418628|
|3  |apply+var                 | 1.880208| 1.9232270| 2.0351631| 1.970700| 2.073640| 4.254705|


|   |expr                      |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colVarColMeans            |  1.162397|  1.154671|  1.154298|  1.175518|  1.151367|  1.15818|
|4  |genefilter::rowVars(t(.)) |  2.932746|  2.989011|  4.233401|  2.957143|  2.977212| 29.50410|
|3  |apply+var                 | 32.390015| 30.921788| 31.070577| 30.656151| 30.506363| 51.90184|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.057685| 0.060309| 0.0648742| 0.0628755| 0.0686185| 0.083017|
|2  |rowVarRowMeans      | 0.101517| 0.103561| 0.1301948| 0.1064085| 0.1118640| 2.317967|
|4  |genefilter::rowVars | 0.153058| 0.155380| 0.2525848| 0.1604495| 0.1712885| 2.480284|
|3  |apply+var           | 1.875020| 1.919704| 2.0156601| 1.9578225| 2.0745835| 4.162526|


|   |expr                |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowVarRowMeans      |  1.759851|  1.717173|  2.006882|  1.692368|  1.630231| 27.92159|
|4  |genefilter::rowVars |  2.653341|  2.576398|  3.893458|  2.551860|  2.496244| 29.87682|
|3  |apply+var           | 32.504464| 31.831145| 31.070307| 31.138082| 30.233589| 50.14065|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 57.685| 60.3090| 64.87416| 62.8755| 68.6185| 83.017|
|1  |colVars | 58.049| 62.1965| 65.50130| 64.2840| 67.9740| 81.976|


|   |expr    |     min|       lq|     mean|   median|        uq|       max|
|:--|:-------|-------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowVars | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars | 1.00631| 1.031297| 1.009667| 1.022401| 0.9906075| 0.9874604|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733117 92.6    2637877 140.9  2637877 140.9
Vcells 1725184 13.2    2840179  21.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733111 92.6    2637877 140.9  2637877 140.9
Vcells 1730227 13.3    2840179  21.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.057749| 0.0589155| 0.0612034| 0.0610880| 0.0618195| 0.076102|
|2  |colVarColMeans            | 0.065818| 0.0679250| 0.0869098| 0.0690475| 0.0698755| 1.838886|
|4  |genefilter::rowVars(t(.)) | 0.170754| 0.1722835| 0.2645830| 0.1736945| 0.1758155| 1.962115|
|3  |apply+var                 | 0.348012| 0.3510650| 0.3555663| 0.3531880| 0.3558540| 0.402885|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.139725| 1.152922| 1.420017| 1.130296| 1.130315| 24.163439|
|4  |genefilter::rowVars(t(.)) | 2.956830| 2.924247| 4.323012| 2.843349| 2.844014| 25.782699|
|3  |apply+var                 | 6.026286| 5.958788| 5.809585| 5.781626| 5.756339|  5.294013|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.059032| 0.0612070| 0.0627463| 0.0629045| 0.0636125| 0.079072|
|2  |rowVarRowMeans      | 0.100806| 0.1022260| 0.1039921| 0.1036930| 0.1046015| 0.120824|
|4  |genefilter::rowVars | 0.149569| 0.1533350| 0.1906188| 0.1543090| 0.1554895| 1.929052|
|3  |apply+var           | 0.347584| 0.3517555| 0.4097095| 0.3537550| 0.3577500| 2.170840|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.707650| 1.670168| 1.657341| 1.648419| 1.644354|  1.528025|
|4  |genefilter::rowVars | 2.533694| 2.505187| 3.037927| 2.453068| 2.444323| 24.396145|
|3  |apply+var           | 5.888061| 5.746982| 6.529617| 5.623684| 5.623895| 27.453966|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 57.749| 58.9155| 61.20340| 61.0880| 61.8195| 76.102|
|2  |rowVars | 59.032| 61.2070| 62.74633| 62.9045| 63.6125| 79.072|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.022217| 1.038895| 1.02521| 1.029736| 1.029004| 1.039027|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733162 92.6    2637877 140.9  2637877 140.9
Vcells 1726013 13.2    2840179  21.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733150 92.6    2637877 140.9  2637877 140.9
Vcells 1731046 13.3    2840179  21.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colVars                   |  0.060162|  0.0644485|  0.0735482|  0.0787675|  0.0810405|  0.087610|
|2  |colVarColMeans            |  0.079545|  0.0833105|  0.0934081|  0.0925160|  0.1021670|  0.114452|
|4  |genefilter::rowVars(t(.)) |  0.191428|  0.1958210|  0.2153712|  0.2199810|  0.2300360|  0.273203|
|3  |apply+var                 | 16.908961| 17.2066630| 18.3984230| 17.8070170| 19.4207055| 22.755845|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.322180|   1.292668|   1.270025|   1.174545|   1.260691|   1.306381|
|4  |genefilter::rowVars(t(.)) |   3.181876|   3.038410|   2.928297|   2.792789|   2.838531|   3.118400|
|3  |apply+var                 | 281.057162| 266.983142| 250.154462| 226.070613| 239.641975| 259.740269|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|    median|         uq|       max|
|:--|:-------------------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |rowVars             |  0.060691|  0.063887|  0.0739681|  0.075047|  0.0837370|  0.092894|
|2  |rowVarRowMeans      |  0.113933|  0.116618|  0.1254288|  0.123109|  0.1330910|  0.152666|
|4  |genefilter::rowVars |  0.172382|  0.176053|  0.1904391|  0.189283|  0.1996305|  0.220986|
|3  |apply+var           | 16.948214| 17.230003| 18.3662218| 17.853024| 19.3384910| 21.789335|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   1.877263|   1.825379|   1.695715|   1.640425|   1.589393|   1.643443|
|4  |genefilter::rowVars |   2.840322|   2.755694|   2.574612|   2.522193|   2.384018|   2.378905|
|3  |apply+var           | 279.254156| 269.694969| 248.299358| 237.891242| 230.943203| 234.561274|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 60.691| 63.8870| 73.96806| 75.0470| 83.7370| 92.894|
|1  |colVars | 60.162| 64.4485| 73.54825| 78.7675| 81.0405| 87.610|


|   |expr    |       min|       lq|      mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowVars | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 0.9912837| 1.008789| 0.9943244| 1.049576| 0.967798| 0.943118|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733189 92.6    2637877 140.9  2637877 140.9
Vcells 1726549 13.2    2840179  21.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733183 92.6    2637877 140.9  2637877 140.9
Vcells 1776592 13.6    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|----------:|
|2  |colVarColMeans            |  0.536398|  0.5458605|  0.6572115|  0.5582025|  0.5758725|   2.803702|
|1  |colVars                   |  0.545915|  0.5540550|  0.5705193|  0.5666985|  0.5736885|   0.676061|
|4  |genefilter::rowVars(t(.)) |  1.442045|  1.4723575|  3.6769234|  1.6613360|  3.5637780| 121.910019|
|3  |apply+var                 | 18.895819| 19.2252440| 23.8213092| 19.6650460| 21.4467480| 140.428348|


|   |expr                      |       min|        lq|       mean|    median|         uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|----------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.0000000|  1.0000000|
|1  |colVars                   |  1.017742|  1.015012|  0.8680909|  1.015220|  0.9962075|  0.2411315|
|4  |genefilter::rowVars(t(.)) |  2.688386|  2.697315|  5.5947338|  2.976225|  6.1884844| 43.4818033|
|3  |apply+var                 | 35.227236| 35.220068| 36.2460317| 35.229233| 37.2421812| 50.0867596|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|     median|         uq|        max|
|:--|:-------------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |  0.555533|  0.563030|  0.5929315|  0.5752875|  0.6312935|   0.687875|
|2  |rowVarRowMeans      |  0.874605|  0.881997|  0.9798544|  0.8941870|  0.9107865|   3.504445|
|4  |genefilter::rowVars |  1.304624|  1.317305|  2.9438129|  1.3290390|  1.4300035| 120.805429|
|3  |apply+var           | 18.927250| 19.191150| 20.3540758| 19.9244300| 21.5999485|  24.070669|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.574353|  1.566519|  1.652559|  1.554331|  1.442731|   5.094596|
|4  |genefilter::rowVars |  2.348419|  2.339671|  4.964845|  2.310217|  2.265196| 175.621194|
|3  |apply+var           | 34.070433| 34.085483| 34.327869| 34.633866| 34.215382|  34.992795|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars | 545.915| 554.055| 570.5193| 566.6985| 573.6885| 676.061|
|2  |rowVars | 555.533| 563.030| 592.9315| 575.2875| 631.2935| 687.875|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.017618| 1.016199| 1.039284| 1.015156| 1.100412| 1.017475|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733224 92.6    2637877 140.9  2637877 140.9
Vcells 1727199 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733218 92.6    2637877 140.9  2637877 140.9
Vcells 1777242 13.6    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|        max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|----------:|
|2  |colVarColMeans            | 0.526818| 0.537428| 0.5844934| 0.5452130| 0.5570720|   2.317021|
|1  |colVars                   | 0.537064| 0.551452| 0.5621780| 0.5555315| 0.5712915|   0.628939|
|4  |genefilter::rowVars(t(.)) | 1.442729| 1.486544| 2.0517134| 1.5267040| 3.2492535|   3.522641|
|3  |apply+var                 | 3.280742| 3.346855| 5.0106351| 3.4186160| 3.7131600| 125.672625|


|   |expr                      |      min|       lq|      mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|----------:|
|2  |colVarColMeans            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000|  1.0000000|
|1  |colVars                   | 1.019449| 1.026095| 0.9618211| 1.018926| 1.025525|  0.2714429|
|4  |genefilter::rowVars(t(.)) | 2.738572| 2.766033| 3.5102426| 2.800197| 5.832735|  1.5203319|
|3  |apply+var                 | 6.227468| 6.227540| 8.5726127| 6.270239| 6.665494| 54.2388804|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|        max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|----------:|
|1  |rowVars             | 0.564717| 0.5802405| 0.5900465| 0.584345| 0.6011250|   0.680884|
|2  |rowVarRowMeans      | 0.874300| 0.8810380| 1.0051740| 0.887581| 0.9104755|   2.805472|
|4  |genefilter::rowVars | 1.300607| 1.3137705| 3.0197759| 1.325500| 3.0458685| 120.145009|
|3  |apply+var           | 3.307853| 3.3500050| 3.6676146| 3.390474| 3.4949610|   5.295921|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowVarRowMeans      | 1.548209| 1.518401| 1.703551| 1.518933| 1.514619|   4.120338|
|4  |genefilter::rowVars | 2.303113| 2.264183| 5.117861| 2.268351| 5.066947| 176.454446|
|3  |apply+var           | 5.857541| 5.773477| 6.215806| 5.802179| 5.814034|   7.778008|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 537.064| 551.4520| 562.1780| 555.5315| 571.2915| 628.939|
|2  |rowVars | 564.717| 580.2405| 590.0465| 584.3450| 601.1250| 680.884|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.051489| 1.052205| 1.049572| 1.051867| 1.052221| 1.082591|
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
Ncells 1733268 92.6    2637877 140.9  2637877 140.9
Vcells 1843038 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733253 92.6    2637877 140.9  2637877 140.9
Vcells 1843166 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.003830| 0.0053795| 0.0065084| 0.0069490| 0.0072625| 0.022963|
|2  |colVarColMeans            | 0.013769| 0.0153805| 0.0164690| 0.0162600| 0.0178905| 0.029258|
|4  |genefilter::rowVars(t(.)) | 0.026642| 0.0286825| 0.0308525| 0.0308235| 0.0322890| 0.062889|
|3  |apply+var                 | 0.191001| 0.1939105| 0.1962685| 0.1950515| 0.1970175| 0.265665|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  3.595039|  2.859095|  2.530416|  2.339905|  2.463408|  1.274137|
|4  |genefilter::rowVars(t(.)) |  6.956136|  5.331815|  4.740402|  4.435674|  4.445990|  2.738710|
|3  |apply+var                 | 49.869713| 36.046194| 30.156085| 28.069003| 27.128055| 11.569264|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.003573| 0.0041710| 0.0058284| 0.0058025| 0.0070110| 0.024665|
|2  |rowVarRowMeans      | 0.012354| 0.0136340| 0.0151336| 0.0149925| 0.0165675| 0.021944|
|4  |genefilter::rowVars | 0.020929| 0.0223920| 0.0241155| 0.0235945| 0.0253260| 0.053666|
|3  |apply+var           | 0.189355| 0.1937045| 0.1959968| 0.1950600| 0.1963145| 0.251224|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowVarRowMeans      |  3.457599|  3.268760|  2.596501|  2.583800|  2.363072|  0.8896817|
|4  |genefilter::rowVars |  5.857543|  5.368497|  4.137558|  4.066264|  3.612324|  2.1757957|
|3  |apply+var           | 52.996082| 46.440782| 33.627664| 33.616545| 28.000927| 10.1854450|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowVars | 3.573| 4.1710| 5.82844| 5.8025| 7.0110| 24.665|
|1  |colVars | 3.830| 5.3795| 6.50842| 6.9490| 7.2625| 22.963|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 1.071928| 1.289739| 1.116666| 1.197587| 1.035872| 0.9309953|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733296 92.6    2637877 140.9  2637877 140.9
Vcells 1843945 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733290 92.6    2637877 140.9  2637877 140.9
Vcells 1853988 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVarColMeans            | 0.040342| 0.0426485| 0.0884531| 0.0438270| 0.0451815| 2.343811|
|1  |colVars                   | 0.051734| 0.0528325| 0.0570656| 0.0559095| 0.0580610| 0.074359|
|4  |genefilter::rowVars(t(.)) | 0.187647| 0.1899415| 0.2149763| 0.1917290| 0.1957310| 2.229269|
|3  |apply+var                 | 1.892446| 1.9219950| 1.9915536| 1.9315130| 1.9557105| 4.233569|


|   |expr                      |       min|        lq|       mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|---------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000| 1.0000000|
|1  |colVars                   |  1.282386|  1.238789|  0.6451515|  1.275686|  1.285061| 0.0317257|
|4  |genefilter::rowVars(t(.)) |  4.651406|  4.453650|  2.4303998|  4.374678|  4.332105| 0.9511300|
|3  |apply+var                 | 46.910069| 45.065946| 22.5153697| 44.071303| 43.285648| 1.8062758|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.051816| 0.0538430| 0.0567784| 0.0558045| 0.0584215| 0.081237|
|2  |rowVarRowMeans      | 0.075952| 0.0773780| 0.0789023| 0.0786425| 0.0798980| 0.085345|
|4  |genefilter::rowVars | 0.169249| 0.1706895| 0.2186095| 0.1719070| 0.1740445| 2.426372|
|3  |apply+var           | 1.894610| 1.9206225| 1.9778020| 1.9315810| 1.9429245| 4.185401|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  1.465802|  1.437104|  1.389652|  1.409250|  1.367613|  1.050568|
|4  |genefilter::rowVars |  3.266346|  3.170133|  3.850220|  3.080522|  2.979117| 29.867819|
|3  |apply+var           | 36.564189| 35.670793| 34.833673| 34.613356| 33.257011| 51.520871|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 51.816| 53.8430| 56.77845| 55.8045| 58.4215| 81.237|
|1  |colVars | 51.734| 52.8325| 57.06563| 55.9095| 58.0610| 74.359|


|   |expr    |       min|        lq|     mean|   median|        uq|       max|
|:--|:-------|---------:|---------:|--------:|--------:|---------:|---------:|
|2  |rowVars | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars | 0.9984175| 0.9812325| 1.005058| 1.001882| 0.9938293| 0.9153341|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733333 92.6    2637877 140.9  2637877 140.9
Vcells 1845054 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733327 92.6    2637877 140.9  2637877 140.9
Vcells 1855097 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVarColMeans            | 0.040587| 0.0424175| 0.0439856| 0.0437115| 0.0442630| 0.065782|
|1  |colVars                   | 0.052349| 0.0539210| 0.0559103| 0.0555170| 0.0562565| 0.077070|
|4  |genefilter::rowVars(t(.)) | 0.187148| 0.1890130| 0.2307123| 0.1905990| 0.1925175| 2.207697|
|3  |apply+var                 | 0.346637| 0.3497030| 0.3924488| 0.3518135| 0.3578550| 2.163382|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colVarColMeans            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colVars                   | 1.289797| 1.271197| 1.271105| 1.270078| 1.270960|  1.171597|
|4  |genefilter::rowVars(t(.)) | 4.611033| 4.456015| 5.245179| 4.360386| 4.349400| 33.560807|
|3  |apply+var                 | 8.540592| 8.244309| 8.922212| 8.048534| 8.084744| 32.887142|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.054594| 0.057756| 0.0600162| 0.0600800| 0.0607815| 0.076888|
|2  |rowVarRowMeans      | 0.076702| 0.081896| 0.1027091| 0.0831955| 0.0846540| 1.995074|
|4  |genefilter::rowVars | 0.172798| 0.182915| 0.2025428| 0.1843795| 0.1858590| 2.039769|
|3  |apply+var           | 0.359318| 0.378505| 0.4185148| 0.3809900| 0.3849405| 2.296371|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowVarRowMeans      | 1.404953| 1.417965| 1.711357| 1.384745| 1.392759| 25.94779|
|4  |genefilter::rowVars | 3.165146| 3.167030| 3.374804| 3.068900| 3.057822| 26.52909|
|3  |apply+var           | 6.581639| 6.553518| 6.973366| 6.341378| 6.333185| 29.86644|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colVars | 52.349| 53.921| 55.91030| 55.517| 56.2565| 77.070|
|2  |rowVars | 54.594| 57.756| 60.01618| 60.080| 60.7815| 76.888|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.042885| 1.071123| 1.073437| 1.082191| 1.080435| 0.9976385|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733372 92.6    2637877 140.9  2637877 140.9
Vcells 1845081 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733366 92.6    2637877 140.9  2637877 140.9
Vcells 1855124 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|2  |colVarColMeans            |  0.049077|  0.0519445|  0.0643337|  0.0622525|  0.0773450|  0.087075|
|1  |colVars                   |  0.050028|  0.0537290|  0.0641438|  0.0689445|  0.0714360|  0.099345|
|4  |genefilter::rowVars(t(.)) |  0.209875|  0.2144505|  0.2375602|  0.2402535|  0.2557015|  0.318390|
|3  |apply+var                 | 17.050794| 17.3389435| 18.4454445| 17.8352805| 19.4715600| 21.683319|


|   |expr                      |        min|         lq|        mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|-----------:|----------:|----------:|----------:|
|2  |colVarColMeans            |   1.000000|   1.000000|   1.0000000|   1.000000|   1.000000|   1.000000|
|1  |colVars                   |   1.019378|   1.034354|   0.9970471|   1.107498|   0.923602|   1.140913|
|4  |genefilter::rowVars(t(.)) |   4.276443|   4.128454|   3.6926216|   3.859339|   3.305986|   3.656503|
|3  |apply+var                 | 347.429427| 333.797486| 286.7149416| 286.499024| 251.749434| 249.018880|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowVars             |  0.050265|  0.0532315|  0.0632022|  0.0624420|  0.0742275|  0.081255|
|2  |rowVarRowMeans      |  0.089647|  0.0914975|  0.0990256|  0.0952170|  0.1078080|  0.122323|
|4  |genefilter::rowVars |  0.188208|  0.1914650|  0.2058595|  0.2037005|  0.2166325|  0.241131|
|3  |apply+var           | 17.068148| 17.4659970| 18.5943946| 18.3325970| 19.4919320| 22.283743|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   1.783487|   1.718860|   1.566808|   1.524887|   1.452400|   1.505421|
|4  |genefilter::rowVars |   3.744315|   3.596837|   3.257160|   3.262235|   2.918494|   2.967583|
|3  |apply+var           | 339.563275| 328.113936| 294.205050| 293.594007| 262.597178| 274.244576|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 50.265| 53.2315| 63.20216| 62.4420| 74.2275| 81.255|
|1  |colVars | 50.028| 53.7290| 64.14377| 68.9445| 71.4360| 99.345|


|   |expr    |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colVars | 0.995285| 1.009346| 1.014898| 1.104137| 0.9623926| 1.222633|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733405 92.6    2637877 140.9  2637877 140.9
Vcells 1846407 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733399 92.6    2637877 140.9  2637877 140.9
Vcells 1946450 14.9    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|       mean|    median|         uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|----------:|----------:|
|2  |colVarColMeans            |  0.255232|  0.269205|  0.5145374|  0.292662|  0.3422855|   2.652538|
|1  |colVars                   |  0.484763|  0.501311|  0.5128874|  0.506866|  0.5193675|   0.621424|
|4  |genefilter::rowVars(t(.)) |  1.618357|  1.678972|  4.8315388|  1.781093|  3.6686055| 121.049037|
|3  |apply+var                 | 19.034111| 19.283378| 21.3933292| 19.669210| 21.1408715| 140.302571|


|   |expr                      |       min|        lq|       mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.899303|  1.862191|  0.9967933|  1.731916|  1.517352|  0.2342752|
|4  |genefilter::rowVars(t(.)) |  6.340729|  6.236781|  9.3900637|  6.085836| 10.717969| 45.6351754|
|3  |apply+var                 | 74.575723| 71.630830| 41.5777940| 67.207941| 61.763854| 52.8937082|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|     median|         uq|        max|
|:--|:-------------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |  0.489004|  0.506350|  0.5524246|  0.5195710|  0.6322930|   0.682350|
|2  |rowVarRowMeans      |  0.613867|  0.626834|  2.0003621|  0.6373685|  0.6565635| 120.395341|
|4  |genefilter::rowVars |  1.463287|  1.479716|  2.1350048|  1.5067370|  3.4547545|   3.891777|
|3  |apply+var           | 19.057117| 19.283680| 20.2286451| 19.5862585| 21.2198970|  24.349262|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.255342|  1.237946|  3.621059|  1.226721|  1.038385| 176.442208|
|4  |genefilter::rowVars |  2.992383|  2.922319|  3.864790|  2.899964|  5.463851|   5.703491|
|3  |apply+var           | 38.971291| 38.083697| 36.617932| 37.696982| 33.560228|  35.684417|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colVars | 484.763| 501.311| 512.8874| 506.866| 519.3675| 621.424|
|2  |rowVars | 489.004| 506.350| 552.4246| 519.571| 632.2930| 682.350|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.008749| 1.010052| 1.077087| 1.025066| 1.217429| 1.098043|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733440 92.6    2637877 140.9  2637877 140.9
Vcells 1846430 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733434 92.6    2637877 140.9  2637877 140.9
Vcells 1946473 14.9    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|        max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|2  |colVarColMeans            | 0.262261| 0.2787380| 0.4793778| 0.2890130| 0.302702|   2.360439|
|1  |colVars                   | 0.480335| 0.4862025| 0.5038744| 0.4977275| 0.503395|   0.684752|
|4  |genefilter::rowVars(t(.)) | 1.618959| 1.6697965| 4.7443597| 1.7520910| 3.491067| 122.915902|
|3  |apply+var                 | 3.276352| 3.3277925| 3.8029605| 3.3924755| 3.698717|   5.787041|


|   |expr                      |       min|        lq|     mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|--------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.831515|  1.744299| 1.051101|  1.722163|  1.663005|  0.2900952|
|4  |genefilter::rowVars(t(.)) |  6.173083|  5.990559| 9.896911|  6.062326| 11.533014| 52.0733228|
|3  |apply+var                 | 12.492715| 11.938783| 7.933117| 11.738141| 12.219003|  2.4516800|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|        max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |rowVars             | 0.480862| 0.4921425| 0.5419088| 0.5065795| 0.544113|   2.576415|
|2  |rowVarRowMeans      | 0.611776| 0.6230355| 0.7928536| 0.6304460| 0.681553|   2.586674|
|4  |genefilter::rowVars | 1.460922| 1.4866400| 3.2661630| 1.5417425| 3.255009| 122.516557|
|3  |apply+var           | 3.319836| 3.3784090| 5.0825550| 3.4829420| 3.765957| 126.374776|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.272249| 1.265966| 1.463076| 1.244515| 1.252595|  1.003982|
|4  |genefilter::rowVars | 3.038131| 3.020751| 6.027145| 3.043436| 5.982230| 47.553114|
|3  |apply+var           | 6.903927| 6.864697| 9.378985| 6.875411| 6.921278| 49.050629|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colVars | 480.335| 486.2025| 503.8744| 497.7275| 503.395|  684.752|
|2  |rowVars | 480.862| 492.1425| 541.9089| 506.5795| 544.113| 2576.415|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.001097| 1.012217| 1.075484| 1.017785| 1.080887| 3.762552|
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
Total processing time was 36.95 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:54:14 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



