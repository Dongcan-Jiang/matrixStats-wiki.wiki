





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
Ncells 615991 32.9    1168576 62.5  1168576  62.5
Vcells 947731  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615574 32.9    1168576 62.5  1168576  62.5
Vcells 947037  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.002364| 0.0026115| 0.0029943| 0.0027460| 0.0029025| 0.023436|
|2  |colDiffs(X,rows,cols)  | 0.002789| 0.0030085| 0.0032616| 0.0031880| 0.0034630| 0.004853|
|3  |colDiffs(X[rows,cols]) | 0.003553| 0.0039000| 0.0040991| 0.0040295| 0.0042250| 0.006082|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.179780| 1.152020| 1.089273| 1.160961| 1.193109| 0.2070746|
|3  |colDiffs(X[rows,cols]) | 1.502961| 1.493395| 1.368966| 1.467407| 1.455642| 0.2595153|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.002522| 0.0026940| 0.0030395| 0.0028000| 0.0029660| 0.021066|
|2  |rowDiffs(X,cols,rows)  | 0.002895| 0.0031025| 0.0033406| 0.0032735| 0.0034755| 0.005019|
|3  |rowDiffs(X[cols,rows]) | 0.003742| 0.0040080| 0.0042139| 0.0041280| 0.0043290| 0.007398|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 1.147898| 1.151633| 1.099051| 1.169107| 1.171780| 0.2382512|
|3  |rowDiffs(X[cols,rows]) | 1.483743| 1.487751| 1.386363| 1.474286| 1.459542| 0.3511820|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 2.364| 2.6115| 2.99431|  2.746| 2.9025| 23.436|
|2  |rowDiffs_X_S | 2.522| 2.6940| 3.03955|  2.800| 2.9660| 21.066|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs_X_S | 1.066836| 1.031591| 1.015109| 1.019665| 1.021878| 0.8988735|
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
Ncells 615641 32.9    1168576 62.5  1168576  62.5
Vcells 950671  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615635 32.9    1168576 62.5  1168576  62.5
Vcells 955754  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.007883| 0.0081480| 0.0083968| 0.0083180| 0.0084955| 0.010877|
|2  |colDiffs(X,rows,cols)  | 0.013763| 0.0141645| 0.0146550| 0.0143385| 0.0144770| 0.037456|
|3  |colDiffs(X[rows,cols]) | 0.023668| 0.0240355| 0.0244050| 0.0241855| 0.0243295| 0.032904|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.745909| 1.738402| 1.745305| 1.723792| 1.704079| 3.443597|
|3  |colDiffs(X[rows,cols]) | 3.002410| 2.949865| 2.906463| 2.907610| 2.863810| 3.025099|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007771| 0.0080940| 0.0083406| 0.0082565| 0.0084260| 0.009969|
|2  |rowDiffs(X,cols,rows)  | 0.015319| 0.0155655| 0.0159537| 0.0156750| 0.0158645| 0.024384|
|3  |rowDiffs(X[cols,rows]) | 0.023644| 0.0239930| 0.0245800| 0.0241810| 0.0244520| 0.046257|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 1.971304| 1.923091| 1.912777| 1.898504| 1.882803| 2.445982|
|3  |rowDiffs(X[cols,rows]) | 3.042594| 2.964294| 2.947028| 2.928723| 2.901970| 4.640084|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|    mean| median|     uq|    max|
|:--|:------------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 7.771| 8.094| 8.34059| 8.2565| 8.4260|  9.969|
|1  |colDiffs_X_S | 7.883| 8.148| 8.39682| 8.3180| 8.4955| 10.877|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.014413| 1.006672| 1.006742| 1.007449| 1.008248| 1.091082|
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
Ncells 615675 32.9    1168576 62.5  1168576  62.5
Vcells 951439  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615669 32.9    1168576 62.5  1168576  62.5
Vcells 956522  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.007376| 0.0076225| 0.0078135| 0.007816| 0.0079585| 0.009236|
|2  |colDiffs(X,rows,cols)  | 0.013811| 0.0141825| 0.0143582| 0.014376| 0.0144800| 0.016677|
|3  |colDiffs(X[rows,cols]) | 0.027316| 0.0276565| 0.0281019| 0.027810| 0.0280260| 0.050310|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 1.872424| 1.860610| 1.837612| 1.839304| 1.819438| 1.805652|
|3  |colDiffs(X[rows,cols]) | 3.703362| 3.628272| 3.596582| 3.558086| 3.521518| 5.447163|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 0.007860| 0.0082685| 0.0087818| 0.008526| 0.008989| 0.026367|
|2  |rowDiffs(X,cols,rows)  | 0.017933| 0.0183385| 0.0186681| 0.018478| 0.018695| 0.030936|
|3  |rowDiffs(X[cols,rows]) | 0.023218| 0.0236765| 0.0243708| 0.024156| 0.024762| 0.027323|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.281552| 2.217875| 2.125784| 2.167253| 2.079764| 1.173285|
|3  |rowDiffs(X[cols,rows]) | 2.953944| 2.863458| 2.775168| 2.833216| 2.754700| 1.036257|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 7.376| 7.6225| 7.81351|  7.816| 7.9585|  9.236|
|2  |rowDiffs_X_S | 7.860| 8.2685| 8.78175|  8.526| 8.9890| 26.367|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.065618| 1.084749| 1.123919| 1.090839| 1.129484| 2.854807|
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
Ncells 615710 32.9    1168576 62.5  1168576  62.5
Vcells 952135  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615704 32.9    1168576 62.5  1168576  62.5
Vcells 957218  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.007156| 0.0076495| 0.0078985| 0.0079045| 0.0080870| 0.010035|
|2  |colDiffs(X,rows,cols)  | 0.014941| 0.0155340| 0.0161206| 0.0162205| 0.0164395| 0.023784|
|3  |colDiffs(X[rows,cols]) | 0.022921| 0.0237185| 0.0250870| 0.0248390| 0.0252670| 0.050081|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 2.087898| 2.030721| 2.040975| 2.052059| 2.032831| 2.370105|
|3  |colDiffs(X[rows,cols]) | 3.203046| 3.100660| 3.176183| 3.142387| 3.124397| 4.990633|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.006841| 0.0071820| 0.0073907| 0.0073375| 0.0075410| 0.008938|
|2  |rowDiffs(X,cols,rows)  | 0.013742| 0.0140615| 0.0145675| 0.0142435| 0.0144825| 0.037531|
|3  |rowDiffs(X[cols,rows]) | 0.026976| 0.0276260| 0.0282254| 0.0278510| 0.0280925| 0.049970|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.008771| 1.957881| 1.971058| 1.941193| 1.920501| 4.199038|
|3  |rowDiffs(X[cols,rows]) | 3.943283| 3.846561| 3.819052| 3.795707| 3.725302| 5.590736|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|    uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowDiffs_X_S | 6.841| 7.1820| 7.39068| 7.3375| 7.541|  8.938|
|1  |colDiffs_X_S | 7.156| 7.6495| 7.89848| 7.9045| 8.087| 10.035|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.046046| 1.065093| 1.068708| 1.077274| 1.072404| 1.122734|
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
Ncells 615738 32.9    1168576 62.5  1168576  62.5
Vcells 974668  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615741 32.9    1168576 62.5  1168576  62.5
Vcells 1024766  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.055938| 0.0562835| 0.1042855| 0.0565510| 0.0570915| 1.250073|
|2  |colDiffs(X,rows,cols)  | 0.112465| 0.1129555| 0.1265720| 0.1131560| 0.1134890| 1.306995|
|3  |colDiffs(X[rows,cols]) | 0.215873| 0.2176555| 0.2340350| 0.2180765| 0.2213455| 1.426211|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 2.010530| 2.006903| 1.213706| 2.000955| 1.987844| 1.045535|
|3  |colDiffs(X[rows,cols]) | 3.859148| 3.867128| 2.244175| 3.856280| 3.877031| 1.140902|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs_X_S           | 0.050522| 0.0510745| 0.0542808| 0.0521935| 0.057033| 0.075951|
|2  |rowDiffs(X,cols,rows)  | 0.116305| 0.1168700| 0.1473659| 0.1183190| 0.130913| 1.371526|
|3  |rowDiffs(X[cols,rows]) | 0.198792| 0.1995930| 0.2583658| 0.2012735| 0.224247| 1.628740|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(X,cols,rows)  | 2.302066| 2.288226| 2.714879| 2.266930| 2.295390| 18.05804|
|3  |rowDiffs(X[cols,rows]) | 3.934761| 3.907880| 4.759797| 3.856294| 3.931881| 21.44462|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|      mean|  median|      uq|      max|
|:--|:------------|------:|-------:|---------:|-------:|-------:|--------:|
|2  |rowDiffs_X_S | 50.522| 51.0745|  54.28084| 52.1935| 57.0330|   75.951|
|1  |colDiffs_X_S | 55.938| 56.2835| 104.28552| 56.5510| 57.0915| 1250.073|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs_X_S | 1.107201| 1.101988| 1.921222| 1.083487| 1.001026| 16.45894|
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
Ncells 615782 32.9    1168576 62.5  1168576  62.5
Vcells 975246  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615776 32.9    1168576 62.5  1168576  62.5
Vcells 1025329  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.051026| 0.051499| 0.0896420| 0.0518515| 0.0532785| 1.335383|
|2  |colDiffs(X,rows,cols)  | 0.106522| 0.106955| 0.1462131| 0.1074625| 0.1140515| 1.295746|
|3  |colDiffs(X[rows,cols]) | 0.200067| 0.200473| 0.2085244| 0.2009705| 0.2124370| 0.281146|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 2.087602| 2.076836| 1.631079| 2.072505| 2.140667| 0.9703179|
|3  |colDiffs(X[rows,cols]) | 3.920883| 3.892755| 2.326192| 3.875886| 3.987293| 0.2105359|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.054788| 0.0562585| 0.0694074| 0.056553| 0.0569025| 1.238853|
|2  |rowDiffs(X,cols,rows)  | 0.127185| 0.1276155| 0.1548407| 0.127810| 0.1283660| 1.381272|
|3  |rowDiffs(X[cols,rows]) | 0.217116| 0.2184340| 0.2577910| 0.219196| 0.2252695| 1.422330|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.321403| 2.268377| 2.230895| 2.260004| 2.255894| 1.114960|
|3  |rowDiffs(X[cols,rows]) | 3.962839| 3.882684| 3.714170| 3.875939| 3.958868| 1.148102|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on integer+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|      max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|--------:|
|1  |colDiffs_X_S | 51.026| 51.4990| 89.64197| 51.8515| 53.2785| 1335.383|
|2  |rowDiffs_X_S | 54.788| 56.2585| 69.40743| 56.5530| 56.9025| 1238.853|


