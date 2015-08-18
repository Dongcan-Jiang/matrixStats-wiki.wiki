





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks on subsetted computation

This report benchmark the performance of colOrderStats() and rowOrderStats() on subsetted computation.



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
Ncells  774249 41.4    1442291 77.1  1442291  77.1
Vcells 1106981  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772470 41.3    1442291 77.1  1442291  77.1
Vcells 1102183  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.005239| 0.005502| 0.0059379| 0.0056425| 0.0057875| 0.033444|
|2  |colOrderStats(X,rows,cols)  | 0.005565| 0.005805| 0.0060277| 0.0059725| 0.0061705| 0.007927|
|3  |colOrderStats(X[rows,cols]) | 0.006685| 0.006997| 0.0072368| 0.0072350| 0.0074030| 0.010012|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.062226| 1.055071| 1.015120| 1.058485| 1.066177| 0.2370231|
|3  |colOrderStats(X[rows,cols]) | 1.276007| 1.271719| 1.218743| 1.282233| 1.279136| 0.2993661|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 0.005226| 0.0054090| 0.0058983| 0.0055980| 0.005842| 0.028609|
|2  |rowOrderStats(X,cols,rows)  | 0.005531| 0.0058515| 0.0061065| 0.0061065| 0.006286| 0.007902|
|3  |rowOrderStats(X[cols,rows]) | 0.006783| 0.0070665| 0.0073281| 0.0072095| 0.007434| 0.010834|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.058362| 1.081808| 1.035290| 1.090836| 1.076001| 0.2762068|
|3  |rowOrderStats(X[cols,rows]) | 1.297933| 1.306434| 1.242399| 1.287871| 1.272509| 0.3786920|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowOrderStats_X_S | 5.226| 5.409| 5.89834| 5.5980| 5.8420| 28.609|
|1  |colOrderStats_X_S | 5.239| 5.502| 5.93789| 5.6425| 5.7875| 33.444|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats_X_S | 1.002488| 1.017194| 1.006705| 1.007949| 0.990671| 1.169003|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772538 41.3    1442291 77.1  1442291  77.1
Vcells 1105824  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772531 41.3    1442291 77.1  1442291  77.1
Vcells 1110906  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.074757| 0.075184| 0.0789904| 0.0755970| 0.0823670| 0.112642|
|2  |colOrderStats(X,rows,cols)  | 0.077801| 0.078578| 0.0829398| 0.0790025| 0.0855395| 0.156474|
|3  |colOrderStats(X[rows,cols]) | 0.091239| 0.091786| 0.0956420| 0.0924045| 0.0977415| 0.134491|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.040719| 1.045143| 1.049999| 1.045048| 1.038517| 1.389127|
|3  |colOrderStats(X[rows,cols]) | 1.220474| 1.220818| 1.210805| 1.222330| 1.186659| 1.193968|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.072131| 0.0732005| 0.0746006| 0.0735205| 0.0749165| 0.103274|
|2  |rowOrderStats(X,cols,rows)  | 0.076999| 0.0774700| 0.0785970| 0.0779070| 0.0789605| 0.106397|
|3  |rowOrderStats(X[cols,rows]) | 0.088901| 0.0894935| 0.0913310| 0.0899825| 0.0908375| 0.128422|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.067488| 1.058326| 1.053570| 1.059664| 1.053980| 1.030240|
|3  |rowOrderStats(X[cols,rows]) | 1.232494| 1.222580| 1.224265| 1.223910| 1.212517| 1.243508|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|     max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowOrderStats_X_S | 72.131| 73.2005| 74.60062| 73.5205| 74.9165| 103.274|
|1  |colOrderStats_X_S | 74.757| 75.1840| 78.99041| 75.5970| 82.3670| 112.642|


