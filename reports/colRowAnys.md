





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks

This report benchmark the performance of colAnys() and rowAnys() against alternative methods.

## Alternative methods

* apply() + any()
* colSums() > 0 or rowSums() > 0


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605748 32.4    1168576 62.5  1168576  62.5
Vcells 936712  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605079 32.4    1168576 62.5  1168576  62.5
Vcells 935269  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.003096| 0.0037615| 0.0050430| 0.0051120| 0.0057040| 0.027600|
|3  |colSums > 0 | 0.005178| 0.0059925| 0.0070838| 0.0070515| 0.0077065| 0.024896|
|2  |apply+any   | 0.027941| 0.0297670| 0.0312946| 0.0307965| 0.0315900| 0.062878|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colSums > 0 | 1.672481| 1.593114| 1.404695| 1.379401| 1.351069| 0.902029|
|2  |apply+any   | 9.024871| 7.913598| 6.205602| 6.024355| 5.538219| 2.278188|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.003200| 0.0040100| 0.0052235| 0.0055075| 0.0059010| 0.022616|
|3  |rowSums > 0 | 0.004673| 0.0054370| 0.0064168| 0.0065670| 0.0069485| 0.019835|
|2  |apply+any   | 0.029084| 0.0304815| 0.0323528| 0.0316405| 0.0324340| 0.063333|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 | 1.460312| 1.355860| 1.228451| 1.192374| 1.177512| 0.877034|
|2  |apply+any   | 9.088750| 7.601372| 6.193676| 5.744984| 5.496357| 2.800363|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|    max|
|:--|:-------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnys | 3.096| 3.7615| 5.04296| 5.1120| 5.704| 27.600|
|2  |rowAnys | 3.200| 4.0100| 5.22352| 5.5075| 5.901| 22.616|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnys | 1.033592| 1.066064| 1.035804| 1.077367| 1.034537| 0.8194203|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605139 32.4    1168576 62.5  1168576  62.5
Vcells 936449  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605133 32.4    1168576 62.5  1168576  62.5
Vcells 941492  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.003359| 0.0041000| 0.0055583| 0.0051340| 0.0064895| 0.025477|
|3  |colSums > 0 | 0.014378| 0.0153775| 0.0165441| 0.0167375| 0.0173335| 0.027381|
|2  |apply+any   | 0.211948| 0.2158510| 0.2194873| 0.2174810| 0.2215755| 0.273471|


|   |expr        |       min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |  4.280441|  3.75061|  2.976473|  3.260129|  2.671007|  1.074734|
|2  |apply+any   | 63.098541| 52.64659| 39.488283| 42.360927| 34.143694| 10.734035|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     | 0.012449| 0.0130930| 0.0146407| 0.015162| 0.0155480| 0.031746|
|3  |rowSums > 0 | 0.033860| 0.0347425| 0.0358939| 0.035993| 0.0363565| 0.052946|
|2  |apply+any   | 0.211139| 0.2153035| 0.2187012| 0.217104| 0.2195410| 0.291451|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums > 0 |  2.719897|  2.653517|  2.451661|  2.373895|  2.338339| 1.667801|
|2  |apply+any   | 16.960318| 16.444169| 14.937936| 14.318955| 14.120208| 9.180716|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colAnys |  3.359|  4.100|  5.55829|  5.134|  6.4895| 25.477|
|2  |rowAnys | 12.449| 13.093| 14.64066| 15.162| 15.5480| 31.746|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnys | 3.706163| 3.193415| 2.634022| 2.953253| 2.39587| 1.246065|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605175 32.4    1168576 62.5  1168576  62.5
Vcells 936679  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605169 32.4    1168576 62.5  1168576  62.5
Vcells 941722  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002860| 0.0035865| 0.0049341| 0.0047025| 0.0059165| 0.019304|
|3  |colSums > 0 | 0.013504| 0.0142610| 0.0156727| 0.0155870| 0.0164165| 0.031480|
|2  |apply+any   | 0.113548| 0.1158260| 0.1176229| 0.1166110| 0.1172940| 0.156741|


|   |expr        |       min|      lq|      mean|   median|        uq|      max|
|:--|:-----------|---------:|-------:|---------:|--------:|---------:|--------:|
|1  |colAnys     |  1.000000|  1.0000|  1.000000|  1.00000|  1.000000| 1.000000|
|3  |colSums > 0 |  4.721678|  3.9763|  3.176424|  3.31462|  2.774698| 1.630750|
|2  |apply+any   | 39.702098| 32.2950| 23.838878| 24.79766| 19.824897| 8.119613|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.012927| 0.0135675| 0.0150369| 0.0149935| 0.0159935| 0.033516|
|3  |rowSums > 0 | 0.034168| 0.0348425| 0.0359017| 0.0358140| 0.0365820| 0.047149|
|2  |apply+any   | 0.113718| 0.1157280| 0.1171371| 0.1162620| 0.1175070| 0.148052|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 | 2.643150| 2.568086| 2.387578| 2.388635| 2.287304| 1.406761|
|2  |apply+any   | 8.796937| 8.529796| 7.789992| 7.754160| 7.347172| 4.417353|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  2.860|  3.5865|  4.93408|  4.7025|  5.9165| 19.304|
|2  |rowAnys | 12.927| 13.5675| 15.03687| 14.9935| 15.9935| 33.516|


