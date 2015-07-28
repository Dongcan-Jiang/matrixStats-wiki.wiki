





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks  on subsetted computation

This report benchmark the performance of colCumprods() and rowCumprods() on subsetted computation.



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells 613607 32.8    1168576 62.5  1168576  62.5
Vcells 947649  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612287 32.7    1168576 62.5  1168576  62.5
Vcells 944294  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.002451| 0.0026640| 0.0031717| 0.0028065| 0.0030265| 0.026130|
|2  |colCumprods(X,rows,cols)  | 0.002780| 0.0030805| 0.0033703| 0.0032650| 0.0034090| 0.012030|
|3  |colCumprods(X[rows,cols]) | 0.003601| 0.0038080| 0.0042417| 0.0039455| 0.0041925| 0.018798|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.134231| 1.156344| 1.062629| 1.163371| 1.126384| 0.4603904|
|3  |colCumprods(X[rows,cols]) | 1.469196| 1.429429| 1.337371| 1.405844| 1.385263| 0.7194030|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.002560| 0.0027945| 0.0031302| 0.002920| 0.0031040| 0.021129|
|2  |rowCumprods(X,cols,rows)  | 0.002901| 0.0031355| 0.0033237| 0.003279| 0.0034225| 0.004707|
|3  |rowCumprods(X[cols,rows]) | 0.003721| 0.0039275| 0.0041586| 0.004083| 0.0042980| 0.007627|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.133203| 1.122025| 1.061807| 1.122945| 1.102610| 0.2227744|
|3  |rowCumprods(X[cols,rows]) | 1.453516| 1.405439| 1.328518| 1.398288| 1.384665| 0.3609731|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods_X_S | 2.451| 2.6640| 3.17170| 2.8065| 3.0265| 26.130|
|2  |rowCumprods_X_S | 2.560| 2.7945| 3.13024| 2.9200| 3.1040| 21.129|


|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.044472| 1.048987| 0.9869281| 1.040442| 1.025607| 0.8086108|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612354 32.8    1168576 62.5  1168576  62.5
Vcells 947928  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612348 32.8    1168576 62.5  1168576  62.5
Vcells 953011  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.014289| 0.0145900| 0.0156989| 0.0150660| 0.0169110| 0.019049|
|2  |colCumprods(X,rows,cols)  | 0.017985| 0.0184920| 0.0197859| 0.0190245| 0.0206885| 0.044555|
|3  |colCumprods(X[rows,cols]) | 0.029664| 0.0305505| 0.0326618| 0.0322285| 0.0346650| 0.039985|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.258660| 1.267443| 1.260336| 1.262744| 1.223375| 2.338968|
|3  |colCumprods(X[rows,cols]) | 2.076002| 2.093934| 2.080515| 2.139154| 2.049849| 2.099060|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.017954| 0.0184035| 0.0187120| 0.0185560| 0.0187680| 0.027302|
|2  |rowCumprods(X,cols,rows)  | 0.019024| 0.0196830| 0.0199814| 0.0199405| 0.0201425| 0.021990|
|3  |rowCumprods(X[cols,rows]) | 0.033735| 0.0342965| 0.0349898| 0.0345725| 0.0347850| 0.060351|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.059597| 1.069525| 1.067839| 1.074612| 1.073236| 0.8054355|
|3  |rowCumprods(X[cols,rows]) | 1.878969| 1.863586| 1.869912| 1.863144| 1.853421| 2.2104974|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean| median|     uq|    max|
|:--|:---------------|------:|-------:|--------:|------:|------:|------:|
|1  |colCumprods_X_S | 14.289| 14.5900| 15.69892| 15.066| 16.911| 19.049|
|2  |rowCumprods_X_S | 17.954| 18.4035| 18.71198| 18.556| 18.768| 27.302|