|   |expr         |      min|       lq|      mean|   median|      uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowDiffs_X_S | 1.073727| 1.092419| 0.7742738| 1.090672| 1.06802| 0.9277136|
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
Ncells  615832 32.9    1168576 62.5  1168576  62.5
Vcells 1066214  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615817 32.9    1168576 62.5  1168576  62.5
Vcells 1066382  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.002326| 0.0025865| 0.0028930| 0.0027085| 0.0028370| 0.019420|
|2  |colDiffs(X,rows,cols)  | 0.002778| 0.0029770| 0.0031461| 0.0030865| 0.0032755| 0.004842|
|3  |colDiffs(X[rows,cols]) | 0.003707| 0.0038705| 0.0040534| 0.0039855| 0.0041480| 0.006585|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.194325| 1.150976| 1.087470| 1.139561| 1.154565| 0.2493306|
|3  |colDiffs(X[rows,cols]) | 1.593723| 1.496424| 1.401112| 1.471479| 1.462108| 0.3390834|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.002435| 0.0026425| 0.0030364| 0.0027470| 0.0029195| 0.020033|
|2  |rowDiffs(X,cols,rows)  | 0.002885| 0.0030395| 0.0031650| 0.0031225| 0.0032345| 0.004792|
|3  |rowDiffs(X[cols,rows]) | 0.003776| 0.0039585| 0.0041181| 0.0040365| 0.0042040| 0.006984|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 1.184805| 1.150237| 1.042373| 1.136695| 1.107895| 0.2392053|
|3  |rowDiffs(X[cols,rows]) | 1.550719| 1.498013| 1.356250| 1.469421| 1.439973| 0.3486248|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x10,benchmark.png)
![](figures/rowDiffs_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 2.326| 2.5865| 2.89301| 2.7085| 2.8370| 19.420|
|2  |rowDiffs_X_S | 2.435| 2.6425| 3.03638| 2.7470| 2.9195| 20.033|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowDiffs_X_S | 1.046862| 1.021651| 1.049557| 1.014215| 1.02908| 1.031565|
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
Ncells  615857 32.9    1168576 62.5  1168576  62.5
Vcells 1072020  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615851 32.9    1168576 62.5  1168576  62.5
Vcells 1082103  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.006754| 0.0073720| 0.0197374| 0.0076630| 0.0078365| 1.211761|
|2  |colDiffs(X,rows,cols)  | 0.011973| 0.0128985| 0.0138742| 0.0136325| 0.0139000| 0.039989|
|3  |colDiffs(X[rows,cols]) | 0.023190| 0.0238480| 0.0251433| 0.0253565| 0.0256100| 0.033943|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X,rows,cols)  | 1.772727| 1.749661| 0.7029412| 1.779003| 1.773751| 0.0330007|
|3  |colDiffs(X[rows,cols]) | 3.433521| 3.234943| 1.2738936| 3.308952| 3.268041| 0.0280113|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.006793| 0.0072450| 0.0078585| 0.007589| 0.0078230| 0.018770|
|2  |rowDiffs(X,cols,rows)  | 0.013556| 0.0139730| 0.0269069| 0.014374| 0.0151830| 1.230291|
|3  |rowDiffs(X[cols,rows]) | 0.023006| 0.0236455| 0.0254851| 0.024358| 0.0256095| 0.087008|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X,cols,rows)  | 1.995584| 1.928640| 3.423918| 1.894057| 1.940816| 65.545605|
|3  |rowDiffs(X[cols,rows]) | 3.386722| 3.263699| 3.242990| 3.209646| 3.273616|  4.635482|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x100,benchmark.png)
![](figures/rowDiffs_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|     mean| median|     uq|      max|
|:--|:------------|-----:|-----:|--------:|------:|------:|--------:|
|2  |rowDiffs_X_S | 6.793| 7.245|  7.85852|  7.589| 7.8230|   18.770|
|1  |colDiffs_X_S | 6.754| 7.372| 19.73737|  7.663| 7.8365| 1211.761|


|   |expr         |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs_X_S | 0.9942588| 1.017529| 2.511589| 1.009751| 1.001726| 64.55839|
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
Ncells  615891 32.9    1168576 62.5  1168576  62.5
Vcells 1073281  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615885 32.9    1168576 62.5  1168576  62.5
Vcells 1083364  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.006315| 0.0066565| 0.0070109| 0.0069905| 0.0072340| 0.010031|
|2  |colDiffs(X,rows,cols)  | 0.012306| 0.0127855| 0.0132153| 0.0129905| 0.0131540| 0.026022|
|3  |colDiffs(X[rows,cols]) | 0.027723| 0.0280640| 0.0405269| 0.0283135| 0.0287515| 1.208987|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |colDiffs(X,rows,cols)  | 1.948694| 1.920754| 1.884958| 1.858308| 1.818358|   2.594158|
|3  |colDiffs(X[rows,cols]) | 4.390024| 4.216029| 5.780548| 4.050282| 3.974495| 120.525072|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.007282| 0.0075775| 0.0080469| 0.007680| 0.0079005| 0.026684|
|2  |rowDiffs(X,cols,rows)  | 0.015453| 0.0157575| 0.0162914| 0.015960| 0.0160965| 0.035306|
|3  |rowDiffs(X[cols,rows]) | 0.025006| 0.0259250| 0.0385822| 0.026519| 0.0269085| 1.210310|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.122082| 2.079512| 2.024557| 2.078125| 2.037403|  1.323115|
|3  |rowDiffs(X[cols,rows]) | 3.433947| 3.421313| 4.794669| 3.452995| 3.405924| 45.357143|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 6.315| 6.6565| 7.01091| 6.9905| 7.2340| 10.031|
|2  |rowDiffs_X_S | 7.282| 7.5775| 8.04689| 7.6800| 7.9005| 26.684|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.153128| 1.138361| 1.147767| 1.098634| 1.092134| 2.660153|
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
Ncells  615926 32.9    1168576 62.5  1168576  62.5
Vcells 1073304  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615920 32.9    1168576 62.5  1168576  62.5
Vcells 1083387  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.006144| 0.0065290| 0.0068671| 0.0067325| 0.0069125| 0.012718|
|2  |colDiffs(X,rows,cols)  | 0.012377| 0.0127665| 0.0252747| 0.0129555| 0.0132130| 1.213178|
|3  |colDiffs(X[rows,cols]) | 0.023793| 0.0252690| 0.0265726| 0.0258330| 0.0264760| 0.053935|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colDiffs(X,rows,cols)  | 2.014486| 1.955353| 3.680524| 1.924322| 1.911465| 95.39063|
|3  |colDiffs(X[rows,cols]) | 3.872559| 3.870271| 3.869532| 3.837059| 3.830163|  4.24084|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S           | 0.005901| 0.0062400| 0.0186517| 0.0064885| 0.0068155| 1.207565|
|2  |rowDiffs(X,cols,rows)  | 0.012513| 0.0129030| 0.0132388| 0.0130980| 0.0133775| 0.018566|
|3  |rowDiffs(X[cols,rows]) | 0.027284| 0.0279255| 0.0292714| 0.0284300| 0.0287995| 0.055241|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X,cols,rows)  | 2.120488| 2.067788| 0.7097937| 2.018648| 1.962805| 0.0153747|
|3  |rowDiffs(X[cols,rows]) | 4.623623| 4.475240| 1.5693718| 4.381598| 4.225589| 0.0457458|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|     mean| median|     uq|      max|
|:--|:------------|-----:|-----:|--------:|------:|------:|--------:|
|2  |rowDiffs_X_S | 5.901| 6.240| 18.65166| 6.4885| 6.8155| 1207.565|
|1  |colDiffs_X_S | 6.144| 6.529|  6.86714| 6.7325| 6.9125|   12.718|


