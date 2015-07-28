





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
Ncells  780558 41.7    1442291 77.1  1442291  77.1
Vcells 1112898  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  778992 41.7    1442291 77.1  1442291  77.1
Vcells 1108760  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.013655| 0.0141085| 0.0148960| 0.0142960| 0.0145390| 0.065491|
|2  |colRanks(X,rows,cols)  | 0.014077| 0.0145450| 0.0148681| 0.0148400| 0.0150295| 0.019332|
|3  |colRanks(X[rows,cols]) | 0.015090| 0.0155390| 0.0158581| 0.0157555| 0.0160515| 0.019409|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.030904| 1.030939| 0.9981257| 1.038053| 1.033737| 0.2951856|
|3  |colRanks(X[rows,cols]) | 1.105090| 1.101393| 1.0645863| 1.102092| 1.104030| 0.2963613|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.008204| 0.0087875| 0.0093144| 0.0089900| 0.0092315| 0.040279|
|2  |rowRanks(X,cols,rows)  | 0.008656| 0.0091630| 0.0093994| 0.0093640| 0.0095625| 0.012612|
|3  |rowRanks(X[cols,rows]) | 0.009712| 0.0101465| 0.0104485| 0.0103345| 0.0105245| 0.015561|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.055095| 1.042731| 1.009117| 1.041602| 1.035856| 0.3131160|
|3  |rowRanks(X[cols,rows]) | 1.183813| 1.154651| 1.121758| 1.149555| 1.140064| 0.3863303|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,10x10,benchmark.png)
![](figures/rowRanks_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean| median|      uq|    max|
|:--|:------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowRanks_X_S |  8.204|  8.7875|  9.31443|  8.990|  9.2315| 40.279|
|1  |colRanks_X_S | 13.655| 14.1085| 14.89604| 14.296| 14.5390| 65.491|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.664432| 1.605519| 1.599243| 1.590211| 1.574934| 1.625934|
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
Ncells  779059 41.7    1442291 77.1  1442291  77.1
Vcells 1112394  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779053 41.7    1442291 77.1  1442291  77.1
Vcells 1117477  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanks_X_S           | 0.153490| 0.1562925| 0.1589506| 0.1583170| 0.161091| 0.170189|
|2  |colRanks(X,rows,cols)  | 0.157729| 0.1601555| 0.1638512| 0.1630720| 0.164886| 0.222963|
|3  |colRanks(X[rows,cols]) | 0.170473| 0.1726820| 0.1927515| 0.1758305| 0.179050| 1.793989|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanks(X,rows,cols)  | 1.027617| 1.024717| 1.030831| 1.030035| 1.023558|  1.310091|
|3  |colRanks(X[rows,cols]) | 1.110646| 1.104864| 1.212650| 1.110623| 1.111484| 10.541157|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.143482| 0.1452895| 0.1473088| 0.1463695| 0.1479925| 0.181169|
|2  |rowRanks(X,cols,rows)  | 0.144845| 0.1465610| 0.1481113| 0.1474730| 0.1493235| 0.162063|
|3  |rowRanks(X[cols,rows]) | 0.160474| 0.1624960| 0.1645405| 0.1636410| 0.1650640| 0.213261|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.009499| 1.008752| 1.005447| 1.007539| 1.008994| 0.8945405|
|3  |rowRanks(X[cols,rows]) | 1.118426| 1.118429| 1.116977| 1.117999| 1.115354| 1.1771385|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,100x100,benchmark.png)
![](figures/rowRanks_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 143.482| 145.2895| 147.3088| 146.3695| 147.9925| 181.169|
|1  |colRanks_X_S | 153.490| 156.2925| 158.9506| 158.3170| 161.0910| 170.189|


|   |expr         |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks_X_S | 1.069751| 1.075732| 1.07903| 1.081626| 1.088508| 0.9393936|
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
Ncells  779093 41.7    1442291 77.1  1442291  77.1
Vcells 1113160  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779087 41.7    1442291 77.1  1442291  77.1
Vcells 1118243  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.198116| 0.2007745| 0.2079843| 0.2025445| 0.2177605| 0.250194|
|2  |colRanks(X,rows,cols)  | 0.203639| 0.2062985| 0.2317130| 0.2088135| 0.2237855| 1.921812|
|3  |colRanks(X[rows,cols]) | 0.219203| 0.2216055| 0.2290718| 0.2234325| 0.2414220| 0.282864|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(X,rows,cols)  | 1.027878| 1.027513| 1.114089| 1.030951| 1.027668| 7.681287|
|3  |colRanks(X[rows,cols]) | 1.106438| 1.103753| 1.101390| 1.103128| 1.108658| 1.130579|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowRanks_X_S           | 0.187554| 0.1889205| 0.1906428| 0.1897870| 0.191104| 0.232931|
|2  |rowRanks(X,cols,rows)  | 0.190758| 0.1924115| 0.1940658| 0.1932810| 0.194540| 0.221039|
|3  |rowRanks(X[cols,rows]) | 0.203444| 0.2053155| 0.2070672| 0.2062355| 0.207802| 0.225971|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.017083| 1.018479| 1.017955| 1.018410| 1.017980| 0.9489463|
|3  |rowRanks(X[cols,rows]) | 1.084722| 1.086782| 1.086153| 1.086668| 1.087376| 0.9701199|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,1000x10,benchmark.png)
![](figures/rowRanks_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 187.554| 188.9205| 190.6428| 189.7870| 191.1040| 232.931|
|1  |colRanks_X_S | 198.116| 200.7745| 207.9843| 202.5445| 217.7605| 250.194|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.056314| 1.062746| 1.090963| 1.06722| 1.139487| 1.074112|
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
Ncells  779128 41.7    1442291 77.1  1442291  77.1
Vcells 1113879  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779122 41.7    1442291 77.1  1442291  77.1
Vcells 1118962  8.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks_X_S           | 0.097411| 0.0990440| 0.1008532| 0.100070| 0.1011565| 0.138120|
|2  |colRanks(X,rows,cols)  | 0.103125| 0.1057995| 0.1072310| 0.106745| 0.1082260| 0.115925|
|3  |colRanks(X[rows,cols]) | 0.113810| 0.1157830| 0.1327636| 0.116430| 0.1173320| 1.651263|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |colRanks(X,rows,cols)  | 1.058659| 1.068207| 1.063239| 1.066703| 1.069887|  0.8393064|
|3  |colRanks(X[rows,cols]) | 1.168349| 1.169006| 1.316405| 1.163486| 1.159906| 11.9552780|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.086494| 0.0885015| 0.0898773| 0.089608| 0.0905150| 0.104431|
|2  |rowRanks(X,cols,rows)  | 0.092041| 0.0943640| 0.0954503| 0.095261| 0.0960580| 0.102617|
|3  |rowRanks(X[cols,rows]) | 0.107407| 0.1093010| 0.1111507| 0.110627| 0.1116635| 0.161293|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.064132| 1.066242| 1.062006| 1.063086| 1.061238| 0.9826297|
|3  |rowRanks(X[cols,rows]) | 1.241786| 1.235019| 1.236694| 1.234566| 1.233646| 1.5444935|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+10x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,10x1000,benchmark.png)
![](figures/rowRanks_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|      mean|  median|       uq|     max|
|:--|:------------|------:|-------:|---------:|-------:|--------:|-------:|
|2  |rowRanks_X_S | 86.494| 88.5015|  89.87733|  89.608|  90.5150| 104.431|
|1  |colRanks_X_S | 97.411| 99.0440| 100.85317| 100.070| 101.1565| 138.120|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.126217| 1.119122| 1.12212| 1.116753| 1.117566| 1.322596|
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
Ncells  779165 41.7    1442291 77.1  1442291  77.1
Vcells 1136434  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779159 41.7    1442291 77.1  1442291  77.1
Vcells 1186517  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.492526| 1.503055| 1.569737| 1.543468| 1.579883| 3.033358|
|2  |colRanks(X,rows,cols)  | 1.520643| 1.535618| 1.673378| 1.570696| 1.583358| 5.543647|
|3  |colRanks(X[rows,cols]) | 1.668288| 1.676930| 1.784938| 1.719048| 1.747273| 3.354120|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(X,rows,cols)  | 1.018838| 1.021664| 1.066024| 1.017640| 1.002200| 1.827561|
|3  |colRanks(X[rows,cols]) | 1.117761| 1.115681| 1.137093| 1.113757| 1.105951| 1.105745|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.452597| 1.462632| 1.509981| 1.503131| 1.533060| 1.728496|
|2  |rowRanks(X,cols,rows)  | 1.471157| 1.480913| 1.522699| 1.516886| 1.527329| 1.830149|
|3  |rowRanks(X[cols,rows]) | 1.607748| 1.626342| 1.774329| 1.671121| 1.714397| 3.334435|


|   |expr                   |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.012777| 1.012499| 1.008423| 1.009151| 0.9962614| 1.058810|
|3  |rowRanks(X[cols,rows]) | 1.106809| 1.111928| 1.175067| 1.111760| 1.1182837| 1.929096|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+100x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,100x1000,benchmark.png)
![](figures/rowRanks_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.452597| 1.462632| 1.509981| 1.503131| 1.533060| 1.728496|
|1  |colRanks_X_S | 1.492526| 1.503055| 1.569737| 1.543468| 1.579883| 3.033358|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.027488| 1.027637| 1.039575| 1.026835| 1.030542| 1.754912|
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
Ncells  779200 41.7    1442291 77.1  1442291  77.1
Vcells 1137073  8.7    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779194 41.7    1442291 77.1  1442291  77.1
Vcells 1187156  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.915598| 1.927068| 1.978385| 1.930245| 1.943995| 3.407385|
|2  |colRanks(X,rows,cols)  | 1.948093| 1.955851| 2.032845| 1.961857| 1.992219| 3.455846|
|3  |colRanks(X[rows,cols]) | 2.082365| 2.090492| 2.221535| 2.098088| 2.152153| 3.920867|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanks(X,rows,cols)  | 1.016963| 1.014936| 1.027528| 1.016377| 1.024807| 1.014222|
|3  |colRanks(X[rows,cols]) | 1.087057| 1.084804| 1.122903| 1.086954| 1.107078| 1.150697|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.902949| 1.917276| 2.015941| 1.947192| 2.082336| 3.629170|
|2  |rowRanks(X,cols,rows)  | 1.906174| 1.915504| 2.014302| 1.962973| 2.083052| 3.411580|
|3  |rowRanks(X[cols,rows]) | 2.078097| 2.092326| 2.196097| 2.135681| 2.213940| 3.586964|


|   |expr                   |      min|        lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.001695| 0.9990758| 0.9991869| 1.008105| 1.000344| 0.9400441|
|3  |rowRanks(X[cols,rows]) | 1.092040| 1.0913017| 1.0893655| 1.096800| 1.063200| 0.9883703|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on integer+1000x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,integer,1000x100,benchmark.png)
![](figures/rowRanks_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks_X_S | 1.915598| 1.927068| 1.978385| 1.930245| 1.943995| 3.407385|
|2  |rowRanks_X_S | 1.902949| 1.917276| 2.015941| 1.947192| 2.082336| 3.629170|


|   |expr         |       min|        lq|     mean|  median|       uq|     max|
|:--|:------------|---------:|---------:|--------:|-------:|--------:|-------:|
|1  |colRanks_X_S | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |rowRanks_X_S | 0.9933968| 0.9949187| 1.018983| 1.00878| 1.071163| 1.06509|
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
Ncells  779250 41.7    1442291 77.1  1442291  77.1
Vcells 1228055  9.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779235 41.7    1442291 77.1  1442291  77.1
Vcells 1228223  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.012935| 0.0133265| 0.0142674| 0.0136340| 0.0139385| 0.059695|
|2  |colRanks(X,rows,cols)  | 0.013028| 0.0138095| 0.0141014| 0.0140215| 0.0143405| 0.017484|
|3  |colRanks(X[rows,cols]) | 0.014251| 0.0148640| 0.0152796| 0.0151135| 0.0154370| 0.021260|


|   |expr                   |     min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanks(X,rows,cols)  | 1.00719| 1.036244| 0.9883637| 1.028422| 1.028841| 0.2928889|
|3  |colRanks(X[rows,cols]) | 1.10174| 1.115372| 1.0709470| 1.108515| 1.107508| 0.3561437|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.008354| 0.0088965| 0.0094150| 0.0090715| 0.0093235| 0.040821|
|2  |rowRanks(X,cols,rows)  | 0.008793| 0.0093550| 0.0096021| 0.0095225| 0.0097380| 0.013112|
|3  |rowRanks(X[cols,rows]) | 0.009840| 0.0102730| 0.0107270| 0.0104970| 0.0107435| 0.018791|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.052550| 1.051537| 1.019870| 1.049716| 1.044458| 0.3212072|
|3  |rowRanks(X[cols,rows]) | 1.177879| 1.154724| 1.139352| 1.157140| 1.152303| 0.4603268|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,10x10,benchmark.png)
![](figures/rowRanks_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowRanks_X_S |  8.354|  8.8965|  9.41498|  9.0715|  9.3235| 40.821|
|1  |colRanks_X_S | 12.935| 13.3265| 14.26742| 13.6340| 13.9385| 59.695|


|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowRanks_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colRanks_X_S | 1.54836| 1.497949| 1.515396| 1.502949| 1.494986| 1.46236|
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
Ncells  779275 41.7    1442291 77.1  1442291  77.1
Vcells 1233876  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779269 41.7    1442291 77.1  1442291  77.1
Vcells 1243959  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(X,rows,cols)  | 0.181364| 0.1824565| 0.1853654| 0.1833470| 0.1852660| 0.250762|
|1  |colRanks_X_S           | 0.181169| 0.1828550| 0.2005883| 0.1837660| 0.1849635| 1.755874|
|3  |colRanks(X[rows,cols]) | 0.198726| 0.2001750| 0.2023760| 0.2013075| 0.2033885| 0.225774|


|   |expr                   |       min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |colRanks(X,rows,cols)  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colRanks_X_S           | 0.9989248| 1.002184| 1.082124| 1.002285| 0.9983672| 7.0021534|
|3  |colRanks(X[rows,cols]) | 1.0957301| 1.097111| 1.091768| 1.097959| 1.0978188| 0.9003517|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.166397| 0.1675545| 0.1709162| 0.1683455| 0.1702960| 0.233076|
|2  |rowRanks(X,cols,rows)  | 0.167018| 0.1686400| 0.1721283| 0.1697265| 0.1715015| 0.222170|
|3  |rowRanks(X[cols,rows]) | 0.183188| 0.1847595| 0.1888784| 0.1860340| 0.1884545| 0.248166|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.003732| 1.006479| 1.007092| 1.008203| 1.007079| 0.9532084|
|3  |rowRanks(X[cols,rows]) | 1.100909| 1.102683| 1.105094| 1.105073| 1.106629| 1.0647428|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,100x100,benchmark.png)
![](figures/rowRanks_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 166.397| 167.5545| 170.9161| 168.3455| 170.2960|  233.076|
|1  |colRanks_X_S | 181.169| 182.8550| 200.5883| 183.7660| 184.9635| 1755.874|


|   |expr         |      min|       lq|     mean| median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.088776| 1.091317| 1.173606| 1.0916| 1.086129| 7.533483|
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
Ncells  779309 41.7    1442291 77.1  1442291  77.1
Vcells 1235156  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779303 41.7    1442291 77.1  1442291  77.1
Vcells 1245239  9.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colRanks(X,rows,cols)  | 0.242181| 0.2439390| 0.2459632| 0.2449755| 0.2462715| 0.268162|
|1  |colRanks_X_S           | 0.242111| 0.2439450| 0.2617916| 0.2450550| 0.2465865| 1.815837|
|3  |colRanks(X[rows,cols]) | 0.264448| 0.2662445| 0.2685240| 0.2670610| 0.2682415| 0.329890|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S           | 0.999711| 1.000025| 1.064353| 1.000325| 1.001279| 6.771418|
|3  |colRanks(X[rows,cols]) | 1.091944| 1.091439| 1.091724| 1.090154| 1.089211| 1.230189|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.228525| 0.2302755| 0.2372977| 0.231374| 0.2496650| 0.305411|
|2  |rowRanks(X,cols,rows)  | 0.229962| 0.2310750| 0.2373448| 0.232435| 0.2390490| 0.265429|
|3  |rowRanks(X[cols,rows]) | 0.247641| 0.2495305| 0.2722643| 0.250680| 0.2549055| 1.946421|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanks(X,cols,rows)  | 1.006288| 1.003472| 1.000198| 1.004586| 0.957479| 0.8690879|
|3  |rowRanks(X[cols,rows]) | 1.083649| 1.083617| 1.147353| 1.083441| 1.020990| 6.3731202|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x10 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,1000x10,benchmark.png)
![](figures/rowRanks_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks_X_S | 228.525| 230.2755| 237.2977| 231.374| 249.6650|  305.411|
|1  |colRanks_X_S | 242.111| 243.9450| 261.7916| 245.055| 246.5865| 1815.837|


|   |expr         |      min|       lq|    mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|---------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|1  |colRanks_X_S | 1.059451| 1.059362| 1.10322| 1.059129| 0.9876695| 5.945552|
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
Ncells  779344 41.7    1442291 77.1  1442291  77.1
Vcells 1235179  9.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779338 41.7    1442291 77.1  1442291  77.1
Vcells 1245262  9.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks_X_S           | 0.116366| 0.1188580| 0.1210200| 0.1205560| 0.1217965| 0.143849|
|2  |colRanks(X,rows,cols)  | 0.123626| 0.1271990| 0.1286212| 0.1283255| 0.1295230| 0.141055|
|3  |colRanks(X[rows,cols]) | 0.135964| 0.1388005| 0.1560448| 0.1398195| 0.1412920| 1.656357|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |colRanks(X,rows,cols)  | 1.062389| 1.070176| 1.062809| 1.064447| 1.063438|  0.9805769|
|3  |colRanks(X[rows,cols]) | 1.168417| 1.167784| 1.289413| 1.159789| 1.160066| 11.5145535|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowRanks_X_S           | 0.103089| 0.105504| 0.1070438| 0.106508| 0.1078535| 0.122733|
|2  |rowRanks(X,cols,rows)  | 0.113608| 0.117249| 0.1187288| 0.118491| 0.1196585| 0.129853|
|3  |rowRanks(X[cols,rows]) | 0.125171| 0.127340| 0.1298329| 0.128686| 0.1299980| 0.179887|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.102038| 1.111323| 1.109162| 1.112508| 1.109454| 1.058012|
|3  |rowRanks(X[cols,rows]) | 1.214203| 1.206969| 1.212896| 1.208228| 1.205320| 1.465677|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+10x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,10x1000,benchmark.png)
![](figures/rowRanks_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|      lq|     mean|  median|       uq|     max|
|:--|:------------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowRanks_X_S | 103.089| 105.504| 107.0438| 106.508| 107.8535| 122.733|
|1  |colRanks_X_S | 116.366| 118.858| 121.0200| 120.556| 121.7965| 143.849|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.128792| 1.126573| 1.130566| 1.131896| 1.129277| 1.172048|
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
Ncells  779381 41.7    1442291 77.1  1442291  77.1
Vcells 1280511  9.8    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779375 41.7    1442291 77.1  1442291  77.1
Vcells 1380594 10.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.759408| 1.765897| 1.864541| 1.788980| 1.857431|  3.257482|
|2  |colRanks(X,rows,cols)  | 1.748172| 1.752579| 2.429564| 1.800323| 1.908448| 58.282879|
|3  |colRanks(X[rows,cols]) | 1.942789| 1.952560| 2.118398| 1.985723| 2.056639|  3.731635|


|   |expr                   |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------------------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |colRanks_X_S           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanks(X,rows,cols)  | 0.9936138| 0.9924582| 1.303036| 1.006341| 1.027466| 17.892003|
|3  |colRanks(X[rows,cols]) | 1.1042288| 1.1057046| 1.136150| 1.109975| 1.107249|  1.145558|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks_X_S           | 1.679242| 1.684573| 1.727689| 1.689296| 1.741195| 2.178347|
|2  |rowRanks(X,cols,rows)  | 1.685503| 1.692270| 1.769523| 1.694797| 1.729645| 3.278209|
|3  |rowRanks(X[cols,rows]) | 1.869997| 1.880205| 2.008914| 1.888762| 1.937356| 3.685010|


|   |expr                   |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowRanks_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowRanks(X,cols,rows)  | 1.003729| 1.004569| 1.024214| 1.003256| 0.9933669| 1.504907|
|3  |rowRanks(X[cols,rows]) | 1.113596| 1.116132| 1.162775| 1.118076| 1.1126585| 1.691654|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+100x1000 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,100x1000,benchmark.png)
![](figures/rowRanks_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.679242| 1.684573| 1.727689| 1.689296| 1.741195| 2.178347|
|1  |colRanks_X_S | 1.759408| 1.765897| 1.864541| 1.788980| 1.857431| 3.257482|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks_X_S | 1.047739| 1.048276| 1.079211| 1.059009| 1.066757| 1.495392|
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
Ncells  779416 41.7    1442291 77.1  1442291  77.1
Vcells 1280534  9.8    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colRanks_X_S = colRanks(X_S, na.rm = FALSE), `colRanks(X,rows,cols)` = colRanks(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanks(X[rows,cols])` = colRanks(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  779410 41.7    1442291 77.1  1442291  77.1
Vcells 1380617 10.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowRanks_X_S = rowRanks(X_S, na.rm = FALSE), `rowRanks(X,cols,rows)` = rowRanks(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanks(X[cols,rows])` = rowRanks(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colRanks(X,rows,cols)  | 2.353101| 2.359257| 2.433387| 2.365960| 2.422204| 4.093911|
|1  |colRanks_X_S           | 2.369942| 2.379249| 2.522027| 2.384567| 2.417950| 6.433944|
|3  |colRanks(X[rows,cols]) | 2.561549| 2.571083| 2.754382| 2.577489| 2.666438| 4.672992|


|   |expr                   |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |colRanks(X,rows,cols)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colRanks_X_S           | 1.007157| 1.008474| 1.036426| 1.007865| 0.9982442| 1.571589|
|3  |colRanks(X[rows,cols]) | 1.088584| 1.089785| 1.131913| 1.089406| 1.1008317| 1.141449|
_Table: Benchmarking of rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks(X,cols,rows)  | 2.295904| 2.300946| 2.415272| 2.318356| 2.407202| 3.829276|
|1  |rowRanks_X_S           | 2.261166| 2.301906| 2.418604| 2.351632| 2.392542| 4.141822|
|3  |rowRanks(X[cols,rows]) | 2.451237| 2.489752| 2.589318| 2.495544| 2.560961| 4.112101|


|   |expr                   |       min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowRanks(X,cols,rows)  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |rowRanks_X_S           | 0.9848696| 1.000417| 1.001380| 1.014353| 0.9939097| 1.081620|
|3  |rowRanks(X[cols,rows]) | 1.0676566| 1.082056| 1.072061| 1.076429| 1.0638748| 1.073859|
_Figure: Benchmarking of colRanks_X_S(), colRanks(X,rows,cols)() and colRanks(X[rows,cols])() on double+1000x100 data  as well as rowRanks_X_S(), rowRanks(X,cols,rows)() and rowRanks(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks_X_S,double,1000x100,benchmark.png)
![](figures/rowRanks_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks_X_S | 2.261166| 2.301906| 2.418604| 2.351632| 2.392542| 4.141822|
|1  |colRanks_X_S | 2.369942| 2.379249| 2.522027| 2.384567| 2.417950| 6.433944|


|   |expr         |      min|     lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|------:|--------:|--------:|-------:|--------:|
|2  |rowRanks_X_S | 1.000000| 1.0000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colRanks_X_S | 1.048106| 1.0336| 1.042761| 1.014005| 1.01062| 1.553409|
_Figure: Benchmarking of colRanks_X_S() and rowRanks_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_X_S_vs_rowRanks_X_S,double,1000x100,benchmark.png)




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
Total processing time was 14.09 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:53:05 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



