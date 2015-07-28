





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks

This report benchmark the performance of colAnyMissings() and rowAnyMissings() against alternative methods.

## Alternative methods

* colAnyMissings() and rowAnyMissings()
* apply() + anyMissing()
* colSums() + is.na() and rowSums() + is.na()

where

```r
> colAnyMissings <- function(x, ...) colAnys(x, value = NA)
```

and

```r
> rowAnyMissings <- function(x, ...) rowAnys(x, value = NA)
```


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
Ncells 604691 32.3    1168576 62.5  1168576  62.5
Vcells 938498  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603535 32.3    1168576 62.5  1168576  62.5
Vcells 935421  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.003282| 0.0039875| 0.0058207| 0.0048880| 0.0051190| 0.113079|
|3  |colSums          | 0.004931| 0.0054655| 0.0066467| 0.0067905| 0.0073355| 0.022286|
|2  |apply+anyMissing | 0.050361| 0.0516385| 0.0530458| 0.0521330| 0.0527360| 0.103792|


|   |expr             |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colSums          |  1.502438|  1.370658| 1.141900|  1.389218|  1.432995| 0.1970835|
|2  |apply+anyMissing | 15.344607| 12.950094| 9.113261| 10.665507| 10.302012| 0.9178716|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.003430| 0.0042525| 0.0058814| 0.0049625| 0.0052725| 0.114789|
|3  |rowSums          | 0.004224| 0.0049660| 0.0059450| 0.0059810| 0.0063685| 0.017303|
|2  |apply+anyMissing | 0.050752| 0.0516560| 0.0531709| 0.0521370| 0.0527435| 0.098688|


|   |expr             |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|
|3  |rowSums          |  1.231487|  1.167784| 1.010817|  1.205239|  1.207871| 0.1507374|
|2  |apply+anyMissing | 14.796501| 12.147208| 9.040528| 10.506196| 10.003509| 0.8597339|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|     max|
|:--|:--------------|-----:|------:|-------:|------:|------:|-------:|
|1  |colAnyMissings | 3.282| 3.9875| 5.82073| 4.8880| 5.1190| 113.079|
|2  |rowAnyMissings | 3.430| 4.2525| 5.88139| 4.9625| 5.2725| 114.789|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.045095| 1.066458| 1.010421| 1.015241| 1.029986| 1.015122|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603798 32.3    1168576 62.5  1168576  62.5
Vcells 936987  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603792 32.3    1168576 62.5  1168576  62.5
Vcells 942030  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.010121| 0.0107040| 0.0118055| 0.0117685| 0.012306| 0.032858|
|3  |colSums          | 0.013715| 0.0148610| 0.0160258| 0.0163465| 0.016796| 0.024513|
|2  |apply+anyMissing | 0.432846| 0.4401205| 0.4506632| 0.4435515| 0.452744| 0.548291|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |colSums          |  1.355103|  1.388359|  1.357489|  1.389004|  1.364863|  0.7460284|
|2  |apply+anyMissing | 42.767118| 41.117386| 38.173967| 37.689723| 36.790509| 16.6866821|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.013024| 0.0136005| 0.0147107| 0.0148700| 0.0151325| 0.024110|
|3  |rowSums          | 0.030489| 0.0312080| 0.0323102| 0.0326640| 0.0329775| 0.038181|
|2  |apply+anyMissing | 0.431920| 0.4383125| 0.4443974| 0.4406725| 0.4444345| 0.524250|


|   |expr             |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|3  |rowSums          |  2.340986|  2.294621|  2.196381|  2.196638|  2.17925|  1.583617|
|2  |apply+anyMissing | 33.163391| 32.227675| 30.209211| 29.635003| 29.36954| 21.744090|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 10.121| 10.7040| 11.80551| 11.7685| 12.3060| 32.858|
|2  |rowAnyMissings | 13.024| 13.6005| 14.71066| 14.8700| 15.1325| 24.110|


|   |expr           |      min|     lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.286829| 1.2706| 1.246084| 1.263543| 1.229685| 0.7337635|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603825 32.3    1168576 62.5  1168576  62.5
Vcells 937460  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603828 32.3    1168576 62.5  1168576  62.5
Vcells 942518  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.010293| 0.0108195| 0.0119446| 0.0120630| 0.012432| 0.019639|
|3  |colSums          | 0.014883| 0.0156450| 0.0169195| 0.0168220| 0.017938| 0.027329|
|2  |apply+anyMissing | 0.162196| 0.1646340| 0.1667951| 0.1654125| 0.166333| 0.220868|