|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs_X_S | 1.041179| 1.046314| 0.3681785| 1.037605| 1.014232| 0.0105319|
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
Ncells  615963 32.9    1168576 62.5  1168576  62.5
Vcells 1118597  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615957 32.9    1168576 62.5  1168576  62.5
Vcells 1218680  9.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 0.042452| 0.044858| 0.0948582| 0.046017| 0.048756| 1.271746|
|2  |colDiffs(X,rows,cols)  | 0.097636| 0.098768| 0.1425843| 0.102201| 0.107174| 1.367698|
|3  |colDiffs(X[rows,cols]) | 0.214681| 0.222035| 0.3226328| 0.233172| 0.249151| 1.537846|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 2.299915| 2.201792| 1.503130| 2.220940| 2.198170| 1.075449|
|3  |colDiffs(X[rows,cols]) | 5.057029| 4.949730| 3.401209| 5.067084| 5.110161| 1.209240|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs_X_S           | 0.037070| 0.040473| 0.1037060| 0.0420715| 0.044054| 1.275268|
|2  |rowDiffs(X,cols,rows)  | 0.104348| 0.105005| 0.1429137| 0.1055080| 0.106624| 1.322460|
|3  |rowDiffs(X[cols,rows]) | 0.214100| 0.223471| 0.3052354| 0.2283050| 0.234290| 1.469464|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.814891| 2.594446| 1.378066| 2.507826| 2.420302| 1.037006|
|3  |rowDiffs(X[cols,rows]) | 5.775560| 5.521484| 2.943276| 5.426595| 5.318246| 1.152279|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|      mean|  median|     uq|      max|
|:--|:------------|------:|------:|---------:|-------:|------:|--------:|
|2  |rowDiffs_X_S | 37.070| 40.473| 103.70603| 42.0715| 44.054| 1275.268|
|1  |colDiffs_X_S | 42.452| 44.858|  94.85825| 46.0170| 48.756| 1271.746|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs_X_S | 1.145185| 1.108344| 0.914684| 1.093781| 1.106733| 0.9972382|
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
Ncells  615998 32.9    1168576 62.5  1168576  62.5
Vcells 1118620  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X,rows,cols)` = colDiffs(X, rows = rows, 
+     cols = cols), `colDiffs(X[rows,cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615992 32.9    1168576 62.5  1168576  62.5
Vcells 1218703  9.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X,cols,rows)` = rowDiffs(X, rows = cols, 
+     cols = rows), `rowDiffs(X[cols,rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S           | 0.038143| 0.0413285| 0.0555651| 0.0421920| 0.0437005| 1.296385|
|2  |colDiffs(X,rows,cols)  | 0.092685| 0.0938060| 0.1473568| 0.0943845| 0.0967740| 1.403395|
|3  |colDiffs(X[rows,cols]) | 0.206833| 0.2230975| 0.3386679| 0.2292690| 0.2369170| 1.492910|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X,rows,cols)  | 2.429935| 2.269765| 2.651969| 2.237024| 2.214483| 1.082545|
|3  |colDiffs(X[rows,cols]) | 5.422568| 5.398151| 6.094978| 5.433945| 5.421380| 1.151595|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs_X_S           | 0.042996| 0.0447800| 0.0837314| 0.0459620| 0.0471425|  1.283141|
|2  |rowDiffs(X,cols,rows)  | 0.111295| 0.1124615| 0.1549930| 0.1136195| 0.1169115|  1.384793|
|3  |rowDiffs(X[cols,rows]) | 0.209242| 0.2189640| 0.7865542| 0.2284975| 0.2411855| 43.319507|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X,cols,rows)  | 2.588497| 2.511423| 1.851074| 2.472031| 2.479960|  1.079221|
|3  |rowDiffs(X[cols,rows]) | 4.866546| 4.889772| 9.393781| 4.971444| 5.116095| 33.760520|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X,rows,cols)() and colDiffs(X[rows,cols])() on double+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X,cols,rows)() and rowDiffs(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean| median|      uq|      max|
|:--|:------------|------:|-------:|--------:|------:|-------:|--------:|
|1  |colDiffs_X_S | 38.143| 41.3285| 55.56507| 42.192| 43.7005| 1296.385|
|2  |rowDiffs_X_S | 42.996| 44.7800| 83.73138| 45.962| 47.1425| 1283.141|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs_X_S | 1.127232| 1.083514| 1.506907| 1.089353| 1.078763| 0.9897839|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x100,benchmark.png)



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
Total processing time was 7.99 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:11:17 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



