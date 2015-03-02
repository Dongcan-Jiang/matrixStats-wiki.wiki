





[matrixStats]: Benchmark report

---------------------------------------



# colSums() and rowSums() benchmarks

This report benchmark the performance of colSums() and rowSums() against alternative methods.

## Alternative methods

* .colSums() and .rowSums()
* apply() + sum()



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
Ncells  805066   43    1442291 77.1  1442291  77.1
Vcells 1168548    9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803087 42.9    1442291 77.1  1442291  77.1
Vcells 1162772  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.colSums  | 0.002311| 0.003465| 0.0040276| 0.0038510| 0.004620| 0.015015|   100|a   |
|1  |colSums   | 0.005390| 0.006545| 0.0081735| 0.0078925| 0.009625| 0.019634|   100| b  |
|3  |apply+sum | 0.056974| 0.059091| 0.0615089| 0.0596690| 0.061016| 0.213651|   100|  c |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colSums   |  2.332324|  1.888889|  2.029367|  2.049468|  2.083333|  1.307626|   100| b  |
|3  |apply+sum | 24.653397| 17.053680| 15.271768| 15.494417| 13.206926| 14.229171|   100|  c |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |.rowSums  | 0.004235| 0.005390| 0.0061948| 0.006160| 0.006930| 0.020403|   100|a   |
|1  |rowSums   | 0.008470| 0.010394| 0.0121731| 0.011550| 0.013859| 0.026563|   100| b  |
|3  |apply+sum | 0.083151| 0.085845| 0.0884210| 0.086616| 0.087771| 0.243292|   100|  c |


