





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks on subsetted computation

This report benchmark the performance of colCumsums() and rowCumsums() on subsetted computation.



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
Ncells 615166 32.9    1168576 62.5  1168576  62.5
Vcells 948667  7.3    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613846 32.8    1168576 62.5  1168576  62.5
Vcells 945312  7.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.002771| 0.0029945| 0.0034528| 0.0032035| 0.0033230| 0.024560|
|2  |colCumsums(X,rows,cols)  | 0.003267| 0.0034525| 0.0037534| 0.0036275| 0.0038095| 0.012268|
|3  |colCummins(X[rows,cols]) | 0.003997| 0.0043265| 0.0046326| 0.0044705| 0.0046665| 0.013246|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.178997| 1.152947| 1.087072| 1.132355| 1.146404| 0.4995114|
|3  |colCummins(X[rows,cols]) | 1.442440| 1.444816| 1.341705| 1.395505| 1.404303| 0.5393322|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.002640| 0.0028000| 0.0031620| 0.0029725| 0.0030910| 0.020558|
|2  |rowCumsums(X,cols,rows)  | 0.002973| 0.0031745| 0.0033629| 0.0033145| 0.0034765| 0.004992|
|3  |rowCumsums(X[cols,rows]) | 0.003777| 0.0040000| 0.0042592| 0.0041710| 0.0044335| 0.007505|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.126136| 1.133750| 1.063532| 1.115055| 1.124717| 0.2428252|
|3  |rowCumsums(X[cols,rows]) | 1.430682| 1.428571| 1.346983| 1.403196| 1.434325| 0.3650647|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCumsums_X_S | 2.640| 2.8000| 3.16203| 2.9725| 3.091| 20.558|
|1  |colCumsums_X_S | 2.771| 2.9945| 3.45277| 3.2035| 3.323| 24.560|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.049621| 1.069464| 1.091947| 1.077712| 1.075057| 1.194669|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613912 32.8    1168576 62.5  1168576  62.5
Vcells 948945  7.3    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613906 32.8    1168576 62.5  1168576  62.5
Vcells 954028  7.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.014359| 0.0147645| 0.0150948| 0.0150310| 0.0152130| 0.019243|
|2  |colCumsums(X,rows,cols)  | 0.018734| 0.0192030| 0.0202246| 0.0195955| 0.0199495| 0.045129|
|3  |colCummins(X[rows,cols]) | 0.030003| 0.0309235| 0.0318960| 0.0312755| 0.0315460| 0.068280|


