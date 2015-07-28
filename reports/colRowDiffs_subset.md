





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks on subsetted computation

This report benchmark the performance of colDiffs() and rowDiffs() on subsetted computation.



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
Ncells 616952 33.0    1168576 62.5  1168576  62.5
Vcells 950456  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615632 32.9    1168576 62.5  1168576  62.5
Vcells 947101  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.002268| 0.0025085| 0.0028845| 0.002657| 0.0027650| 0.025196|
|2  |colDiffs(X,rows,cols)  | 0.002735| 0.0029625| 0.0031309| 0.003117| 0.0032785| 0.004541|
|3  |colDiffs(X[rows,cols]) | 0.003465| 0.0037365| 0.0038690| 0.003847| 0.0039370| 0.006835|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.205908| 1.180985| 1.085411| 1.173128| 1.185714| 0.1802270|
|3  |colDiffs(X[rows,cols]) | 1.527778| 1.489536| 1.341276| 1.447874| 1.423870| 0.2712732|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.002338| 0.0025535| 0.0028648| 0.0026875| 0.0028035| 0.020161|
|2  |rowDiffs(X,cols,rows)  | 0.002825| 0.0030035| 0.0031597| 0.0031150| 0.0032520| 0.005186|
|3  |rowDiffs(X[cols,rows]) | 0.003596| 0.0037535| 0.0039396| 0.0038995| 0.0040520| 0.006934|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 1.208298| 1.176229| 1.102957| 1.159070| 1.159979| 0.2572293|
|3  |rowDiffs(X[cols,rows]) | 1.538067| 1.469943| 1.375168| 1.450977| 1.445336| 0.3439314|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 2.268| 2.5085| 2.88453| 2.6570| 2.7650| 25.196|
|2  |rowDiffs_X_S | 2.338| 2.5535| 2.86480| 2.6875| 2.8035| 20.161|


|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs_X_S | 1.030864| 1.017939| 0.9931601| 1.011479| 1.013924| 0.8001667|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615699 32.9    1168576 62.5  1168576  62.5
Vcells 950735  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615693 32.9    1168576 62.5  1168576  62.5
Vcells 955818  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.008211| 0.0086765| 0.0095084| 0.0089210| 0.0108315| 0.012165|
|2  |colDiffs(X,rows,cols)  | 0.013678| 0.0142085| 0.0155421| 0.0148015| 0.0165465| 0.038741|
|3  |colDiffs(X[rows,cols]) | 0.024030| 0.0248060| 0.0269059| 0.0261380| 0.0290695| 0.035389|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.665814| 1.637584| 1.634563| 1.659175| 1.527628| 3.184628|
|3  |colDiffs(X[rows,cols]) | 2.926562| 2.858987| 2.829691| 2.929941| 2.683793| 2.909083|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.008234| 0.0086180| 0.0088542| 0.0087520| 0.0089370| 0.011652|
|2  |rowDiffs(X,cols,rows)  | 0.015331| 0.0156180| 0.0158780| 0.0157770| 0.0159735| 0.018416|
|3  |rowDiffs(X[cols,rows]) | 0.024064| 0.0245195| 0.0254926| 0.0247835| 0.0253065| 0.048961|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 1.861914| 1.812253| 1.793275| 1.802674| 1.787345| 1.580501|
|3  |rowDiffs(X[cols,rows]) | 2.922516| 2.845150| 2.879150| 2.831753| 2.831655| 4.201940|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|      uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-------:|------:|
|2  |rowDiffs_X_S | 8.234| 8.6180| 8.85422|  8.752|  8.9370| 11.652|
|1  |colDiffs_X_S | 8.211| 8.6765| 9.50843|  8.921| 10.8315| 12.165|