|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colAnys | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |rowAnys | 4.51993| 3.782936| 3.047553| 3.18841| 2.703203| 1.73622|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605649 32.4    1168576 62.5  1168576  62.5
Vcells 938206  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605643 32.4    1168576 62.5  1168576  62.5
Vcells 943249  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys     | 0.007550| 0.0094110| 0.0119714| 0.0116965| 0.013826| 0.030423|
|3  |colSums > 0 | 0.022794| 0.0244575| 0.0263231| 0.0255970| 0.027430| 0.036875|
|2  |apply+any   | 1.040502| 1.0887385| 1.1684711| 1.1315245| 1.177566| 2.416556|


|   |expr        |        min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|----------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |   1.000000|   1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |   3.019073|   2.59882|  2.198828|  2.188432|  1.983943|  1.212076|
|2  |apply+any   | 137.814834| 115.68787| 97.604890| 96.740435| 85.170440| 79.431877|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.020805| 0.0230575| 0.0260101| 0.0250425| 0.0276325| 0.051843|
|3  |rowSums > 0 | 0.040208| 0.0416995| 0.0427814| 0.0423685| 0.0431515| 0.055390|
|2  |apply+any   | 1.050367| 1.0776390| 1.1382229| 1.1015855| 1.1400560| 2.296618|


|   |expr        |       min|        lq|     mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  1.932612|  1.808501|  1.64480|  1.691864|  1.561621|  1.068418|
|2  |apply+any   | 50.486277| 46.737027| 43.76082| 43.988639| 41.257794| 44.299481|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  7.550|  9.4110| 11.97144| 11.6965| 13.8260| 30.423|
|2  |rowAnys | 20.805| 23.0575| 26.01009| 25.0425| 27.6325| 51.843|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnys | 2.755629| 2.450058| 2.172678| 2.141025| 1.99859| 1.704073|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605682 32.4    1168576 62.5  1168576  62.5
Vcells 938593  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605676 32.4    1168576 62.5  1168576  62.5
Vcells 988636  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.010502| 0.012927| 0.0171197| 0.0154845| 0.0191645| 0.032100|
|3  |colSums > 0 | 0.098422| 0.099448| 0.1046735| 0.1032620| 0.1082860| 0.122248|
|2  |apply+any   | 1.926507| 1.961180| 2.2491783| 1.9786895| 2.1378655| 4.852596|


|   |expr        |        min|         lq|     mean|     median|         uq|        max|
|:--|:-----------|----------:|----------:|--------:|----------:|----------:|----------:|
|1  |colAnys     |   1.000000|   1.000000|   1.0000|   1.000000|   1.000000|   1.000000|
|3  |colSums > 0 |   9.371739|   7.693046|   6.1142|   6.668733|   5.650343|   3.808349|
|2  |apply+any   | 183.441916| 151.711882| 131.3792| 127.785172| 111.553419| 151.171215|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.096550| 0.099826| 0.1067934| 0.1030395| 0.1120695| 0.184389|
|3  |rowSums > 0 | 0.292937| 0.293771| 0.3228777| 0.2952620| 0.3041045| 2.417178|
|2  |apply+any   | 1.946270| 1.965931| 2.2006958| 1.9831970| 2.0436475| 4.536855|


|   |expr        |       min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowSums > 0 |  3.034044|  2.94283|  3.023386|  2.865522|  2.713535| 13.10912|
|2  |apply+any   | 20.158156| 19.69358| 20.607039| 19.246959| 18.235537| 24.60480|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|      mean|   median|       uq|     max|
|:--|:-------|------:|------:|---------:|--------:|--------:|-------:|
|1  |colAnys | 10.502| 12.927|  17.11974|  15.4845|  19.1645|  32.100|
|2  |rowAnys | 96.550| 99.826| 106.79340| 103.0395| 112.0695| 184.389|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 9.193487| 7.722287| 6.238027| 6.654364| 5.847765| 5.744206|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605719 32.4    1168576 62.5  1168576  62.5
Vcells 939143  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605713 32.4    1168576 62.5  1168576  62.5
Vcells 989186  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.003742| 0.0047735| 0.0079562| 0.0069355| 0.0089805| 0.022411|
|3  |colSums > 0 | 0.092141| 0.0928365| 0.0973232| 0.0968650| 0.1009455| 0.112801|
|2  |apply+any   | 0.967656| 0.9743310| 1.1227678| 1.0019200| 1.0583285| 2.535830|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnys     |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.000000|
|3  |colSums > 0 |  24.62346|  19.44831|  12.23234|  13.96655|  11.24052|   5.033287|
|2  |apply+any   | 258.59327| 204.11250| 141.11825| 144.46255| 117.84739| 113.151131|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAnys     | 0.093899| 0.0970685| 0.1018704| 0.1004245| 0.105976|  0.135923|
|3  |rowSums > 0 | 0.293011| 0.2945850| 0.3060975| 0.3023895| 0.320011|  0.338880|
|2  |apply+any   | 0.981063| 0.9879030| 1.5376906| 1.0018825| 1.072341| 43.040215|


|   |expr        |       min|        lq|      mean|   median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|----------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000| 1.000000|  1.000000|   1.000000|
|3  |rowSums > 0 |  3.120491|  3.034816|  3.004774| 3.011113|  3.019655|   2.493176|
|2  |apply+any   | 10.448066| 10.177380| 15.094577| 9.976475| 10.118716| 316.651450|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|      mean|   median|       uq|     max|
|:--|:-------|------:|-------:|---------:|--------:|--------:|-------:|
|1  |colAnys |  3.742|  4.7735|   7.95622|   6.9355|   8.9805|  22.411|
|2  |rowAnys | 93.899| 97.0685| 101.87040| 100.4245| 105.9760| 135.923|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys | 25.09327| 20.33487| 12.80387| 14.47978| 11.80068| 6.065013|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
Total processing time was 4.87 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnys')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:38:32 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



