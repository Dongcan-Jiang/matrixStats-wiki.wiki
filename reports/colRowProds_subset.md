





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
|1  |colProds_X_S w/ direct              | 0.009558| 0.0106260| 0.0113106| 0.0113505| 0.0118100| 0.015709|
|3  |colProds(X,rows,cols) w/ direct     | 0.010844| 0.0117055| 0.0123944| 0.0123910| 0.0129775| 0.016029|
|5  |colProds(X[rows,cols]) w/ direct    | 0.010757| 0.0121420| 0.0127975| 0.0128600| 0.0132785| 0.015720|
|2  |colProds_X_S w/ expSumLog           | 0.026643| 0.0276950| 0.0286695| 0.0280230| 0.0286435| 0.067195|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.028231| 0.0289885| 0.0295863| 0.0294155| 0.0300230| 0.035467|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.028473| 0.0293595| 0.0299224| 0.0298360| 0.0302190| 0.033863|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.134547| 1.101590| 1.095819| 1.091670| 1.098857| 1.020371|
|5  |colProds(X[rows,cols]) w/ direct    | 1.125445| 1.142669| 1.131458| 1.132990| 1.124344| 1.000700|
|2  |colProds_X_S w/ expSumLog           | 2.787508| 2.606343| 2.534742| 2.468878| 2.425360| 4.277484|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.953651| 2.728073| 2.615796| 2.591560| 2.542168| 2.257750|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.978970| 2.762987| 2.645517| 2.628607| 2.558764| 2.155643|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.010683| 0.0115605| 0.0122088| 0.0123335| 0.0126665| 0.017235|
|3  |rowProds(X,cols,rows) w/ direct     | 0.011639| 0.0127120| 0.0134068| 0.0134195| 0.0139480| 0.017041|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.011783| 0.0130330| 0.0136948| 0.0137145| 0.0141625| 0.019773|
|2  |rowProds_X_S w/ expSumLog           | 0.029252| 0.0300170| 0.0309958| 0.0304110| 0.0309620| 0.065879|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.030205| 0.0315950| 0.0321369| 0.0319790| 0.0324030| 0.041552|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.031017| 0.0317725| 0.0324144| 0.0322285| 0.0326025| 0.039074|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.089488| 1.099606| 1.098124| 1.088053| 1.101172| 0.9887438|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.102967| 1.127373| 1.121716| 1.111971| 1.118107| 1.1472585|
|2  |rowProds_X_S w/ expSumLog           | 2.738182| 2.596514| 2.538808| 2.465723| 2.444401| 3.8223963|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.827389| 2.733013| 2.632272| 2.592857| 2.558165| 2.4109080|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.903398| 2.748367| 2.655005| 2.613086| 2.573915| 2.2671308|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colProds_X_S w/ direct |  9.558| 10.6260| 11.31062| 11.3505| 11.8100| 15.709|
|2  |rowProds_X_S w/ direct | 10.683| 11.5605| 12.20880| 12.3335| 12.6665| 17.235|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowProds_X_S w/ direct | 1.117702| 1.087945| 1.07941| 1.086604| 1.072523| 1.097142|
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
|1  |colProds_X_S w/ direct              | 0.109700| 0.1138235| 0.1813567| 0.1171625| 0.1222255| 3.335773|
|3  |colProds(X,rows,cols) w/ direct     | 0.126951| 0.1305170| 0.1350099| 0.1336795| 0.1387650| 0.168315|
|5  |colProds(X[rows,cols]) w/ direct    | 0.127134| 0.1314750| 0.2010278| 0.1345915| 0.1402875| 3.506512|
|2  |colProds_X_S w/ expSumLog           | 0.453283| 0.4636420| 0.4822944| 0.4749500| 0.5003615| 0.635911|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.471526| 0.4814265| 0.4979209| 0.4918965| 0.5137095| 0.577833|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.471787| 0.4857885| 0.4990018| 0.4929090| 0.5064670| 0.674078|