|   |expr            |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCumprods_X_S | 1.256491| 1.261378| 1.191928| 1.231647| 1.10981| 1.433251|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612388 32.8    1168576 62.5  1168576  62.5
Vcells 948701  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612382 32.8    1168576 62.5  1168576  62.5
Vcells 953784  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.013686| 0.014012| 0.0142910| 0.0141570| 0.0144485| 0.019132|
|2  |colCumprods(X,rows,cols)  | 0.018253| 0.018567| 0.0188919| 0.0187145| 0.0189360| 0.023643|
|3  |colCumprods(X[rows,cols]) | 0.033364| 0.034171| 0.0347323| 0.0343370| 0.0347080| 0.059674|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.333699| 1.325079| 1.321943| 1.321926| 1.310586| 1.235783|
|3  |colCumprods(X[rows,cols]) | 2.437820| 2.438695| 2.430366| 2.425443| 2.402187| 3.119067|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.018149| 0.018524| 0.0189483| 0.0186560| 0.0188615| 0.037831|
|2  |rowCumprods(X,cols,rows)  | 0.022567| 0.022969| 0.0236082| 0.0231655| 0.0235645| 0.036787|
|3  |rowCumprods(X[cols,rows]) | 0.033590| 0.034062| 0.0344096| 0.0343020| 0.0345665| 0.038740|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.243429| 1.239959| 1.245924| 1.241718| 1.249344| 0.9724036|
|3  |rowCumprods(X[cols,rows]) | 1.850791| 1.838804| 1.815970| 1.838658| 1.832648| 1.0240279|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean| median|      uq|    max|
|:--|:---------------|------:|------:|--------:|------:|-------:|------:|
|1  |colCumprods_X_S | 13.686| 14.012| 14.29098| 14.157| 14.4485| 19.132|
|2  |rowCumprods_X_S | 18.149| 18.524| 18.94834| 18.656| 18.8615| 37.831|


|   |expr            |    min|      lq|     mean|   median|      uq|      max|
|:--|:---------------|------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCumprods_X_S | 1.0000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCumprods_X_S | 1.3261| 1.32201| 1.325895| 1.317793| 1.30543| 1.977368|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612423 32.8    1168576 62.5  1168576  62.5
Vcells 949417  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612417 32.8    1168576 62.5  1168576  62.5
Vcells 954500  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.014692| 0.0149205| 0.0155638| 0.0151525| 0.0162725| 0.023222|
|2  |colCumprods(X,rows,cols)  | 0.020401| 0.0209195| 0.0216931| 0.0211580| 0.0220735| 0.029085|
|3  |colCumprods(X[rows,cols]) | 0.029952| 0.0305040| 0.0321244| 0.0309200| 0.0334405| 0.061428|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.388579| 1.402064| 1.393820| 1.396337| 1.356491| 1.252476|
|3  |colCumprods(X[rows,cols]) | 2.038661| 2.044436| 2.064053| 2.040587| 2.055032| 2.645250|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.016435| 0.0170890| 0.0172870| 0.0172530| 0.0174195| 0.019034|
|2  |rowCumprods(X,cols,rows)  | 0.018211| 0.0186505| 0.0188513| 0.0188090| 0.0189720| 0.020340|
|3  |rowCumprods(X[cols,rows]) | 0.036602| 0.0372325| 0.0378606| 0.0374605| 0.0376710| 0.060724|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.108062| 1.091375| 1.090494| 1.090187| 1.089124| 1.068614|
|3  |rowCumprods(X[cols,rows]) | 2.227076| 2.178741| 2.190127| 2.171246| 2.162576| 3.190291|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumprods_X_S | 14.692| 14.9205| 15.56375| 15.1525| 16.2725| 23.222|
|2  |rowCumprods_X_S | 16.435| 17.0890| 17.28695| 17.2530| 17.4195| 19.034|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.118636| 1.145337| 1.110719| 1.138624| 1.070487| 0.8196538|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612460 32.8    1168576 62.5  1168576  62.5
Vcells 971968  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612454 32.8    1168576 62.5  1168576  62.5
Vcells 1022051  7.8    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.117312| 0.1180670| 0.1435521| 0.1183715| 0.1187275| 1.330355|
|2  |colCumprods(X,rows,cols)  | 0.157879| 0.1589975| 0.1743249| 0.1594545| 0.1600185| 1.383498|
|3  |colCumprods(X[rows,cols]) | 0.288088| 0.2894185| 0.3184714| 0.2899980| 0.2916090| 1.523077|


