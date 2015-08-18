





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
Ncells 606305 32.4    1168576 62.5  1168576  62.5
Vcells 938116  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605444 32.4    1168576 62.5  1168576  62.5
Vcells 936064  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys     | 0.002990| 0.0037935| 0.0049667| 0.0050820| 0.005573| 0.023402|
|3  |colSums > 0 | 0.005112| 0.0060580| 0.0069900| 0.0069725| 0.007478| 0.024981|
|2  |apply+any   | 0.027369| 0.0289435| 0.0302622| 0.0298055| 0.030787| 0.061135|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colSums > 0 | 1.709699| 1.596942| 1.407368| 1.371999| 1.341827| 1.067473|
|2  |apply+any   | 9.153512| 7.629761| 6.093038| 5.864915| 5.524314| 2.612384|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     | 0.003124| 0.003881| 0.0049236| 0.005181| 0.0054185| 0.021001|
|3  |rowSums > 0 | 0.004213| 0.005079| 0.0059470| 0.006048| 0.0063975| 0.020501|
|2  |apply+any   | 0.026946| 0.028071| 0.0294352| 0.028981| 0.0299275| 0.059435|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowSums > 0 | 1.348591| 1.308683| 1.207846| 1.167342| 1.180677| 0.9761916|
|2  |apply+any   | 8.625480| 7.232930| 5.978351| 5.593708| 5.523207| 2.8301033|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnys | 2.990| 3.7935| 4.96669|  5.082| 5.5730| 23.402|
|2  |rowAnys | 3.124| 3.8810| 4.92364|  5.181| 5.4185| 21.001|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colAnys | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowAnys | 1.044816| 1.023066| 0.9913323| 1.019481| 0.9722771| 0.8974019|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605505 32.4    1168576 62.5  1168576  62.5
Vcells 937252  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605499 32.4    1168576 62.5  1168576  62.5
Vcells 942295  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colAnys     | 0.003424| 0.004081| 0.0056943| 0.005435| 0.0065200| 0.024762|
|3  |colSums > 0 | 0.014394| 0.015754| 0.0167084| 0.016770| 0.0173325| 0.026380|
|2  |apply+any   | 0.212102| 0.214771| 0.2187948| 0.216796| 0.2203885| 0.276485|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |  4.203855|  3.860328|  2.934214|  3.085557|  2.658359|  1.065342|
|2  |apply+any   | 61.945678| 52.627052| 38.423197| 39.888868| 33.801917| 11.165697|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     | 0.012583| 0.0134955| 0.0148849| 0.015085| 0.0156645| 0.031977|
|3  |rowSums > 0 | 0.033838| 0.0352440| 0.0364136| 0.036236| 0.0370350| 0.052849|
|2  |apply+any   | 0.210988| 0.2148290| 0.2215612| 0.218780| 0.2244985| 0.285437|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums > 0 |  2.689184|  2.611537|  2.446343|  2.402121|  2.364263| 1.652719|
|2  |apply+any   | 16.767702| 15.918565| 14.884967| 14.503149| 14.331674| 8.926322|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAnys |  3.424|  4.0810|  5.69434|  5.435|  6.5200| 24.762|
|2  |rowAnys | 12.583| 13.4955| 14.88490| 15.085| 15.6645| 31.977|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 3.674942| 3.30691| 2.613982| 2.775529| 2.402531| 1.291374|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605541 32.4    1168576 62.5  1168576  62.5
Vcells 937482  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605535 32.4    1168576 62.5  1168576  62.5
Vcells 942525  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002926| 0.0037095| 0.0050482| 0.0049850| 0.0059035| 0.019910|
|3  |colSums > 0 | 0.013310| 0.0144425| 0.0154340| 0.0153395| 0.0161970| 0.025099|
|2  |apply+any   | 0.113094| 0.1148945| 0.1170880| 0.1154345| 0.1164900| 0.170991|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums > 0 |  4.548872|  3.893382|  3.057317|  3.077131|  2.743627| 1.260623|
|2  |apply+any   | 38.651401| 30.973042| 23.193916| 23.156369| 19.732362| 8.588197|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.013053| 0.0149635| 0.0166566| 0.0159345| 0.0175895| 0.040533|
|3  |rowSums > 0 | 0.034115| 0.0363730| 0.0393115| 0.0383045| 0.0408045| 0.063572|
|2  |apply+any   | 0.114135| 0.1165155| 0.1238764| 0.1187305| 0.1289090| 0.170867|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 | 2.613575| 2.430782| 2.360117| 2.403872| 2.319822| 1.568401|
|2  |apply+any   | 8.743967| 7.786647| 7.437076| 7.451159| 7.328747| 4.215503|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  2.926|  3.7095|  5.04822|  4.9850|  5.9035| 19.910|
|2  |rowAnys | 13.053| 14.9635| 16.65660| 15.9345| 17.5895| 40.533|


|   |expr    |      min|       lq|   mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|------:|-------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.0000| 1.00000| 1.000000| 1.000000|
|2  |rowAnys | 4.461039| 4.033832| 3.2995| 3.19649| 2.979504| 2.035811|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605579 32.4    1168576 62.5  1168576  62.5
Vcells 938095  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605573 32.4    1168576 62.5  1168576  62.5
Vcells 943138  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.007302| 0.0091225| 0.0118687| 0.0111975| 0.0132865| 0.030011|
|3  |colSums > 0 | 0.022733| 0.0241540| 0.0259311| 0.0255345| 0.0268125| 0.037461|
|2  |apply+any   | 1.050357| 1.0892835| 1.1548236| 1.1273855| 1.1832790| 2.315349|


