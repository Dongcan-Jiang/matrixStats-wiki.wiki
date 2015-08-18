





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks on multicore processing

This report benchmark the performance of colDiffs() and rowDiffs() on multicore processing.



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
Ncells 615896 32.9    1168576 62.5  1168576  62.5
Vcells 947144  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614822 32.9    1168576 62.5  1168576  62.5
Vcells 944296  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.002811| 0.0034025| 0.0052451| 0.0053650| 0.005676| 0.033532|
|2  |colDiffs(mc.cores=2L) | 0.014147| 0.0164735| 0.0272794| 0.0172995| 0.018955| 0.197028|


|   |expr                  |      min|       lq|     mean|   median|     uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|------:|-------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.00000|
|2  |colDiffs(mc.cores=2L) | 5.032729| 4.841587| 5.200974| 3.224511| 3.3395| 5.87582|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.002756| 0.0034765| 0.0045641| 0.0040545| 0.0056215| 0.010234|
|2  |rowDiffs(mc.cores=2L) | 0.014120| 0.0151170| 0.0198049| 0.0166845| 0.0190740| 0.092588|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 5.123367| 4.348339| 4.339325| 4.115057| 3.393045| 9.047098|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 2.756| 3.4765| 4.56406| 4.0545| 5.6215| 10.234|
|1  |colDiffs | 2.811| 3.4025| 5.24506| 5.3650| 5.6760| 33.532|


|   |expr     |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.019956| 0.9787142| 1.149209| 1.323221| 1.009695| 3.276529|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614884 32.9    1168576 62.5  1168576  62.5
Vcells 945321  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614878 32.9    1168576 62.5  1168576  62.5
Vcells 950364  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.014803| 0.015270| 0.0176265| 0.0169935| 0.0176175| 0.044960|
|2  |colDiffs(mc.cores=2L) | 0.025755| 0.026904| 0.0352605| 0.0280430| 0.0300025| 0.128843|


|   |expr                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.73985| 1.761886| 2.000427| 1.650219| 1.702994| 2.865725|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs              | 0.016020| 0.0166720| 0.0179803| 0.0175925| 0.019132| 0.025950|
|2  |rowDiffs(mc.cores=2L) | 0.033161| 0.0361245| 0.0433426| 0.0373755| 0.046057| 0.105937|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 2.069975| 2.166777| 2.410564| 2.124513| 2.407328| 4.082351|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|   max|
|:--|:--------|------:|------:|--------:|-------:|-------:|-----:|
|1  |colDiffs | 14.803| 15.270| 17.62650| 16.9935| 17.6175| 44.96|
|2  |rowDiffs | 16.020| 16.672| 17.98029| 17.5925| 19.1320| 25.95|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.082213| 1.091814| 1.020072| 1.035249| 1.085966| 0.5771797|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614919 32.9    1168576 62.5  1168576  62.5
Vcells 945552  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614913 32.9    1168576 62.5  1168576  62.5
Vcells 950595  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.012595| 0.014081| 0.0157511| 0.0158395| 0.016285| 0.030581|
|2  |colDiffs(mc.cores=2L) | 0.023945| 0.024923| 0.0292267| 0.0263105| 0.028355| 0.076240|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.901151| 1.769974| 1.855537| 1.661069| 1.741173| 2.493051|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs              | 0.013538| 0.0147385| 0.0165064| 0.016473| 0.017029| 0.033552|
|2  |rowDiffs(mc.cores=2L) | 0.032865| 0.0338065| 0.0369850| 0.034646| 0.035473| 0.085433|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 2.427611| 2.293754| 2.240644| 2.103199| 2.083093| 2.546286|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|------:|------:|
|1  |colDiffs | 12.595| 14.0810| 15.75106| 15.8395| 16.285| 30.581|
|2  |rowDiffs | 13.538| 14.7385| 16.50641| 16.4730| 17.029| 33.552|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 1.074871| 1.046694| 1.047956| 1.039995| 1.045686| 1.097152|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614954 32.9    1168576 62.5  1168576  62.5
Vcells 946145  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614948 32.9    1168576 62.5  1168576  62.5
Vcells 951188  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.014224| 0.0150025| 0.0165492| 0.0166285| 0.017112| 0.031670|
|2  |colDiffs(mc.cores=2L) | 0.026178| 0.0299785| 0.0329822| 0.0312915| 0.032699| 0.081379|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.840411| 1.998234| 1.992983| 1.881799| 1.910881| 2.569593|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.012230| 0.013495| 0.0152914| 0.0153620| 0.0159435| 0.025741|
|2  |rowDiffs(mc.cores=2L) | 0.027402| 0.030403| 0.0441770| 0.0320125| 0.0491080| 0.279461|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 2.240556| 2.252909| 2.889013| 2.083876| 3.080127| 10.85665|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+10x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 12.230| 13.4950| 15.29139| 15.3620| 15.9435| 25.741|
|1  |colDiffs | 14.224| 15.0025| 16.54916| 16.6285| 17.1120| 31.670|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colDiffs | 1.163042| 1.111708| 1.082253| 1.082444| 1.07329| 1.230333|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614991 32.9    1168576 62.5  1168576  62.5
Vcells 946533  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614985 32.9    1168576 62.5  1168576  62.5
Vcells 996576  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colDiffs              | 0.110358| 0.1175540| 0.1517312| 0.119745| 0.123893| 1.310993|
|2  |colDiffs(mc.cores=2L) | 0.117368| 0.1374515| 0.2243947| 0.150170| 0.182169| 2.122341|


