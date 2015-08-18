





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks on subsetted computation

This report benchmark the performance of colRanges() and rowRanges() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778441 41.6    1442291 77.1  1442291  77.1
Vcells 1110525  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777103 41.6    1442291 77.1  1442291  77.1
Vcells 1107068  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|     mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.002887| 0.0030390| 0.003418| 0.0031480| 0.0032835| 0.026158|
|2  |colRanges(X,rows,cols)  | 0.003214| 0.0033615| 0.003529| 0.0034795| 0.0036680| 0.005193|
|3  |colRanges(X[rows,cols]) | 0.004285| 0.0045075| 0.004686| 0.0046130| 0.0047960| 0.007523|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X,rows,cols)  | 1.113266| 1.106120| 1.032482| 1.105305| 1.117101| 0.1985244|
|3  |colRanges(X[rows,cols]) | 1.484240| 1.483218| 1.371003| 1.465375| 1.460636| 0.2875984|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.002953| 0.0032005| 0.0035987| 0.0032880| 0.0034385| 0.023011|
|2  |rowRanges(X,cols,rows)  | 0.003329| 0.0035475| 0.0037254| 0.0036795| 0.0038290| 0.005656|
|3  |rowRanges(X[cols,rows]) | 0.004382| 0.0045355| 0.0047270| 0.0046810| 0.0047980| 0.008397|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.127328| 1.108421| 1.035221| 1.119069| 1.113567| 0.2457955|
|3  |rowRanges(X[cols,rows]) | 1.483915| 1.417122| 1.313533| 1.423662| 1.395376| 0.3649124|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x10,benchmark.png)
![](figures/rowRanges_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colRanges_X_S | 2.887| 3.0390| 3.41795|  3.148| 3.2835| 26.158|
|2  |rowRanges_X_S | 2.953| 3.2005| 3.59866|  3.288| 3.4385| 23.011|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.022861| 1.053143| 1.052871| 1.044473| 1.047206| 0.8796926|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777170 41.6    1442291 77.1  1442291  77.1
Vcells 1110702  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777164 41.6    1442291 77.1  1442291  77.1
Vcells 1115785  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.012399| 0.0127535| 0.0130810| 0.0129150| 0.0130195| 0.022273|
|2  |colRanges(X,rows,cols)  | 0.018083| 0.0185985| 0.0196854| 0.0188310| 0.0189985| 0.044715|
|3  |colRanges(X[rows,cols]) | 0.028085| 0.0284950| 0.0289095| 0.0286735| 0.0290140| 0.037150|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.458424| 1.458306| 1.504879| 1.458072| 1.459234| 2.007588|
|3  |colRanges(X[rows,cols]) | 2.265102| 2.234289| 2.210028| 2.220170| 2.228503| 1.667939|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.017319| 0.0177275| 0.0179321| 0.017883| 0.0180980| 0.020111|
|2  |rowRanges(X,cols,rows)  | 0.020313| 0.0205885| 0.0210212| 0.020804| 0.0210520| 0.029163|
|3  |rowRanges(X[cols,rows]) | 0.034091| 0.0345815| 0.0352853| 0.034792| 0.0350295| 0.063476|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.172874| 1.161388| 1.172270| 1.163339| 1.163223| 1.450102|
|3  |rowRanges(X[cols,rows]) | 1.968416| 1.950726| 1.967724| 1.945535| 1.935545| 3.156283|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x100,benchmark.png)
![](figures/rowRanges_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colRanges_X_S | 12.399| 12.7535| 13.08104| 12.915| 13.0195| 22.273|
|2  |rowRanges_X_S | 17.319| 17.7275| 17.93205| 17.883| 18.0980| 20.111|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.396806| 1.390011| 1.370843| 1.384669| 1.390069| 0.9029318|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777204 41.6    1442291 77.1  1442291  77.1
Vcells 1111479  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777198 41.6    1442291 77.1  1442291  77.1
Vcells 1116562  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.009950| 0.0102020| 0.0104348| 0.0103915| 0.0105850| 0.012974|
|2  |colRanges(X,rows,cols)  | 0.015299| 0.0155665| 0.0158238| 0.0157975| 0.0159390| 0.019089|
|3  |colRanges(X[rows,cols]) | 0.030146| 0.0304645| 0.0309749| 0.0306365| 0.0308555| 0.056750|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.537588| 1.525828| 1.516448| 1.520233| 1.505810| 1.471327|
|3  |colRanges(X[rows,cols]) | 3.029749| 2.986130| 2.968437| 2.948227| 2.915021| 4.374133|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.016665| 0.0171275| 0.0176551| 0.0173020| 0.0175790| 0.038451|
|2  |rowRanges(X,cols,rows)  | 0.019244| 0.0197520| 0.0201678| 0.0199990| 0.0203675| 0.033565|
|3  |rowRanges(X[cols,rows]) | 0.032356| 0.0329130| 0.0340447| 0.0334765| 0.0339065| 0.061431|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.154756| 1.153233| 1.142322| 1.155878| 1.158627| 0.8729292|
|3  |rowRanges(X[cols,rows]) | 1.941554| 1.921647| 1.928323| 1.934834| 1.928807| 1.5976438|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x10,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colRanges_X_S |  9.950| 10.2020| 10.43476| 10.3915| 10.585| 12.974|
|2  |rowRanges_X_S | 16.665| 17.1275| 17.65510| 17.3020| 17.579| 38.451|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.674874| 1.678837| 1.691951| 1.665015| 1.660746| 2.963697|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777239 41.6    1442291 77.1  1442291  77.1
Vcells 1112193  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777233 41.6    1442291 77.1  1442291  77.1
Vcells 1117276  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.016976| 0.0185525| 0.0190433| 0.0189970| 0.019427| 0.026181|
|2  |colRanges(X,rows,cols)  | 0.032245| 0.0330460| 0.0339548| 0.0334955| 0.034329| 0.053304|
|3  |colRanges(X[rows,cols]) | 0.032529| 0.0344460| 0.0352791| 0.0348435| 0.035320| 0.070404|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.899446| 1.781216| 1.783026| 1.763200| 1.767077| 2.035980|
|3  |colRanges(X[rows,cols]) | 1.916176| 1.856677| 1.852569| 1.834158| 1.818088| 2.689126|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.025111| 0.0255730| 0.0261142| 0.0259600| 0.0263710| 0.035509|
|2  |rowRanges(X,cols,rows)  | 0.023301| 0.0256130| 0.0267564| 0.0259705| 0.0268865| 0.061983|
|3  |rowRanges(X[cols,rows]) | 0.044979| 0.0458885| 0.0472412| 0.0464085| 0.0473930| 0.077046|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 0.927920| 1.001564| 1.024591| 1.000404| 1.019548| 1.745558|
|3  |rowRanges(X[cols,rows]) | 1.791207| 1.794412| 1.809021| 1.787693| 1.797164| 2.169760|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+10x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|------:|------:|
|1  |colRanges_X_S | 16.976| 18.5525| 19.04333| 18.997| 19.427| 26.181|
|2  |rowRanges_X_S | 25.111| 25.5730| 26.11424| 25.960| 26.371| 35.509|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.479206| 1.378413| 1.371306| 1.366532| 1.357441| 1.356289|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777267 41.6    1442291 77.1  1442291  77.1
Vcells 1134733  8.7    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777270 41.6    1442291 77.1  1442291  77.1
Vcells 1184831  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.118897| 0.1202520| 0.1251076| 0.1250595| 0.127364| 0.156586|
|2  |colRanges(X,rows,cols)  | 0.167630| 0.1744300| 0.1796929| 0.1789040| 0.180857| 0.285430|
|3  |colRanges(X[rows,cols]) | 0.287976| 0.2961555| 0.3195604| 0.3053200| 0.314083| 1.688954|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanges(X,rows,cols)  | 1.409876| 1.450537| 1.436307| 1.430551| 1.420001|  1.822832|
|3  |colRanges(X[rows,cols]) | 2.422063| 2.462791| 2.554284| 2.441398| 2.466026| 10.786111|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.142206| 0.1465085| 0.1519507| 0.1544725| 0.1562095| 0.178465|
|2  |rowRanges(X,cols,rows)  | 0.177195| 0.1839240| 0.1898706| 0.1900315| 0.1956220| 0.228974|
|3  |rowRanges(X[cols,rows]) | 0.298916| 0.3076595| 0.3320425| 0.3175150| 0.3263925| 1.723852|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.246044| 1.255381| 1.249554| 1.230196| 1.252305| 1.283019|
|3  |rowRanges(X[cols,rows]) | 2.101993| 2.099943| 2.185199| 2.055479| 2.089454| 9.659328|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+100x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 118.897| 120.2520| 125.1076| 125.0595| 127.3640| 156.586|
|2  |rowRanges_X_S | 142.206| 146.5085| 151.9507| 154.4725| 156.2095| 178.465|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.196044| 1.218346| 1.21456| 1.235192| 1.226481| 1.139725|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777311 41.6    1442291 77.1  1442291  77.1
Vcells 1135406  8.7    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777305 41.6    1442291 77.1  1442291  77.1
Vcells 1185489  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.077158| 0.0778305| 0.0811181| 0.0781855| 0.0805785| 0.112436|
|2  |colRanges(X,rows,cols)  | 0.121854| 0.1222435| 0.1272205| 0.1225735| 0.1262685| 0.179160|
|3  |colRanges(X[rows,cols]) | 0.226175| 0.2273760| 0.2464371| 0.2276865| 0.2336090| 1.606451|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colRanges(X,rows,cols)  | 1.579279| 1.570637| 1.568338| 1.567727| 1.567025|  1.59344|
|3  |colRanges(X[rows,cols]) | 2.931323| 2.921425| 3.038005| 2.912132| 2.899148| 14.28769|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges_X_S           | 0.113195| 0.1140595| 0.1206413| 0.1172275| 0.124310| 0.163540|
|2  |rowRanges(X,cols,rows)  | 0.154957| 0.1556765| 0.1638456| 0.1599380| 0.169372| 0.267390|
|3  |rowRanges(X[cols,rows]) | 0.282009| 0.2892450| 0.3147459| 0.2927505| 0.308374| 1.772384|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowRanges(X,cols,rows)  | 1.368939| 1.364871| 1.358122| 1.364339| 1.362497|  1.635013|
|3  |rowRanges(X[cols,rows]) | 2.491356| 2.535913| 2.608940| 2.497285| 2.480685| 10.837618|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on integer+1000x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x100,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|      mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colRanges_X_S |  77.158|  77.8305|  81.11806|  78.1855|  80.5785| 112.436|
|2  |rowRanges_X_S | 113.195| 114.0595| 120.64128| 117.2275| 124.3100| 163.540|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.467055| 1.465486| 1.487231| 1.499351| 1.542719| 1.454516|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777361 41.6    1442291 77.1  1442291  77.1
Vcells 1226400  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777346 41.6    1442291 77.1  1442291  77.1
Vcells 1226568  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.003218| 0.003462| 0.0038912| 0.0035650| 0.0037215| 0.030922|
|2  |colRanges(X,rows,cols)  | 0.003658| 0.003865| 0.0040484| 0.0040175| 0.0041730| 0.005339|
|3  |colRanges(X[rows,cols]) | 0.004900| 0.005172| 0.0056588| 0.0053190| 0.0054595| 0.035071|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X,rows,cols)  | 1.136731| 1.116407| 1.040404| 1.126928| 1.121322| 0.1726602|
|3  |colRanges(X[rows,cols]) | 1.522685| 1.493934| 1.454267| 1.492006| 1.467016| 1.1341763|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges_X_S           | 0.003057| 0.0032895| 0.0036291| 0.0034070| 0.003546| 0.023337|
|2  |rowRanges(X,cols,rows)  | 0.003418| 0.0036095| 0.0037977| 0.0037655| 0.003921| 0.005622|
|3  |rowRanges(X[cols,rows]) | 0.004555| 0.0048010| 0.0049955| 0.0049455| 0.005117| 0.008341|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.118090| 1.097279| 1.046461| 1.105225| 1.105753| 0.2409050|
|3  |rowRanges(X[cols,rows]) | 1.490023| 1.459492| 1.376530| 1.451570| 1.443034| 0.3574153|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x10,benchmark.png)
![](figures/rowRanges_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowRanges_X_S | 3.057| 3.2895| 3.62906|  3.407| 3.5460| 23.337|
|1  |colRanges_X_S | 3.218| 3.4620| 3.89119|  3.565| 3.7215| 30.922|


|   |expr          |      min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowRanges_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colRanges_X_S | 1.052666| 1.05244| 1.072231| 1.046375| 1.049492| 1.32502|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777386 41.6    1442291 77.1  1442291  77.1
Vcells 1232233  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777380 41.6    1442291 77.1  1442291  77.1
Vcells 1242316  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.026978| 0.0274100| 0.0280281| 0.0275345| 0.028195| 0.047097|
|2  |colRanges(X,rows,cols)  | 0.031736| 0.0322805| 0.0333090| 0.0324965| 0.033059| 0.062015|
|3  |colRanges(X[rows,cols]) | 0.043249| 0.0438090| 0.0446250| 0.0441710| 0.044899| 0.051602|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.176366| 1.177691| 1.188417| 1.180210| 1.172513| 1.316750|
|3  |colRanges(X[rows,cols]) | 1.603121| 1.598285| 1.592154| 1.604206| 1.592445| 1.095654|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.029734| 0.0301590| 0.0304827| 0.0303105| 0.0304945| 0.038907|
|2  |rowRanges(X,cols,rows)  | 0.031694| 0.0323085| 0.0325976| 0.0324430| 0.0326450| 0.037763|
|3  |rowRanges(X[cols,rows]) | 0.046294| 0.0468805| 0.0476486| 0.0470695| 0.0473790| 0.077623|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.065918| 1.071272| 1.069379| 1.070355| 1.070521| 0.9705966|
|3  |rowRanges(X[cols,rows]) | 1.556938| 1.554445| 1.563136| 1.552911| 1.553690| 1.9950909|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x100,benchmark.png)
![](figures/rowRanges_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 26.978| 27.410| 28.02806| 27.5345| 28.1950| 47.097|
|2  |rowRanges_X_S | 29.734| 30.159| 30.48268| 30.3105| 30.4945| 38.907|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.102157| 1.100292| 1.087577| 1.100819| 1.081557| 0.8261036|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777420 41.6    1442291 77.1  1442291  77.1
Vcells 1233532  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777414 41.6    1442291 77.1  1442291  77.1
Vcells 1243615  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S           | 0.023660| 0.0241195| 0.0248361| 0.0243350| 0.024845| 0.035670|
|2  |colRanges(X,rows,cols)  | 0.027837| 0.0283180| 0.0292283| 0.0285430| 0.029162| 0.069456|
|3  |colRanges(X[rows,cols]) | 0.045547| 0.0459550| 0.0475859| 0.0465745| 0.047213| 0.075330|


|   |expr                    |      min|       lq|    mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.176543| 1.174071| 1.17685| 1.17292| 1.173757| 1.947183|
|3  |colRanges(X[rows,cols]) | 1.925063| 1.905305| 1.91600| 1.91389| 1.900302| 2.111859|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.027855| 0.0282065| 0.0288343| 0.0282975| 0.0284415| 0.047965|
|2  |rowRanges(X,cols,rows)  | 0.030172| 0.0303775| 0.0309799| 0.0305480| 0.0310060| 0.052183|
|3  |rowRanges(X[cols,rows]) | 0.046018| 0.0471360| 0.0482707| 0.0475050| 0.0481250| 0.074985|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.083181| 1.076968| 1.074411| 1.07953| 1.090167| 1.087939|
|3  |rowRanges(X[cols,rows]) | 1.652055| 1.671104| 1.674072| 1.67877| 1.692070| 1.563327|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x10 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x10,benchmark.png)
![](figures/rowRanges_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 23.660| 24.1195| 24.83607| 24.3350| 24.8450| 35.670|
|2  |rowRanges_X_S | 27.855| 28.2065| 28.83428| 28.2975| 28.4415| 47.965|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.177304| 1.169448| 1.160984| 1.162831| 1.144758| 1.344687|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777455 41.6    1442291 77.1  1442291  77.1
Vcells 1233555  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777449 41.6    1442291 77.1  1442291  77.1
Vcells 1243638  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.038742| 0.0392275| 0.0395500| 0.0394275| 0.0397115| 0.043033|
|2  |colRanges(X,rows,cols)  | 0.049030| 0.0496570| 0.0501299| 0.0499955| 0.0503825| 0.054338|
|3  |colRanges(X[rows,cols]) | 0.057223| 0.0581705| 0.0595277| 0.0587860| 0.0591275| 0.093507|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.265552| 1.265872| 1.267506| 1.268036| 1.268713| 1.262705|
|3  |colRanges(X[rows,cols]) | 1.477027| 1.482901| 1.505123| 1.490990| 1.488926| 2.172914|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanges_X_S           | 0.040170| 0.0407595| 0.0415689| 0.0410665| 0.041962| 0.068592|
|2  |rowRanges(X,cols,rows)  | 0.046073| 0.0467930| 0.0475105| 0.0472095| 0.047784| 0.055967|
|3  |rowRanges(X[cols,rows]) | 0.062013| 0.0625410| 0.0639302| 0.0629390| 0.064175| 0.100690|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X,cols,rows)  | 1.146950| 1.148027| 1.142934| 1.149587| 1.138745| 0.8159406|
|3  |rowRanges(X[cols,rows]) | 1.543764| 1.534391| 1.537934| 1.532612| 1.529360| 1.4679554|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+10x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x1000,benchmark.png)
![](figures/rowRanges_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 38.742| 39.2275| 39.55003| 39.4275| 39.7115| 43.033|
|2  |rowRanges_X_S | 40.170| 40.7595| 41.56886| 41.0665| 41.9620| 68.592|


|   |expr          |      min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|-------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |rowRanges_X_S | 1.036859| 1.039054| 1.051045| 1.04157| 1.056671| 1.59394|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777492 41.6    1442291 77.1  1442291  77.1
Vcells 1278894  9.8    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777486 41.6    1442291 77.1  1442291  77.1
Vcells 1378977 10.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.248978| 0.2494135| 0.2533112| 0.2498770| 0.2550060| 0.301958|
|2  |colRanges(X,rows,cols)  | 0.299925| 0.3010060| 0.3203814| 0.3014135| 0.3090700| 1.653272|
|3  |colRanges(X[rows,cols]) | 0.429683| 0.4323335| 0.4806055| 0.4334375| 0.4449635| 1.878557|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.204624| 1.206855| 1.264774| 1.206247| 1.212011| 5.475172|
|3  |colRanges(X[rows,cols]) | 1.725787| 1.733401| 1.897292| 1.734603| 1.744914| 6.221253|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.272495| 0.273202| 0.2800196| 0.2746145| 0.2813005| 0.327901|
|2  |rowRanges(X,cols,rows)  | 0.290143| 0.291217| 0.2998910| 0.2921545| 0.2999245| 0.361484|
|3  |rowRanges(X[cols,rows]) | 0.455793| 0.458870| 0.5318252| 0.4691145| 0.4755550| 1.993297|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.064764| 1.06594| 1.070964| 1.063871| 1.066207| 1.102418|
|3  |rowRanges(X[cols,rows]) | 1.672666| 1.67960| 1.899242| 1.708266| 1.690559| 6.078960|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+100x1000 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x1000,benchmark.png)
![](figures/rowRanges_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 248.978| 249.4135| 253.3112| 249.8770| 255.0060| 301.958|
|2  |rowRanges_X_S | 272.495| 273.2020| 280.0196| 274.6145| 281.3005| 327.901|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.094454| 1.095378| 1.105437| 1.098999| 1.103113| 1.085916|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777527 41.6    1442291 77.1  1442291  77.1
Vcells 1278917  9.8    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X,rows,cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows,cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  777521 41.6    1442291 77.1  1442291  77.1
Vcells 1379000 10.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X,cols,rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols,rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S           | 0.215103| 0.2156110| 0.2209518| 0.2164785| 0.2222090| 0.281213|
|2  |colRanges(X,rows,cols)  | 0.248537| 0.2491775| 0.2565276| 0.2554345| 0.2566300| 0.335459|
|3  |colRanges(X[rows,cols]) | 0.398497| 0.4014790| 0.4525224| 0.4107920| 0.4138935| 1.794085|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X,rows,cols)  | 1.155433| 1.155681| 1.161012| 1.179953| 1.154904| 1.192900|
|3  |colRanges(X[rows,cols]) | 1.852587| 1.862053| 2.048060| 1.897611| 1.862632| 6.379808|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S           | 0.246010| 0.2466240| 0.2515360| 0.2470910| 0.2534695| 0.317430|
|2  |rowRanges(X,cols,rows)  | 0.251407| 0.2528685| 0.2569089| 0.2531290| 0.2557420| 0.443516|
|3  |rowRanges(X[cols,rows]) | 0.417432| 0.4193605| 0.4798896| 0.4206385| 0.4308685| 1.871954|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X,cols,rows)  | 1.021938| 1.025320| 1.021360| 1.024436| 1.008966| 1.397209|
|3  |rowRanges(X[cols,rows]) | 1.696809| 1.700404| 1.907837| 1.702363| 1.699883| 5.897218|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X,rows,cols)() and colRanges(X[rows,cols])() on double+1000x100 data  as well as rowRanges_X_S(), rowRanges(X,cols,rows)() and rowRanges(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x100,benchmark.png)
![](figures/rowRanges_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 215.103| 215.611| 220.9518| 216.4785| 222.2090| 281.213|
|2  |rowRanges_X_S | 246.010| 246.624| 251.5360| 247.0910| 253.4695| 317.430|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.143685| 1.143838| 1.13842| 1.141411| 1.140681| 1.128788|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 8.9 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanges_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:20:52 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



