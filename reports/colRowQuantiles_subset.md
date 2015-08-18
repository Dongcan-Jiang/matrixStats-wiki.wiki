





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks on subsetted computation

This report benchmark the performance of colQuantiles() and rowQuantiles() on subsetted computation.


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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776500 41.5    1442291 77.1  1442291  77.1
Vcells 1223184  9.4    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775599 41.5    1442291 77.1  1442291  77.1
Vcells 1221112  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles_X_S           | 0.256793| 0.2660760| 0.2909322| 0.2721705| 0.2780425| 1.846345|
|2  |colQuantiles(X,rows,cols)  | 0.259536| 0.2682585| 0.2744269| 0.2745690| 0.2789380| 0.306993|
|3  |colQuantiles(X[rows,cols]) | 0.260306| 0.2684895| 0.2768341| 0.2748165| 0.2810090| 0.343070|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colQuantiles(X,rows,cols)  | 1.010682| 1.008202| 0.9432675| 1.008812| 1.003221| 0.1662707|
|3  |colQuantiles(X[rows,cols]) | 1.013680| 1.009071| 0.9515414| 1.009722| 1.010669| 0.1858103|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowQuantiles_X_S           | 0.259557| 0.266432| 0.2949296| 0.2719820| 0.2925395| 1.876188|
|2  |rowQuantiles(X,cols,rows)  | 0.262485| 0.267793| 0.2789598| 0.2734845| 0.2837065| 0.379294|
|3  |rowQuantiles(X[cols,rows]) | 0.262264| 0.270698| 0.2813516| 0.2757280| 0.2970790| 0.321172|