|   |expr             |       min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.445934|  1.44600|  1.416501|  1.394512|  1.442889|  1.391568|
|2  |apply+anyMissing | 15.757894| 15.21641| 13.964121| 13.712385| 13.379424| 11.246398|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.013652| 0.0141165| 0.0150342| 0.0149525| 0.0154775| 0.035519|
|3  |rowSums          | 0.030804| 0.0313895| 0.0326714| 0.0324830| 0.0333650| 0.043853|
|2  |apply+anyMissing | 0.145239| 0.1467975| 0.1485212| 0.1476100| 0.1486780| 0.181030|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums          |  2.256373|  2.223604| 2.173137| 2.172413| 2.155710| 1.234635|
|2  |apply+anyMissing | 10.638661| 10.399001| 9.878899| 9.871928| 9.606073| 5.096709|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 10.293| 10.8195| 11.94455| 12.0630| 12.4320| 19.639|
|2  |rowAnyMissings | 13.652| 14.1165| 15.03419| 14.9525| 15.4775| 35.519|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.326338| 1.304728| 1.258665| 1.239534| 1.244973| 1.808595|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603872 32.3    1168576 62.5  1168576  62.5
Vcells 938181  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603866 32.3    1168576 62.5  1168576  62.5
Vcells 943224  7.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.011522| 0.0124015| 0.0140836| 0.0138950| 0.0150645| 0.019289|
|3  |colSums          | 0.018789| 0.0199920| 0.0221642| 0.0211145| 0.0230235| 0.031172|
|2  |apply+anyMissing | 3.115929| 3.1661770| 3.2755739| 3.2078490| 3.2592580| 4.385229|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |colSums          |   1.630707|   1.612063|   1.573757|   1.519575|   1.528328|   1.616051|
|2  |apply+anyMissing | 270.432998| 255.305971| 232.579902| 230.863548| 216.353546| 227.343512|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   | 0.013690| 0.0143995| 0.0163162| 0.0157120| 0.017571| 0.037033|
|3  |rowSums          | 0.033698| 0.0353355| 0.0367574| 0.0366445| 0.037535| 0.047544|
|2  |apply+anyMissing | 3.097792| 3.1649665| 3.2835861| 3.2057295| 3.245607| 4.496671|


|   |expr             |        min|         lq|       mean|     median|        uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|
|3  |rowSums          |   2.461505|   2.453939|   2.252818|   2.332262|   2.13619|   1.283828|
|2  |apply+anyMissing | 226.281373| 219.796972| 201.247359| 204.030645| 184.71382| 121.423352|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAnyMissings | 11.522| 12.4015| 14.08365| 13.895| 15.0645| 19.289|
|2  |rowAnyMissings | 13.690| 14.3995| 16.31617| 15.712| 17.5710| 37.033|


|   |expr           |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.188162| 1.16111| 1.158519| 1.130767| 1.166384| 1.919903|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603905 32.3    1168576 62.5  1168576  62.5
Vcells 938642  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603899 32.3    1168576 62.5  1168576  62.5
Vcells 988685  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings   | 0.068830| 0.0695930| 0.0726246| 0.071423| 0.0747490| 0.085655|
|3  |colSums          | 0.094769| 0.0957755| 0.1004389| 0.098496| 0.1041565| 0.118824|
|2  |apply+anyMissing | 4.129178| 4.1896550| 4.5043065| 4.232712| 4.3654740| 7.488501|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.376856|  1.376223|  1.382988|  1.379052|  1.393417|  1.387239|
|2  |apply+anyMissing | 59.990963| 60.202247| 62.021816| 59.262597| 58.401771| 87.426315|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings   | 0.090857| 0.0917480| 0.0948459| 0.093556| 0.0965585| 0.115179|
|3  |rowSums          | 0.261890| 0.2630485| 0.2690613| 0.266517| 0.2701975| 0.318880|
|2  |apply+anyMissing | 4.161176| 4.2078730| 4.5052790| 4.248611| 4.3537325| 6.925416|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowSums          |  2.882442|  2.867076|  2.836827|  2.848743|  2.798278|  2.76856|
|2  |apply+anyMissing | 45.799179| 45.863376| 47.501056| 45.412496| 45.089065| 60.12742|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|      uq|     max|
|:--|:--------------|------:|------:|--------:|------:|-------:|-------:|
|1  |colAnyMissings | 68.830| 69.593| 72.62455| 71.423| 74.7490|  85.655|
|2  |rowAnyMissings | 90.857| 91.748| 94.84587| 93.556| 96.5585| 115.179|


