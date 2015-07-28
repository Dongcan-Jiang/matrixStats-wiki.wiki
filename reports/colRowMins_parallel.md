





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
Ncells 623736 33.4    1168576 62.5  1168576  62.5
Vcells 955626  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622404 33.3    1168576 62.5  1168576  62.5
Vcells 952059  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.002390| 0.0025270| 0.0026425| 0.0025855| 0.0027165| 0.003692|
|2  |colMins(mc.cores=2L) | 0.002497| 0.0025875| 0.0029776| 0.0026570| 0.0027605| 0.026720|


|   |expr                 |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colMins(mc.cores=2L) | 1.04477| 1.023941| 1.126821| 1.027654| 1.016197| 7.23727|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.002650| 0.0027615| 0.0029006| 0.0028365| 0.0029215| 0.005098|
|2  |rowMins(mc.cores=2L) | 0.002695| 0.0028685| 0.0031446| 0.0029275| 0.0029970| 0.022627|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.016981| 1.038747| 1.084138| 1.032082| 1.025843| 4.438407|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |  min|     lq|    mean| median|     uq|   max|
|:--|:-------|----:|------:|-------:|------:|------:|-----:|
|1  |colMins | 2.39| 2.5270| 2.64246| 2.5855| 2.7165| 3.692|
|2  |rowMins | 2.65| 2.7615| 2.90058| 2.8365| 2.9215| 5.098|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMins | 1.108787| 1.092798| 1.097682| 1.09708| 1.075465| 1.380823|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622466 33.3    1168576 62.5  1168576  62.5
Vcells 953084  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622460 33.3    1168576 62.5  1168576  62.5
Vcells 958127  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.017178| 0.0174920| 0.0178763| 0.0176505| 0.0178080| 0.037339|
|2  |colMins(mc.cores=2L) | 0.017325| 0.0175495| 0.0177374| 0.0177160| 0.0178435| 0.019941|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.008557| 1.003287| 0.9922283| 1.003711| 1.001993| 0.5340529|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.026072| 0.0263180| 0.0265560| 0.0264885| 0.0266900| 0.028848|
|2  |rowMins(mc.cores=2L) | 0.026194| 0.0264575| 0.0268068| 0.0265660| 0.0267805| 0.046541|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.004679| 1.005301| 1.009443| 1.002926| 1.003391| 1.613318|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colMins | 17.178| 17.492| 17.87629| 17.6505| 17.808| 37.339|
|2  |rowMins | 26.072| 26.318| 26.55601| 26.4885| 26.690| 28.848|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.517755| 1.504574| 1.485544| 1.500722| 1.498765| 0.772597|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622501 33.3    1168576 62.5  1168576  62.5
Vcells 953322  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622495 33.3    1168576 62.5  1168576  62.5
Vcells 958365  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMins              | 0.013767| 0.0138930| 0.0142118| 0.013947| 0.014040| 0.034224|
|2  |colMins(mc.cores=2L) | 0.013885| 0.0139915| 0.0141541| 0.014051| 0.014168| 0.017852|


|   |expr                 |      min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.008571| 1.00709| 0.9959414| 1.007457| 1.009117| 0.5216223|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins              | 0.036808| 0.0369695| 0.0375433| 0.0370575| 0.037447| 0.056594|
|2  |rowMins(mc.cores=2L) | 0.036809| 0.0370415| 0.0373543| 0.0371090| 0.037286| 0.039891|


|   |expr                 |      min|       lq|      mean|  median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|-------:|---------:|---------:|
|1  |rowMins              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowMins(mc.cores=2L) | 1.000027| 1.001948| 0.9949661| 1.00139| 0.9957006| 0.7048627|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins | 13.767| 13.8930| 14.21175| 13.9470| 14.040| 34.224|
|2  |rowMins | 36.808| 36.9695| 37.54333| 37.0575| 37.447| 56.594|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 2.67364| 2.661016| 2.641711| 2.657023| 2.667165| 1.653635|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622536 33.3    1168576 62.5  1168576  62.5
Vcells 953893  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622530 33.3    1168576 62.5  1168576  62.5
Vcells 958936  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.029555| 0.0300710| 0.0306380| 0.0302230| 0.0303660| 0.051074|
|2  |colMins(mc.cores=2L) | 0.029765| 0.0301785| 0.0306105| 0.0302745| 0.0304415| 0.039894|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.007105| 1.003575| 0.9991018| 1.001704| 1.002486| 0.7811019|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins              | 0.046857| 0.0472355| 0.0478070| 0.047466| 0.0477215| 0.065225|
|2  |rowMins(mc.cores=2L) | 0.046819| 0.0473575| 0.0480994| 0.047581| 0.0477375| 0.069955|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 0.999189| 1.002583| 1.006115| 1.002423| 1.000335| 1.072518|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+10x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins | 29.555| 30.0710| 30.63805| 30.223| 30.3660| 51.074|
|2  |rowMins | 46.857| 47.2355| 47.80702| 47.466| 47.7215| 65.225|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.585417| 1.570799| 1.560381| 1.570526| 1.571544| 1.277069|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622573 33.3    1168576 62.5  1168576  62.5
Vcells 954289  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622567 33.3    1168576 62.5  1168576  62.5
Vcells 1004332  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.151405| 0.1525800| 0.1534584| 0.1534390| 0.1538035| 0.160475|
|2  |colMins(mc.cores=2L) | 0.151592| 0.1529575| 0.1537914| 0.1536395| 0.1540585| 0.175112|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.001235| 1.002474| 1.00217| 1.001307| 1.001658| 1.091211|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins              | 0.229609| 0.2365145| 0.2444901| 0.2502775| 0.251297| 0.316145|
|2  |rowMins(mc.cores=2L) | 0.229524| 0.2364275| 0.2443909| 0.2505520| 0.251322| 0.275125|