|   |expr              |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colOrderStats_X_S | 1.036406| 1.027097| 1.058844| 1.028244| 1.099451| 1.09071|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772572 41.3    1442291 77.1  1442291  77.1
Vcells 1106891  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772565 41.3    1442291 77.1  1442291  77.1
Vcells 1111973  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.073050| 0.0735915| 0.0749510| 0.0739885| 0.0753185| 0.116447|
|2  |colOrderStats(X,rows,cols)  | 0.076958| 0.0777795| 0.0797122| 0.0781945| 0.0797815| 0.125276|
|3  |colOrderStats(X[rows,cols]) | 0.093371| 0.0942525| 0.0961195| 0.0947965| 0.0969600| 0.127194|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.053498| 1.056909| 1.063524| 1.056847| 1.059255| 1.075820|
|3  |colOrderStats(X[rows,cols]) | 1.278179| 1.280752| 1.282431| 1.281233| 1.287333| 1.092291|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.077625| 0.0833140| 0.0845982| 0.0835115| 0.0839090| 0.116455|
|2  |rowOrderStats(X,cols,rows)  | 0.080859| 0.0888835| 0.0901766| 0.0891350| 0.0893790| 0.119107|
|3  |rowOrderStats(X[cols,rows]) | 0.091612| 0.1012765| 0.1019377| 0.1015940| 0.1019525| 0.119295|


|   |expr                        |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.041662| 1.06685| 1.065939| 1.067338| 1.065190| 1.022773|
|3  |rowOrderStats(X[cols,rows]) | 1.180187| 1.21560| 1.204962| 1.216527| 1.215037| 1.024387|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|     max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colOrderStats_X_S | 73.050| 73.5915| 74.95100| 73.9885| 75.3185| 116.447|
|2  |rowOrderStats_X_S | 77.625| 83.3140| 84.59821| 83.5115| 83.9090| 116.455|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.062628| 1.132114| 1.128714| 1.128709| 1.114056| 1.000069|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772607 41.3    1442291 77.1  1442291  77.1
Vcells 1107273  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772600 41.3    1442291 77.1  1442291  77.1
Vcells 1112355  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.064896| 0.0660220| 0.0673408| 0.0665320| 0.0678055| 0.087473|
|2  |colOrderStats(X,rows,cols)  | 0.072165| 0.0738415| 0.0756980| 0.0746400| 0.0762170| 0.105700|
|3  |colOrderStats(X[rows,cols]) | 0.081528| 0.0822160| 0.0845780| 0.0835625| 0.0847165| 0.120916|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.112010| 1.118438| 1.124102| 1.121866| 1.124053| 1.208373|
|3  |colOrderStats(X[rows,cols]) | 1.256287| 1.245282| 1.255969| 1.255975| 1.249405| 1.382324|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.065007| 0.0661555| 0.0676342| 0.0667385| 0.0679905| 0.083669|
|2  |rowOrderStats(X,cols,rows)  | 0.072374| 0.0734790| 0.0747378| 0.0743000| 0.0757015| 0.080547|
|3  |rowOrderStats(X[cols,rows]) | 0.086180| 0.0869610| 0.0888177| 0.0875230| 0.0884740| 0.123826|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.113326| 1.110701| 1.105030| 1.113300| 1.113413| 0.9626863|
|3  |rowOrderStats(X[cols,rows]) | 1.325703| 1.314494| 1.313208| 1.311432| 1.301270| 1.4799508|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colOrderStats_X_S | 64.896| 66.0220| 67.34083| 66.5320| 67.8055| 87.473|
|2  |rowOrderStats_X_S | 65.007| 66.1555| 67.63417| 66.7385| 67.9905| 83.669|


