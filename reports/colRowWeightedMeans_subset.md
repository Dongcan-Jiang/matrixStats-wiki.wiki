





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMeans() and rowWeightedMeans() benchmarks on subsetted computation

This report benchmark the performance of colWeightedMeans() and rowWeightedMeans() on subsetted computation.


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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1737324 92.8    2637877 140.9  2637877 140.9
Vcells 1843983 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735545 92.7    2637877 140.9  2637877 140.9
Vcells 1838823 14.1    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.012474| 0.0130380| 0.0133029| 0.0132245| 0.0134680| 0.015679|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.014598| 0.0151285| 0.0154970| 0.0153800| 0.0156435| 0.024349|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.015953| 0.0165005| 0.0173150| 0.0167795| 0.0171000| 0.051051|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.170274| 1.160339| 1.164936| 1.162993| 1.161531| 1.552969|
|2  |colWeightedMeans(X,w,rows,cols)        | 1.278900| 1.265570| 1.301595| 1.268819| 1.269676| 3.256011|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.029792| 0.0307170| 0.0312504| 0.0309840| 0.0314545| 0.039648|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.032251| 0.0330360| 0.0334783| 0.0333515| 0.0337520| 0.039921|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.033380| 0.0345285| 0.0355835| 0.0348385| 0.0352495| 0.105607|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.082539| 1.075496| 1.071292| 1.076410| 1.073042| 1.006886|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.120435| 1.124084| 1.138658| 1.124403| 1.120650| 2.663615|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x10 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,10x10,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colWeightedMeans_X_w_S | 12.474| 13.038| 13.30288| 13.2245| 13.4680| 15.679|
|2  |rowWeightedMeans_X_w_S | 29.792| 30.717| 31.25037| 30.9840| 31.4545| 39.648|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 2.388328| 2.355959| 2.349143| 2.342924| 2.335499| 2.528733|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735611 92.7    2637877 140.9  2637877 140.9
Vcells 1844978 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735605 92.7    2637877 140.9  2637877 140.9
Vcells 1855061 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.028633| 0.0292755| 0.0304243| 0.0296555| 0.0301930| 0.063136|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.046812| 0.0475350| 0.0494615| 0.0479290| 0.0487265| 0.062601|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.064110| 0.0648635| 0.0883614| 0.0651970| 0.0683100| 2.069283|


|   |expr                                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.634897| 1.623713| 1.625725| 1.616193| 1.613834|  0.9915262|
|2  |colWeightedMeans(X,w,rows,cols)        | 2.239025| 2.215624| 2.904305| 2.198479| 2.262445| 32.7750095|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.091418| 0.0929555| 0.1138387| 0.0934085| 0.0940875| 2.105766|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.110524| 0.1113150| 0.1134140| 0.1117905| 0.1125485| 0.186451|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.128328| 0.1290355| 0.1301646| 0.1294370| 0.1300585| 0.144604|


|   |expr                                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.208996| 1.197509| 0.9962693| 1.196792| 1.196211| 0.0885431|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.403750| 1.388143| 1.1434125| 1.385709| 1.382314| 0.0686705|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x100 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,100x100,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|      mean|  median|      uq|      max|
|:--|:----------------------|------:|-------:|---------:|-------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S | 28.633| 29.2755|  30.42428| 29.6555| 30.1930|   63.136|
|2  |rowWeightedMeans_X_w_S | 91.418| 92.9555| 113.83866| 93.4085| 94.0875| 2105.766|


|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowWeightedMeans_X_w_S | 3.19275| 3.175198| 3.741704| 3.149787| 3.116202| 33.35286|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735643 92.7    2637877 140.9  2637877 140.9
Vcells 1847584 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735637 92.7    2637877 140.9  2637877 140.9
Vcells 1857667 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.067566| 0.0682225| 0.0893782| 0.0690945| 0.0702990| 2.035443|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.093106| 0.0938445| 0.1146284| 0.0945355| 0.0967315| 2.022442|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.125539| 0.1267260| 0.1306098| 0.1291280| 0.1316090| 0.174148|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.378001| 1.375565| 1.282510| 1.368206| 1.376001| 0.9936127|
|2  |colWeightedMeans(X,w,rows,cols)        | 1.858020| 1.857540| 1.461317| 1.868861| 1.872132| 0.0855578|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.129026| 0.1318980| 0.1330770| 0.1325260| 0.133352| 0.159360|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.154194| 0.1555130| 0.1774023| 0.1559685| 0.156601| 2.084809|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.183568| 0.1850405| 0.2054536| 0.1854965| 0.186552| 2.096704|