|   |expr                                |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.157256| 1.146661| 0.7444438| 1.140975| 1.135320| 0.0504576|
|5  |colProds(X[rows,cols]) w/ direct    | 1.158924| 1.155078| 1.1084663| 1.148759| 1.147776| 1.0511842|
|2  |colProds_X_S w/ expSumLog           | 4.132024| 4.073342| 2.6593691| 4.053771| 4.093757| 0.1906338|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.298323| 4.229588| 2.7455334| 4.198412| 4.202965| 0.1732231|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.300702| 4.267910| 2.7514934| 4.207054| 4.143710| 0.2020755|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.095415| 0.0999065| 0.1365947| 0.1049940| 0.1083695| 3.227260|
|3  |rowProds(X,cols,rows) w/ direct     | 0.111869| 0.1215745| 0.1244699| 0.1241095| 0.1279820| 0.150547|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.112465| 0.1199140| 0.1562299| 0.1247285| 0.1283395| 3.351781|
|2  |rowProds_X_S w/ expSumLog           | 0.448987| 0.4753555| 0.4846449| 0.4901285| 0.4950470| 0.552760|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.462264| 0.4934290| 0.5330835| 0.5063060| 0.5099890| 3.652236|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.461662| 0.4864165| 0.5324844| 0.5072795| 0.5119275| 3.688319|


|   |expr                                |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.172447| 1.216883| 0.9112349| 1.182063| 1.180978| 0.0466486|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.178693| 1.200262| 1.1437473| 1.187958| 1.184277| 1.0385841|
|2  |rowProds_X_S w/ expSumLog           | 4.705623| 4.758004| 3.5480495| 4.668157| 4.568140| 0.1712784|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.844773| 4.938908| 3.9026644| 4.822237| 4.706020| 1.1316832|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.838464| 4.868717| 3.8982783| 4.831509| 4.723908| 1.1428639|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct |  95.415|  99.9065| 136.5948| 104.9940| 108.3695| 3227.260|
|1  |colProds_X_S w/ direct | 109.700| 113.8235| 181.3567| 117.1625| 122.2255| 3335.773|


|   |expr                   |      min|     lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds_X_S w/ direct | 1.149714| 1.1393| 1.327699| 1.115897| 1.127859| 1.033624|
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



|   |expr                                |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct              | 0.049412| 0.051794| 0.0539057| 0.0531190| 0.0555620| 0.069955|
|3  |colProds(X,rows,cols) w/ direct     | 0.071624| 0.074474| 0.0765730| 0.0761545| 0.0787835| 0.083290|
|5  |colProds(X[rows,cols]) w/ direct    | 0.071708| 0.073981| 0.1097777| 0.0763245| 0.0786100| 1.767792|
|2  |colProds_X_S w/ expSumLog           | 0.248244| 0.256332| 0.2629103| 0.2629290| 0.2727890| 0.283734|
|4  |colProds(X,rows,cols) w/ expSumLog  | 0.270406| 0.273297| 0.2842080| 0.2809450| 0.2915285| 0.319069|
|6  |colProds(X[rows,cols]) w/ expSumLog | 0.270095| 0.274010| 0.3015979| 0.2815940| 0.2964750| 1.948148|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.449526| 1.437889| 1.420499| 1.433658| 1.417938|  1.190622|
|5  |colProds(X[rows,cols]) w/ direct    | 1.451226| 1.428370| 2.036476| 1.436859| 1.414816| 25.270417|
|2  |colProds_X_S w/ expSumLog           | 5.023962| 4.949067| 4.877223| 4.949811| 4.909632|  4.055950|
|4  |colProds(X,rows,cols) w/ expSumLog  | 5.472476| 5.276615| 5.272316| 5.288974| 5.246904|  4.561061|
|6  |colProds(X[rows,cols]) w/ expSumLog | 5.466182| 5.290381| 5.594913| 5.301192| 5.335931| 27.848588|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.033665| 0.0352905| 0.0534414| 0.0364460| 0.0371685| 1.735531|
|3  |rowProds(X,cols,rows) w/ direct     | 0.053177| 0.0549530| 0.0567602| 0.0557365| 0.0569860| 0.088099|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.053153| 0.0549840| 0.0563748| 0.0559180| 0.0572080| 0.073669|
|2  |rowProds_X_S w/ expSumLog           | 0.233400| 0.2354775| 0.2388178| 0.2362130| 0.2375490| 0.310405|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 0.253448| 0.2553590| 0.3019042| 0.2563060| 0.2581935| 4.603336|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 0.253461| 0.2554120| 0.2920176| 0.2565450| 0.2583640| 1.971491|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.579593| 1.557161| 1.062102| 1.529290| 1.533180| 0.0507620|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.578880| 1.558040| 1.054891| 1.534270| 1.539153| 0.0424475|
|2  |rowProds_X_S w/ expSumLog           | 6.933016| 6.672546| 4.468781| 6.481178| 6.391138| 0.1788530|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 7.528531| 7.235913| 5.649260| 7.032486| 6.946568| 2.6524078|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 7.528917| 7.237415| 5.464260| 7.039044| 6.951155| 1.1359584|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean| median|      uq|      max|
|:--|:----------------------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowProds_X_S w/ direct | 33.665| 35.2905| 53.44137| 36.446| 37.1685| 1735.531|
|1  |colProds_X_S w/ direct | 49.412| 51.7940| 53.90573| 53.119| 55.5620|   69.955|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.467756| 1.467647| 1.008689| 1.457471| 1.494868| 0.0403075|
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



