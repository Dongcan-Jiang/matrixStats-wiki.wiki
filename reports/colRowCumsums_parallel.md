





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks on multicore processing

This report benchmark the performance of colCumsums() and rowCumsums() on multicore processing.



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
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614029 32.8    1168576 62.5  1168576  62.5
Vcells 945106  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613156 32.8    1168576 62.5  1168576  62.5
Vcells 942882  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.002549| 0.002699| 0.0028474| 0.0028145| 0.002936| 0.003327|
|2  |colCumsums(mc.cores=2L) | 0.002647| 0.002854| 0.0032270| 0.0029545| 0.003075| 0.026307|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.038446| 1.057429| 1.133311| 1.049742| 1.047343| 7.907123|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.002602| 0.002832| 0.0029859| 0.0029280| 0.0031235| 0.004184|
|2  |rowCumsums(mc.cores=2L) | 0.002714| 0.002981| 0.0033455| 0.0031365| 0.0032955| 0.022321|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.043044| 1.052613| 1.120433| 1.071209| 1.055066| 5.334847|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+10x10 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x10,benchmark.png)
![](figures/rowCumsums,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|     uq|   max|
|:--|:----------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colCumsums | 2.549| 2.699| 2.84741| 2.8145| 2.9360| 3.327|
|2  |rowCumsums | 2.602| 2.832| 2.98590| 2.9280| 3.1235| 4.184|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.020792| 1.049278| 1.048637| 1.040327| 1.063862| 1.257589|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613218 32.8    1168576 62.5  1168576  62.5
Vcells 943907  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613212 32.8    1168576 62.5  1168576  62.5
Vcells 948950  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.024652| 0.0251165| 0.0276558| 0.0287385| 0.029438| 0.043869|
|2  |colCumsums(mc.cores=2L) | 0.024795| 0.0252080| 0.0278584| 0.0291945| 0.029726| 0.036032|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.005801| 1.003643| 1.007324| 1.015867| 1.009783| 0.8213545|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums              | 0.030065| 0.0304395| 0.0307409| 0.030588| 0.030852| 0.033456|
|2  |rowCumsums(mc.cores=2L) | 0.030355| 0.0306570| 0.0312055| 0.030799| 0.031012| 0.049590|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.009646| 1.007145| 1.015112| 1.006898| 1.005186| 1.482245|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+100x100 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x100,benchmark.png)
![](figures/rowCumsums,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|     uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCumsums | 24.652| 25.1165| 27.65583| 28.7385| 29.438| 43.869|
|2  |rowCumsums | 30.065| 30.4395| 30.74091| 30.5880| 30.852| 33.456|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums | 1.219577| 1.211932| 1.111553| 1.064356| 1.048033| 0.7626342|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613253 32.8    1168576 62.5  1168576  62.5
Vcells 944138  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613247 32.8    1168576 62.5  1168576  62.5
Vcells 949181  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.023835| 0.0241495| 0.0246212| 0.0242745| 0.0244780| 0.043327|
|2  |colCumsums(mc.cores=2L) | 0.023983| 0.0242645| 0.0245351| 0.0243850| 0.0245545| 0.026722|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.006209| 1.004762| 0.9965022| 1.004552| 1.003125| 0.6167517|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums              | 0.030049| 0.0303570| 0.0308390| 0.0304850| 0.030670| 0.048581|
|2  |rowCumsums(mc.cores=2L) | 0.030164| 0.0304825| 0.0308216| 0.0306375| 0.030901| 0.035392|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.003827| 1.004134| 0.9994364| 1.005003| 1.007532| 0.7285153|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+1000x10 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x10,benchmark.png)
![](figures/rowCumsums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|     uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCumsums | 23.835| 24.1495| 24.62119| 24.2745| 24.478| 43.327|
|2  |rowCumsums | 30.049| 30.3570| 30.83902| 30.4850| 30.670| 48.581|


|   |expr       |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.260709| 1.257045| 1.25254| 1.255845| 1.252962| 1.121264|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613288 32.8    1168576 62.5  1168576  62.5
Vcells 944707  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613282 32.8    1168576 62.5  1168576  62.5
Vcells 949750  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums              | 0.025092| 0.025477| 0.0258690| 0.025607| 0.025755| 0.044740|
|2  |colCumsums(mc.cores=2L) | 0.025254| 0.025545| 0.0257501| 0.025693| 0.025888| 0.027439|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.006456| 1.002669| 0.9954065| 1.003359| 1.005164| 0.6132991|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.025865| 0.0262805| 0.0267001| 0.0265275| 0.0266835| 0.034974|
|2  |rowCumsums(mc.cores=2L) | 0.025984| 0.0264525| 0.0269382| 0.0265850| 0.0268565| 0.047008|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.004601| 1.006545| 1.008917| 1.002168| 1.006483| 1.344084|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+10x1000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x1000,benchmark.png)
![](figures/rowCumsums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumsums | 25.092| 25.4770| 25.86895| 25.6070| 25.7550| 44.740|
|2  |rowCumsums | 25.865| 26.2805| 26.70010| 26.5275| 26.6835| 34.974|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums | 1.030807| 1.031538| 1.032129| 1.035947| 1.036051| 0.7817166|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613325 32.8    1168576 62.5  1168576  62.5
Vcells 945092  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613319 32.8    1168576 62.5  1168576  62.5
Vcells 995135  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums              | 0.222244| 0.2243980| 0.2497197| 0.235768| 0.2464065| 1.457935|
|2  |colCumsums(mc.cores=2L) | 0.222380| 0.2294825| 0.2961771| 0.236358| 0.2510745| 1.719298|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.000612| 1.022658| 1.186038| 1.002503| 1.018944| 1.179269|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums              | 0.244227| 0.2450015| 0.2737178| 0.245278| 0.245821| 1.574861|
|2  |rowCumsums(mc.cores=2L) | 0.244421| 0.2451195| 0.2845886| 0.245445| 0.246022| 1.543333|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.000794| 1.000482| 1.039715| 1.000681| 1.000818| 0.9799805|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+100x1000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x1000,benchmark.png)
![](figures/rowCumsums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumsums | 222.244| 224.3980| 249.7197| 235.768| 246.4065| 1457.935|
|2  |rowCumsums | 244.227| 245.0015| 273.7178| 245.278| 245.8210| 1574.861|


|   |expr       |      min|       lq|   mean|   median|        uq|    max|
|:--|:----------|--------:|--------:|------:|--------:|---------:|------:|
|1  |colCumsums | 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000| 1.0000|
|2  |rowCumsums | 1.098914| 1.091817| 1.0961| 1.040336| 0.9976238| 1.0802|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613354 32.8    1168576 62.5  1168576  62.5
Vcells 945621  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613357 32.8    1168576 62.5  1168576  62.5
Vcells 995679  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.215581| 0.2160345| 0.2305281| 0.2163585| 0.2167395| 1.543608|
|2  |colCumsums(mc.cores=2L) | 0.215714| 0.2161400| 0.2680388| 0.2164060| 0.2169885| 1.536416|


|   |expr                    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.000617| 1.000488| 1.162716| 1.00022| 1.001149| 0.9953408|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums              | 0.252077| 0.2527470| 0.2690118| 0.2532745| 0.253856| 1.579087|
|2  |rowCumsums(mc.cores=2L) | 0.251919| 0.2528515| 0.3105469| 0.2535020| 0.257128| 1.674014|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 0.9993732| 1.000414| 1.154399| 1.000898| 1.012889| 1.060115|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on integer+1000x100 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x100,benchmark.png)
![](figures/rowCumsums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 215.581| 216.0345| 230.5281| 216.3585| 216.7395| 1543.608|
|2  |rowCumsums | 252.077| 252.7470| 269.0118| 253.2745| 253.8560| 1579.087|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.169291| 1.169938| 1.166937| 1.170624| 1.171249| 1.022984|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x100,benchmark.png)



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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613407 32.8    1168576 62.5  1168576  62.5
Vcells 1061985  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613392 32.8    1168576 62.5  1168576  62.5
Vcells 1062113  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.002425| 0.0026265| 0.0027652| 0.0027155| 0.002896| 0.003355|
|2  |colCumsums(mc.cores=2L) | 0.002577| 0.0027185| 0.0030265| 0.0028145| 0.002885| 0.021146|


