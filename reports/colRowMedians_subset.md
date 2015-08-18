





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks on subsetted computation

This report benchmark the performance of colMedians() and rowMedians() on subsetted computation.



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
Ncells 622964 33.3    1168576 62.5  1168576  62.5
Vcells 957332  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621443 33.2    1168576 62.5  1168576  62.5
Vcells 953353  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.006824| 0.0070940| 0.0078968| 0.0072550| 0.0075070| 0.046574|
|2  |colMedians(X,rows,cols)  | 0.007009| 0.0074965| 0.0077606| 0.0077120| 0.0079095| 0.009236|
|3  |colMedians(X[rows,cols]) | 0.008114| 0.0086710| 0.0092551| 0.0089105| 0.0092060| 0.020831|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.027110| 1.056738| 0.9827412| 1.062991| 1.053617| 0.1983081|
|3  |colMedians(X[rows,cols]) | 1.189039| 1.222301| 1.1719926| 1.228187| 1.226322| 0.4472667|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.006553| 0.0070115| 0.0075783| 0.0071860| 0.0074145| 0.041485|
|2  |rowMedians(X,cols,rows)  | 0.006948| 0.0073680| 0.0076270| 0.0075905| 0.0077790| 0.009261|
|3  |rowMedians(X[cols,rows]) | 0.007926| 0.0085050| 0.0087914| 0.0087340| 0.0089725| 0.013269|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.060278| 1.050845| 1.006426| 1.056290| 1.049160| 0.2232373|
|3  |rowMedians(X[cols,rows]) | 1.209522| 1.213007| 1.160074| 1.215419| 1.210129| 0.3198505|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x10,benchmark.png)
![](figures/rowMedians_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMedians_X_S | 6.553| 7.0115| 7.57829|  7.186| 7.4145| 41.485|
|1  |colMedians_X_S | 6.824| 7.0940| 7.89685|  7.255| 7.5070| 46.574|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 1.041355| 1.011766| 1.042036| 1.009602| 1.012476| 1.122671|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621501 33.2    1168576 62.5  1168576  62.5
Vcells 956972  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621504 33.2    1168576 62.5  1168576  62.5
Vcells 962070  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.085081| 0.0864870| 0.0882465| 0.0870605| 0.088654| 0.128806|
|2  |colMedians(X,rows,cols)  | 0.089477| 0.0903175| 0.0924638| 0.0908775| 0.093078| 0.135737|
|3  |colMedians(X[rows,cols]) | 0.101620| 0.1027100| 0.1043788| 0.1034680| 0.105443| 0.127577|


|   |expr                     |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.051668| 1.044290| 1.04779| 1.043843| 1.049902| 1.0538096|
|3  |colMedians(X[rows,cols]) | 1.194391| 1.187577| 1.18281| 1.188461| 1.189377| 0.9904585|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.085822| 0.086780| 0.0901821| 0.0873600| 0.0895230| 0.123448|
|2  |rowMedians(X,cols,rows)  | 0.089262| 0.090207| 0.0924957| 0.0908025| 0.0920085| 0.117266|
|3  |rowMedians(X[cols,rows]) | 0.101704| 0.102759| 0.1051746| 0.1034310| 0.1043125| 0.150911|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.040083| 1.039491| 1.025654| 1.039406| 1.027764| 0.9499222|
|3  |rowMedians(X[cols,rows]) | 1.185057| 1.184132| 1.166247| 1.183963| 1.165203| 1.2224661|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x100,benchmark.png)
![](figures/rowMedians_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|     uq|     max|
|:--|:--------------|------:|------:|--------:|-------:|------:|-------:|
|1  |colMedians_X_S | 85.081| 86.487| 88.24646| 87.0605| 88.654| 128.806|
|2  |rowMedians_X_S | 85.822| 86.780| 90.18212| 87.3600| 89.523| 123.448|


|   |expr           |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowMedians_X_S | 1.008709| 1.003388| 1.021935| 1.00344| 1.009802| 0.9584026|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621544 33.2    1168576 62.5  1168576  62.5
Vcells 957757  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621538 33.2    1168576 62.5  1168576  62.5
Vcells 962840  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.078718| 0.0794845| 0.0802492| 0.0799115| 0.080530| 0.083505|
|2  |colMedians(X,rows,cols)  | 0.083279| 0.0840030| 0.0857414| 0.0845400| 0.085235| 0.128763|
|3  |colMedians(X[rows,cols]) | 0.099505| 0.1005160| 0.1026847| 0.1011360| 0.101963| 0.147512|


|   |expr                     |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.057941| 1.056848| 1.068439| 1.05792| 1.058425| 1.541980|
|3  |colMedians(X[rows,cols]) | 1.264069| 1.264599| 1.279572| 1.26560| 1.266149| 1.766505|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.079197| 0.080128| 0.0817405| 0.0809080| 0.0823290| 0.121361|
|2  |rowMedians(X,cols,rows)  | 0.083724| 0.084331| 0.0858568| 0.0848190| 0.0858410| 0.132642|
|3  |rowMedians(X[cols,rows]) | 0.095227| 0.096449| 0.0983819| 0.0973715| 0.0992535| 0.138968|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.057161| 1.052454| 1.050357| 1.048339| 1.042658| 1.092954|
|3  |rowMedians(X[cols,rows]) | 1.202407| 1.203687| 1.203588| 1.203484| 1.205572| 1.145080|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x10,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMedians_X_S | 78.718| 79.4845| 80.24925| 79.9115| 80.530|  83.505|
|2  |rowMedians_X_S | 79.197| 80.1280| 81.74054| 80.9080| 82.329| 121.361|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.006085| 1.008096| 1.018583| 1.01247| 1.022339| 1.453338|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621579 33.2    1168576 62.5  1168576  62.5
Vcells 958510  7.4    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621573 33.2    1168576 62.5  1168576  62.5
Vcells 963593  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.068689| 0.0700385| 0.0717759| 0.0708865| 0.0724845| 0.089224|
|2  |colMedians(X,rows,cols)  | 0.073975| 0.0752665| 0.0773820| 0.0762880| 0.0778915| 0.111539|
|3  |colMedians(X[rows,cols]) | 0.085108| 0.0865880| 0.0882854| 0.0873770| 0.0885490| 0.138170|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.076956| 1.074645| 1.078106| 1.076199| 1.074595| 1.250101|
|3  |colMedians(X[rows,cols]) | 1.239034| 1.236292| 1.230015| 1.232632| 1.221627| 1.548574|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.069581| 0.0721690| 0.0741808| 0.073181| 0.0760470| 0.089569|
|2  |rowMedians(X,cols,rows)  | 0.075883| 0.0775335| 0.0801467| 0.079153| 0.0821510| 0.109705|
|3  |rowMedians(X[cols,rows]) | 0.092128| 0.0934465| 0.0971323| 0.094376| 0.0988765| 0.148125|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.090571| 1.074332| 1.080424| 1.081606| 1.080266| 1.224810|
|3  |rowMedians(X[cols,rows]) | 1.324040| 1.294829| 1.309400| 1.289624| 1.300202| 1.653753|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+10x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMedians_X_S | 68.689| 70.0385| 71.77586| 70.8865| 72.4845| 89.224|
|2  |rowMedians_X_S | 69.581| 72.1690| 74.18075| 73.1810| 76.0470| 89.569|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.012986| 1.030419| 1.033506| 1.032369| 1.049148| 1.003867|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621616 33.2    1168576 62.5  1168576  62.5
Vcells 981073  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621610 33.2    1168576 62.5  1168576  62.5
Vcells 1031156  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.839859| 0.8429405| 0.8648006| 0.8528075| 0.871801| 0.948445|
|2  |colMedians(X,rows,cols)  | 0.872425| 0.8747010| 0.8951219| 0.8774395| 0.900975| 1.103899|
|3  |colMedians(X[rows,cols]) | 1.003421| 1.0064055| 1.0464767| 1.0161790| 1.051049| 2.302312|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.038776| 1.037678| 1.035062| 1.028883| 1.033464| 1.163904|
|3  |colMedians(X[rows,cols]) | 1.194749| 1.193922| 1.210079| 1.191569| 1.205606| 2.427460|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.841878| 0.8447225| 0.8673475| 0.851794| 0.8855145| 0.941257|
|2  |rowMedians(X,cols,rows)  | 0.873994| 0.8765215| 0.8991031| 0.887303| 0.9077450| 0.976147|
|3  |rowMedians(X[cols,rows]) | 0.993032| 0.9952480| 1.0314810| 1.000326| 1.0266915| 2.300467|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.038148| 1.037644| 1.036612| 1.041687| 1.025105| 1.037068|
|3  |rowMedians(X[cols,rows]) | 1.179544| 1.178195| 1.189236| 1.174376| 1.159429| 2.444037|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+100x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMedians_X_S | 841.878| 844.7225| 867.3475| 851.7940| 885.5145| 941.257|
|1  |colMedians_X_S | 839.859| 842.9405| 864.8006| 852.8075| 871.8010| 948.445|


|   |expr           |       min|        lq|      mean|  median|        uq|      max|
|:--|:--------------|---------:|---------:|---------:|-------:|---------:|--------:|
|2  |rowMedians_X_S | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.0000000| 1.000000|
|1  |colMedians_X_S | 0.9976018| 0.9978904| 0.9970636| 1.00119| 0.9845135| 1.007637|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 621651 33.2    1168576 62.5  1168576  62.5
Vcells 981724  7.5    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621645 33.2    1168576 62.5  1168576  62.5
Vcells 1031807  7.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.750311| 0.7525045| 0.7675542| 0.7551825| 0.7745000| 0.847602|
|2  |colMedians(X,rows,cols)  | 0.780160| 0.7819510| 0.7972509| 0.7834585| 0.8050045| 0.889205|
|3  |colMedians(X[rows,cols]) | 0.901143| 0.9034110| 0.9346241| 0.9058570| 0.9291630| 2.267633|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.039782| 1.039131| 1.038690| 1.037443| 1.039386| 1.049083|
|3  |colMedians(X[rows,cols]) | 1.201026| 1.200539| 1.217665| 1.199521| 1.199694| 2.675351|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.767129| 0.7692615| 0.7827396| 0.7706995| 0.7907110| 0.914183|
|2  |rowMedians(X,cols,rows)  | 0.784562| 0.7869485| 0.7997875| 0.7887845| 0.8085505| 0.906695|
|3  |rowMedians(X[cols,rows]) | 0.931622| 0.9335290| 0.9602970| 0.9356995| 0.9585775| 2.239529|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.022725| 1.022992| 1.021780| 1.023466| 1.022561| 0.9918091|
|3  |rowMedians(X[cols,rows]) | 1.214427| 1.213539| 1.226841| 1.214091| 1.212298| 2.4497601|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on integer+1000x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x100,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|      uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMedians_X_S | 750.311| 752.5045| 767.5542| 755.1825| 774.500| 847.602|
|2  |rowMedians_X_S | 767.129| 769.2615| 782.7396| 770.6995| 790.711| 914.183|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.022415| 1.022268| 1.019784| 1.020547| 1.020931| 1.078552|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x100,benchmark.png)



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
Ncells  621701 33.3    1168576 62.5  1168576  62.5
Vcells 1072728  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621686 33.3    1168576 62.5  1168576  62.5
Vcells 1072896  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.007198| 0.0076635| 0.0082107| 0.0078365| 0.0080525| 0.042635|
|2  |colMedians(X,rows,cols)  | 0.007669| 0.0080455| 0.0082616| 0.0082215| 0.0083955| 0.010226|
|3  |colMedians(X[rows,cols]) | 0.008825| 0.0091990| 0.0095251| 0.0093930| 0.0097125| 0.012655|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.065435| 1.049847| 1.006208| 1.049129| 1.042596| 0.2398499|
|3  |colMedians(X[rows,cols]) | 1.226035| 1.200365| 1.160082| 1.198622| 1.206147| 0.2968219|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.007228| 0.0076675| 0.0083398| 0.0078835| 0.0080880| 0.042232|
|2  |rowMedians(X,cols,rows)  | 0.007703| 0.0080935| 0.0083550| 0.0083045| 0.0085235| 0.010420|
|3  |rowMedians(X[cols,rows]) | 0.008831| 0.0092480| 0.0096213| 0.0094390| 0.0097630| 0.017165|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.065717| 1.055559| 1.001830| 1.053403| 1.053845| 0.2467323|
|3  |rowMedians(X[cols,rows]) | 1.221776| 1.206130| 1.153661| 1.197311| 1.207097| 0.4064453|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x10,benchmark.png)
![](figures/rowMedians_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMedians_X_S | 7.198| 7.6635| 8.21068| 7.8365| 8.0525| 42.635|
|2  |rowMedians_X_S | 7.228| 7.6675| 8.33977| 7.8835| 8.0880| 42.232|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians_X_S | 1.004168| 1.000522| 1.015722| 1.005998| 1.004409| 0.9905477|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621726 33.3    1168576 62.5  1168576  62.5
Vcells 1078570  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621720 33.3    1168576 62.5  1168576  62.5
Vcells 1088653  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.227679| 0.2287500| 0.2312184| 0.2292920| 0.233631| 0.259515|
|2  |colMedians(X,rows,cols)  | 0.230318| 0.2310950| 0.2356363| 0.2317255| 0.237441| 0.304184|
|3  |colMedians(X[rows,cols]) | 0.244496| 0.2456595| 0.2488716| 0.2461080| 0.249549| 0.298672|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.011591| 1.010251| 1.019107| 1.010613| 1.016308| 1.172125|
|3  |colMedians(X[rows,cols]) | 1.073863| 1.073921| 1.076349| 1.073339| 1.068133| 1.150885|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.227688| 0.2286315| 0.2311482| 0.2291355| 0.2332625| 0.261648|
|2  |rowMedians(X,cols,rows)  | 0.229998| 0.2310490| 0.2345757| 0.2314970| 0.2371265| 0.282728|
|3  |rowMedians(X[cols,rows]) | 0.244774| 0.2456740| 0.2491778| 0.2462570| 0.2489845| 0.297745|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.010145| 1.010574| 1.014828| 1.010306| 1.016565| 1.080566|
|3  |rowMedians(X[cols,rows]) | 1.075041| 1.074541| 1.078000| 1.074722| 1.067400| 1.137960|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x100,benchmark.png)
![](figures/rowMedians_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMedians_X_S | 227.688| 228.6315| 231.1482| 229.1355| 233.2625| 261.648|
|1  |colMedians_X_S | 227.679| 228.7500| 231.2184| 229.2920| 233.6310| 259.515|


|   |expr           |       min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|---------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowMedians_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colMedians_X_S | 0.9999605| 1.000518| 1.000304| 1.000683| 1.00158| 0.9918478|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621760 33.3    1168576 62.5  1168576  62.5
Vcells 1079870  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621754 33.3    1168576 62.5  1168576  62.5
Vcells 1089953  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S           | 0.195035| 0.1960135| 0.1988184| 0.1965335| 0.2011225| 0.236752|
|2  |colMedians(X,rows,cols)  | 0.198318| 0.1993300| 0.2021451| 0.1997815| 0.2018100| 0.252502|
|3  |colMedians(X[rows,cols]) | 0.218056| 0.2186455| 0.2227541| 0.2192915| 0.2241040| 0.278815|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.016833| 1.016920| 1.016733| 1.016526| 1.003418| 1.066525|
|3  |colMedians(X[rows,cols]) | 1.118035| 1.115461| 1.120390| 1.115797| 1.114266| 1.177667|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.194903| 0.1961785| 0.1989943| 0.1968625| 0.2010570| 0.241328|
|2  |rowMedians(X,cols,rows)  | 0.198886| 0.1996945| 0.2016444| 0.2001615| 0.2024705| 0.213238|
|3  |rowMedians(X[cols,rows]) | 0.214554| 0.2158665| 0.2197978| 0.2165175| 0.2216820| 0.281773|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X,cols,rows)  | 1.020436| 1.017923| 1.013317| 1.016758| 1.007030| 0.8836024|
|3  |rowMedians(X[cols,rows]) | 1.100825| 1.100358| 1.104543| 1.099841| 1.102583| 1.1675935|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x10 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x10,benchmark.png)
![](figures/rowMedians_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians_X_S | 195.035| 196.0135| 198.8184| 196.5335| 201.1225| 236.752|
|2  |rowMedians_X_S | 194.903| 196.1785| 198.9943| 196.8625| 201.0570| 241.328|


|   |expr           |       min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMedians_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMedians_X_S | 0.9993232| 1.000842| 1.000885| 1.001674| 0.9996743| 1.019328|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621795 33.3    1168576 62.5  1168576  62.5
Vcells 1079893  8.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621789 33.3    1168576 62.5  1168576  62.5
Vcells 1089976  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S           | 0.161354| 0.1645185| 0.1692921| 0.1685945| 0.171901| 0.207921|
|2  |colMedians(X,rows,cols)  | 0.165428| 0.1681745| 0.1733045| 0.1727795| 0.176632| 0.201238|
|3  |colMedians(X[rows,cols]) | 0.181229| 0.1831365| 0.1899925| 0.1879040| 0.193039| 0.249329|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.025249| 1.022222| 1.023701| 1.024823| 1.027522| 0.967858|
|3  |colMedians(X[rows,cols]) | 1.123176| 1.113167| 1.122276| 1.114532| 1.122966| 1.199153|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S           | 0.161383| 0.1624435| 0.1652732| 0.1635365| 0.1664730| 0.211922|
|2  |rowMedians(X,cols,rows)  | 0.164357| 0.1654670| 0.1679558| 0.1666610| 0.1681080| 0.216801|
|3  |rowMedians(X[cols,rows]) | 0.183841| 0.1849480| 0.1884851| 0.1856680| 0.1898475| 0.252508|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.018428| 1.018613| 1.016232| 1.019106| 1.009821| 1.023023|
|3  |rowMedians(X[cols,rows]) | 1.139160| 1.138537| 1.140446| 1.135331| 1.140410| 1.191514|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+10x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x1000,benchmark.png)
![](figures/rowMedians_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|      uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMedians_X_S | 161.383| 162.4435| 165.2732| 163.5365| 166.473| 211.922|
|1  |colMedians_X_S | 161.354| 164.5185| 169.2921| 168.5945| 171.901| 207.921|


|   |expr           |       min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S | 0.9998203| 1.012774| 1.024317| 1.030929| 1.032606| 0.9811204|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621832 33.3    1168576 62.5  1168576  62.5
Vcells 1125258  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621826 33.3    1168576 62.5  1168576  62.5
Vcells 1225341  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 2.163852| 2.167474| 2.214960| 2.189882| 2.230364| 2.716164|
|2  |colMedians(X,rows,cols)  | 2.182903| 2.185939| 2.232656| 2.215234| 2.253017| 2.590300|
|3  |colMedians(X[rows,cols]) | 2.337795| 2.341841| 2.437805| 2.380158| 2.423555| 3.590359|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X,rows,cols)  | 1.008804| 1.008519| 1.007989| 1.011577| 1.010157| 0.9536611|
|3  |colMedians(X[rows,cols]) | 1.080386| 1.080447| 1.100609| 1.086889| 1.086619| 1.3218491|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(X,cols,rows)  | 2.180486| 2.185773| 2.243003| 2.211711| 2.252400| 2.467204|
|1  |rowMedians_X_S           | 2.164394| 2.169728| 2.223019| 2.216643| 2.244475| 2.452492|
|3  |rowMedians(X[cols,rows]) | 2.346655| 2.351728| 2.443132| 2.369219| 2.422810| 3.743350|


