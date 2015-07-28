





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks  on subsetted computation

This report benchmark the performance of colAnyMissings() and rowAnyMissings() on subsetted computation.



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605699 32.4    1168576 62.5  1168576  62.5
Vcells 938910  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604823 32.4    1168576 62.5  1168576  62.5
Vcells 936873  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.003696| 0.003952| 0.0044664| 0.0041800| 0.0043825| 0.029874|
|2  |colAnyMissings(X,rows,cols)  | 0.004054| 0.004283| 0.0045341| 0.0044845| 0.0047275| 0.006308|
|3  |colAnyMissings(X[rows,cols]) | 0.005261| 0.005599| 0.0058226| 0.0058065| 0.0059550| 0.009068|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.096861| 1.083755| 1.015149| 1.072847| 1.078722| 0.2111535|
|3  |colAnyMissings(X[rows,cols]) | 1.423431| 1.416751| 1.303657| 1.389115| 1.358813| 0.3035415|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.003826| 0.0040345| 0.0044192| 0.0041720| 0.0043895| 0.025530|
|2  |rowAnyMissings(X,cols,rows)  | 0.004055| 0.0044195| 0.0046180| 0.0045475| 0.0047820| 0.006514|
|3  |rowAnyMissings(X[cols,rows]) | 0.005288| 0.0055860| 0.0058059| 0.0057590| 0.0059135| 0.009979|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.059854| 1.095427| 1.044997| 1.090005| 1.089418| 0.2551508|
|3  |rowAnyMissings(X[cols,rows]) | 1.382122| 1.384558| 1.313802| 1.380393| 1.347192| 0.3908735|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|     uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnyMissings_X_S | 3.826| 4.0345| 4.41915|  4.172| 4.3895| 25.530|
|1  |colAnyMissings_X_S | 3.696| 3.9520| 4.46639|  4.180| 4.3825| 29.874|


|   |expr               |      min|        lq|    mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|-------:|--------:|---------:|--------:|
|2  |rowAnyMissings_X_S | 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|1  |colAnyMissings_X_S | 0.966022| 0.9795514| 1.01069| 1.001918| 0.9984053| 1.170153|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604890 32.4    1168576 62.5  1168576  62.5
Vcells 940507  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604884 32.4    1168576 62.5  1168576  62.5
Vcells 945590  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.007444| 0.0077340| 0.0079580| 0.0079500| 0.0081290| 0.009957|
|2  |colAnyMissings(X,rows,cols)  | 0.010901| 0.0113470| 0.0119161| 0.0115295| 0.0117115| 0.036685|
|3  |colAnyMissings(X[rows,cols]) | 0.023342| 0.0238345| 0.0241528| 0.0240390| 0.0242850| 0.032448|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.464401| 1.467158| 1.497363| 1.450252| 1.440706| 3.684343|
|3  |colAnyMissings(X[rows,cols]) | 3.135680| 3.081782| 3.035026| 3.023774| 2.987452| 3.258813|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.008944| 0.009320| 0.0094962| 0.0094925| 0.0096190| 0.010554|
|2  |rowAnyMissings(X,cols,rows)  | 0.013666| 0.014090| 0.0142931| 0.0142450| 0.0144350| 0.017058|
|3  |rowAnyMissings(X[cols,rows]) | 0.025187| 0.025526| 0.0261328| 0.0257305| 0.0259305| 0.056987|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.527952| 1.511803| 1.505145| 1.500658| 1.500676| 1.616259|
|3  |rowAnyMissings(X[cols,rows]) | 2.816078| 2.738841| 2.751924| 2.710614| 2.695758| 5.399564|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 7.444| 7.734| 7.95803| 7.9500| 8.129|  9.957|
|2  |rowAnyMissings_X_S | 8.944| 9.320| 9.49619| 9.4925| 9.619| 10.554|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.201505| 1.205069| 1.193284| 1.194025| 1.183294| 1.059958|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604924 32.4    1168576 62.5  1168576  62.5
Vcells 941289  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604918 32.4    1168576 62.5  1168576  62.5
Vcells 946372  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.007404| 0.0077560| 0.0079962| 0.0079685| 0.0082165| 0.009726|
|2  |colAnyMissings(X,rows,cols)  | 0.011912| 0.0123435| 0.0126199| 0.0125620| 0.0127220| 0.018290|
|3  |colAnyMissings(X[rows,cols]) | 0.030172| 0.0307250| 0.0312096| 0.0308825| 0.0311680| 0.057611|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.608860| 1.591478| 1.578237| 1.576457| 1.548348| 1.880526|
|3  |colAnyMissings(X[rows,cols]) | 4.075094| 3.961449| 3.903053| 3.875573| 3.793343| 5.923401|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.009527| 0.0099940| 0.0105146| 0.0101450| 0.0103855| 0.031907|
|2  |rowAnyMissings(X,cols,rows)  | 0.015074| 0.0155615| 0.0159490| 0.0158940| 0.0160485| 0.027068|
|3  |rowAnyMissings(X[cols,rows]) | 0.025725| 0.0267675| 0.0273552| 0.0270495| 0.0273305| 0.046995|


