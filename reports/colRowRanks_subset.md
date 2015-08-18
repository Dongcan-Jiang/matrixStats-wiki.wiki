





[matrixStats]: Benchmark report

---------------------------------------



# colRanks() and rowRanks() benchmarks on subsetted computation

This report benchmark the performance of colRanks() and rowRanks() on subsetted computation.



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
Ncells  780518 41.7    1442291 77.1  1442291  77.1
Vcells 1112905  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778955 41.7    1442291 77.1  1442291  77.1
Vcells 1108772  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks_X_S           | 0.012872| 0.0134315| 0.0142015| 0.013676| 0.0138765| 0.063058|
|2  |colRanks(X,rows,cols)  | 0.013235| 0.0138775| 0.0141751| 0.014079| 0.0143350| 0.016960|
|3  |colRanks(X[rows,cols]) | 0.014344| 0.0149660| 0.0151915| 0.015124| 0.0153480| 0.018542|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.028201| 1.033205| 0.9981403| 1.029468| 1.033041| 0.2689587|
|3  |colRanks(X[rows,cols]) | 1.114357| 1.114246| 1.0697058| 1.105879| 1.106043| 0.2940468|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.008235| 0.0086110| 0.0090992| 0.0087475| 0.0090205| 0.037973|
|2  |rowRanks(X,cols,rows)  | 0.008588| 0.0089870| 0.0092438| 0.0091940| 0.0093985| 0.011220|
|3  |rowRanks(X[cols,rows]) | 0.009358| 0.0098515| 0.0100724| 0.0100275| 0.0102265| 0.013982|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.042866| 1.043665| 1.015890| 1.051043| 1.041905| 0.2954731|
|3  |rowRanks(X[cols,rows]) | 1.136369| 1.144060| 1.106954| 1.146327| 1.133695| 0.3682090|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,10x10,benchmark.png)
![](figures/rowRanks_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowRanks_X_S |  8.235|  8.6110|  9.09923|  8.7475|  9.0205| 37.973|
|1  |colRanks_X_S | 12.872| 13.4315| 14.20154| 13.6760| 13.8765| 63.058|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.563084| 1.559807| 1.560741| 1.563418| 1.538329| 1.660601|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779022 41.7    1442291 77.1  1442291  77.1
Vcells 1112406  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779016 41.7    1442291 77.1  1442291  77.1
Vcells 1117489  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.156040| 0.1587165| 0.1779876| 0.1627050| 0.1683275| 1.541064|
|2  |colRanks(X,rows,cols)  | 0.159584| 0.1626035| 0.1689452| 0.1652415| 0.1747420| 0.222604|
|3  |colRanks(X[rows,cols]) | 0.173368| 0.1752950| 0.1821009| 0.1780970| 0.1853775| 0.242582|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.022712| 1.024490| 0.9491966| 1.015590| 1.038107| 0.1444483|
|3  |colRanks(X[rows,cols]) | 1.111048| 1.104453| 1.0231103| 1.094601| 1.101291| 0.1574120|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.140963| 0.1427005| 0.1444138| 0.1435290| 0.1455535| 0.159760|
|2  |rowRanks(X,cols,rows)  | 0.144351| 0.1457925| 0.1482194| 0.1466665| 0.1485285| 0.166751|
|3  |rowRanks(X[cols,rows]) | 0.157727| 0.1592435| 0.1627422| 0.1606445| 0.1632355| 0.214261|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.024035| 1.021668| 1.026352| 1.021860| 1.020439| 1.043759|
|3  |rowRanks(X[cols,rows]) | 1.118925| 1.115928| 1.126916| 1.119248| 1.121481| 1.341143|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,100x100,benchmark.png)
![](figures/rowRanks_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks_X_S | 140.963| 142.7005| 144.4138| 143.529| 145.5535|  159.760|
|1  |colRanks_X_S | 156.040| 158.7165| 177.9876| 162.705| 168.3275| 1541.064|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.106957| 1.112235| 1.232483| 1.133604| 1.156465| 9.646119|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779047 41.7    1442291 77.1  1442291  77.1
Vcells 1113157  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779050 41.7    1442291 77.1  1442291  77.1
Vcells 1118255  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks_X_S           | 0.198901| 0.2010740| 0.2046627| 0.202503| 0.2067500| 0.240862|
|2  |colRanks(X,rows,cols)  | 0.203033| 0.2058235| 0.2097854| 0.207249| 0.2103460| 0.255292|
|3  |colRanks(X[rows,cols]) | 0.219758| 0.2221785| 0.2396515| 0.224113| 0.2281385| 1.619124|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(X,rows,cols)  | 1.020774| 1.023621| 1.025030| 1.023437| 1.017393| 1.059910|
|3  |colRanks(X[rows,cols]) | 1.104861| 1.104959| 1.170958| 1.106715| 1.103451| 6.722206|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.185049| 0.186735| 0.1907455| 0.1879965| 0.1912365| 0.255911|
|2  |rowRanks(X,cols,rows)  | 0.189104| 0.191139| 0.1936671| 0.1920050| 0.1953345| 0.211696|
|3  |rowRanks(X[cols,rows]) | 0.201483| 0.202920| 0.2062395| 0.2042640| 0.2078415| 0.240891|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.021913| 1.023584| 1.015317| 1.021322| 1.021429| 0.8272251|
|3  |rowRanks(X[cols,rows]) | 1.088809| 1.086674| 1.081229| 1.086531| 1.086830| 0.9413077|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,1000x10,benchmark.png)
![](figures/rowRanks_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|      lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 185.049| 186.735| 190.7455| 187.9965| 191.2365| 255.911|
|1  |colRanks_X_S | 198.901| 201.074| 204.6627| 202.5030| 206.7500| 240.862|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S | 1.074856| 1.076788| 1.072962| 1.077164| 1.081122| 0.9411944|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779091 41.7    1442291 77.1  1442291  77.1
Vcells 1113891  8.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779085 41.7    1442291 77.1  1442291  77.1
Vcells 1118974  8.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.098571| 0.101156| 0.1028972| 0.1026190| 0.1039120| 0.114511|
|2  |colRanks(X,rows,cols)  | 0.105484| 0.108227| 0.1114159| 0.1101265| 0.1128875| 0.154470|
|3  |colRanks(X[rows,cols]) | 0.114064| 0.117031| 0.1341673| 0.1186550| 0.1212430| 1.501280|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanks(X,rows,cols)  | 1.070132| 1.069902| 1.082788| 1.073159| 1.086376|  1.348953|
|3  |colRanks(X[rows,cols]) | 1.157176| 1.156936| 1.303897| 1.156267| 1.166785| 13.110356|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.085608| 0.0878935| 0.0903795| 0.0892510| 0.0912655| 0.114803|
|2  |rowRanks(X,cols,rows)  | 0.091920| 0.0954945| 0.0977378| 0.0969305| 0.0986350| 0.142988|
|3  |rowRanks(X[cols,rows]) | 0.106715| 0.1082695| 0.1117324| 0.1097390| 0.1120075| 0.177260|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.073731| 1.086480| 1.081416| 1.086044| 1.080748| 1.245507|
|3  |rowRanks(X[cols,rows]) | 1.246554| 1.231826| 1.236258| 1.229555| 1.227271| 1.544036|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,10x1000,benchmark.png)
![](figures/rowRanks_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|       lq|      mean|  median|       uq|     max|
|:--|:------------|------:|--------:|---------:|-------:|--------:|-------:|
|2  |rowRanks_X_S | 85.608|  87.8935|  90.37946|  89.251|  91.2655| 114.803|
|1  |colRanks_X_S | 98.571| 101.1560| 102.89721| 102.619| 103.9120| 114.511|


|   |expr         |      min|       lq|     mean|  median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colRanks_X_S | 1.151423| 1.150893| 1.138502| 1.14978| 1.138568| 0.9974565|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779128 41.7    1442291 77.1  1442291  77.1
Vcells 1136446  8.7    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779122 41.7    1442291 77.1  1442291  77.1
Vcells 1186529  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.509238| 1.525575| 1.612296| 1.552223| 1.579368| 3.089238|
|2  |colRanks(X,rows,cols)  | 1.531781| 1.547103| 1.648844| 1.576871| 1.606374| 2.988570|
|3  |colRanks(X[rows,cols]) | 1.675591| 1.698556| 1.792364| 1.730026| 1.761494| 3.117660|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.014937| 1.014112| 1.022668| 1.015879| 1.017099| 0.9674133|
|3  |colRanks(X[rows,cols]) | 1.110223| 1.113387| 1.111684| 1.114547| 1.115315| 1.0092003|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.435626| 1.446803| 1.513176| 1.473998| 1.506269| 2.834902|
|2  |rowRanks(X,cols,rows)  | 1.463030| 1.471355| 1.533648| 1.505867| 1.532242| 3.134993|
|3  |rowRanks(X[cols,rows]) | 1.590749| 1.611960| 1.721723| 1.645752| 1.690532| 3.074823|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.019089| 1.016970| 1.013529| 1.021621| 1.017244| 1.105856|
|3  |rowRanks(X[cols,rows]) | 1.108053| 1.114153| 1.137821| 1.116523| 1.122331| 1.084631|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,100x1000,benchmark.png)
![](figures/rowRanks_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.435626| 1.446803| 1.513176| 1.473998| 1.506269| 2.834902|
|1  |colRanks_X_S | 1.509238| 1.525575| 1.612296| 1.552223| 1.579368| 3.089238|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.051275| 1.054445| 1.065505| 1.05307| 1.048531| 1.089716|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779163 41.7    1442291 77.1  1442291  77.1
Vcells 1137086  8.7    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779157 41.7    1442291 77.1  1442291  77.1
Vcells 1187169  9.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.935489| 1.945242| 2.043749| 1.957358| 2.003578| 3.408146|
|2  |colRanks(X,rows,cols)  | 1.956362| 1.965690| 2.031365| 2.000666| 2.026728| 3.425187|
|3  |colRanks(X[rows,cols]) | 2.086055| 2.094984| 2.213738| 2.119245| 2.171376| 3.497973|


|   |expr                   |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(X,rows,cols)  | 1.010784| 1.010512| 0.9939406| 1.022126| 1.011555| 1.005000|
|3  |colRanks(X[rows,cols]) | 1.077792| 1.076979| 1.0831752| 1.082707| 1.083749| 1.026357|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.897648| 1.909534| 1.967701| 1.927558| 1.968810| 3.246368|
|2  |rowRanks(X,cols,rows)  | 1.905945| 1.914834| 1.957712| 1.933625| 1.972506| 2.368614|
|3  |rowRanks(X[cols,rows]) | 2.061002| 2.076708| 2.210347| 2.108197| 2.150661| 3.649924|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.004372| 1.002775| 0.9949236| 1.003148| 1.001878| 0.7296197|
|3  |rowRanks(X[cols,rows]) | 1.086082| 1.087547| 1.1233146| 1.093714| 1.092366| 1.1243100|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,1000x100,benchmark.png)
![](figures/rowRanks_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.897648| 1.909534| 1.967701| 1.927558| 1.968810| 3.246368|
|1  |colRanks_X_S | 1.935489| 1.945242| 2.043749| 1.957358| 2.003578| 3.408146|


|   |expr         |      min|       lq|     mean|  median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|-------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|1  |colRanks_X_S | 1.019941| 1.018699| 1.038648| 1.01546| 1.01766| 1.049834|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,integer,1000x100,benchmark.png)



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
Ncells  779213 41.7    1442291 77.1  1442291  77.1
Vcells 1228067  9.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779198 41.7    1442291 77.1  1442291  77.1
Vcells 1228235  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.013144| 0.014136| 0.0152610| 0.0145040| 0.0148205| 0.058074|
|2  |colRanks(X,rows,cols)  | 0.013765| 0.014819| 0.0153354| 0.0150210| 0.0153525| 0.023469|
|3  |colRanks(X[rows,cols]) | 0.014231| 0.015702| 0.0165146| 0.0161175| 0.0164455| 0.024606|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.047246| 1.048316| 1.004874| 1.035645| 1.035896| 0.4041223|
|3  |colRanks(X[rows,cols]) | 1.082699| 1.110781| 1.082137| 1.111245| 1.109645| 0.4237008|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.008387| 0.0088680| 0.0093720| 0.0090710| 0.0093205| 0.038228|
|2  |rowRanks(X,cols,rows)  | 0.008940| 0.0092325| 0.0095167| 0.0094235| 0.0096915| 0.014135|
|3  |rowRanks(X[cols,rows]) | 0.009697| 0.0101685| 0.0104023| 0.0103745| 0.0105635| 0.014692|


