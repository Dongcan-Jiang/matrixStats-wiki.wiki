





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks on multicore processing

This report benchmark the performance of colCumprods() and rowCumprods() on multicore processing.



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
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612645 32.8    1168576 62.5  1168576  62.5
Vcells 944698  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611535 32.7    1168576 62.5  1168576  62.5
Vcells 941790  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.002616| 0.0027415| 0.0029438| 0.0028785| 0.0031245| 0.003767|
|2  |colCumprods(mc.cores=2L) | 0.002655| 0.0028525| 0.0032509| 0.0029850| 0.0031070| 0.025403|


|   |expr                     |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 1.014908| 1.040489| 1.104326| 1.036998| 0.9943991| 6.743563|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.002676| 0.0029495| 0.0031391| 0.0030905| 0.0032550| 0.004609|
|2  |rowCumprods(mc.cores=2L) | 0.002765| 0.0029780| 0.0033439| 0.0031030| 0.0033065| 0.022231|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 1.033259| 1.009663| 1.065225| 1.004045| 1.015822| 4.823389|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+10x10 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|   max|
|:--|:-----------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCumprods | 2.616| 2.7415| 2.94375| 2.8785| 3.1245| 3.767|
|2  |rowCumprods | 2.676| 2.9495| 3.13914| 3.0905| 3.2550| 4.609|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods | 1.022936| 1.075871| 1.066375| 1.073649| 1.041767| 1.22352|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611597 32.7    1168576 62.5  1168576  62.5
Vcells 942815  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611591 32.7    1168576 62.5  1168576  62.5
Vcells 947858  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods              | 0.025722| 0.0262675| 0.0287268| 0.0298210| 0.030531| 0.044771|
|2  |colCumprods(mc.cores=2L) | 0.025936| 0.0263845| 0.0288774| 0.0299245| 0.030753| 0.035722|


|   |expr                     |     min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 1.00832| 1.004454| 1.005245| 1.003471| 1.007271| 0.7978826|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.033749| 0.0340625| 0.0348329| 0.0342225| 0.0344395| 0.050273|
|2  |rowCumprods(mc.cores=2L) | 0.033821| 0.0341740| 0.0347234| 0.0343510| 0.0345910| 0.053535|


|   |expr                     |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 1.002133| 1.003273| 0.9968541| 1.003755| 1.004399| 1.064886|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+100x100 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumprods | 25.722| 26.2675| 28.72676| 29.8210| 30.5310| 44.771|
|2  |rowCumprods | 33.749| 34.0625| 34.83293| 34.2225| 34.4395| 50.273|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.312067| 1.296755| 1.21256| 1.147597| 1.128017| 1.122892|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611632 32.7    1168576 62.5  1168576  62.5
Vcells 943046  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611626 32.7    1168576 62.5  1168576  62.5
Vcells 948089  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.025120| 0.0253265| 0.0260106| 0.0254785| 0.0257035| 0.045090|
|2  |colCumprods(mc.cores=2L) | 0.025135| 0.0254320| 0.0256784| 0.0255460| 0.0257880| 0.027223|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 1.000597| 1.004166| 0.9872306| 1.002649| 1.003288| 0.6037481|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods              | 0.033792| 0.0340870| 0.0346597| 0.0342575| 0.034473| 0.053437|
|2  |rowCumprods(mc.cores=2L) | 0.033846| 0.0341115| 0.0346074| 0.0343185| 0.034541| 0.050106|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(mc.cores=2L) | 1.001598| 1.000719| 0.998491| 1.001781| 1.001973| 0.9376649|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+1000x10 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumprods | 25.120| 25.3265| 26.01058| 25.4785| 25.7035| 45.090|
|2  |rowCumprods | 33.792| 34.0870| 34.65970| 34.2575| 34.4730| 53.437|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.345223| 1.345903| 1.332523| 1.344565| 1.341179| 1.185119|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611667 32.7    1168576 62.5  1168576  62.5
Vcells 943642  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611661 32.7    1168576 62.5  1168576  62.5
Vcells 948685  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|      lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|-------:|---------:|---------:|--------:|--------:|
|1  |colCumprods              | 0.026020| 0.02627| 0.0267203| 0.0263930| 0.026623| 0.045096|
|2  |colCumprods(mc.cores=2L) | 0.026067| 0.02641| 0.0267071| 0.0265435| 0.026733| 0.031377|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 1.001806| 1.005329| 0.9995075| 1.005702| 1.004132| 0.6957823|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.034507| 0.0350370| 0.0359307| 0.0352605| 0.0355235| 0.062282|
|2  |rowCumprods(mc.cores=2L) | 0.034809| 0.0352145| 0.0363538| 0.0353960| 0.0356100| 0.081046|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 1.008752| 1.005066| 1.011775| 1.003843| 1.002435| 1.301275|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+10x1000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCumprods | 26.020| 26.270| 26.72028| 26.3930| 26.6230| 45.096|
|2  |rowCumprods | 34.507| 35.037| 35.93067| 35.2605| 35.5235| 62.282|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.326172| 1.333727| 1.344697| 1.335979| 1.334316| 1.381098|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611704 32.7    1168576 62.5  1168576  62.5
Vcells 944031  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611698 32.7    1168576 62.5  1168576  62.5
Vcells 994074  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.232589| 0.233380| 0.2468647| 0.2336975| 0.2341975| 1.442374|
|2  |colCumprods(mc.cores=2L) | 0.232888| 0.233562| 0.2860311| 0.2339105| 0.2345995| 1.601112|


