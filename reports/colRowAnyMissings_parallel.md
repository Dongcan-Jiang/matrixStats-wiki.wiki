





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks on multicore processing

This report benchmark the performance of colAnyMissings() and rowAnyMissings() on multicore processing.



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 605030 32.4    1168576 62.5  1168576  62.5
Vcells 936637  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604404 32.3    1168576 62.5  1168576  62.5
Vcells 935117  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.004563| 0.0051745| 0.0062056| 0.0064495| 0.0072115| 0.008039|
|2  |colAnyMissings(mc.cores=2L) | 0.015971| 0.0169840| 0.0232727| 0.0188980| 0.0206650| 0.118055|


|   |expr                        |     min|       lq|     mean|  median|       uq|      max|
|:--|:---------------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings              | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|2  |colAnyMissings(mc.cores=2L) | 3.50011| 3.282249| 3.750257| 2.93015| 2.865562| 14.68528|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.004526| 0.0051705| 0.0063065| 0.0065780| 0.0072075| 0.013067|
|2  |rowAnyMissings(mc.cores=2L) | 0.016247| 0.0174705| 0.0226586| 0.0189705| 0.0210645| 0.131715|


|   |expr                        |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowAnyMissings(mc.cores=2L) | 3.589704| 3.37888| 3.592915| 2.883931| 2.922581| 10.07997|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings | 4.563| 5.1745| 6.20563| 6.4495| 7.2115|  8.039|
|2  |rowAnyMissings | 4.526| 5.1705| 6.30647| 6.5780| 7.2075| 13.067|


|   |expr           |       min|       lq|    mean|   median|        uq|      max|
|:--|:--------------|---------:|--------:|-------:|--------:|---------:|--------:|
|1  |colAnyMissings | 1.0000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowAnyMissings | 0.9918913| 0.999227| 1.01625| 1.019924| 0.9994453| 1.625451|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604498 32.3    1168576 62.5  1168576  62.5
Vcells 936200  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604492 32.3    1168576 62.5  1168576  62.5
Vcells 941243  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings              | 0.011342| 0.0123235| 0.0137180| 0.0127720| 0.014421| 0.032034|
|2  |colAnyMissings(mc.cores=2L) | 0.022044| 0.0240940| 0.0282024| 0.0250665| 0.026508| 0.094800|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.943573| 1.955126| 2.055873| 1.962614| 1.838153| 2.959356|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.015598| 0.0160280| 0.0176849| 0.0175225| 0.0181645| 0.037471|
|2  |rowAnyMissings(mc.cores=2L) | 0.027860| 0.0291745| 0.0348272| 0.0301580| 0.0324580| 0.097267|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.786126| 1.820221| 1.969322| 1.721101| 1.786892| 2.595794|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 11.342| 12.3235| 13.71795| 12.7720| 14.4210| 32.034|
|2  |rowAnyMissings | 15.598| 16.0280| 17.68486| 17.5225| 18.1645| 37.471|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.375242| 1.300604| 1.289177| 1.371946| 1.259587| 1.169726|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604524 32.3    1168576 62.5  1168576  62.5
Vcells 936419  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604527 32.3    1168576 62.5  1168576  62.5
Vcells 941477  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.010332| 0.011287| 0.0132280| 0.0129675| 0.0133170| 0.045800|
|2  |colAnyMissings(mc.cores=2L) | 0.020792| 0.023384| 0.0300137| 0.0243110| 0.0256805| 0.204256|


|   |expr                        |      min|       lq|    mean|   median|     uq|      max|
|:--|:---------------------------|--------:|--------:|-------:|--------:|------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 2.012389| 2.071764| 2.26895| 1.874764| 1.9284| 4.459738|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings              | 0.013311| 0.014932| 0.0169967| 0.016570| 0.0170890| 0.034817|
|2  |rowAnyMissings(mc.cores=2L) | 0.026085| 0.029337| 0.0380126| 0.031103| 0.0428175| 0.118674|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.959657| 1.964707| 2.236473| 1.877067| 2.505559| 3.408507|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|------:|------:|
|1  |colAnyMissings | 10.332| 11.287| 13.22800| 12.9675| 13.317| 45.800|
|2  |rowAnyMissings | 13.311| 14.932| 16.99669| 16.5700| 17.089| 34.817|


