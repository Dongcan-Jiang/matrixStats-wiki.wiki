





[matrixStats]: Benchmark report

---------------------------------------



# colTabulates() and rowTabulates() benchmarks on subsetted computation

This report benchmark the performance of colTabulates() and rowTabulates() on subsetted computation.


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
> data <- rmatrices(mode = "integer", range = c(-10, 10))
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  782485 41.8    1442291 77.1  1442291  77.1
Vcells 1115047  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780706 41.7    1442291 77.1  1442291  77.1
Vcells 1110253  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.169442| 0.1735150| 0.1820314| 0.1754955| 0.1808730| 0.300409|
|3  |colTabulates(X[rows,cols]) | 0.172791| 0.1755340| 0.1821932| 0.1770660| 0.1825305| 0.261332|
|2  |colTabulates(X,rows,cols)  | 0.173012| 0.1752115| 0.1813356| 0.1773695| 0.1835940| 0.229026|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colTabulates(X[rows,cols]) | 1.019765| 1.011636| 1.0008887| 1.008949| 1.009164| 0.8699207|
|2  |colTabulates(X,rows,cols)  | 1.021069| 1.009777| 0.9961776| 1.010678| 1.015044| 0.7623806|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.171094| 0.174488| 0.1803196| 0.176927| 0.1827590| 0.293987|
|3  |rowTabulates(X[cols,rows]) | 0.173305| 0.176578| 0.1814294| 0.178828| 0.1853405| 0.206575|
|2  |rowTabulates(X,cols,rows)  | 0.174154| 0.176782| 0.1822846| 0.179017| 0.1846500| 0.255322|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowTabulates(X[cols,rows]) | 1.012923| 1.011978| 1.006155| 1.010744| 1.014125| 0.7026671|
|2  |rowTabulates(X,cols,rows)  | 1.017885| 1.013147| 1.010897| 1.011813| 1.010347| 0.8684806|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x10 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,10x10,benchmark.png)
![](figures/rowTabulates_X_S,10x10,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|      lq|     mean|   median|      uq|     max|
|:--|:----------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colTabulates_X_S | 169.442| 173.515| 182.0314| 175.4955| 180.873| 300.409|
|2  |rowTabulates_X_S | 171.094| 174.488| 180.3196| 176.9270| 182.759| 293.987|


|   |expr             |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates_X_S | 1.00975| 1.005608| 0.990596| 1.008157| 1.010427| 0.9786225|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780964 41.8    1442291 77.1  1442291  77.1
Vcells 1114277  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780958 41.8    1442291 77.1  1442291  77.1
Vcells 1119360  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colTabulates_X_S           | 0.406134| 0.411192| 0.4536570| 0.4126585| 0.420142| 2.317258|
|2  |colTabulates(X,rows,cols)  | 0.424036| 0.426616| 0.4331646| 0.4287155| 0.436768| 0.554403|
|3  |colTabulates(X[rows,cols]) | 0.423931| 0.427530| 0.4500419| 0.4292560| 0.435002| 2.291093|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colTabulates(X,rows,cols)  | 1.044079| 1.037511| 0.9548285| 1.038911| 1.039572| 0.2392496|
|3  |colTabulates(X[rows,cols]) | 1.043821| 1.039733| 0.9920313| 1.040221| 1.035369| 0.9887086|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.434845| 0.4389395| 0.4677322| 0.4462970| 0.4515270| 2.305363|
|3  |rowTabulates(X[cols,rows]) | 0.452531| 0.4565440| 0.4839145| 0.4596790| 0.4688460| 2.346168|
|2  |rowTabulates(X,cols,rows)  | 0.451957| 0.4560185| 0.4853205| 0.4613795| 0.4709885| 2.368042|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowTabulates(X[cols,rows]) | 1.040672| 1.040107| 1.034597| 1.029985| 1.038356| 1.017700|
|2  |rowTabulates(X,cols,rows)  | 1.039352| 1.038910| 1.037603| 1.033795| 1.043101| 1.027188|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x100 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,100x100,benchmark.png)
![](figures/rowTabulates_X_S,100x100,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colTabulates_X_S | 406.134| 411.1920| 453.6570| 412.6585| 420.142| 2317.258|
|2  |rowTabulates_X_S | 434.845| 438.9395| 467.7322| 446.2970| 451.527| 2305.363|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates_X_S | 1.070693| 1.067481| 1.031026| 1.081517| 1.074701| 0.9948668|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780998 41.8    1442291 77.1  1442291  77.1
Vcells 1115053  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780992 41.8    1442291 77.1  1442291  77.1
Vcells 1120136  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.361730| 0.3652820| 0.3975686| 0.3752950| 0.3923775| 2.061213|
|2  |colTabulates(X,rows,cols)  | 0.380589| 0.3848670| 0.4043106| 0.3924655| 0.4177530| 0.550579|
|3  |colTabulates(X[rows,cols]) | 0.380551| 0.3854345| 0.4272079| 0.4065935| 0.4303380| 2.007271|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colTabulates(X,rows,cols)  | 1.052136| 1.053616| 1.016958| 1.045752| 1.064671| 0.2671141|
|3  |colTabulates(X[rows,cols]) | 1.052031| 1.055170| 1.074551| 1.083397| 1.096745| 0.9738300|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.403835| 0.4154325| 0.4586530| 0.4180295| 0.4246850| 2.099839|
|2  |rowTabulates(X,cols,rows)  | 0.415139| 0.4294600| 0.4331057| 0.4315925| 0.4339355| 0.474549|
|3  |rowTabulates(X[cols,rows]) | 0.419612| 0.4298345| 0.4406787| 0.4326540| 0.4406270| 0.613886|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates(X,cols,rows)  | 1.027992| 1.033766| 0.9442992| 1.032445| 1.021782| 0.2259930|
|3  |rowTabulates(X[cols,rows]) | 1.039068| 1.034668| 0.9608106| 1.034984| 1.037538| 0.2923491|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x10 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,1000x10,benchmark.png)
![](figures/rowTabulates_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 361.730| 365.2820| 397.5686| 375.2950| 392.3775| 2061.213|
|2  |rowTabulates_X_S | 403.835| 415.4325| 458.6530| 418.0295| 424.6850| 2099.839|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.116399| 1.137293| 1.153645| 1.113869| 1.082338| 1.018739|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781033 41.8    1442291 77.1  1442291  77.1
Vcells 1115824  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781027 41.8    1442291 77.1  1442291  77.1
Vcells 1120907  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colTabulates_X_S           | 0.677457| 0.6813290| 1.2947351| 0.6838940| 0.6857610| 59.856350|
|2  |colTabulates(X,rows,cols)  | 0.694050| 0.6978015| 0.7756611| 0.7003535| 0.7069050|  2.535453|
|3  |colTabulates(X[rows,cols]) | 0.693406| 0.6985275| 0.7382258| 0.7006285| 0.7035715|  2.373344|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colTabulates(X,rows,cols)  | 1.024493| 1.024177| 0.5990887| 1.024067| 1.030833| 0.0423590|
|3  |colTabulates(X[rows,cols]) | 1.023543| 1.025243| 0.5701752| 1.024469| 1.025972| 0.0396507|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.714087| 0.7172025| 0.7569200| 0.7185220| 0.7218000| 2.436526|
|2  |rowTabulates(X,cols,rows)  | 0.735856| 0.7385310| 0.8278812| 0.7404190| 0.7451615| 2.452420|
|3  |rowTabulates(X[cols,rows]) | 0.736009| 0.7391000| 0.7621760| 0.7418405| 0.7447035| 2.456907|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates(X,cols,rows)  | 1.030485| 1.029738| 1.093750| 1.030475| 1.032366| 1.006523|
|3  |rowTabulates(X[cols,rows]) | 1.030699| 1.030532| 1.006944| 1.032453| 1.031731| 1.008365|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x1000 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,10x1000,benchmark.png)
![](figures/rowTabulates_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|  median|      uq|       max|
|:--|:----------------|-------:|--------:|--------:|-------:|-------:|---------:|
|1  |colTabulates_X_S | 677.457| 681.3290| 1294.735| 683.894| 685.761| 59856.350|
|2  |rowTabulates_X_S | 714.087| 717.2025|  756.920| 718.522| 721.800|  2436.526|


|   |expr             |     min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colTabulates_X_S | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates_X_S | 1.05407| 1.052652| 0.5846138| 1.050634| 1.052553| 0.0407062|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781070 41.8    1442291 77.1  1442291  77.1
Vcells 1138380  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781064 41.8    1442291 77.1  1442291  77.1
Vcells 1188463  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 2.399124| 2.421442| 2.705533| 2.441847| 2.631647| 6.387781|
|2  |colTabulates(X,rows,cols)  | 2.574376| 2.600114| 2.873290| 2.635149| 2.827462| 4.613963|
|3  |colTabulates(X[rows,cols]) | 2.576616| 2.601270| 2.858826| 2.636224| 2.722667| 4.670111|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colTabulates(X,rows,cols)  | 1.073048| 1.073787| 1.062005| 1.079162| 1.074408| 0.7223108|
|3  |colTabulates(X[rows,cols]) | 1.073982| 1.074265| 1.056659| 1.079602| 1.034587| 0.7311007|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 2.563850| 2.578674| 2.873274| 2.606736| 2.668815| 7.031917|
|2  |rowTabulates(X,cols,rows)  | 2.731239| 2.754777| 2.992662| 2.813455| 2.866875| 4.708968|
|3  |rowTabulates(X[cols,rows]) | 2.728376| 2.757421| 3.041335| 2.817607| 2.983710| 5.039181|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates(X,cols,rows)  | 1.065288| 1.068292| 1.041551| 1.079302| 1.074213| 0.6696564|
|3  |rowTabulates(X[cols,rows]) | 1.064172| 1.069317| 1.058491| 1.080894| 1.117991| 0.7166155|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x1000 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,100x1000,benchmark.png)
![](figures/rowTabulates_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 2.399124| 2.421442| 2.705533| 2.441847| 2.631647| 6.387781|
|2  |rowTabulates_X_S | 2.563850| 2.578674| 2.873274| 2.606736| 2.668815| 7.031917|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.068661| 1.064933| 1.061999| 1.067527| 1.014123| 1.100839|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781105 41.8    1442291 77.1  1442291  77.1
Vcells 1139073  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781099 41.8    1442291 77.1  1442291  77.1
Vcells 1189156  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 2.051871| 2.062703| 2.280034| 2.073723| 2.242744|  3.981384|
|3  |colTabulates(X[rows,cols]) | 2.212354| 2.225341| 2.451671| 2.257855| 2.417794|  6.693158|
|2  |colTabulates(X,rows,cols)  | 2.212016| 2.228130| 3.056738| 2.267433| 2.425403| 62.079704|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colTabulates(X[rows,cols]) | 1.078213| 1.078847| 1.075279| 1.088793| 1.078052|  1.681113|
|2  |colTabulates(X,rows,cols)  | 1.078048| 1.080199| 1.340655| 1.093412| 1.081445| 15.592493|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 2.385642| 2.394983| 2.640062| 2.424333| 2.607102| 4.901020|
|2  |rowTabulates(X,cols,rows)  | 2.545658| 2.558744| 2.780972| 2.612697| 2.804925| 4.523343|
|3  |rowTabulates(X[cols,rows]) | 2.546606| 2.560799| 2.905907| 2.622628| 2.799496| 4.519278|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates(X,cols,rows)  | 1.067075| 1.068377| 1.053374| 1.077697| 1.075879| 0.9229391|
|3  |rowTabulates(X[cols,rows]) | 1.067472| 1.069235| 1.100697| 1.081793| 1.073796| 0.9221097|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x100 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,1000x100,benchmark.png)
![](figures/rowTabulates_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 2.051871| 2.062703| 2.280034| 2.073723| 2.242744| 3.981384|
|2  |rowTabulates_X_S | 2.385642| 2.394983| 2.640062| 2.424333| 2.607102| 4.901020|


|   |expr             |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.162667| 1.16109| 1.157905| 1.169073| 1.162461| 1.230984|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 8.79 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowTabulates_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:53:36 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