|   |expr              |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.00171| 1.002022| 1.004356| 1.003104| 1.002728| 0.9565123|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772644 41.3    1442291 77.1  1442291  77.1
Vcells 1130539  8.7    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772637 41.3    1442291 77.1  1442291  77.1
Vcells 1180621  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.749037| 0.7516805| 0.7613930| 0.7535065| 0.7713235| 0.849120|
|2  |colOrderStats(X,rows,cols)  | 0.781188| 0.7828700| 0.7937588| 0.7841135| 0.8052155| 0.851730|
|3  |colOrderStats(X[rows,cols]) | 0.912645| 0.9145435| 0.9411739| 0.9168830| 0.9392670| 2.286995|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.042923| 1.041493| 1.042509| 1.040619| 1.043940| 1.003074|
|3  |colOrderStats(X[rows,cols]) | 1.218425| 1.216665| 1.236121| 1.216822| 1.217734| 2.693371|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.750994| 0.752844| 0.7679250| 0.7618090| 0.7750750| 0.831869|
|2  |rowOrderStats(X,cols,rows)  | 0.799179| 0.801137| 0.8215386| 0.8053965| 0.8273835| 0.927625|
|3  |rowOrderStats(X[cols,rows]) | 0.907338| 0.909769| 0.9380632| 0.9132430| 0.9356740| 2.235556|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.064162| 1.064147| 1.069816| 1.057216| 1.067488| 1.115109|
|3  |rowOrderStats(X[cols,rows]) | 1.208183| 1.208443| 1.221556| 1.198782| 1.207205| 2.687390|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|    mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|-------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 749.037| 751.6805| 761.393| 753.5065| 771.3235| 849.120|
|2  |rowOrderStats_X_S | 750.994| 752.8440| 767.925| 761.8090| 775.0750| 831.869|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.002613| 1.001548| 1.008579| 1.011019| 1.004864| 0.9796837|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772679 41.3    1442291 77.1  1442291  77.1
Vcells 1131226  8.7    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772672 41.3    1442291 77.1  1442291  77.1
Vcells 1181308  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.701481| 0.7027355| 0.7173719| 0.704523| 0.7227025| 0.955010|
|2  |colOrderStats(X,rows,cols)  | 0.731211| 0.7325380| 0.7432055| 0.733687| 0.7500735| 0.831239|
|3  |colOrderStats(X[rows,cols]) | 0.852231| 0.8539375| 0.8776663| 0.854995| 0.8714190| 2.203476|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.042382| 1.042409| 1.036011| 1.041395| 1.037873| 0.8703982|
|3  |colOrderStats(X[rows,cols]) | 1.214902| 1.215162| 1.223447| 1.213580| 1.205778| 2.3072806|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.724698| 0.7267115| 0.7472164| 0.7295185| 0.7524220| 0.840063|
|2  |rowOrderStats(X,cols,rows)  | 0.757546| 0.7598985| 0.7890320| 0.7768960| 0.8084845| 1.040802|
|3  |rowOrderStats(X[cols,rows]) | 0.895266| 0.8985485| 0.9450455| 0.9052890| 0.9622460| 2.220100|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.045327| 1.045667| 1.055962| 1.064944| 1.074509| 1.238957|
|3  |rowOrderStats(X[cols,rows]) | 1.235364| 1.236458| 1.264755| 1.240940| 1.278865| 2.642778|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 701.481| 702.7355| 717.3719| 704.5230| 722.7025| 955.010|
|2  |rowOrderStats_X_S | 724.698| 726.7115| 747.2164| 729.5185| 752.4220| 840.063|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.033097| 1.034118| 1.041602| 1.035479| 1.041123| 0.8796379|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x100,benchmark.png)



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
Ncells  772729 41.3    1442291 77.1  1442291  77.1
Vcells 1222298  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772713 41.3    1442291 77.1  1442291  77.1
Vcells 1222465  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.006234| 0.0064465| 0.0068874| 0.0066170| 0.0068135| 0.030880|
|2  |colOrderStats(X,rows,cols)  | 0.006655| 0.0069575| 0.0071689| 0.0071255| 0.0073130| 0.009401|
|3  |colOrderStats(X[rows,cols]) | 0.007813| 0.0081355| 0.0083350| 0.0082980| 0.0084815| 0.011307|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.067533| 1.079268| 1.040879| 1.076847| 1.073310| 0.3044365|
|3  |colOrderStats(X[rows,cols]) | 1.253288| 1.262003| 1.210182| 1.254043| 1.244808| 0.3661593|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.006176| 0.006429| 0.0068694| 0.006623| 0.0068310| 0.029581|
|2  |rowOrderStats(X,cols,rows)  | 0.006682| 0.006954| 0.0071575| 0.007134| 0.0073180| 0.009220|
|3  |rowOrderStats(X[cols,rows]) | 0.007824| 0.008102| 0.0083560| 0.008268| 0.0084595| 0.011767|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.081930| 1.081661| 1.041944| 1.077155| 1.071293| 0.3116866|
|3  |rowOrderStats(X[cols,rows]) | 1.266839| 1.260227| 1.216423| 1.248377| 1.238398| 0.3977891|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|------:|-------:|------:|------:|------:|
|1  |colOrderStats_X_S | 6.234| 6.4465| 6.88737|  6.617| 6.8135| 30.880|
|2  |rowOrderStats_X_S | 6.176| 6.4290| 6.86936|  6.623| 6.8310| 29.581|