|   |expr           |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.288328| 1.322938| 1.284903| 1.27781| 1.283247| 0.7601965|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604568 32.3    1168576 62.5  1168576  62.5
Vcells 937081  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604562 32.3    1168576 62.5  1168576  62.5
Vcells 942124  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings              | 0.012552| 0.0137875| 0.0153907| 0.015442| 0.0160265| 0.034808|
|2  |colAnyMissings(mc.cores=2L) | 0.024164| 0.0272750| 0.0351528| 0.029194| 0.0391975| 0.091944|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.925112| 1.978241| 2.284024| 1.890558| 2.445793| 2.641462|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.015248| 0.0161780| 0.0178789| 0.0179115| 0.0184955| 0.028806|
|2  |rowAnyMissings(mc.cores=2L) | 0.028485| 0.0313805| 0.0377382| 0.0325990| 0.0444570| 0.113421|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.868114| 1.939702| 2.110768| 1.820004| 2.403666| 3.937409|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+10x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 12.552| 13.7875| 15.39071| 15.4420| 16.0265| 34.808|
|2  |rowAnyMissings | 15.248| 16.1780| 17.87890| 17.9115| 18.4955| 28.806|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.214786| 1.173382| 1.161668| 1.159921| 1.154057| 0.8275684|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604605 32.3    1168576 62.5  1168576  62.5
Vcells 937490  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604599 32.3    1168576 62.5  1168576  62.5
Vcells 987533  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings              | 0.072177| 0.076534| 0.0919334| 0.0788380| 0.109053| 0.126391|
|2  |colAnyMissings(mc.cores=2L) | 0.071277| 0.107928| 0.1379695| 0.1321235| 0.166142| 0.337987|


|   |expr                        |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 0.9875307| 1.410197| 1.500754| 1.675886| 1.523498| 2.674138|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.094982| 0.1009545| 0.1107798| 0.1110555| 0.1149870| 0.142786|
|2  |rowAnyMissings(mc.cores=2L) | 0.118305| 0.1367255| 0.1661436| 0.1542345| 0.1737615| 0.482855|


|   |expr                        |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.245552| 1.354328| 1.499765| 1.388806| 1.51114| 3.381669|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+100x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|       lq|      mean|   median|      uq|     max|
|:--|:--------------|------:|--------:|---------:|--------:|-------:|-------:|
|1  |colAnyMissings | 72.177|  76.5340|  91.93345|  78.8380| 109.053| 126.391|
|2  |rowAnyMissings | 94.982| 100.9545| 110.77977| 111.0555| 114.987| 142.786|


|   |expr           |      min|      lq|  mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|-----:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.00000| 1.000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.315959| 1.31908| 1.205| 1.408654| 1.054414| 1.129717|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604643 32.3    1168576 62.5  1168576  62.5
Vcells 938042  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604637 32.3    1168576 62.5  1168576  62.5
Vcells 988085  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 0.068356| 0.0696250| 0.0836171| 0.070923| 0.107805| 0.121767|
|2  |colAnyMissings(mc.cores=2L) | 0.067376| 0.1145445| 0.1376961| 0.135589| 0.173846| 0.203209|


|   |expr                        |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 0.9856633| 1.645163| 1.646746| 1.911778| 1.612597| 1.668835|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings              | 0.105581| 0.1062580| 0.1113296| 0.1067965| 0.116915| 0.151899|
|2  |rowAnyMissings(mc.cores=2L) | 0.119629| 0.1284955| 0.1498472| 0.1451715| 0.163931| 0.333121|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 1.133054| 1.209278| 1.345977| 1.359328| 1.402138| 2.193043|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on integer+1000x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|      mean|   median|      uq|     max|
|:--|:--------------|-------:|-------:|---------:|--------:|-------:|-------:|
|1  |colAnyMissings |  68.356|  69.625|  83.61709|  70.9230| 107.805| 121.767|
|2  |rowAnyMissings | 105.581| 106.258| 111.32964| 106.7965| 116.915| 151.899|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.544576| 1.526147| 1.331422| 1.505809| 1.084504| 1.247456|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604687 32.3    1168576 62.5  1168576  62.5
Vcells 1054439  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604672 32.3    1168576 62.5  1168576  62.5
Vcells 1054567  8.1    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.004780| 0.0054720| 0.0064161| 0.0063555| 0.0074190| 0.008077|
|2  |colAnyMissings(mc.cores=2L) | 0.016133| 0.0172695| 0.0235714| 0.0189355| 0.0205195| 0.209586|