|   |expr                     |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.304687| 1.30062| 1.339836| 1.303672| 1.311346| 2.345216|
|3  |colCummins(X[rows,cols]) | 2.089491| 2.09445| 2.113039| 2.080733| 2.073621| 3.548303|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.015292| 0.015620| 0.0159436| 0.0158240| 0.0160655| 0.023986|
|2  |rowCumsums(X,cols,rows)  | 0.019597| 0.019937| 0.0204210| 0.0202230| 0.0205275| 0.029191|
|3  |rowCumsums(X[cols,rows]) | 0.030810| 0.031544| 0.0329849| 0.0319545| 0.0324115| 0.060290|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.281520| 1.276376| 1.280833| 1.277995| 1.277738| 1.217002|
|3  |rowCumsums(X[cols,rows]) | 2.014779| 2.019462| 2.068853| 2.019369| 2.017460| 2.513550|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCumsums_X_S | 14.359| 14.7645| 15.09484| 15.031| 15.2130| 19.243|
|2  |rowCumsums_X_S | 15.292| 15.6200| 15.94355| 15.824| 16.0655| 23.986|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.064977| 1.057943| 1.056225| 1.052758| 1.056038| 1.246479|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613946 32.8    1168576 62.5  1168576  62.5
Vcells 949713  7.3    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613940 32.8    1168576 62.5  1168576  62.5
Vcells 954796  7.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumsums_X_S           | 0.013766| 0.014136| 0.0143281| 0.0143070| 0.014454| 0.015464|
|2  |colCumsums(X,rows,cols)  | 0.019398| 0.019665| 0.0199090| 0.0197870| 0.020028| 0.024055|
|3  |colCummins(X[rows,cols]) | 0.033785| 0.034100| 0.0346545| 0.0343095| 0.034562| 0.057565|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.409124| 1.391129| 1.389507| 1.383029| 1.385637| 1.555548|
|3  |colCummins(X[rows,cols]) | 2.454235| 2.412281| 2.418633| 2.398092| 2.391172| 3.722517|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.016544| 0.0168350| 0.0171863| 0.016970| 0.0171480| 0.035529|
|2  |rowCumsums(X,cols,rows)  | 0.021228| 0.0216555| 0.0219864| 0.021853| 0.0220025| 0.034727|
|3  |rowCumsums(X[cols,rows]) | 0.031959| 0.0323450| 0.0326818| 0.032498| 0.0327630| 0.036731|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.283124| 1.286338| 1.279301| 1.287743| 1.283094| 0.9774269|
|3  |rowCumsums(X[cols,rows]) | 1.931758| 1.921295| 1.901624| 1.915026| 1.910602| 1.0338315|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|     uq|    max|
|:--|:--------------|------:|------:|--------:|------:|------:|------:|
|1  |colCumsums_X_S | 13.766| 14.136| 14.32813| 14.307| 14.454| 15.464|
|2  |rowCumsums_X_S | 16.544| 16.835| 17.18627| 16.970| 17.148| 35.529|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumsums_X_S | 1.201801| 1.190931| 1.199477| 1.186133| 1.186384| 2.29753|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613981 32.8    1168576 62.5  1168576  62.5
Vcells 950403  7.3    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613975 32.8    1168576 62.5  1168576  62.5
Vcells 955486  7.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.014956| 0.0151595| 0.0155767| 0.0152800| 0.0154305| 0.024377|
|2  |colCumsums(X,rows,cols)  | 0.020977| 0.0214210| 0.0220755| 0.0215945| 0.0219065| 0.030739|
|3  |colCummins(X[rows,cols]) | 0.030149| 0.0307200| 0.0317797| 0.0309125| 0.0312995| 0.063501|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.402581| 1.413041| 1.417215| 1.413253| 1.419688| 1.260984|
|3  |colCummins(X[rows,cols]) | 2.015846| 2.026452| 2.040212| 2.023069| 2.028418| 2.604955|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 0.013916| 0.0143665| 0.0147704| 0.014542| 0.014793| 0.023900|
|2  |rowCumsums(X,cols,rows)  | 0.018515| 0.0189570| 0.0196524| 0.019139| 0.019344| 0.046255|
|3  |rowCumsums(X[cols,rows]) | 0.034172| 0.0344265| 0.0353672| 0.034588| 0.034891| 0.059413|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.330483| 1.319528| 1.330527| 1.316119| 1.307646| 1.935356|
|3  |rowCumsums(X[cols,rows]) | 2.455591| 2.396304| 2.394464| 2.378490| 2.358616| 2.485900|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCumsums_X_S | 13.916| 14.3665| 14.77040| 14.542| 14.7930| 23.900|
|1  |colCumsums_X_S | 14.956| 15.1595| 15.57666| 15.280| 15.4305| 24.377|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.074734| 1.055198| 1.054586| 1.05075| 1.043095| 1.019958|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614018 32.8    1168576 62.5  1168576  62.5
Vcells 972950  7.5    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614012 32.8    1168576 62.5  1168576  62.5
Vcells 1023033  7.9    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.119182| 0.1196670| 0.1333360| 0.1199415| 0.1228530| 1.312509|
|2  |colCumsums(X,rows,cols)  | 0.162069| 0.1680055| 0.1937536| 0.1682800| 0.1689630| 1.349562|
|3  |colCummins(X[rows,cols]) | 0.281625| 0.2827550| 0.3011378| 0.2831730| 0.2905635| 1.498668|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.359845| 1.403942| 1.453123| 1.403017| 1.375327| 1.028231|
|3  |colCummins(X[rows,cols]) | 2.362983| 2.362849| 2.258488| 2.360926| 2.365131| 1.141835|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.121795| 0.1222160| 0.1501304| 0.1225975| 0.1262050| 1.363604|
|2  |rowCumsums(X,cols,rows)  | 0.161005| 0.1613585| 0.1639065| 0.1617420| 0.1660930| 0.176726|
|3  |rowCumsums(X[cols,rows]) | 0.270796| 0.2718335| 0.3042847| 0.2724915| 0.2797625| 1.591205|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.321934| 1.320273| 1.091761| 1.319293| 1.316057| 0.1296021|
|3  |rowCumsums(X[cols,rows]) | 2.223375| 2.224206| 2.026802| 2.222651| 2.216731| 1.1669114|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|      uq|      max|
|:--|:--------------|-------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCumsums_X_S | 119.182| 119.667| 133.3360| 119.9415| 122.853| 1312.509|
|2  |rowCumsums_X_S | 121.795| 122.216| 150.1304| 122.5975| 126.205| 1363.604|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.021924| 1.021301| 1.125956| 1.022144| 1.027285| 1.038929|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614053 32.8    1168576 62.5  1168576  62.5
Vcells 973599  7.5    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614047 32.8    1168576 62.5  1168576  62.5
Vcells 1023682  7.9    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |     min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.11466| 0.1149655| 0.1526664| 0.1153155| 0.1182725| 1.304703|
|2  |colCumsums(X,rows,cols)  | 0.16017| 0.1604920| 0.1743231| 0.1606875| 0.1650790| 1.308115|
|3  |colCummins(X[rows,cols]) | 0.26473| 0.2651740| 0.2705873| 0.2657330| 0.2728570| 0.335669|


