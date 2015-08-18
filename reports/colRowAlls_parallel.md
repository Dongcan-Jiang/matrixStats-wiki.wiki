





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks on multicore processing

This report benchmark the performance of colAlls() and rowAlls() on multicore processing.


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
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602946 32.3    1168576 62.5  1168576  62.5
Vcells 933056  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602727 32.2    1168576 62.5  1168576  62.5
Vcells 932789  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.003273| 0.003766| 0.0048390| 0.0046185| 0.0057525| 0.013747|
|2  |colAlls(mc.cores=2L) | 0.014873| 0.016982| 0.0258926| 0.0179300| 0.0192670| 0.226073|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colAlls(mc.cores=2L) | 4.544149| 4.509294| 5.350806| 3.882213| 3.349326| 16.44526|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.003439| 0.0039865| 0.0049486| 0.0051025| 0.0058440| 0.009401|
|2  |rowAlls(mc.cores=2L) | 0.014746| 0.0168460| 0.0206369| 0.0178185| 0.0192435| 0.097768|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowAlls(mc.cores=2L) | 4.287874| 4.225762| 4.170273| 3.492112| 3.292864| 10.39974|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x10 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls | 3.273| 3.7660| 4.83900| 4.6185| 5.7525| 13.747|
|2  |rowAlls | 3.439| 3.9865| 4.94857| 5.1025| 5.8440|  9.401|


|   |expr    |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colAlls | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls | 1.050718| 1.05855| 1.022643| 1.104796| 1.015906| 0.6838583|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602778 32.2    1168576 62.5  1168576  62.5
Vcells 933797  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602781 32.2    1168576 62.5  1168576  62.5
Vcells 938855  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.004105| 0.0047210| 0.0058384| 0.0052035| 0.0066195| 0.023992|
|2  |colAlls(mc.cores=2L) | 0.015961| 0.0177375| 0.0220792| 0.0189165| 0.0229550| 0.110903|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 3.888185| 3.757149| 3.781703| 3.635342| 3.467785| 4.622499|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAlls              | 0.010950| 0.0114690| 0.0126786| 0.0128900| 0.013357| 0.023061|
|2  |rowAlls(mc.cores=2L) | 0.019646| 0.0224175| 0.0254855| 0.0237245| 0.024480| 0.094269|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.794155| 1.954617| 2.010121| 1.840535| 1.832747| 4.087811|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x100 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAlls |  4.105|  4.721|  5.83843|  5.2035|  6.6195| 23.992|
|2  |rowAlls | 10.950| 11.469| 12.67860| 12.8900| 13.3570| 23.061|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls | 2.667479| 2.429358| 2.171577| 2.477179| 2.017826| 0.9611954|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602822 32.2    1168576 62.5  1168576  62.5
Vcells 934050  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602816 32.2    1168576 62.5  1168576  62.5
Vcells 939093  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.003296| 0.0038335| 0.0050049| 0.0047730| 0.0056895| 0.022000|
|2  |colAlls(mc.cores=2L) | 0.014643| 0.0158180| 0.0200744| 0.0173235| 0.0194375| 0.069809|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 4.442658| 4.126255| 4.010921| 3.629478| 3.416381| 3.173136|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.010426| 0.0120065| 0.0133968| 0.0133905| 0.0139020| 0.030326|
|2  |rowAlls(mc.cores=2L) | 0.019080| 0.0211995| 0.0269462| 0.0225060| 0.0244445| 0.076161|