|   |expr                     |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 1.001286| 1.00078| 1.158655| 1.000911| 1.001716| 1.110053|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.309618| 0.310413| 0.3533835| 0.3111205| 0.3195175| 1.542466|
|1  |rowCumprods              | 0.309652| 0.310335| 0.3436818| 0.3113280| 0.3192505| 1.620387|


|   |expr                     |     min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|-------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 1.00000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |rowCumprods              | 1.00011| 0.9997487| 0.9725463| 1.000667| 0.9991644| 1.050517|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+100x1000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 232.589| 233.380| 246.8647| 233.6975| 234.1975| 1442.374|
|2  |rowCumprods | 309.652| 310.335| 343.6818| 311.3280| 319.2505| 1620.387|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.331327| 1.329741| 1.392187| 1.332184| 1.363168| 1.123417|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611742 32.7    1168576 62.5  1168576  62.5
Vcells 944580  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611736 32.7    1168576 62.5  1168576  62.5
Vcells 994623  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.227372| 0.2279005| 0.2421011| 0.2280640| 0.2285295| 1.534585|
|2  |colCumprods(mc.cores=2L) | 0.227365| 0.2280100| 0.2780730| 0.2282755| 0.2287045| 1.523511|


|   |expr                     |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 0.9999692| 1.000481| 1.148582| 1.000927| 1.000766| 0.9927837|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.313932| 0.3143085| 0.3659793| 0.3145875| 0.315187| 1.625528|
|1  |rowCumprods              | 0.313773| 0.3142325| 0.3276440| 0.3146135| 0.315162| 1.530692|


|   |expr                     |       min|        lq|      mean|   median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowCumprods(mc.cores=2L) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowCumprods              | 0.9994935| 0.9997582| 0.8952529| 1.000083| 0.9999207| 0.9416583|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+1000x100 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 227.372| 227.9005| 242.1011| 228.0640| 228.5295| 1534.585|
|2  |rowCumprods | 313.773| 314.2325| 327.6440| 314.6135| 315.1620| 1530.692|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.379998| 1.378814| 1.353335| 1.379496| 1.379087| 0.9974632|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611786 32.7    1168576 62.5  1168576  62.5
Vcells 1060951  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611771 32.7    1168576 62.5  1168576  62.5
Vcells 1061079  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.002673| 0.0028645| 0.0030139| 0.0030015| 0.0031255| 0.003467|
|2  |colCumprods(mc.cores=2L) | 0.002851| 0.0029740| 0.0032981| 0.0030490| 0.0031865| 0.022304|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 1.066592| 1.038227| 1.094307| 1.015825| 1.019517| 6.433228|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.002569| 0.0027145| 0.0028519| 0.0027995| 0.0029105| 0.004532|
|2  |rowCumprods(mc.cores=2L) | 0.002600| 0.0028340| 0.0031450| 0.0029440| 0.0030730| 0.021242|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 1.012067| 1.044023| 1.102772| 1.051616| 1.055832| 4.687114|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+10x10 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|   max|
|:--|:-----------|-----:|------:|-------:|------:|------:|-----:|
|2  |rowCumprods | 2.569| 2.7145| 2.85186| 2.7995| 2.9105| 4.532|
|1  |colCumprods | 2.673| 2.8645| 3.01388| 3.0015| 3.1255| 3.467|


