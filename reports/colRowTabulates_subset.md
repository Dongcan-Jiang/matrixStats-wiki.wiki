





[matrixStats]: Benchmark report

---------------------------------------



# colTabulates() and rowTabulates() benchmarks on subsetted computation

This report benchmark the performance of colTabulates() and rowTabulates() on subsetted computation.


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
> data <- rmatrices(mode = "integer", range = c(-10, 10))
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
Ncells  782012 41.8    1442291 77.1  1442291  77.1
Vcells 1113724  8.5    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780668 41.7    1442291 77.1  1442291  77.1
Vcells 1110257  8.5    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.167721| 0.1719325| 0.1771679| 0.1753640| 0.1787045| 0.289209|
|2  |colTabulates(X,rows,cols)  | 0.170512| 0.1746835| 0.1803463| 0.1785955| 0.1816675| 0.236720|
|3  |colTabulates(X[rows,cols]) | 0.170641| 0.1735745| 0.1784209| 0.1786960| 0.1812185| 0.204913|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colTabulates(X,rows,cols)  | 1.016641| 1.016001| 1.017940| 1.018427| 1.016580| 0.8185084|
|3  |colTabulates(X[rows,cols]) | 1.017410| 1.009550| 1.007073| 1.019000| 1.014068| 0.7085291|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.170922| 0.1759585| 0.1805359| 0.1784005| 0.1809595| 0.298631|
|3  |rowTabulates(X[cols,rows]) | 0.173472| 0.1778030| 0.1824872| 0.1809815| 0.1831890| 0.247019|
|2  |rowTabulates(X,cols,rows)  | 0.173211| 0.1769225| 0.1818904| 0.1810645| 0.1853690| 0.201621|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowTabulates(X[cols,rows]) | 1.014919| 1.010483| 1.010808| 1.014467| 1.012320| 0.8271713|
|2  |rowTabulates(X,cols,rows)  | 1.013392| 1.005479| 1.007503| 1.014933| 1.024367| 0.6751509|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x10 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,10x10,benchmark.png)
![](figures/rowTabulates_X_S,10x10,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colTabulates_X_S | 167.721| 171.9325| 177.1679| 175.3640| 178.7045| 289.209|
|2  |rowTabulates_X_S | 170.922| 175.9585| 180.5359| 178.4005| 180.9595| 298.631|


|   |expr             |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.019085| 1.023416| 1.01901| 1.017315| 1.012619| 1.032579|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780926 41.8    1442291 77.1  1442291  77.1
Vcells 1114281  8.6    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780920 41.8    1442291 77.1  1442291  77.1
Vcells 1119364  8.6    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.406102| 0.4115495| 0.4270829| 0.4215640| 0.4372675| 0.514820|
|2  |colTabulates(X,rows,cols)  | 0.423174| 0.4345590| 0.4493444| 0.4423995| 0.4610810| 0.560102|
|3  |colTabulates(X[rows,cols]) | 0.424632| 0.4343125| 0.4859938| 0.4425310| 0.4616010| 2.299037|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colTabulates(X,rows,cols)  | 1.042039| 1.055909| 1.052124| 1.049424| 1.054460| 1.087957|
|3  |colTabulates(X[rows,cols]) | 1.045629| 1.055311| 1.137938| 1.049736| 1.055649| 4.465710|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.432046| 0.4365270| 0.4491761| 0.4417660| 0.4511480| 0.582187|
|3  |rowTabulates(X[cols,rows]) | 0.449480| 0.4547565| 0.5035395| 0.4580095| 0.4689100| 2.286842|
|2  |rowTabulates(X,cols,rows)  | 0.449814| 0.4544375| 0.4696100| 0.4620240| 0.4706345| 0.684105|


|   |expr                       |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowTabulates(X[cols,rows]) | 1.040352| 1.04176| 1.121029| 1.036769| 1.039371| 3.928020|
|2  |rowTabulates(X,cols,rows)  | 1.041125| 1.04103| 1.045492| 1.045857| 1.043193| 1.175061|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x100 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,100x100,benchmark.png)
![](figures/rowTabulates_X_S,100x100,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|  median|       uq|     max|
|:--|:----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colTabulates_X_S | 406.102| 411.5495| 427.0829| 421.564| 437.2675| 514.820|
|2  |rowTabulates_X_S | 432.046| 436.5270| 449.1761| 441.766| 451.1480| 582.187|


|   |expr             |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.063885| 1.060691| 1.05173| 1.047921| 1.031744| 1.130855|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780951 41.8    1442291 77.1  1442291  77.1
Vcells 1115026  8.6    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780954 41.8    1442291 77.1  1442291  77.1
Vcells 1120124  8.6    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.361908| 0.3661630| 0.3920369| 0.3724395| 0.3781365| 1.954755|
|3  |colTabulates(X[rows,cols]) | 0.384164| 0.3870485| 0.4186182| 0.3908935| 0.4019985| 2.206427|
|2  |colTabulates(X,rows,cols)  | 0.384129| 0.3867200| 0.3978633| 0.3916330| 0.3992770| 0.456333|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colTabulates(X[rows,cols]) | 1.061496| 1.057039| 1.067803| 1.049549| 1.063104| 1.1287486|
|2  |colTabulates(X,rows,cols)  | 1.061400| 1.056142| 1.014862| 1.051535| 1.055907| 0.2334477|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.398842| 0.4014200| 0.4109182| 0.4041535| 0.4110675| 0.514105|
|2  |rowTabulates(X,cols,rows)  | 0.414963| 0.4178925| 0.4593862| 0.4199950| 0.4285100| 2.083064|
|3  |rowTabulates(X[cols,rows]) | 0.415215| 0.4182400| 0.4254958| 0.4206600| 0.4279605| 0.539870|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates(X,cols,rows)  | 1.040420| 1.041036| 1.117951| 1.039197| 1.042432| 4.051826|
|3  |rowTabulates(X[cols,rows]) | 1.041051| 1.041901| 1.035476| 1.040842| 1.041095| 1.050116|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x10 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,1000x10,benchmark.png)
![](figures/rowTabulates_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 361.908| 366.163| 392.0369| 372.4395| 378.1365| 1954.755|
|2  |rowTabulates_X_S | 398.842| 401.420| 410.9182| 404.1535| 411.0675|  514.105|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates_X_S | 1.102054| 1.096288| 1.048162| 1.085152| 1.087088| 0.2630023|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780995 41.8    1442291 77.1  1442291  77.1
Vcells 1115827  8.6    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  780989 41.8    1442291 77.1  1442291  77.1
Vcells 1120910  8.6    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates_X_S           | 0.673645| 0.6777210| 0.7522435| 0.6917650| 0.7204650| 2.533447|
|3  |colTabulates(X[rows,cols]) | 0.687152| 0.6941795| 0.7190238| 0.7037545| 0.7301485| 0.967279|
|2  |colTabulates(X,rows,cols)  | 0.687091| 0.6941095| 0.7815466| 0.7113460| 0.7345525| 2.347141|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colTabulates(X[rows,cols]) | 1.020051| 1.024285| 0.9558392| 1.017332| 1.013441| 0.3818035|
|2  |colTabulates(X,rows,cols)  | 1.019960| 1.024182| 1.0389544| 1.028306| 1.019553| 0.9264615|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates_X_S           | 0.691482| 0.6960225| 0.7616884| 0.6996865| 0.7165605| 2.514909|
|2  |rowTabulates(X,cols,rows)  | 0.711927| 0.7175405| 0.7896176| 0.7271370| 0.7437195| 2.450882|
|3  |rowTabulates(X[cols,rows]) | 0.712963| 0.7175760| 0.7537392| 0.7276510| 0.7406220| 2.280762|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates(X,cols,rows)  | 1.029567| 1.030916| 1.0366674| 1.039233| 1.037902| 0.9745410|
|3  |rowTabulates(X[cols,rows]) | 1.031065| 1.030967| 0.9895637| 1.039967| 1.033579| 0.9068964|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 10x1000 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,10x1000,benchmark.png)
![](figures/rowTabulates_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 673.645| 677.7210| 752.2435| 691.7650| 720.4650| 2533.447|
|2  |rowTabulates_X_S | 691.482| 696.0225| 761.6884| 699.6865| 716.5605| 2514.909|


|   |expr             |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowTabulates_X_S | 1.026478| 1.027005| 1.012556| 1.011451| 0.9945806| 0.9926827|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781032 41.8    1442291 77.1  1442291  77.1
Vcells 1138381  8.7    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781026 41.8    1442291 77.1  1442291  77.1
Vcells 1188464  9.1    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 2.395769| 2.410607| 2.557405| 2.438777| 2.487989| 4.091370|
|3  |colTabulates(X[rows,cols]) | 2.560137| 2.581939| 2.812916| 2.628761| 2.704457| 4.367196|
|2  |colTabulates(X,rows,cols)  | 2.562212| 2.578549| 2.808461| 2.635612| 2.712997| 4.609684|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colTabulates(X[rows,cols]) | 1.068608| 1.071074| 1.099910| 1.077901| 1.087005| 1.067416|
|2  |colTabulates(X,rows,cols)  | 1.069474| 1.069668| 1.098168| 1.080710| 1.090437| 1.126685|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 2.570534| 2.584249| 2.807461| 2.639677| 2.680680| 4.261643|
|3  |rowTabulates(X[cols,rows]) | 2.731959| 2.756882| 2.878347| 2.799856| 2.834960| 4.282871|
|2  |rowTabulates(X,cols,rows)  | 2.728485| 2.757514| 3.005259| 2.815619| 2.862452| 4.433335|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowTabulates(X[cols,rows]) | 1.062798| 1.066802| 1.025249| 1.060682| 1.057552| 1.004981|
|2  |rowTabulates(X,cols,rows)  | 1.061447| 1.067047| 1.070455| 1.066653| 1.067808| 1.040288|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 100x1000 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,100x1000,benchmark.png)
![](figures/rowTabulates_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 2.395769| 2.410607| 2.557405| 2.438777| 2.487989| 4.091370|
|2  |rowTabulates_X_S | 2.570534| 2.584249| 2.807461| 2.639677| 2.680680| 4.261643|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.072947| 1.072032| 1.097777| 1.082377| 1.077449| 1.041618|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781067 41.8    1442291 77.1  1442291  77.1
Vcells 1139077  8.7    3184032 24.3 46932326 358.1
> colStats <- microbenchmark(colTabulates_X_S = colTabulates(X_S, na.rm = FALSE), `colTabulates(X,rows,cols)` = colTabulates(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colTabulates(X[rows,cols])` = colTabulates(X[rows, 
+     cols], na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  781061 41.8    1442291 77.1  1442291  77.1
Vcells 1189160  9.1    3184032 24.3 46932326 358.1
> rowStats <- microbenchmark(rowTabulates_X_S = rowTabulates(X_S, na.rm = FALSE), `rowTabulates(X,cols,rows)` = rowTabulates(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowTabulates(X[cols,rows])` = rowTabulates(X[cols, 
+     rows], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 2.055753| 2.066295| 2.207193| 2.102213| 2.152678| 3.744697|
|2  |colTabulates(X,rows,cols)  | 2.209388| 2.219168| 2.382325| 2.251782| 2.338064| 3.873857|
|3  |colTabulates(X[rows,cols]) | 2.203306| 2.223209| 2.433007| 2.271216| 2.336176| 4.219939|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colTabulates(X,rows,cols)  | 1.074734| 1.073985| 1.079346| 1.071148| 1.086119| 1.034491|
|3  |colTabulates(X[rows,cols]) | 1.071776| 1.075940| 1.102308| 1.080393| 1.085242| 1.126911|
_Table: Benchmarking of rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowTabulates_X_S           | 2.384640| 2.395311| 2.536300| 2.413692| 2.475276|  4.047698|
|2  |rowTabulates(X,cols,rows)  | 2.555217| 2.570115| 2.699627| 2.615014| 2.662018|  4.212235|
|3  |rowTabulates(X[cols,rows]) | 2.559031| 2.574797| 3.333919| 2.629180| 2.698500| 56.722136|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowTabulates(X,cols,rows)  | 1.071532| 1.072978| 1.064396| 1.083408| 1.075443|  1.04065|
|3  |rowTabulates(X[cols,rows]) | 1.073131| 1.074932| 1.314481| 1.089277| 1.090181| 14.01343|
_Figure: Benchmarking of colTabulates_X_S(), colTabulates(X,rows,cols)() and colTabulates(X[rows,cols])() on 1000x100 data  as well as rowTabulates_X_S(), rowTabulates(X,cols,rows)() and rowTabulates(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates_X_S,1000x100,benchmark.png)
![](figures/rowTabulates_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 2.055753| 2.066295| 2.207193| 2.102213| 2.152678| 3.744697|
|2  |rowTabulates_X_S | 2.384640| 2.395311| 2.536300| 2.413692| 2.475276| 4.047698|


|   |expr             |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colTabulates_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates_X_S | 1.159984| 1.15923| 1.149107| 1.148167| 1.149859| 1.080915|
_Figure: Benchmarking of colTabulates_X_S() and rowTabulates_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_X_S_vs_rowTabulates_X_S,1000x100,benchmark.png)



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
Total processing time was 8.47 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowTabulates_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:22:48 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