|   |expr                        |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |colAnyMissings(mc.cores=2L) | 3.375105| 3.155976| 3.673818| 2.979388| 2.765804| 25.9485|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.004691| 0.0055110| 0.0065172| 0.0062675| 0.0075100| 0.011737|
|2  |rowAnyMissings(mc.cores=2L) | 0.016132| 0.0186655| 0.0235279| 0.0199130| 0.0249005| 0.094415|


|   |expr                        |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 3.438926| 3.386953| 3.61013| 3.177184| 3.315646| 8.044219|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowAnyMissings | 4.691| 5.511| 6.51720| 6.2675| 7.510| 11.737|
|1  |colAnyMissings | 4.780| 5.472| 6.41605| 6.3555| 7.419|  8.077|


|   |expr           |      min|        lq|      mean|   median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowAnyMissings | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colAnyMissings | 1.018973| 0.9929232| 0.9844795| 1.014041| 0.9878828| 0.6881656|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604714 32.3    1168576 62.5  1168576  62.5
Vcells 1054449  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604708 32.3    1168576 62.5  1168576  62.5
Vcells 1064492  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings              | 0.031008| 0.0336335| 0.0356961| 0.035078| 0.0357465| 0.056920|
|2  |colAnyMissings(mc.cores=2L) | 0.033185| 0.0353800| 0.0430990| 0.037118| 0.0517830| 0.089845|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.070208| 1.051927| 1.207387| 1.058156| 1.448617| 1.578443|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 0.038331| 0.0436045| 0.0771392| 0.0722575| 0.0988625| 0.179254|
|1  |rowAnyMissings              | 0.040933| 0.0463110| 0.0719166| 0.0789785| 0.0877770| 0.106307|