|   |expr                 |     min|       lq|   mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.00000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 1.83004| 1.765669| 2.0114| 1.680744| 1.758344| 2.511409|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x10 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls |  3.296|  3.8335|  5.00493|  4.7730|  5.6895| 22.000|
|2  |rowAlls | 10.426| 12.0065| 13.39676| 13.3905| 13.9020| 30.326|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 3.163228| 3.131994| 2.676713| 2.805468| 2.443449| 1.378454|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602857 32.2    1168576 62.5  1168576  62.5
Vcells 934626  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602851 32.2    1168576 62.5  1168576  62.5
Vcells 939669  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.012950| 0.0134680| 0.0148322| 0.0145215| 0.0153895| 0.033950|
|2  |colAlls(mc.cores=2L) | 0.020053| 0.0218685| 0.0262232| 0.0229115| 0.0243950| 0.088475|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 1.548494| 1.623738| 1.767993| 1.577764| 1.585172| 2.606038|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.023758| 0.0244065| 0.0263128| 0.0255865| 0.0264735| 0.051723|
|2  |rowAlls(mc.cores=2L) | 0.022830| 0.0249180| 0.0328498| 0.0268870| 0.0297145| 0.103031|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 0.9609395| 1.020957| 1.248437| 1.050828| 1.122424| 1.991977|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 10x1000 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls | 12.950| 13.4680| 14.83220| 14.5215| 15.3895| 33.950|
|2  |rowAlls | 23.758| 24.4065| 26.31277| 25.5865| 26.4735| 51.723|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 1.834595| 1.812184| 1.77403| 1.761974| 1.720231| 1.523505|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602894 32.2    1168576 62.5  1168576  62.5
Vcells 935010  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602888 32.2    1168576 62.5  1168576  62.5
Vcells 985053  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls              | 0.015364| 0.0162585| 0.0170556| 0.0167955| 0.0173685| 0.028670|
|2  |colAlls(mc.cores=2L) | 0.021322| 0.0222735| 0.0292655| 0.0242830| 0.0325245| 0.105637|


|   |expr                 |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 1.38779| 1.36996| 1.715893| 1.445804| 1.872614| 3.684583|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(mc.cores=2L) | 0.050638| 0.0564710| 0.0947326| 0.0773970| 0.1139155| 0.298085|
|1  |rowAlls              | 0.074546| 0.0791405| 0.0891364| 0.0807705| 0.0921055| 0.131464|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowAlls(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowAlls              | 1.472136| 1.401436| 0.9409261| 1.043587| 0.8085423| 0.4410286|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 100x1000 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAlls | 15.364| 16.2585| 17.05556| 16.7955| 17.3685|  28.670|
|2  |rowAlls | 74.546| 79.1405| 89.13640| 80.7705| 92.1055| 131.464|


|   |expr    |      min|       lq|     mean|   median|      uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowAlls | 4.851992| 4.867638| 5.226237| 4.809056| 5.30302| 4.58542|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602932 32.3    1168576 62.5  1168576  62.5
Vcells 935469  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `colAlls(mc.cores=2L)` = colAlls(X, mc.cores = 2L), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602926 32.2    1168576 62.5  1168576  62.5
Vcells 985512  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `rowAlls(mc.cores=2L)` = rowAlls(X, mc.cores = 2L), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls              | 0.004071| 0.0046445| 0.0058325| 0.005249| 0.0065030| 0.024912|
|2  |colAlls(mc.cores=2L) | 0.015871| 0.0170745| 0.0205657| 0.018197| 0.0189605| 0.076123|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(mc.cores=2L) | 3.898551| 3.676284| 3.526064| 3.466756| 2.915654| 3.055676|
_Table: Benchmarking of rowAlls() and rowAlls(mc.cores=2L)() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls              | 0.068680| 0.0728670| 0.0849460| 0.0746535| 0.1111180| 0.117811|
|2  |rowAlls(mc.cores=2L) | 0.054597| 0.0622345| 0.0973033| 0.0888705| 0.1228865| 0.179711|


|   |expr                 |       min|        lq|     mean|  median|      uq|      max|
|:--|:--------------------|---------:|---------:|--------:|-------:|-------:|--------:|
|1  |rowAlls              | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowAlls(mc.cores=2L) | 0.7949476| 0.8540835| 1.145472| 1.19044| 1.10591| 1.525418|
_Figure: Benchmarking of colAlls() and colAlls(mc.cores=2L)() on 1000x100 data  as well as rowAlls() and rowAlls(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAlls |  4.071|  4.6445|  5.83248|  5.2490|   6.503|  24.912|
|2  |rowAlls | 68.680| 72.8670| 84.94603| 74.6535| 111.118| 117.811|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAlls | 16.87055| 15.68888| 14.56431| 14.22242| 17.08719| 4.729086|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 3.66 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAlls_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:07:09 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