|   |expr                     |      min|       lq|     mean|  median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.396913| 1.396001| 1.141856| 1.39346| 1.395751| 1.0026152|
|3  |colCummins(X[rows,cols]) | 2.308826| 2.306553| 1.772409| 2.30440| 2.307020| 0.2572762|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.126696| 0.1273190| 0.1450722| 0.1305240| 0.1314720| 1.309072|
|2  |rowCumsums(X,cols,rows)  | 0.171027| 0.1718065| 0.1912390| 0.1761165| 0.1773915| 1.381489|
|3  |rowCumsums(X[cols,rows]) | 0.289594| 0.2910340| 0.3259689| 0.2986295| 0.3003360| 1.496144|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.349900| 1.349418| 1.318234| 1.349304| 1.349272| 1.055319|
|3  |rowCumsums(X[cols,rows]) | 2.285739| 2.285865| 2.246943| 2.287928| 2.284410| 1.142904|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 114.660| 114.9655| 152.6664| 115.3155| 118.2725| 1304.703|
|2  |rowCumsums_X_S | 126.696| 127.3190| 145.0722| 130.5240| 131.4720| 1309.072|


|   |expr           |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.104971| 1.107454| 0.9502558| 1.131886| 1.111602| 1.003349|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x100,benchmark.png)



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
Ncells  614103 32.8    1168576 62.5  1168576  62.5
Vcells 1064586  8.2    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614088 32.8    1168576 62.5  1168576  62.5
Vcells 1064754  8.2    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.002378| 0.0026815| 0.0030128| 0.002781| 0.0028915| 0.019584|
|2  |colCumsums(X,rows,cols)  | 0.002792| 0.0030495| 0.0032767| 0.003176| 0.0033165| 0.011533|
|3  |colCummins(X[rows,cols]) | 0.003668| 0.0039425| 0.0041924| 0.004073| 0.0042220| 0.012569|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.174096| 1.137237| 1.087597| 1.142035| 1.146983| 0.5888991|
|3  |colCummins(X[rows,cols]) | 1.542473| 1.470259| 1.391537| 1.464581| 1.460142| 0.6417994|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.002424| 0.0027330| 0.0030975| 0.0028335| 0.0030280| 0.020623|
|2  |rowCumsums(X,cols,rows)  | 0.002800| 0.0030445| 0.0033102| 0.0031810| 0.0033445| 0.011161|
|3  |rowCumsums(X[cols,rows]) | 0.003698| 0.0039355| 0.0041664| 0.0041015| 0.0043060| 0.007393|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.155115| 1.113977| 1.068658| 1.122640| 1.104524| 0.5411919|
|3  |rowCumsums(X[cols,rows]) | 1.525578| 1.439993| 1.345081| 1.447503| 1.422061| 0.3584832|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x10,benchmark.png)
![](figures/rowCumsums_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums_X_S | 2.378| 2.6815| 3.01277| 2.7810| 2.8915| 19.584|
|2  |rowCumsums_X_S | 2.424| 2.7330| 3.09753| 2.8335| 3.0280| 20.623|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.019344| 1.019206| 1.028134| 1.018878| 1.047207| 1.053054|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614128 32.8    1168576 62.5  1168576  62.5
Vcells 1070413  8.2    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614122 32.8    1168576 62.5  1168576  62.5
Vcells 1080496  8.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.007457| 0.0078015| 0.0079839| 0.0079305| 0.0080685| 0.011084|
|2  |colCumsums(X,rows,cols)  | 0.012158| 0.0124800| 0.0129882| 0.0127610| 0.0128930| 0.039169|
|3  |colCummins(X[rows,cols]) | 0.023695| 0.0241075| 0.0244064| 0.0242615| 0.0245430| 0.029339|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.630414| 1.599692| 1.626788| 1.609104| 1.597943| 3.533833|
|3  |colCummins(X[rows,cols]) | 3.177551| 3.090111| 3.056934| 3.059265| 3.041829| 2.646969|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.007805| 0.0081575| 0.0083323| 0.0083080| 0.0084565| 0.011216|
|2  |rowCumsums(X,cols,rows)  | 0.012400| 0.0127285| 0.0129696| 0.0128890| 0.0131140| 0.016018|
|3  |rowCumsums(X[cols,rows]) | 0.024093| 0.0245250| 0.0253595| 0.0247005| 0.0249535| 0.053021|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.588725| 1.560343| 1.556543| 1.551396| 1.550760| 1.428138|
|3  |rowCumsums(X[cols,rows]) | 3.086867| 3.006436| 3.043511| 2.973098| 2.950807| 4.727265|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x100,benchmark.png)
![](figures/rowCumsums_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums_X_S | 7.457| 7.8015| 7.98394| 7.9305| 8.0685| 11.084|
|2  |rowCumsums_X_S | 7.805| 8.1575| 8.33231| 8.3080| 8.4565| 11.216|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.046668| 1.045632| 1.043634| 1.047601| 1.048088| 1.011909|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614162 32.8    1168576 62.5  1168576  62.5
Vcells 1071696  8.2    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614156 32.8    1168576 62.5  1168576  62.5
Vcells 1081779  8.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.007200| 0.0074725| 0.0076922| 0.0076020| 0.0077275| 0.010642|
|2  |colCumsums(X,rows,cols)  | 0.012398| 0.0128155| 0.0131805| 0.0130165| 0.0131795| 0.025597|
|3  |colCummins(X[rows,cols]) | 0.028591| 0.0288925| 0.0293992| 0.0290880| 0.0293050| 0.054448|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.721944| 1.715022| 1.713479| 1.712247| 1.705532| 2.405281|
|3  |colCummins(X[rows,cols]) | 3.970972| 3.866510| 3.821927| 3.826361| 3.792300| 5.116332|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.009473| 0.0100285| 0.0104194| 0.0102290| 0.0103980| 0.028662|
|2  |rowCumsums(X,cols,rows)  | 0.015089| 0.0155245| 0.0159446| 0.0157395| 0.0160145| 0.030817|
|3  |rowCumsums(X[cols,rows]) | 0.027396| 0.0284215| 0.0290808| 0.0290005| 0.0294575| 0.038908|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.592843| 1.548038| 1.530281| 1.538714| 1.540152| 1.075187|
|3  |rowCumsums(X[cols,rows]) | 2.892009| 2.834073| 2.791035| 2.835126| 2.832997| 1.357477|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|      lq|     mean| median|      uq|    max|
|:--|:--------------|-----:|-------:|--------:|------:|-------:|------:|
|1  |colCumsums_X_S | 7.200|  7.4725|  7.69225|  7.602|  7.7275| 10.642|
|2  |rowCumsums_X_S | 9.473| 10.0285| 10.41937| 10.229| 10.3980| 28.662|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.315694| 1.342054| 1.354528| 1.345567| 1.345584| 2.693291|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614197 32.9    1168576 62.5  1168576  62.5
Vcells 1071719  8.2    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614191 32.9    1168576 62.5  1168576  62.5
Vcells 1081802  8.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.008568| 0.0089055| 0.0091710| 0.0091040| 0.0093285| 0.012547|
|2  |colCumsums(X,rows,cols)  | 0.014210| 0.0145585| 0.0147430| 0.0146905| 0.0148550| 0.016474|
|3  |colCummins(X[rows,cols]) | 0.026297| 0.0272140| 0.0282065| 0.0278100| 0.0284100| 0.055741|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.658497| 1.634776| 1.607575| 1.613631| 1.592432| 1.312983|
|3  |colCummins(X[rows,cols]) | 3.069211| 3.055864| 3.075628| 3.054701| 3.045506| 4.442576|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.006955| 0.007329| 0.0075420| 0.0074940| 0.0076275| 0.011243|
|2  |rowCumsums(X,cols,rows)  | 0.012168| 0.012496| 0.0128374| 0.0127175| 0.0128885| 0.020997|
|3  |rowCumsums(X[cols,rows]) | 0.028497| 0.028854| 0.0295077| 0.0289920| 0.0292525| 0.055954|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.749533| 1.705008| 1.702133| 1.697024| 1.689741| 1.867562|
|3  |rowCumsums(X[cols,rows]) | 4.097340| 3.936963| 3.912465| 3.868695| 3.835136| 4.976786|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCumsums_X_S | 6.955| 7.3290| 7.54197|  7.494| 7.6275| 11.243|
|1  |colCumsums_X_S | 8.568| 8.9055| 9.17098|  9.104| 9.3285| 12.547|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.23192| 1.215104| 1.215993| 1.214838| 1.223009| 1.115983|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614234 32.9    1168576 62.5  1168576  62.5
Vcells 1117041  8.6    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614228 32.9    1168576 62.5  1168576  62.5
Vcells 1217124  9.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.050597| 0.0514030| 0.1268049| 0.0521115| 0.0532170| 1.381524|
|2  |colCumsums(X,rows,cols)  | 0.096465| 0.0987745| 0.1151886| 0.0995405| 0.1016640| 1.392974|
|3  |colCummins(X[rows,cols]) | 0.216227| 0.2247495| 0.2569281| 0.2297970| 0.2382715| 1.475504|


|   |expr                     |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.906536| 1.921571| 0.9083925| 1.910145| 1.910367| 1.008288|
|3  |colCummins(X[rows,cols]) | 4.273514| 4.372303| 2.0261686| 4.409718| 4.477357| 1.068026|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.046621| 0.0479145| 0.0874858| 0.0486915| 0.0505395| 1.385114|
|2  |rowCumsums(X,cols,rows)  | 0.092897| 0.0936725| 0.1071678| 0.0940405| 0.0959140| 1.338687|
|3  |rowCumsums(X[cols,rows]) | 0.222095| 0.2297615| 0.3141764| 0.2350840| 0.2439130| 1.480980|


|   |expr                     |     min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.99260| 1.954993| 1.224974| 1.931353| 1.897803| 0.9664815|
|3  |rowCumsums(X[cols,rows]) | 4.76384| 4.795239| 3.591172| 4.828030| 4.826186| 1.0692116|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|      mean|  median|      uq|      max|
|:--|:--------------|------:|-------:|---------:|-------:|-------:|--------:|
|2  |rowCumsums_X_S | 46.621| 47.9145|  87.48576| 48.6915| 50.5395| 1385.114|
|1  |colCumsums_X_S | 50.597| 51.4030| 126.80488| 52.1115| 53.2170| 1381.524|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums_X_S | 1.085284| 1.072807| 1.449434| 1.070238| 1.052978| 0.9974082|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614260 32.9    1168576 62.5  1168576  62.5
Vcells 1117049  8.6    3233368 24.7 46932326 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614263 32.9    1168576 62.5  1168576  62.5
Vcells 1217147  9.3    3233368 24.7 46932326 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.046471| 0.0475400| 0.0617733| 0.0482710| 0.0493775| 1.279301|
|2  |colCumsums(X,rows,cols)  | 0.092532| 0.0933835| 0.1211756| 0.0938700| 0.0959765| 1.375361|
|3  |colCummins(X[rows,cols]) | 0.223062| 0.2273345| 0.3088071| 0.2320905| 0.2384010| 1.561463|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.991177| 1.964314| 1.961619| 1.944646| 1.943729| 1.075088|
|3  |colCummins(X[rows,cols]) | 4.800026| 4.781963| 4.999041| 4.808073| 4.828130| 1.220560|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.053495| 0.0553740| 0.0954729| 0.0567535| 0.0594650| 1.315049|
|2  |rowCumsums(X,cols,rows)  | 0.100894| 0.1018445| 0.1325122| 0.1024960| 0.1078090| 1.355661|
|3  |rowCumsums(X[cols,rows]) | 0.237826| 0.2457845| 0.3092357| 0.2517120| 0.2598515| 1.768018|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.886045| 1.839211| 1.387956| 1.805986| 1.812982| 1.030882|
|3  |rowCumsums(X[cols,rows]) | 4.445761| 4.438626| 3.238989| 4.435180| 4.369823| 1.344450|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|      max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colCumsums_X_S | 46.471| 47.540| 61.77326| 48.2710| 49.3775| 1279.301|
|2  |rowCumsums_X_S | 53.495| 55.374| 95.47291| 56.7535| 59.4650| 1315.049|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.151148| 1.164788| 1.545538| 1.175727| 1.204293| 1.027943|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 7.96 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumsums_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:10:30 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



