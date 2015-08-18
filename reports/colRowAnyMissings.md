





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
Ncells 604840 32.4    1168576 62.5  1168576  62.5
Vcells 938635  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603898 32.3    1168576 62.5  1168576  62.5
Vcells 936205  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.003548| 0.0041910| 0.0058848| 0.0050375| 0.0053245| 0.109265|
|3  |colSums          | 0.004777| 0.0057500| 0.0068258| 0.0069950| 0.0074795| 0.022093|
|2  |apply+anyMissing | 0.049229| 0.0505245| 0.0528241| 0.0516780| 0.0523975| 0.104678|


|   |expr             |       min|        lq|     mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|
|3  |colSums          |  1.346392|  1.371988| 1.159896|  1.388586| 1.404733| 0.2021965|
|2  |apply+anyMissing | 13.875141| 12.055476| 8.976344| 10.258660| 9.840830| 0.9580195|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.003873| 0.004529| 0.0062756| 0.0052825| 0.0056835| 0.118604|
|3  |rowSums          | 0.004520| 0.005283| 0.0063249| 0.0065125| 0.0069040| 0.019719|
|2  |apply+anyMissing | 0.053419| 0.054685| 0.0567040| 0.0552340| 0.0559525| 0.104425|


|   |expr             |       min|        lq|     mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|
|3  |rowSums          |  1.167054|  1.166483| 1.007854|  1.232844| 1.214744| 0.1662591|
|2  |apply+anyMissing | 13.792667| 12.074409| 9.035609| 10.456034| 9.844726| 0.8804509|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|     uq|     max|
|:--|:--------------|-----:|-----:|-------:|------:|------:|-------:|
|1  |colAnyMissings | 3.548| 4.191| 5.88481| 5.0375| 5.3245| 109.265|
|2  |rowAnyMissings | 3.873| 4.529| 6.27561| 5.2825| 5.6835| 118.604|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.091601| 1.080649| 1.066408| 1.048635| 1.067424| 1.085471|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604162 32.3    1168576 62.5  1168576  62.5
Vcells 937774  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604156 32.3    1168576 62.5  1168576  62.5
Vcells 942817  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.009844| 0.010564| 0.0119366| 0.0118115| 0.0123075| 0.032170|
|3  |colSums          | 0.013836| 0.014888| 0.0160397| 0.0163005| 0.0166360| 0.024339|
|2  |apply+anyMissing | 0.428195| 0.433002| 0.4417937| 0.4366730| 0.4467425| 0.526075|


|   |expr             |       min|        lq|     mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.0000000|
|3  |colSums          |  1.405526|  1.409315|  1.34374|  1.380053|  1.351696|  0.7565744|
|2  |apply+anyMissing | 43.498070| 40.988451| 37.01159| 36.970156| 36.298395| 16.3529686|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.013066| 0.0141645| 0.0150184| 0.0148870| 0.0154355| 0.024164|
|3  |rowSums          | 0.030810| 0.0324830| 0.0336594| 0.0332625| 0.0342190| 0.044660|
|2  |apply+anyMissing | 0.428317| 0.4408605| 0.4532704| 0.4487645| 0.4622405| 0.553109|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.358029|  2.293268|  2.241207|  2.234332|  2.216903|  1.848204|
|2  |apply+anyMissing | 32.781035| 31.124325| 30.180985| 30.144724| 29.946584| 22.889795|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings |  9.844| 10.5640| 11.93663| 11.8115| 12.3075| 32.170|
|2  |rowAnyMissings | 13.066| 14.1645| 15.01841| 14.8870| 15.4355| 24.164|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.327306| 1.340827| 1.258178| 1.260382| 1.254154| 0.7511346|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604198 32.3    1168576 62.5  1168576  62.5
Vcells 938259  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604192 32.3    1168576 62.5  1168576  62.5
Vcells 943302  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.009091| 0.0096845| 0.0105780| 0.0107105| 0.0111350| 0.017463|
|3  |colSums          | 0.013144| 0.0142485| 0.0153494| 0.0151745| 0.0161705| 0.024644|
|2  |apply+anyMissing | 0.144068| 0.1454680| 0.1483292| 0.1461560| 0.1489865| 0.214482|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.445825|  1.471269|  1.451076|  1.416787|  1.452223|  1.411212|
|2  |apply+anyMissing | 15.847321| 15.020703| 14.022478| 13.646048| 13.380018| 12.282082|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.012298| 0.013112| 0.0142836| 0.0141445| 0.0145495| 0.035896|
|3  |rowSums          | 0.030816| 0.031906| 0.0337916| 0.0333515| 0.0342110| 0.050141|
|2  |apply+anyMissing | 0.144074| 0.146034| 0.1528694| 0.1469755| 0.1583845| 0.238748|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums          |  2.505773|  2.433343|  2.365756|  2.357913|  2.351352| 1.396841|
|2  |apply+anyMissing | 11.715238| 11.137431| 10.702409| 10.391000| 10.885907| 6.651103|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings |  9.091|  9.6845| 10.57796| 10.7105| 11.1350| 17.463|
|2  |rowAnyMissings | 12.298| 13.1120| 14.28364| 14.1445| 14.5495| 35.896|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.352766| 1.353916| 1.350321| 1.32062| 1.306646| 2.055546|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604236 32.3    1168576 62.5  1168576  62.5
Vcells 938945  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604230 32.3    1168576 62.5  1168576  62.5
Vcells 943988  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.011505| 0.0124425| 0.0140918| 0.0138845| 0.0152870| 0.018987|
|3  |colSums          | 0.019543| 0.0206325| 0.0226714| 0.0218210| 0.0231855| 0.031573|
|2  |apply+anyMissing | 2.991025| 3.1084470| 3.2440494| 3.1782990| 3.3111610| 4.468589|