|   |expr                   |      min|       lq|     mean|  median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.065935| 1.041103| 1.015442| 1.03886| 1.039805| 0.3697552|
|3  |rowRanks(X[cols,rows]) | 1.156194| 1.146651| 1.109938| 1.14370| 1.133362| 0.3843256|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,10x10,benchmark.png)
![](figures/rowRanks_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean| median|      uq|    max|
|:--|:------------|------:|------:|--------:|------:|-------:|------:|
|2  |rowRanks_X_S |  8.387|  8.868|  9.37196|  9.071|  9.3205| 38.228|
|1  |colRanks_X_S | 13.144| 14.136| 15.26105| 14.504| 14.8205| 58.074|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.567187| 1.594046| 1.628373| 1.598942| 1.590097| 1.519148|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779238 41.7    1442291 77.1  1442291  77.1
Vcells 1233887  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779232 41.7    1442291 77.1  1442291  77.1
Vcells 1243970  9.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(X,rows,cols)  | 0.177103| 0.1790875| 0.1854148| 0.1819615| 0.1865455| 0.321443|
|1  |colRanks_X_S           | 0.180312| 0.1823025| 0.1863140| 0.1838545| 0.1872100| 0.209876|
|3  |colRanks(X[rows,cols]) | 0.197253| 0.1996390| 0.2188563| 0.2011080| 0.2058655| 1.619326|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S           | 1.018119| 1.017952| 1.004850| 1.010403| 1.003562| 0.6529182|
|3  |colRanks(X[rows,cols]) | 1.113776| 1.114757| 1.180361| 1.105223| 1.103567| 5.0376770|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.162088| 0.1643465| 0.1713674| 0.1662800| 0.1769475| 0.240455|
|2  |rowRanks(X,cols,rows)  | 0.162370| 0.1652770| 0.1732620| 0.1678465| 0.1737340| 0.237431|
|3  |rowRanks(X[cols,rows]) | 0.179091| 0.1807840| 0.1872609| 0.1831175| 0.1881310| 0.237605|


|   |expr                   |     min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|-------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowRanks_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.00174| 1.005662| 1.011056| 1.009421| 0.9818392| 0.9874238|
|3  |rowRanks(X[cols,rows]) | 1.10490| 1.100017| 1.092745| 1.101260| 1.0632024| 0.9881475|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,100x100,benchmark.png)
![](figures/rowRanks_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 162.088| 164.3465| 171.3674| 166.2800| 176.9475| 240.455|
|1  |colRanks_X_S | 180.312| 182.3025| 186.3140| 183.8545| 187.2100| 209.876|


|   |expr         |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S | 1.112433| 1.109257| 1.08722| 1.105692| 1.057997| 0.8728286|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779272 41.7    1442291 77.1  1442291  77.1
Vcells 1235178  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779266 41.7    1442291 77.1  1442291  77.1
Vcells 1245261  9.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(X,rows,cols)  | 0.239655| 0.2423400| 0.2592350| 0.2434365| 0.2447135| 1.636664|
|1  |colRanks_X_S           | 0.243009| 0.2447565| 0.2488759| 0.2462000| 0.2507680| 0.313556|
|3  |colRanks(X[rows,cols]) | 0.264795| 0.2667465| 0.2708416| 0.2677500| 0.2699730| 0.344418|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S           | 1.013995| 1.009972| 0.9600394| 1.011352| 1.024741| 0.1915824|
|3  |colRanks(X[rows,cols]) | 1.104901| 1.100712| 1.0447723| 1.099876| 1.103221| 0.2104390|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.224766| 0.226015| 0.2295851| 0.2268570| 0.2320645| 0.273924|
|2  |rowRanks(X,cols,rows)  | 0.225842| 0.227340| 0.2322540| 0.2284185| 0.2325420| 0.298265|
|3  |rowRanks(X[cols,rows]) | 0.243292| 0.245163| 0.2489282| 0.2462390| 0.2525295| 0.298122|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.004787| 1.005862| 1.011625| 1.006883| 1.002058| 1.088860|
|3  |rowRanks(X[cols,rows]) | 1.082423| 1.084720| 1.084252| 1.085437| 1.088187| 1.088338|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,1000x10,benchmark.png)
![](figures/rowRanks_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|  median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowRanks_X_S | 224.766| 226.0150| 229.5851| 226.857| 232.0645| 273.924|
|1  |colRanks_X_S | 243.009| 244.7565| 248.8759| 246.200| 250.7680| 313.556|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.081164| 1.082922| 1.084024| 1.085265| 1.080596| 1.144683|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779307 41.7    1442291 77.1  1442291  77.1
Vcells 1235201  9.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779301 41.7    1442291 77.1  1442291  77.1
Vcells 1245284  9.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.116740| 0.1191965| 0.1211661| 0.1205115| 0.1220960| 0.130943|
|2  |colRanks(X,rows,cols)  | 0.123045| 0.1265465| 0.1289912| 0.1274560| 0.1297300| 0.177498|
|3  |colRanks(X[rows,cols]) | 0.136748| 0.1386560| 0.1563255| 0.1396750| 0.1425815| 1.519169|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanks(X,rows,cols)  | 1.054009| 1.061663| 1.064581| 1.057625| 1.062525|  1.355536|
|3  |colRanks(X[rows,cols]) | 1.171389| 1.163256| 1.290175| 1.159018| 1.167782| 11.601758|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.102087| 0.1048155| 0.1067525| 0.1059020| 0.1072465| 0.146160|
|2  |rowRanks(X,cols,rows)  | 0.109080| 0.1121380| 0.1140700| 0.1130310| 0.1141600| 0.141777|
|3  |rowRanks(X[cols,rows]) | 0.124180| 0.1265710| 0.1289421| 0.1277475| 0.1300185| 0.180265|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.068500| 1.069861| 1.068546| 1.067317| 1.064464| 0.9700123|
|3  |rowRanks(X[cols,rows]) | 1.216414| 1.207560| 1.207861| 1.206280| 1.212333| 1.2333402|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,10x1000,benchmark.png)
![](figures/rowRanks_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 102.087| 104.8155| 106.7525| 105.9020| 107.2465| 146.160|
|1  |colRanks_X_S | 116.740| 119.1965| 121.1661| 120.5115| 122.0960| 130.943|


|   |expr         |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S | 1.143534| 1.137203| 1.13502| 1.137953| 1.138461| 0.8958881|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779344 41.7    1442291 77.1  1442291  77.1
Vcells 1280535  9.8    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779338 41.7    1442291 77.1  1442291  77.1
Vcells 1380618 10.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 1.700209| 1.722184| 1.816384| 1.763557| 1.816739| 3.114163|
|1  |colRanks_X_S           | 1.756351| 1.767767| 1.897527| 1.778402| 1.833236| 3.325846|
|3  |colRanks(X[rows,cols]) | 1.929235| 1.950385| 2.128692| 1.973785| 2.025594| 3.706935|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S           | 1.033021| 1.026468| 1.044673| 1.008418| 1.009081| 1.067974|
|3  |colRanks(X[rows,cols]) | 1.134705| 1.132507| 1.171939| 1.119206| 1.114961| 1.190347|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.637943| 1.646664| 1.706716| 1.680712| 1.722656|  3.011907|
|2  |rowRanks(X,cols,rows)  | 1.661996| 1.672379| 2.291149| 1.687855| 1.726999| 57.385928|
|3  |rowRanks(X[cols,rows]) | 1.826187| 1.850915| 1.973256| 1.873433| 1.932476|  3.358772|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowRanks(X,cols,rows)  | 1.014685| 1.015617| 1.342432| 1.004250| 1.002521| 19.053021|
|3  |rowRanks(X[cols,rows]) | 1.114927| 1.124039| 1.156172| 1.114666| 1.121800|  1.115165|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,100x1000,benchmark.png)
![](figures/rowRanks_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.637943| 1.646664| 1.706716| 1.680712| 1.722656| 3.011907|
|1  |colRanks_X_S | 1.756351| 1.767767| 1.897527| 1.778402| 1.833236| 3.325846|


|   |expr         |      min|       lq|   mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.072291| 1.073544| 1.1118| 1.058124| 1.064192| 1.104233|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779379 41.7    1442291 77.1  1442291  77.1
Vcells 1280558  9.8    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779373 41.7    1442291 77.1  1442291  77.1
Vcells 1380641 10.6    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 2.330384| 2.347744| 2.467327| 2.374033| 2.429598| 4.026611|
|1  |colRanks_X_S           | 2.371721| 2.390185| 2.499486| 2.415229| 2.463103| 4.422546|
|3  |colRanks(X[rows,cols]) | 2.555238| 2.583555| 2.786926| 2.642768| 2.713430| 4.290855|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S           | 1.017738| 1.018077| 1.013034| 1.017353| 1.013790| 1.098330|
|3  |colRanks(X[rows,cols]) | 1.096488| 1.100442| 1.129532| 1.113198| 1.116823| 1.065624|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 2.255076| 2.263469| 2.360712| 2.323076| 2.348351| 4.352069|
|2  |rowRanks(X,cols,rows)  | 2.283855| 2.294872| 2.389390| 2.324590| 2.368098| 3.803461|
|3  |rowRanks(X[cols,rows]) | 2.438660| 2.446153| 2.577342| 2.490977| 2.523194| 3.954453|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.012762| 1.013873| 1.012148| 1.000651| 1.008409| 0.8739432|
|3  |rowRanks(X[cols,rows]) | 1.081409| 1.080709| 1.091765| 1.072275| 1.074454| 0.9086375|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,1000x100,benchmark.png)
![](figures/rowRanks_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 2.255076| 2.263469| 2.360712| 2.323076| 2.348351| 4.352069|
|1  |colRanks_X_S | 2.371721| 2.390185| 2.499486| 2.415229| 2.463103| 4.422546|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.051726| 1.055983| 1.058785| 1.039668| 1.048865| 1.016194|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,1000x100,benchmark.png)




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
Total processing time was 13.71 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanks_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:22:18 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



