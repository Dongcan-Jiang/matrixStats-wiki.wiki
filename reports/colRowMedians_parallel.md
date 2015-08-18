





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks on multicore processing

This report benchmark the performance of colMedians() and rowMedians() on multicore processing.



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
Ncells 621103 33.2    1168576 62.5  1168576  62.5
Vcells 951606  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620680 33.2    1168576 62.5  1168576  62.5
Vcells 950710  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians              | 0.007617| 0.0086635| 0.0103144| 0.010728| 0.0116995| 0.014639|
|2  |colMedians(mc.cores=2L) | 0.018955| 0.0202065| 0.0256501| 0.022091| 0.0234195| 0.141596|


|   |expr                    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 2.488513| 2.332371| 2.48683| 2.059191| 2.001752| 9.672519|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.007899| 0.0085205| 0.0102603| 0.0106795| 0.0116165| 0.017037|
|2  |rowMedians(mc.cores=2L) | 0.019068| 0.0212100| 0.0249158| 0.0224050| 0.0243820| 0.105937|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(mc.cores=2L) | 2.413976| 2.489291| 2.428364| 2.097945| 2.098911| 6.218055|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x10,benchmark.png)
![](figures/rowMedians,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|     mean|  median|      uq|    max|
|:--|:----------|-----:|------:|--------:|-------:|-------:|------:|
|2  |rowMedians | 7.899| 8.5205| 10.26032| 10.6795| 11.6165| 17.037|
|1  |colMedians | 7.617| 8.6635| 10.31438| 10.7280| 11.6995| 14.639|


|   |expr       |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians | 0.9642993| 1.016783| 1.005269| 1.004541| 1.007145| 0.8592475|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620742 33.2    1168576 62.5  1168576  62.5
Vcells 951735  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620736 33.2    1168576 62.5  1168576  62.5
Vcells 956778  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.113315| 0.124756| 0.1350086| 0.1342785| 0.1428035| 0.172588|
|1  |colMedians              | 0.177944| 0.191474| 0.1946617| 0.1933305| 0.1962275| 0.235005|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians              | 1.570348| 1.534788| 1.441847| 1.439773| 1.374108| 1.361653|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.130579| 0.1569620| 0.1783524| 0.167040| 0.197364| 0.294481|
|1  |rowMedians              | 0.175781| 0.1867435| 0.1973731| 0.192441| 0.208421| 0.239001|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.346166| 1.189737| 1.106647| 1.152065| 1.056023| 0.8116007|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x100,benchmark.png)
![](figures/rowMedians,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMedians | 175.781| 186.7435| 197.3731| 192.4410| 208.4210| 239.001|
|1  |colMedians | 177.944| 191.4740| 194.6617| 193.3305| 196.2275| 235.005|


|   |expr       |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMedians | 1.012305| 1.025332| 0.9862629| 1.004622| 0.9414958| 0.9832804|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620777 33.2    1168576 62.5  1168576  62.5
Vcells 951970  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620771 33.2    1168576 62.5  1168576  62.5
Vcells 957013  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|-------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians              | 0.16542| 0.1753520| 0.1920150| 0.1848315| 0.208774| 0.229655|
|2  |colMedians(mc.cores=2L) | 0.12356| 0.1720615| 0.2027004| 0.2002845| 0.228654| 0.334077|


|   |expr                    |       min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 0.7469472| 0.9812349| 1.055648| 1.083606| 1.095223| 1.454691|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.163398| 0.1882235| 0.2046314| 0.2045275| 0.2225470| 0.245131|
|2  |rowMedians(mc.cores=2L) | 0.150708| 0.2047680| 0.2364353| 0.2265820| 0.2631025| 0.376554|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(mc.cores=2L) | 0.9223369| 1.087898| 1.155421| 1.107832| 1.182233| 1.536134|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x10,benchmark.png)
![](figures/rowMedians,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMedians | 165.420| 175.3520| 192.0150| 184.8315| 208.774| 229.655|
|2  |rowMedians | 163.398| 188.2235| 204.6313| 204.5275| 222.547| 245.131|


|   |expr       |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 0.9877766| 1.073404| 1.065705| 1.106562| 1.065971| 1.067388|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620812 33.2    1168576 62.5  1168576  62.5
Vcells 952584  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620806 33.2    1168576 62.5  1168576  62.5
Vcells 957627  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians              | 0.201676| 0.2112300| 0.2309470| 0.2314275| 0.2459545| 0.284195|
|2  |colMedians(mc.cores=2L) | 0.161391| 0.2223375| 0.2619306| 0.2460700| 0.2871465| 0.499381|


|   |expr                    |       min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMedians              | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 0.8002489| 1.052585| 1.134159| 1.06327| 1.167478| 1.757177|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.120824| 0.152756| 0.1904340| 0.177322| 0.228450| 0.354205|
|1  |rowMedians              | 0.189664| 0.203191| 0.3026378| 0.226215| 0.410698| 0.486158|


|   |expr                    |      min|       lq|   mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|------:|-------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.0000| 1.00000| 1.000000| 1.000000|
|1  |rowMedians              | 1.569754| 1.330167| 1.5892| 1.27573| 1.797759| 1.372533|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+10x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x1000,benchmark.png)
![](figures/rowMedians,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMedians | 189.664| 203.191| 302.6378| 226.2150| 410.6980| 486.158|
|1  |colMedians | 201.676| 211.230| 230.9470| 231.4275| 245.9545| 284.195|


|   |expr       |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMedians | 1.063333| 1.039564| 0.7631135| 1.023042| 0.5988695| 0.5845733|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620849 33.2    1168576 62.5  1168576  62.5
Vcells 952985  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620843 33.2    1168576 62.5  1168576  62.5
Vcells 1003028  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.997259| 1.035115| 1.290224| 1.117523| 1.341563| 2.092774|
|1  |colMedians              | 1.749500| 1.818379| 1.847491| 1.842003| 1.869474| 1.984430|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians              | 1.754309| 1.756693| 1.431915| 1.648291| 1.393505| 0.9482295|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.969911| 1.021305| 1.162408| 1.050887| 1.120899| 2.503445|
|1  |rowMedians              | 1.714659| 1.831225| 1.880615| 1.864237| 1.897842| 2.122801|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.767852| 1.793025| 1.617862| 1.773966| 1.693142| 0.8479519|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+100x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x1000,benchmark.png)
![](figures/rowMedians,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.749500| 1.818379| 1.847491| 1.842003| 1.869474| 1.984430|
|2  |rowMedians | 1.714659| 1.831225| 1.880615| 1.864237| 1.897842| 2.122801|


|   |expr       |       min|       lq|    mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 0.9800852| 1.007065| 1.01793| 1.012071| 1.015174| 1.069728|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 620887 33.2    1168576 62.5  1168576  62.5
Vcells 953523  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620881 33.2    1168576 62.5  1168576  62.5
Vcells 1003566  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.878719| 0.949276| 1.087689| 0.978833| 1.031993| 3.703960|
|1  |colMedians              | 1.547932| 1.612265| 1.663325| 1.664041| 1.701177| 1.880104|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians              | 1.761578| 1.698416| 1.529228| 1.700025| 1.648438| 0.507593|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.90297| 0.9636505| 1.210656| 1.055182| 1.330085| 2.989097|
|1  |rowMedians              | 1.57767| 1.6781635| 1.747169| 1.735304| 1.829340| 1.904034|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMedians              | 1.747201| 1.741465| 1.443159| 1.644553| 1.375356| 0.636993|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on integer+1000x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x100,benchmark.png)
![](figures/rowMedians,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.547932| 1.612265| 1.663325| 1.664041| 1.701177| 1.880104|
|2  |rowMedians | 1.577670| 1.678163| 1.747169| 1.735304| 1.829340| 1.904034|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.019211| 1.040873| 1.050408| 1.042825| 1.075338| 1.012728|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x100,benchmark.png)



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
Ncells  620931 33.2    1168576 62.5  1168576  62.5
Vcells 1069878  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620916 33.2    1168576 62.5  1168576  62.5
Vcells 1070006  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians              | 0.010418| 0.0112415| 0.0133300| 0.0140235| 0.0145605| 0.033033|
|2  |colMedians(mc.cores=2L) | 0.019970| 0.0213485| 0.0295863| 0.0232890| 0.0248740| 0.200955|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colMedians(mc.cores=2L) | 1.916875| 1.899079| 2.219533| 1.660712| 1.70832| 6.083462|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians              | 0.010690| 0.011277| 0.0131214| 0.0137435| 0.0144430| 0.019725|
|2  |rowMedians(mc.cores=2L) | 0.020107| 0.021263| 0.0271040| 0.0233870| 0.0253095| 0.114638|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(mc.cores=2L) | 1.880917| 1.885519| 2.065636| 1.701677| 1.752371| 5.811812|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x10,benchmark.png)
![](figures/rowMedians,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowMedians | 10.690| 11.2770| 13.12137| 13.7435| 14.4430| 19.725|
|1  |colMedians | 10.418| 11.2415| 13.32996| 14.0235| 14.5605| 33.033|


|   |expr       |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians | 0.9745557| 0.996852| 1.015897| 1.020373| 1.008135| 1.674677|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620958 33.2    1168576 62.5  1168576  62.5
Vcells 1069888  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620952 33.2    1168576 62.5  1168576  62.5
Vcells 1079931  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.276907| 0.3132195| 0.3384643| 0.3238055| 0.3380725| 0.628841|
|1  |colMedians              | 0.458223| 0.4953460| 0.5015383| 0.5001630| 0.5070860| 0.545906|


|   |expr                    |     min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------|-------:|--------:|--------:|-------:|--------:|---------:|
|2  |colMedians(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colMedians              | 1.65479| 1.581466| 1.481806| 1.54464| 1.499933| 0.8681145|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.270850| 0.3044130| 0.3221434| 0.3162830| 0.329133| 0.577170|
|1  |rowMedians              | 0.455789| 0.4777035| 0.4911451| 0.4948795| 0.500899| 0.560828|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMedians              | 1.68281| 1.569261| 1.524617| 1.564673| 1.521874| 0.971686|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x100,benchmark.png)
![](figures/rowMedians,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMedians | 455.789| 477.7035| 491.1451| 494.8795| 500.899| 560.828|
|1  |colMedians | 458.223| 495.3460| 501.5383| 500.1630| 507.086| 545.906|


|   |expr       |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians | 1.00534| 1.036932| 1.021161| 1.010676| 1.012352| 0.9733929|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620993 33.2    1168576 62.5  1168576  62.5
Vcells 1070712  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620987 33.2    1168576 62.5  1168576  62.5
Vcells 1080755  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colMedians(mc.cores=2L) | 0.289265| 0.348387| 0.4680841| 0.3788035| 0.5814195| 1.106116|
|1  |colMedians              | 0.452999| 0.500590| 0.5942513| 0.6104140| 0.6889630| 0.800248|


|   |expr                    |      min|       lq|    mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians              | 1.566035| 1.436879| 1.26954| 1.611427| 1.184967| 0.7234757|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.275965| 0.3046755| 0.3287929| 0.319978| 0.3293755| 1.088337|
|1  |rowMedians              | 0.441411| 0.4805595| 0.4860344| 0.483771| 0.4936555| 0.522764|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.599518| 1.577283| 1.478239| 1.511888| 1.498762| 0.4803328|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x10 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x10,benchmark.png)
![](figures/rowMedians,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowMedians | 441.411| 480.5595| 486.0344| 483.771| 493.6555| 522.764|
|1  |colMedians | 452.999| 500.5900| 594.2513| 610.414| 688.9630| 800.248|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians | 1.026252| 1.041682| 1.222653| 1.261783| 1.395635| 1.530802|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621028 33.2    1168576 62.5  1168576  62.5
Vcells 1071694  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621022 33.2    1168576 62.5  1168576  62.5
Vcells 1081737  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians              | 0.474231| 0.4898160| 0.5056025| 0.4969815| 0.5226815| 0.560469|
|2  |colMedians(mc.cores=2L) | 0.395598| 0.4821205| 0.5369529| 0.5232545| 0.5785990| 0.935379|


|   |expr                    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(mc.cores=2L) | 0.8341884| 0.984289| 1.062006| 1.052865| 1.106982| 1.668922|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 0.262069| 0.290532| 0.3211944| 0.309481| 0.324847| 1.114808|
|1  |rowMedians              | 0.439514| 0.466180| 0.4777750| 0.477621| 0.488485| 0.536107|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians              | 1.677093| 1.604574| 1.487495| 1.543297| 1.503739| 0.4808963|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+10x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x1000,benchmark.png)
![](figures/rowMedians,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMedians | 439.514| 466.180| 477.7751| 477.6210| 488.4850| 536.107|
|1  |colMedians | 474.231| 489.816| 505.6025| 496.9815| 522.6815| 560.469|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians | 1.07899| 1.050701| 1.058244| 1.040535| 1.070005| 1.045442|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621065 33.2    1168576 62.5  1168576  62.5
Vcells 1071719  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621059 33.2    1168576 62.5  1168576  62.5
Vcells 1171762  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 2.362686| 2.398878| 2.661962| 2.452447| 2.541310| 5.239699|
|1  |colMedians              | 4.426913| 4.490818| 4.914985| 4.573297| 4.795985| 9.982910|


|   |expr                    |      min|       lq|     mean|  median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|-------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|1  |colMedians              | 1.873678| 1.872049| 1.846377| 1.86479| 1.88721| 1.905245|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 2.361677| 2.393317| 2.864247| 2.456732| 3.063675| 5.147480|
|1  |rowMedians              | 4.406284| 4.471107| 4.614073| 4.534374| 4.625330| 7.980408|


|   |expr                    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |rowMedians              | 1.865744| 1.868164| 1.61092| 1.845694| 1.509732| 1.550352|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+100x1000 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x1000,benchmark.png)
![](figures/rowMedians,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 4.406284| 4.471107| 4.614073| 4.534374| 4.625330| 7.980408|
|1  |colMedians | 4.426913| 4.490818| 4.914985| 4.573297| 4.795985| 9.982910|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians | 1.004682| 1.004409| 1.065216| 1.008584| 1.036896| 1.250927|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621103 33.2    1168576 62.5  1168576  62.5
Vcells 1072903  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `colMedians(mc.cores=2L)` = colMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  621097 33.2    1168576 62.5  1168576  62.5
Vcells 1172946  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `rowMedians(mc.cores=2L)` = rowMedians(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 2.363009| 2.421882| 2.713242| 2.459999| 2.514522| 7.128558|
|1  |colMedians              | 4.354831| 4.412222| 4.952106| 4.499296| 4.742902| 9.138769|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians              | 1.842918| 1.821815| 1.825162| 1.828983| 1.886204| 1.281994|
_Table: Benchmarking of rowMedians() and rowMedians(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 2.384010| 2.414853| 2.843716| 2.452926| 2.700563| 6.103310|
|1  |rowMedians              | 4.356255| 4.444977| 4.740116| 4.515788| 4.733498| 6.832176|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMedians(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |rowMedians              | 1.827281| 1.840682| 1.666874| 1.84098| 1.752781| 1.119421|
_Figure: Benchmarking of colMedians() and colMedians(mc.cores=2L)() on double+1000x100 data  as well as rowMedians() and rowMedians(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x100,benchmark.png)
![](figures/rowMedians,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 4.354831| 4.412222| 4.952106| 4.499296| 4.742902| 9.138769|
|2  |rowMedians | 4.356255| 4.444977| 4.740116| 4.515788| 4.733498| 6.832176|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.000327| 1.007424| 0.9571919| 1.003665| 0.998017| 0.7476035|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x100,benchmark.png)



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
Total processing time was 12.45 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMedians_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:14:46 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