|   |expr                      |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.345804| 1.346672| 1.214367| 1.347068| 1.34778| 1.039947|
|3  |colCumprods(X[rows,cols]) | 2.455742| 2.451307| 2.218508| 2.449897| 2.45612| 1.144865|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.153799| 0.1542395| 0.1677475| 0.1544615| 0.1551265| 1.367424|
|2  |rowCumprods(X,cols,rows)  | 0.158351| 0.1590150| 0.1726323| 0.1593240| 0.1599800| 1.394200|
|3  |rowCumprods(X[cols,rows]) | 0.310532| 0.3130880| 0.3529636| 0.3136240| 0.3142400| 1.542060|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.029597| 1.030962| 1.029120| 1.031480| 1.031287| 1.019581|
|3  |rowCumprods(X[cols,rows]) | 2.019077| 2.029882| 2.104137| 2.030435| 2.025702| 1.127712|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 117.312| 118.0670| 143.5521| 118.3715| 118.7275| 1330.355|
|2  |rowCumprods_X_S | 153.799| 154.2395| 167.7475| 154.4615| 155.1265| 1367.424|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.311025| 1.306373| 1.168548| 1.304888| 1.306576| 1.027864|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612495 32.8    1168576 62.5  1168576  62.5
Vcells 972628  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612489 32.8    1168576 62.5  1168576  62.5
Vcells 1022711  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.113646| 0.1141515| 0.1270973| 0.1143285| 0.1147455| 1.319685|
|2  |colCumprods(X,rows,cols)  | 0.149613| 0.1501385| 0.1766405| 0.1503680| 0.1509045| 1.365537|
|3  |colCumprods(X[rows,cols]) | 0.271722| 0.2739400| 0.3000479| 0.2743915| 0.2751235| 1.490944|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.316483| 1.315257| 1.389806| 1.315228| 1.315123| 1.034745|
|3  |colCumprods(X[rows,cols]) | 2.390951| 2.399793| 2.360773| 2.400027| 2.397684| 1.129773|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCumprods_X_S           | 0.156831| 0.1607345| 0.1788524| 0.1663330| 0.1714505|  1.389458|
|2  |rowCumprods(X,cols,rows)  | 0.172622| 0.1746010| 0.2108721| 0.1831185| 0.1893805|  1.465901|
|3  |rowCumprods(X[cols,rows]) | 0.327375| 0.3306330| 0.7820476| 0.3478885| 0.3582020| 42.692633|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.100688| 1.086270| 1.179029| 1.100915| 1.104578|  1.055016|
|3  |rowCumprods(X[cols,rows]) | 2.087438| 2.057013| 4.372587| 2.091518| 2.089244| 30.726105|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on integer+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 113.646| 114.1515| 127.0973| 114.3285| 114.7455| 1319.685|
|2  |rowCumprods_X_S | 156.831| 160.7345| 178.8524| 166.3330| 171.4505| 1389.458|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.379996| 1.408081| 1.407208| 1.454869| 1.494181| 1.052871|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells  612545 32.8    1168576 62.5  1168576  62.5
Vcells 1063624  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612530 32.8    1168576 62.5  1168576  62.5
Vcells 1063792  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S           | 0.002324| 0.0025765| 0.0029045| 0.0026990| 0.002891| 0.019844|
|2  |colCumprods(X,rows,cols)  | 0.002728| 0.0029200| 0.0031154| 0.0030930| 0.003262| 0.004464|
|3  |colCumprods(X[rows,cols]) | 0.003630| 0.0038050| 0.0039987| 0.0039365| 0.004136| 0.006836|


