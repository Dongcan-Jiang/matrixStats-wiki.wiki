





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
> data <- rmatrices(mode = mode, range = c(-1, 1), scale = 20)
```

### Results

#### 20x20 integer matrix

```r
> X <- data[["20x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612563 32.8    1168576 62.5  1168576  62.5
Vcells 1289804  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611477 32.7    1168576 62.5  1168576  62.5
Vcells 1287086  9.9    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.003855| 0.0044895| 0.0057002| 0.0049815| 0.0066955| 0.015084|
|2  |colCumprods(mc.cores=2L) | 0.014801| 0.0157040| 0.0230381| 0.0174600| 0.0187290| 0.126555|


|   |expr                     |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 3.839429| 3.49794| 4.041596| 3.504968| 2.797252| 8.390016|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.004334| 0.0049200| 0.0063018| 0.0066845| 0.0070745| 0.023361|
|2  |rowCumprods(mc.cores=2L) | 0.014810| 0.0158485| 0.0201853| 0.0175505| 0.0184245| 0.118613|


|   |expr                     |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 3.417167| 3.22124| 3.203077| 2.625552| 2.604354| 5.077394|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+20x20 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,20x20,benchmark.png)
![](figures/rowCumprods,integer,20x20,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods | 3.855| 4.4895| 5.70024| 4.9815| 6.6955| 15.084|
|2  |rowCumprods | 4.334| 4.9200| 6.30185| 6.6845| 7.0745| 23.361|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.124254| 1.09589| 1.105541| 1.341865| 1.056605| 1.548727|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,20x20,benchmark.png)

#### 200x200 integer matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611540 32.7    1168576 62.5  1168576  62.5
Vcells 1287962  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611534 32.7    1168576 62.5  1168576  62.5
Vcells 1308005 10.0    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.093363| 0.1334770| 0.1731068| 0.1520635| 0.1660095| 1.954319|
|1  |colCumprods              | 0.098127| 0.1693175| 0.2053265| 0.1954525| 0.2183515| 1.779427|


|   |expr                     |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCumprods              | 1.051027| 1.268514| 1.186126| 1.285335| 1.315295| 0.91051|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.134595| 0.1384555| 0.1498456| 0.1420650| 0.1534155| 0.189719|
|2  |rowCumprods(mc.cores=2L) | 0.094744| 0.1346670| 0.1940133| 0.1674845| 0.1991810| 1.443776|


|   |expr                     |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 0.7039192| 0.9726374| 1.294755| 1.178929| 1.298311| 7.610076|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+200x200 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,200x200,benchmark.png)
![](figures/rowCumprods,integer,200x200,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 134.595| 138.4555| 149.8456| 142.0650| 153.4155|  189.719|
|1  |colCumprods |  98.127| 169.3175| 205.3265| 195.4525| 218.3515| 1779.427|


|   |expr        |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 0.7290538| 1.222902| 1.370254| 1.375796| 1.423269| 9.379277|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,200x200,benchmark.png)

#### 2000x20 integer matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611570 32.7    1168576 62.5  1168576  62.5
Vcells 1288191  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611564 32.7    1168576 62.5  1168576  62.5
Vcells 1308234 10.0    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.096779| 0.106757| 0.1451135| 0.1166255| 0.1483050| 1.545855|
|2  |colCumprods(mc.cores=2L) | 0.084219| 0.132462| 0.1894818| 0.1827975| 0.2131405| 1.349763|


|   |expr                     |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 0.8702198| 1.240781| 1.305749| 1.567389| 1.437177| 0.8731498|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.127801| 0.1421230| 0.1850922| 0.1701095| 0.1821925| 1.311466|
|2  |rowCumprods(mc.cores=2L) | 0.115650| 0.1875365| 0.2248842| 0.2079960| 0.2441685| 0.390201|