|   |expr           |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnyMissings | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnyMissings | 1.32002| 1.318351| 1.305975| 1.309886| 1.29177| 1.344685|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603942 32.3    1168576 62.5  1168576  62.5
Vcells 939193  7.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603936 32.3    1168576 62.5  1168576  62.5
Vcells 989236  7.6    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings   | 0.061920| 0.0625415| 0.0635747| 0.062998| 0.063509| 0.075467|
|3  |colSums          | 0.091301| 0.0918485| 0.0939308| 0.092633| 0.093803| 0.113507|
|2  |apply+anyMissing | 1.259098| 1.2680745| 1.3863574| 1.275226| 1.285468| 2.693293|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.474499|  1.468601|  1.477488|  1.470412|  1.477003|  1.504061|
|2  |apply+anyMissing | 20.334270| 20.275729| 21.806757| 20.242325| 20.240730| 35.688354|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.096452| 0.0974215| 0.1001585| 0.0982275| 0.1003115| 0.136618|
|3  |rowSums          | 0.264634| 0.2656325| 0.2724238| 0.2665530| 0.2731740| 0.325553|
|2  |apply+anyMissing | 1.275548| 1.2859440| 1.4428330| 1.2962715| 1.3289630| 3.148661|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.743686|  2.726631|  2.719928|  2.713629|  2.723257|  2.382944|
|2  |apply+anyMissing | 13.224692| 13.199797| 14.405502| 13.196625| 13.248361| 23.047190|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|      mean|  median|       uq|     max|
|:--|:--------------|------:|-------:|---------:|-------:|--------:|-------:|
|1  |colAnyMissings | 61.920| 62.5415|  63.57467| 62.9980|  63.5090|  75.467|
|2  |rowAnyMissings | 96.452| 97.4215| 100.15847| 98.2275| 100.3115| 136.618|


|   |expr           |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.557687| 1.55771| 1.575446| 1.559216| 1.579485| 1.810301|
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
Ncells  603987 32.3    1168576 62.5  1168576  62.5
Vcells 1054911  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  603972 32.3    1168576 62.5  1168576  62.5
Vcells 1055039  8.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.003609| 0.0042050| 0.0049234| 0.0050575| 0.0053470| 0.011247|
|3  |colSums          | 0.004941| 0.0054840| 0.0066868| 0.0068750| 0.0074105| 0.021839|
|2  |apply+anyMissing | 0.051097| 0.0521745| 0.0533367| 0.0527290| 0.0532935| 0.097570|


|   |expr             |       min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|3  |colSums          |  1.369077|  1.304162|  1.358164|  1.359367| 1.385917| 1.941762|
|2  |apply+anyMissing | 14.158216| 12.407729| 10.833260| 10.425902| 9.966991| 8.675202|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.003782| 0.0044230| 0.0050981| 0.0052605| 0.0054945| 0.011726|
|3  |rowSums          | 0.004220| 0.0050215| 0.0058323| 0.0059230| 0.0064095| 0.017167|
|2  |apply+anyMissing | 0.051069| 0.0519715| 0.0531521| 0.0525290| 0.0532510| 0.098108|


|   |expr             |       min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums          |  1.115812|  1.135315|  1.144016| 1.125939| 1.166530| 1.464012|
|2  |apply+anyMissing | 13.503173| 11.750283| 10.425826| 9.985553| 9.691692| 8.366706|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colAnyMissings | 3.609| 4.205| 4.92342| 5.0575| 5.3470| 11.247|
|2  |rowAnyMissings | 3.782| 4.423| 5.09812| 5.2605| 5.4945| 11.726|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.047936| 1.051843| 1.035484| 1.040138| 1.027586| 1.042589|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604014 32.3    1168576 62.5  1168576  62.5
Vcells 1055676  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604008 32.3    1168576 62.5  1168576  62.5
Vcells 1065719  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|--------:|
|3  |colSums          | 0.013192| 0.013995| 0.0151781| 0.015286| 0.0156840| 0.023255|
|1  |colAnyMissings   | 0.029890| 0.030632| 0.0318931| 0.031566| 0.0320345| 0.051956|
|2  |apply+anyMissing | 0.465619| 0.470347| 0.4984381| 0.473884| 0.4783980| 2.738638|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colAnyMissings   |  2.265767|  2.188782|  2.101254|  2.065027|  2.042495|   2.234186|
|2  |apply+anyMissing | 35.295558| 33.608217| 32.839273| 31.001178| 30.502295| 117.765556|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.030592| 0.0320115| 0.0336045| 0.0329300| 0.0332990| 0.067732|
|1  |rowAnyMissings   | 0.037992| 0.0388975| 0.0404955| 0.0399985| 0.0406315| 0.057674|
|2  |apply+anyMissing | 0.465051| 0.4691405| 0.5027064| 0.4736325| 0.4809970| 2.735776|