|   |expr         |       min|       lq|     mean|  median|       uq|      max|
|:--|:------------|---------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 0.9972067| 1.006788| 1.073887| 1.01931| 1.211984| 1.044027|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615733 32.9    1168576 62.5  1168576  62.5
Vcells 951503  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615727 32.9    1168576 62.5  1168576  62.5
Vcells 956586  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.008100| 0.0084720| 0.0086857| 0.0086735| 0.0088110| 0.010277|
|2  |colDiffs(X,rows,cols)  | 0.014143| 0.0144155| 0.0145670| 0.0144990| 0.0146415| 0.017298|
|3  |colDiffs(X[rows,cols]) | 0.027874| 0.0285805| 0.0290642| 0.0287015| 0.0289465| 0.052730|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.746049| 1.701546| 1.677128| 1.671644| 1.661730| 1.683176|
|3  |colDiffs(X[rows,cols]) | 3.441235| 3.373525| 3.346226| 3.309102| 3.285268| 5.130875|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007633| 0.0081295| 0.0089447| 0.0086540| 0.0093645| 0.027339|
|2  |rowDiffs(X,cols,rows)  | 0.018303| 0.0186015| 0.0192172| 0.0187255| 0.0189385| 0.035610|
|3  |rowDiffs(X[cols,rows]) | 0.023276| 0.0242385| 0.0251549| 0.0248120| 0.0254225| 0.035193|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.397878| 2.288148| 2.148451| 2.163797| 2.022372| 1.302535|
|3  |rowDiffs(X[cols,rows]) | 3.049391| 2.981549| 2.812273| 2.867113| 2.714774| 1.287282|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 7.633| 8.1295| 8.94469| 8.6540| 9.3645| 27.339|
|1  |colDiffs_X_S | 8.100| 8.4720| 8.68568| 8.6735| 8.8110| 10.277|


