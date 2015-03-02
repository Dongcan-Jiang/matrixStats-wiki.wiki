





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks

This report benchmark the performance of colMedians() and rowMedians() against alternative methods.

## Alternative methods

* apply() + median()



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
Ncells  653741 35.0    1168576 62.5  1168576  62.5
Vcells 1016713  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652224 34.9    1168576 62.5  1168576  62.5
Vcells 1012309  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|colMedians   | 0.008470| 0.010395| 0.0194450| 0.0171315| 0.0196335| 0.074682|   100|a   |
|apply+median | 0.479654| 0.492357| 0.5612829| 0.4994785| 0.5183410| 1.450892|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+median | 56.62975| 47.36479| 28.86521| 29.15556| 26.40085| 19.4276|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowMedians   | 0.010010| 0.0180940| 0.0315748| 0.0227135| 0.040614| 0.078531|   100|a   |
|apply+median | 0.510835| 0.8297685| 0.8688803| 0.8638380| 0.941213| 1.146778|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|   100|a   |
|apply+median | 51.03247| 45.85877| 27.51811| 38.03192| 23.1746| 14.60287|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+10x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x10,benchmark.png)
![](figures/rowMedians,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|     lq|     mean|  median|      uq|    max| neval|cld |
|:----------|-----:|------:|--------:|-------:|-------:|------:|-----:|:---|
|colMedians |  8.47| 10.395| 19.44496| 17.1315| 19.6335| 74.682|   100|a   |
|rowMedians | 10.01| 18.094| 31.57485| 22.7135| 40.6140| 78.531|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMedians | 1.181818| 1.740644| 1.623806| 1.325832| 2.068607| 1.051538|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652285 34.9    1168576 62.5  1168576  62.5
Vcells 1013338  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652279 34.9    1168576 62.5  1168576  62.5
Vcells 1018381  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|colMedians   | 0.170920| 0.2099935| 0.2576929| 0.2294335| 0.271586|  1.279973|   100|a   |
|apply+median | 4.833097| 5.7269595| 7.5619920| 7.7258320| 8.093463| 17.647055|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+median | 28.27695| 27.27208| 29.34498| 33.67351| 29.80074| 13.78705|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|rowMedians   | 0.170535| 0.173038| 0.2143278| 0.210955| 0.235015|  0.308734|   100|a   |
|apply+median | 4.892380| 5.231716| 6.5291185| 5.985264| 7.842088| 13.085738|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+median | 28.68842| 30.23449| 30.46324| 28.37223| 33.36846| 42.38515|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+100x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x100,benchmark.png)
![](figures/rowMedians,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:----------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowMedians | 170.535| 173.0380| 214.3278| 210.9550| 235.015|  308.734|   100|a   |
|1  |colMedians | 170.920| 209.9935| 257.6929| 229.4335| 271.586| 1279.973|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMedians | 1.002258| 1.213569| 1.202331| 1.087595| 1.155611| 4.145876|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652320 34.9    1168576 62.5  1168576  62.5
Vcells 1013572  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652314 34.9    1168576 62.5  1168576  62.5
Vcells 1018615  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colMedians   | 0.186703| 0.211918| 0.4126176| 0.235015| 0.265427| 13.046857|   100|a   |
|apply+median | 1.345030| 1.427795| 1.7780451| 1.499588| 1.782337|  9.332437|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|       max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|colMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|apply+median | 7.204116| 6.737488| 4.309183| 6.380818| 6.71498| 0.7153015|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowMedians   | 0.187473| 0.2107635| 0.2766404| 0.2361705| 0.258882| 2.295481|   100|a   |
|apply+median | 1.316158| 1.4751440| 1.7106666| 1.5498245| 1.624699| 5.300045|   100| b  |


|expr         |     min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|-------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+median | 7.02052| 6.999049| 6.18372| 6.562312| 6.275828| 2.308904|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+1000x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x10,benchmark.png)
![](figures/rowMedians,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|      uq|       max| neval|cld |
|:----------|-------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|colMedians | 186.703| 211.9180| 412.6176| 235.0150| 265.427| 13046.857|   100|a   |
|rowMedians | 187.473| 210.7635| 276.6404| 236.1705| 258.882|  2295.481|   100|a   |


|expr       |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:----------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|colMedians | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowMedians | 1.004124| 0.9945521| 0.6704521| 1.004917| 0.9753416| 0.1759413|   100|a   |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652358 34.9    1168576 62.5  1168576  62.5
Vcells 1014185  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652352 34.9    1168576 62.5  1168576  62.5
Vcells 1019228  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|         lq|       mean|    median|         uq|        max| neval|cld |
|:------------|---------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|colMedians   |  0.210186|  0.2527235|  0.2785728|  0.262924|  0.3062325|   0.879235|   100|a   |
|apply+median | 46.289931| 59.8659065| 73.9657146| 71.621241| 84.6459625| 162.323490|   100| b  |


|expr         |      min|      lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMedians   |   1.0000|   1.000|   1.0000|   1.0000|   1.0000|   1.000|   100|a   |
|apply+median | 220.2332| 236.883| 265.5167| 272.4028| 276.4108| 184.619|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|         lq|       mean|    median|         uq|        max| neval|cld |
|:------------|--------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|rowMedians   |  0.20980|  0.2588825|  0.2895093|  0.271008|  0.3324085|   0.652883|   100|a   |
|apply+median | 47.59993| 58.6573435| 69.9830052| 70.131278| 78.1198400| 150.694804|   100| b  |


|expr         |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   |   1.0000|   1.000|   1.0000|   1.0000|   1.0000|   1.0000|   100|a   |
|apply+median | 226.8824| 226.579| 241.7297| 258.7794| 235.0116| 230.8144|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+10x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x1000,benchmark.png)
![](figures/rowMedians,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:----------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colMedians | 210.186| 252.7235| 278.5728| 262.924| 306.2325| 879.235|   100|a   |
|rowMedians | 209.800| 258.8825| 289.5093| 271.008| 332.4085| 652.883|   100|a   |


|expr       |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMedians | 0.9981635| 1.024371| 1.039259| 1.030747| 1.085478| 0.742558|   100|a   |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652393 34.9    1168576 62.5  1168576  62.5
Vcells 1014579  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652387 34.9    1168576 62.5  1168576  62.5
Vcells 1064622  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colMedians   |  1.655302|  1.694376|  1.863293|  1.765591|  2.034289|  2.345525|   100|a   |
|apply+median | 51.429065| 58.857904| 67.063431| 67.653522| 73.594707| 91.114342|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+median | 31.06929| 34.73723| 35.99189| 38.31777| 36.17711| 38.84603|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowMedians   |  1.776948|  1.810054|  1.899471|  1.836038|  1.991367|  2.149198|   100|a   |
|apply+median | 51.765515| 59.993326| 66.591358| 65.409434| 71.926125| 93.794006|   100| b  |


|expr         |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:------------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|rowMedians   |  1.0000|  1.0000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+median | 29.1317| 33.1445| 35.05784| 35.62531| 36.11897| 43.6414|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+100x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x1000,benchmark.png)
![](figures/rowMedians,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.655302| 1.694376| 1.863293| 1.765591| 2.034289| 2.345525|   100|a   |
|rowMedians | 1.776948| 1.810054| 1.899471| 1.836038| 1.991367| 2.149198|   100|a   |


|expr       |      min|       lq|     mean| median|        uq|       max| neval|cld |
|:----------|--------:|--------:|--------:|------:|---------:|---------:|-----:|:---|
|colMedians | 1.000000| 1.000000| 1.000000| 1.0000| 1.0000000| 1.0000000|   100|a   |
|rowMedians | 1.073489| 1.068272| 1.019416| 1.0399| 0.9789005| 0.9162972|   100|a   |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652430 34.9    1168576 62.5  1168576  62.5
Vcells 1015119  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652424 34.9    1168576 62.5  1168576  62.5
Vcells 1065162  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|        max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|colMedians   | 1.469370| 1.516334|  1.663117|  1.658382|  1.712276|   2.144963|   100|a   |
|apply+median | 8.491698| 9.634433| 13.265980| 12.475008| 13.554225| 127.677644|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|   100|a   |
|apply+median | 5.779142| 6.353765| 7.976577| 7.522397| 7.915914| 59.5244|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowMedians   | 1.601409| 1.677630|  1.852764|  1.706886|  2.064894|  3.63204|   100|a   |
|apply+median | 8.713817| 9.813629| 12.027568| 11.819239| 13.376570| 19.47058|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+median | 5.441344| 5.849698| 6.491688| 6.924446| 6.478092| 5.360784|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on integer+1000x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x100,benchmark.png)
![](figures/rowMedians,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.469370| 1.516334| 1.663117| 1.658382| 1.712276| 2.144963|   100|a   |
|rowMedians | 1.601409| 1.677630| 1.852764| 1.706886| 2.064894| 3.632040|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMedians | 1.089861| 1.106372| 1.114031| 1.029248| 1.205935| 1.693288|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x100,benchmark.png)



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
Ncells  652473 34.9    1168576 62.5  1168576  62.5
Vcells 1131472  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652458 34.9    1168576 62.5  1168576  62.5
Vcells 1131600  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|    median|        uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|---------:|---------:|--------:|-----:|:---|
|colMedians   | 0.010779| 0.012704| 0.024457| 0.0196340| 0.0311825| 0.068908|   100|a   |
|apply+median | 0.491972| 0.507563| 0.616801| 0.5171865| 0.7558575| 0.907337|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|   100|a   |
|apply+median | 45.64171| 39.95301| 25.21978| 26.34137| 24.2398| 13.16737|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   | 0.011164| 0.019826| 0.0330454| 0.025408| 0.042923| 0.071603|   100|a   |
|apply+median | 0.500441| 0.746811| 0.8329024| 0.910032| 0.931974| 1.175650|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|    max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|------:|-----:|:---|
|rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000|   100|a   |
|apply+median | 44.82632| 37.66826| 25.20482| 35.81675| 21.71269| 16.419|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+10x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x10,benchmark.png)
![](figures/rowMedians,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|     lq|     mean| median|      uq|    max| neval|cld |
|:----------|------:|------:|--------:|------:|-------:|------:|-----:|:---|
|colMedians | 10.779| 12.704| 24.45703| 19.634| 31.1825| 68.908|   100|a   |
|rowMedians | 11.164| 19.826| 33.04536| 25.408| 42.9230| 71.603|   100| b  |


|expr       |      min|       lq|    mean|   median|       uq|     max| neval|cld |
|:----------|--------:|--------:|-------:|--------:|--------:|-------:|-----:|:---|
|colMedians | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowMedians | 1.035718| 1.560611| 1.35116| 1.294082| 1.376509| 1.03911|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652501 34.9    1168576 62.5  1168576  62.5
Vcells 1131483  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652495 34.9    1168576 62.5  1168576  62.5
Vcells 1141526  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colMedians   | 0.431149| 0.4863905| 0.5844764| 0.587248| 0.683679|  0.79570|   100|a   |
|apply+median | 5.350474| 5.6980885| 7.3521575| 7.327597| 8.560220| 14.35339|   100| b  |


|expr         |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMedians   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+median | 12.4098| 11.71505| 12.57905| 12.47786| 12.52082| 18.0387|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|rowMedians   | 0.433074| 0.5880175| 0.6506807| 0.682909| 0.7040815|  0.794545|   100|a   |
|apply+median | 5.574518| 6.9828715| 8.0352928| 8.531925| 8.7245950| 15.984054|   100| b  |


|expr         |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowMedians   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|   100|a   |
|apply+median | 12.87198| 11.87528| 12.34906| 12.4935| 12.39146| 20.11724|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+100x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x100,benchmark.png)
![](figures/rowMedians,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:----------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colMedians | 431.149| 486.3905| 584.4764| 587.248| 683.6790| 795.700|   100|a   |
|rowMedians | 433.074| 588.0175| 650.6807| 682.909| 704.0815| 794.545|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMedians | 1.004465| 1.208941| 1.113271| 1.162897| 1.029842| 0.9985484|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652537 34.9    1168576 62.5  1168576  62.5
Vcells 1132309  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652531 34.9    1168576 62.5  1168576  62.5
Vcells 1142352  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|     mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|--------:|---------:|--------:|--------:|-----:|:---|
|colMedians   | 0.412286| 0.4596355| 0.566526| 0.5654985| 0.605148| 1.283437|   100|a   |
|apply+median | 1.186814| 1.3933415| 1.828840| 1.8437375| 1.979626| 5.761990|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|    max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|------:|-----:|:---|
|colMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|   100|a   |
|apply+median | 2.878618| 3.031405| 3.228166| 3.260376| 3.271309| 4.4895|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowMedians   | 0.411516| 0.4467405| 0.5389325| 0.561071| 0.6095755| 0.758745|   100|a   |
|apply+median | 1.191818| 1.3065345| 1.7189700| 1.795426| 1.9157240| 6.170811|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|apply+median | 2.896164| 2.924594| 3.189583| 3.199998| 3.142718| 8.132918|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+1000x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x10,benchmark.png)
![](figures/rowMedians,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMedians | 411.516| 446.7405| 538.9325| 561.0710| 609.5755|  758.745|   100|a   |
|1  |colMedians | 412.286| 459.6355| 566.5259| 565.4985| 605.1480| 1283.437|   100|a   |


|   |expr       |      min|       lq|   mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|------:|--------:|---------:|--------:|-----:|:---|
|2  |rowMedians | 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |colMedians | 1.001871| 1.028865| 1.0512| 1.007891| 0.9927367| 1.691526|   100|a   |
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652575 34.9    1168576 62.5  1168576  62.5
Vcells 1133296  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652569 34.9    1168576 62.5  1168576  62.5
Vcells 1143339  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|         lq|       mean|    median|         uq|        max| neval|cld |
|:------------|---------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|colMedians   |  0.399968|  0.4396185|  0.4943086|  0.486005|  0.5116045|   0.720249|   100|a   |
|apply+median | 44.194243| 47.9288720| 55.1038384| 51.599599| 56.7616380| 140.199038|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   100|a   |
|apply+median | 110.4944| 109.0238| 111.4766| 106.1709| 110.9483| 194.6536|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|         lq|       mean|    median|        uq|       max| neval|cld |
|:------------|---------:|----------:|----------:|---------:|---------:|---------:|-----:|:---|
|rowMedians   |  0.400738|  0.4357685|  0.4807545|  0.458866|  0.494859|  0.943908|   100|a   |
|apply+median | 43.899753| 47.3268050| 52.8655050| 49.102596| 52.588546| 87.362582|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|  1.00000|   100|a   |
|apply+median | 109.5473| 108.6054| 109.9636| 107.0086| 106.2698| 92.55413|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+10x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x1000,benchmark.png)
![](figures/rowMedians,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:--|:----------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowMedians | 400.738| 435.7685| 480.7545| 458.866| 494.8590| 943.908|   100|a   |
|1  |colMedians | 399.968| 439.6185| 494.3086| 486.005| 511.6045| 720.249|   100|a   |


|   |expr       |       min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:----------|---------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |colMedians | 0.9980785| 1.008835| 1.028194| 1.059144| 1.033839| 0.76305|   100|a   |
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652610 34.9    1168576 62.5  1168576  62.5
Vcells 1133319  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652604 34.9    1168576 62.5  1168576  62.5
Vcells 1233362  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|     mean|    median|        uq|        max| neval|cld |
|:------------|---------:|---------:|--------:|---------:|---------:|----------:|-----:|:---|
|colMedians   |  3.807964|  3.949628|  4.47261|  4.224677|  4.445641|   6.670096|   100|a   |
|apply+median | 50.292297| 56.368986| 67.09274| 62.817924| 74.333434| 144.502436|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colMedians   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+median | 13.20714| 14.27198| 15.0008| 14.86929| 16.72052| 21.66422|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowMedians   |  3.851849|  4.302053|  5.017694|  4.577102|  5.785087|   8.027444|   100|a   |
|apply+median | 53.299171| 62.038393| 76.754805| 72.911992| 84.104525| 157.428032|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+median | 13.83729| 14.42065| 15.29683| 15.92973| 14.53816| 19.61123|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+100x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x1000,benchmark.png)
![](figures/rowMedians,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 3.807964| 3.949628| 4.472610| 4.224677| 4.445641| 6.670096|   100|a   |
|rowMedians | 3.851849| 4.302053| 5.017694| 4.577102| 5.785087| 8.027444|   100| b  |


|expr       |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMedians | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMedians | 1.011524| 1.08923| 1.121871| 1.083421| 1.301294| 1.203498|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652647 34.9    1168576 62.5  1168576  62.5
Vcells 1134493  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652641 34.9    1168576 62.5  1168576  62.5
Vcells 1234536  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|colMedians   |  3.671306|  4.103416|  5.142484|  5.001129|  6.124809|   8.855094|   100|a   |
|apply+median | 11.592886| 14.651152| 19.293588| 17.774860| 20.229710| 130.963610|   100| b  |


|expr         |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colMedians   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|   100|a   |
|apply+median | 3.157701| 3.570476| 3.751803| 3.55417| 3.302913| 14.78964|   100| b  |
_Table: Benchmarking of rowMedians() and apply+median() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowMedians   |  4.007756|  4.226986|  4.823457|  4.376926|  5.046361|   8.616808|   100|a   |
|apply+median | 11.500112| 14.416330| 18.739023| 16.390759| 19.950235| 136.513490|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|rowMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.0000|   100|a   |
|apply+median | 2.869464| 3.410546| 3.884978| 3.744811| 3.95339| 15.8427|   100| b  |
_Figure: Benchmarking of colMedians() and apply+median() on double+1000x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x100,benchmark.png)
![](figures/rowMedians,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMedians | 4.007756| 4.226986| 4.823457| 4.376926| 5.046361| 8.616808|   100|a   |
|1  |colMedians | 3.671306| 4.103416| 5.142484| 5.001129| 6.124809| 8.855094|   100| b  |


|   |expr       |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowMedians | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colMedians | 0.9160503| 0.9707665| 1.066141| 1.142612| 1.213708| 1.027654|   100| b  |
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x100,benchmark.png)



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
Total processing time was 1.65 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMedians')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:19:16 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