|   |expr                         |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.58224| 1.557084| 1.516836| 1.566683| 1.545279| 0.8483405|
|3  |rowAnyMissings(X[cols,rows]) | 2.70022| 2.678357| 2.601627| 2.666289| 2.631602| 1.4728743|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|     mean|  median|      uq|    max|
|:--|:------------------|-----:|-----:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 7.404| 7.756|  7.99619|  7.9685|  8.2165|  9.726|
|2  |rowAnyMissings_X_S | 9.527| 9.994| 10.51464| 10.1450| 10.3855| 31.907|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.286737| 1.288551| 1.314956| 1.273138| 1.263981| 3.280588|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604959 32.4    1168576 62.5  1168576  62.5
Vcells 942060  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604953 32.4    1168576 62.5  1168576  62.5
Vcells 947143  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.008258| 0.0085615| 0.0087103| 0.0086705| 0.0087820| 0.011444|
|2  |colAnyMissings(X,rows,cols)  | 0.013211| 0.0135435| 0.0138216| 0.0137545| 0.0139830| 0.018905|
|3  |colAnyMissings(X[rows,cols]) | 0.023947| 0.0243745| 0.0249086| 0.0246140| 0.0248845| 0.052820|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.599782| 1.581907| 1.586809| 1.586356| 1.592234| 1.651957|
|3  |colAnyMissings(X[rows,cols]) | 2.899855| 2.846989| 2.859669| 2.838821| 2.833580| 4.615519|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.009360| 0.0098465| 0.0100388| 0.0100150| 0.0101660| 0.012599|
|2  |rowAnyMissings(X,cols,rows)  | 0.014837| 0.0152450| 0.0154880| 0.0154645| 0.0156230| 0.018492|
|3  |rowAnyMissings(X[cols,rows]) | 0.029377| 0.0302030| 0.0307473| 0.0304160| 0.0305975| 0.058266|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.585150| 1.548266| 1.542808| 1.544134| 1.536789| 1.467736|
|3  |rowAnyMissings(X[cols,rows]) | 3.138568| 3.067384| 3.062840| 3.037044| 3.009787| 4.624653|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|     mean|  median|     uq|    max|
|:--|:------------------|-----:|------:|--------:|-------:|------:|------:|
|1  |colAnyMissings_X_S | 8.258| 8.5615|  8.71029|  8.6705|  8.782| 11.444|
|2  |rowAnyMissings_X_S | 9.360| 9.8465| 10.03882| 10.0150| 10.166| 12.599|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.133446| 1.15009| 1.152524| 1.155066| 1.157595| 1.100926|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604996 32.4    1168576 62.5  1168576  62.5
Vcells 964629  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604990 32.4    1168576 62.5  1168576  62.5
Vcells 1014712  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.034168| 0.0386975| 0.0389271| 0.0388785| 0.0390710| 0.046992|
|2  |colAnyMissings(X,rows,cols)  | 0.071776| 0.0722875| 0.0733129| 0.0724360| 0.0725985| 0.151580|
|3  |colAnyMissings(X[rows,cols]) | 0.204994| 0.2085595| 0.2259127| 0.2091275| 0.2181025| 1.426083|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnyMissings(X,rows,cols)  | 2.100679| 1.868015| 1.883339| 1.863138| 1.858117|  3.225655|
|3  |colAnyMissings(X[rows,cols]) | 5.999590| 5.389482| 5.803484| 5.379001| 5.582209| 30.347357|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.047963| 0.0484755| 0.0489457| 0.0486665| 0.0488020| 0.074912|
|2  |rowAnyMissings(X,cols,rows)  | 0.091495| 0.0919170| 0.0924465| 0.0920980| 0.0923110| 0.104310|
|3  |rowAnyMissings(X[cols,rows]) | 0.203188| 0.2065595| 0.2204565| 0.2071115| 0.2075155| 1.418854|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.907616| 1.896154| 1.888756| 1.892431| 1.891541|  1.392434|
|3  |rowAnyMissings(X[cols,rows]) | 4.236349| 4.261111| 4.504101| 4.255730| 4.252192| 18.940277|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|     uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings_X_S | 34.168| 38.6975| 38.92708| 38.8785| 39.071| 46.992|
|2  |rowAnyMissings_X_S | 47.963| 48.4755| 48.94573| 48.6665| 48.802| 74.912|