|   |expr             |        min|         lq|      mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|---------:|----------:|----------:|----------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|
|3  |colSums          |   1.698653|   1.658228|   1.60884|   1.571609|   1.516681|   1.662875|
|2  |apply+anyMissing | 259.976097| 249.824955| 230.20847| 228.909864| 216.599791| 235.349924|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.013792| 0.0144845| 0.0164022| 0.0157395| 0.0172785| 0.035718|
|3  |rowSums          | 0.034189| 0.0358230| 0.0376837| 0.0369125| 0.0381960| 0.049600|
|2  |apply+anyMissing | 3.021974| 3.1019210| 3.2305340| 3.1447780| 3.2448160| 4.447132|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowSums          |   2.478901|   2.473196|   2.297485|   2.345214|   2.210609|   1.388656|
|2  |apply+anyMissing | 219.110644| 214.154510| 196.957720| 199.801646| 187.795005| 124.506747|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 11.505| 12.4425| 14.09179| 13.8845| 15.2870| 18.987|
|2  |rowAnyMissings | 13.792| 14.4845| 16.40217| 15.7395| 17.2785| 35.718|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.198783| 1.164115| 1.163952| 1.133602| 1.130274| 1.881182|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604269 32.3    1168576 62.5  1168576  62.5
Vcells 939403  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604263 32.3    1168576 62.5  1168576  62.5
Vcells 989446  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.068626| 0.0701375| 0.0723833| 0.0712980| 0.0733110| 0.085756|
|3  |colSums          | 0.094841| 0.0958455| 0.1012627| 0.0989995| 0.1029865| 0.150842|
|2  |apply+anyMissing | 4.086723| 4.1388520| 4.4399824| 4.2089065| 4.2706955| 6.931774|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.381998|  1.366537|  1.398979|  1.388531|  1.404789|  1.758967|
|2  |apply+anyMissing | 59.550651| 59.010544| 61.339873| 59.032603| 58.254498| 80.831359|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   | 0.091250| 0.0922145| 0.0949238| 0.0940355| 0.0966605|  0.105297|
|3  |rowSums          | 0.261825| 0.2633955| 0.2702404| 0.2669665| 0.2733200|  0.324733|
|2  |apply+anyMissing | 4.110849| 4.1636125| 4.8827965| 4.2338620| 4.3318145| 46.577472|


