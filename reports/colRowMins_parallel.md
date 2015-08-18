





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks on multicore processing

This report benchmark the performance of colMins() and rowMins() on multicore processing.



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
Ncells 622999 33.3    1168576 62.5  1168576  62.5
Vcells 953584  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622360 33.3    1168576 62.5  1168576  62.5
Vcells 952039  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.003034| 0.0036595| 0.0049688| 0.0050390| 0.0058335| 0.014617|
|2  |colMins(mc.cores=2L) | 0.014003| 0.0155005| 0.0241464| 0.0170355| 0.0198620| 0.203542|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|2  |colMins(mc.cores=2L) | 4.615359| 4.235688| 4.859622| 3.38073| 3.404817| 13.92502|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMins              | 0.003418| 0.003950| 0.0050764| 0.005155| 0.0060555| 0.009002|
|2  |rowMins(mc.cores=2L) | 0.014057| 0.015102| 0.0182141| 0.016683| 0.0180680| 0.124212|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowMins(mc.cores=2L) | 4.112639| 3.823291| 3.587954| 3.236276| 2.983734| 13.79827|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colMins | 3.034| 3.6595| 4.96879|  5.039| 5.8335| 14.617|
|2  |rowMins | 3.418| 3.9500| 5.07645|  5.155| 6.0555|  9.002|


|   |expr    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowMins | 1.126566| 1.079382| 1.021667| 1.02302| 1.038056| 0.6158582|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622422 33.3    1168576 62.5  1168576  62.5
Vcells 953064  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622416 33.3    1168576 62.5  1168576  62.5
Vcells 958107  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.019065| 0.020253| 0.0271265| 0.0224815| 0.0318500| 0.065222|
|2  |colMins(mc.cores=2L) | 0.026943| 0.030629| 0.0574962| 0.0503680| 0.0741395| 0.247136|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.413218| 1.512319| 2.119559| 2.24042| 2.327771| 3.789151|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowMins              | 0.030056| 0.030707| 0.0325917| 0.0319820| 0.033006| 0.047815|
|2  |rowMins(mc.cores=2L) | 0.030617| 0.033437| 0.0390372| 0.0350145| 0.037222| 0.111105|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.018665| 1.088905| 1.197766| 1.094819| 1.127734| 2.323643|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colMins | 19.065| 20.253| 27.12649| 22.4815| 31.850| 65.222|
|2  |rowMins | 30.056| 30.707| 32.59166| 31.9820| 33.006| 47.815|


|   |expr    |      min|      lq|    mean|   median|       uq|       max|
|:--|:-------|--------:|-------:|-------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.576501| 1.51617| 1.20147| 1.422592| 1.036295| 0.7331115|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622457 33.3    1168576 62.5  1168576  62.5
Vcells 953300  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622451 33.3    1168576 62.5  1168576  62.5
Vcells 958343  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |     min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|-------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins              | 0.01459| 0.0159980| 0.0177643| 0.017775| 0.0181915| 0.036706|
|2  |colMins(mc.cores=2L) | 0.02361| 0.0257615| 0.0303596| 0.026837| 0.0286025| 0.062102|


|   |expr                 |      min|       lq|     mean|   median|     uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.618232| 1.610295| 1.709026| 1.509817| 1.5723| 1.691876|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.031735| 0.0332745| 0.0403786| 0.0346915| 0.0384295| 0.098644|
|1  |rowMins              | 0.049555| 0.0502765| 0.0519208| 0.0522365| 0.0526425| 0.073061|


|   |expr                 |      min|       lq|    mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins              | 1.561525| 1.510962| 1.28585| 1.505743| 1.369846| 0.7406533|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins | 14.590| 15.9980| 17.76430| 17.7750| 18.1915| 36.706|
|2  |rowMins | 49.555| 50.2765| 51.92075| 52.2365| 52.6425| 73.061|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 3.396504| 3.142674| 2.922758| 2.938762| 2.893797| 1.990438|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622492 33.3    1168576 62.5  1168576  62.5
Vcells 953871  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622486 33.3    1168576 62.5  1168576  62.5
Vcells 958914  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins              | 0.031062| 0.0336255| 0.0354773| 0.034888| 0.0359790| 0.061256|
|2  |colMins(mc.cores=2L) | 0.034747| 0.0373720| 0.0430658| 0.038896| 0.0401185| 0.094964|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.118634| 1.111418| 1.213898| 1.114882| 1.115053| 1.550281|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.032225| 0.035263| 0.0639072| 0.0369775| 0.0820500| 0.193229|
|1  |rowMins              | 0.047045| 0.050170| 0.0581905| 0.0520575| 0.0528455| 0.105613|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMins              | 1.459891| 1.422738| 0.9105464| 1.407816| 0.6440646| 0.5465691|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colMins | 31.062| 33.6255| 35.47730| 34.8880| 35.9790|  61.256|
|2  |rowMins | 47.045| 50.1700| 58.19046| 52.0575| 52.8455| 105.613|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.514552| 1.492022| 1.640217| 1.492132| 1.468787| 1.724125|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622529 33.3    1168576 62.5  1168576  62.5
Vcells 954263  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622523 33.3    1168576 62.5  1168576  62.5
Vcells 1004306  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMins(mc.cores=2L) | 0.136552| 0.2635915| 0.2961441| 0.2816385| 0.3229495| 0.601971|
|1  |colMins              | 0.166184| 0.2902885| 0.3065438| 0.3057605| 0.3231765| 0.372770|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMins              | 1.217002| 1.101282| 1.035117| 1.085649| 1.000703| 0.6192491|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.199705| 0.2652660| 0.3158162| 0.293653| 0.3303435| 0.764340|
|1  |rowMins              | 0.287860| 0.4548295| 0.4610600| 0.481245| 0.5076410| 0.594645|