|   |expr                        |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowAnyMissings(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowAnyMissings              | 1.067882| 1.062069| 0.9322955| 1.093015| 0.8878695| 0.5930523|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 31.008| 33.6335| 35.69608| 35.0780| 35.7465|  56.920|
|2  |rowAnyMissings | 40.933| 46.3110| 71.91657| 78.9785| 87.7770| 106.307|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.320079| 1.376931| 2.014691| 2.251511| 2.455541| 1.867656|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604749 32.3    1168576 62.5  1168576  62.5
Vcells 1055302  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604743 32.3    1168576 62.5  1168576  62.5
Vcells 1065345  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings              | 0.029726| 0.0326185| 0.0386203| 0.0344035| 0.0348840| 0.074323|
|2  |colAnyMissings(mc.cores=2L) | 0.032072| 0.0341085| 0.0491715| 0.0355465| 0.0695415| 0.132079|


|   |expr                        |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(mc.cores=2L) | 1.078921| 1.04568| 1.273203| 1.033223| 1.993507| 1.777095|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 0.037642| 0.0401135| 0.0466509| 0.041267| 0.0425760| 0.109541|
|1  |rowAnyMissings              | 0.038236| 0.0419530| 0.0441225| 0.043759| 0.0441025| 0.076233|


|   |expr                        |     min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowAnyMissings(mc.cores=2L) | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowAnyMissings              | 1.01578| 1.045857| 0.9458013| 1.060387| 1.035853| 0.6959312|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x10 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 29.726| 32.6185| 38.62028| 34.4035| 34.8840| 74.323|
|2  |rowAnyMissings | 38.236| 41.9530| 44.12252| 43.7590| 44.1025| 76.233|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.286281| 1.286172| 1.14247| 1.271934| 1.264262| 1.025699|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604784 32.3    1168576 62.5  1168576  62.5
Vcells 1056307  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604778 32.3    1168576 62.5  1168576  62.5
Vcells 1066350  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 0.041233| 0.0678855| 0.0940930| 0.089653| 0.116791| 0.185009|
|1  |colAnyMissings              | 0.042131| 0.0839030| 0.0863899| 0.090185| 0.097650| 0.127641|


|   |expr                        |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |colAnyMissings(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colAnyMissings              | 1.021779| 1.235949| 0.9181326| 1.005934| 0.8361089| 0.6899178|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings              | 0.043360| 0.0458600| 0.0521884| 0.0499890| 0.0579235| 0.071229|
|2  |rowAnyMissings(mc.cores=2L) | 0.039266| 0.0427345| 0.0619825| 0.0627885| 0.0757370| 0.129861|


|   |expr                        |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(mc.cores=2L) | 0.9055812| 0.9318469| 1.187667| 1.256046| 1.307535| 1.823148|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+10x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|      uq|     max|
|:--|:--------------|------:|------:|--------:|------:|-------:|-------:|
|2  |rowAnyMissings | 43.360| 45.860| 52.18844| 49.989| 57.9235|  71.229|
|1  |colAnyMissings | 42.131| 83.903| 86.38987| 90.185| 97.6500| 127.641|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings | 0.9716559| 1.829546| 1.655345| 1.804097| 1.685844| 1.791981|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604821 32.4    1168576 62.5  1168576  62.5
Vcells 1056332  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604815 32.4    1168576 62.5  1168576  62.5
Vcells 1156375  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |colAnyMissings(mc.cores=2L) | 0.184675| 0.2617505| 0.3473312| 0.290998| 0.384680| 0.816623|
|1  |colAnyMissings              | 0.272137| 0.3172315| 0.4196820| 0.428538| 0.510971| 0.611120|


|   |expr                        |    min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|------:|--------:|--------:|--------:|--------:|---------:|
|2  |colAnyMissings(mc.cores=2L) | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colAnyMissings              | 1.4736| 1.211961| 1.208305| 1.472649| 1.328301| 0.7483502|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 0.243428| 0.2738950| 0.3270221| 0.3167730| 0.3581550| 0.456441|
|1  |rowAnyMissings              | 0.373389| 0.3849195| 0.3916942| 0.3884085| 0.4047395| 0.444077|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowAnyMissings              | 1.533879| 1.405354| 1.197761| 1.226141| 1.130068| 0.9729122|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+100x1000 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowAnyMissings | 373.389| 384.9195| 391.6943| 388.4085| 404.7395| 444.077|
|1  |colAnyMissings | 272.137| 317.2315| 419.6820| 428.5380| 510.9710| 611.120|


|   |expr           |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings | 0.7288297| 0.8241502| 1.071453| 1.103318| 1.262469| 1.376158|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604859 32.4    1168576 62.5  1168576  62.5
Vcells 1057542  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `colAnyMissings(mc.cores=2L)` = colAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604853 32.4    1168576 62.5  1168576  62.5
Vcells 1157585  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `rowAnyMissings(mc.cores=2L)` = rowAnyMissings(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings              | 0.265112| 0.299527| 0.3584814| 0.328514| 0.462500| 0.486272|
|2  |colAnyMissings(mc.cores=2L) | 0.196841| 0.287658| 0.3482148| 0.358425| 0.406065| 0.640177|


|   |expr                        |       min|        lq|      mean|   median|        uq|    max|
|:--|:---------------------------|---------:|---------:|---------:|--------:|---------:|------:|
|1  |colAnyMissings              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000|
|2  |colAnyMissings(mc.cores=2L) | 0.7424824| 0.9603742| 0.9713609| 1.091049| 0.8779784| 1.3165|
_Table: Benchmarking of rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |rowAnyMissings(mc.cores=2L) | 0.262376| 0.337094| 0.4319216| 0.436180| 0.5037270| 0.939614|
|1  |rowAnyMissings              | 0.429053| 0.451737| 0.5133486| 0.470229| 0.5892155| 0.651118|


|   |expr                        |     min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings(mc.cores=2L) | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowAnyMissings              | 1.63526| 1.340092| 1.188523| 1.078062| 1.169712| 0.6929633|
_Figure: Benchmarking of colAnyMissings() and colAnyMissings(mc.cores=2L)() on double+1000x100 data  as well as rowAnyMissings() and rowAnyMissings(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|  median|       uq|     max|
|:--|:--------------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colAnyMissings | 265.112| 299.527| 358.4814| 328.514| 462.5000| 486.272|
|2  |rowAnyMissings | 429.053| 451.737| 513.3486| 470.229| 589.2155| 651.118|


|   |expr           |      min|       lq|     mean|   median|      uq|   max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|-----:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000|
|2  |rowAnyMissings | 1.618384| 1.508168| 1.432009| 1.431382| 1.27398| 1.339|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 7.77 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnyMissings_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:07:36 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