|   |expr      |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |.rowSums  |  1.00000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a   |
|1  |rowSums   |  2.00000|  1.928386|  1.965039|  1.87500|  1.999856|  1.301916|   100| b  |
|3  |apply+sum | 19.63424| 15.926716| 14.273311| 14.06104| 12.665368| 11.924325|   100|  c |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x10,benchmark.png)
![](figures/rowSums,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |  min|     lq|     mean|  median|     uq|    max| neval|cld |
|:-------|----:|------:|--------:|-------:|------:|------:|-----:|:---|
|colSums | 5.39|  6.545|  8.17352|  7.8925|  9.625| 19.634|   100|a   |
|rowSums | 8.47| 10.394| 12.17312| 11.5500| 13.859| 26.563|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 1.571429| 1.588083| 1.489336| 1.463415| 1.439896| 1.352908|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803154 42.9    1442291 77.1  1442291  77.1
Vcells 1163958  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803148 42.9    1442291 77.1  1442291  77.1
Vcells 1169001  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.013474| 0.016169| 0.0233792| 0.0250225| 0.0296425| 0.038496|   100|a   |
|1  |colSums   | 0.015784| 0.021174| 0.0304854| 0.0319520| 0.0377260| 0.056974|   100|a   |
|3  |apply+sum | 0.385725| 0.399391| 0.6284843| 0.5262330| 0.7073540| 7.863068|   100| b  |


|   |expr      |       min|        lq|      mean|    median|       uq|        max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|--------:|----------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   1.000000|   100|a   |
|1  |colSums   |  1.171441|  1.309543|  1.303957|  1.276931|  1.27270|   1.479998|   100|a   |
|3  |apply+sum | 28.627356| 24.701033| 26.882233| 21.030393| 23.86283| 204.256754|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.rowSums  | 0.034646| 0.049660| 0.0513961| 0.0515850| 0.055434| 0.125111|   100|a   |
|1  |rowSums   | 0.038496| 0.056974| 0.0617091| 0.0587065| 0.067368| 0.131655|   100|a   |
|3  |apply+sum | 0.390729| 0.714668| 0.7791091| 0.7652890| 0.781650| 5.697318|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowSums   |  1.111124|  1.147282|  1.200656|  1.138054|  1.215283|  1.052306|   100|a   |
|3  |apply+sum | 11.277752| 14.391220| 15.158908| 14.835495| 14.100552| 45.538106|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x100,benchmark.png)
![](figures/rowSums,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colSums | 15.784| 21.174| 30.48544| 31.9520| 37.726|  56.974|   100|a   |
|rowSums | 38.496| 56.974| 61.70908| 58.7065| 67.368| 131.655|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.438925| 2.690753| 2.024215| 1.837334| 1.785718| 2.310791|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803194 42.9    1442291 77.1  1442291  77.1
Vcells 1164442  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803188 42.9    1442291 77.1  1442291  77.1
Vcells 1169485  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.012319| 0.013667| 0.0180053| 0.015014| 0.0238685| 0.033492|   100|a   |
|1  |colSums   | 0.015014| 0.016939| 0.0240528| 0.020788| 0.0290650| 0.102014|   100|a   |
|3  |apply+sum | 0.228278| 0.235978| 0.3022705| 0.305269| 0.3560830| 0.549330|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colSums   |  1.218768|  1.239409|  1.335878|  1.384574|  1.217714|  3.045921|   100|a   |
|3  |apply+sum | 18.530562| 17.266262| 16.787883| 20.332290| 14.918533| 16.401827|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowSums  | 0.042730| 0.053125| 0.0553227| 0.0542800| 0.0560115| 0.113177|   100|a   |
|1  |rowSums   | 0.051200| 0.060053| 0.0635028| 0.0625560| 0.0658280| 0.100858|   100|a   |
|3  |apply+sum | 0.307195| 0.411324| 0.4430829| 0.4602135| 0.4854280| 0.583976|   100| b  |


|   |expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |rowSums   | 1.198221| 1.130409| 1.147863| 1.152469| 1.175259| 0.8911528|   100|a   |
|3  |apply+sum | 7.189211| 7.742569| 8.009065| 8.478510| 8.666577| 5.1598470|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x10,benchmark.png)
![](figures/rowSums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|------:|------:|-------:|-----:|:---|
|colSums | 15.014| 16.939| 24.05285| 20.788| 29.065| 102.014|   100|a   |
|rowSums | 51.200| 60.053| 63.50284| 62.556| 65.828| 100.858|   100| b  |


|expr    |     min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colSums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowSums | 3.41015| 3.545251| 2.640138| 3.009236| 2.264855| 0.9886682|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803224 42.9    1442291 77.1  1442291  77.1
Vcells 1165122  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803218 42.9    1442291 77.1  1442291  77.1
Vcells 1170165  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.013860| 0.0275255| 0.0319753| 0.030798| 0.0398435| 0.050430|   100|a   |
|1  |colSums   | 0.017709| 0.0348390| 0.0433198| 0.037342| 0.0619780| 0.074297|   100|a   |
|3  |apply+sum | 1.957876| 2.4954640| 3.2442726| 3.497884| 3.6755405| 6.933404|   100| b  |


|   |expr      |        min|        lq|       mean|     median|        uq|       max| neval|cld |
|:--|:---------|----------:|---------:|----------:|----------:|---------:|---------:|-----:|:---|
|2  |.colSums  |   1.000000|  1.000000|   1.000000|   1.000000|  1.000000|   1.00000|   100|a   |
|1  |colSums   |   1.277706|  1.265699|   1.354791|   1.212481|  1.555536|   1.47327|   100|a   |
|3  |apply+sum | 141.260895| 90.660079| 101.461930| 113.575037| 92.249438| 137.48570|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.rowSums  | 0.036572| 0.051970| 0.0588488| 0.0552415| 0.069100| 0.204026|   100|a   |
|1  |rowSums   | 0.039651| 0.060246| 0.0706400| 0.0650580| 0.090465| 0.112022|   100|a   |
|3  |apply+sum | 1.930929| 2.631353| 3.3010033| 3.5025030| 3.747911| 6.947263|   100| b  |


|   |expr      |      min|        lq|      mean|    median|       uq|        max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|--------:|----------:|-----:|:---|
|2  |.rowSums  |  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.0000000|   100|a   |
|1  |rowSums   |  1.08419|  1.159246|  1.200365|  1.177701|  1.30919|  0.5490575|   100|a   |
|3  |apply+sum | 52.79801| 50.632153| 56.092968| 63.403474| 54.23895| 34.0508710|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x1000,benchmark.png)
![](figures/rowSums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|------:|------:|-------:|-----:|:---|
|colSums | 17.709| 34.839| 43.31982| 37.342| 61.978|  74.297|   100|a   |
|rowSums | 39.651| 60.246| 70.64002| 65.058| 90.465| 112.022|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.239031| 1.729269| 1.630663| 1.742221| 1.459631| 1.507759|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803268 42.9    1442291 77.1  1442291  77.1
Vcells 1165588  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803262 42.9    1442291 77.1  1442291  77.1
Vcells 1215631  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|2  |.colSums  | 0.112792| 0.1551375| 0.2085304| 0.2207715| 0.245217|  0.284867|   100|a   |
|1  |colSums   | 0.118951| 0.1661090| 0.2117256| 0.2280855| 0.262924|  0.314508|   100|a   |
|3  |apply+sum | 3.750991| 5.1824420| 6.8285818| 6.6439190| 7.279478| 14.064290|   100| b  |


|   |expr      |       min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   100|a   |
|1  |colSums   |  1.054605|  1.070721|  1.015322|  1.033129|  1.07221|  1.104052|   100|a   |
|3  |apply+sum | 33.255825| 33.405476| 32.746211| 30.094097| 29.68586| 49.371426|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|        max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|---------:|----------:|-----:|:---|
|2  |.rowSums  | 0.322592| 0.326442| 0.3800120| 0.347999| 0.4401955|   0.607073|   100|a   |
|1  |rowSums   | 0.327982| 0.349154| 0.4065584| 0.370904| 0.4731095|   0.554719|   100|a   |
|3  |apply+sum | 3.677466| 4.906045| 7.6819590| 5.896339| 7.3776410| 137.964380|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|1  |rowSums   |  1.016708|  1.069574|  1.069857|  1.065819|  1.074771|   0.91376|   100|a   |
|3  |apply+sum | 11.399743| 15.028841| 20.215041| 16.943552| 16.759919| 227.26160|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x1000,benchmark.png)
![](figures/rowSums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:-------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colSums | 118.951| 166.109| 211.7256| 228.0855| 262.9240| 314.508|   100|a   |
|rowSums | 327.982| 349.154| 406.5584| 370.9040| 473.1095| 554.719|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.757287| 2.101957| 1.920214| 1.626162| 1.799415| 1.763767|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803299 43.0    1442291 77.1  1442291  77.1
Vcells 1166132  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803293 43.0    1442291 77.1  1442291  77.1
Vcells 1216175  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.105478| 0.110675| 0.1823497| 0.1882435| 0.2511830| 0.283712|   100|a   |
|1  |colSums   | 0.111253| 0.140509| 0.2052583| 0.2230815| 0.2613845| 0.305654|   100|a   |
|3  |apply+sum | 2.018699| 2.107431| 3.4814466| 3.6478240| 3.7910265| 7.685219|   100| b  |


|   |expr      |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colSums   |  1.054751|  1.269564|  1.12563|  1.185069|  1.040614|  1.077339|   100|a   |
|3  |apply+sum | 19.138579| 19.041617| 19.09214| 19.378220| 15.092687| 27.088100|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowSums  | 0.323747| 0.4184455| 0.4436525| 0.4715695| 0.4836955| 0.504291|   100|a   |
|1  |rowSums   | 0.330677| 0.3672470| 0.4613528| 0.4904320| 0.5146845| 0.550485|   100|a   |
|3  |apply+sum | 2.049110| 3.2299555| 3.8285941| 3.6961355| 4.0183415| 8.714971|   100| b  |


|   |expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |rowSums   | 1.021406| 0.877646| 1.039897| 1.039999| 1.064067|  1.091602|   100|a   |
|3  |apply+sum | 6.329356| 7.718940| 8.629713| 7.837944| 8.307585| 17.281631|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x100,benchmark.png)
![](figures/rowSums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:-------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colSums | 111.253| 140.509| 205.2583| 223.0815| 261.3845| 305.654|   100|a   |
|rowSums | 330.677| 367.247| 461.3528| 490.4320| 514.6845| 550.485|   100| b  |


|expr    |      min|      lq|     mean|   median|      uq|      max| neval|cld |
|:-------|--------:|-------:|--------:|--------:|-------:|--------:|-----:|:---|
|colSums | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowSums | 2.972297| 2.61369| 2.247669| 2.198443| 1.96907| 1.801007|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x100,benchmark.png)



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
Ncells  803345 43.0    1442291 77.1  1442291  77.1
Vcells 1281852  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803330 43.0    1442291 77.1  1442291  77.1
Vcells 1281980  9.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.002310| 0.003466| 0.0048745| 0.004236| 0.0057750| 0.015399|   100|a   |
|1  |colSums   | 0.005005| 0.006546| 0.0099444| 0.009047| 0.0113575| 0.028873|   100|a   |
|3  |apply+sum | 0.055049| 0.057744| 0.0749206| 0.059091| 0.1010515| 0.266389|   100| b  |


