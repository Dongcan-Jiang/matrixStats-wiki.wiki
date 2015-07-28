





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks on subsetted computation

This report benchmark the performance of colAlls() and rowAlls() on subsetted computation.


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
> data <- rmatrices(mode = "logical")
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
Ncells 603332 32.3    1168576 62.5  1168576  62.5
Vcells 935067  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602903 32.2    1168576 62.5  1168576  62.5
Vcells 934353  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAlls_X_S           | 0.002686| 0.0029485| 0.0033944| 0.0031210| 0.003300| 0.028433|
|2  |colAlls(X,rows,cols)  | 0.003150| 0.0034050| 0.0035948| 0.0035455| 0.003722| 0.005053|
|3  |colAlls(X[rows,cols]) | 0.004086| 0.0044815| 0.0047202| 0.0046325| 0.004742| 0.010681|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X,rows,cols)  | 1.172748| 1.154824| 1.059035| 1.136014| 1.127879| 0.177716|
|3  |colAlls(X[rows,cols]) | 1.521221| 1.519925| 1.390578| 1.484300| 1.436970| 0.375655|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S           | 0.002831| 0.0030450| 0.0034010| 0.0031675| 0.0033075| 0.023140|
|2  |rowAlls(X,cols,rows)  | 0.003188| 0.0034525| 0.0036679| 0.0036100| 0.0038550| 0.005596|
|3  |rowAlls(X[cols,rows]) | 0.004328| 0.0046040| 0.0048138| 0.0047665| 0.0049145| 0.008751|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls(X,cols,rows)  | 1.126104| 1.133826| 1.078473| 1.139700| 1.165533| 0.2418323|
|3  |rowAlls(X[cols,rows]) | 1.528788| 1.511987| 1.415402| 1.504814| 1.485866| 0.3781763|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x10 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x10,benchmark.png)
![](figures/rowAlls_X_S,10x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 2.686| 2.9485| 3.39443| 3.1210| 3.3000| 28.433|
|2  |rowAlls_X_S | 2.831| 3.0450| 3.40104| 3.1675| 3.3075| 23.140|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls_X_S | 1.053984| 1.032728| 1.001947| 1.014899| 1.002273| 0.8138431|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602970 32.3    1168576 62.5  1168576  62.5
Vcells 937987  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602964 32.3    1168576 62.5  1168576  62.5
Vcells 943070  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.003472| 0.0037775| 0.0039882| 0.0039370| 0.0041515| 0.006397|
|2  |colAlls(X,rows,cols)  | 0.004152| 0.0045450| 0.0049871| 0.0047045| 0.0048870| 0.028450|
|3  |colAlls(X[rows,cols]) | 0.019239| 0.0197155| 0.0199995| 0.0199475| 0.0201500| 0.026642|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X,rows,cols)  | 1.195852| 1.203177| 1.250483| 1.194945| 1.177165| 4.447397|
|3  |colAlls(X[rows,cols]) | 5.541187| 5.219193| 5.014698| 5.066675| 4.853667| 4.164765|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.007310| 0.007882| 0.0085791| 0.0081575| 0.0084615| 0.017943|
|1  |rowAlls_X_S           | 0.007610| 0.008082| 0.0085208| 0.0083170| 0.0085025| 0.018319|
|3  |rowAlls(X[cols,rows]) | 0.023921| 0.024800| 0.0265447| 0.0258080| 0.0262760| 0.051957|