|   |expr                                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colProds_X_S w/ direct              | 0.620443| 0.6617015| 0.7057688| 0.6862345| 0.720394| 2.011929|
|3  |colProds(X,rows,cols) w/ direct     | 0.633019| 0.6773525| 0.7286655| 0.6969845| 0.722868| 2.112889|
|5  |colProds(X[rows,cols]) w/ direct    | 0.641479| 0.6872600| 0.7117691| 0.7031505| 0.732488| 0.971547|
|2  |colProds_X_S w/ expSumLog           | 2.334668| 2.3959045| 2.4774361| 2.4266125| 2.486658| 3.864308|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.339093| 2.4016350| 2.4958260| 2.4327035| 2.493956| 3.803778|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.379608| 2.4260065| 2.5713507| 2.4617890| 2.593239| 4.063605|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.020269| 1.023653| 1.032442| 1.015665| 1.003434| 1.0501807|
|5  |colProds(X[rows,cols]) w/ direct    | 1.033905| 1.038625| 1.008502| 1.024650| 1.016788| 0.4828933|
|2  |colProds_X_S w/ expSumLog           | 3.762905| 3.620824| 3.510266| 3.536127| 3.451802| 1.9206980|
|4  |colProds(X,rows,cols) w/ expSumLog  | 3.770037| 3.629484| 3.536322| 3.545003| 3.461933| 1.8906124|
|6  |colProds(X[rows,cols]) w/ expSumLog | 3.835337| 3.666316| 3.643333| 3.587387| 3.599750| 2.0197557|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.625289| 0.665352| 0.6993223| 0.6846005| 0.700180| 2.071005|
|3  |rowProds(X,cols,rows) w/ direct     | 0.641450| 0.679006| 0.7123231| 0.6922210| 0.721137| 2.118936|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.639914| 0.688806| 0.7466773| 0.6997605| 0.727731| 2.075031|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.363963| 2.396301| 2.4770262| 2.4306570| 2.481011| 4.127340|
|2  |rowProds_X_S w/ expSumLog           | 2.365506| 2.402798| 2.5208360| 2.4344125| 2.512369| 4.249464|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.373006| 2.422414| 2.5116926| 2.4552455| 2.528888| 4.315011|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.025846| 1.020522| 1.018591| 1.011131| 1.029931| 1.023144|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.023389| 1.035251| 1.067716| 1.022144| 1.039349| 1.001944|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 3.780593| 3.601553| 3.542038| 3.550475| 3.543390| 1.992916|
|2  |rowProds_X_S w/ expSumLog           | 3.783060| 3.611318| 3.604684| 3.555961| 3.588176| 2.051885|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 3.795055| 3.640800| 3.591610| 3.586392| 3.611768| 2.083535|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 10x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowProds_X_S w/ direct | 625.289| 665.3520| 699.3223| 684.6005| 700.180| 2071.005|
|1  |colProds_X_S w/ direct | 620.443| 661.7015| 705.7688| 686.2345| 720.394| 2011.929|