|   |expr        |        min|         lq|      mean|     median|        uq|       max|
|:--|:-----------|----------:|----------:|---------:|----------:|---------:|---------:|
|1  |colAnys     |   1.000000|   1.000000|  1.000000|   1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |   3.113257|   2.647739|  2.184831|   2.280375|  2.018026|  1.248242|
|2  |apply+any   | 143.845111| 119.406248| 97.300090| 100.681893| 89.058744| 77.150012|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     | 0.021314| 0.0233395| 0.0259957| 0.025317| 0.0271635| 0.047180|
|3  |rowSums > 0 | 0.040255| 0.0419885| 0.0434060| 0.042599| 0.0434655| 0.064052|
|2  |apply+any   | 1.041142| 1.0744245| 1.1389007| 1.102657| 1.1781340| 2.239783|


|   |expr        |       min|        lq|     mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  1.888665|  1.799032|  1.66974|  1.682624|  1.600144|  1.357609|
|2  |apply+any   | 48.847800| 46.034598| 43.81112| 43.554015| 43.371951| 47.473145|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  7.302|  9.1225| 11.86868| 11.1975| 13.2865| 30.011|
|2  |rowAnys | 21.314| 23.3395| 25.99570| 25.3170| 27.1635| 47.180|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnys | 2.918926| 2.558454| 2.190277| 2.260951| 2.044444| 1.57209|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605612 32.4    1168576 62.5  1168576  62.5
Vcells 938482  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605606 32.4    1168576 62.5  1168576  62.5
Vcells 988525  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.008948| 0.0115890| 0.0163975| 0.0137495| 0.0191980| 0.036819|
|3  |colSums > 0 | 0.098365| 0.1003565| 0.1052710| 0.1019410| 0.1078505| 0.154521|
|2  |apply+any   | 1.931562| 1.9566915| 2.2225808| 1.9995685| 2.0573650| 4.582664|


|   |expr        |       min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colAnys     |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |colSums > 0 |  10.99296|   8.659634|   6.419939|   7.414161|   5.617799|   4.196773|
|2  |apply+any   | 215.86522| 168.840409| 135.543881| 145.428452| 107.165590| 124.464651|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys     | 0.095828| 0.1007445| 0.1068187| 0.1030620| 0.112130| 0.154602|
|3  |rowSums > 0 | 0.292571| 0.2938770| 0.3266723| 0.2977365| 0.305016| 2.767901|
|2  |apply+any   | 1.931206| 1.9546580| 2.1625636| 1.9798355| 2.028799| 4.476783|


|   |expr        |       min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|3  |rowSums > 0 |  3.053085|  2.917053|  3.058193|  2.888907|  2.72020| 17.90340|
|2  |apply+any   | 20.152836| 19.402131| 20.245172| 19.210141| 18.09328| 28.95682|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|       lq|     mean|   median|      uq|     max|
|:--|:-------|------:|--------:|--------:|--------:|-------:|-------:|
|1  |colAnys |  8.948|  11.5890|  16.3975|  13.7495|  19.198|  36.819|
|2  |rowAnys | 95.828| 100.7445| 106.8187| 103.0620| 112.130| 154.602|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnys |  1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 10.70943| 8.693114| 6.51433| 7.495691| 5.840713| 4.198973|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605649 32.4    1168576 62.5  1168576  62.5
Vcells 939033  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605643 32.4    1168576 62.5  1168576  62.5
Vcells 989076  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.003856| 0.0046075| 0.0078853| 0.0068205| 0.0084055| 0.022486|
|3  |colSums > 0 | 0.092088| 0.0926275| 0.0948146| 0.0931740| 0.0955865| 0.115747|
|2  |apply+any   | 0.963195| 0.9705220| 1.0924849| 0.9805495| 0.9975410| 2.407088|


|   |expr        |       min|        lq|      mean|    median|       uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |colAnys     |   1.00000|   1.00000|   1.00000|   1.00000|   1.0000|   1.000000|
|3  |colSums > 0 |  23.88174|  20.10364|  12.02424|  13.66088|  11.3719|   5.147514|
|2  |apply+any   | 249.79123| 210.63961| 138.54721| 143.76505| 118.6772| 107.048297|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.094011| 0.0951745| 0.0986906| 0.0975115| 0.0999945| 0.112923|
|3  |rowSums > 0 | 0.292942| 0.2938410| 0.2993078| 0.2948375| 0.3021990| 0.361859|
|2  |apply+any   | 0.971532| 0.9781270| 1.1007949| 0.9874050| 1.0092760| 2.401267|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  3.11604|  3.087392|  3.032788|  3.023618|  3.022156|  3.204476|
|2  |apply+any   | 10.33424| 10.277196| 11.153995| 10.126036| 10.093315| 21.264640|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnys |  3.856|  4.6075|  7.88529|  6.8205|  8.4055|  22.486|
|2  |rowAnys | 94.011| 95.1745| 98.69064| 97.5115| 99.9945| 112.923|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys | 24.38045| 20.65643| 12.51579| 14.29683| 11.89632| 5.021925|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 4.73 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:07:51 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



