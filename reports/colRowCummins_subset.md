





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks on subsetted computation

This report benchmark the performance of colCummins() and rowCummins() on subsetted computation.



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
Ncells 611660 32.7    1168576 62.5  1168576  62.5
Vcells 945372  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610586 32.7    1168576 62.5  1168576  62.5
Vcells 942716  7.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.002627| 0.0027715| 0.0031810| 0.0028685| 0.0030205| 0.025402|
|2  |colCummins(X,rows,cols)  | 0.002888| 0.0030845| 0.0032686| 0.0032100| 0.0033705| 0.005012|
|3  |colCummins(X[rows,cols]) | 0.003789| 0.0039400| 0.0041452| 0.0040535| 0.0042410| 0.007416|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.099353| 1.112935| 1.027516| 1.119052| 1.115875| 0.1973073|
|3  |colCummins(X[rows,cols]) | 1.442330| 1.421613| 1.303105| 1.413108| 1.404072| 0.2919455|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.002650| 0.0029045| 0.0032162| 0.0030015| 0.0031395| 0.021728|
|2  |rowCummins(X,cols,rows)  | 0.003018| 0.0032330| 0.0034247| 0.0033460| 0.0035570| 0.005342|
|3  |rowCummins(X[cols,rows]) | 0.003966| 0.0041320| 0.0042968| 0.0042090| 0.0043555| 0.008386|