|   |expr                       |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowQuantiles(X,cols,rows)  | 1.011281| 1.005108| 0.9458524| 1.005524| 0.9698058| 0.2021620|
|3  |rowQuantiles(X[cols,rows]) | 1.010429| 1.016012| 0.9539621| 1.013773| 1.0155176| 0.1711833|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x10,benchmark.png)
![](figures/rowQuantiles_X_S,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowQuantiles_X_S | 259.557| 266.432| 294.9296| 271.9820| 292.5395| 1876.188|
|1  |colQuantiles_X_S | 256.793| 266.076| 290.9323| 272.1705| 278.0425| 1846.345|


|   |expr             |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowQuantiles_X_S | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colQuantiles_X_S | 0.9893511| 0.9986638| 0.9864465| 1.000693| 0.9504443| 0.9840938|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775667 41.5    1442291 77.1  1442291  77.1
Vcells 1227123  9.4    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775661 41.5    1442291 77.1  1442291  77.1
Vcells 1237206  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 1.679528| 1.707494| 1.864800| 1.739143| 1.769945| 4.201983|
|2  |colQuantiles(X,rows,cols)  | 1.704821| 1.729405| 1.896002| 1.753453| 1.813106| 4.229821|
|3  |colQuantiles(X[rows,cols]) | 1.707701| 1.730057| 1.895490| 1.755929| 1.792563| 4.379810|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colQuantiles(X,rows,cols)  | 1.015060| 1.012832| 1.016732| 1.008228| 1.024386| 1.006625|
|3  |colQuantiles(X[rows,cols]) | 1.016774| 1.013214| 1.016458| 1.009652| 1.012779| 1.042320|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.685267| 1.720095| 1.839612| 1.750354| 1.816391| 4.131026|
|3  |rowQuantiles(X[cols,rows]) | 1.706540| 1.735118| 1.918971| 1.758302| 1.822515| 4.260206|
|2  |rowQuantiles(X,cols,rows)  | 1.705109| 1.740923| 1.952532| 1.774997| 1.831129| 4.279395|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQuantiles(X[cols,rows]) | 1.012623| 1.008734| 1.043139| 1.004541| 1.003372| 1.031271|
|2  |rowQuantiles(X,cols,rows)  | 1.011774| 1.012109| 1.061383| 1.014079| 1.008114| 1.035916|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x100,benchmark.png)
![](figures/rowQuantiles_X_S,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.679528| 1.707494| 1.864800| 1.739143| 1.769945| 4.201983|
|2  |rowQuantiles_X_S | 1.685267| 1.720095| 1.839612| 1.750354| 1.816391| 4.131026|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.003417| 1.007379| 0.986493| 1.006446| 1.026242| 0.9831134|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775701 41.5    1442291 77.1  1442291  77.1
Vcells 1227906  9.4    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775695 41.5    1442291 77.1  1442291  77.1
Vcells 1237989  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles_X_S           | 0.865243| 0.8724015| 0.9498140| 0.8829155| 0.8990165| 2.471595|
|2  |colQuantiles(X,rows,cols)  | 0.884835| 0.8957005| 1.0108383| 0.9023205| 0.9267205| 2.582907|
|3  |colQuantiles(X[rows,cols]) | 0.887397| 0.8967230| 0.9766688| 0.9053795| 0.9226985| 2.441030|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colQuantiles(X,rows,cols)  | 1.022643| 1.026707| 1.064249| 1.021978| 1.030816| 1.0450365|
|3  |colQuantiles(X[rows,cols]) | 1.025604| 1.027879| 1.028274| 1.025443| 1.026342| 0.9876335|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowQuantiles_X_S           | 0.869174| 0.8767935| 1.0046223| 0.8929785| 0.9065170| 2.533313|
|2  |rowQuantiles(X,cols,rows)  | 0.890224| 0.8960925| 0.9641582| 0.9072400| 0.9277790| 2.533511|
|3  |rowQuantiles(X[cols,rows]) | 0.891426| 0.8963860| 0.9653219| 0.9092190| 0.9294335| 2.474693|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles(X,cols,rows)  | 1.024218| 1.022011| 0.9597221| 1.015971| 1.023455| 1.0000782|
|3  |rowQuantiles(X[cols,rows]) | 1.025601| 1.022346| 0.9608804| 1.018187| 1.025280| 0.9768603|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x10,benchmark.png)
![](figures/rowQuantiles_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 865.243| 872.4015|  949.814| 882.9155| 899.0165| 2471.595|
|2  |rowQuantiles_X_S | 869.174| 876.7935| 1004.622| 892.9785| 906.5170| 2533.313|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles_X_S | 1.004543| 1.005034| 1.057704| 1.011397| 1.008343| 1.024971|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775736 41.5    1442291 77.1  1442291  77.1
Vcells 1228744  9.4    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775730 41.5    1442291 77.1  1442291  77.1
Vcells 1238827  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |colQuantiles(X[rows,cols]) | 8.387650| 8.861721| 9.807913| 9.082233| 9.353081| 68.23624|
|1  |colQuantiles_X_S           | 8.367941| 8.862788| 9.254272| 9.099378| 9.295841| 13.94770|
|2  |colQuantiles(X,rows,cols)  | 8.533283| 8.967987| 9.417191| 9.217308| 9.443803| 11.44066|


|   |expr                       |       min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|3  |colQuantiles(X[rows,cols]) | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colQuantiles_X_S           | 0.9976502| 1.000120| 0.9435516| 1.001888| 0.9938802| 0.2044031|
|2  |colQuantiles(X,rows,cols)  | 1.0173628| 1.011991| 0.9601625| 1.014872| 1.0096997| 0.1676625|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 8.682970| 8.998008| 9.447213| 9.224509| 9.477797| 13.77284|
|3  |rowQuantiles(X[cols,rows]) | 8.809970| 9.072914| 9.442557| 9.245669| 9.440856| 11.73413|
|2  |rowQuantiles(X,cols,rows)  | 8.813677| 9.076972| 9.464360| 9.255266| 9.518114| 11.68696|


|   |expr                       |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|3  |rowQuantiles(X[cols,rows]) | 1.014626| 1.008325| 0.9995072| 1.002294| 0.9961024| 0.8519758|
|2  |rowQuantiles(X,cols,rows)  | 1.015053| 1.008776| 1.0018150| 1.003334| 1.0042539| 0.8485516|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x1000,benchmark.png)
![](figures/rowQuantiles_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 8.367941| 8.862788| 9.254272| 9.099378| 9.295841| 13.94770|
|2  |rowQuantiles_X_S | 8.682970| 8.998008| 9.447213| 9.224509| 9.477797| 13.77284|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles_X_S | 1.037647| 1.015257| 1.020849| 1.013752| 1.019574| 0.987463|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775773 41.5    1442291 77.1  1442291  77.1
Vcells 1273367  9.8    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775767 41.5    1442291 77.1  1442291  77.1
Vcells 1373450 10.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 15.28149| 15.61033| 19.11910| 17.55492| 17.82668| 71.80774|
|3  |colQuantiles(X[rows,cols]) | 15.67562| 17.61177| 18.78400| 17.96619| 18.18416| 71.35086|
|2  |colQuantiles(X,rows,cols)  | 15.74519| 17.63558| 18.81549| 17.99119| 18.23240| 72.39903|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows,cols]) | 1.025791| 1.128212| 0.9824734| 1.023428| 1.020053| 0.9936374|
|2  |colQuantiles(X,rows,cols)  | 1.030344| 1.129738| 0.9841200| 1.024852| 1.022759| 1.0082344|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 15.40225| 17.44904| 21.24534| 17.71780| 18.05181| 73.39218|
|3  |rowQuantiles(X[cols,rows]) | 15.67379| 17.64294| 18.29024| 17.92728| 18.21814| 73.76649|
|2  |rowQuantiles(X,cols,rows)  | 15.69502| 17.69117| 18.18797| 17.93084| 18.15167| 72.51512|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |rowQuantiles(X[cols,rows]) | 1.017630| 1.011113| 0.8609058| 1.011823| 1.009214| 1.0051001|
|2  |rowQuantiles(X,cols,rows)  | 1.019008| 1.013876| 0.8560920| 1.012025| 1.005532| 0.9880496|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x1000,benchmark.png)
![](figures/rowQuantiles_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 15.28149| 15.61033| 19.11910| 17.55492| 17.82668| 71.80774|
|2  |rowQuantiles_X_S | 15.40225| 17.44904| 21.24534| 17.71780| 18.05181| 73.39218|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles_X_S | 1.007902| 1.117788| 1.111211| 1.009278| 1.012629| 1.022065|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775808 41.5    1442291 77.1  1442291  77.1
Vcells 1274066  9.8    2586694 19.8 46932326 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775802 41.5    1442291 77.1  1442291  77.1
Vcells 1374149 10.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 7.247607| 7.476399|  8.946818| 8.738867| 8.907408| 62.73533|
|3  |colQuantiles(X[rows,cols]) | 7.551909| 7.745285| 10.307815| 9.064721| 9.189618| 62.28689|
|2  |colQuantiles(X,rows,cols)  | 7.570163| 7.950859| 10.389629| 9.067017| 9.202700| 62.08543|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows,cols]) | 1.041986| 1.035965| 1.152121| 1.037288| 1.031683| 0.9928520|
|2  |colQuantiles(X,rows,cols)  | 1.044505| 1.063461| 1.161265| 1.037551| 1.033151| 0.9896406|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 7.316733| 8.025120|  9.577106| 8.801777| 8.935571| 61.29872|
|2  |rowQuantiles(X,cols,rows)  | 7.609640| 7.811605|  9.295111| 9.120780| 9.234551| 62.24100|
|3  |rowQuantiles(X[cols,rows]) | 7.635356| 9.063671| 11.136128| 9.189566| 9.271266| 63.97169|


|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles(X,cols,rows)  | 1.040032| 0.9733942| 0.9705553| 1.036243| 1.033459| 1.015372|
|3  |rowQuantiles(X[cols,rows]) | 1.043547| 1.1294125| 1.1627863| 1.044058| 1.037568| 1.043606|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x100,benchmark.png)
![](figures/rowQuantiles_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 7.247607| 7.476399| 8.946818| 8.738867| 8.907408| 62.73533|
|2  |rowQuantiles_X_S | 7.316733| 8.025120| 9.577106| 8.801777| 8.935571| 61.29872|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.009538| 1.073394| 1.070448| 1.007199| 1.003162| 0.9771005|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x100,benchmark.png)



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
Total processing time was 29.06 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowQuantiles_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:20:17 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



