





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks on subsetted computation

This report benchmark the performance of colMins() and rowMins() on subsetted computation.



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
Ncells 624253 33.4    1168576 62.5  1168576  62.5
Vcells 957364  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623167 33.3    1168576 62.5  1168576  62.5
Vcells 954688  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.002336| 0.0026185| 0.0030314| 0.0027515| 0.0028800| 0.026802|
|2  |colMins(X,rows,cols)  | 0.002710| 0.0029845| 0.0031799| 0.0031395| 0.0032900| 0.005073|
|3  |colMins(X[rows,cols]) | 0.003878| 0.0040695| 0.0043480| 0.0042620| 0.0044425| 0.008699|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X,rows,cols)  | 1.160103| 1.139775| 1.049005| 1.141014| 1.142361| 0.1892769|
|3  |colMins(X[rows,cols]) | 1.660103| 1.554134| 1.434341| 1.548973| 1.542535| 0.3245653|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.002558| 0.002791| 0.0032607| 0.0029545| 0.0031800| 0.022003|
|2  |rowMins(X,cols,rows)  | 0.002866| 0.003140| 0.0034516| 0.0032730| 0.0035620| 0.012241|
|3  |rowMins(X[cols,rows]) | 0.004099| 0.004364| 0.0048068| 0.0045590| 0.0048215| 0.013036|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X,cols,rows)  | 1.120407| 1.125045| 1.058536| 1.107802| 1.120126| 0.5563332|
|3  |rowMins(X[cols,rows]) | 1.602424| 1.563597| 1.474145| 1.543070| 1.516195| 0.5924647|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x10,benchmark.png)
![](figures/rowMins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|   uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|----:|------:|
|1  |colMins_X_S | 2.336| 2.6185| 3.03135| 2.7515| 2.88| 26.802|
|2  |rowMins_X_S | 2.558| 2.7910| 3.26073| 2.9545| 3.18| 22.003|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins_X_S | 1.095034| 1.065877| 1.075669| 1.073778| 1.104167| 0.8209462|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623234 33.3    1168576 62.5  1168576  62.5
Vcells 958322  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623228 33.3    1168576 62.5  1168576  62.5
Vcells 963405  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.010640| 0.0110585| 0.0113476| 0.0112355| 0.0114795| 0.018626|
|2  |colMins(X,rows,cols)  | 0.015596| 0.0159675| 0.0165036| 0.0162030| 0.0164230| 0.041997|
|3  |colMins(X[rows,cols]) | 0.026381| 0.0269580| 0.0282165| 0.0273435| 0.0294810| 0.037866|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.465790| 1.443912| 1.454378| 1.442125| 1.430637| 2.254751|
|3  |colMins(X[rows,cols]) | 2.479417| 2.437763| 2.486566| 2.433670| 2.568143| 2.032965|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins_X_S           | 0.016090| 0.0163910| 0.0166459| 0.016664| 0.0168395| 0.017652|
|2  |rowMins(X,cols,rows)  | 0.017484| 0.0179315| 0.0181856| 0.018121| 0.0183145| 0.022549|
|3  |rowMins(X[cols,rows]) | 0.032343| 0.0329635| 0.0338600| 0.033198| 0.0336260| 0.059733|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X,cols,rows)  | 1.086638| 1.093984| 1.092493| 1.087434| 1.087592| 1.277419|
|3  |rowMins(X[cols,rows]) | 2.010130| 2.011073| 2.034129| 1.992199| 1.996853| 3.383923|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x100,benchmark.png)
![](figures/rowMins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|-----:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 10.64| 11.0585| 11.34757| 11.2355| 11.4795| 18.626|
|2  |rowMins_X_S | 16.09| 16.3910| 16.64593| 16.6640| 16.8395| 17.652|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins_X_S | 1.512218| 1.482208| 1.466916| 1.483156| 1.466919| 0.9477075|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623268 33.3    1168576 62.5  1168576  62.5
Vcells 959102  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623262 33.3    1168576 62.5  1168576  62.5
Vcells 964185  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.008079| 0.0083610| 0.0085832| 0.0085755| 0.0087305| 0.009922|
|2  |colMins(X,rows,cols)  | 0.013523| 0.0138220| 0.0141063| 0.0140245| 0.0142325| 0.018043|
|3  |colMins(X[rows,cols]) | 0.028373| 0.0287605| 0.0297386| 0.0289655| 0.0293385| 0.060325|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.673846| 1.653152| 1.643490| 1.635415| 1.630205| 1.818484|
|3  |colMins(X[rows,cols]) | 3.511944| 3.439840| 3.464762| 3.377704| 3.360460| 6.079923|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.017279| 0.0175795| 0.0180122| 0.0177835| 0.018005| 0.031445|
|1  |rowMins_X_S           | 0.019248| 0.0195010| 0.0199754| 0.0196890| 0.019875| 0.039131|
|3  |rowMins(X[cols,rows]) | 0.035025| 0.0354780| 0.0358811| 0.0356715| 0.036043| 0.039260|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.113953| 1.109303| 1.108992| 1.107150| 1.103860| 1.244427|
|3  |rowMins(X[cols,rows]) | 2.027027| 2.018146| 1.992044| 2.005876| 2.001833| 1.248529|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x10,benchmark.png)
![](figures/rowMins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S |  8.079|  8.361|  8.58316|  8.5755|  8.7305|  9.922|
|2  |rowMins_X_S | 19.248| 19.501| 19.97540| 19.6890| 19.8750| 39.131|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 2.382473| 2.332377| 2.327278| 2.295959| 2.276502| 3.943862|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623303 33.3    1168576 62.5  1168576  62.5
Vcells 959800  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623297 33.3    1168576 62.5  1168576  62.5
Vcells 964883  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins_X_S           | 0.017768| 0.0181765| 0.0184029| 0.0183195| 0.018498| 0.021876|
|2  |colMins(X,rows,cols)  | 0.025133| 0.0254695| 0.0256725| 0.0256515| 0.025827| 0.027378|
|3  |colMins(X[rows,cols]) | 0.033473| 0.0339535| 0.0346531| 0.0342835| 0.034521| 0.069774|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.414509| 1.401232| 1.395026| 1.400229| 1.396205| 1.251508|
|3  |colMins(X[rows,cols]) | 1.883892| 1.867989| 1.883029| 1.871421| 1.866202| 3.189523|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.021601| 0.0229010| 0.0234997| 0.023246| 0.0235810| 0.038554|
|1  |rowMins_X_S           | 0.023926| 0.0246250| 0.0250063| 0.024792| 0.0250655| 0.033432|
|3  |rowMins(X[cols,rows]) | 0.044444| 0.0450245| 0.0457877| 0.045317| 0.0456370| 0.073212|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins_X_S           | 1.107634| 1.075281| 1.064112| 1.066506| 1.062953| 0.8671474|
|3  |rowMins(X[cols,rows]) | 2.057497| 1.966050| 1.948440| 1.949454| 1.935329| 1.8989469|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+10x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x1000,benchmark.png)
![](figures/rowMins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 17.768| 18.1765| 18.40287| 18.3195| 18.4980| 21.876|
|2  |rowMins_X_S | 23.926| 24.6250| 25.00629| 24.7920| 25.0655| 33.432|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins_X_S | 1.346578| 1.354771| 1.358826| 1.353312| 1.355038| 1.52825|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623340 33.3    1168576 62.5  1168576  62.5
Vcells 982342  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623334 33.3    1168576 62.5  1168576  62.5
Vcells 1032425  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.082647| 0.0835380| 0.0841857| 0.0840265| 0.0846635| 0.088804|
|2  |colMins(X,rows,cols)  | 0.134503| 0.1352445| 0.1370082| 0.1356265| 0.1360280| 0.234750|
|3  |colMins(X[rows,cols]) | 0.253247| 0.2550630| 0.2746959| 0.2558485| 0.2587250| 1.622928|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMins(X,rows,cols)  | 1.627440| 1.618958| 1.627453| 1.614092| 1.606690|  2.643462|
|3  |colMins(X[rows,cols]) | 3.064201| 3.053257| 3.262977| 3.044855| 3.055921| 18.275393|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.123199| 0.1269685| 0.1287052| 0.1280810| 0.1285630| 0.162742|
|2  |rowMins(X,cols,rows)  | 0.148792| 0.1531875| 0.1548960| 0.1538515| 0.1549110| 0.175948|
|3  |rowMins(X[cols,rows]) | 0.282566| 0.2909980| 0.3079294| 0.2915985| 0.2924205| 1.699416|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMins(X,cols,rows)  | 1.207737| 1.206500| 1.203495| 1.201205| 1.204942|  1.081147|
|3  |rowMins(X[cols,rows]) | 2.293574| 2.291891| 2.392518| 2.276673| 2.274531| 10.442393|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+100x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x1000,benchmark.png)
![](figures/rowMins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|      mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colMins_X_S |  82.647|  83.5380|  84.18568|  84.0265|  84.6635|  88.804|
|2  |rowMins_X_S | 123.199| 126.9685| 128.70517| 128.0810| 128.5630| 162.742|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.490665| 1.519889| 1.528825| 1.524293| 1.518517| 1.832598|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 623375 33.3    1168576 62.5  1168576  62.5
Vcells 982944  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623369 33.3    1168576 62.5  1168576  62.5
Vcells 1033027  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins_X_S           | 0.060866| 0.0615940| 0.0621930| 0.0618625| 0.062134| 0.083185|
|2  |colMins(X,rows,cols)  | 0.105096| 0.1056230| 0.1064471| 0.1058145| 0.106108| 0.145689|
|3  |colMins(X[rows,cols]) | 0.221259| 0.2219245| 0.2368567| 0.2224055| 0.222818| 1.588209|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMins(X,rows,cols)  | 1.726678| 1.714826| 1.711562| 1.710479| 1.707728|  1.751386|
|3  |colMins(X[rows,cols]) | 3.635182| 3.603021| 3.808416| 3.595159| 3.586088| 19.092493|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.103404| 0.1042795| 0.1070310| 0.1069065| 0.1076950| 0.126363|
|2  |rowMins(X,cols,rows)  | 0.138405| 0.1389765| 0.1435868| 0.1419075| 0.1433805| 0.245091|
|3  |rowMins(X[cols,rows]) | 0.275000| 0.2764725| 0.2975839| 0.2830710| 0.2851495| 1.660345|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMins(X,cols,rows)  | 1.338488| 1.332731| 1.341544| 1.327398| 1.331357|  1.939579|
|3  |rowMins(X[cols,rows]) | 2.659472| 2.651264| 2.780352| 2.647837| 2.647751| 13.139487|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on integer+1000x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x100,benchmark.png)
![](figures/rowMins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|      mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|---------:|--------:|-------:|-------:|
|1  |colMins_X_S |  60.866|  61.5940|  62.19297|  61.8625|  62.134|  83.185|
|2  |rowMins_X_S | 103.404| 104.2795| 107.03101| 106.9065| 107.695| 126.363|


|   |expr        |     min|       lq|    mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|-------:|--------:|-------:|-------:|
|1  |colMins_X_S | 1.00000| 1.000000| 1.00000| 1.000000| 1.00000| 1.00000|
|2  |rowMins_X_S | 1.69888| 1.693014| 1.72095| 1.728131| 1.73327| 1.51906|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x100,benchmark.png)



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
Ncells  623425 33.3    1168576 62.5  1168576  62.5
Vcells 1073922  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623410 33.3    1168576 62.5  1168576  62.5
Vcells 1074090  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.002481| 0.0027250| 0.0030776| 0.0028685| 0.0029900| 0.022414|
|2  |colMins(X,rows,cols)  | 0.002935| 0.0031355| 0.0033692| 0.0033050| 0.0035330| 0.005047|
|3  |colMins(X[rows,cols]) | 0.004053| 0.0042800| 0.0045305| 0.0043990| 0.0046475| 0.007656|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X,rows,cols)  | 1.182991| 1.150642| 1.094783| 1.152170| 1.181605| 0.2251718|
|3  |colMins(X[rows,cols]) | 1.633616| 1.570642| 1.472119| 1.533554| 1.554348| 0.3415722|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.002623| 0.0029585| 0.0033116| 0.0030855| 0.0032025| 0.023109|
|2  |rowMins(X,cols,rows)  | 0.003037| 0.0032620| 0.0034768| 0.0033990| 0.0035875| 0.005497|
|3  |rowMins(X[cols,rows]) | 0.004268| 0.0045045| 0.0047024| 0.0046280| 0.0047910| 0.008164|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X,cols,rows)  | 1.157835| 1.102586| 1.049881| 1.101604| 1.120219| 0.2378727|
|3  |rowMins(X[cols,rows]) | 1.627144| 1.522562| 1.419960| 1.499919| 1.496019| 0.3532823|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x10,benchmark.png)
![](figures/rowMins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colMins_X_S | 2.481| 2.7250| 3.07755| 2.8685| 2.9900| 22.414|
|2  |rowMins_X_S | 2.623| 2.9585| 3.31165| 3.0855| 3.2025| 23.109|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMins_X_S | 1.057235| 1.085688| 1.076067| 1.075649| 1.07107| 1.031007|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623450 33.3    1168576 62.5  1168576  62.5
Vcells 1079735  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623444 33.3    1168576 62.5  1168576  62.5
Vcells 1089818  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.022688| 0.0232920| 0.0234598| 0.0234050| 0.0235720| 0.026837|
|2  |colMins(X,rows,cols)  | 0.027056| 0.0276235| 0.0283981| 0.0277865| 0.0280345| 0.058099|
|3  |colMins(X[rows,cols]) | 0.039310| 0.0398760| 0.0414916| 0.0402155| 0.0438945| 0.052026|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.192525| 1.185965| 1.210500| 1.187204| 1.189314| 2.164884|
|3  |colMins(X[rows,cols]) | 1.732634| 1.712004| 1.768623| 1.718244| 1.862146| 1.938592|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.027674| 0.0279155| 0.0281766| 0.0280805| 0.0282990| 0.032330|
|1  |rowMins_X_S           | 0.030891| 0.0312285| 0.0317584| 0.0314090| 0.0315575| 0.050379|
|3  |rowMins(X[cols,rows]) | 0.047158| 0.0478515| 0.0485008| 0.0480755| 0.0483545| 0.078379|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.116246| 1.118680| 1.127118| 1.118534| 1.115145| 1.558274|
|3  |rowMins(X[cols,rows]) | 1.704054| 1.714155| 1.721312| 1.712060| 1.708700| 2.424343|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x100,benchmark.png)
![](figures/rowMins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins_X_S | 22.688| 23.2920| 23.45985| 23.405| 23.5720| 26.837|
|2  |rowMins_X_S | 30.891| 31.2285| 31.75838| 31.409| 31.5575| 50.379|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.361557| 1.340739| 1.353733| 1.341978| 1.338771| 1.877222|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623484 33.3    1168576 62.5  1168576  62.5
Vcells 1081013  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623478 33.3    1168576 62.5  1168576  62.5
Vcells 1091096  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.020519| 0.0208740| 0.0210472| 0.0210380| 0.0211860| 0.022962|
|2  |colMins(X,rows,cols)  | 0.024723| 0.0250940| 0.0254217| 0.0252705| 0.0254245| 0.030400|
|3  |colMins(X[rows,cols]) | 0.042271| 0.0427285| 0.0432936| 0.0428940| 0.0431760| 0.071321|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.204883| 1.202165| 1.207843| 1.201184| 1.200061| 1.323927|
|3  |colMins(X[rows,cols]) | 2.060091| 2.046972| 2.056974| 2.038882| 2.037950| 3.106045|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.028014| 0.0289050| 0.0294613| 0.0291365| 0.0293265| 0.051565|
|1  |rowMins_X_S           | 0.030737| 0.0317835| 0.0324310| 0.0321295| 0.0323750| 0.053108|
|3  |rowMins(X[cols,rows]) | 0.049790| 0.0513830| 0.0521575| 0.0521985| 0.0527320| 0.059978|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.097201| 1.099585| 1.100798| 1.102723| 1.103950| 1.029923|
|3  |rowMins(X[cols,rows]) | 1.777326| 1.777651| 1.770370| 1.791516| 1.798101| 1.163153|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x10 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x10,benchmark.png)
![](figures/rowMins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins_X_S | 20.519| 20.8740| 21.04721| 21.0380| 21.186| 22.962|
|2  |rowMins_X_S | 30.737| 31.7835| 32.43099| 32.1295| 32.375| 53.108|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.497977| 1.522636| 1.540869| 1.527213| 1.528132| 2.312865|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623519 33.3    1168576 62.5  1168576  62.5
Vcells 1081036  8.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623513 33.3    1168576 62.5  1168576  62.5
Vcells 1091119  8.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.029249| 0.0296340| 0.0301009| 0.0298295| 0.0301105| 0.038887|
|2  |colMins(X,rows,cols)  | 0.037208| 0.0379925| 0.0389080| 0.0385840| 0.0389625| 0.055844|
|3  |colMins(X[rows,cols]) | 0.047334| 0.0480200| 0.0492639| 0.0486120| 0.0490120| 0.081869|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.272112| 1.282058| 1.292584| 1.293485| 1.293984| 1.436058|
|3  |colMins(X[rows,cols]) | 1.618312| 1.620436| 1.636624| 1.629662| 1.627738| 2.105305|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S           | 0.037487| 0.0379325| 0.0382200| 0.0380440| 0.0382570| 0.042218|
|2  |rowMins(X,cols,rows)  | 0.038010| 0.0384400| 0.0387373| 0.0387150| 0.0389760| 0.040992|
|3  |rowMins(X[cols,rows]) | 0.059573| 0.0602865| 0.0614449| 0.0605015| 0.0608205| 0.114834|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X,cols,rows)  | 1.013951| 1.013379| 1.013534| 1.017637| 1.018794| 0.9709603|
|3  |rowMins(X[cols,rows]) | 1.589164| 1.589310| 1.607662| 1.590303| 1.589787| 2.7200246|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+10x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x1000,benchmark.png)
![](figures/rowMins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 29.249| 29.6340| 30.10094| 29.8295| 30.1105| 38.887|
|2  |rowMins_X_S | 37.487| 37.9325| 38.22005| 38.0440| 38.2570| 42.218|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.281651| 1.280033| 1.269729| 1.275382| 1.270553| 1.085658|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623556 33.4    1168576 62.5  1168576  62.5
Vcells 1126346  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623550 33.4    1168576 62.5  1168576  62.5
Vcells 1226429  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.203385| 0.2038770| 0.2052107| 0.2041335| 0.2045395| 0.244939|
|2  |colMins(X,rows,cols)  | 0.248560| 0.2491540| 0.2513741| 0.2493785| 0.2497780| 0.404505|
|3  |colMins(X[rows,cols]) | 0.388354| 0.3899935| 0.4338750| 0.3906980| 0.3914145| 1.760835|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.222116| 1.222080| 1.224956| 1.221644| 1.221172| 1.651452|
|3  |colMins(X[rows,cols]) | 1.909452| 1.912886| 2.114290| 1.913934| 1.913638| 7.188872|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.239385| 0.2399985| 0.2411165| 0.2403350| 0.2408270| 0.271583|
|1  |rowMins_X_S           | 0.280552| 0.2810965| 0.2825817| 0.2813385| 0.2818430| 0.340314|
|3  |rowMins(X[cols,rows]) | 0.465948| 0.4674855| 0.5121060| 0.4681580| 0.4705585| 1.833943|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins_X_S           | 1.171970| 1.171243| 1.171972| 1.170610| 1.170313| 1.253076|
|3  |rowMins(X[cols,rows]) | 1.946438| 1.947868| 2.123895| 1.947939| 1.953928| 6.752790|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+100x1000 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x1000,benchmark.png)
![](figures/rowMins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins_X_S | 203.385| 203.8770| 205.2107| 204.1335| 204.5395| 244.939|
|2  |rowMins_X_S | 280.552| 281.0965| 282.5817| 281.3385| 281.8430| 340.314|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.379413| 1.378755| 1.377032| 1.378208| 1.377939| 1.389383|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623591 33.4    1168576 62.5  1168576  62.5
Vcells 1126369  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X,rows,cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows,cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  623585 33.4    1168576 62.5  1168576  62.5
Vcells 1226452  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X,cols,rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols,rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S           | 0.184813| 0.1851910| 0.1862115| 0.1853860| 0.1856105| 0.236914|
|2  |colMins(X,rows,cols)  | 0.216394| 0.2169335| 0.2183517| 0.2171715| 0.2175035| 0.297455|
|3  |colMins(X[rows,cols]) | 0.370671| 0.3713825| 0.3999670| 0.3719755| 0.3727155| 1.752667|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X,rows,cols)  | 1.170881| 1.171404| 1.172601| 1.171456| 1.171828| 1.255540|
|3  |colMins(X[rows,cols]) | 2.005654| 2.005403| 2.147918| 2.006492| 2.008052| 7.397904|
_Table: Benchmarking of rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X,cols,rows)  | 0.220652| 0.2212675| 0.2240372| 0.2215305| 0.2219905| 0.402287|
|1  |rowMins_X_S           | 0.269581| 0.2702595| 0.2718488| 0.2704820| 0.2707330| 0.302744|
|3  |rowMins(X[cols,rows]) | 0.456687| 0.4580785| 0.5006816| 0.4588535| 0.4605380| 1.819423|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins_X_S           | 1.221747| 1.221415| 1.213410| 1.220970| 1.219570| 0.7525573|
|3  |rowMins(X[cols,rows]) | 2.069716| 2.070248| 2.234815| 2.071288| 2.074584| 4.5226990|
_Figure: Benchmarking of colMins_X_S(), colMins(X,rows,cols)() and colMins(X[rows,cols])() on double+1000x100 data  as well as rowMins_X_S(), rowMins(X,cols,rows)() and rowMins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x100,benchmark.png)
![](figures/rowMins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMins_X_S | 184.813| 185.1910| 186.2115| 185.386| 185.6105| 236.914|
|2  |rowMins_X_S | 269.581| 270.2595| 271.8488| 270.482| 270.7330| 302.744|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.458669| 1.459356| 1.459893| 1.459021| 1.458608| 1.277864|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 8.49 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:46:18 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



