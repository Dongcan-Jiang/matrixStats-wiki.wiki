





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks  on subsetted computation

This report benchmark the performance of colVars() and rowVars() on subsetted computation.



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1734113 92.7    2637877 140.9  2637877 140.9
Vcells 1721889 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733468 92.6    2637877 140.9  2637877 140.9
Vcells 1720334 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colVars_X_S           | 0.003442| 0.0036800| 0.0041488| 0.0038190| 0.003917| 0.030322|
|2  |colVars(X,rows,cols)  | 0.003787| 0.0040880| 0.0042410| 0.0042200| 0.004390| 0.005585|
|3  |colVars(X[rows,cols]) | 0.004934| 0.0052005| 0.0054006| 0.0053315| 0.005527| 0.008723|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X,rows,cols)  | 1.100232| 1.110870| 1.022213| 1.105001| 1.120756| 0.1841897|
|3  |colVars(X[rows,cols]) | 1.433469| 1.413179| 1.301713| 1.396046| 1.411029| 0.2876789|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.003050| 0.0033915| 0.0037295| 0.0035400| 0.0036320| 0.024928|
|2  |rowVars(X,cols,rows)  | 0.003538| 0.0037910| 0.0039590| 0.0039215| 0.0041185| 0.005593|
|3  |rowVars(X[cols,rows]) | 0.004639| 0.0048470| 0.0050294| 0.0049750| 0.0051445| 0.008593|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.160000| 1.117795| 1.061556| 1.107768| 1.133948| 0.2243662|
|3  |rowVars(X[cols,rows]) | 1.520984| 1.429161| 1.348543| 1.405367| 1.416437| 0.3447128|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x10,benchmark.png)
![](figures/rowVars_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowVars_X_S | 3.050| 3.3915| 3.72947|  3.540| 3.632| 24.928|
|1  |colVars_X_S | 3.442| 3.6800| 4.14885|  3.819| 3.917| 30.322|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.128525| 1.085066| 1.11245| 1.078814| 1.078469| 1.216383|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733535 92.6    2637877 140.9  2637877 140.9
Vcells 1723968 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733529 92.6    2637877 140.9  2637877 140.9
Vcells 1729051 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.032971| 0.0333115| 0.0335074| 0.0335045| 0.0336240| 0.035498|
|2  |colVars(X,rows,cols)  | 0.036566| 0.0369500| 0.0374484| 0.0371260| 0.0373265| 0.063682|
|3  |colVars(X[rows,cols]) | 0.050080| 0.0506295| 0.0508926| 0.0508080| 0.0510170| 0.053794|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.109035| 1.109226| 1.117617| 1.108090| 1.110115| 1.793960|
|3  |colVars(X[rows,cols]) | 1.518911| 1.519880| 1.518849| 1.516453| 1.517279| 1.515409|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.030386| 0.031172| 0.0320320| 0.0316280| 0.0319115| 0.047479|
|2  |rowVars(X,cols,rows)  | 0.033766| 0.034879| 0.0351822| 0.0350350| 0.0352090| 0.052573|
|3  |rowVars(X[cols,rows]) | 0.046843| 0.047745| 0.0484779| 0.0480395| 0.0482360| 0.077372|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.111235| 1.118921| 1.098343| 1.107721| 1.103333| 1.107290|
|3  |rowVars(X[cols,rows]) | 1.541598| 1.531663| 1.513422| 1.518892| 1.511555| 1.629605|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x100,benchmark.png)
![](figures/rowVars_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 30.386| 31.1720| 32.03201| 31.6280| 31.9115| 47.479|
|1  |colVars_X_S | 32.971| 33.3115| 33.50737| 33.5045| 33.6240| 35.498|


|   |expr        |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colVars_X_S | 1.085072| 1.068635| 1.046059| 1.05933| 1.053664| 0.7476569|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733569 92.6    2637877 140.9  2637877 140.9
Vcells 1724730 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733563 92.6    2637877 140.9  2637877 140.9
Vcells 1729813 13.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.032615| 0.0329750| 0.0332160| 0.0331590| 0.0333165| 0.036016|
|2  |colVars(X,rows,cols)  | 0.037422| 0.0376955| 0.0380383| 0.0378475| 0.0380425| 0.052546|
|3  |colVars(X[rows,cols]) | 0.054597| 0.0551275| 0.0560249| 0.0553025| 0.0555525| 0.082478|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.147386| 1.143154| 1.145181| 1.141395| 1.141852| 1.458963|
|3  |colVars(X[rows,cols]) | 1.673984| 1.671797| 1.686688| 1.667798| 1.667417| 2.290038|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.029945| 0.0304385| 0.0309158| 0.0306265| 0.0308135| 0.051632|
|2  |rowVars(X,cols,rows)  | 0.034103| 0.0346655| 0.0350266| 0.0348410| 0.0350115| 0.044376|
|3  |rowVars(X[cols,rows]) | 0.045724| 0.0461560| 0.0467312| 0.0463795| 0.0465845| 0.060113|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.138855| 1.138870| 1.132967| 1.137610| 1.136239| 0.859467|
|3  |rowVars(X[cols,rows]) | 1.526933| 1.516369| 1.511561| 1.514358| 1.511821| 1.164259|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x10,benchmark.png)
![](figures/rowVars_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 29.945| 30.4385| 30.91585| 30.6265| 30.8135| 51.632|
|1  |colVars_X_S | 32.615| 32.9750| 33.21595| 33.1590| 33.3165| 36.016|


|   |expr        |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colVars_X_S | 1.089163| 1.083332| 1.074399| 1.08269| 1.081231| 0.6975519|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733604 92.6    2637877 140.9  2637877 140.9
Vcells 1725411 13.2    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733598 92.6    2637877 140.9  2637877 140.9
Vcells 1730494 13.3    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.033431| 0.0340510| 0.0357828| 0.0343025| 0.0370900| 0.053361|
|2  |colVars(X,rows,cols)  | 0.034913| 0.0354475| 0.0368786| 0.0356445| 0.0384700| 0.054775|
|3  |colVars(X[rows,cols]) | 0.049477| 0.0497160| 0.0520878| 0.0500385| 0.0540025| 0.076825|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.044330| 1.041012| 1.030624| 1.039122| 1.037207| 1.026499|
|3  |colVars(X[rows,cols]) | 1.479974| 1.460045| 1.455666| 1.458742| 1.455985| 1.439722|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.033687| 0.034037| 0.0342719| 0.0341745| 0.0343325| 0.038384|
|2  |rowVars(X,cols,rows)  | 0.035047| 0.035337| 0.0355439| 0.0354790| 0.0356275| 0.038408|
|3  |rowVars(X[cols,rows]) | 0.053477| 0.054112| 0.0548100| 0.0543695| 0.0546035| 0.079650|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.040372| 1.038194| 1.037116| 1.038172| 1.037719| 1.000625|
|3  |rowVars(X[cols,rows]) | 1.587467| 1.589799| 1.599270| 1.590938| 1.590432| 2.075083|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x1000,benchmark.png)
![](figures/rowVars_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 33.687| 34.037| 34.27189| 34.1745| 34.3325| 38.384|
|1  |colVars_X_S | 33.431| 34.051| 35.78283| 34.3025| 37.0900| 53.361|


|   |expr        |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9924006| 1.000411| 1.044087| 1.003745| 1.080318| 1.390189|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733641 92.6    2637877 140.9  2637877 140.9
Vcells 1747956 13.4    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733635 92.6    2637877 140.9  2637877 140.9
Vcells 1798039 13.8    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.272740| 0.2800405| 0.2826040| 0.2804065| 0.2814890| 0.370298|
|2  |colVars(X,rows,cols)  | 0.301787| 0.3104625| 0.3135333| 0.3107485| 0.3113910| 0.384751|
|3  |colVars(X[rows,cols]) | 0.441894| 0.4540155| 0.4765462| 0.4549740| 0.4565565| 2.335648|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.106501| 1.108634| 1.109444| 1.108207| 1.106228| 1.039031|
|3  |colVars(X[rows,cols]) | 1.620202| 1.621249| 1.686268| 1.622551| 1.621934| 6.307482|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.272577| 0.2735970| 0.2753565| 0.2742460| 0.2748600| 0.329898|
|2  |rowVars(X,cols,rows)  | 0.298240| 0.3099255| 0.3108518| 0.3102370| 0.3106905| 0.332424|
|3  |rowVars(X[cols,rows]) | 0.426846| 0.4341665| 0.4557227| 0.4348765| 0.4383760| 2.281942|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.094150| 1.132781| 1.128907| 1.131236| 1.130359| 1.007657|
|3  |rowVars(X[cols,rows]) | 1.565965| 1.586883| 1.655028| 1.585717| 1.594907| 6.917114|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x1000,benchmark.png)
![](figures/rowVars_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowVars_X_S | 272.577| 273.5970| 275.3565| 274.2460| 274.860| 329.898|
|1  |colVars_X_S | 272.740| 280.0405| 282.6040| 280.4065| 281.489| 370.298|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.000598| 1.023551| 1.02632| 1.022463| 1.024118| 1.122462|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733676 92.6    2637877 140.9  2637877 140.9
Vcells 1748599 13.4    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733670 92.6    2637877 140.9  2637877 140.9
Vcells 1798682 13.8    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.265079| 0.2658680| 0.2685817| 0.2661275| 0.2665070| 0.315107|
|2  |colVars(X,rows,cols)  | 0.295058| 0.2956940| 0.3000132| 0.2959600| 0.2968590| 0.387453|
|3  |colVars(X[rows,cols]) | 0.421656| 0.4228635| 0.4434304| 0.4233505| 0.4239845| 2.250601|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.113095| 1.112183| 1.117028| 1.112099| 1.113888| 1.229592|
|3  |colVars(X[rows,cols]) | 1.590680| 1.590502| 1.651008| 1.590781| 1.590894| 7.142339|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.279997| 0.2817865| 0.2831784| 0.2823275| 0.2827900| 0.322934|
|2  |rowVars(X,cols,rows)  | 0.304364| 0.3053835| 0.3073816| 0.3058205| 0.3063445| 0.375144|
|3  |rowVars(X[cols,rows]) | 0.450604| 0.4520100| 0.4731302| 0.4530245| 0.4542395| 2.295467|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.087026| 1.083741| 1.085470| 1.083212| 1.083293| 1.161674|
|3  |rowVars(X[cols,rows]) | 1.609317| 1.604087| 1.670785| 1.604606| 1.606278| 7.108161|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x100,benchmark.png)
![](figures/rowVars_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars_X_S | 265.079| 265.8680| 268.5817| 266.1275| 266.507| 315.107|
|2  |rowVars_X_S | 279.997| 281.7865| 283.1784| 282.3275| 282.790| 322.934|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.056278| 1.059874| 1.054347| 1.060873| 1.061098| 1.024839|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733726 92.6    2637877 140.9  2637877 140.9
Vcells 1839575 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733711 92.6    2637877 140.9  2637877 140.9
Vcells 1839743 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.003066| 0.0032850| 0.0036914| 0.0034755| 0.0036260| 0.024709|
|2  |colVars(X,rows,cols)  | 0.003463| 0.0037180| 0.0038996| 0.0038645| 0.0040175| 0.005039|
|3  |colVars(X[rows,cols]) | 0.004669| 0.0049015| 0.0050834| 0.0050425| 0.0051860| 0.008521|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X,rows,cols)  | 1.129485| 1.131811| 1.056409| 1.111926| 1.107970| 0.2039338|
|3  |colVars(X[rows,cols]) | 1.522831| 1.492085| 1.377096| 1.450870| 1.430226| 0.3448541|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowVars_X_S           | 0.003073| 0.0033230| 0.0036529| 0.0034315| 0.003550| 0.024283|
|2  |rowVars(X,cols,rows)  | 0.003474| 0.0037630| 0.0039005| 0.0038890| 0.003997| 0.005551|
|3  |rowVars(X[cols,rows]) | 0.004514| 0.0048485| 0.0050169| 0.0049765| 0.005075| 0.008913|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.130491| 1.132410| 1.067779| 1.133324| 1.125916| 0.2285961|
|3  |rowVars(X[cols,rows]) | 1.468923| 1.459073| 1.373401| 1.450240| 1.429577| 0.3670469|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x10,benchmark.png)
![](figures/rowVars_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowVars_X_S | 3.073| 3.323| 3.65291| 3.4315| 3.550| 24.283|
|1  |colVars_X_S | 3.066| 3.285| 3.69142| 3.4755| 3.626| 24.709|


|   |expr        |       min|        lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9977221| 0.9885646| 1.010542| 1.012822| 1.021408| 1.017543|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733751 92.6    2637877 140.9  2637877 140.9
Vcells 1845390 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733745 92.6    2637877 140.9  2637877 140.9
Vcells 1855473 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S           | 0.027333| 0.0276450| 0.0278311| 0.027818| 0.0280015| 0.029407|
|2  |colVars(X,rows,cols)  | 0.029352| 0.0296785| 0.0302106| 0.029874| 0.0301235| 0.059931|
|3  |colVars(X[rows,cols]) | 0.043719| 0.0441585| 0.0444634| 0.044342| 0.0445680| 0.048020|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.073867| 1.073558| 1.085497| 1.073909| 1.075782| 2.037984|
|3  |colVars(X[rows,cols]) | 1.599495| 1.597341| 1.597616| 1.594004| 1.591629| 1.632945|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.027981| 0.0283970| 0.0286404| 0.0285500| 0.0286800| 0.035324|
|2  |rowVars(X,cols,rows)  | 0.030076| 0.0304405| 0.0306560| 0.0306235| 0.0308090| 0.033308|
|3  |rowVars(X[cols,rows]) | 0.044865| 0.0453015| 0.0459910| 0.0455085| 0.0458725| 0.077301|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.074872| 1.071962| 1.070376| 1.072627| 1.074233| 0.9429283|
|3  |rowVars(X[cols,rows]) | 1.603409| 1.595292| 1.605809| 1.593993| 1.599460| 2.1883422|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x100,benchmark.png)
![](figures/rowVars_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean| median|      uq|    max|
|:--|:-----------|------:|------:|--------:|------:|-------:|------:|
|1  |colVars_X_S | 27.333| 27.645| 27.83112| 27.818| 28.0015| 29.407|
|2  |rowVars_X_S | 27.981| 28.397| 28.64041| 28.550| 28.6800| 35.324|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.023708| 1.027202| 1.029079| 1.026314| 1.024231| 1.201211|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733785 92.6    2637877 140.9  2637877 140.9
Vcells 1846668 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733779 92.6    2637877 140.9  2637877 140.9
Vcells 1856751 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.027338| 0.0276625| 0.0279162| 0.0278580| 0.0280305| 0.030736|
|2  |colVars(X,rows,cols)  | 0.030273| 0.0305450| 0.0309020| 0.0307365| 0.0309095| 0.041826|
|3  |colVars(X[rows,cols]) | 0.048968| 0.0494725| 0.0503375| 0.0497180| 0.0499725| 0.080556|


|   |expr                  |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.107360| 1.104202| 1.106954| 1.103328| 1.10271| 1.360815|
|3  |colVars(X[rows,cols]) | 1.791206| 1.788432| 1.803162| 1.784694| 1.78279| 2.620901|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.027371| 0.0276915| 0.0283833| 0.0278230| 0.0279685| 0.050533|
|2  |rowVars(X,cols,rows)  | 0.030223| 0.0305495| 0.0311430| 0.0306740| 0.0309025| 0.049231|
|3  |rowVars(X[cols,rows]) | 0.045233| 0.0461020| 0.0465763| 0.0464915| 0.0469155| 0.054728|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.104198| 1.103209| 1.097230| 1.102469| 1.104904| 0.9742347|
|3  |rowVars(X[cols,rows]) | 1.652589| 1.664843| 1.640977| 1.670974| 1.677441| 1.0830151|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x10,benchmark.png)
![](figures/rowVars_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowVars_X_S | 27.371| 27.6915| 28.38327| 27.823| 27.9685| 50.533|
|1  |colVars_X_S | 27.338| 27.6625| 27.91625| 27.858| 28.0305| 30.736|


|   |expr        |       min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowVars_X_S | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars_X_S | 0.9987943| 0.9989527| 0.9835459| 1.001258| 1.002217| 0.6082362|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733820 92.6    2637877 140.9  2637877 140.9
Vcells 1846691 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733814 92.6    2637877 140.9  2637877 140.9
Vcells 1856774 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.027871| 0.028261| 0.0289321| 0.0284635| 0.0290170| 0.037363|
|2  |colVars(X,rows,cols)  | 0.030710| 0.031135| 0.0318084| 0.0313310| 0.0317325| 0.042316|
|3  |colVars(X[rows,cols]) | 0.045549| 0.046695| 0.0482659| 0.0471735| 0.0479700| 0.081342|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.101862| 1.101695| 1.099416| 1.100743| 1.093583| 1.132564|
|3  |colVars(X[rows,cols]) | 1.634279| 1.652277| 1.668248| 1.657333| 1.653169| 2.177074|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.027982| 0.0282060| 0.0284780| 0.0283810| 0.0285625| 0.034368|
|2  |rowVars(X,cols,rows)  | 0.030472| 0.0307590| 0.0311704| 0.0309530| 0.0311415| 0.037325|
|3  |rowVars(X[cols,rows]) | 0.049481| 0.0498855| 0.0504963| 0.0500745| 0.0503015| 0.080979|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.088986| 1.090513| 1.094545| 1.090624| 1.090293| 1.086039|
|3  |rowVars(X[cols,rows]) | 1.768315| 1.768613| 1.773172| 1.764367| 1.761103| 2.356232|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x1000,benchmark.png)
![](figures/rowVars_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 27.982| 28.206| 28.47795| 28.3810| 28.5625| 34.368|
|1  |colVars_X_S | 27.871| 28.261| 28.93208| 28.4635| 29.0170| 37.363|


|   |expr        |       min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9960332| 1.00195| 1.015947| 1.002907| 1.015912| 1.087145|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733848 92.6    2637877 140.9  2637877 140.9
Vcells 1891990 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733851 92.6    2637877 140.9  2637877 140.9
Vcells 1992088 15.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.240545| 0.2414715| 0.2422626| 0.2418440| 0.2421840| 0.262759|
|2  |colVars(X,rows,cols)  | 0.256472| 0.2577240| 0.2601803| 0.2580305| 0.2583725| 0.396011|
|3  |colVars(X[rows,cols]) | 0.423910| 0.4260350| 0.4830036| 0.4270005| 0.4283565| 2.257506|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.066212| 1.067306| 1.073960| 1.066930| 1.066844| 1.507126|
|3  |colVars(X[rows,cols]) | 1.762290| 1.764328| 1.993719| 1.765603| 1.768723| 8.591546|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.240620| 0.2420075| 0.2521787| 0.2425105| 0.2472955| 0.352306|
|2  |rowVars(X,cols,rows)  | 0.259179| 0.2602220| 0.2642154| 0.2604815| 0.2610445| 0.322864|
|3  |rowVars(X[cols,rows]) | 0.427862| 0.4309300| 0.4979403| 0.4355800| 0.4409510| 2.279176|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.077130| 1.075264| 1.047731| 1.074104| 1.055597| 0.9164306|
|3  |rowVars(X[cols,rows]) | 1.778165| 1.780647| 1.974553| 1.796128| 1.783094| 6.4693079|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x1000,benchmark.png)
![](figures/rowVars_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 240.545| 241.4715| 242.2626| 241.8440| 242.1840| 262.759|
|2  |rowVars_X_S | 240.620| 242.0075| 252.1787| 242.5105| 247.2955| 352.306|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.000312| 1.00222| 1.040931| 1.002756| 1.021106| 1.340795|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733892 92.6    2637877 140.9  2637877 140.9
Vcells 1892028 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733886 92.6    2637877 140.9  2637877 140.9
Vcells 1992111 15.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|     max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|-------:|
|1  |colVars_X_S           | 0.237666| 0.2382590| 0.2394718| 0.2384805| 0.2387980| 0.26927|
|2  |colVars(X,rows,cols)  | 0.253022| 0.2537945| 0.2738055| 0.2540055| 0.2544755| 2.02919|
|3  |colVars(X[rows,cols]) | 0.423522| 0.4250745| 0.4629767| 0.4256975| 0.4265935| 2.26052|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.064612| 1.065204| 1.143372| 1.065100| 1.065652| 7.535893|
|3  |colVars(X[rows,cols]) | 1.782005| 1.784086| 1.933324| 1.785041| 1.786420| 8.394994|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.238030| 0.238828| 0.2439041| 0.2394750| 0.2411275| 0.322417|
|2  |rowVars(X,cols,rows)  | 0.255497| 0.256116| 0.2607220| 0.2565545| 0.2573810| 0.408736|
|3  |rowVars(X[cols,rows]) | 0.424007| 0.425490| 0.4849918| 0.4264595| 0.4297600| 2.247145|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.073381| 1.072387| 1.068953| 1.071321| 1.067406| 1.267725|
|3  |rowVars(X[cols,rows]) | 1.781318| 1.781575| 1.988452| 1.780810| 1.782294| 6.969685|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x100,benchmark.png)
![](figures/rowVars_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 237.666| 238.259| 239.4718| 238.4805| 238.7980| 269.270|
|2  |rowVars_X_S | 238.030| 238.828| 243.9041| 239.4750| 241.1275| 322.417|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.001532| 1.002388| 1.018509| 1.00417| 1.009755| 1.197374|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 12.73 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowVars_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:54:42 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