|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMedians(X,cols,rows)  | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |rowMedians_X_S           | 0.992620| 0.9926589| 0.9910905| 1.002230| 0.9964815| 0.994037|
|3  |rowMedians(X[cols,rows]) | 1.076207| 1.0759248| 1.0892238| 1.071216| 1.0756569| 1.517244|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+100x1000 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x1000,benchmark.png)
![](figures/rowMedians_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 2.163852| 2.167474| 2.214960| 2.189882| 2.230364| 2.716164|
|2  |rowMedians_X_S | 2.164394| 2.169728| 2.223019| 2.216643| 2.244475| 2.452492|


|   |expr           |     min|      lq|     mean|  median|       uq|       max|
|:--|:--------------|-------:|-------:|--------:|-------:|--------:|---------:|
|1  |colMedians_X_S | 1.00000| 1.00000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowMedians_X_S | 1.00025| 1.00104| 1.003639| 1.01222| 1.006327| 0.9029249|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621867 33.3    1168576 62.5  1168576  62.5
Vcells 1125281  8.6    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X,rows,cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows,cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621861 33.3    1168576 62.5  1168576  62.5
Vcells 1225364  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X,cols,rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols,rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 2.137005| 2.140365| 2.186247| 2.160011| 2.202674| 2.418178|
|2  |colMedians(X,rows,cols)  | 2.152642| 2.160990| 2.213527| 2.211191| 2.223193| 2.595081|
|3  |colMedians(X[rows,cols]) | 2.318195| 2.322600| 2.412910| 2.360965| 2.396232| 3.675623|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X,rows,cols)  | 1.007317| 1.009636| 1.012478| 1.023694| 1.009316| 1.073155|
|3  |colMedians(X[rows,cols]) | 1.084787| 1.085142| 1.103676| 1.093033| 1.087874| 1.519997|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 2.137833| 2.141530| 2.191018| 2.163728| 2.207124| 2.435088|
|2  |rowMedians(X,cols,rows)  | 2.153556| 2.157935| 2.209045| 2.188693| 2.225661| 2.487475|
|3  |rowMedians(X[cols,rows]) | 2.312295| 2.317255| 2.401557| 2.335735| 2.384273| 3.584921|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X,cols,rows)  | 1.007355| 1.007660| 1.008228| 1.011538| 1.008398| 1.021513|
|3  |rowMedians(X[cols,rows]) | 1.081607| 1.082056| 1.096092| 1.079495| 1.080262| 1.472194|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X,rows,cols)() and colMedians(X[rows,cols])() on double+1000x100 data  as well as rowMedians_X_S(), rowMedians(X,cols,rows)() and rowMedians(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x100,benchmark.png)
![](figures/rowMedians_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 2.137005| 2.140365| 2.186247| 2.160011| 2.202674| 2.418178|
|2  |rowMedians_X_S | 2.137833| 2.141530| 2.191018| 2.163728| 2.207124| 2.435088|


|   |expr           |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMedians_X_S | 1.000387| 1.000544| 1.002182| 1.001721| 1.00202| 1.006993|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x100,benchmark.png)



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
Total processing time was 11.92 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMedians_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:15:00 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