|   |expr         |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colDiffs_X_S | 1.061182| 1.042131| 0.9710432| 1.002253| 0.9408938| 0.3759099|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615768 32.9    1168576 62.5  1168576  62.5
Vcells 952185  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615762 32.9    1168576 62.5  1168576  62.5
Vcells 957268  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.006907| 0.0073825| 0.0076631| 0.0075415| 0.0077345| 0.009651|
|2  |colDiffs(X,rows,cols)  | 0.014614| 0.0149260| 0.0151868| 0.0150745| 0.0152350| 0.019369|
|3  |colDiffs(X[rows,cols]) | 0.022588| 0.0228410| 0.0237805| 0.0231060| 0.0244015| 0.048843|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 2.115824| 2.021808| 1.981808| 1.998873| 1.969746| 2.006942|
|3  |colDiffs(X[rows,cols]) | 3.270306| 3.093938| 3.103242| 3.063847| 3.154890| 5.060926|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007502| 0.0079055| 0.0082622| 0.0080495| 0.0082245| 0.017040|
|2  |rowDiffs(X,cols,rows)  | 0.014146| 0.0143820| 0.0145790| 0.0145100| 0.0146735| 0.016041|
|3  |rowDiffs(X[cols,rows]) | 0.028033| 0.0284190| 0.0290823| 0.0286440| 0.0289175| 0.052946|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 1.885630| 1.819240| 1.764546| 1.802596| 1.784121| 0.9413732|
|3  |rowDiffs(X[cols,rows]) | 3.736737| 3.594839| 3.519935| 3.558482| 3.516019| 3.1071596|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 6.907| 7.3825| 7.66310| 7.5415| 7.7345|  9.651|
|2  |rowDiffs_X_S | 7.502| 7.9055| 8.26218| 8.0495| 8.2245| 17.040|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs_X_S | 1.086145| 1.070843| 1.078177| 1.067361| 1.063352| 1.76562|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615805 32.9    1168576 62.5  1168576  62.5
Vcells 974725  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615799 32.9    1168576 62.5  1168576  62.5
Vcells 1024808  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.059517| 0.0603860| 0.0859057| 0.0606080| 0.0609145| 1.307501|
|2  |colDiffs(X,rows,cols)  | 0.113075| 0.1136450| 0.1287088| 0.1138170| 0.1141970| 1.367121|
|3  |colDiffs(X[rows,cols]) | 0.228962| 0.2302415| 0.2596150| 0.2310055| 0.2369085| 1.490379|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.899877| 1.881976| 1.498256| 1.877920| 1.874710| 1.045598|
|3  |colDiffs(X[rows,cols]) | 3.847002| 3.812829| 3.022092| 3.811469| 3.889197| 1.139868|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowDiffs_X_S           | 0.058153| 0.0587030| 0.0718408| 0.058964| 0.0592605|  1.297985|
|2  |rowDiffs(X,cols,rows)  | 0.117205| 0.1175605| 0.5477853| 0.117779| 0.1181000| 43.078549|
|3  |rowDiffs(X[cols,rows]) | 0.213605| 0.2166730| 0.2561042| 0.217021| 0.2175315|  1.478931|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.015459| 2.002632| 7.624986| 1.997473| 1.992896| 33.188788|
|3  |rowDiffs(X[cols,rows]) | 3.673155| 3.691004| 3.564884| 3.680568| 3.670767|  1.139405|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean| median|      uq|      max|
|:--|:------------|------:|------:|--------:|------:|-------:|--------:|
|2  |rowDiffs_X_S | 58.153| 58.703| 71.84082| 58.964| 59.2605| 1297.985|
|1  |colDiffs_X_S | 59.517| 60.386| 85.90572| 60.608| 60.9145| 1307.501|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.023455| 1.02867| 1.195779| 1.027881| 1.027911| 1.007331|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615840 32.9    1168576 62.5  1168576  62.5
Vcells 975316  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615834 32.9    1168576 62.5  1168576  62.5
Vcells 1025399  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.059041| 0.0594430| 0.0728233| 0.0597165| 0.0602390| 1.301365|
|2  |colDiffs(X,rows,cols)  | 0.107502| 0.1081245| 0.1351615| 0.1083740| 0.1089285| 1.403496|
|3  |colDiffs(X[rows,cols]) | 0.215983| 0.2180615| 0.2460746| 0.2184465| 0.2197945| 1.496277|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.820803| 1.818961| 1.856021| 1.814808| 1.808272| 1.078480|
|3  |colDiffs(X[rows,cols]) | 3.658187| 3.668413| 3.379065| 3.658059| 3.648708| 1.149775|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.060751| 0.061758| 0.0769432| 0.0620045| 0.0672575| 1.315166|
|2  |rowDiffs(X,cols,rows)  | 0.128021| 0.128483| 0.1599270| 0.1287605| 0.1444140| 1.383894|
|3  |rowDiffs(X[cols,rows]) | 0.230819| 0.232323| 0.2687461| 0.2327590| 0.2597990| 1.683181|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.107307| 2.080427| 2.078506| 2.076631| 2.147181| 1.052258|
|3  |rowDiffs(X[cols,rows]) | 3.799427| 3.761828| 3.492783| 3.753905| 3.862751| 1.279824|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean|  median|      uq|      max|
|:--|:------------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colDiffs_X_S | 59.041| 59.443| 72.82330| 59.7165| 60.2390| 1301.365|
|2  |rowDiffs_X_S | 60.751| 61.758| 76.94325| 62.0045| 67.2575| 1315.166|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.028963| 1.038945| 1.056575| 1.038314| 1.116511| 1.010605|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,1000x100,benchmark.png)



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
Ncells  615890 32.9    1168576 62.5  1168576  62.5
Vcells 1066282  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615875 32.9    1168576 62.5  1168576  62.5
Vcells 1066450  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.002369| 0.0025680| 0.0029120| 0.0027195| 0.0028640| 0.020408|
|2  |colDiffs(X,rows,cols)  | 0.002761| 0.0029455| 0.0030940| 0.0030710| 0.0031705| 0.004769|
|3  |colDiffs(X[rows,cols]) | 0.003612| 0.0037905| 0.0039706| 0.0039030| 0.0040670| 0.006833|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.165471| 1.147002| 1.062522| 1.129252| 1.107018| 0.2336829|
|3  |colDiffs(X[rows,cols]) | 1.524694| 1.476051| 1.363567| 1.435190| 1.420042| 0.3348197|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.002350| 0.0026000| 0.0028916| 0.0027220| 0.0028515| 0.019642|
|2  |rowDiffs(X,cols,rows)  | 0.002781| 0.0030555| 0.0032065| 0.0031545| 0.0033290| 0.004989|
|3  |rowDiffs(X[cols,rows]) | 0.003568| 0.0038305| 0.0040269| 0.0039705| 0.0041390| 0.007439|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 1.183404| 1.175192| 1.108909| 1.158891| 1.167456| 0.2539965|
|3  |rowDiffs(X[cols,rows]) | 1.518298| 1.473269| 1.392621| 1.458670| 1.451517| 0.3787293|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x10,benchmark.png)
![](figures/rowDiffs_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|    mean| median|     uq|    max|
|:--|:------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 2.369| 2.568| 2.91195| 2.7195| 2.8640| 20.408|
|2  |rowDiffs_X_S | 2.350| 2.600| 2.89159| 2.7220| 2.8515| 19.642|


|   |expr         |       min|       lq|      mean|   median|        uq|       max|
|:--|:------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colDiffs_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs_X_S | 0.9919797| 1.012461| 0.9930081| 1.000919| 0.9956355| 0.9624657|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615915 32.9    1168576 62.5  1168576  62.5
Vcells 1072088  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615909 32.9    1168576 62.5  1168576  62.5
Vcells 1082171  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.007422| 0.0076520| 0.0080709| 0.0077540| 0.0079265| 0.013067|
|2  |colDiffs(X,rows,cols)  | 0.012302| 0.0126525| 0.0261947| 0.0128380| 0.0130630| 1.291794|
|3  |colDiffs(X[rows,cols]) | 0.023508| 0.0239070| 0.0245716| 0.0241315| 0.0244835| 0.036910|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colDiffs(X,rows,cols)  | 1.657505| 1.653489| 3.245588| 1.655662| 1.648016| 98.859264|
|3  |colDiffs(X[rows,cols]) | 3.167340| 3.124281| 3.044478| 3.112136| 3.088816|  2.824673|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007302| 0.0076075| 0.0078710| 0.0076905| 0.0078675| 0.012860|
|2  |rowDiffs(X,cols,rows)  | 0.013628| 0.0138980| 0.0142127| 0.0140520| 0.0142040| 0.023537|
|3  |rowDiffs(X[cols,rows]) | 0.023482| 0.0239660| 0.0373682| 0.0242075| 0.0246035| 1.294995|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowDiffs(X,cols,rows)  | 1.866338| 1.826881| 1.805708| 1.827189| 1.805402|   1.830249|
|3  |rowDiffs(X[cols,rows]) | 3.215831| 3.150312| 4.747575| 3.147715| 3.127232| 100.699456|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x100,benchmark.png)
![](figures/rowDiffs_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 7.302| 7.6075| 7.87100| 7.6905| 7.8675| 12.860|
|1  |colDiffs_X_S | 7.422| 7.6520| 8.07087| 7.7540| 7.9265| 13.067|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.016434| 1.00585| 1.025393| 1.008257| 1.007499| 1.016096|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615949 32.9    1168576 62.5  1168576  62.5
Vcells 1073351  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615943 32.9    1168576 62.5  1168576  62.5
Vcells 1083434  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.007036| 0.0074145| 0.0076444| 0.0075320| 0.0076830| 0.010723|
|2  |colDiffs(X,rows,cols)  | 0.012479| 0.0128685| 0.0131515| 0.0130625| 0.0132390| 0.019106|
|3  |colDiffs(X[rows,cols]) | 0.028525| 0.0288485| 0.0423005| 0.0290320| 0.0292765| 1.315700|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |colDiffs(X,rows,cols)  | 1.773593| 1.735586| 1.720419| 1.734267| 1.723155|   1.781778|
|3  |colDiffs(X[rows,cols]) | 4.054150| 3.890822| 5.533547| 3.854487| 3.810556| 122.698872|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007084| 0.0074265| 0.0206522| 0.0075605| 0.0077285| 1.283552|
|2  |rowDiffs(X,cols,rows)  | 0.015383| 0.0156235| 0.0161130| 0.0157770| 0.0159710| 0.036518|
|3  |rowDiffs(X[cols,rows]) | 0.024946| 0.0259145| 0.0265193| 0.0262435| 0.0266840| 0.034145|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 2.171513| 2.103750| 0.7802079| 2.086767| 2.066507| 0.0284507|
|3  |rowDiffs(X[cols,rows]) | 3.521457| 3.489463| 1.2840908| 3.471133| 3.452675| 0.0266020|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|     mean| median|     uq|      max|
|:--|:------------|-----:|------:|--------:|------:|------:|--------:|
|1  |colDiffs_X_S | 7.036| 7.4145|  7.64437| 7.5320| 7.6830|   10.723|
|2  |rowDiffs_X_S | 7.084| 7.4265| 20.65220| 7.5605| 7.7285| 1283.552|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|2  |rowDiffs_X_S | 1.006822| 1.001618| 2.701622| 1.003784| 1.005922| 119.7008|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615984 32.9    1168576 62.5  1168576  62.5
Vcells 1073374  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615978 32.9    1168576 62.5  1168576  62.5
Vcells 1083457  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.006560| 0.0068070| 0.0071660| 0.0069310| 0.0070870| 0.017493|
|2  |colDiffs(X,rows,cols)  | 0.012577| 0.0128575| 0.0130814| 0.0130930| 0.0132245| 0.015069|
|3  |colDiffs(X[rows,cols]) | 0.024743| 0.0254670| 0.0262962| 0.0260055| 0.0265400| 0.055486|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.917226| 1.888864| 1.825474| 1.889049| 1.866022| 0.8614303|
|3  |colDiffs(X[rows,cols]) | 3.771799| 3.741296| 3.669584| 3.752056| 3.744885| 3.1718973|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.006474| 0.0067765| 0.0069819| 0.0069270| 0.0070725| 0.010182|
|2  |rowDiffs(X,cols,rows)  | 0.012569| 0.0128755| 0.0131512| 0.0130650| 0.0132805| 0.015414|
|3  |rowDiffs(X[cols,rows]) | 0.027892| 0.0282130| 0.0287854| 0.0283505| 0.0286295| 0.056140|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 1.941458| 1.900022| 1.883622| 1.886098| 1.877766| 1.513848|
|3  |rowDiffs(X[cols,rows]) | 4.308310| 4.163359| 4.122868| 4.092753| 4.048003| 5.513651|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 6.474| 6.7765| 6.98188|  6.927| 7.0725| 10.182|
|1  |colDiffs_X_S | 6.560| 6.8070| 7.16600|  6.931| 7.0870| 17.493|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colDiffs_X_S | 1.013284| 1.004501| 1.026371| 1.000577| 1.00205| 1.718032|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616021 32.9    1168576 62.5  1168576  62.5
Vcells 1118669  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616015 32.9    1168576 62.5  1168576  62.5
Vcells 1218752  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs_X_S           | 0.049393| 0.0501570| 0.0651228| 0.0507175| 0.051881| 1.296047|
|2  |colDiffs(X,rows,cols)  | 0.098680| 0.0995205| 0.1642830| 0.1000870| 0.101368| 1.359692|
|3  |colDiffs(X[rows,cols]) | 0.232803| 0.2342995| 0.3146548| 0.2356925| 0.238861| 1.511890|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.997854| 1.984180| 2.522667| 1.973421| 1.953856| 1.049107|
|3  |colDiffs(X[rows,cols]) | 4.713279| 4.671322| 4.831716| 4.647163| 4.604017| 1.166540|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.046644| 0.0473380| 0.0617793| 0.0477345| 0.0485765| 1.285950|
|2  |rowDiffs(X,cols,rows)  | 0.105801| 0.1065020| 0.1706369| 0.1071000| 0.1078500| 1.376178|
|3  |rowDiffs(X[cols,rows]) | 0.233035| 0.2341725| 0.3144806| 0.2350990| 0.2370290| 1.562332|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.268266| 2.249820| 2.762040| 2.243660| 2.220209| 1.070164|
|3  |rowDiffs(X[cols,rows]) | 4.996034| 4.946819| 5.090387| 4.925138| 4.879499| 1.214924|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean|  median|      uq|      max|
|:--|:------------|------:|------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs_X_S | 46.644| 47.338| 61.77930| 47.7345| 48.5765| 1285.950|
|1  |colDiffs_X_S | 49.393| 50.157| 65.12277| 50.7175| 51.8810| 1296.047|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.058936| 1.059551| 1.05412| 1.062491| 1.068027| 1.007852|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616056 33.0    1168576 62.5  1168576  62.5
Vcells 1118692  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616050 33.0    1168576 62.5  1168576  62.5
Vcells 1218775  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.047158| 0.0481930| 0.1016398| 0.0486645| 0.0504395| 1.402183|
|2  |colDiffs(X,rows,cols)  | 0.093623| 0.0946725| 0.1346829| 0.0952175| 0.0958095| 1.361947|
|3  |colDiffs(X[rows,cols]) | 0.233402| 0.2350395| 0.2909653| 0.2365470| 0.2410875| 1.567929|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.985305| 1.964445| 1.325100| 1.956611| 1.899493| 0.9713047|
|3  |colDiffs(X[rows,cols]) | 4.949362| 4.877046| 2.862709| 4.860771| 4.779736| 1.1182057|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.049932| 0.0544620| 0.0950435| 0.0553270| 0.0570810| 1.413860|
|2  |rowDiffs(X,cols,rows)  | 0.113884| 0.1210525| 0.1520382| 0.1244445| 0.1254625| 1.494158|
|3  |rowDiffs(X[cols,rows]) | 0.235927| 0.2515930| 0.3626306| 0.2567925| 0.2638705| 1.777361|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.280782| 2.222697| 1.599669| 2.249254| 2.197973| 1.056793|
|3  |rowDiffs(X[cols,rows]) | 4.724966| 4.619606| 3.815418| 4.641360| 4.622738| 1.257098|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|      mean|  median|      uq|      max|
|:--|:------------|------:|------:|---------:|-------:|-------:|--------:|
|1  |colDiffs_X_S | 47.158| 48.193| 101.63983| 48.6645| 50.4395| 1402.183|
|2  |rowDiffs_X_S | 49.932| 54.462|  95.04349| 55.3270| 57.0810| 1413.860|


|   |expr         |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.058823| 1.130081| 0.9351008| 1.136907| 1.131673| 1.008328|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x100,benchmark.png)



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
Total processing time was 8.13 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowDiffs_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:41:53 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