|   |expr                 |      min|       lq|   mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|------:|--------:|--------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins              | 1.441426| 1.714617| 1.4599| 1.638822| 1.536706| 0.7779849|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 166.184| 290.2885| 306.5438| 305.7605| 323.1765| 372.770|
|2  |rowMins | 287.860| 454.8295| 461.0600| 481.2450| 507.6410| 594.645|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.732176| 1.566819| 1.504059| 1.573928| 1.570786| 1.595206|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622567 33.3    1168576 62.5  1168576  62.5
Vcells 954744  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622561 33.3    1168576 62.5  1168576  62.5
Vcells 1004787  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.121473| 0.1438745| 0.1562165| 0.1499865| 0.1736785| 0.187403|
|2  |colMins(mc.cores=2L) | 0.138202| 0.2039310| 0.2426427| 0.2362840| 0.2845445| 0.403755|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.137718| 1.417423| 1.553246| 1.575368| 1.63834| 2.154475|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.221016| 0.2349055| 0.2516417| 0.2627155| 0.2691630| 0.279918|
|2  |rowMins(mc.cores=2L) | 0.285681| 0.3236800| 0.3632156| 0.3591720| 0.3803545| 0.719577|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.292581| 1.377916| 1.443384| 1.367152| 1.413101| 2.570671|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 121.473| 143.8745| 156.2165| 149.9865| 173.6785| 187.403|
|2  |rowMins | 221.016| 234.9055| 251.6417| 262.7155| 269.1630| 279.918|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.819466| 1.632711| 1.610852| 1.751594| 1.549777| 1.493669|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x100,benchmark.png)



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
Ncells  622611 33.3    1168576 62.5  1168576  62.5
Vcells 1071064  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622596 33.3    1168576 62.5  1168576  62.5
Vcells 1071192  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.003223| 0.0037035| 0.0048182| 0.0048185| 0.0059070| 0.006774|
|2  |colMins(mc.cores=2L) | 0.014146| 0.0149780| 0.0215572| 0.0167875| 0.0179295| 0.190587|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colMins(mc.cores=2L) | 4.389079| 4.044282| 4.474099| 3.483968| 3.035297| 28.13508|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.003557| 0.0040735| 0.0052036| 0.0046760| 0.0062555| 0.009325|
|2  |rowMins(mc.cores=2L) | 0.014231| 0.0152290| 0.0189402| 0.0168855| 0.0187440| 0.084692|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 4.000843| 3.738554| 3.639791| 3.611099| 2.996403| 9.082252|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|   max|
|:--|:-------|-----:|------:|-------:|------:|------:|-----:|
|2  |rowMins | 3.557| 4.0735| 5.20364| 4.6760| 6.2555| 9.325|
|1  |colMins | 3.223| 3.7035| 4.81823| 4.8185| 5.9070| 6.774|


|   |expr    |       min|       lq|      mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowMins | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMins | 0.9061006| 0.909169| 0.9259345| 1.030475| 0.944289| 0.7264343|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622638 33.3    1168576 62.5  1168576  62.5
Vcells 1071074  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622632 33.3    1168576 62.5  1168576  62.5
Vcells 1081117  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.040882| 0.0436195| 0.0455233| 0.0439415| 0.0460765| 0.070727|
|2  |colMins(mc.cores=2L) | 0.045906| 0.0480665| 0.0600897| 0.0498580| 0.0688690| 0.117795|


|   |expr                 |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins              | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.12289| 1.10195| 1.319978| 1.134645| 1.494666| 1.665488|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.040367| 0.043451| 0.0523738| 0.0450990| 0.0612620| 0.115423|
|1  |rowMins              | 0.061072| 0.065024| 0.0668005| 0.0667195| 0.0673255| 0.082752|


|   |expr                 |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins              | 1.512919| 1.49649| 1.275457| 1.479401| 1.098977| 0.7169455|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins | 40.882| 43.6195| 45.52329| 43.9415| 46.0765| 70.727|
|2  |rowMins | 61.072| 65.0240| 66.80053| 66.7195| 67.3255| 82.752|


