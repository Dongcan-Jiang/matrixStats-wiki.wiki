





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
Ncells 1734578 92.7    2637877 140.9  2637877 140.9
Vcells 1723442 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733432 92.6    2637877 140.9  2637877 140.9
Vcells 1720346 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.003481| 0.0037985| 0.0042261| 0.0039280| 0.0041060| 0.029499|
|2  |colVars(X,rows,cols)  | 0.003898| 0.0041470| 0.0043247| 0.0043075| 0.0044665| 0.005740|
|3  |colVars(X[rows,cols]) | 0.004937| 0.0051760| 0.0053736| 0.0053330| 0.0054990| 0.008426|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X,rows,cols)  | 1.119793| 1.091747| 1.023331| 1.096614| 1.087798| 0.1945829|
|3  |colVars(X[rows,cols]) | 1.418271| 1.362643| 1.271517| 1.357688| 1.339260| 0.2856368|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.003422| 0.0037465| 0.0041463| 0.0038770| 0.0040105| 0.025544|
|2  |rowVars(X,cols,rows)  | 0.003799| 0.0040920| 0.0042619| 0.0042130| 0.0043500| 0.006651|
|3  |rowVars(X[cols,rows]) | 0.004749| 0.0050530| 0.0052557| 0.0051855| 0.0053675| 0.009712|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.110170| 1.092219| 1.027875| 1.086665| 1.084653| 0.2603743|
|3  |rowVars(X[cols,rows]) | 1.387785| 1.348726| 1.267545| 1.337503| 1.338362| 0.3802067|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x10,benchmark.png)
![](figures/rowVars_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|2  |rowVars_X_S | 3.422| 3.7465| 4.14633|  3.877| 4.0105| 25.544|
|1  |colVars_X_S | 3.481| 3.7985| 4.22614|  3.928| 4.1060| 29.499|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.017241| 1.01388| 1.019248| 1.013154| 1.023813| 1.154831|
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
Ncells 1733499 92.6    2637877 140.9  2637877 140.9
Vcells 1723980 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733493 92.6    2637877 140.9  2637877 140.9
Vcells 1729063 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S           | 0.031302| 0.033299| 0.0339034| 0.034287| 0.0344770| 0.041769|
|2  |colVars(X,rows,cols)  | 0.034803| 0.036248| 0.0378954| 0.038231| 0.0385000| 0.065294|
|3  |colVars(X[rows,cols]) | 0.047665| 0.049651| 0.0516790| 0.052281| 0.0526505| 0.062346|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.111846| 1.088561| 1.117747| 1.115029| 1.116686| 1.563217|
|3  |colVars(X[rows,cols]) | 1.522746| 1.491066| 1.524300| 1.524805| 1.527119| 1.492638|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowVars_X_S           | 0.030106| 0.0304390| 0.0311056| 0.0306500| 0.031179| 0.046068|
|2  |rowVars(X,cols,rows)  | 0.033630| 0.0340935| 0.0345996| 0.0342735| 0.035030| 0.043412|
|3  |rowVars(X[cols,rows]) | 0.046199| 0.0465495| 0.0478496| 0.0468715| 0.048002| 0.084196|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.117053| 1.120060| 1.112327| 1.118222| 1.123513| 0.9423461|
|3  |rowVars(X[cols,rows]) | 1.534545| 1.529272| 1.538293| 1.529250| 1.539562| 1.8276461|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x100,benchmark.png)
![](figures/rowVars_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean| median|     uq|    max|
|:--|:-----------|------:|------:|--------:|------:|------:|------:|
|2  |rowVars_X_S | 30.106| 30.439| 31.10561| 30.650| 31.179| 46.068|
|1  |colVars_X_S | 31.302| 33.299| 33.90341| 34.287| 34.477| 41.769|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars_X_S | 1.039726| 1.093958| 1.089945| 1.118662| 1.105776| 0.9066814|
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
Ncells 1733533 92.6    2637877 140.9  2637877 140.9
Vcells 1724737 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733527 92.6    2637877 140.9  2637877 140.9
Vcells 1729820 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.029890| 0.0302775| 0.0304960| 0.0304295| 0.0306110| 0.033549|
|2  |colVars(X,rows,cols)  | 0.034339| 0.0346745| 0.0353090| 0.0348605| 0.0351040| 0.072357|
|3  |colVars(X[rows,cols]) | 0.050431| 0.0508065| 0.0519722| 0.0510760| 0.0515635| 0.079456|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.148846| 1.145223| 1.157823| 1.145615| 1.146777| 2.156756|
|3  |colVars(X[rows,cols]) | 1.687220| 1.678028| 1.704231| 1.678503| 1.684476| 2.368357|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.029997| 0.0303390| 0.0310140| 0.0304925| 0.0306605| 0.053443|
|2  |rowVars(X,cols,rows)  | 0.034471| 0.0348255| 0.0354235| 0.0349595| 0.0351415| 0.054278|
|3  |rowVars(X[cols,rows]) | 0.045838| 0.0462465| 0.0472082| 0.0464860| 0.0468270| 0.066399|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.149148| 1.147879| 1.142177| 1.146495| 1.146149| 1.015624|
|3  |rowVars(X[cols,rows]) | 1.528086| 1.524325| 1.522158| 1.524506| 1.527275| 1.242427|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x10,benchmark.png)
![](figures/rowVars_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars_X_S | 29.890| 30.2775| 30.49601| 30.4295| 30.6110| 33.549|
|2  |rowVars_X_S | 29.997| 30.3390| 31.01402| 30.4925| 30.6605| 53.443|


|   |expr        |     min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colVars_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.00358| 1.002031| 1.016986| 1.00207| 1.001617| 1.592983|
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
Ncells 1733568 92.6    2637877 140.9  2637877 140.9
Vcells 1725423 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733562 92.6    2637877 140.9  2637877 140.9
Vcells 1730506 13.3    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.034259| 0.034571| 0.0353953| 0.0347975| 0.0355330| 0.045982|
|2  |colVars(X,rows,cols)  | 0.035660| 0.036000| 0.0367114| 0.0362050| 0.0369965| 0.056848|
|3  |colVars(X[rows,cols]) | 0.050034| 0.050400| 0.0522416| 0.0507395| 0.0521345| 0.092775|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.040894| 1.041335| 1.037183| 1.040448| 1.041187| 1.236310|
|3  |colVars(X[rows,cols]) | 1.460463| 1.457869| 1.475950| 1.458136| 1.467214| 2.017637|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.034151| 0.0354135| 0.0356945| 0.0356060| 0.0357505| 0.043255|
|2  |rowVars(X,cols,rows)  | 0.035663| 0.0369300| 0.0375884| 0.0371250| 0.0372630| 0.055483|
|3  |rowVars(X[cols,rows]) | 0.054460| 0.0562095| 0.0570618| 0.0565895| 0.0569375| 0.085680|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.044274| 1.042823| 1.053058| 1.042661| 1.042307| 1.282696|
|3  |rowVars(X[cols,rows]) | 1.594682| 1.587234| 1.598617| 1.589325| 1.592635| 1.980811|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+10x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x1000,benchmark.png)
![](figures/rowVars_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars_X_S | 34.259| 34.5710| 35.39526| 34.7975| 35.5330| 45.982|
|2  |rowVars_X_S | 34.151| 35.4135| 35.69448| 35.6060| 35.7505| 43.255|


|   |expr        |       min|      lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|-------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars_X_S | 0.9968475| 1.02437| 1.008454| 1.023234| 1.006121| 0.9406942|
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
Ncells 1733605 92.6    2637877 140.9  2637877 140.9
Vcells 1747965 13.4    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733599 92.6    2637877 140.9  2637877 140.9
Vcells 1798048 13.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.269300| 0.2698960| 0.2738330| 0.2701315| 0.2748715| 0.339922|
|2  |colVars(X,rows,cols)  | 0.300879| 0.3014290| 0.3048188| 0.3016575| 0.3033840| 0.376865|
|3  |colVars(X[rows,cols]) | 0.439227| 0.4413875| 0.4652975| 0.4428995| 0.4543145| 2.099469|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.117263| 1.116834| 1.113156| 1.116706| 1.103730| 1.108681|
|3  |colVars(X[rows,cols]) | 1.630995| 1.635398| 1.699201| 1.639570| 1.652825| 6.176326|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.269762| 0.2707925| 0.2763706| 0.2711940| 0.2733235| 0.333449|
|2  |rowVars(X,cols,rows)  | 0.307171| 0.3085520| 0.3125133| 0.3088375| 0.3110010| 0.347188|
|3  |rowVars(X[cols,rows]) | 0.426600| 0.4284675| 0.4560324| 0.4329485| 0.4443040| 2.117895|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.138674| 1.139441| 1.130776| 1.138807| 1.137849| 1.041203|
|3  |rowVars(X[cols,rows]) | 1.581394| 1.582272| 1.650075| 1.596453| 1.625561| 6.351481|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+100x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x1000,benchmark.png)
![](figures/rowVars_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 269.300| 269.8960| 273.8330| 270.1315| 274.8715| 339.922|
|2  |rowVars_X_S | 269.762| 270.7925| 276.3707| 271.1940| 273.3235| 333.449|


|   |expr        |      min|       lq|     mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowVars_X_S | 1.001716| 1.003322| 1.009267| 1.003933| 0.9943683| 0.9809574|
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
Ncells 1733640 92.6    2637877 140.9  2637877 140.9
Vcells 1748610 13.4    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733634 92.6    2637877 140.9  2637877 140.9
Vcells 1798693 13.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.265513| 0.2663080| 0.2763737| 0.2736870| 0.2796060| 0.327015|
|2  |colVars(X,rows,cols)  | 0.295906| 0.2965175| 0.3084459| 0.3048500| 0.3073235| 0.413989|
|3  |colVars(X[rows,cols]) | 0.423679| 0.4257110| 0.4595855| 0.4366195| 0.4578530| 2.210067|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.114469| 1.113438| 1.116046| 1.113864| 1.099131| 1.265963|
|3  |colVars(X[rows,cols]) | 1.595700| 1.598566| 1.662913| 1.595324| 1.637493| 6.758305|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.279666| 0.2809375| 0.2835939| 0.2816215| 0.2845440| 0.302684|
|2  |rowVars(X,cols,rows)  | 0.304901| 0.3053625| 0.3118810| 0.3058625| 0.3141105| 0.432369|
|3  |rowVars(X[cols,rows]) | 0.450042| 0.4528460| 0.4755594| 0.4534720| 0.4651050| 2.224155|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.090233| 1.086941| 1.099745| 1.086076| 1.103908| 1.428450|
|3  |rowVars(X[cols,rows]) | 1.609212| 1.611910| 1.676902| 1.610218| 1.634563| 7.348109|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on integer+1000x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x100,benchmark.png)
![](figures/rowVars_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars_X_S | 265.513| 266.3080| 276.3737| 273.6870| 279.606| 327.015|
|2  |rowVars_X_S | 279.666| 280.9375| 283.5939| 281.6215| 284.544| 302.684|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars_X_S | 1.053304| 1.054935| 1.026125| 1.028991| 1.017661| 0.9255967|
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
Ncells 1733690 92.6    2637877 140.9  2637877 140.9
Vcells 1839588 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733675 92.6    2637877 140.9  2637877 140.9
Vcells 1839756 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.003468| 0.0037195| 0.0043240| 0.0039515| 0.0041460| 0.024558|
|2  |colVars(X,rows,cols)  | 0.003787| 0.0041595| 0.0044811| 0.0043905| 0.0045575| 0.013652|
|3  |colVars(X[rows,cols]) | 0.004927| 0.0052905| 0.0056947| 0.0054620| 0.0057140| 0.013940|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X,rows,cols)  | 1.091984| 1.118296| 1.036334| 1.111097| 1.099252| 0.5559085|
|3  |colVars(X[rows,cols]) | 1.420704| 1.422369| 1.316985| 1.382260| 1.378196| 0.5676358|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars_X_S           | 0.003363| 0.0036310| 0.0039815| 0.003758| 0.0039035| 0.024714|
|2  |rowVars(X,cols,rows)  | 0.003696| 0.0040240| 0.0042082| 0.004145| 0.0043635| 0.006774|
|3  |rowVars(X[cols,rows]) | 0.004859| 0.0051055| 0.0052990| 0.005268| 0.0053925| 0.009764|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.099019| 1.108235| 1.056944| 1.102980| 1.117843| 0.2740957|
|3  |rowVars(X[cols,rows]) | 1.444841| 1.406087| 1.330931| 1.401809| 1.381452| 0.3950797|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x10,benchmark.png)
![](figures/rowVars_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|2  |rowVars_X_S | 3.363| 3.6310| 3.98146| 3.7580| 3.9035| 24.714|
|1  |colVars_X_S | 3.468| 3.7195| 4.32402| 3.9515| 4.1460| 24.558|


|   |expr        |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colVars_X_S | 1.031222| 1.024374| 1.086039| 1.05149| 1.062124| 0.9936878|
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
Ncells 1733715 92.6    2637877 140.9  2637877 140.9
Vcells 1845404 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733709 92.6    2637877 140.9  2637877 140.9
Vcells 1855487 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.024664| 0.025094| 0.0260719| 0.0254285| 0.0258615| 0.053144|
|2  |colVars(X,rows,cols)  | 0.029338| 0.029704| 0.0304972| 0.0299210| 0.0305975| 0.059389|
|3  |colVars(X[rows,cols]) | 0.041301| 0.041776| 0.0430558| 0.0423685| 0.0430210| 0.061115|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.189507| 1.183709| 1.169734| 1.176672| 1.183129| 1.117511|
|3  |colVars(X[rows,cols]) | 1.674546| 1.664780| 1.651424| 1.666182| 1.663515| 1.149989|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.024675| 0.0249770| 0.0253246| 0.0251000| 0.0253695| 0.032783|
|2  |rowVars(X,cols,rows)  | 0.029253| 0.0295705| 0.0299328| 0.0297060| 0.0300965| 0.035566|
|3  |rowVars(X[cols,rows]) | 0.041161| 0.0415825| 0.0426441| 0.0419485| 0.0429895| 0.073909|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.185532| 1.183909| 1.181966| 1.183506| 1.186326| 1.084892|
|3  |rowVars(X[cols,rows]) | 1.668126| 1.664832| 1.683901| 1.671255| 1.694535| 2.254492|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x100,benchmark.png)
![](figures/rowVars_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 24.675| 24.977| 25.32462| 25.1000| 25.3695| 32.783|
|1  |colVars_X_S | 24.664| 25.094| 26.07190| 25.4285| 25.8615| 53.144|


|   |expr        |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9995542| 1.004684| 1.029508| 1.013088| 1.019393| 1.621084|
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
Ncells 1733749 92.6    2637877 140.9  2637877 140.9
Vcells 1846681 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733743 92.6    2637877 140.9  2637877 140.9
Vcells 1856764 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.026151| 0.0264885| 0.0268507| 0.0266675| 0.0267870| 0.036730|
|2  |colVars(X,rows,cols)  | 0.032291| 0.0325965| 0.0328919| 0.0327820| 0.0329715| 0.036664|
|3  |colVars(X[rows,cols]) | 0.049327| 0.0497225| 0.0506236| 0.0498930| 0.0502245| 0.080453|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X,rows,cols)  | 1.234790| 1.230591| 1.224991| 1.229287| 1.230877| 0.9982031|
|3  |colVars(X[rows,cols]) | 1.886238| 1.877135| 1.885372| 1.870929| 1.874958| 2.1903893|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.024808| 0.0250970| 0.0259693| 0.0254960| 0.0258515| 0.047749|
|2  |rowVars(X,cols,rows)  | 0.030560| 0.0308735| 0.0314308| 0.0311175| 0.0316780| 0.047870|
|3  |rowVars(X[cols,rows]) | 0.042639| 0.0437010| 0.0451006| 0.0441355| 0.0451095| 0.065937|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.231861| 1.230167| 1.210307| 1.220486| 1.225383| 1.002534|
|3  |rowVars(X[cols,rows]) | 1.718760| 1.741284| 1.736693| 1.731075| 1.744947| 1.380909|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x10 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x10,benchmark.png)
![](figures/rowVars_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 24.808| 25.0970| 25.96926| 25.4960| 25.8515| 47.749|
|1  |colVars_X_S | 26.151| 26.4885| 26.85070| 26.6675| 26.7870| 36.730|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars_X_S | 1.054136| 1.055445| 1.033942| 1.045948| 1.036188| 0.7692308|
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
Ncells 1733784 92.6    2637877 140.9  2637877 140.9
Vcells 1846704 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733778 92.6    2637877 140.9  2637877 140.9
Vcells 1856787 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S           | 0.027937| 0.028286| 0.0288055| 0.0284970| 0.0287100| 0.037139|
|2  |colVars(X,rows,cols)  | 0.033807| 0.034134| 0.0346127| 0.0343225| 0.0345655| 0.044799|
|3  |colVars(X[rows,cols]) | 0.045954| 0.046859| 0.0480653| 0.0473225| 0.0478285| 0.082525|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.210116| 1.206745| 1.201601| 1.204425| 1.203953| 1.206252|
|3  |colVars(X[rows,cols]) | 1.644915| 1.656615| 1.668613| 1.660613| 1.665918| 2.222058|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.027587| 0.0283145| 0.0292404| 0.0286140| 0.0290930| 0.057664|
|2  |rowVars(X,cols,rows)  | 0.030811| 0.0312705| 0.0319132| 0.0316135| 0.0321070| 0.044373|
|3  |rowVars(X[cols,rows]) | 0.049256| 0.0501345| 0.0517509| 0.0508810| 0.0515505| 0.103435|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X,cols,rows)  | 1.116867| 1.104399| 1.091408| 1.104826| 1.103599| 0.7695096|
|3  |rowVars(X[cols,rows]) | 1.785479| 1.770630| 1.769841| 1.778185| 1.771921| 1.7937535|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+10x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x1000,benchmark.png)
![](figures/rowVars_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|------:|------:|
|1  |colVars_X_S | 27.937| 28.2860| 28.80553| 28.497| 28.710| 37.139|
|2  |rowVars_X_S | 27.587| 28.3145| 29.24043| 28.614| 29.093| 57.664|


|   |expr        |       min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |colVars_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowVars_X_S | 0.9874718| 1.001008| 1.015098| 1.004106| 1.01334| 1.552653|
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
Ncells 1733812 92.6    2637877 140.9  2637877 140.9
Vcells 1892004 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733815 92.6    2637877 140.9  2637877 140.9
Vcells 1992102 15.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S           | 0.214383| 0.2150060| 0.2207057| 0.215356| 0.2216175| 0.323486|
|2  |colVars(X,rows,cols)  | 0.256937| 0.2576095| 0.2639400| 0.258010| 0.2650505| 0.402311|
|3  |colVars(X[rows,cols]) | 0.396690| 0.3990885| 0.4470530| 0.408929| 0.4126510| 2.186943|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.198495| 1.198150| 1.195891| 1.198063| 1.195982| 1.243674|
|3  |colVars(X[rows,cols]) | 1.850380| 1.856174| 2.025562| 1.898851| 1.861997| 6.760549|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.217100| 0.2178065| 0.2282386| 0.2191350| 0.2312220| 0.322119|
|2  |rowVars(X,cols,rows)  | 0.265318| 0.2662885| 0.2720746| 0.2673960| 0.2747065| 0.335926|
|3  |rowVars(X[cols,rows]) | 0.402449| 0.4051305| 0.4540403| 0.4116915| 0.4238660| 2.191749|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.222100| 1.222592| 1.192062| 1.220234| 1.188064| 1.042863|
|3  |rowVars(X[cols,rows]) | 1.853749| 1.860048| 1.989323| 1.878712| 1.833156| 6.804159|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+100x1000 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x1000,benchmark.png)
![](figures/rowVars_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colVars_X_S | 214.383| 215.0060| 220.7057| 215.356| 221.6175| 323.486|
|2  |rowVars_X_S | 217.100| 217.8065| 228.2386| 219.135| 231.2220| 322.119|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars_X_S | 1.012674| 1.013025| 1.034131| 1.017548| 1.043338| 0.9957742|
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
Ncells 1733856 92.6    2637877 140.9  2637877 140.9
Vcells 1892042 14.5    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X,rows,cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows,cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733850 92.6    2637877 140.9  2637877 140.9
Vcells 1992125 15.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X,cols,rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols,rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S           | 0.211074| 0.2117630| 0.2155275| 0.212653| 0.2177365| 0.260320|
|2  |colVars(X,rows,cols)  | 0.253786| 0.2545075| 0.2590992| 0.255032| 0.2616620| 0.334477|
|3  |colVars(X[rows,cols]) | 0.396247| 0.3975315| 0.4374966| 0.400262| 0.4086780| 2.055284|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X,rows,cols)  | 1.202356| 1.201851| 1.202163| 1.199287| 1.201737| 1.284869|
|3  |colVars(X[rows,cols]) | 1.877290| 1.877247| 2.029888| 1.882231| 1.876938| 7.895221|
_Table: Benchmarking of rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S           | 0.211987| 0.2133210| 0.2206043| 0.2147825| 0.2202840| 0.305205|
|2  |rowVars(X,cols,rows)  | 0.263602| 0.2643475| 0.2707524| 0.2649915| 0.2713385| 0.508550|
|3  |rowVars(X[cols,rows]) | 0.395297| 0.3978060| 0.4409002| 0.4013240| 0.4105330| 2.055144|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X,cols,rows)  | 1.243482| 1.239200| 1.227322| 1.233767| 1.231767| 1.666257|
|3  |rowVars(X[cols,rows]) | 1.864723| 1.864823| 1.998602| 1.868513| 1.863653| 6.733651|
_Figure: Benchmarking of colVars_X_S(), colVars(X,rows,cols)() and colVars(X[rows,cols])() on double+1000x100 data  as well as rowVars_X_S(), rowVars(X,cols,rows)() and rowVars(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x100,benchmark.png)
![](figures/rowVars_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 211.074| 211.763| 215.5275| 212.6530| 217.7365| 260.320|
|2  |rowVars_X_S | 211.987| 213.321| 220.6043| 214.7825| 220.2840| 305.205|


|   |expr        |      min|       lq|     mean|   median|     uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowVars_X_S | 1.004325| 1.007357| 1.023555| 1.010014| 1.0117| 1.172422|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,1000x100,benchmark.png)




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
Total processing time was 12.25 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:23:53 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