|   |expr                   |     min|        lq|     mean|   median|      uq|       max|
|:--|:----------------------|-------:|---------:|--------:|--------:|-------:|---------:|
|2  |rowProds_X_S w/ direct | 1.00000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colProds_X_S w/ direct | 0.99225| 0.9945134| 1.009218| 1.002387| 1.02887| 0.9714747|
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



|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.054275| 1.075228| 1.403585| 1.098997| 1.158165|  6.415573|
|3  |colProds(X,rows,cols) w/ direct     | 1.238468| 1.262277| 1.466916| 1.293117| 1.377355|  4.147067|
|5  |colProds(X[rows,cols]) w/ direct    | 1.230148| 1.270198| 2.184977| 1.303708| 1.413609| 57.377315|
|2  |colProds_X_S w/ expSumLog           | 4.533727| 4.590300| 4.866583| 4.625851| 4.763126|  7.999778|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.721363| 4.781580| 5.165215| 4.839456| 5.019624|  8.449634|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.733672| 4.796195| 5.177576| 4.848400| 4.963507|  8.426446|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.174711| 1.173962| 1.045121| 1.176634| 1.189256| 0.6464063|
|5  |colProds(X[rows,cols]) w/ direct    | 1.166819| 1.181328| 1.556712| 1.186271| 1.220559| 8.9434436|
|2  |colProds_X_S w/ expSumLog           | 4.300327| 4.269139| 3.467253| 4.209157| 4.112647| 1.2469312|
|4  |colProds(X,rows,cols) w/ expSumLog  | 4.478303| 4.447037| 3.680016| 4.403521| 4.334117| 1.3170506|
|6  |colProds(X[rows,cols]) w/ expSumLog | 4.489978| 4.460629| 3.688823| 4.411658| 4.285663| 1.3134362|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.039502| 1.179078| 1.133914| 1.148658| 3.673928|
|3  |rowProds(X,cols,rows) w/ direct     | 1.173677| 1.208209| 1.567966| 1.235959| 1.297885| 4.196256|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.191044| 1.225863| 1.520252| 1.254757| 1.302779| 6.033358|
|2  |rowProds_X_S w/ expSumLog           | 4.491740| 4.581537| 4.913147| 4.633946| 4.683770| 8.025458|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.711524| 4.751182| 5.146015| 4.791516| 4.858183| 9.294496|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.711262| 4.742371| 5.226706| 4.796805| 4.989259| 7.780717|


|   |expr                                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.173677| 1.162295| 1.329825| 1.089993| 1.129914| 1.142171|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.191044| 1.179278| 1.289357| 1.106572| 1.134175| 1.642209|
|2  |rowProds_X_S w/ expSumLog           | 4.491740| 4.407433| 4.166942| 4.086680| 4.077604| 2.184435|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 4.711524| 4.570631| 4.364442| 4.225641| 4.229444| 2.529853|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 4.711262| 4.562155| 4.432877| 4.230305| 4.343557| 2.117820|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 100x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 1.054275| 1.075228| 1.403585| 1.098997| 1.158165| 6.415573|
|2  |rowProds_X_S w/ direct | 1.000000| 1.039502| 1.179078| 1.133914| 1.148658| 3.673928|