|   |expr                     |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(mc.cores=2L) | 0.9049225| 1.319537| 1.214985| 1.222718| 1.340168| 0.2975304|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+2000x20 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,2000x20,benchmark.png)
![](figures/rowCumprods,integer,2000x20,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumprods |  96.779| 106.757| 145.1135| 116.6255| 148.3050| 1545.855|
|2  |rowCumprods | 127.801| 142.123| 185.0922| 170.1095| 182.1925| 1311.466|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.320545| 1.331276| 1.275499| 1.458596| 1.228499| 0.8483758|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,2000x20,benchmark.png)

#### 20x2000 integer matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611608 32.7    1168576 62.5  1168576  62.5
Vcells 1288803  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611602 32.7    1168576 62.5  1168576  62.5
Vcells 1308846 10.0    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.088267| 0.092017| 0.1294390| 0.108477| 0.1151015| 1.279730|
|1  |colCumprods              | 0.102572| 0.109197| 0.1102922| 0.109655| 0.1103105| 0.132947|


|   |expr                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods              | 1.162065| 1.186705| 0.8520792| 1.010859| 0.9583759| 0.1038868|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.085914| 0.0898885| 0.1354518| 0.1076935| 0.118930| 1.285661|
|1  |rowCumprods              | 0.126301| 0.1341920| 0.1363658| 0.1347585| 0.135472| 0.161160|


|   |expr                     |      min|       lq|     mean|   median|      uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |rowCumprods              | 1.470086| 1.492872| 1.006748| 1.251315| 1.13909| 0.1253519|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+20x2000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,20x2000,benchmark.png)
![](figures/rowCumprods,integer,20x2000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCumprods | 102.572| 109.197| 110.2922| 109.6550| 110.3105| 132.947|
|2  |rowCumprods | 126.301| 134.192| 136.3658| 134.7585| 135.4720| 161.160|


|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.23134| 1.228898| 1.236404| 1.228932| 1.228097| 1.212212|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,20x2000,benchmark.png)

#### 200x2000 integer matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611647 32.7    1168576 62.5  1168576  62.5
Vcells 1289206  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611641 32.7    1168576 62.5  1168576  62.5
Vcells 1489249 11.4    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.661645| 0.8191555| 1.265915| 1.069252| 1.486787| 3.216890|
|1  |colCumprods              | 0.937020| 1.0248905| 1.270328| 1.075484| 1.242703| 2.757398|


|   |expr                     |      min|       lq|     mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods              | 1.416197| 1.251155| 1.003486| 1.005829| 0.8358312| 0.8571627|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods(mc.cores=2L) | 0.726298| 0.766195| 1.565080| 0.811307| 1.241195| 42.853662|
|1  |rowCumprods              | 1.217572| 1.269586| 1.525059| 1.311946| 1.343727|  3.268852|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowCumprods              | 1.676408| 1.657002| 0.9744287| 1.617077| 1.082607| 0.0762794|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+200x2000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,200x2000,benchmark.png)
![](figures/rowCumprods,integer,200x2000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods |  937.020| 1024.890| 1270.328| 1075.485| 1242.703| 2757.398|
|2  |rowCumprods | 1217.572| 1269.586| 1525.059| 1311.946| 1343.727| 3268.852|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods | 1.299409| 1.238753| 1.200524| 1.219865| 1.081294| 1.185484|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,200x2000,benchmark.png)

#### 2000x200 integer matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611681 32.7    1168576 62.5  1168576  62.5
Vcells 1289740  9.9    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611675 32.7    1168576 62.5  1168576  62.5
Vcells 1489783 11.4    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 0.942559| 1.003747| 1.195296| 1.023448| 1.052811| 2.365671|
|2  |colCumprods(mc.cores=2L) | 0.683215| 0.990783| 1.306887| 1.180077| 1.407068| 2.715594|


|   |expr                     |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 0.7248512| 0.9870844| 1.093359| 1.153041| 1.336487| 1.147917|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on integer+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|    median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|---------:|--------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.772381| 0.828491| 1.178653| 0.8614895| 1.495563| 2.843982|
|1  |rowCumprods              | 1.228716| 1.297421| 1.554609| 1.3449200| 1.424424| 2.891441|