|   |expr              |       min|        lq|      mean|   median|       uq|       max|
|:--|:-----------------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 0.9906962| 0.9972853| 0.9973851| 1.000907| 1.002568| 0.9579339|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772754 41.3    1442291 77.1  1442291  77.1
Vcells 1228185  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772747 41.3    1442291 77.1  1442291  77.1
Vcells 1238267  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats_X_S           | 0.185967| 0.1869320| 0.1891893| 0.1873655| 0.189025| 0.214840|
|2  |colOrderStats(X,rows,cols)  | 0.201937| 0.2025495| 0.2048402| 0.2028175| 0.205110| 0.252796|
|3  |colOrderStats(X[rows,cols]) | 0.203128| 0.2038785| 0.2073607| 0.2043045| 0.206956| 0.254363|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.085875| 1.083546| 1.082726| 1.082470| 1.085095| 1.176671|
|3  |colOrderStats(X[rows,cols]) | 1.092280| 1.090656| 1.096049| 1.090406| 1.094861| 1.183965|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.186897| 0.1876310| 0.1898591| 0.1879975| 0.1896260| 0.237451|
|2  |rowOrderStats(X,cols,rows)  | 0.201934| 0.2026895| 0.2059262| 0.2032020| 0.2084475| 0.234228|
|3  |rowOrderStats(X[cols,rows]) | 0.203779| 0.2046785| 0.2077745| 0.2050375| 0.2069965| 0.254234|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.080456| 1.080256| 1.084626| 1.080876| 1.099256| 0.9864267|
|3  |rowOrderStats(X[cols,rows]) | 1.090328| 1.090856| 1.094362| 1.090639| 1.091604| 1.0706798|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|   median|      uq|     max|
|:--|:-----------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colOrderStats_X_S | 185.967| 186.932| 189.1893| 187.3655| 189.025| 214.840|
|2  |rowOrderStats_X_S | 186.897| 187.631| 189.8591| 187.9975| 189.626| 237.451|


|   |expr              |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.005001| 1.003739| 1.00354| 1.003373| 1.003179| 1.105246|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772788 41.3    1442291 77.1  1442291  77.1
Vcells 1228491  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772781 41.3    1442291 77.1  1442291  77.1
Vcells 1238573  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.191691| 0.1922695| 0.1941742| 0.192672| 0.1936145| 0.215039|
|2  |colOrderStats(X,rows,cols)  | 0.207500| 0.2080935| 0.2105855| 0.208450| 0.2113610| 0.256826|
|3  |colOrderStats(X[rows,cols]) | 0.214132| 0.2149365| 0.2187772| 0.215221| 0.2206155| 0.267164|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.082471| 1.082301| 1.084518| 1.081891| 1.091659| 1.194323|
|3  |colOrderStats(X[rows,cols]) | 1.117069| 1.117892| 1.126706| 1.117033| 1.139458| 1.242398|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.193730| 0.1942255| 0.1970087| 0.1945410| 0.1995930| 0.231537|
|2  |rowOrderStats(X,cols,rows)  | 0.209818| 0.2105305| 0.2146563| 0.2110155| 0.2164435| 0.287128|
|3  |rowOrderStats(X[cols,rows]) | 0.212381| 0.2132520| 0.2161127| 0.2140235| 0.2175265| 0.266447|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.083043| 1.083949| 1.089578| 1.084684| 1.084424| 1.240096|
|3  |rowOrderStats(X[cols,rows]) | 1.096273| 1.097961| 1.096970| 1.100146| 1.089850| 1.150775|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats_X_S | 191.691| 192.2695| 194.1742| 192.672| 193.6145| 215.039|
|2  |rowOrderStats_X_S | 193.730| 194.2255| 197.0087| 194.541| 199.5930| 231.537|


|   |expr              |      min|       lq|     mean| median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.010637| 1.010173| 1.014598| 1.0097| 1.030878| 1.076721|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772823 41.3    1442291 77.1  1442291  77.1
Vcells 1229666  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772816 41.3    1442291 77.1  1442291  77.1
Vcells 1239748  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.158128| 0.1589430| 0.1610605| 0.1594330| 0.1607500| 0.180136|
|2  |colOrderStats(X,rows,cols)  | 0.176179| 0.1774550| 0.1798166| 0.1780300| 0.1815225| 0.216414|
|3  |colOrderStats(X[rows,cols]) | 0.176917| 0.1779735| 0.1815103| 0.1785525| 0.1826030| 0.221062|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.114154| 1.116469| 1.116454| 1.116645| 1.129222| 1.201392|
|3  |colOrderStats(X[rows,cols]) | 1.118821| 1.119732| 1.126969| 1.119922| 1.135944| 1.227195|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.159983| 0.1614685| 0.1682712| 0.165946| 0.1700945| 0.214336|
|2  |rowOrderStats(X,cols,rows)  | 0.175522| 0.1776340| 0.1842695| 0.182545| 0.1874870| 0.202404|
|3  |rowOrderStats(X[cols,rows]) | 0.181328| 0.1833865| 0.1903390| 0.188752| 0.1935510| 0.242157|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.097129| 1.100116| 1.095075| 1.100027| 1.102252| 0.9443304|
|3  |rowOrderStats(X[cols,rows]) | 1.133420| 1.135742| 1.131145| 1.137430| 1.137903| 1.1298009|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats_X_S | 158.128| 158.9430| 161.0605| 159.433| 160.7500| 180.136|
|2  |rowOrderStats_X_S | 159.983| 161.4685| 168.2712| 165.946| 170.0945| 214.336|