|   |expr               |     min|       lq|    mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.40374| 1.252678| 1.25737| 1.251759| 1.249059| 1.594144|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605022 32.4    1168576 62.5  1168576  62.5
Vcells 965293  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605025 32.4    1168576 62.5  1168576  62.5
Vcells 1015391  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.033263| 0.0338825| 0.0358663| 0.0365185| 0.0368550| 0.058345|
|2  |colAnyMissings(X,rows,cols)  | 0.063739| 0.0643300| 0.0685392| 0.0698055| 0.0702055| 0.098377|
|3  |colAnyMissings(X[rows,cols]) | 0.190322| 0.1932920| 0.2164446| 0.2096485| 0.2107080| 1.442053|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.916213| 1.898620| 1.910963| 1.911511| 1.904911|  1.686126|
|3  |colAnyMissings(X[rows,cols]) | 5.721733| 5.704774| 6.034758| 5.740885| 5.717216| 24.715965|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.051721| 0.0522590| 0.0526062| 0.0524910| 0.0528395| 0.056801|
|2  |rowAnyMissings(X,cols,rows)  | 0.097007| 0.0976055| 0.0991964| 0.0977555| 0.0980125| 0.218911|
|3  |rowAnyMissings(X[cols,rows]) | 0.221113| 0.2223865| 0.2351001| 0.2228980| 0.2234845| 1.413554|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.875582| 1.867726| 1.885641| 1.862329| 1.854910|  3.853999|
|3  |rowAnyMissings(X[cols,rows]) | 4.275111| 4.255468| 4.469057| 4.246404| 4.229497| 24.886076|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on integer+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 33.263| 33.8825| 35.86633| 36.5185| 36.8550| 58.345|
|2  |rowAnyMissings_X_S | 51.721| 52.2590| 52.60619| 52.4910| 52.8395| 56.801|


|   |expr               |      min|      lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings_X_S | 1.554911| 1.54236| 1.466729| 1.437381| 1.433713| 0.9735367|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605081 32.4    1168576 62.5  1168576  62.5
Vcells 1056327  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605066 32.4    1168576 62.5  1168576  62.5
Vcells 1056495  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.003792| 0.0040930| 0.0045212| 0.004274| 0.0045190| 0.025578|
|2  |colAnyMissings(X,rows,cols)  | 0.004162| 0.0044530| 0.0046769| 0.004685| 0.0048625| 0.006132|
|3  |colAnyMissings(X[rows,cols]) | 0.005348| 0.0057665| 0.0059785| 0.005968| 0.0061250| 0.008789|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X,rows,cols)  | 1.097574| 1.087955| 1.034426| 1.096163| 1.076012| 0.2397373|
|3  |colAnyMissings(X[rows,cols]) | 1.410338| 1.408869| 1.322310| 1.396350| 1.355388| 0.3436156|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.003878| 0.0041715| 0.0045749| 0.0043505| 0.0045360| 0.025992|
|2  |rowAnyMissings(X,cols,rows)  | 0.004241| 0.0046150| 0.0047950| 0.0047940| 0.0049720| 0.006425|
|3  |rowAnyMissings(X[cols,rows]) | 0.005541| 0.0057790| 0.0060177| 0.0059740| 0.0061505| 0.010025|