|   |expr                                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.195061| 1.179040| 1.33308| 1.176890| 1.174343| 13.08239|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.422721| 1.402906| 1.54387| 1.399699| 1.398944| 13.15703|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x10 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,1000x10,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|      mean|   median|      uq|      max|
|:--|:----------------------|-------:|--------:|---------:|--------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S |  67.566|  68.2225|  89.37819|  69.0945|  70.299| 2035.443|
|2  |rowWeightedMeans_X_w_S | 129.026| 131.8980| 133.07700| 132.5260| 133.352|  159.360|


|   |expr                   |      min|      lq|    mean|  median|       uq|       max|
|:--|:----------------------|--------:|-------:|-------:|-------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.00000| 1.00000| 1.00000| 1.000000| 1.0000000|
|2  |rowWeightedMeans_X_w_S | 1.909629| 1.93335| 1.48892| 1.91804| 1.896926| 0.0782925|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735683 92.7    2637877 140.9  2637877 140.9
Vcells 1846746 14.1    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735677 92.7    2637877 140.9  2637877 140.9
Vcells 1856829 14.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.025197| 0.0257950| 0.0262196| 0.0260685| 0.0264035| 0.032078|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.045427| 0.0459470| 0.0469767| 0.0462605| 0.0466495| 0.089404|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.061973| 0.0627845| 0.0814800| 0.0630710| 0.0633525| 1.883679|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 1.802873| 1.781237| 1.791661| 1.774575| 1.766792|  2.787082|
|2  |colWeightedMeans(X,w,rows,cols)        | 2.459539| 2.433979| 3.107597| 2.419433| 2.399398| 58.721834|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.087477| 0.0905975| 0.0914063| 0.0911865| 0.0918815| 0.113458|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.110761| 0.1139670| 0.1147837| 0.1147720| 0.1153520| 0.126861|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.131726| 0.1355955| 0.1555413| 0.1364585| 0.1371320| 1.967254|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.266173| 1.257949| 1.255753| 1.258651| 1.255443|  1.118132|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.505836| 1.496680| 1.701648| 1.496477| 1.492488| 17.339051|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 10x1000 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,10x1000,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean|  median|      uq|     max|
|:--|:----------------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colWeightedMeans_X_w_S | 25.197| 25.7950| 26.21962| 26.0685| 26.4035|  32.078|
|2  |rowWeightedMeans_X_w_S | 87.477| 90.5975| 91.40627| 91.1865| 91.8815| 113.458|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 3.471723| 3.512212| 3.486178| 3.497957| 3.479899| 3.536941|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735719 92.7    2637877 140.9  2637877 140.9
Vcells 1891575 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735713 92.7    2637877 140.9  2637877 140.9
Vcells 1991658 15.2    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|        max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colWeightedMeans_X_w_S                 | 0.120899| 0.1231290| 0.2145937| 0.1249705| 0.1276675|   1.919891|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.306975| 0.3102310| 1.6281544| 0.3122935| 0.3210925| 120.054548|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.466696| 0.4714465| 0.7035730| 0.4768535| 0.4921330|   2.359540|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 2.539103| 2.519561| 7.587150| 2.498938| 2.515068| 62.531960|
|2  |colWeightedMeans(X,w,rows,cols)        | 3.860214| 3.828883| 3.278629| 3.815729| 3.854802|  1.228997|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 0.589273| 0.5911105| 0.7153989| 0.606682| 0.6089045| 2.410084|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.778384| 0.7851920| 1.0132382| 0.804613| 0.8624720| 2.754168|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.955571| 0.9674325| 1.1394636| 0.989344| 1.0263440| 2.908522|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.320923| 1.328334| 1.416326| 1.326252| 1.416432| 1.142769|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.621610| 1.636636| 1.592767| 1.630746| 1.685558| 1.206813|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 100x1000 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,100x1000,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 120.899| 123.1290| 214.5937| 124.9705| 127.6675| 1919.891|
|2  |rowWeightedMeans_X_w_S | 589.273| 591.1105| 715.3989| 606.6820| 608.9045| 2410.084|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 4.874093| 4.800741| 3.333737| 4.854602| 4.769456| 1.255323|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> w <- runif(nrow(X))
> w_S <- w[rows]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735756 92.7    2637877 140.9  2637877 140.9
Vcells 1893768 14.5    3488214  26.7 46931553 358.1
> colStats <- microbenchmark(colWeightedMeans_X_w_S = colWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `colWeightedMeans(X,w,rows,cols)` = colWeightedMeans(X, w = w, rows = rows, cols = cols, na.rm = FALSE), 
+     `colWeightedMeans(X[rows,cols],w[rows])` = colWeightedMeans(X[rows, cols], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1735750 92.7    2637877 140.9  2637877 140.9
Vcells 1993851 15.3    3488214  26.7 46931553 358.1
> rowStats <- microbenchmark(rowWeightedMeans_X_w_S = rowWeightedMeans(X_S, w = w_S, na.rm = FALSE), 
+     `rowWeightedMeans(X,w,cols,rows)` = rowWeightedMeans(X, w = w, rows = cols, cols = rows, na.rm = FALSE), 
+     `rowWeightedMeans(X[cols,rows],w[rows])` = rowWeightedMeans(X[cols, rows], w = w[rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 0.166256| 0.1684925| 0.2285108| 0.1735380| 0.1811150| 1.959855|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 0.355846| 0.3604490| 0.5428774| 0.3715240| 0.3986665| 2.229052|
|2  |colWeightedMeans(X,w,rows,cols)        | 0.540682| 0.5544410| 0.8209558| 0.5742085| 0.6146105| 2.541683|


|   |expr                                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colWeightedMeans(X[rows,cols],w[rows]) | 2.140350| 2.139258| 2.375719| 2.140880| 2.201179| 1.137356|
|2  |colWeightedMeans(X,w,rows,cols)        | 3.252105| 3.290598| 3.592635| 3.308834| 3.393482| 1.296873|
_Table: Benchmarking of rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                   |      min|        lq|      mean|    median|       uq|        max|
|:--|:--------------------------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |rowWeightedMeans_X_w_S                 | 0.630871| 0.6350590| 0.6974027| 0.6361915| 0.643407|   2.418582|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 0.822608| 0.8274265| 1.0238309| 0.8326440| 0.852138|   2.722358|
|2  |rowWeightedMeans(X,w,cols,rows)        | 0.995609| 1.0005595| 2.4427883| 1.0072120| 1.060388| 121.003206|


|   |expr                                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowWeightedMeans_X_w_S                 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowWeightedMeans(X[cols,rows],w[rows]) | 1.303924| 1.302913| 1.468063| 1.308795| 1.324415|  1.125601|
|2  |rowWeightedMeans(X,w,cols,rows)        | 1.578150| 1.575538| 3.502694| 1.583190| 1.648082| 50.030640|
_Figure: Benchmarking of colWeightedMeans_X_w_S(), colWeightedMeans(X,w,rows,cols)() and colWeightedMeans(X[rows,cols],w[rows])() on 1000x100 data  as well as rowWeightedMeans_X_w_S(), rowWeightedMeans(X,w,cols,rows)() and rowWeightedMeans(X[cols,rows],w[rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S,1000x100,benchmark.png)
![](figures/rowWeightedMeans_X_w_S,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colWeightedMeans_X_w_S | 166.256| 168.4925| 228.5108| 173.5380| 181.115| 1959.855|
|2  |rowWeightedMeans_X_w_S | 630.871| 635.0590| 697.4027| 636.1915| 643.407| 2418.582|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMeans_X_w_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMeans_X_w_S | 3.794576| 3.769064| 3.051947| 3.666007| 3.552478| 1.234062|
_Figure: Benchmarking of colWeightedMeans_X_w_S() and rowWeightedMeans_X_w_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMeans_X_w_S_vs_rowWeightedMeans_X_w_S,1000x100,benchmark.png)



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
Total processing time was 7.17 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowWeightedMeans_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:55:04 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