|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.49386| 1.490709| 1.467392| 1.518371| 1.461168| 1.17002|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622673 33.3    1168576 62.5  1168576  62.5
Vcells 1071868  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622667 33.3    1168576 62.5  1168576  62.5
Vcells 1081911  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.036503| 0.0402835| 0.0468927| 0.0421945| 0.0427400| 0.087632|
|2  |colMins(mc.cores=2L) | 0.043656| 0.0461120| 0.0695378| 0.0502470| 0.0770645| 0.226454|


|   |expr                 |      min|       lq|     mean|   median|     uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.195957| 1.144687| 1.482913| 1.190842| 1.8031| 2.584147|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.038750| 0.0412165| 0.0631335| 0.0518510| 0.078015| 0.175434|
|1  |rowMins              | 0.060713| 0.0661420| 0.0738336| 0.0682755| 0.077206| 0.113111|


|   |expr                 |      min|       lq|     mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMins              | 1.566787| 1.604746| 1.169484| 1.316763| 0.9896302| 0.6447496|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMins | 36.503| 40.2835| 46.89271| 42.1945| 42.740|  87.632|
|2  |rowMins | 60.713| 66.1420| 73.83359| 68.2755| 77.206| 113.111|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.663233| 1.641913| 1.574522| 1.618114| 1.806411| 1.29075|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622708 33.3    1168576 62.5  1168576  62.5
Vcells 1072825  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622702 33.3    1168576 62.5  1168576  62.5
Vcells 1082868  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMins(mc.cores=2L) | 0.053279| 0.0561325| 0.0683719| 0.058990| 0.0777825| 0.186710|
|1  |colMins              | 0.056774| 0.0611975| 0.0637198| 0.063033| 0.0635565| 0.108315|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |colMins(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins              | 1.065598| 1.090233| 0.9319579| 1.068537| 0.8171054| 0.5801243|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.048770| 0.0515285| 0.0680742| 0.063578| 0.077600| 0.181199|
|1  |rowMins              | 0.070555| 0.0767775| 0.0812526| 0.078852| 0.079755| 0.128284|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |rowMins              | 1.446689| 1.490001| 1.193589| 1.24024| 1.027771| 0.707973|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|     max|
|:--|:-------|------:|-------:|--------:|------:|-------:|-------:|
|1  |colMins | 56.774| 61.1975| 63.71976| 63.033| 63.5565| 108.315|
|2  |rowMins | 70.555| 76.7775| 81.25264| 78.852| 79.7550| 128.284|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.242734| 1.254586| 1.275156| 1.250964| 1.254868| 1.18436|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622745 33.3    1168576 62.5  1168576  62.5
Vcells 1072850  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622739 33.3    1168576 62.5  1168576  62.5
Vcells 1172893  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMins(mc.cores=2L) | 0.333431| 0.3611160| 0.3983476| 0.3789350| 0.3943640| 0.741604|
|1  |colMins              | 0.373064| 0.4069085| 0.4112594| 0.4088985| 0.4180215| 0.544629|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMins              | 1.118864| 1.126808| 1.032413| 1.079073| 1.059989| 0.7343933|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.263595| 0.4107655| 0.4625575| 0.466099| 0.4976680| 0.961550|
|1  |rowMins              | 0.562388| 0.6172805| 0.8355104| 0.845290| 0.9845155| 1.316676|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins              | 2.133531| 1.502756| 1.806285| 1.813542| 1.978258| 1.369327|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 373.064| 406.9085| 411.2594| 408.8985| 418.0215|  544.629|
|2  |rowMins | 562.388| 617.2805| 835.5104| 845.2900| 984.5155| 1316.676|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.507484| 1.517001| 2.03159| 2.067237| 2.355179| 2.417565|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622783 33.3    1168576 62.5  1168576  62.5
Vcells 1073990  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622777 33.3    1168576 62.5  1168576  62.5
Vcells 1174033  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.344911| 0.404988| 0.4173113| 0.4140060| 0.4367840| 0.484254|
|2  |colMins(mc.cores=2L) | 0.403640| 0.569969| 0.6344224| 0.6112275| 0.6636285| 1.307974|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.170273| 1.407373| 1.520262| 1.476374| 1.519352| 2.701008|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.251632| 0.3130655| 0.4013599| 0.3447385| 0.5244585| 1.041774|
|1  |rowMins              | 0.592328| 0.7330835| 0.7940169| 0.7833895| 0.8474585| 1.242591|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMins              | 2.353945| 2.34163| 1.978317| 2.272417| 1.615873| 1.192765|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 344.911| 404.9880| 417.3113| 414.0060| 436.7840|  484.254|
|2  |rowMins | 592.328| 733.0835| 794.0169| 783.3895| 847.4585| 1242.591|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.717336| 1.810136| 1.902697| 1.892218| 1.940223| 2.56599|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
Total processing time was 8.29 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMins_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:15:28 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