|   |expr              |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.011731| 1.015889| 1.04477| 1.040851| 1.058131| 1.189857|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772860 41.3    1442291 77.1  1442291  77.1
Vcells 1273822  9.8    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772853 41.3    1442291 77.1  1442291  77.1
Vcells 1373904 10.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.897068| 1.899277| 1.943660| 1.918732| 1.962779| 2.293347|
|2  |colOrderStats(X,rows,cols)  | 2.049327| 2.053269| 2.126248| 2.109428| 2.169679| 2.547320|
|3  |colOrderStats(X[rows,cols]) | 2.070180| 2.077305| 2.178311| 2.123110| 2.137691| 3.514587|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.080260| 1.081079| 1.093940| 1.099387| 1.105412| 1.110743|
|3  |colOrderStats(X[rows,cols]) | 1.091252| 1.093734| 1.120726| 1.106517| 1.089114| 1.532514|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.906287| 1.909364| 1.949524| 1.928986| 1.966438| 2.231746|
|2  |rowOrderStats(X,cols,rows)  | 2.066088| 2.069743| 2.112602| 2.091688| 2.130949| 2.349343|
|3  |rowOrderStats(X[cols,rows]) | 2.083795| 2.088478| 2.194344| 2.110256| 2.168201| 3.617219|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.083828| 1.083996| 1.083651| 1.084346| 1.083659| 1.052693|
|3  |rowOrderStats(X[cols,rows]) | 1.093117| 1.093808| 1.125579| 1.093972| 1.102603| 1.620802|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.897068| 1.899277| 1.943660| 1.918732| 1.962779| 2.293347|
|2  |rowOrderStats_X_S | 1.906287| 1.909364| 1.949524| 1.928986| 1.966438| 2.231746|


|   |expr              |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.00486| 1.005311| 1.003017| 1.005344| 1.001864| 0.9731393|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772895 41.3    1442291 77.1  1442291  77.1
Vcells 1275361  9.8    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772888 41.3    1442291 77.1  1442291  77.1
Vcells 1375443 10.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.868592| 1.871473| 1.923434| 1.897269| 1.932244| 2.289015|
|2  |colOrderStats(X,rows,cols)  | 2.018931| 2.022268| 2.073785| 2.045135| 2.085578| 2.340206|
|3  |colOrderStats(X[rows,cols]) | 2.046612| 2.051061| 2.137101| 2.097313| 2.115065| 3.512885|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.080456| 1.080576| 1.078168| 1.077936| 1.079355| 1.022364|
|3  |colOrderStats(X[rows,cols]) | 1.095270| 1.095960| 1.111086| 1.105438| 1.094616| 1.534671|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.891357| 1.894486| 1.928480| 1.912231| 1.948386| 2.082934|
|2  |rowOrderStats(X,cols,rows)  | 2.047514| 2.051428| 2.085260| 2.061444| 2.110027| 2.255143|
|3  |rowOrderStats(X[cols,rows]) | 2.064715| 2.071423| 2.154866| 2.090581| 2.130749| 3.429067|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.082564| 1.082842| 1.081298| 1.078031| 1.082961| 1.082676|
|3  |rowOrderStats(X[cols,rows]) | 1.091658| 1.093396| 1.117391| 1.093268| 1.093597| 1.646268|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.868592| 1.871473| 1.923434| 1.897269| 1.932244| 2.289015|
|2  |rowOrderStats_X_S | 1.891357| 1.894486| 1.928480| 1.912231| 1.948386| 2.082934|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.012183| 1.012296| 1.002623| 1.007886| 1.008354| 0.9099696|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 12.02 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowOrderStats_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:18:00 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