|   |expr             |       min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|
|3  |rowSums          |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowAnyMissings   |  1.241893|  1.21511|  1.205061|  1.214652|  1.220202|  0.851503|
|2  |apply+anyMissing | 15.201719| 14.65537| 14.959475| 14.383009| 14.444788| 40.391189|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 29.890| 30.6320| 31.89306| 31.5660| 32.0345| 51.956|
|2  |rowAnyMissings | 37.992| 38.8975| 40.49554| 39.9985| 40.6315| 57.674|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.271061| 1.269832| 1.269729| 1.267139| 1.268367| 1.110055|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604050 32.3    1168576 62.5  1168576  62.5
Vcells 1056604  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604044 32.3    1168576 62.5  1168576  62.5
Vcells 1066647  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|3  |colSums          | 0.013523| 0.0143505| 0.0154431| 0.015382| 0.0162100| 0.024607|
|1  |colAnyMissings   | 0.028547| 0.0292100| 0.0301727| 0.030387| 0.0307640| 0.037219|
|2  |apply+anyMissing | 0.175024| 0.1770965| 0.1927746| 0.178165| 0.1805175| 1.471868|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colAnyMissings   |  2.110996|  2.035469|  1.953792|  1.975491|  1.897841|  1.512537|
|2  |apply+anyMissing | 12.942690| 12.340789| 12.482874| 11.582694| 11.136181| 59.815012|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|3  |rowSums          | 0.030570| 0.0313380| 0.0323736| 0.0323185| 0.032984| 0.042275|
|1  |rowAnyMissings   | 0.037454| 0.0379345| 0.0392090| 0.0389670| 0.039351| 0.060072|
|2  |apply+anyMissing | 0.176232| 0.1782180| 0.1941670| 0.1791395| 0.180676| 1.465398|