|   |expr                      |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.173838| 1.13332| 1.072629| 1.145980| 1.128329| 0.2249546|
|3  |colCumprods(X[rows,cols]) | 1.561962| 1.47681| 1.376720| 1.458503| 1.430647| 0.3444870|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.002452| 0.0026680| 0.0029788| 0.0027525| 0.0029360| 0.020701|
|2  |rowCumprods(X,cols,rows)  | 0.002734| 0.0030155| 0.0031983| 0.0031875| 0.0033245| 0.004536|
|3  |rowCumprods(X[cols,rows]) | 0.003631| 0.0038730| 0.0040554| 0.0039935| 0.0041490| 0.007662|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.115008| 1.130247| 1.073705| 1.158038| 1.132323| 0.2191198|
|3  |rowCumprods(X[cols,rows]) | 1.480832| 1.451649| 1.361439| 1.450863| 1.413147| 0.3701270|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x10,benchmark.png)
![](figures/rowCumprods_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCumprods_X_S | 2.324| 2.5765| 2.90449| 2.6990| 2.891| 19.844|
|2  |rowCumprods_X_S | 2.452| 2.6680| 2.97876| 2.7525| 2.936| 20.701|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.055077| 1.035513| 1.025571| 1.019822| 1.015565| 1.043187|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612570 32.8    1168576 62.5  1168576  62.5
Vcells 1069464  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612564 32.8    1168576 62.5  1168576  62.5
Vcells 1079547  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.008634| 0.008925| 0.0092659| 0.009090| 0.0092460| 0.014494|
|2  |colCumprods(X,rows,cols)  | 0.011142| 0.011641| 0.0123846| 0.011846| 0.0120675| 0.038992|
|3  |colCumprods(X[rows,cols]) | 0.024941| 0.025451| 0.0387310| 0.025710| 0.0261655| 1.267958|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X,rows,cols)  | 1.290480| 1.304314| 1.336589| 1.303190| 1.305159|  2.690217|
|3  |colCumprods(X[rows,cols]) | 2.888696| 2.851653| 4.179973| 2.828383| 2.829927| 87.481579|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.007328| 0.0078380| 0.0080579| 0.008010| 0.008202| 0.010464|
|2  |rowCumprods(X,cols,rows)  | 0.011550| 0.0120075| 0.0122608| 0.012179| 0.012412| 0.014979|
|3  |rowCumprods(X[cols,rows]) | 0.024330| 0.0246780| 0.0380838| 0.024988| 0.025340| 1.280785|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.576146| 1.531960| 1.521591| 1.520474| 1.513289|   1.431479|
|3  |rowCumprods(X[cols,rows]) | 3.320142| 3.148507| 4.726286| 3.119601| 3.089490| 122.399178|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x100,benchmark.png)
![](figures/rowCumprods_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|    lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowCumprods_X_S | 7.328| 7.838| 8.05786|   8.01| 8.202| 10.464|
|1  |colCumprods_X_S | 8.634| 8.925| 9.26585|   9.09| 9.246| 14.494|


|   |expr            |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCumprods_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCumprods_X_S | 1.17822| 1.138683| 1.149914| 1.134831| 1.127286| 1.38513|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612604 32.8    1168576 62.5  1168576  62.5
Vcells 1070756  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612598 32.8    1168576 62.5  1168576  62.5
Vcells 1080839  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S           | 0.010709| 0.011115| 0.0113576| 0.0112490| 0.011510| 0.013016|
|2  |colCumprods(X,rows,cols)  | 0.012748| 0.013104| 0.0134085| 0.0132955| 0.013485| 0.018862|
|3  |colCumprods(X[rows,cols]) | 0.032284| 0.032627| 0.0456286| 0.0328225| 0.033102| 1.274128|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCumprods(X,rows,cols)  | 1.190401| 1.178947| 1.180573| 1.181927| 1.171590|  1.44914|
|3  |colCumprods(X[rows,cols]) | 3.014661| 2.935403| 4.017447| 2.917815| 2.875934| 97.88937|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.010990| 0.0114110| 0.0243946| 0.0115795| 0.0118455| 1.265298|
|2  |rowCumprods(X,cols,rows)  | 0.015881| 0.0162580| 0.0168399| 0.0164675| 0.0166855| 0.031709|
|3  |rowCumprods(X[cols,rows]) | 0.029743| 0.0305005| 0.0310495| 0.0308910| 0.0312805| 0.040775|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X,cols,rows)  | 1.445041| 1.424766| 0.6903119| 1.422125| 1.408594| 0.0250605|
|3  |rowCumprods(X[cols,rows]) | 2.706369| 2.672903| 1.2728033| 2.667732| 2.640707| 0.0322256|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|      max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colCumprods_X_S | 10.709| 11.115| 11.35760| 11.2490| 11.5100|   13.016|
|2  |rowCumprods_X_S | 10.990| 11.411| 24.39461| 11.5795| 11.8455| 1265.298|