|   |expr                 |       min|        lq|      mean|   median|       uq|       max|
|:--|:--------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowMins              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(mc.cores=2L) | 0.9996298| 0.9996322| 0.9995944| 1.001097| 1.000099| 0.8702494|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+100x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 151.405| 152.5800| 153.4584| 153.4390| 153.8035| 160.475|
|2  |rowMins | 229.609| 236.5145| 244.4901| 250.2775| 251.2970| 316.145|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMins | 1.516522| 1.550102| 1.593201| 1.63112| 1.633884| 1.970058|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 622611 33.3    1168576 62.5  1168576  62.5
Vcells 954767  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622605 33.3    1168576 62.5  1168576  62.5
Vcells 1004810  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|     mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMins              | 0.119359| 0.1198035| 0.120423| 0.1199740| 0.1202555| 0.142113|
|2  |colMins(mc.cores=2L) | 0.119521| 0.1198520| 0.120218| 0.1199985| 0.1202905| 0.125049|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.001357| 1.000405| 0.9982979| 1.000204| 1.000291| 0.8799265|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.196155| 0.1965520| 0.1969600| 0.1968110| 0.1972375| 0.199750|
|2  |rowMins(mc.cores=2L) | 0.196293| 0.1967205| 0.1976204| 0.1971705| 0.1976015| 0.218892|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins(mc.cores=2L) | 1.000703| 1.000857| 1.003353| 1.001827| 1.001845| 1.09583|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on integer+1000x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMins | 119.359| 119.8035| 120.4230| 119.974| 120.2555| 142.113|
|2  |rowMins | 196.155| 196.5520| 196.9599| 196.811| 197.2375| 199.750|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.643404| 1.64062| 1.635568| 1.640447| 1.640154| 1.405572|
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
Ncells  622655 33.3    1168576 62.5  1168576  62.5
Vcells 1071087  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622640 33.3    1168576 62.5  1168576  62.5
Vcells 1071215  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colMins              | 0.002610| 0.002728| 0.0027967| 0.0027780| 0.002846| 0.003489|
|2  |colMins(mc.cores=2L) | 0.002674| 0.002802| 0.0031064| 0.0028785| 0.002977| 0.022283|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.024521| 1.027126| 1.11076| 1.036177| 1.046029| 6.386644|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.003005| 0.0031440| 0.0032483| 0.0032020| 0.0032655| 0.005268|
|2  |rowMins(mc.cores=2L) | 0.003143| 0.0032415| 0.0035269| 0.0033045| 0.0033805| 0.023604|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.045924| 1.031011| 1.085772| 1.032011| 1.035217| 4.480638|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|   max|
|:--|:-------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colMins | 2.610| 2.728| 2.79667|  2.778| 2.8460| 3.489|
|2  |rowMins | 3.005| 3.144| 3.24826|  3.202| 3.2655| 5.268|


|   |expr    |      min|       lq|     mean|   median|     uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowMins | 1.151341| 1.152493| 1.161474| 1.152628| 1.1474| 1.509888|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622682 33.3    1168576 62.5  1168576  62.5
Vcells 1071097  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622676 33.3    1168576 62.5  1168576  62.5
Vcells 1081140  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.042070| 0.0425740| 0.0429711| 0.0427025| 0.0428365| 0.063488|
|2  |colMins(mc.cores=2L) | 0.042315| 0.0426325| 0.0428116| 0.0427800| 0.0429110| 0.044651|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.005824| 1.001374| 0.9962887| 1.001815| 1.001739| 0.7032983|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowMins(mc.cores=2L) | 0.058862| 0.0592585| 0.0625984| 0.059605| 0.064620| 0.090127|
|1  |rowMins              | 0.058745| 0.0592670| 0.0626358| 0.063151| 0.064523| 0.080629|


|   |expr                 |       min|       lq|     mean|   median|        uq|       max|
|:--|:--------------------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowMins(mc.cores=2L) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMins              | 0.9980123| 1.000143| 1.000597| 1.059492| 0.9984989| 0.8946154|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins | 42.070| 42.574| 42.97106| 42.7025| 42.8365| 63.488|
|2  |rowMins | 58.745| 59.267| 62.63578| 63.1510| 64.5230| 80.629|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMins | 1.396363| 1.392094| 1.457627| 1.47886| 1.506262| 1.269988|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622717 33.3    1168576 62.5  1168576  62.5
Vcells 1071900  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622711 33.3    1168576 62.5  1168576  62.5
Vcells 1081943  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins              | 0.038940| 0.0391465| 0.0395372| 0.0392660| 0.039421| 0.058021|
|2  |colMins(mc.cores=2L) | 0.039098| 0.0392800| 0.0394483| 0.0393705| 0.039542| 0.041966|