|   |expr             |      min|       lq|    mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|-------:|--------:|--------:|---------:|
|3  |rowSums          | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.000000|
|1  |rowAnyMissings   | 1.225188| 1.210495| 1.21114| 1.205718| 1.193033|  1.420982|
|2  |apply+anyMissing | 5.764868| 5.686961| 5.99769| 5.542940| 5.477686| 34.663465|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|------:|------:|
|1  |colAnyMissings | 28.547| 29.2100| 30.17267| 30.387| 30.764| 37.219|
|2  |rowAnyMissings | 37.454| 37.9345| 39.20899| 38.967| 39.351| 60.072|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.312012| 1.298682| 1.299487| 1.282358| 1.279125| 1.614014|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604088 32.3    1168576 62.5  1168576  62.5
Vcells 1056630  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604082 32.3    1168576 62.5  1168576  62.5
Vcells 1066673  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|--------:|
|3  |colSums          | 0.016724| 0.017835| 0.0200081| 0.019055| 0.020955| 0.029814|
|1  |colAnyMissings   | 0.032554| 0.033452| 0.0354552| 0.035076| 0.036210| 0.045038|
|2  |apply+anyMissing | 3.158798| 3.212595| 3.3251401| 3.241131| 3.297602| 4.468928|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|3  |colSums          |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |colAnyMissings   |   1.946544|   1.875638|   1.772047|   1.840777|   1.727988|   1.510633|
|2  |apply+anyMissing | 188.878139| 180.128680| 166.190030| 170.093466| 157.365879| 149.893607|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.034295| 0.0359995| 0.0380716| 0.0374690| 0.0397605| 0.047107|
|1  |rowAnyMissings   | 0.039127| 0.0404895| 0.0428834| 0.0420455| 0.0444335| 0.060493|
|2  |apply+anyMissing | 3.141709| 3.2443220| 3.4161728| 3.3075155| 3.5105095| 4.728177|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |rowAnyMissings   |  1.140895|  1.124724|  1.126389|  1.122141|  1.117529|   1.284162|
|2  |apply+anyMissing | 91.608369| 90.121307| 89.730214| 88.273386| 88.291382| 100.371006|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 32.554| 33.4520| 35.45522| 35.0760| 36.2100| 45.038|
|2  |rowAnyMissings | 39.127| 40.4895| 42.88343| 42.0455| 44.4335| 60.493|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.201911| 1.210376| 1.20951| 1.198697| 1.227106| 1.343155|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604121 32.3    1168576 62.5  1168576  62.5
Vcells 1057746  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604115 32.3    1168576 62.5  1168576  62.5
Vcells 1157789  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|     mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|--------:|---------:|---------:|---------:|
|3  |colSums          | 0.083787| 0.0869085| 0.091760| 0.0916500| 0.0959565|  0.108760|
|1  |colAnyMissings   | 0.264223| 0.2661090| 0.275807| 0.2703725| 0.2778655|  0.430287|
|2  |apply+anyMissing | 4.469314| 4.5367015| 5.506404| 4.6652395| 4.9898320| 48.739318|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colAnyMissings   |  3.153508|  3.061945|  3.005741|  2.950055|  2.895744|   3.956298|
|2  |apply+anyMissing | 53.341378| 52.200895| 60.008727| 50.902777| 52.000980| 448.136429|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.261534| 0.262600| 0.2678728| 0.2660115| 0.2705575| 0.307151|
|1  |rowAnyMissings   | 0.341399| 0.342393| 0.3496902| 0.3448335| 0.3485005| 0.462613|
|2  |apply+anyMissing | 4.483578| 4.536422| 5.0552667| 4.6250080| 5.0524525| 7.356968|


|   |expr             |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|---------:|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|1  |rowAnyMissings   |  1.305371|  1.303858|  1.305434|  1.29631|  1.288083|  1.506142|
|2  |apply+anyMissing | 17.143385| 17.275029| 18.871894| 17.38650| 18.674228| 23.952284|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings | 264.223| 266.109| 275.8070| 270.3725| 277.8655| 430.287|
|2  |rowAnyMissings | 341.399| 342.393| 349.6902| 344.8335| 348.5005| 462.613|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.292087| 1.286665| 1.26788| 1.275402| 1.254206| 1.075127|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604158 32.3    1168576 62.5  1168576  62.5
Vcells 1057771  8.1    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604152 32.3    1168576 62.5  1168576  62.5
Vcells 1157814  8.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.090187| 0.090683| 0.0933343| 0.0918375| 0.0942365| 0.121401|
|1  |colAnyMissings   | 0.256919| 0.257818| 0.2605559| 0.2586515| 0.2609675| 0.289016|
|2  |apply+anyMissing | 1.560630| 1.575413| 1.8315093| 1.5835595| 1.6114650| 3.023030|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colAnyMissings   |  2.848736|  2.843069|  2.791641|  2.816404|  2.769283|  2.380672|
|2  |apply+anyMissing | 17.304379| 17.372743| 19.623110| 17.243060| 17.100221| 24.901195|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|3  |rowSums          | 0.264490| 0.2660195| 0.2778384| 0.2708700| 0.2895830|  0.329193|
|1  |rowAnyMissings   | 0.345195| 0.3474675| 0.3647862| 0.3560165| 0.3774755|  0.549613|
|2  |apply+anyMissing | 1.590032| 1.6175825| 2.3780404| 1.7379340| 1.8783580| 44.575017|


|   |expr             |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|----------:|
|3  |rowSums          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|1  |rowAnyMissings   | 1.305134| 1.306173| 1.312944| 1.314345| 1.303514|   1.669577|
|2  |apply+anyMissing | 6.011690| 6.080692| 8.559078| 6.416118| 6.486424| 135.406941|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings | 256.919| 257.8180| 260.5559| 258.6515| 260.9675| 289.016|
|2  |rowAnyMissings | 345.195| 347.4675| 364.7862| 356.0165| 377.4755| 549.613|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAnyMissings | 1.343595| 1.347724| 1.400031| 1.376433| 1.446446| 1.90167|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 12.08 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnyMissings')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:38:07 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