|   |expr                  |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colDiffs(mc.cores=2L) | 1.063521| 1.169263| 1.478897| 1.254082| 1.470374| 1.61888|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.106144| 0.1875200| 0.2637734| 0.1990045| 0.2152580| 2.202377|
|2  |rowDiffs(mc.cores=2L) | 0.150835| 0.1888195| 0.2481944| 0.2169385| 0.2357885| 2.023301|


|   |expr                  |      min|      lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(mc.cores=2L) | 1.421041| 1.00693| 0.9409378| 1.090119| 1.095376| 0.9186897|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+100x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|-------:|--------:|--------:|-------:|--------:|
|1  |colDiffs | 110.358| 117.554| 151.7312| 119.7450| 123.893| 1310.993|
|2  |rowDiffs | 106.144| 187.520| 263.7734| 199.0045| 215.258| 2202.377|


|   |expr     |       min|       lq|     mean|   median|       uq|     max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs | 0.9618152| 1.595182| 1.738426| 1.661902| 1.737451| 1.67993|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615029 32.9    1168576 62.5  1168576  62.5
Vcells 946994  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615023 32.9    1168576 62.5  1168576  62.5
Vcells 997037  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colDiffs              | 0.103056| 0.111227| 0.2308465| 0.148593| 0.2218755| 2.166739|
|2  |colDiffs(mc.cores=2L) | 0.115495| 0.175643| 0.2331705| 0.210165| 0.2424140| 1.449228|


|   |expr                  |      min|      lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colDiffs              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 1.120701| 1.57914| 1.010067| 1.414367| 1.092568| 0.6688521|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs              | 0.117981| 0.1378285| 0.1845943| 0.1424125| 0.1520085|  1.544041|
|2  |rowDiffs(mc.cores=2L) | 0.207071| 0.2357290| 0.7448697| 0.2537455| 0.2705620| 45.604931|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 1.755122| 1.710307| 4.035172| 1.781764| 1.779914| 29.53609|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on integer+1000x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 117.981| 137.8285| 184.5943| 142.4125| 152.0085| 1544.041|
|1  |colDiffs | 103.056| 111.2270| 230.8465| 148.5930| 221.8755| 2166.739|