|   |expr             |       min|        lq|     mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|3  |rowSums          |  2.869315|  2.856335|  2.84692|  2.838997|  2.827629|   3.083972|
|2  |apply+anyMissing | 45.050400| 45.151386| 51.43912| 45.024081| 44.814733| 442.343771|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 68.626| 70.1375| 72.38330| 71.2980| 73.3110|  85.756|
|2  |rowAnyMissings | 91.250| 92.2145| 94.92379| 94.0355| 96.6605| 105.297|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.329671| 1.314767| 1.311405| 1.318908| 1.318499| 1.227867|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604306 32.3    1168576 62.5  1168576  62.5
Vcells 939956  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 604300 32.3    1168576 62.5  1168576  62.5
Vcells 989999  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.062039| 0.062992| 0.0654071| 0.0640455| 0.0657405| 0.110179|
|3  |colSums          | 0.091542| 0.092847| 0.0957130| 0.0945365| 0.0961735| 0.121741|
|2  |apply+anyMissing | 1.252711| 1.262511| 1.4004648| 1.2891915| 1.3171385| 2.686792|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.475556|  1.473949|  1.463342|  1.476083|  1.462926|  1.104938|
|2  |apply+anyMissing | 20.192314| 20.042402| 21.411501| 20.129306| 20.035420| 24.385700|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.096462| 0.0970680| 0.1010001| 0.0992805| 0.1036080| 0.139756|
|3  |rowSums          | 0.264660| 0.2660625| 0.2737686| 0.2722550| 0.2767965| 0.293905|
|2  |apply+anyMissing | 1.259941| 1.2726710| 1.4124147| 1.2962800| 1.3478760| 2.840225|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.743671|  2.740991|  2.710579|  2.742281|  2.671575|  2.102987|
|2  |apply+anyMissing | 13.061527| 13.111128| 13.984295| 13.056743| 13.009381| 20.322741|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|      mean|  median|       uq|     max|
|:--|:--------------|------:|------:|---------:|-------:|--------:|-------:|
|1  |colAnyMissings | 62.039| 62.992|  65.40713| 64.0455|  65.7405| 110.179|
|2  |rowAnyMissings | 96.462| 97.068| 101.00006| 99.2805| 103.6080| 139.756|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.554861| 1.540958| 1.544175| 1.550156| 1.576015| 1.268445|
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
Ncells  604351 32.3    1168576 62.5  1168576  62.5
Vcells 1055667  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604336 32.3    1168576 62.5  1168576  62.5
Vcells 1055795  8.1    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.003958| 0.0045965| 0.0052762| 0.0053815| 0.0056775| 0.011323|
|3  |colSums          | 0.004880| 0.0058230| 0.0069534| 0.0072295| 0.0076265| 0.022621|
|2  |apply+anyMissing | 0.050422| 0.0522910| 0.0541423| 0.0528160| 0.0536625| 0.098183|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.00000| 1.000000| 1.000000| 1.000000|
|3  |colSums          |  1.232946|  1.266833|  1.31787| 1.343399| 1.343285| 1.997792|
|2  |apply+anyMissing | 12.739262| 11.376264| 10.26160| 9.814364| 9.451783| 8.671112|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.003911| 0.0047250| 0.0054284| 0.0054240| 0.0056575| 0.014390|
|3  |rowSums          | 0.004235| 0.0050295| 0.0059395| 0.0060305| 0.0065665| 0.018300|
|2  |apply+anyMissing | 0.049642| 0.0513290| 0.0533120| 0.0521170| 0.0528295| 0.100987|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums          |  1.082843|  1.064444| 1.094153| 1.111818| 1.160672| 1.271716|
|2  |apply+anyMissing | 12.692917| 10.863280| 9.820956| 9.608591| 9.337958| 7.017860|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings | 3.958| 4.5965| 5.27621| 5.3815| 5.6775| 11.323|
|2  |rowAnyMissings | 3.911| 4.7250| 5.42839| 5.4240| 5.6575| 14.390|


|   |expr           |       min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |colAnyMissings | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowAnyMissings | 0.9881253| 1.027956| 1.028843| 1.007897| 0.9964773| 1.270865|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604378 32.3    1168576 62.5  1168576  62.5
Vcells 1056467  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604372 32.3    1168576 62.5  1168576  62.5
Vcells 1066510  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.013129| 0.0143295| 0.0154733| 0.0155275| 0.0159610| 0.024641|
|1  |colAnyMissings   | 0.029797| 0.0309350| 0.0345585| 0.0318570| 0.0325680| 0.229969|
|2  |apply+anyMissing | 0.456839| 0.4653145| 0.5008115| 0.4737935| 0.4849695| 2.664002|


