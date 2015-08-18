





[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks on subsetted computation

This report benchmark the performance of colProds() and rowProds() on subsetted computation.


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
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct              | 0.009664| 0.0111465| 0.0117692| 0.0118070| 0.0123315| 0.019313|
|3  |colProds(X,rows,cols) w/ direct     | 0.010577| 0.0122365| 0.0132081| 0.0130320| 0.0138780| 0.020349|
|5  |colProds(X[rows,cols]) w/ direct    | 0.011044| 0.0127690| 0.0137155| 0.0134575| 0.0141125| 0.029246|
|2  |colProds_X_S w/ expSumLog           | 0.026921| 0.0291840| 0.0300673| 0.0297705| 0.0302355| 0.063571|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.028222| 0.0308755| 0.0310754| 0.0311900| 0.0315070| 0.033835|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.028156| 0.0310755| 0.0319288| 0.0316810| 0.0321180| 0.048157|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.094474| 1.097789| 1.122256| 1.103752| 1.125411| 1.053643|
|5  |colProds(X[rows,cols]) w/ direct    | 1.142798| 1.145561| 1.165368| 1.139790| 1.144427| 1.514317|
|2  |colProds_X_S w/ expSumLog           | 2.785700| 2.618221| 2.554736| 2.521428| 2.451891| 3.291617|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.920323| 2.769973| 2.640392| 2.641653| 2.555001| 1.751929|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.913493| 2.787915| 2.712908| 2.683239| 2.604549| 2.493502|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.009400| 0.0105730| 0.0113292| 0.0112945| 0.0119255| 0.019299|
|3  |rowProds(X,cols,rows) w/ direct     | 0.010626| 0.0116475| 0.0127333| 0.0124300| 0.0130535| 0.022295|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.010774| 0.0121245| 0.0131019| 0.0128760| 0.0133130| 0.030075|
|2  |rowProds_X_S w/ expSumLog           | 0.026636| 0.0273565| 0.0295112| 0.0278950| 0.0297505| 0.059150|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.027978| 0.0286235| 0.0298725| 0.0291000| 0.0309040| 0.048332|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.027926| 0.0289210| 0.0307074| 0.0301390| 0.0315670| 0.048465|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.130426| 1.101627| 1.123937| 1.100536| 1.094587| 1.155241|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.146170| 1.146742| 1.156476| 1.140024| 1.116347| 1.558371|
|2  |rowProds_X_S w/ expSumLog           | 2.833617| 2.587392| 2.604885| 2.469786| 2.494696| 3.064926|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.976383| 2.707226| 2.636777| 2.576475| 2.591422| 2.504379|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.970851| 2.735364| 2.710468| 2.668467| 2.647017| 2.511270|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |   min|      lq|     mean|  median|      uq|    max|
|:--|:----------------------|-----:|-------:|--------:|-------:|-------:|------:|
|2  |rowProds_X_S w/ direct | 9.400| 10.5730| 11.32918| 11.2945| 11.9255| 19.299|
|1  |colProds_X_S w/ direct | 9.664| 11.1465| 11.76923| 11.8070| 12.3315| 19.313|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds_X_S w/ direct | 1.028085| 1.054242| 1.038842| 1.045376| 1.034045| 1.000725|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct              | 0.109509| 0.1115750| 0.1141048| 0.1129395| 0.1148905| 0.168016|
|3  |colProds(X,rows,cols) w/ direct     | 0.126277| 0.1283770| 0.1588558| 0.1294680| 0.1321615| 2.901139|
|5  |colProds(X[rows,cols]) w/ direct    | 0.127210| 0.1288775| 0.1597507| 0.1302335| 0.1331805| 2.920167|
|2  |colProds_X_S w/ expSumLog           | 0.451489| 0.4568165| 0.4936848| 0.4609400| 0.4698845| 3.379747|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.469455| 0.4733835| 0.4848879| 0.4778745| 0.4887135| 0.572970|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.467434| 0.4749285| 0.5110226| 0.4782290| 0.4873670| 3.286845|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.153120| 1.150589| 1.392192| 1.146348| 1.150326| 17.267040|
|5  |colProds(X[rows,cols]) w/ direct    | 1.161640| 1.155075| 1.400035| 1.153126| 1.159195| 17.380291|
|2  |colProds_X_S w/ expSumLog           | 4.122848| 4.094255| 4.326591| 4.081300| 4.089846| 20.115626|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.286908| 4.242738| 4.249497| 4.231243| 4.253733|  3.410211|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.268453| 4.256585| 4.478538| 4.234382| 4.242013| 19.562690|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.094289| 0.0974905| 0.1014857| 0.0987985| 0.1007200| 0.205668|
|3  |rowProds(X,cols,rows) w/ direct     | 0.110297| 0.1129365| 0.1697689| 0.1144345| 0.1166130| 2.876171|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.110992| 0.1142440| 0.1445508| 0.1160065| 0.1180935| 2.854386|
|2  |rowProds_X_S w/ expSumLog           | 0.442923| 0.4470540| 0.4558183| 0.4506355| 0.4605745| 0.529205|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.458499| 0.4635400| 0.5002930| 0.4677930| 0.4744255| 3.357029|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.458524| 0.4645355| 0.4740750| 0.4682220| 0.4796175| 0.521199|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.169776| 1.158436| 1.672835| 1.158262| 1.157794| 13.984533|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.177147| 1.171847| 1.424346| 1.174173| 1.172493| 13.878610|
|2  |rowProds_X_S w/ expSumLog           | 4.697504| 4.585616| 4.491452| 4.561157| 4.572821|  2.573103|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.862699| 4.754720| 4.929688| 4.734819| 4.710341| 16.322564|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.862964| 4.764931| 4.671347| 4.739161| 4.761889|  2.534176|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowProds_X_S w/ direct |  94.289|  97.4905| 101.4857|  98.7985| 100.7200| 205.668|
|1  |colProds_X_S w/ direct | 109.509| 111.5750| 114.1048| 112.9395| 114.8905| 168.016|


|   |expr                   |      min|      lq|     mean|  median|       uq|       max|
|:--|:----------------------|--------:|-------:|--------:|-------:|--------:|---------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.161419| 1.14447| 1.124343| 1.14313| 1.140692| 0.8169283|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct              | 0.049727| 0.0513095| 0.0528120| 0.0519685| 0.0529405| 0.073142|
|3  |colProds(X,rows,cols) w/ direct     | 0.070665| 0.0723010| 0.0735879| 0.0730875| 0.0738450| 0.113100|
|5  |colProds(X[rows,cols]) w/ direct    | 0.070899| 0.0725145| 0.0891946| 0.0733230| 0.0743665| 1.525739|
|2  |colProds_X_S w/ expSumLog           | 0.247559| 0.2490215| 0.2679420| 0.2498745| 0.2555345| 1.784430|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.268519| 0.2700165| 0.2731052| 0.2709605| 0.2721610| 0.327116|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.268568| 0.2706280| 0.3055652| 0.2718315| 0.2772160| 1.834755|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.421059| 1.409115| 1.393393| 1.406381| 1.394868|  1.546307|
|5  |colProds(X[rows,cols]) w/ direct    | 1.425765| 1.413276| 1.688907| 1.410912| 1.404718| 20.859957|
|2  |colProds_X_S w/ expSumLog           | 4.978362| 4.853321| 5.073504| 4.808192| 4.826824| 24.396790|
|4  |colProds(X,rows,cols) w/ expSumLog  | 5.399863| 5.262505| 5.171270| 5.213937| 5.140885|  4.472341|
|6  |colProds(X[rows,cols]) w/ expSumLog | 5.400849| 5.274423| 5.785902| 5.230697| 5.236369| 25.084835|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.034004| 0.0354770| 0.0366369| 0.0362690| 0.0369975| 0.065190|
|3  |rowProds(X,cols,rows) w/ direct     | 0.053036| 0.0546490| 0.0865423| 0.0552775| 0.0567170| 1.625445|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.052793| 0.0547645| 0.0558431| 0.0554665| 0.0566655| 0.074165|
|2  |rowProds_X_S w/ expSumLog           | 0.231882| 0.2337440| 0.2393388| 0.2351800| 0.2414435| 0.301664|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.251432| 0.2533130| 0.2721134| 0.2543420| 0.2610675| 1.747936|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.251440| 0.2533115| 0.2731132| 0.2546165| 0.2612220| 1.747338|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.559699| 1.540407| 2.362160| 1.524098| 1.532995| 24.933962|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.552553| 1.543662| 1.524229| 1.529309| 1.531603|  1.137674|
|2  |rowProds_X_S w/ expSumLog           | 6.819257| 6.588607| 6.532717| 6.484325| 6.525941|  4.627458|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 7.394189| 7.140204| 7.427297| 7.012655| 7.056355| 26.812947|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 7.394424| 7.140161| 7.454584| 7.020224| 7.060531| 26.803774|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowProds_X_S w/ direct | 34.004| 35.4770| 36.63694| 36.2690| 36.9975| 65.190|
|1  |colProds_X_S w/ direct | 49.727| 51.3095| 52.81202| 51.9685| 52.9405| 73.142|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds_X_S w/ direct | 1.462387| 1.446275| 1.441496| 1.432863| 1.430921| 1.121982|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct              | 0.609826| 0.6482205| 0.6933424| 0.6791255| 0.7013460| 1.941492|
|3  |colProds(X,rows,cols) w/ direct     | 0.619188| 0.6662400| 0.7159793| 0.6911315| 0.7087085| 1.987242|
|5  |colProds(X[rows,cols]) w/ direct    | 0.632558| 0.6681585| 0.6952342| 0.6963470| 0.7145655| 0.855299|
|2  |colProds_X_S w/ expSumLog           | 2.264036| 2.3418365| 2.4482030| 2.3792815| 2.4322625| 6.966736|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.287572| 2.3524385| 2.4449413| 2.4032420| 2.4683710| 3.747888|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.276450| 2.3658745| 2.4965068| 2.4054105| 2.5109050| 3.877169|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.015352| 1.027798| 1.032649| 1.017679| 1.010498| 1.023564|
|5  |colProds(X[rows,cols]) w/ direct    | 1.037276| 1.030758| 1.002729| 1.025358| 1.018849| 0.440537|
|2  |colProds_X_S w/ expSumLog           | 3.712593| 3.612716| 3.531016| 3.503449| 3.467992| 3.588341|
|4  |colProds(X,rows,cols) w/ expSumLog  | 3.751188| 3.629071| 3.526312| 3.538730| 3.519477| 1.930416|
|6  |colProds(X[rows,cols]) w/ expSumLog | 3.732950| 3.649799| 3.600684| 3.541923| 3.580123| 1.997005|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |rowProds(X,cols,rows) w/ direct     | 0.610781| 0.6589630| 0.6946218| 0.6784165| 0.6948430| 1.959907|
|1  |rowProds_X_S w/ direct              | 0.608728| 0.6494115| 0.6886694| 0.6790745| 0.6970535| 1.968659|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.630927| 0.6719260| 0.7370576| 0.6974035| 0.7166050| 1.956886|
|2  |rowProds_X_S w/ expSumLog           | 2.289759| 2.3526930| 2.4586049| 2.3933135| 2.4486035| 3.790490|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.287126| 2.3656370| 2.4481913| 2.3991765| 2.4513930| 3.664375|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.275328| 2.3581935| 2.4224802| 2.4042345| 2.4393830| 3.623143|


|   |expr                                |       min|        lq|      mean|   median|       uq|       max|
|:--|:-----------------------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|3  |rowProds(X,cols,rows) w/ direct     | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowProds_X_S w/ direct              | 0.9966387| 0.9855053| 0.9914307| 1.000970| 1.003181| 1.0044655|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.0329840| 1.0196718| 1.0610919| 1.027987| 1.031319| 0.9984586|
|2  |rowProds_X_S w/ expSumLog           | 3.7489035| 3.5702961| 3.5394869| 3.527794| 3.523967| 1.9340152|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 3.7445926| 3.5899390| 3.5244952| 3.536436| 3.527981| 1.8696678|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 3.7252763| 3.5786433| 3.4874807| 3.543891| 3.510697| 1.8486301|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 608.728| 649.4115| 688.6694| 679.0745| 697.0535| 1968.659|
|1  |colProds_X_S w/ direct | 609.826| 648.2205| 693.3424| 679.1255| 701.3460| 1941.492|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.001804| 0.998166| 1.006785| 1.000075| 1.006158| 0.9862003|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 1.047225| 1.067135| 1.272258| 1.076977| 1.120418| 3.869505|
|3  |colProds(X,rows,cols) w/ direct     | 1.218505| 1.243572| 1.514625| 1.282800| 1.344002| 4.440297|
|5  |colProds(X[rows,cols]) w/ direct    | 1.228484| 1.255200| 1.554219| 1.286326| 1.359228| 3.990994|
|2  |colProds_X_S w/ expSumLog           | 4.516479| 4.562648| 4.951726| 4.632307| 4.713862| 7.978352|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.693089| 4.774676| 5.118222| 4.848291| 4.943318| 7.521834|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.697618| 4.759486| 5.197249| 4.851177| 4.963459| 7.605316|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.163556| 1.165337| 1.190501| 1.191111| 1.199553| 1.147510|
|5  |colProds(X[rows,cols]) w/ direct    | 1.173085| 1.176234| 1.221622| 1.194385| 1.213143| 1.031397|
|2  |colProds_X_S w/ expSumLog           | 4.312807| 4.275605| 3.892077| 4.301210| 4.207233| 2.061853|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.481452| 4.474295| 4.022944| 4.501757| 4.412028| 1.943875|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.485777| 4.460059| 4.085059| 4.504437| 4.430004| 1.965449|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 0.995347| 1.045678| 1.198402| 1.110837| 1.146690|  3.717241|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.179943| 1.232394| 1.665458| 1.277537| 1.326764|  4.273388|
|3  |rowProds(X,cols,rows) w/ direct     | 1.173390| 1.225404| 2.082634| 1.278350| 1.316243| 55.692230|
|2  |rowProds_X_S w/ expSumLog           | 4.475284| 4.583915| 4.798934| 4.628782| 4.713149|  8.084435|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.661554| 4.742453| 5.179648| 4.811912| 4.947201|  7.773987|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.659721| 4.771181| 5.225645| 4.830193| 4.977882|  7.640806|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.185459| 1.178560| 1.389732| 1.150066| 1.157038|  1.149613|
|3  |rowProds(X,cols,rows) w/ direct     | 1.178875| 1.171876| 1.737842| 1.150798| 1.147863| 14.982141|
|2  |rowProds_X_S w/ expSumLog           | 4.496205| 4.383680| 4.004445| 4.166930| 4.110221|  2.174848|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.683346| 4.535292| 4.322130| 4.331787| 4.314332|  2.091333|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.681504| 4.562766| 4.360512| 4.348244| 4.341088|  2.055505|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 1047.225| 1067.135| 1272.258| 1076.977| 1120.418| 3869.505|
|2  |rowProds_X_S w/ direct |  995.347| 1045.678| 1198.402| 1110.838| 1146.690| 3717.241|


|   |expr                   |       min|        lq|      mean|  median|       uq|       max|
|:--|:----------------------|---------:|---------:|---------:|-------:|--------:|---------:|
|1  |colProds_X_S w/ direct | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 0.9504615| 0.9798924| 0.9419487| 1.03144| 1.023448| 0.9606503|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X,rows,cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X,rows,cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows,cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows,cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X,cols,rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X,cols,rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols,rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols,rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colProds_X_S w/ direct              | 0.451681| 0.4616540| 0.5447558| 0.4666585| 0.4803495|  2.017120|
|5  |colProds(X[rows,cols]) w/ direct    | 0.638983| 0.6491330| 1.3741836| 0.6639815| 0.6985670| 55.091004|
|3  |colProds(X,rows,cols) w/ direct     | 0.638457| 0.6515975| 0.9057539| 0.6676870| 0.7108930|  2.355943|
|2  |colProds_X_S w/ expSumLog           | 2.453106| 2.4721095| 2.6154506| 2.5081635| 2.5531530|  4.203988|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.646038| 2.6649755| 2.8647797| 2.7193445| 2.7853960|  4.282472|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.641654| 2.6669885| 2.9871628| 2.7301060| 2.8847670|  4.365268|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |colProds(X[rows,cols]) w/ direct    | 1.414678| 1.406103| 2.522568| 1.422842| 1.454289| 27.311714|
|3  |colProds(X,rows,cols) w/ direct     | 1.413513| 1.411441| 1.662679| 1.430783| 1.479950|  1.167974|
|2  |colProds_X_S w/ expSumLog           | 5.431059| 5.354897| 4.801144| 5.374730| 5.315199|  2.084154|
|6  |colProds(X[rows,cols]) w/ expSumLog | 5.858201| 5.772668| 5.258833| 5.827269| 5.798686|  2.123063|
|4  |colProds(X,rows,cols) w/ expSumLog  | 5.848495| 5.777029| 5.483490| 5.850329| 6.005559|  2.164109|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowProds_X_S w/ direct              | 0.323240| 0.3388895| 0.4751792| 0.3591260| 0.4249805|  1.963999|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.500201| 0.5152910| 0.7054636| 0.5305455| 0.5839620|  2.272186|
|3  |rowProds(X,cols,rows) w/ direct     | 0.501739| 0.5202515| 0.7950382| 0.5430940| 0.6043115|  2.114238|
|2  |rowProds_X_S w/ expSumLog           | 2.348864| 2.4180455| 2.5959396| 2.4773860| 2.5500310|  4.162713|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.522667| 2.5629845| 2.7917003| 2.6183470| 2.6896920|  4.841375|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.526168| 2.5685870| 3.3997285| 2.6226825| 2.7005475| 56.164806|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.547460| 1.520528| 1.484626| 1.477324| 1.374091|  1.156918|
|3  |rowProds(X,cols,rows) w/ direct     | 1.552218| 1.535166| 1.673133| 1.512266| 1.421975|  1.076496|
|2  |rowProds_X_S w/ expSumLog           | 7.266625| 7.135203| 5.463075| 6.898376| 6.000348|  2.119509|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 7.804316| 7.562891| 5.875047| 7.290887| 6.328977|  2.465060|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 7.815147| 7.579423| 7.154623| 7.302959| 6.354521| 28.597166|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 323.240| 338.8895| 475.1792| 359.1260| 424.9805| 1963.999|
|1  |colProds_X_S w/ direct | 451.681| 461.6540| 544.7558| 466.6585| 480.3495| 2017.120|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds_X_S w/ direct | 1.397355| 1.362255| 1.146422| 1.299428| 1.130286| 1.027047|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x100,benchmark.png)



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
Total processing time was 13.07 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowProds_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:18:30 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