|   |expr                 |      min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.004058| 1.00341| 0.9977525| 1.002661| 1.003069| 0.7232898|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowMins              | 0.060558| 0.0608550| 0.0617115| 0.060992| 0.061109| 0.086091|
|2  |rowMins(mc.cores=2L) | 0.060723| 0.0609025| 0.0612671| 0.061036| 0.061205| 0.069355|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(mc.cores=2L) | 1.002725| 1.000781| 0.9927986| 1.000721| 1.001571| 0.8056011|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x10 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|1  |colMins | 38.940| 39.1465| 39.53719| 39.266| 39.421| 58.021|
|2  |rowMins | 60.558| 60.8550| 61.71149| 60.992| 61.109| 86.091|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.555162| 1.554545| 1.560847| 1.553303| 1.550164| 1.48379|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622752 33.3    1168576 62.5  1168576  62.5
Vcells 1072855  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622746 33.3    1168576 62.5  1168576  62.5
Vcells 1082898  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMins              | 0.056652| 0.0570135| 0.0575169| 0.057141| 0.057391| 0.081081|
|2  |colMins(mc.cores=2L) | 0.056753| 0.0571215| 0.0573507| 0.057248| 0.057398| 0.060703|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(mc.cores=2L) | 1.001783| 1.001894| 0.9971101| 1.001873| 1.000122| 0.7486711|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.077203| 0.077615| 0.0796057| 0.0778585| 0.0781340| 0.108368|
|2  |rowMins(mc.cores=2L) | 0.075753| 0.077772| 0.0805470| 0.0779765| 0.0783095| 0.135428|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 0.9812183| 1.002023| 1.011824| 1.001516| 1.002246| 1.249705|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+10x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMins | 56.652| 57.0135| 57.51693| 57.1410| 57.391|  81.081|
|2  |rowMins | 77.203| 77.6150| 79.60574| 77.8585| 78.134| 108.368|


|   |expr    |      min|       lq|    mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.362759| 1.361344| 1.38404| 1.362568| 1.361433| 1.33654|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622789 33.3    1168576 62.5  1168576  62.5
Vcells 1072880  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622783 33.3    1168576 62.5  1168576  62.5
Vcells 1172923  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMins              | 0.399949| 0.4002755| 0.4016197| 0.400515| 0.400870| 0.431454|
|2  |colMins(mc.cores=2L) | 0.399926| 0.4004345| 0.4018497| 0.400652| 0.401185| 0.439823|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 0.9999425| 1.000397| 1.000573| 1.000342| 1.000786| 1.019397|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.560481| 0.561092| 0.5692812| 0.5626105| 0.5770560| 0.601727|
|2  |rowMins(mc.cores=2L) | 0.560524| 0.561110| 0.5697684| 0.5632240| 0.5772255| 0.607601|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.000077| 1.000032| 1.000856| 1.001091| 1.000294| 1.009762|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+100x1000 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMins | 399.949| 400.2755| 401.6197| 400.5150| 400.870| 431.454|
|2  |rowMins | 560.481| 561.0920| 569.2812| 562.6105| 577.056| 601.727|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.401381| 1.401765| 1.417463| 1.404718| 1.439509| 1.394649|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622827 33.3    1168576 62.5  1168576  62.5
Vcells 1074021  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `colMins(mc.cores=2L)` = colMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  622821 33.3    1168576 62.5  1168576  62.5
Vcells 1174064  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `rowMins(mc.cores=2L)` = rowMins(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins              | 0.370752| 0.3710210| 0.3731607| 0.3712235| 0.3716495| 0.418058|
|2  |colMins(mc.cores=2L) | 0.370775| 0.3712025| 0.3727139| 0.3713710| 0.3716945| 0.430259|


|   |expr                 |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colMins              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(mc.cores=2L) | 1.000062| 1.000489| 0.9988026| 1.000397| 1.000121| 1.029185|
_Table: Benchmarking of rowMins() and rowMins(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins              | 0.541920| 0.5422925| 0.5431766| 0.5424595| 0.5428850| 0.565887|
|2  |rowMins(mc.cores=2L) | 0.541922| 0.5423910| 0.5440935| 0.5426480| 0.5432405| 0.583637|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(mc.cores=2L) | 1.000004| 1.000182| 1.001688| 1.000347| 1.000655| 1.031367|
_Figure: Benchmarking of colMins() and colMins(mc.cores=2L)() on double+1000x100 data  as well as rowMins() and rowMins(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 370.752| 371.0210| 373.1607| 371.2235| 371.6495| 418.058|
|2  |rowMins | 541.920| 542.2925| 543.1766| 542.4595| 542.8850| 565.887|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.461678| 1.461622| 1.45561| 1.461275| 1.460745| 1.353609|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
Total processing time was 8.16 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:46:09 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