|   |expr        |      min|       lq|     mean|   median|      uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCumprods | 1.040483| 1.055259| 1.056812| 1.072156| 1.07387| 0.7650044|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611813 32.7    1168576 62.5  1168576  62.5
Vcells 1060961  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611807 32.7    1168576 62.5  1168576  62.5
Vcells 1071004  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.015576| 0.0159085| 0.0164354| 0.0160180| 0.0162400| 0.035098|
|2  |colCumprods(mc.cores=2L) | 0.015702| 0.0160150| 0.0287777| 0.0161745| 0.0164235| 1.234696|


|   |expr                     |      min|       lq|    mean|  median|       uq|      max|
|:--|:------------------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|  1.00000|
|2  |colCumprods(mc.cores=2L) | 1.008089| 1.006695| 1.75096| 1.00977| 1.011299| 35.17853|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.011406| 0.011822| 0.0245658| 0.0120545| 0.0123905| 1.234547|
|2  |rowCumprods(mc.cores=2L) | 0.011370| 0.011826| 0.0123942| 0.0120575| 0.0123330| 0.033494|


|   |expr                     |       min|       lq|      mean|   median|        uq|       max|
|:--|:------------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowCumprods              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCumprods(mc.cores=2L) | 0.9968438| 1.000338| 0.5045319| 1.000249| 0.9953593| 0.0271306|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+100x100 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods | 11.406| 11.8220| 24.56582| 12.0545| 12.3905| 1234.547|
|1  |colCumprods | 15.576| 15.9085| 16.43537| 16.0180| 16.2400|   35.098|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods | 1.365597| 1.345669| 0.669034| 1.328798| 1.310682| 0.0284299|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611848 32.7    1168576 62.5  1168576  62.5
Vcells 1061786  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611842 32.7    1168576 62.5  1168576  62.5
Vcells 1071829  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.030455| 0.0307850| 0.0434549| 0.0309390| 0.0311370| 1.244260|
|2  |colCumprods(mc.cores=2L) | 0.030659| 0.0309465| 0.0312257| 0.0310545| 0.0312155| 0.036875|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 1.006698| 1.005246| 0.7185776| 1.003733| 1.002521| 0.0296361|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCumprods              | 0.029466| 0.0298575| 0.0303386| 0.0300555| 0.0302780|  0.050536|
|2  |rowCumprods(mc.cores=2L) | 0.029396| 0.0299610| 0.4530823| 0.0301715| 0.0305075| 42.280537|