|   |expr                     |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |rowCumprods              | 1.590816| 1.566005| 1.318971| 1.561157| 0.9524336| 1.016687|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on integer+2000x200 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,2000x200,benchmark.png)
![](figures/rowCumprods,integer,2000x200,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods |  942.559| 1003.747| 1195.295| 1023.447| 1052.811| 2365.671|
|2  |rowCumprods | 1228.716| 1297.421| 1554.609| 1344.920| 1424.425| 2891.441|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods | 1.303596| 1.292578| 1.300607| 1.314107| 1.352973| 1.22225|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,2000x200,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1), scale = 20)
```

### Results

#### 20x20 double matrix

```r
> X <- data[["20x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611728 32.7    1168576 62.5  1168576  62.5
Vcells 1751261 13.4    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611713 32.7    1168576 62.5  1168576  62.5
Vcells 1751689 13.4    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+20x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumprods              | 0.003391| 0.0038315| 0.0050989| 0.004256| 0.0059955| 0.025442|
|2  |colCumprods(mc.cores=2L) | 0.014455| 0.0163795| 0.0243978| 0.017077| 0.0188110| 0.182446|


|   |expr                     |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 4.262754| 4.274958| 4.784952| 4.012453| 3.13752| 7.171056|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+20x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.003472| 0.0039935| 0.0052938| 0.0058985| 0.0061835| 0.021625|
|2  |rowCumprods(mc.cores=2L) | 0.014644| 0.0170230| 0.0199837| 0.0177255| 0.0192080| 0.075995|


|   |expr                     |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods(mc.cores=2L) | 4.217742| 4.262677| 3.774886| 3.005086| 3.106331| 3.51422|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+20x20 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,20x20,benchmark.png)
![](figures/rowCumprods,double,20x20,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+20x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods | 3.391| 3.8315| 5.09886| 4.2560| 5.9955| 25.442|
|2  |rowCumprods | 3.472| 3.9935| 5.29385| 5.8985| 6.1835| 21.625|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.023887| 1.042281| 1.038242| 1.385926| 1.031357| 0.8499725|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+20x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,20x20,benchmark.png)

#### 200x200 double matrix

```r
> X <- data[["200x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611756 32.7    1168576 62.5  1168576  62.5
Vcells 1751272 13.4    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611750 32.7    1168576 62.5  1168576  62.5
Vcells 1791315 13.7    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+200x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.058976| 0.064582| 0.1008938| 0.0650145| 0.0657875| 1.276915|
|2  |colCumprods(mc.cores=2L) | 0.049218| 0.060361| 0.1163576| 0.0700080| 0.0755515| 1.288794|


|   |expr                     |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 0.8345429| 0.9346412| 1.153268| 1.076806| 1.148417| 1.009303|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+200x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods              | 0.040436| 0.043926| 0.0945003| 0.0444320| 0.0452840| 1.261634|
|2  |rowCumprods(mc.cores=2L) | 0.051101| 0.054026| 0.1192732| 0.0692505| 0.0853895| 1.293061|


|   |expr                     |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCumprods              | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods(mc.cores=2L) | 1.26375| 1.229932| 1.262145| 1.558573| 1.885644| 1.02491|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+200x200 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,200x200,benchmark.png)
![](figures/rowCumprods,double,200x200,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+200x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|      mean|  median|      uq|      max|
|:--|:-----------|------:|------:|---------:|-------:|-------:|--------:|
|2  |rowCumprods | 40.436| 43.926|  94.50034| 44.4320| 45.2840| 1261.634|
|1  |colCumprods | 58.976| 64.582| 100.89382| 65.0145| 65.7875| 1276.915|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.458502| 1.470245| 1.067656| 1.463236| 1.452776| 1.012112|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+200x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,200x200,benchmark.png)

#### 2000x20 double matrix

```r
> X <- data[["2000x20"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611786 32.7    1168576 62.5  1168576  62.5
Vcells 1752093 13.4    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611780 32.7    1168576 62.5  1168576  62.5
Vcells 1792136 13.7    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+2000x20 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.075217| 0.153045| 0.2171633| 0.1662480| 0.1874620| 1.953717|
|1  |colCumprods              | 0.091218| 0.151145| 0.2422220| 0.1919085| 0.2030825| 1.985842|


|   |expr                     |      min|        lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods              | 1.212731| 0.9875854| 1.115391| 1.154351| 1.083326| 1.016443|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+2000x20 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 0.098250| 0.1250345| 0.2250538| 0.1478650| 0.173990| 1.984908|
|1  |rowCumprods              | 0.098933| 0.1383115| 0.2042861| 0.1525295| 0.169387| 2.036532|


|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |rowCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |rowCumprods              | 1.006952| 1.106187| 0.9077212| 1.031546| 0.9735445| 1.026008|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+2000x20 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,2000x20,benchmark.png)
![](figures/rowCumprods,double,2000x20,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+2000x20 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 98.933| 138.3115| 204.2861| 152.5295| 169.3870| 2036.532|
|1  |colCumprods | 91.218| 151.1450| 242.2220| 191.9085| 203.0825| 1985.842|


|   |expr        |       min|       lq|   mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|------:|--------:|--------:|---------:|
|2  |rowCumprods | 1.0000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods | 0.9220179| 1.092787| 1.1857| 1.258173| 1.198926| 0.9751096|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+2000x20 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,2000x20,benchmark.png)

#### 20x2000 double matrix

```r
> X <- data[["20x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611815 32.7    1168576 62.5  1168576  62.5
Vcells 1753070 13.4    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611818 32.7    1168576 62.5  1168576  62.5
Vcells 1793128 13.7    2790672 21.3 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+20x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods              | 0.047473| 0.051635| 0.1017454| 0.0525710| 0.0562905| 1.235468|
|2  |colCumprods(mc.cores=2L) | 0.061462| 0.065384| 0.1170570| 0.0809805| 0.0935115| 1.315036|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(mc.cores=2L) | 1.294673| 1.266273| 1.150488| 1.540402| 1.661231| 1.064403|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+20x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods              | 0.040556| 0.0437955| 0.0869337| 0.044731| 0.0529325| 1.380596|
|2  |rowCumprods(mc.cores=2L) | 0.050333| 0.0627085| 0.1389714| 0.073225| 0.0888685| 1.282836|


|   |expr                     |      min|       lq|    mean|   median|       uq|     max|
|:--|:------------------------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |rowCumprods              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods(mc.cores=2L) | 1.241074| 1.431848| 1.59859| 1.637008| 1.678902| 0.92919|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+20x2000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,20x2000,benchmark.png)
![](figures/rowCumprods,double,20x2000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+20x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|      mean| median|      uq|      max|
|:--|:-----------|------:|-------:|---------:|------:|-------:|--------:|
|2  |rowCumprods | 40.556| 43.7955|  86.93374| 44.731| 52.9325| 1380.596|
|1  |colCumprods | 47.473| 51.6350| 101.74545| 52.571| 56.2905| 1235.468|


|   |expr        |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colCumprods | 1.170554| 1.179002| 1.170379| 1.17527| 1.063439| 0.8948802|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+20x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,20x2000,benchmark.png)

#### 200x2000 double matrix

```r
> X <- data[["200x2000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611863 32.7    1168576 62.5  1168576  62.5
Vcells 1753112 13.4    2790672 21.3 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611857 32.7    1168576 62.5  1168576  62.5
Vcells 2153155 16.5    3428806 26.2 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+200x2000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods              | 0.564458| 0.612775| 1.236407| 0.836092| 1.791419| 3.059401|
|2  |colCumprods(mc.cores=2L) | 0.397882| 0.460893| 1.173356| 1.567022| 1.664320| 2.721488|


|   |expr                     |       min|        lq|      mean|   median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colCumprods              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |colCumprods(mc.cores=2L) | 0.7048921| 0.7521407| 0.9490048| 1.874221| 0.9290515| 0.8895493|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+200x2000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowCumprods              | 0.418848| 0.464136| 1.2800065| 0.4880450| 1.276108| 42.999892|
|2  |rowCumprods(mc.cores=2L) | 0.433258| 0.598726| 0.8636254| 0.6606325| 0.749849|  2.481246|


|   |expr                     |      min|      lq|      mean|  median|        uq|       max|
|:--|:------------------------|--------:|-------:|---------:|-------:|---------:|---------:|
|1  |rowCumprods              | 1.000000| 1.00000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowCumprods(mc.cores=2L) | 1.034404| 1.28998| 0.6747039| 1.35363| 0.5876062| 0.0577035|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+200x2000 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,200x2000,benchmark.png)
![](figures/rowCumprods,double,200x2000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+200x2000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|  median|       uq|       max|
|:--|:-----------|-------:|-------:|--------:|-------:|--------:|---------:|
|2  |rowCumprods | 418.848| 464.136| 1280.006| 488.045| 1276.108| 42999.892|
|1  |colCumprods | 564.458| 612.775| 1236.407| 836.092| 1791.418|  3059.401|


|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.347644| 1.320249| 0.9659383| 1.713145| 1.403814| 0.071149|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+200x2000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,200x2000,benchmark.png)

#### 2000x200 double matrix

```r
> X <- data[["2000x200"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611897 32.7    1168576 62.5  1168576  62.5
Vcells 1754286 13.4    4194567 32.1 46932326 358.1
> colStats <- microbenchmark(colCumprods = colCumprods(X), `colCumprods(mc.cores=2L)` = colCumprods(X, 
+     mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611891 32.7    1168576 62.5  1168576  62.5
Vcells 2154329 16.5    4194567 32.1 46932326 358.1
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `rowCumprods(mc.cores=2L)` = rowCumprods(X, 
+     mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+2000x200 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |colCumprods(mc.cores=2L) | 0.526211| 0.572947| 0.8982475| 0.594506| 1.011038| 2.720576|
|1  |colCumprods              | 0.861642| 0.898947| 1.1677798| 0.962146| 1.067954| 2.541039|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCumprods(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods              | 1.637446| 1.568988| 1.300065| 1.618396| 1.056294| 0.9340077|
_Table: Benchmarking of rowCumprods() and rowCumprods(mc.cores=2L)() on double+2000x200 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|     mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |rowCumprods              | 0.715640| 0.7628355| 1.154221| 0.7966915| 1.280353| 3.124717|
|2  |rowCumprods(mc.cores=2L) | 0.702757| 0.8075665| 1.166910| 0.8933970| 1.073109| 3.499239|


|   |expr                     |       min|       lq|     mean|   median|        uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowCumprods              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCumprods(mc.cores=2L) | 0.9819979| 1.058638| 1.010993| 1.121384| 0.8381353| 1.119858|
_Figure: Benchmarking of colCumprods() and colCumprods(mc.cores=2L)() on double+2000x200 data  as well as rowCumprods() and rowCumprods(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,2000x200,benchmark.png)
![](figures/rowCumprods,double,2000x200,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+2000x200 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 715.640| 762.8355| 1154.221| 796.6915| 1280.353| 3124.717|
|1  |colCumprods | 861.642| 898.9470| 1167.780| 962.1460| 1067.954| 2541.039|


|   |expr        |      min|       lq|     mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods | 1.204016| 1.178428| 1.011747| 1.207677| 0.8341083| 0.8132061|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+2000x200 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,2000x200,benchmark.png)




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
Total processing time was 9.79 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:09:47 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