|   |expr             |       min|        lq|      mean|   median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|----------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|1  |colAnyMissings   |  2.269556|  2.158833|  2.233429|  2.05165|  2.040474|   9.332779|
|2  |apply+anyMissing | 34.796176| 32.472487| 32.366173| 30.51319| 30.384656| 108.112577|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|3  |rowSums          | 0.031228| 0.0320030| 0.0330964| 0.032930| 0.0333165| 0.051083|
|1  |rowAnyMissings   | 0.038262| 0.0388995| 0.0403840| 0.039862| 0.0405435| 0.069469|
|2  |apply+anyMissing | 0.461493| 0.4667485| 0.5025898| 0.470946| 0.4845855| 2.923670|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowAnyMissings   |  1.225247|  1.215495|  1.220193|  1.210507|  1.216919|  1.359924|
|2  |apply+anyMissing | 14.778180| 14.584523| 15.185610| 14.301427| 14.544910| 57.233718|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|-------:|
|1  |colAnyMissings | 29.797| 30.9350| 34.55851| 31.857| 32.5680| 229.969|
|2  |rowAnyMissings | 38.262| 38.8995| 40.38404| 39.862| 40.5435|  69.469|


|   |expr           |      min|       lq|    mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.284089| 1.257459| 1.16857| 1.251279| 1.244888| 0.3020798|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604415 32.3    1168576 62.5  1168576  62.5
Vcells 1057407  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604409 32.3    1168576 62.5  1168576  62.5
Vcells 1067450  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.013661| 0.0145310| 0.0157162| 0.0157225| 0.0162920| 0.025610|
|1  |colAnyMissings   | 0.028918| 0.0300305| 0.0308968| 0.0305855| 0.0314695| 0.039050|
|2  |apply+anyMissing | 0.174383| 0.1770160| 0.1946417| 0.1788345| 0.1832880| 1.485436|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colAnyMissings   |  2.116829|  2.066651|  1.965917|  1.945333|  1.931592|  1.524795|
|2  |apply+anyMissing | 12.765025| 12.181956| 12.384752| 11.374432| 11.250184| 58.002187|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.030637| 0.0316545| 0.0332915| 0.0327570| 0.0336115| 0.050151|
|1  |rowAnyMissings   | 0.037529| 0.0382360| 0.0403157| 0.0392280| 0.0403990| 0.066957|
|2  |apply+anyMissing | 0.175856| 0.1782665| 0.1964572| 0.1796345| 0.1842670| 1.494079|


|   |expr             |      min|       lq|     mean|   median|      uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|-------:|---------:|
|3  |rowSums          | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.000000|
|1  |rowAnyMissings   | 1.224957| 1.207917| 1.210991| 1.197546| 1.20194|  1.335108|
|2  |apply+anyMissing | 5.739988| 5.631632| 5.901118| 5.483851| 5.48226| 29.791609|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 28.918| 30.0305| 30.89682| 30.5855| 31.4695| 39.050|
|2  |rowAnyMissings | 37.529| 38.2360| 40.31574| 39.2280| 40.3990| 66.957|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.297773| 1.273239| 1.304851| 1.282569| 1.283751| 1.714648|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604453 32.3    1168576 62.5  1168576  62.5
Vcells 1057433  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604447 32.3    1168576 62.5  1168576  62.5
Vcells 1067476  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.016570| 0.017894| 0.0200803| 0.0190755| 0.0209590| 0.033943|
|1  |colAnyMissings   | 0.037061| 0.043459| 0.0454499| 0.0451175| 0.0469725| 0.057204|
|2  |apply+anyMissing | 3.043040| 3.154025| 3.2638339| 3.2015120| 3.2725615| 4.300307|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|3  |colSums          |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |colAnyMissings   |   2.236632|   2.428691|   2.263405|   2.365207|   2.241161|   1.685296|
|2  |apply+anyMissing | 183.647556| 176.261596| 162.538776| 167.833713| 156.141109| 126.692013|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.034081| 0.035799| 0.0375146| 0.0370835| 0.0385255| 0.046831|
|1  |rowAnyMissings   | 0.038917| 0.040380| 0.0421457| 0.0415965| 0.0428920| 0.059312|
|2  |apply+anyMissing | 3.033771| 3.152643| 3.2750214| 3.2046415| 3.2925645| 4.378245|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowAnyMissings   |  1.141897|  1.127965|  1.123449|  1.121698|  1.113341|  1.266512|
|2  |apply+anyMissing | 89.016490| 88.065128| 87.300007| 86.416911| 85.464550| 93.490316|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowAnyMissings | 38.917| 40.380| 42.14569| 41.5965| 42.8920| 59.312|
|1  |colAnyMissings | 37.061| 43.459| 45.44994| 45.1175| 46.9725| 57.204|