|   |expr                     |       min|       lq|     mean|   median|      uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumprods              | 1.0000000| 1.000000|  1.00000| 1.000000| 1.00000|   1.0000|
|2  |rowCumprods(mc.cores=2L) | 0.9976244| 1.003467| 14.93419| 1.003859| 1.00758| 836.6419|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+1000x10 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|--------:|
|2  |rowCumprods | 29.466| 29.8575| 30.33860| 30.0555| 30.278|   50.536|
|1  |colCumprods | 30.455| 30.7850| 43.45493| 30.9390| 31.137| 1244.260|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|1  |colCumprods | 1.033564| 1.031064| 1.432331| 1.029396| 1.02837| 24.62126|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611883 32.7    1168576 62.5  1168576  62.5
Vcells 1062777  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611877 32.7    1168576 62.5  1168576  62.5
Vcells 1072820  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.014041| 0.0143835| 0.0269796| 0.0145685| 0.0147455| 1.231783|
|2  |colCumprods(mc.cores=2L) | 0.014159| 0.0144750| 0.0148191| 0.0146515| 0.0148180| 0.022932|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 1.008404| 1.006361| 0.5492706| 1.005697| 1.004917| 0.0186169|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods              | 0.011514| 0.0120115| 0.0123136| 0.012190| 0.012451| 0.016714|
|2  |rowCumprods(mc.cores=2L) | 0.011691| 0.0121365| 0.0255049| 0.012289| 0.012555| 1.295648|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCumprods(mc.cores=2L) | 1.015373| 1.010407| 2.071274| 1.008121| 1.008353| 77.51873|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+10x1000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|      max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods | 11.514| 12.0115| 12.31364| 12.1900| 12.4510|   16.714|
|1  |colCumprods | 14.041| 14.3835| 26.97956| 14.5685| 14.7455| 1231.783|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|1  |colCumprods | 1.219472| 1.197477| 2.19103| 1.195119| 1.184282| 73.69768|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611920 32.7    1168576 62.5  1168576  62.5
Vcells 1062802  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611914 32.7    1168576 62.5  1168576  62.5
Vcells 1162845  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.129151| 0.129883| 0.1912436| 0.1302610| 0.1309705| 1.386124|
|1  |colCumprods              | 0.129279| 0.129807| 0.2010173| 0.1304315| 0.1309860| 1.335346|


|   |expr                     |      min|        lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods              | 1.000991| 0.9994149| 1.051106| 1.001309| 1.000118| 0.9633669|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.086621| 0.0889840| 0.1541078| 0.090041| 0.0913805| 1.339352|
|1  |rowCumprods              | 0.086247| 0.0888925| 0.1778518| 0.090428| 0.0927380| 1.325827|


|   |expr                     |       min|        lq|     mean|   median|       uq|       max|
|:--|:------------------------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowCumprods              | 0.9956823| 0.9989717| 1.154074| 1.004298| 1.014855| 0.9899018|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+100x1000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumprods |  86.247|  88.8925| 177.8518|  90.4280|  92.738| 1325.827|
|1  |colCumprods | 129.279| 129.8070| 201.0173| 130.4315| 130.986| 1335.346|


|   |expr        |      min|       lq|     mean|  median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|1  |colCumprods | 1.498939| 1.460269| 1.130252| 1.44238| 1.412431| 1.00718|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611958 32.7    1168576 62.5  1168576  62.5
Vcells 1063982  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611952 32.7    1168576 62.5  1168576  62.5
Vcells 1164025  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.286446| 0.2868885| 0.3597115| 0.2871870| 0.2879970| 1.478342|
|2  |colCumprods(mc.cores=2L) | 0.286479| 0.2869455| 0.3483772| 0.2873005| 0.2879375| 1.531461|


|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 1.000115| 1.000199| 0.9684906| 1.000395| 0.9997934| 1.035932|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods              | 0.232664| 0.2348685| 0.2973724| 0.2362805| 0.239652| 1.459197|
|2  |rowCumprods(mc.cores=2L) | 0.233228| 0.2350765| 0.3221405| 0.2373190| 0.240665| 1.440419|


|   |expr                     |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(mc.cores=2L) | 1.002424| 1.000886| 1.08329| 1.004395| 1.004227| 0.9871313|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+1000x100 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumprods | 232.664| 234.8685| 297.3723| 236.2805| 239.652| 1459.197|
|1  |colCumprods | 286.446| 286.8885| 359.7115| 287.1870| 287.997| 1478.342|


|   |expr        |      min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|1  |colCumprods | 1.231157| 1.221486| 1.209633| 1.215449| 1.20173| 1.01312|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
Total processing time was 7.91 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumprods_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:40:24 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