|   |expr                   |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colProds_X_S w/ direct | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 0.9485191| 0.9667736| 0.8400472| 1.031772| 0.9917905| 0.5726578|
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
|1  |colProds_X_S w/ direct              | 0.453803| 0.4608950| 0.5220522| 0.4668615| 0.4766000|  2.231582|
|3  |colProds(X,rows,cols) w/ direct     | 0.643642| 0.6511890| 0.7819399| 0.6572215| 0.7051350|  2.364965|
|5  |colProds(X[rows,cols]) w/ direct    | 0.642274| 0.6517865| 0.8302180| 0.6609485| 0.7011365|  2.429466|
|2  |colProds_X_S w/ expSumLog           | 2.459704| 2.4745485| 2.6624362| 2.4875325| 2.5488220|  6.485149|
|4  |colProds(X,rows,cols) w/ expSumLog  | 2.649262| 2.6652080| 3.4761796| 2.6849690| 2.8994070| 58.415077|
|6  |colProds(X[rows,cols]) w/ expSumLog | 2.643417| 2.6656575| 2.8909165| 2.6910655| 2.7526340|  4.424110|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X,rows,cols) w/ direct     | 1.418329| 1.412879| 1.497819| 1.407744| 1.479511|  1.059771|
|5  |colProds(X[rows,cols]) w/ direct    | 1.415315| 1.414176| 1.590297| 1.415727| 1.471121|  1.088674|
|2  |colProds_X_S w/ expSumLog           | 5.420202| 5.369007| 5.099943| 5.328202| 5.347927|  2.906077|
|4  |colProds(X,rows,cols) w/ expSumLog  | 5.837912| 5.782679| 6.658682| 5.751104| 6.083523| 26.176532|
|6  |colProds(X[rows,cols]) w/ expSumLog | 5.825032| 5.783655| 5.537600| 5.764162| 5.775564|  1.982499|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowProds_X_S w/ direct              | 0.321552| 0.334401| 0.5066590| 0.3555175| 0.427066| 4.467325|
|3  |rowProds(X,cols,rows) w/ direct     | 0.505480| 0.517739| 0.7140062| 0.5278140| 0.563927| 2.220805|
|5  |rowProds(X[cols,rows]) w/ direct    | 0.504012| 0.515416| 0.7125466| 0.5286330| 0.549325| 2.207472|
|2  |rowProds_X_S w/ expSumLog           | 2.351929| 2.378093| 2.5269826| 2.4433765| 2.493381| 4.236437|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 2.529609| 2.547436| 2.7945385| 2.5826500| 2.641124| 4.482052|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 2.526655| 2.549516| 2.7562088| 2.5852460| 2.629319| 4.753808|


|   |expr                                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X,cols,rows) w/ direct     | 1.572001| 1.548258| 1.409244| 1.484636| 1.320468| 0.4971219|
|5  |rowProds(X[cols,rows]) w/ direct    | 1.567435| 1.541311| 1.406363| 1.486940| 1.286277| 0.4941373|
|2  |rowProds_X_S w/ expSumLog           | 7.314304| 7.111499| 4.987541| 6.872732| 5.838397| 0.9483163|
|6  |rowProds(X[cols,rows]) w/ expSumLog | 7.866874| 7.617906| 5.515620| 7.264481| 6.184346| 1.0032966|
|4  |rowProds(X,cols,rows) w/ expSumLog  | 7.857687| 7.624126| 5.439968| 7.271783| 6.156704| 1.0641285|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X,rows,cols) w/ direct(), colProds(X,rows,cols) w/ expSumLog(), colProds(X[rows,cols]) w/ direct() and colProds(X[rows,cols]) w/ expSumLog() on 1000x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X,cols,rows) w/ direct(), rowProds(X,cols,rows) w/ expSumLog(), rowProds(X[cols,rows]) w/ direct() and rowProds(X[cols,rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|      lq|     mean|   median|      uq|      max|
|:--|:----------------------|-------:|-------:|--------:|--------:|-------:|--------:|
|2  |rowProds_X_S w/ direct | 321.552| 334.401| 506.6590| 355.5175| 427.066| 4467.325|
|1  |colProds_X_S w/ direct | 453.803| 460.895| 522.0522| 466.8615| 476.600| 2231.582|


|   |expr                   |     min|      lq|     mean|   median|       uq|       max|
|:--|:----------------------|-------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowProds_X_S w/ direct | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.41129| 1.37827| 1.030382| 1.313189| 1.115987| 0.4995343|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 13.15 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:49:13 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