|   |expr           |       min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colAnyMissings | 0.9523088| 1.076251| 1.078401| 1.084647| 1.095134| 0.9644591|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604486 32.3    1168576 62.5  1168576  62.5
Vcells 1058553  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604480 32.3    1168576 62.5  1168576  62.5
Vcells 1158596  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|3  |colSums          | 0.083271| 0.0850550| 0.0899292| 0.087684| 0.0938815| 0.126087|
|1  |colAnyMissings   | 0.263492| 0.2663385| 0.2725370| 0.269656| 0.2729680| 0.338340|
|2  |apply+anyMissing | 4.409267| 4.4809420| 4.9609618| 4.551826| 4.7055565| 7.612944|


|   |expr             |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |colAnyMissings   |  3.164271|  3.131368|  3.030574|  3.075316|  2.90758|  2.683385|
|2  |apply+anyMissing | 52.950811| 52.682876| 55.165213| 51.911706| 50.12230| 60.378501|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|---------:|
|3  |rowSums          | 0.261951| 0.263608| 0.2706836| 0.2680160| 0.2718425|  0.333548|
|1  |rowAnyMissings   | 0.341765| 0.343093| 0.3512295| 0.3483195| 0.3528995|  0.401443|
|2  |apply+anyMissing | 4.434418| 4.521028| 5.4220797| 4.5813465| 4.7793100| 46.838127|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |rowAnyMissings   |  1.304691|  1.301527|  1.297565|  1.299622|  1.298176|   1.203554|
|2  |apply+anyMissing | 16.928425| 17.150574| 20.031060| 17.093556| 17.581173| 140.423948|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colAnyMissings | 263.492| 266.3385| 272.5370| 269.6560| 272.9680| 338.340|
|2  |rowAnyMissings | 341.765| 343.0930| 351.2295| 348.3195| 352.8995| 401.443|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.29706| 1.288184| 1.288741| 1.291718| 1.292824| 1.186508|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604523 32.3    1168576 62.5  1168576  62.5
Vcells 1058578  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  604517 32.3    1168576 62.5  1168576  62.5
Vcells 1158621  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|
|3  |colSums          | 0.090027| 0.0913885| 0.0959230| 0.093351| 0.098330| 0.141151|
|1  |colAnyMissings   | 0.256833| 0.2578470| 0.2621496| 0.258897| 0.265029| 0.300555|
|2  |apply+anyMissing | 1.552671| 1.5683180| 1.8201849| 1.603259| 1.654796| 3.002584|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colAnyMissings   |  2.852844|  2.821438|  2.732918|  2.773372|  2.695301|  2.129315|
|2  |apply+anyMissing | 17.246726| 17.160999| 18.975486| 17.174524| 16.828999| 21.272141|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|3  |rowSums          | 0.264545| 0.266513| 0.2734513| 0.2691010| 0.2749565| 0.338780|
|1  |rowAnyMissings   | 0.345176| 0.346504| 0.3573187| 0.3507815| 0.3605360| 0.413117|
|2  |apply+anyMissing | 1.583620| 1.604807| 1.8923071| 1.6477515| 1.7323735| 3.089754|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |rowSums          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAnyMissings   | 1.304791| 1.300139| 1.306700| 1.303531| 1.311247| 1.219426|
|2  |apply+anyMissing | 5.986203| 6.021494| 6.920088| 6.123171| 6.300537| 9.120237|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|      uq|     max|
|:--|:--------------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colAnyMissings | 256.833| 257.847| 262.1496| 258.8970| 265.029| 300.555|
|2  |rowAnyMissings | 345.176| 346.504| 357.3187| 350.7815| 360.536| 413.117|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.343971| 1.343836| 1.363034| 1.354908| 1.360364| 1.374514|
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
Total processing time was 11.89 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:07:27 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