|   |expr     |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 0.8734966| 0.8069957| 1.250561| 1.043399| 1.459626| 1.403291|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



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
Ncells  615073 32.9    1168576 62.5  1168576  62.5
Vcells 1063308  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615058 32.9    1168576 62.5  1168576  62.5
Vcells 1063436  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.003007| 0.0035475| 0.0051395| 0.0049260| 0.005854| 0.033146|
|2  |colDiffs(mc.cores=2L) | 0.014627| 0.0168885| 0.0304265| 0.0178595| 0.019910| 0.181399|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 4.864317| 4.760676| 5.920176| 3.625558| 3.401093| 5.472727|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs              | 0.002830| 0.003410| 0.0044351| 0.004499| 0.0054235| 0.007028|
|2  |rowDiffs(mc.cores=2L) | 0.013942| 0.014952| 0.0204852| 0.016964| 0.0197595| 0.096464|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 4.926502| 4.384751| 4.618854| 3.770616| 3.643311| 13.72567|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 2.830| 3.4100| 4.43512|  4.499| 5.4235|  7.028|
|1  |colDiffs | 3.007| 3.5475| 5.13946|  4.926| 5.8540| 33.146|


|   |expr     |      min|       lq|    mean|  median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|-------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|1  |colDiffs | 1.062544| 1.040323| 1.15881| 1.09491| 1.079377| 4.716278|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615100 32.9    1168576 62.5  1168576  62.5
Vcells 1063318  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615094 32.9    1168576 62.5  1168576  62.5
Vcells 1073361  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.012002| 0.0126895| 0.0137527| 0.0135015| 0.0142510| 0.031783|
|2  |colDiffs(mc.cores=2L) | 0.024403| 0.0261590| 0.0489942| 0.0276990| 0.0292055| 1.255464|


|   |expr                  |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|2  |colDiffs(mc.cores=2L) | 2.033244| 2.061468| 3.562524| 2.05155| 2.049365| 39.50112|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs              | 0.011778| 0.012674| 0.0260648| 0.0136355| 0.014254| 1.255879|
|2  |rowDiffs(mc.cores=2L) | 0.027215| 0.028219| 0.0348654| 0.0291865| 0.031439| 0.096183|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(mc.cores=2L) | 2.310664| 2.226527| 1.337646| 2.140479| 2.205627| 0.0765862|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|      max|
|:--|:--------|------:|-------:|--------:|-------:|------:|--------:|
|1  |colDiffs | 12.002| 12.6895| 13.75267| 13.5015| 14.251|   31.783|
|2  |rowDiffs | 11.778| 12.6740| 26.06477| 13.6355| 14.254| 1255.879|


|   |expr     |       min|        lq|     mean|   median|      uq|      max|
|:--|:--------|---------:|---------:|--------:|--------:|-------:|--------:|
|1  |colDiffs | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |rowDiffs | 0.9813364| 0.9987785| 1.895252| 1.009925| 1.00021| 39.51417|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615135 32.9    1168576 62.5  1168576  62.5
Vcells 1064113  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615129 32.9    1168576 62.5  1168576  62.5
Vcells 1074156  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs              | 0.011203| 0.0122750| 0.0144272| 0.0134465| 0.014141| 0.032337|
|2  |colDiffs(mc.cores=2L) | 0.023397| 0.0241185| 0.0446483| 0.0251705| 0.027492| 1.222306|


|   |expr                  |      min|       lq|     mean| median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|  1.00000|
|2  |colDiffs(mc.cores=2L) | 2.088458| 1.964847| 3.094724| 1.8719| 1.944134| 37.79899|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.012379| 0.0138795| 0.0153706| 0.0151875| 0.0157575| 0.031555|
|2  |rowDiffs(mc.cores=2L) | 0.028321| 0.0307595| 0.0470325| 0.0315610| 0.0325230| 1.228711|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 2.287826| 2.216182| 3.059904| 2.078091| 2.063969| 38.93871|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x10 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colDiffs | 11.203| 12.2750| 14.42722| 13.4465| 14.1410| 32.337|
|2  |rowDiffs | 12.379| 13.8795| 15.37057| 15.1875| 15.7575| 31.555|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.104972| 1.130713| 1.065387| 1.129476| 1.114313| 0.9758172|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615170 32.9    1168576 62.5  1168576  62.5
Vcells 1065063  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615164 32.9    1168576 62.5  1168576  62.5
Vcells 1075106  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.011825| 0.012487| 0.0255277| 0.0137550| 0.0142395| 1.203208|
|2  |colDiffs(mc.cores=2L) | 0.023889| 0.025232| 0.0298752| 0.0268625| 0.0283890| 0.079781|