|   |expr                         |      min|       lq|     mean|   median|      uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.093605| 1.106317| 1.048120| 1.101942| 1.09612| 0.2471914|
|3  |rowAnyMissings(X[cols,rows]) | 1.428829| 1.385353| 1.315382| 1.373176| 1.35593| 0.3856956|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 3.792| 4.0930| 4.52123| 4.2740| 4.519| 25.578|
|2  |rowAnyMissings_X_S | 3.878| 4.1715| 4.57486| 4.3505| 4.536| 25.992|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.022679| 1.019179| 1.011862| 1.017899| 1.003762| 1.016186|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605106 32.4    1168576 62.5  1168576  62.5
Vcells 1062187  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605100 32.4    1168576 62.5  1168576  62.5
Vcells 1072270  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.017249| 0.0175385| 0.0176883| 0.0176525| 0.0177805| 0.019771|
|2  |colAnyMissings(X,rows,cols)  | 0.019165| 0.0194685| 0.0199858| 0.0196305| 0.0197855| 0.049280|
|3  |colAnyMissings(X[rows,cols]) | 0.033652| 0.0340880| 0.0345491| 0.0344145| 0.0347155| 0.039302|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.111079| 1.110044| 1.129890| 1.112052| 1.112764| 2.492540|
|3  |colAnyMissings(X[rows,cols]) | 1.950954| 1.943610| 1.953215| 1.949554| 1.952448| 1.987861|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 0.021170| 0.0215135| 0.0217277| 0.021700| 0.021861| 0.024981|
|2  |rowAnyMissings(X,cols,rows)  | 0.024568| 0.0248190| 0.0252667| 0.024985| 0.025132| 0.036118|
|3  |rowAnyMissings(X[cols,rows]) | 0.037702| 0.0382345| 0.0391653| 0.038574| 0.038932| 0.074459|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.160510| 1.153648| 1.162880| 1.151382| 1.149627| 1.445819|
|3  |rowAnyMissings(X[cols,rows]) | 1.780916| 1.777233| 1.802556| 1.777604| 1.780888| 2.980625|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 17.249| 17.5385| 17.68831| 17.6525| 17.7805| 19.771|
|2  |rowAnyMissings_X_S | 21.170| 21.5135| 21.72767| 21.7000| 21.8610| 24.981|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.227318| 1.226644| 1.228363| 1.229288| 1.229493| 1.263517|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605140 32.4    1168576 62.5  1168576  62.5
Vcells 1063515  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605134 32.4    1168576 62.5  1168576  62.5
Vcells 1073598  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.016245| 0.0166265| 0.0167894| 0.0167565| 0.0168985| 0.018526|
|2  |colAnyMissings(X,rows,cols)  | 0.018974| 0.0193650| 0.0195761| 0.0194785| 0.0196505| 0.022997|
|3  |colAnyMissings(X[rows,cols]) | 0.038089| 0.0384735| 0.0391172| 0.0386400| 0.0389910| 0.069871|


|   |expr                         |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.16799| 1.164707| 1.165975| 1.162444| 1.162855| 1.241337|
|3  |colAnyMissings(X[rows,cols]) | 2.34466| 2.313987| 2.329871| 2.305971| 2.307365| 3.771510|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.021250| 0.0216475| 0.0229846| 0.0227425| 0.0229925| 0.058842|
|2  |rowAnyMissings(X,cols,rows)  | 0.025942| 0.0264825| 0.0277705| 0.0277040| 0.0280635| 0.046470|
|3  |rowAnyMissings(X[cols,rows]) | 0.039736| 0.0409095| 0.0422826| 0.0424425| 0.0436305| 0.046685|


