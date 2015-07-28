





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks

This report benchmark the performance of colAlls() and rowAlls() against alternative methods.

## Alternative methods

* apply() + all()
* colSums() == n or rowSums() == n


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
Ncells 602302 32.2    1168576 62.5  1168576  62.5
Vcells 934091  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 601195 32.2    1168576 62.5  1168576  62.5
Vcells 931092  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.002888| 0.0035315| 0.0057114| 0.0048805| 0.0053580| 0.124215|
|3  |colSums==n | 0.005217| 0.0062630| 0.0076636| 0.0074590| 0.0080785| 0.046389|
|2  |apply+all  | 0.026754| 0.0283995| 0.0295151| 0.0292240| 0.0299605| 0.059409|


|   |expr       |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums==n | 1.80644| 1.773467| 1.341822| 1.528327| 1.507745| 0.3734573|
|2  |apply+all  | 9.26385| 8.041767| 5.167785| 5.987911| 5.591732| 0.4782756|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.002921| 0.0036850| 0.0058795| 0.0051540| 0.0055110| 0.127012|
|3  |rowSums==n | 0.004768| 0.0055905| 0.0065754| 0.0064495| 0.0071110| 0.025311|
|2  |apply+all  | 0.026971| 0.0281250| 0.0294661| 0.0292130| 0.0301445| 0.057081|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowSums==n | 1.632318| 1.517096| 1.118367| 1.251358| 1.290328| 0.1992804|
|2  |apply+all  | 9.233482| 7.632293| 5.011676| 5.668025| 5.469878| 0.4494142|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|     max|
|:--|:-------|-----:|------:|-------:|------:|-----:|-------:|
|1  |colAlls | 2.888| 3.5315| 5.71136| 4.8805| 5.358| 124.215|
|2  |rowAlls | 2.921| 3.6850| 5.87949| 5.1540| 5.511| 127.012|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 1.011427| 1.043466| 1.029438| 1.056039| 1.028555| 1.022517|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602194 32.2    1168576 62.5  1168576  62.5
Vcells 933759  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602188 32.2    1168576 62.5  1168576  62.5
Vcells 938802  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.003474| 0.0040825| 0.0057410| 0.0052780| 0.0067135| 0.025628|
|3  |colSums==n | 0.015089| 0.0160995| 0.0172892| 0.0175570| 0.0181975| 0.027004|
|2  |apply+all  | 0.213167| 0.2171595| 0.2201025| 0.2184755| 0.2206095| 0.275643|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums==n |  4.343408|  3.943539|  3.011531|  3.326449|  2.710583|  1.053691|
|2  |apply+all  | 61.360679| 53.192774| 38.338769| 41.393615| 32.860579| 10.755541|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAlls    | 0.010874| 0.0115075| 0.0130026| 0.013487| 0.0139000| 0.029296|
|3  |rowSums==n | 0.034201| 0.0351630| 0.0363560| 0.036780| 0.0370825| 0.042819|
|2  |apply+all  | 0.212634| 0.2170800| 0.2205753| 0.218382| 0.2202515| 0.285346|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|3  |rowSums==n |  3.145209|  3.055659|  2.796062|  2.72707|  2.667806| 1.461599|
|2  |apply+all  | 19.554350| 18.864219| 16.963979| 16.19204| 15.845432| 9.740101|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAlls |  3.474|  4.0825|  5.74099|  5.278|  6.7135| 25.628|
|2  |rowAlls | 10.874| 11.5075| 13.00257| 13.487| 13.9000| 29.296|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 3.130109| 2.818738| 2.264865| 2.555324| 2.070455| 1.143125|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602230 32.2    1168576 62.5  1168576  62.5
Vcells 933988  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602224 32.2    1168576 62.5  1168576  62.5
Vcells 939031  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.003135| 0.003814| 0.0052947| 0.004927| 0.0063385| 0.021868|
|3  |colSums==n | 0.015232| 0.016061| 0.0175242| 0.017414| 0.0185780| 0.028837|
|2  |apply+all  | 0.123921| 0.125192| 0.1265292| 0.125958| 0.1268055| 0.163526|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums==n |  4.858692|  4.211064|  3.309776|  3.534402|  2.930977| 1.318685|
|2  |apply+all  | 39.528230| 32.824331| 23.897465| 25.564847| 20.005601| 7.477867|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.013015| 0.0139265| 0.0153780| 0.0157180| 0.0162240| 0.033037|
|3  |rowSums==n | 0.032928| 0.0361015| 0.0374517| 0.0371845| 0.0381655| 0.056557|
|2  |apply+all  | 0.114384| 0.1175140| 0.1193561| 0.1194140| 0.1204085| 0.151294|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums==n | 2.530004| 2.592288| 2.435408| 2.365727| 2.352410| 1.711929|
|2  |apply+all  | 8.788628| 8.438158| 7.761491| 7.597277| 7.421628| 4.579532|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAlls |  3.135|  3.8140|  5.29467|  4.927|  6.3385| 21.868|
|2  |rowAlls | 13.015| 13.9265| 15.37799| 15.718| 16.2240| 33.037|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 4.151515| 3.651416| 2.904428| 3.190177| 2.559596| 1.510746|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602268 32.2    1168576 62.5  1168576  62.5
Vcells 934602  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602262 32.2    1168576 62.5  1168576  62.5
Vcells 939645  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.008290| 0.0096875| 0.0120510| 0.011228| 0.0132545| 0.030498|
|3  |colSums==n | 0.023514| 0.0245570| 0.0262974| 0.025867| 0.0270820| 0.038103|
|2  |apply+all  | 1.060025| 1.0894375| 1.1457586| 1.112755| 1.1576795| 2.278434|