|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |rowAlls_X_S           | 1.041040| 1.025374| 0.9932032| 1.019553| 1.004846| 1.020955|
|3  |rowAlls(X[cols,rows]) | 3.272367| 3.146409| 3.0941279| 3.163714| 3.105360| 2.895670|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x100 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x100,benchmark.png)
![](figures/rowAlls_X_S,100x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 3.472| 3.7775| 3.98817|  3.937| 4.1515|  6.397|
|2  |rowAlls_X_S | 7.610| 8.0820| 8.52076|  8.317| 8.5025| 18.319|


|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 2.19182| 2.13951| 2.136509| 2.112522| 2.048055| 2.863686|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603004 32.3    1168576 62.5  1168576  62.5
Vcells 938754  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602998 32.3    1168576 62.5  1168576  62.5
Vcells 943837  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.002681| 0.003021| 0.0032072| 0.0032195| 0.0033470| 0.004524|
|2  |colAlls(X,rows,cols)  | 0.004181| 0.004479| 0.0047221| 0.0047030| 0.0049125| 0.006892|
|3  |colAlls(X[rows,cols]) | 0.023083| 0.023429| 0.0239652| 0.0236070| 0.0238290| 0.049820|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAlls(X,rows,cols)  | 1.559493| 1.482622| 1.472337| 1.460786| 1.467732|  1.523431|
|3  |colAlls(X[rows,cols]) | 8.609847| 7.755379| 7.472278| 7.332505| 7.119510| 11.012378|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.007769| 0.008249| 0.0084608| 0.0084000| 0.0086155| 0.012134|
|1  |rowAlls_X_S           | 0.007998| 0.008334| 0.0086726| 0.0084675| 0.0086250| 0.027539|
|3  |rowAlls(X[cols,rows]) | 0.024006| 0.024319| 0.0246783| 0.0244875| 0.0247660| 0.034799|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAlls_X_S           | 1.029476| 1.010304| 1.025030| 1.008036| 1.001103| 2.269573|
|3  |rowAlls(X[cols,rows]) | 3.089973| 2.948115| 2.916772| 2.915179| 2.874586| 2.867892|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x10 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x10,benchmark.png)
![](figures/rowAlls_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colAlls_X_S | 2.681| 3.021| 3.20722| 3.2195| 3.347|  4.524|
|2  |rowAlls_X_S | 7.998| 8.334| 8.67260| 8.4675| 8.625| 27.539|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 2.983215| 2.758689| 2.704086| 2.630067| 2.576935| 6.087312|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603039 32.3    1168576 62.5  1168576  62.5
Vcells 939441  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603033 32.3    1168576 62.5  1168576  62.5
Vcells 944524  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.005966| 0.0063270| 0.0065886| 0.0065215| 0.0067240| 0.011626|
|2  |colAlls(X,rows,cols)  | 0.009987| 0.0108560| 0.0112347| 0.0110485| 0.0114615| 0.016642|
|3  |colAlls(X[rows,cols]) | 0.021590| 0.0220045| 0.0225430| 0.0221540| 0.0223995| 0.051651|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X,rows,cols)  | 1.673986| 1.715821| 1.705173| 1.694165| 1.704566| 1.431447|
|3  |colAlls(X[rows,cols]) | 3.618840| 3.477873| 3.421510| 3.397071| 3.331276| 4.442715|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.013149| 0.0141155| 0.0148057| 0.0146155| 0.0151785| 0.022443|
|1  |rowAlls_X_S           | 0.014479| 0.0150925| 0.0155068| 0.0153295| 0.0156345| 0.022356|
|3  |rowAlls(X[cols,rows]) | 0.034772| 0.0352285| 0.0358448| 0.0355365| 0.0358545| 0.063571|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowAlls_X_S           | 1.101148| 1.069215| 1.047349| 1.048852| 1.030042| 0.9961235|
|3  |rowAlls(X[cols,rows]) | 2.644460| 2.495732| 2.421008| 2.431426| 2.362190| 2.8325536|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x1000 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x1000,benchmark.png)
![](figures/rowAlls_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls_X_S |  5.966|  6.3270|  6.58862|  6.5215|  6.7240| 11.626|
|2  |rowAlls_X_S | 14.479| 15.0925| 15.50675| 15.3295| 15.6345| 22.356|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 2.426919| 2.385412| 2.353566| 2.35061| 2.325178| 1.922931|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603076 32.3    1168576 62.5  1168576  62.5
Vcells 961986  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  603070 32.3    1168576 62.5  1168576  62.5
Vcells 1012069  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.006499| 0.0073035| 0.0077465| 0.0076970| 0.0079840| 0.016273|
|2  |colAlls(X,rows,cols)  | 0.010594| 0.0115145| 0.0126314| 0.0121560| 0.0126590| 0.054040|
|3  |colAlls(X[rows,cols]) | 0.169484| 0.1706615| 0.1921056| 0.1724245| 0.1897905| 1.359368|


|   |expr                  |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colAlls(X,rows,cols)  |  1.630097|  1.576573|  1.630594|  1.579317|  1.585546|  3.320838|
|3  |colAlls(X[rows,cols]) | 26.078474| 23.367084| 24.798960| 22.401520| 23.771355| 83.535181|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.038299| 0.0394875| 0.0403926| 0.0401705| 0.0409325| 0.046908|
|1  |rowAlls_X_S           | 0.039629| 0.0402040| 0.0407917| 0.0405200| 0.0409630| 0.063016|
|3  |rowAlls(X[cols,rows]) | 0.199180| 0.2018725| 0.2148919| 0.2022830| 0.2026815| 1.373735|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowAlls_X_S           | 1.034727| 1.018145| 1.009881| 1.008700| 1.000745|  1.343396|
|3  |rowAlls(X[cols,rows]) | 5.200658| 5.112314| 5.320079| 5.035611| 4.951603| 29.285729|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x1000 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x1000,benchmark.png)
![](figures/rowAlls_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|------:|------:|
|1  |colAlls_X_S |  6.499|  7.3035|  7.74652|  7.697|  7.984| 16.273|
|2  |rowAlls_X_S | 39.629| 40.2040| 40.79172| 40.520| 40.963| 63.016|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 6.097707| 5.504758| 5.265812| 5.264389| 5.130636| 3.872427|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603111 32.3    1168576 62.5  1168576  62.5
Vcells 962535  7.4    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  603105 32.3    1168576 62.5  1168576  62.5
Vcells 1012618  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.003382| 0.0040000| 0.0044395| 0.0042205| 0.0044200| 0.025072|
|2  |colAlls(X,rows,cols)  | 0.005210| 0.0057400| 0.0060468| 0.0059215| 0.0062345| 0.012741|
|3  |colAlls(X[rows,cols]) | 0.169016| 0.1709685| 0.1856131| 0.1714580| 0.1721305| 1.353411|


|   |expr                  |       min|       lq|      mean|    median|       uq|        max|
|:--|:---------------------|---------:|--------:|---------:|---------:|--------:|----------:|
|1  |colAlls_X_S           |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|  1.0000000|
|2  |colAlls(X,rows,cols)  |  1.540509|  1.43500|  1.362054|  1.403033|  1.41052|  0.5081765|
|3  |colAlls(X[rows,cols]) | 49.975163| 42.74213| 41.809656| 40.625044| 38.94355| 53.9809748|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.037588| 0.0382525| 0.0389573| 0.0386410| 0.0391960| 0.060646|
|1  |rowAlls_X_S           | 0.042226| 0.0427135| 0.0434498| 0.0432055| 0.0438495| 0.051635|
|3  |rowAlls(X[cols,rows]) | 0.215174| 0.2166680| 0.2330762| 0.2192145| 0.2228475| 1.418586|


|   |expr                  |     min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|----------:|
|2  |rowAlls(X,cols,rows)  | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |rowAlls_X_S           | 1.12339| 1.116620| 1.115318| 1.118126| 1.118724|  0.8514164|
|3  |rowAlls(X[cols,rows]) | 5.72454| 5.664153| 5.982862| 5.673106| 5.685465| 23.3912542|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x100 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x100,benchmark.png)
![](figures/rowAlls_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls_X_S |  3.382|  4.0000|  4.43948|  4.2205|  4.4200| 25.072|
|2  |rowAlls_X_S | 42.226| 42.7135| 43.44980| 43.2055| 43.8495| 51.635|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S |  1.00000|  1.00000| 1.000000|  1.00000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 12.48551| 10.67838| 9.787137| 10.23706| 9.920701| 2.059469|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x100,benchmark.png)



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
Total processing time was 3.85 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAlls_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:37:54 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