|   |expr                         |      min|       lq|     mean|  median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.220800| 1.223351| 1.208224| 1.21816| 1.220550| 0.7897420|
|3  |rowAnyMissings(X[cols,rows]) | 1.869929| 1.889803| 1.839606| 1.86622| 1.897597| 0.7933959|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 16.245| 16.6265| 16.78944| 16.7565| 16.8985| 18.526|
|2  |rowAnyMissings_X_S | 21.250| 21.6475| 22.98459| 22.7425| 22.9925| 58.842|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.308095| 1.301988| 1.368991| 1.357234| 1.360624| 3.176185|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605175 32.4    1168576 62.5  1168576  62.5
Vcells 1063538  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605169 32.4    1168576 62.5  1168576  62.5
Vcells 1073621  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.018870| 0.0193820| 0.0195406| 0.0194890| 0.0196370| 0.022379|
|2  |colAnyMissings(X,rows,cols)  | 0.022243| 0.0225680| 0.0228067| 0.0227450| 0.0229005| 0.026832|
|3  |colAnyMissings(X[rows,cols]) | 0.037228| 0.0379975| 0.0387833| 0.0385535| 0.0388375| 0.071882|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.178749| 1.164379| 1.167143| 1.167069| 1.166191| 1.198981|
|3  |colAnyMissings(X[rows,cols]) | 1.972867| 1.960453| 1.984752| 1.978219| 1.977772| 3.212029|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.021860| 0.0221220| 0.0222844| 0.0222335| 0.0224035| 0.024551|
|2  |rowAnyMissings(X,cols,rows)  | 0.025787| 0.0262510| 0.0264626| 0.0264315| 0.0266175| 0.027942|
|3  |rowAnyMissings(X[cols,rows]) | 0.043493| 0.0439705| 0.0446954| 0.0442130| 0.0445795| 0.075393|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.179643| 1.186647| 1.187495| 1.188814| 1.188096| 1.138121|
|3  |rowAnyMissings(X[cols,rows]) | 1.989616| 1.987637| 2.005680| 1.988576| 1.989845| 3.070873|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|     mean|  median|      uq|    max|
|:--|:------------------|-----:|------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 18.87| 19.382| 19.54063| 19.4890| 19.6370| 22.379|
|2  |rowAnyMissings_X_S | 21.86| 22.122| 22.28440| 22.2335| 22.4035| 24.551|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.158453| 1.141368| 1.140414| 1.140823| 1.140882| 1.097055|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605212 32.4    1168576 62.5  1168576  62.5
Vcells 1108919  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605206 32.4    1168576 62.5  1168576  62.5
Vcells 1209002  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.134272| 0.1347155| 0.1355029| 0.1349450| 0.1351970| 0.160048|
|2  |colAnyMissings(X,rows,cols)  | 0.150229| 0.1507035| 0.1534176| 0.1509515| 0.1511985| 0.306320|
|3  |colAnyMissings(X[rows,cols]) | 0.315607| 0.3208125| 0.3581178| 0.3212700| 0.3219525| 1.515388|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.118841| 1.118680| 1.132209| 1.118615| 1.118357| 1.913926|
|3  |colAnyMissings(X[rows,cols]) | 2.350505| 2.381407| 2.642880| 2.380748| 2.381358| 9.468334|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.171203| 0.1715865| 0.1724149| 0.1717600| 0.1720135| 0.192868|
|2  |rowAnyMissings(X,cols,rows)  | 0.199939| 0.2004355| 0.2013779| 0.2006705| 0.2009465| 0.214737|
|3  |rowAnyMissings(X[cols,rows]) | 0.356003| 0.3583570| 0.3964895| 0.3588135| 0.3591220| 1.598753|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.167847| 1.168131| 1.167985| 1.168319| 1.168202| 1.113388|
|3  |rowAnyMissings(X[cols,rows]) | 2.079420| 2.088492| 2.299625| 2.089040| 2.087755| 8.289364|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colAnyMissings_X_S | 134.272| 134.7155| 135.5029| 134.945| 135.1970| 160.048|
|2  |rowAnyMissings_X_S | 171.203| 171.5865| 172.4149| 171.760| 172.0135| 192.868|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.275046| 1.273695| 1.272407| 1.272815| 1.272317| 1.205064|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605247 32.4    1168576 62.5  1168576  62.5
Vcells 1108942  8.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X,rows,cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows,cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  605241 32.4    1168576 62.5  1168576  62.5
Vcells 1209025  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X,cols,rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols,rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S           | 0.129207| 0.1296755| 0.1306750| 0.1298800| 0.1300775| 0.186396|
|2  |colAnyMissings(X,rows,cols)  | 0.144453| 0.1449645| 0.1460693| 0.1451295| 0.1453280| 0.218240|
|3  |colAnyMissings(X[rows,cols]) | 0.316370| 0.3169705| 0.3431152| 0.3173330| 0.3178890| 1.514797|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X,rows,cols)  | 1.117997| 1.117902| 1.117806| 1.117412| 1.117242| 1.170841|
|3  |colAnyMissings(X[rows,cols]) | 2.448552| 2.444336| 2.625713| 2.443278| 2.443843| 8.126768|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S           | 0.189310| 0.1897735| 0.1911978| 0.1899945| 0.1904190| 0.212237|
|2  |rowAnyMissings(X,cols,rows)  | 0.220762| 0.2211965| 0.2252396| 0.2214525| 0.2252550| 0.370258|
|3  |rowAnyMissings(X[cols,rows]) | 0.388144| 0.3910260| 0.4306999| 0.3914735| 0.3937695| 1.624789|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X,cols,rows)  | 1.166140| 1.165582| 1.178045| 1.165573| 1.182944| 1.744550|
|3  |rowAnyMissings(X[cols,rows]) | 2.050309| 2.060488| 2.252641| 2.060446| 2.067911| 7.655541|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X,rows,cols)() and colAnyMissings(X[rows,cols])() on double+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X,cols,rows)() and rowAnyMissings(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings_X_S | 129.207| 129.6755| 130.6750| 129.8800| 130.0775| 186.396|
|2  |rowAnyMissings_X_S | 189.310| 189.7735| 191.1978| 189.9945| 190.4190| 212.237|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.465168| 1.463449| 1.463154| 1.462846| 1.463889| 1.138635|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 7.97 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnyMissings_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:38:25 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