|   |expr       |        min|         lq|      mean|    median|        uq|       max|
|:--|:----------|----------:|----------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums==n |   2.836429|   2.534916|  2.182171|  2.303794|  2.043231|  1.249361|
|2  |apply+all  | 127.867913| 112.458065| 95.075729| 99.105362| 87.342374| 74.707653|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.022172| 0.0236555| 0.0259054| 0.0249195| 0.0271850| 0.045949|
|3  |rowSums==n | 0.040824| 0.0424225| 0.0435756| 0.0434240| 0.0439185| 0.056179|
|2  |apply+all  | 1.052182| 1.0863450| 1.1442354| 1.1113340| 1.1519500| 2.292668|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  1.841241|  1.793346|  1.682105|  1.742571|  1.615542|  1.222638|
|2  |apply+all  | 47.455439| 45.923570| 44.169763| 44.596962| 42.374471| 49.895928|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls |  8.290|  9.6875| 12.05101| 11.2280| 13.2545| 30.498|
|2  |rowAlls | 22.172| 23.6555| 25.90540| 24.9195| 27.1850| 45.949|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 2.674548| 2.441858| 2.149646| 2.219407| 2.051001| 1.506623|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602301 32.2    1168576 62.5  1168576  62.5
Vcells 934996  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602295 32.2    1168576 62.5  1168576  62.5
Vcells 985039  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.009591| 0.0122095| 0.0163823| 0.0143700| 0.0184045| 0.038847|
|3  |colSums==n | 0.099379| 0.1000130| 0.1026570| 0.1013105| 0.1032970| 0.117376|
|2  |apply+all  | 1.947018| 1.9649325| 2.1731537| 1.9777665| 1.9988110| 4.393059|


|   |expr       |       min|         lq|       mean|     median|         uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colAlls    |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |colSums==n |  10.36169|   8.191408|   6.266348|   7.050139|   5.612595|   3.021495|
|2  |apply+all  | 203.00469| 160.934723| 132.652780| 137.631628| 108.604472| 113.086184|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAlls    | 0.073346| 0.0792205| 0.0850666| 0.0840145| 0.088867| 0.127279|
|3  |rowSums==n | 0.293817| 0.2954845| 0.3126914| 0.3058600| 0.331012| 0.345789|
|2  |apply+all  | 1.951794| 1.9860035| 2.3173079| 2.0996900| 2.221325| 4.912753|


|   |expr       |       min|       lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowSums==n |  4.005903|  3.72990|  3.675841|  3.640562|  3.724802|  2.71678|
|2  |apply+all  | 26.610776| 25.06931| 27.241095| 24.991995| 24.996061| 38.59830|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAlls |  9.591| 12.2095| 16.38227| 14.3700| 18.4045|  38.847|
|2  |rowAlls | 73.346| 79.2205| 85.06662| 84.0145| 88.8670| 127.279|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAlls | 7.647378| 6.488431| 5.192603| 5.84652| 4.828547| 3.276418|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602338 32.2    1168576 62.5  1168576  62.5
Vcells 935535  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602332 32.2    1168576 62.5  1168576  62.5
Vcells 985578  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    | 0.003752| 0.0045530| 0.0076218| 0.0065075| 0.0084325|  0.022974|
|3  |colSums==n | 0.092621| 0.0934010| 0.0952007| 0.0940765| 0.0952460|  0.114103|
|2  |apply+all  | 0.966435| 0.9719755| 1.4834297| 0.9754270| 0.9813260| 42.194145|


|   |expr       |       min|        lq|      mean|    median|        uq|         max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|-----------:|
|1  |colAlls    |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|    1.000000|
|3  |colSums==n |  24.68577|  20.51417|  12.49056|  14.45663|  11.29511|    4.966614|
|2  |apply+all  | 257.57862| 213.48023| 194.62958| 149.89274| 116.37427| 1836.604205|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.075694| 0.0780585| 0.0813969| 0.0795545| 0.0838490| 0.112096|
|3  |rowSums==n | 0.293907| 0.2943735| 0.2985686| 0.2952140| 0.2981125| 0.336469|
|2  |apply+all  | 0.979940| 0.9876895| 1.1387983| 0.9959565| 1.0724080| 2.444073|


|   |expr       |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|  1.000000|
|3  |rowSums==n |  3.882831|  3.771191|  3.66806|  3.71084|  3.55535|  3.001615|
|2  |apply+all  | 12.946072| 12.653196| 13.99069| 12.51917| 12.78975| 21.803392|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAlls |  3.752|  4.5530|  7.62181|  6.5075|  8.4325|  22.974|
|2  |rowAlls | 75.694| 78.0585| 81.39686| 79.5545| 83.8490| 112.096|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls |  1.00000|  1.00000|  1.00000|  1.00000| 1.000000| 1.000000|
|2  |rowAlls | 20.17431| 17.14441| 10.67947| 12.22505| 9.943552| 4.879255|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 4.86 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAlls')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:37:44 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