|   |expr      |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colSums   |  2.166667|  1.888632|  2.04009|  2.135741|  1.966667|  1.874992|   100|a   |
|3  |apply+sum | 23.830736| 16.660127| 15.37000| 13.949717| 17.498095| 17.299110|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.rowSums  | 0.002696| 0.0042350| 0.0053941| 0.005390| 0.0065450| 0.011164|   100|a   |
|1  |rowSums   | 0.005775| 0.0082775| 0.0107065| 0.010395| 0.0138595| 0.019633|   100|a   |
|3  |apply+sum | 0.053894| 0.0585140| 0.0826275| 0.090080| 0.0927745| 0.265234|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowSums   |  2.142062|  1.954546|  1.984863|  1.928571|  2.117571|  1.758599|   100|a   |
|3  |apply+sum | 19.990356| 13.816765| 15.318146| 16.712430| 14.174866| 23.757972|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x10,benchmark.png)
![](figures/rowSums,double,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|     lq|     mean| median|      uq|    max| neval|cld |
|:-------|-----:|------:|--------:|------:|-------:|------:|-----:|:---|
|colSums | 5.005| 6.5460|  9.94436|  9.047| 11.3575| 28.873|   100|a   |
|rowSums | 5.775| 8.2775| 10.70653| 10.395| 13.8595| 19.633|   100|a   |


|expr    |      min|       lq|     mean| median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|------:|--------:|---------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000|  1.000| 1.000000| 1.0000000|   100|a   |
|rowSums | 1.153846| 1.264513| 1.076643|  1.149| 1.220295| 0.6799778|   100|a   |
_Figure: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803370 43.0    1442291 77.1  1442291  77.1
Vcells 1282654  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803364 43.0    1442291 77.1  1442291  77.1
Vcells 1292697  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.colSums  | 0.010780| 0.0138590| 0.0164885| 0.0161690| 0.018479| 0.026563|   100|a   |
|1  |colSums   | 0.014244| 0.0171310| 0.0240913| 0.0234830| 0.029065| 0.043116|   100|a   |
|3  |apply+sum | 0.388035| 0.4005455| 0.5792949| 0.5666535| 0.647878| 4.969755|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|1  |colSums   |  1.321336|  1.236092|  1.461098|  1.452347|  1.572866|   1.62316|   100|a   |
|3  |apply+sum | 35.995826| 28.901472| 35.133227| 35.045674| 35.060231| 187.09314|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |.rowSums  | 0.026178| 0.0296430| 0.0363521| 0.037726| 0.039651| 0.088925|   100|a   |
|1  |rowSums   | 0.029642| 0.0325300| 0.0452484| 0.044848| 0.048120| 0.252916|   100|a   |
|3  |apply+sum | 0.390345| 0.4101695| 0.5821051| 0.468682| 0.713898| 4.902003|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|1  |rowSums   |  1.132325|  1.097392|  1.244726|  1.188782|  1.213589|  2.84415|   100|a   |
|3  |apply+sum | 14.911185| 13.836977| 16.012961| 12.423315| 18.004540| 55.12514|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x100,benchmark.png)
![](figures/rowSums,double,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|------:|------:|-------:|-----:|:---|
|colSums | 14.244| 17.131| 24.09134| 23.483| 29.065|  43.116|   100|a   |
|rowSums | 29.642| 32.530| 45.24843| 44.848| 48.120| 252.916|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.081017| 1.898897| 1.878203| 1.909807| 1.655599| 5.865943|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803410 43.0    1442291 77.1  1442291  77.1
Vcells 1283593  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803404 43.0    1442291 77.1  1442291  77.1
Vcells 1293636  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.011550| 0.015014| 0.0171005| 0.016939| 0.0184790| 0.027333|   100|a   |
|1  |colSums   | 0.016169| 0.021558| 0.0258622| 0.023483| 0.0265630| 0.110483|   100|a   |
|3  |apply+sum | 0.234053| 0.243099| 0.3650488| 0.356853| 0.3953485| 3.622417|   100| b  |


|   |expr      |       min|       lq|      mean|    median|       uq|       max| neval|cld |
|:--|:---------|---------:|--------:|---------:|---------:|--------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|   1.00000|   100|a   |
|1  |colSums   |  1.399913|  1.43586|  1.512362|  1.386327|  1.43747|   4.04211|   100|a   |
|3  |apply+sum | 20.264329| 16.19149| 21.347223| 21.066946| 21.39447| 132.52907|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.rowSums  | 0.027718| 0.0390735| 0.0403056| 0.0409985| 0.043308| 0.085076|   100|a   |
|1  |rowSums   | 0.032337| 0.0465800| 0.0495368| 0.0496600| 0.053124| 0.085460|   100|a   |
|3  |apply+sum | 0.240982| 0.3632045| 0.4081060| 0.3874570| 0.422680| 3.210516|   100| b  |


|   |expr      |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |.rowSums  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |rowSums   | 1.166643| 1.192112|  1.229032| 1.211264| 1.226656|  1.004514|   100|a   |
|3  |apply+sum | 8.694062| 9.295418| 10.125300| 9.450517| 9.759860| 37.737035|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x10,benchmark.png)
![](figures/rowSums,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|     uq|     max| neval|cld |
|:-------|------:|------:|--------:|------:|------:|-------:|-----:|:---|
|colSums | 16.169| 21.558| 25.86219| 23.483| 26.563| 110.483|   100|a   |
|rowSums | 32.337| 46.580| 49.53685| 49.660| 53.124|  85.460|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowSums | 1.999938| 2.160683| 1.915416| 2.114721| 1.999925| 0.7735127|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803440 43.0    1442291 77.1  1442291  77.1
Vcells 1283611  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803434 43.0    1442291 77.1  1442291  77.1
Vcells 1293654  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colSums  | 0.011549| 0.0180940| 0.0272403| 0.0244455| 0.0388815| 0.051969|   100|a   |
|1  |colSums   | 0.015784| 0.0257925| 0.0388120| 0.0281030| 0.0538940| 0.077377|   100|a   |
|3  |apply+sum | 1.960956| 2.3316665| 3.3081904| 3.6224170| 3.7230820| 7.207107|   100| b  |


|   |expr      |        min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:---------|----------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|2  |.colSums  |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|   100|a   |
|1  |colSums   |   1.366698|   1.425472|   1.424802|   1.149619|  1.386109|   1.488907|   100|a   |
|3  |apply+sum | 169.794441| 128.864071| 121.444801| 148.183388| 95.754588| 138.680887|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowSums  | 0.028488| 0.0354165| 0.0429618| 0.0408060| 0.0502375| 0.066983|   100|a   |
|1  |rowSums   | 0.032337| 0.0354170| 0.0552880| 0.0517775| 0.0700625| 0.088925|   100|a   |
|3  |apply+sum | 1.915916| 2.0727845| 2.8172356| 2.4282895| 3.6437810| 4.798066|   100| b  |


|   |expr      |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a   |
|1  |rowSums   |  1.135109|  1.000014|  1.286912|  1.26887|  1.394626|  1.327576|   100|a   |
|3  |apply+sum | 67.253440| 58.525955| 65.575393| 59.50815| 72.531097| 71.631100|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x1000,benchmark.png)
![](figures/rowSums,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|    max| neval|cld |
|:-------|------:|-------:|--------:|-------:|-------:|------:|-----:|:---|
|colSums | 15.784| 25.7925| 38.81201| 28.1030| 53.8940| 77.377|   100|a   |
|rowSums | 32.337| 35.4170| 55.28805| 51.7775| 70.0625| 88.925|   100| b  |


|expr    |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.04872| 1.373151| 1.424509| 1.842419| 1.300006| 1.149243|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803484 43.0    1442291 77.1  1442291  77.1
Vcells 1284743  9.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803478 43.0    1442291 77.1  1442291  77.1
Vcells 1384786 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|        max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|--------:|----------:|-----:|:---|
|2  |.colSums  | 0.089695| 0.119722| 0.1549179| 0.1393540| 0.199792|   0.242907|   100|a   |
|1  |colSums   | 0.095469| 0.132810| 0.1722678| 0.1507105| 0.220964|   0.302190|   100|a   |
|3  |apply+sum | 3.767545| 6.012017| 8.6830931| 6.7557490| 7.702542| 148.517505|   100| b  |


|   |expr      |       min|       lq|      mean|    median|       uq|        max| neval|cld |
|:--|:---------|---------:|--------:|---------:|---------:|--------:|----------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|   1.000000|   100|a   |
|1  |colSums   |  1.064374|  1.10932|  1.111994|  1.081494|  1.10597|   1.244056|   100|a   |
|3  |apply+sum | 42.003958| 50.21648| 56.049633| 48.479046| 38.55281| 611.417147|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowSums  | 0.239057| 0.2452170| 0.3039682| 0.3139305| 0.3381835|  0.563958|   100|a   |
|1  |rowSums   | 0.244446| 0.2725485| 0.3258798| 0.3279810| 0.3695565|  0.422295|   100|a   |
|3  |apply+sum | 3.947317| 6.4837785| 8.1458438| 7.5706960| 9.3743970| 15.473991|   100| b  |


|   |expr      |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|1  |rowSums   |  1.022543|  1.111458|  1.072085|  1.044757|  1.092769|  0.7488058|   100|a   |
|3  |apply+sum | 16.512033| 26.440983| 26.798338| 24.115835| 27.719853| 27.4381975|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x1000,benchmark.png)
![](figures/rowSums,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colSums |  95.469| 132.8100| 172.2678| 150.7105| 220.9640| 302.190|   100|a   |
|rowSums | 244.446| 272.5485| 325.8798| 327.9810| 369.5565| 422.295|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowSums | 2.560475| 2.052169| 1.891704| 2.176232| 1.672474| 1.397449|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803515 43.0    1442291 77.1  1442291  77.1
Vcells 1284762  9.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803509 43.0    1442291 77.1  1442291  77.1
Vcells 1384805 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|        max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|--------:|----------:|-----:|:---|
|2  |.colSums  | 0.101628| 0.107980| 0.1440353| 0.1179895| 0.190938|   0.247912|   100|a   |
|1  |colSums   | 0.107788| 0.118759| 0.2025675| 0.1443590| 0.212688|   3.826827|   100|a   |
|3  |apply+sum | 2.134955| 3.124287| 5.5645011| 3.6942110| 4.558817| 133.943923|   100| b  |


|   |expr      |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.00000|   100|a   |
|1  |colSums   |  1.060613|  1.099824|  1.406374|  1.22349|  1.113911|  15.43623|   100|a   |
|3  |apply+sum | 21.007547| 28.933937| 38.632896| 31.30966| 23.875902| 540.28818|   100| b  |
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |.rowSums  | 0.244061| 0.2608065| 0.3105702| 0.311236| 0.3472295|  0.409592|   100|a   |
|1  |rowSums   | 0.250606| 0.3044995| 0.3364121| 0.330099| 0.3803350|  0.546251|   100|a   |
|3  |apply+sum | 2.213870| 3.4051110| 4.8872864| 4.486638| 6.0048960| 10.190115|   100| b  |


|   |expr      |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowSums  | 1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowSums   | 1.026817|  1.16753|  1.083208|  1.060607|  1.095342|  1.333647|   100|a   |
|3  |apply+sum | 9.070970| 13.05608| 15.736495| 14.415551| 17.293738| 24.878696|   100| b  |
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x100,benchmark.png)
![](figures/rowSums,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|      uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|-------:|-------:|--------:|-----:|:---|
|colSums | 107.788| 118.7590| 202.5675| 144.359| 212.688| 3826.827|   100|a   |
|rowSums | 250.606| 304.4995| 336.4121| 330.099| 380.335|  546.251|   100| b  |


|expr    |     min|       lq|     mean|   median|      uq|       max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|colSums | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|rowSums | 2.32499| 2.564012| 1.660741| 2.286653| 1.78823| 0.1427425|   100| b  |
_Figure: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x100,benchmark.png)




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
Total processing time was 40.56 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:32:22 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