|   |expr                    |     min|       lq|     mean|   median|        uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|---------:|--------:|
|1  |colCumsums              | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.06268| 1.035028| 1.094523| 1.036457| 0.9962017| 6.302832|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.002522| 0.0027000| 0.0028533| 0.0028130| 0.0029675| 0.004167|
|2  |rowCumsums(mc.cores=2L) | 0.002551| 0.0027465| 0.0030540| 0.0028385| 0.0029560| 0.020605|


|   |expr                    |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.011499| 1.017222| 1.070344| 1.009065| 0.9961247| 4.944804|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+10x10 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x10,benchmark.png)
![](figures/rowCumsums,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|   max|
|:--|:----------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCumsums | 2.425| 2.6265| 2.76516| 2.7155| 2.8960| 3.355|
|2  |rowCumsums | 2.522| 2.7000| 2.85327| 2.8130| 2.9675| 4.167|


|   |expr       |  min|       lq|     mean|   median|       uq|      max|
|:--|:----------|----:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 1.00| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.04| 1.027984| 1.031864| 1.035905| 1.024689| 1.242027|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613434 32.8    1168576 62.5  1168576  62.5
Vcells 1061995  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613428 32.8    1168576 62.5  1168576  62.5
Vcells 1072038  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.011739| 0.012139| 0.0127492| 0.0122845| 0.0125265| 0.033296|
|2  |colCumsums(mc.cores=2L) | 0.011940| 0.012265| 0.0252885| 0.0124660| 0.0126605| 1.258316|


|   |expr                    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCumsums(mc.cores=2L) | 1.017122| 1.01038| 1.983538| 1.014775| 1.010697| 37.79181|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.011130| 0.0118065| 0.0245009| 0.0119345| 0.0122000| 1.255296|
|2  |rowCumsums(mc.cores=2L) | 0.011483| 0.0118860| 0.0123441| 0.0120770| 0.0122875| 0.032360|


|   |expr                    |      min|       lq|      mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.031716| 1.006734| 0.5038248| 1.01194| 1.007172| 0.0257788|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+100x100 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x100,benchmark.png)
![](figures/rowCumsums,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumsums | 11.130| 11.8065| 24.50086| 11.9345| 12.2000| 1255.296|
|1  |colCumsums | 11.739| 12.1390| 12.74921| 12.2845| 12.5265|   33.296|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.054717| 1.028163| 0.5203577| 1.029327| 1.026762| 0.0265244|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613469 32.8    1168576 62.5  1168576  62.5
Vcells 1062808  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613463 32.8    1168576 62.5  1168576  62.5
Vcells 1072851  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums              | 0.012877| 0.0131355| 0.0265216| 0.0132695| 0.0134650| 1.302847|
|2  |colCumsums(mc.cores=2L) | 0.012903| 0.0132760| 0.0134751| 0.0134455| 0.0135905| 0.014650|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.002019| 1.010696| 0.5080811| 1.013264| 1.009321| 0.0112446|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums              | 0.015520| 0.016046| 0.0164812| 0.016201| 0.0163705| 0.034956|
|2  |rowCumsums(mc.cores=2L) | 0.015649| 0.016113| 0.0287524| 0.016278| 0.0165545| 1.245677|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumsums              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |rowCumsums(mc.cores=2L) | 1.008312| 1.004176| 1.744556| 1.004753| 1.01124| 35.63557|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+1000x10 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x10,benchmark.png)
![](figures/rowCumsums,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|1  |colCumsums | 12.877| 13.1355| 26.52163| 13.2695| 13.4650| 1302.847|
|2  |rowCumsums | 15.520| 16.0460| 16.48123| 16.2010| 16.3705|   34.956|


|   |expr       |     min|       lq|     mean|  median|       uq|       max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCumsums | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCumsums | 1.20525| 1.221575| 0.621426| 1.22092| 1.215782| 0.0268305|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613504 32.8    1168576 62.5  1168576  62.5
Vcells 1063784  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613498 32.8    1168576 62.5  1168576  62.5
Vcells 1073827  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums              | 0.014036| 0.0143295| 0.0271370| 0.0144840| 0.014678| 1.251175|
|2  |colCumsums(mc.cores=2L) | 0.014242| 0.0145285| 0.0147508| 0.0146385| 0.014836| 0.019389|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 1.014676| 1.013887| 0.5435676| 1.010667| 1.010764| 0.0154966|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.010411| 0.0111275| 0.0114583| 0.0113805| 0.0115795| 0.016992|
|2  |rowCumsums(mc.cores=2L) | 0.010449| 0.0112580| 0.0240813| 0.0114645| 0.0117350| 1.242867|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCumsums(mc.cores=2L) | 1.00365| 1.011728| 2.101651| 1.007381| 1.013429| 73.14424|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+10x1000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x1000,benchmark.png)
![](figures/rowCumsums,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumsums | 10.411| 11.1275| 11.45829| 11.3805| 11.5795|   16.992|
|1  |colCumsums | 14.036| 14.3295| 27.13705| 14.4840| 14.6780| 1251.175|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colCumsums | 1.348189| 1.287756| 2.368333| 1.272703| 1.267585| 73.63318|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613541 32.8    1168576 62.5  1168576  62.5
Vcells 1063809  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613535 32.8    1168576 62.5  1168576  62.5
Vcells 1163852  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums              | 0.089437| 0.0933185| 0.1694458| 0.094104| 0.0950795| 1.355965|
|2  |colCumsums(mc.cores=2L) | 0.089916| 0.0935735| 0.1564553| 0.094271| 0.0950565| 1.367574|


|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCumsums              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |colCumsums(mc.cores=2L) | 1.005356| 1.002733| 0.9233354| 1.001775| 0.9997581| 1.008561|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums              | 0.082494| 0.0843585| 0.1740994| 0.0858185| 0.0878560| 1.321151|
|2  |rowCumsums(mc.cores=2L) | 0.082897| 0.0844420| 0.1485289| 0.0859620| 0.0877515| 1.335659|


|   |expr                    |      min|      lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|-------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCumsums(mc.cores=2L) | 1.004885| 1.00099| 0.8531271| 1.001672| 0.9988106| 1.010981|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+100x1000 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x1000,benchmark.png)
![](figures/rowCumsums,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumsums | 82.494| 84.3585| 174.0994| 85.8185| 87.8560| 1321.151|
|1  |colCumsums | 89.437| 93.3185| 169.4458| 94.1040| 95.0795| 1355.965|


|   |expr       |      min|       lq|      mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|-------:|--------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.000000|
|1  |colCumsums | 1.084164| 1.106213| 0.9732705| 1.096547| 1.08222| 1.026351|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613579 32.8    1168576 62.5  1168576  62.5
Vcells 1064975  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums = colCumsums(X), `colCumsums(mc.cores=2L)` = colCumsums(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613573 32.8    1168576 62.5  1168576  62.5
Vcells 1165018  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `rowCumsums(mc.cores=2L)` = rowCumsums(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums              | 0.089843| 0.0912065| 0.1678092| 0.092254| 0.0934015| 1.364977|
|2  |colCumsums(mc.cores=2L) | 0.089822| 0.0914055| 0.1543952| 0.092256| 0.0937470| 1.333583|


|   |expr                    |       min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(mc.cores=2L) | 0.9997663| 1.002182| 0.9200635| 1.000022| 1.003699| 0.9770003|
_Table: Benchmarking of rowCumsums() and rowCumsums(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumsums              | 0.094483| 0.0958825| 0.1601871| 0.096290| 0.097945| 1.381039|
|2  |rowCumsums(mc.cores=2L) | 0.094997| 0.0961305| 0.1858619| 0.096891| 0.098506| 1.375368|


|   |expr                    |     min|       lq|    mean|   median|       uq|       max|
|:--|:-----------------------|-------:|--------:|-------:|--------:|--------:|---------:|
|1  |rowCumsums              | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(mc.cores=2L) | 1.00544| 1.002587| 1.16028| 1.006242| 1.005728| 0.9958937|
_Figure: Benchmarking of colCumsums() and colCumsums(mc.cores=2L)() on double+1000x100 data  as well as rowCumsums() and rowCumsums(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x100,benchmark.png)
![](figures/rowCumsums,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|      max|
|:--|:----------|------:|-------:|--------:|------:|-------:|--------:|
|1  |colCumsums | 89.843| 91.2065| 167.8092| 92.254| 93.4015| 1364.977|
|2  |rowCumsums | 94.483| 95.8825| 160.1871| 96.290| 97.9450| 1381.039|


|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.051646| 1.051268| 0.9545785| 1.043749| 1.048645| 1.011767|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x100,benchmark.png)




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
Total processing time was 7.8 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumsums_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:40:56 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