|   |expr                  |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |colDiffs(mc.cores=2L) | 2.020211| 2.020662| 1.170308| 1.952926| 1.99368| 0.0663069|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.010706| 0.0112925| 0.0127244| 0.0126670| 0.0134305| 0.022490|
|2  |rowDiffs(mc.cores=2L) | 0.026029| 0.0283835| 0.0463589| 0.0294995| 0.0435185| 1.241137|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(mc.cores=2L) | 2.431253| 2.513482| 3.643299| 2.328847| 3.240274| 55.18617|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+10x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|      max|
|:--|:--------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowDiffs | 10.706| 11.2925| 12.72442| 12.667| 13.4305|   22.490|
|1  |colDiffs | 11.825| 12.4870| 25.52767| 13.755| 14.2395| 1203.208|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs | 1.104521| 1.105778| 2.006195| 1.085892| 1.060236| 53.49969|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615207 32.9    1168576 62.5  1168576  62.5
Vcells 1065088  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615201 32.9    1168576 62.5  1168576  62.5
Vcells 1165131  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.084445| 0.0940260| 0.2374219| 0.1334325| 0.1436785| 1.814599|
|2  |colDiffs(mc.cores=2L) | 0.099227| 0.1873735| 0.2875815| 0.2146670| 0.2476650| 2.000015|


|   |expr                  |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colDiffs(mc.cores=2L) | 1.175049| 1.992784| 1.211268| 1.608806| 1.723744| 1.10218|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs              | 0.084282| 0.0897465| 0.1393863| 0.0952215| 0.1030745| 1.505172|
|2  |rowDiffs(mc.cores=2L) | 0.142127| 0.1663670| 0.3568603| 0.1892295| 0.3036240| 1.801700|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(mc.cores=2L) | 1.686327| 1.853744| 2.560225| 1.987256| 2.945675| 1.197006|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+100x1000 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|   median|       uq|      max|
|:--|:--------|------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 84.282| 89.7465| 139.3863|  95.2215| 103.0745| 1505.172|
|1  |colDiffs | 84.445| 94.0260| 237.4219| 133.4325| 143.6785| 1814.599|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.001934| 1.047684| 1.703337| 1.401285| 1.393929| 1.205576|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615245 32.9    1168576 62.5  1168576  62.5
Vcells 1066224  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `colDiffs(mc.cores=2L)` = colDiffs(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615239 32.9    1168576 62.5  1168576  62.5
Vcells 1166267  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `rowDiffs(mc.cores=2L)` = rowDiffs(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs              | 0.079298| 0.0882385| 0.1821356| 0.1034035| 0.1217875| 1.432129|
|2  |colDiffs(mc.cores=2L) | 0.113263| 0.1881245| 0.3099749| 0.2194765| 0.2552885| 1.706655|


|   |expr                  |      min|    lq|     mean|   median|      uq|      max|
|:--|:---------------------|--------:|-----:|--------:|--------:|-------:|--------:|
|1  |colDiffs              | 1.000000| 1.000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colDiffs(mc.cores=2L) | 1.428321| 2.132| 1.701891| 2.122525| 2.09618| 1.191691|
_Table: Benchmarking of rowDiffs() and rowDiffs(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs              | 0.086706| 0.0934935| 0.1909558| 0.1103700| 0.128587| 1.486664|
|2  |rowDiffs(mc.cores=2L) | 0.145340| 0.2356655| 0.3849517| 0.2814715| 0.329082| 1.933927|


|   |expr                  |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowDiffs              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs(mc.cores=2L) | 1.676239| 2.520662| 2.015921| 2.550254| 2.559217| 1.30085|
_Figure: Benchmarking of colDiffs() and colDiffs(mc.cores=2L)() on double+1000x100 data  as well as rowDiffs() and rowDiffs(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|   median|       uq|      max|
|:--|:--------|------:|-------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 79.298| 88.2385| 182.1355| 103.4035| 121.7875| 1432.129|
|2  |rowDiffs | 86.706| 93.4935| 190.9557| 110.3700| 128.5870| 1486.664|


|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs | 1.09342| 1.059554| 1.048427| 1.067372| 1.055831| 1.03808|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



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
Total processing time was 7.84 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowDiffs_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:11:08 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