|   |expr            |     min|       lq|     mean|  median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumprods_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|2  |rowCumprods_X_S | 1.02624| 1.026631| 2.147867| 1.02938| 1.029149| 97.21097|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612639 32.8    1168576 62.5  1168576  62.5
Vcells 1070779  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612633 32.8    1168576 62.5  1168576  62.5
Vcells 1080862  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.008728| 0.0090990| 0.0216960| 0.0092540| 0.0094405| 1.247491|
|2  |colCumprods(X,rows,cols)  | 0.012974| 0.0134415| 0.0136632| 0.0136355| 0.0138735| 0.015177|
|3  |colCumprods(X[rows,cols]) | 0.026738| 0.0276900| 0.0285127| 0.0280535| 0.0284505| 0.056672|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X,rows,cols)  | 1.486480| 1.477250| 0.6297542| 1.473471| 1.469573| 0.0121660|
|3  |colCumprods(X[rows,cols]) | 3.063474| 3.043192| 1.3141917| 3.031500| 3.013664| 0.0454288|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.006652| 0.0070240| 0.0073412| 0.0072215| 0.0074505| 0.010733|
|2  |rowCumprods(X,cols,rows)  | 0.011029| 0.0116205| 0.0243579| 0.0117870| 0.0119625| 1.261691|
|3  |rowCumprods(X[cols,rows]) | 0.027924| 0.0284060| 0.0290455| 0.0286100| 0.0288885| 0.056077|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.657998| 1.654399| 3.317952| 1.632209| 1.605597| 117.552502|
|3  |rowCumprods(X[cols,rows]) | 4.197835| 4.044134| 3.956479| 3.961781| 3.877391|   5.224728|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|    lq|     mean| median|     uq|      max|
|:--|:---------------|-----:|-----:|--------:|------:|------:|--------:|
|2  |rowCumprods_X_S | 6.652| 7.024|  7.34124| 7.2215| 7.4505|   10.733|
|1  |colCumprods_X_S | 8.728| 9.099| 21.69602| 9.2540| 9.4405| 1247.491|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|1  |colCumprods_X_S | 1.312087| 1.295416| 2.955362| 1.281451| 1.267096| 116.2295|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612676 32.8    1168576 62.5  1168576  62.5
Vcells 1116119  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612670 32.8    1168576 62.5  1168576  62.5
Vcells 1216202  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S           | 0.062500| 0.0632895| 0.0776755| 0.0636795| 0.0645595| 1.275136|
|2  |colCumprods(X,rows,cols)  | 0.089923| 0.0910065| 0.1576010| 0.0916475| 0.0925490| 1.389278|
|3  |colCumprods(X[rows,cols]) | 0.246355| 0.2496355| 0.3298366| 0.2512000| 0.2562765| 1.551236|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.438768| 1.437940| 2.028967| 1.439199| 1.433546| 1.089514|
|3  |colCumprods(X[rows,cols]) | 3.941680| 3.944343| 4.246341| 3.944755| 3.969617| 1.216526|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S           | 0.045553| 0.0473435| 0.0625638| 0.0481435| 0.0501010| 1.331795|
|2  |rowCumprods(X,cols,rows)  | 0.089727| 0.0929725| 0.1580105| 0.0936260| 0.0942805| 1.381389|
|3  |rowCumprods(X[cols,rows]) | 0.244915| 0.2544185| 0.3343682| 0.2560020| 0.2573205| 1.570062|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.969728| 1.963786| 2.525588| 1.944728| 1.881809| 1.037238|
|3  |rowCumprods(X[cols,rows]) | 5.376485| 5.373884| 5.344431| 5.317478| 5.136035| 1.178907|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|      max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods_X_S | 45.553| 47.3435| 62.56384| 48.1435| 50.1010| 1331.795|
|1  |colCumprods_X_S | 62.500| 63.2895| 77.67549| 63.6795| 64.5595| 1275.136|


|   |expr            |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods_X_S | 1.372028| 1.336815| 1.24154| 1.322702| 1.288587| 0.9574567|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612711 32.8    1168576 62.5  1168576  62.5
Vcells 1116142  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X,rows,cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows,cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612705 32.8    1168576 62.5  1168576  62.5
Vcells 1216225  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X,cols,rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols,rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S           | 0.099948| 0.1004930| 0.1141597| 0.1008045| 0.101486| 1.360310|
|2  |colCumprods(X,rows,cols)  | 0.113973| 0.1144275| 0.1678534| 0.1147750| 0.115360| 1.456419|
|3  |colCumprods(X[rows,cols]) | 0.298203| 0.3025670| 0.3822955| 0.3034175| 0.304822| 1.640588|


|   |expr                      |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colCumprods(X,rows,cols)  | 1.140323| 1.138661| 1.470339| 1.13859| 1.136708| 1.070652|
|3  |colCumprods(X[rows,cols]) | 2.983582| 3.010827| 3.348779| 3.00996| 3.003587| 1.206040|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S           | 0.066373| 0.0688905| 0.1091818| 0.0696595| 0.071243| 1.377122|
|2  |rowCumprods(X,cols,rows)  | 0.110002| 0.1113645| 0.1395145| 0.1116740| 0.112339| 1.401489|
|3  |rowCumprods(X[cols,rows]) | 0.253022| 0.2571430| 0.3616152| 0.2587970| 0.263812| 1.564574|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X,cols,rows)  | 1.657331| 1.616544| 1.277818| 1.603141| 1.576843| 1.017694|
|3  |rowCumprods(X[cols,rows]) | 3.812122| 3.732634| 3.312045| 3.715172| 3.702988| 1.136119|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X,rows,cols)() and colCumprods(X[rows,cols])() on double+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X,cols,rows)() and rowCumprods(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|       lq|     mean|   median|      uq|      max|
|:--|:---------------|------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumprods_X_S | 66.373|  68.8905| 109.1818|  69.6595|  71.243| 1377.122|
|1  |colCumprods_X_S | 99.948| 100.4930| 114.1597| 100.8045| 101.486| 1360.310|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods_X_S | 1.505853| 1.458735| 1.045592| 1.447103| 1.424505| 0.9877919|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x100,benchmark.png)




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
Total processing time was 8.26 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumprods_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:40:34 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