|   |expr                     |      min|      lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.138868| 1.11310| 1.064837| 1.114776| 1.132983| 0.2458579|
|3  |rowCummins(X[cols,rows]) | 1.496604| 1.42262| 1.335990| 1.402299| 1.387323| 0.3859536|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x10,benchmark.png)
![](figures/rowCummins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCummins_X_S | 2.627| 2.7715| 3.18104| 2.8685| 3.0205| 25.402|
|2  |rowCummins_X_S | 2.650| 2.9045| 3.21620| 3.0015| 3.1395| 21.728|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins_X_S | 1.008755| 1.047988| 1.011053| 1.046366| 1.039397| 0.8553657|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610653 32.7    1168576 62.5  1168576  62.5
Vcells 946357  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610647 32.7    1168576 62.5  1168576  62.5
Vcells 951440  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.014011| 0.0143175| 0.0148010| 0.0145025| 0.0148025| 0.023429|
|2  |colCummins(X,rows,cols)  | 0.019849| 0.0201230| 0.0208060| 0.0203650| 0.0206875| 0.046744|
|3  |colCummins(X[rows,cols]) | 0.029446| 0.0301575| 0.0307718| 0.0303735| 0.0309980| 0.038597|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.416673| 1.405483| 1.405711| 1.404241| 1.397568| 1.995134|
|3  |colCummins(X[rows,cols]) | 2.101634| 2.106338| 2.079033| 2.094363| 2.094106| 1.647403|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.011173| 0.0115815| 0.0118362| 0.0117225| 0.0118910| 0.018025|
|2  |rowCummins(X,cols,rows)  | 0.018946| 0.0193165| 0.0195755| 0.0194865| 0.0196725| 0.023501|
|3  |rowCummins(X[cols,rows]) | 0.027423| 0.0278370| 0.0283035| 0.0279860| 0.0282240| 0.051686|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.695695| 1.667876| 1.653869| 1.662316| 1.654402| 1.303800|
|3  |rowCummins(X[cols,rows]) | 2.454399| 2.403575| 2.391266| 2.387375| 2.373560| 2.867462|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x100,benchmark.png)
![](figures/rowCummins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S | 11.173| 11.5815| 11.83619| 11.7225| 11.8910| 18.025|
|1  |colCummins_X_S | 14.011| 14.3175| 14.80104| 14.5025| 14.8025| 23.429|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.254005| 1.236239| 1.25049| 1.237151| 1.244849| 1.299806|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610687 32.7    1168576 62.5  1168576  62.5
Vcells 947127  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610681 32.7    1168576 62.5  1168576  62.5
Vcells 952210  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.012628| 0.0129305| 0.0133048| 0.0130735| 0.0133955| 0.021164|
|2  |colCummins(X,rows,cols)  | 0.019284| 0.0196660| 0.0201942| 0.0198325| 0.0202320| 0.029402|
|3  |colCummins(X[rows,cols]) | 0.032597| 0.0330010| 0.0337564| 0.0331260| 0.0334855| 0.058376|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.527083| 1.520900| 1.517806| 1.517000| 1.510358| 1.389246|
|3  |colCummins(X[rows,cols]) | 2.581327| 2.552183| 2.537150| 2.533828| 2.499757| 2.758269|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.012688| 0.013509| 0.0138583| 0.0136405| 0.0138980| 0.032502|
|2  |rowCummins(X,cols,rows)  | 0.019795| 0.020265| 0.0207718| 0.0206160| 0.0209655| 0.032813|
|3  |rowCummins(X[cols,rows]) | 0.028160| 0.029154| 0.0299017| 0.0297670| 0.0300335| 0.038914|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.560136| 1.500111| 1.498875| 1.511381| 1.508526| 1.009569|
|3  |rowCummins(X[cols,rows]) | 2.219420| 2.158117| 2.157679| 2.182251| 2.160994| 1.197280|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x10,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCummins_X_S | 12.628| 12.9305| 13.30483| 13.0735| 13.3955| 21.164|
|2  |rowCummins_X_S | 12.688| 13.5090| 13.85827| 13.6405| 13.8980| 32.502|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCummins_X_S | 1.004751| 1.044739| 1.041597| 1.04337| 1.037513| 1.535721|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610722 32.7    1168576 62.5  1168576  62.5
Vcells 947818  7.3    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610716 32.7    1168576 62.5  1168576  62.5
Vcells 952901  7.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.018683| 0.0193980| 0.0196549| 0.0195440| 0.0197850| 0.023835|
|2  |colCummins(X,rows,cols)  | 0.027871| 0.0287005| 0.0292035| 0.0290525| 0.0293995| 0.034264|
|3  |colCummins(X[rows,cols]) | 0.034381| 0.0349540| 0.0355382| 0.0351355| 0.0354765| 0.064425|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.491784| 1.479560| 1.485813| 1.486518| 1.485949| 1.437550|
|3  |colCummins(X[rows,cols]) | 1.840229| 1.801938| 1.808113| 1.797764| 1.793101| 2.702958|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.009833| 0.0101895| 0.0104648| 0.0103750| 0.0105405| 0.018844|
|2  |rowCummins(X,cols,rows)  | 0.021198| 0.0217175| 0.0221622| 0.0219490| 0.0222600| 0.027384|
|3  |rowCummins(X[cols,rows]) | 0.030039| 0.0302560| 0.0310721| 0.0304945| 0.0307620| 0.054302|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 2.155802| 2.131361| 2.117780| 2.115566| 2.111854| 1.453195|
|3  |rowCummins(X[cols,rows]) | 3.054917| 2.969331| 2.969199| 2.939229| 2.918457| 2.881660|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S |  9.833| 10.1895| 10.46481| 10.375| 10.5405| 18.844|
|1  |colCummins_X_S | 18.683| 19.3980| 19.65488| 19.544| 19.7850| 23.835|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.90003| 1.903724| 1.878188| 1.883759| 1.877046| 1.264859|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610759 32.7    1168576 62.5  1168576  62.5
Vcells 970367  7.5    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610753 32.7    1168576 62.5  1168576  62.5
Vcells 1020450  7.8    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins_X_S           | 0.124804| 0.1254630| 0.1385872| 0.126104| 0.1288265| 1.241491|
|2  |colCummins(X,rows,cols)  | 0.184466| 0.1853500| 0.2126490| 0.185787| 0.1909995| 1.327208|
|3  |colCummins(X[rows,cols]) | 0.286881| 0.2887025| 0.3188289| 0.289985| 0.2971630| 1.426859|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.478046| 1.477328| 1.534406| 1.473284| 1.482610| 1.069044|
|3  |colCummins(X[rows,cols]) | 2.298652| 2.301097| 2.300566| 2.299570| 2.306692| 1.149311|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.073965| 0.074443| 0.1123096| 0.075016| 0.0767205| 1.283560|
|2  |rowCummins(X,cols,rows)  | 0.158251| 0.158759| 0.1616370| 0.159126| 0.1616580| 0.218846|
|3  |rowCummins(X[cols,rows]) | 0.229750| 0.231044| 0.2611034| 0.231864| 0.2376065| 1.447990|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 2.139539| 2.132625| 1.439210| 2.121227| 2.107103| 0.1704992|
|3  |rowCummins(X[cols,rows]) | 3.106199| 3.103636| 2.324855| 3.090861| 3.097041| 1.1281046|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|-------:|--------:|-------:|--------:|--------:|
|2  |rowCummins_X_S |  73.965|  74.443| 112.3096|  75.016|  76.7205| 1283.560|
|1  |colCummins_X_S | 124.804| 125.463| 138.5872| 126.104| 128.8265| 1241.491|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.687339| 1.685357| 1.233975| 1.681028| 1.679167| 0.9672247|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610794 32.7    1168576 62.5  1168576  62.5
Vcells 971017  7.5    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610788 32.7    1168576 62.5  1168576  62.5
Vcells 1021100  7.8    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.102887| 0.1034025| 0.1321631| 0.1046205| 0.1131740| 1.278417|
|2  |colCummins(X,rows,cols)  | 0.159548| 0.1601825| 0.1675642| 0.1606935| 0.1701665| 0.246552|
|3  |colCummins(X[rows,cols]) | 0.252797| 0.2535765| 0.2969302| 0.2550720| 0.2680405| 1.396275|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.550711| 1.549116| 1.267859| 1.535966| 1.503583| 0.1928573|
|3  |colCummins(X[rows,cols]) | 2.457035| 2.452325| 2.246695| 2.438069| 2.368393| 1.0921906|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.084174| 0.0846400| 0.0981183| 0.084950| 0.0870500| 1.248967|
|2  |rowCummins(X,cols,rows)  | 0.153438| 0.1539370| 0.1581667| 0.154320| 0.1583470| 0.264246|
|3  |rowCummins(X[cols,rows]) | 0.255414| 0.2563615| 0.3081165| 0.257079| 0.2635435| 1.437850|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.822867| 1.818726| 1.612001| 1.816598| 1.819035| 0.2115716|
|3  |rowCummins(X[cols,rows]) | 3.034357| 3.028846| 3.140256| 3.026239| 3.027496| 1.1512314|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x100,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|      mean|   median|      uq|      max|
|:--|:--------------|-------:|--------:|---------:|--------:|-------:|--------:|
|2  |rowCummins_X_S |  84.174|  84.6400|  98.11829|  84.9500|  87.050| 1248.967|
|1  |colCummins_X_S | 102.887| 103.4025| 132.16312| 104.6205| 113.174| 1278.417|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins_X_S | 1.222313| 1.221674| 1.346977| 1.231554| 1.300103| 1.02358|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x100,benchmark.png)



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
Ncells  610844 32.7    1168576 62.5  1168576  62.5
Vcells 1062002  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610829 32.7    1168576 62.5  1168576  62.5
Vcells 1062170  8.2    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.002721| 0.0029160| 0.0032462| 0.0030155| 0.0032200| 0.020690|
|2  |colCummins(X,rows,cols)  | 0.003063| 0.0033335| 0.0035008| 0.0034510| 0.0036385| 0.005097|
|3  |colCummins(X[rows,cols]) | 0.003873| 0.0042065| 0.0043732| 0.0043430| 0.0044295| 0.007222|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.125689| 1.143176| 1.078408| 1.144421| 1.129969| 0.2463509|
|3  |colCummins(X[rows,cols]) | 1.423374| 1.442558| 1.347143| 1.440225| 1.375621| 0.3490575|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.002881| 0.003120| 0.0034412| 0.0032380| 0.0033605| 0.022500|
|2  |rowCummins(X,cols,rows)  | 0.003172| 0.003531| 0.0037063| 0.0036170| 0.0037860| 0.006308|
|3  |rowCummins(X[cols,rows]) | 0.004021| 0.004374| 0.0046025| 0.0045165| 0.0047155| 0.008619|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X,cols,rows)  | 1.101007| 1.131731| 1.077029| 1.117048| 1.126618| 0.2803556|
|3  |rowCummins(X[cols,rows]) | 1.395696| 1.401923| 1.337482| 1.394842| 1.403214| 0.3830667|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x10,benchmark.png)
![](figures/rowCummins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|     uq|   max|
|:--|:--------------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colCummins_X_S | 2.721| 2.916| 3.24624| 3.0155| 3.2200| 20.69|
|2  |rowCummins_X_S | 2.881| 3.120| 3.44119| 3.2380| 3.3605| 22.50|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins_X_S | 1.058802| 1.069959| 1.060054| 1.073785| 1.043634| 1.087482|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610869 32.7    1168576 62.5  1168576  62.5
Vcells 1067829  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610863 32.7    1168576 62.5  1168576  62.5
Vcells 1077912  8.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.026665| 0.0271930| 0.0277514| 0.0273190| 0.0276065| 0.037955|
|2  |colCummins(X,rows,cols)  | 0.031267| 0.0316790| 0.0439119| 0.0318775| 0.0321000| 1.189286|
|3  |colCummins(X[rows,cols]) | 0.043312| 0.0436565| 0.0442079| 0.0438725| 0.0443540| 0.051873|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCummins(X,rows,cols)  | 1.172586| 1.164969| 1.582328| 1.166862| 1.162770| 31.334106|
|3  |colCummins(X[rows,cols]) | 1.624302| 1.605431| 1.592994| 1.605934| 1.606651|  1.366697|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.024029| 0.0243910| 0.0251861| 0.0246085| 0.0251475| 0.034889|
|2  |rowCummins(X,cols,rows)  | 0.033299| 0.0336015| 0.0473415| 0.0338360| 0.0344305| 1.276488|
|3  |rowCummins(X[cols,rows]) | 0.040537| 0.0409255| 0.0416965| 0.0411970| 0.0415970| 0.068521|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X,cols,rows)  | 1.385784| 1.377619| 1.879668| 1.374972| 1.369142| 36.587119|
|3  |rowCummins(X[cols,rows]) | 1.687003| 1.677893| 1.655534| 1.674096| 1.654121|  1.963971|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x100,benchmark.png)
![](figures/rowCummins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S | 24.029| 24.391| 25.18612| 24.6085| 25.1475| 34.889|
|1  |colCummins_X_S | 26.665| 27.193| 27.75144| 27.3190| 27.6065| 37.955|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.109701| 1.114878| 1.101854| 1.110145| 1.097783| 1.087879|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610903 32.7    1168576 62.5  1168576  62.5
Vcells 1069113  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610897 32.7    1168576 62.5  1168576  62.5
Vcells 1079196  8.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.024955| 0.0253560| 0.0255858| 0.0254985| 0.0256230| 0.030120|
|2  |colCummins(X,rows,cols)  | 0.029306| 0.0296185| 0.0413774| 0.0297515| 0.0299545| 1.164064|
|3  |colCummins(X[rows,cols]) | 0.046348| 0.0469030| 0.0475257| 0.0470930| 0.0473705| 0.073515|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCummins(X,rows,cols)  | 1.174354| 1.168106| 1.617204| 1.166794| 1.169047| 38.647543|
|3  |colCummins(X[rows,cols]) | 1.857263| 1.849779| 1.857504| 1.846893| 1.848749|  2.440737|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.025346| 0.0258935| 0.0271351| 0.0261235| 0.0265195| 0.050925|
|2  |rowCummins(X,cols,rows)  | 0.034337| 0.0346410| 0.0466777| 0.0348785| 0.0356210| 1.171641|
|3  |rowCummins(X[cols,rows]) | 0.043832| 0.0444700| 0.0456536| 0.0450685| 0.0456805| 0.065321|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCummins(X,cols,rows)  | 1.354731| 1.337826| 1.720198| 1.335139| 1.343200| 23.00719|
|3  |rowCummins(X[cols,rows]) | 1.729346| 1.717419| 1.682455| 1.725209| 1.722525|  1.28269|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x10,benchmark.png)
![](figures/rowCummins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCummins_X_S | 24.955| 25.3560| 25.58578| 25.4985| 25.6230| 30.120|
|2  |rowCummins_X_S | 25.346| 25.8935| 27.13508| 26.1235| 26.5195| 50.925|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins_X_S | 1.015668| 1.021198| 1.060553| 1.024511| 1.034988| 1.690737|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610938 32.7    1168576 62.5  1168576  62.5
Vcells 1069136  8.2    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610932 32.7    1168576 62.5  1168576  62.5
Vcells 1079219  8.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins_X_S           | 0.034404| 0.0350690| 0.0358539| 0.0356085| 0.036078| 0.044086|
|2  |colCummins(X,rows,cols)  | 0.042439| 0.0440335| 0.0563872| 0.0448655| 0.045559| 1.184837|
|3  |colCummins(X[rows,cols]) | 0.053161| 0.0540155| 0.0550301| 0.0544455| 0.055096| 0.084824|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCummins(X,rows,cols)  | 1.233548| 1.255625| 1.572693| 1.259966| 1.262792| 26.875584|
|3  |colCummins(X[rows,cols]) | 1.545198| 1.540264| 1.534843| 1.529003| 1.527136|  1.924057|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.022841| 0.0231910| 0.0234660| 0.0233260| 0.0235595| 0.027356|
|2  |rowCummins(X,cols,rows)  | 0.038798| 0.0392445| 0.0397615| 0.0394250| 0.0397255| 0.049624|
|3  |rowCummins(X[cols,rows]) | 0.044425| 0.0447815| 0.0577264| 0.0449755| 0.0452760| 1.211669|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X,cols,rows)  | 1.698612| 1.692230| 1.694433| 1.690174| 1.686178|  1.814008|
|3  |rowCummins(X[cols,rows]) | 1.944967| 1.930986| 2.460005| 1.928127| 1.921773| 44.292623|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x1000,benchmark.png)
![](figures/rowCummins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S | 22.841| 23.191| 23.46598| 23.3260| 23.5595| 27.356|
|1  |colCummins_X_S | 34.404| 35.069| 35.85393| 35.6085| 36.0780| 44.086|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.506239| 1.512181| 1.527911| 1.526558| 1.531357| 1.611566|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610975 32.7    1168576 62.5  1168576  62.5
Vcells 1114461  8.6    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  610969 32.7    1168576 62.5  1168576  62.5
Vcells 1214544  9.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins_X_S           | 0.243699| 0.2444440| 0.2722950| 0.2450690| 0.251559| 1.377831|
|2  |colCummins(X,rows,cols)  | 0.286004| 0.2871200| 0.3316751| 0.2881415| 0.296723| 1.475627|
|3  |colCummins(X[rows,cols]) | 0.415113| 0.4169765| 0.5054172| 0.4195520| 0.434527| 1.588265|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X,rows,cols)  | 1.173595| 1.174584| 1.218073| 1.175757| 1.179536| 1.070978|
|3  |colCummins(X[rows,cols]) | 1.703384| 1.705816| 1.856138| 1.711975| 1.727336| 1.152729|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins_X_S           | 0.209373| 0.2098030| 0.2507273| 0.215458| 0.2175400| 1.430428|
|2  |rowCummins(X,cols,rows)  | 0.299875| 0.3011325| 0.3674597| 0.309095| 0.3123415| 1.481567|
|3  |rowCummins(X[cols,rows]) | 0.385047| 0.3863615| 0.4712977| 0.396858| 0.4081890| 1.598498|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X,cols,rows)  | 1.432252| 1.435311| 1.465575| 1.434595| 1.435789| 1.035751|
|3  |rowCummins(X[cols,rows]) | 1.839048| 1.841544| 1.879722| 1.841927| 1.876386| 1.117496|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x1000,benchmark.png)
![](figures/rowCummins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|  median|      uq|      max|
|:--|:--------------|-------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins_X_S | 209.373| 209.803| 250.7273| 215.458| 217.540| 1430.428|
|1  |colCummins_X_S | 243.699| 244.444| 272.2950| 245.069| 251.559| 1377.831|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCummins_X_S | 1.163947| 1.165112| 1.086021| 1.137433| 1.15638| 0.9632299|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611010 32.7    1168576 62.5  1168576  62.5
Vcells 1114484  8.6    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X,rows,cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611004 32.7    1168576 62.5  1168576  62.5
Vcells 1214567  9.3    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X,cols,rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols,rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S           | 0.226058| 0.2286435| 0.2719376| 0.2333380| 0.2468560| 1.424735|
|2  |colCummins(X,rows,cols)  | 0.257601| 0.2651840| 0.3190811| 0.2732065| 0.2814785| 1.414174|
|3  |colCummins(X[rows,cols]) | 0.409914| 0.4214310| 0.4910946| 0.4260775| 0.4473590| 1.673189|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X,rows,cols)  | 1.139535| 1.159814| 1.173362| 1.170862| 1.140254| 0.9925874|
|3  |colCummins(X[rows,cols]) | 1.813313| 1.843179| 1.805909| 1.826010| 1.812227| 1.1743861|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCummins_X_S           | 0.214789| 0.2152390| 0.2428683| 0.2156560| 0.2216645|  1.363173|
|2  |rowCummins(X,cols,rows)  | 0.288139| 0.2887695| 0.3345178| 0.2941255| 0.3042240|  1.469088|
|3  |rowCummins(X[cols,rows]) | 0.387025| 0.3890890| 0.8880447| 0.3984090| 0.4049910| 41.111851|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X,cols,rows)  | 1.341498| 1.341623| 1.377363| 1.363864| 1.372453|  1.077697|
|3  |rowCummins(X[cols,rows]) | 1.801885| 1.807707| 3.656487| 1.847428| 1.827045| 30.158939|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data  as well as rowCummins_X_S(), rowCummins(X,cols,rows)() and rowCummins(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x100,benchmark.png)
![](figures/rowCummins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins_X_S | 214.789| 215.2390| 242.8683| 215.656| 221.6645| 1363.173|
|1  |colCummins_X_S | 226.058| 228.6435| 271.9376| 233.338| 246.8560| 1424.735|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.052465| 1.062277| 1.119691| 1.081992| 1.113647| 1.045161|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x100,benchmark.png)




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
Total processing time was 8.17 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCummins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:09:22 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



