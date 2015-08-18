





[matrixStats]: Benchmark report

---------------------------------------



# colMeans() and rowMeans() benchmarks

This report benchmark the performance of colMeans() and rowMeans() against alternative methods.

## Alternative methods

* .colMeans() and .rowMeans()
* apply() + mean()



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
Ncells 621036 33.2    1168576 62.5  1168576  62.5
Vcells 954500  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619718 33.1    1168576 62.5  1168576  62.5
Vcells 951105  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.001908| 0.0025040| 0.0031629| 0.0027910| 0.0033440| 0.014758|
|1  |colMeans   | 0.004314| 0.0050815| 0.0059132| 0.0057890| 0.0065645| 0.014096|
|3  |apply+mean | 0.060806| 0.0621810| 0.0639293| 0.0629045| 0.0638300| 0.108241|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|1  |colMeans   |  2.261006|  2.029353|  1.869578|  2.074167|  1.963068| 0.955143|
|3  |apply+mean | 31.868973| 24.832668| 20.212354| 22.538338| 19.087919| 7.334395|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.001864| 0.0022860| 0.0026763| 0.0025600| 0.0028055| 0.010814|
|1  |rowMeans   | 0.003949| 0.0046515| 0.0053552| 0.0052235| 0.0059860| 0.011128|
|3  |apply+mean | 0.060094| 0.0624255| 0.0642870| 0.0633140| 0.0643420| 0.107930|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|1  |rowMeans   |  2.118562|  2.034777|  2.000968|  2.04043|  2.133666| 1.029036|
|3  |apply+mean | 32.239270| 27.307743| 24.021040| 24.73203| 22.934236| 9.980581|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x10,benchmark.png)
![](figures/rowMeans,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMeans | 3.949| 4.6515| 5.35515| 5.2235| 5.9860| 11.128|
|1  |colMeans | 4.314| 5.0815| 5.91325| 5.7890| 6.5645| 14.096|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.092429| 1.092443| 1.104217| 1.108261| 1.096642| 1.266715|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619780 33.1    1168576 62.5  1168576  62.5
Vcells 952285  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619774 33.1    1168576 62.5  1168576  62.5
Vcells 957328  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.010594| 0.011257| 0.0120648| 0.0116460| 0.0122130| 0.044053|
|1  |colMeans   | 0.013330| 0.014023| 0.0153696| 0.0152260| 0.0159220| 0.030844|
|3  |apply+mean | 0.560208| 0.585084| 0.6326677| 0.6069175| 0.6179085| 3.492268|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colMeans   |  1.258259|  1.245714|  1.273921|  1.307402|  1.303693|  0.7001566|
|3  |apply+mean | 52.879743| 51.975127| 52.439267| 52.113816| 50.594326| 79.2742378|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.028274| 0.028782| 0.0298534| 0.029103| 0.0294530| 0.049404|
|1  |rowMeans   | 0.030488| 0.031193| 0.0323608| 0.032337| 0.0329335| 0.041790|
|3  |apply+mean | 0.566115| 0.586128| 0.6338724| 0.609039| 0.6192960| 3.465049|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |rowMeans   |  1.078305|  1.083768|  1.083989|  1.111123|  1.118171|  0.8458829|
|3  |apply+mean | 20.022459| 20.364394| 21.232816| 20.927018| 21.026585| 70.1370132|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x100,benchmark.png)
![](figures/rowMeans,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean| median|      uq|    max|
|:--|:--------|------:|------:|--------:|------:|-------:|------:|
|1  |colMeans | 13.330| 14.023| 15.36956| 15.226| 15.9220| 30.844|
|2  |rowMeans | 30.488| 31.193| 32.36080| 32.337| 32.9335| 41.790|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.287172| 2.224417| 2.105513| 2.123801| 2.068427| 1.354883|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619816 33.2    1168576 62.5  1168576  62.5
Vcells 952770  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619810 33.2    1168576 62.5  1168576  62.5
Vcells 957813  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.010194| 0.0106960| 0.0113152| 0.0110475| 0.011749| 0.021405|
|1  |colMeans   | 0.012828| 0.0133515| 0.0144895| 0.0138655| 0.015369| 0.024070|
|3  |apply+mean | 0.158121| 0.1604545| 0.1637238| 0.1615170| 0.164968| 0.204622|


|   |expr       |       min|       lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|--------:|---------:|--------:|---------:|--------:|
|2  |.colMeans  |  1.000000|  1.00000|  1.000000|  1.00000|  1.000000| 1.000000|
|1  |colMeans   |  1.258387|  1.24827|  1.280533|  1.25508|  1.308111| 1.124504|
|3  |apply+mean | 15.511183| 15.00136| 14.469314| 14.62023| 14.041025| 9.559542|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.029281| 0.0299165| 0.0309338| 0.0312390| 0.0317590| 0.033241|
|1  |rowMeans   | 0.031643| 0.0332370| 0.0339870| 0.0337560| 0.0342175| 0.047410|
|3  |apply+mean | 0.162585| 0.1649275| 0.1717041| 0.1665065| 0.1761700| 0.217713|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMeans   | 1.080667| 1.110992| 1.098704| 1.080572| 1.077411| 1.426251|
|3  |apply+mean | 5.552577| 5.512928| 5.550703| 5.330084| 5.547089| 6.549532|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x10,benchmark.png)
![](figures/rowMeans,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|   max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|-----:|
|1  |colMeans | 12.828| 13.3515| 14.48954| 13.8655| 15.3690| 24.07|
|2  |rowMeans | 31.643| 33.2370| 33.98703| 33.7560| 34.2175| 47.41|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.466713| 2.489383| 2.345625| 2.434532| 2.226397| 1.969672|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619854 33.2    1168576 62.5  1168576  62.5
Vcells 953100  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619848 33.2    1168576 62.5  1168576  62.5
Vcells 958143  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.013175| 0.0137275| 0.0156318| 0.0146115| 0.0172590| 0.023221|
|1  |colMeans   | 0.015916| 0.0168405| 0.0201143| 0.0183925| 0.0229535| 0.037849|
|3  |apply+mean | 4.275426| 4.4343720| 4.6905823| 4.5677835| 4.7723855| 5.991908|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |colMeans   |   1.208046|   1.226771|   1.286754|   1.258769|   1.329944|   1.629947|
|3  |apply+mean | 324.510512| 323.028374| 300.066681| 312.615645| 276.515760| 258.038327|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.033491| 0.034295| 0.0358666| 0.0352365| 0.0364390| 0.072021|
|1  |rowMeans   | 0.035967| 0.037142| 0.0395323| 0.0389360| 0.0412685| 0.050261|
|3  |apply+mean | 4.323878| 4.496441| 4.7054839| 4.5802215| 4.7575635| 5.918360|


|   |expr       |       min|         lq|       mean|     median|         uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|----------:|
|2  |.rowMeans  |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|  1.0000000|
|1  |rowMeans   |   1.07393|   1.083015|   1.102205|   1.104991|   1.132537|  0.6978659|
|3  |apply+mean | 129.10567| 131.110687| 131.194071| 129.985143| 130.562406| 82.1754766|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x1000,benchmark.png)
![](figures/rowMeans,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans | 15.916| 16.8405| 20.11428| 18.3925| 22.9535| 37.849|
|2  |rowMeans | 35.967| 37.1420| 39.53233| 38.9360| 41.2685| 50.261|


|   |expr     |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMeans | 2.259802| 2.205516| 1.965386| 2.11695| 1.797918| 1.327935|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619887 33.2    1168576 62.5  1168576  62.5
Vcells 954027  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619881 33.2    1168576 62.5  1168576  62.5
Vcells 1004070  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|---------:|
|2  |.colMeans  | 0.087712| 0.088744| 0.1269891| 0.0906325| 0.097061|  2.914790|
|1  |colMeans   | 0.091874| 0.092627| 0.0977814| 0.0967600| 0.101306|  0.142303|
|3  |apply+mean | 5.538909| 5.753196| 6.2312957| 5.8739060| 6.135962| 12.675097|


|   |expr       |       min|        lq|       mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|----------:|---------:|---------:|--------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000| 1.000000|
|1  |colMeans   |  1.047451|  1.043755|  0.7699985|  1.067608|  1.043735| 0.048821|
|3  |apply+mean | 63.148817| 64.829127| 49.0695279| 64.810151| 63.217590| 4.348546|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.260236| 0.2610255| 0.2666858| 0.263462| 0.2694805| 0.310109|
|1  |rowMeans   | 0.263574| 0.2647340| 0.2697490| 0.267388| 0.2721895| 0.295464|
|3  |apply+mean | 5.603958| 5.7539285| 6.2066561| 5.877432| 6.0193005| 9.116566|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |rowMeans   |  1.012827|  1.014207|  1.011486|  1.014902|  1.010053|  0.9527747|
|3  |apply+mean | 21.534138| 22.043549| 23.273293| 22.308462| 22.336683| 29.3979407|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x1000,benchmark.png)
![](figures/rowMeans,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|      mean|  median|       uq|     max|
|:--|:--------|-------:|-------:|---------:|-------:|--------:|-------:|
|1  |colMeans |  91.874|  92.627|  97.78143|  96.760| 101.3060| 142.303|
|2  |rowMeans | 263.574| 264.734| 269.74895| 267.388| 272.1895| 295.464|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.868864| 2.858065| 2.758693| 2.763415| 2.686805| 2.076302|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619924 33.2    1168576 62.5  1168576  62.5
Vcells 954593  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619918 33.2    1168576 62.5  1168576  62.5
Vcells 1004636  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.086560| 0.087211| 0.0896183| 0.0879185| 0.0900955| 0.116920|
|1  |colMeans   | 0.090319| 0.091138| 0.0945578| 0.0920480| 0.0946865| 0.133804|
|3  |apply+mean | 1.416266| 1.428516| 1.5899536| 1.4454145| 1.4732080| 2.917480|


|   |expr       |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|1  |colMeans   |  1.043427|  1.045029|  1.055117|  1.04697|  1.050957|  1.144406|
|3  |apply+mean | 16.361668| 16.379998| 17.741391| 16.44039| 16.351627| 24.952788|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.260818| 0.261679| 0.2679030| 0.2626465| 0.2691135|  0.386311|
|1  |rowMeans   | 0.264353| 0.265019| 0.2709385| 0.2656765| 0.2722940|  0.400322|
|3  |apply+mean | 1.426019| 1.435502| 2.0103229| 1.4540480| 1.4880940| 43.405886|


|   |expr       |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|1  |rowMeans   | 1.013553| 1.012764| 1.011330| 1.011536| 1.011818|   1.036269|
|3  |apply+mean | 5.467487| 5.485736| 7.503921| 5.536141| 5.529615| 112.359954|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x100,benchmark.png)
![](figures/rowMeans,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colMeans |  90.319|  91.138|  94.55782|  92.0480|  94.6865| 133.804|
|2  |rowMeans | 264.353| 265.019| 270.93849| 265.6765| 272.2940| 400.322|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.926881| 2.907887| 2.865321| 2.886282| 2.875743| 2.991854|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x100,benchmark.png)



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
Ncells  619969 33.2    1168576 62.5  1168576  62.5
Vcells 1070343  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619954 33.2    1168576 62.5  1168576  62.5
Vcells 1070471  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.001933| 0.0025380| 0.0029321| 0.0027900| 0.0033205| 0.008516|
|1  |colMeans   | 0.004367| 0.0049375| 0.0058041| 0.0058025| 0.0065600| 0.010830|
|3  |apply+mean | 0.061345| 0.0630535| 0.0650204| 0.0637905| 0.0648980| 0.122265|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  2.259183|  1.945429|  1.979526|  2.079749|  1.975606|  1.271724|
|3  |apply+mean | 31.735644| 24.843775| 22.175520| 22.863979| 19.544647| 14.357093|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.001750| 0.0022710| 0.0025408| 0.0024715| 0.0027670| 0.005734|
|1  |rowMeans   | 0.004117| 0.0046205| 0.0052861| 0.0051735| 0.0059055| 0.010062|
|3  |apply+mean | 0.060812| 0.0624145| 0.0639108| 0.0630715| 0.0640210| 0.112292|


|   |expr       |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|--------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans   |  2.352571|  2.034566|  2.08045|  2.093263|  2.134261|  1.754796|
|3  |apply+mean | 34.749714| 27.483267| 25.15343| 25.519523| 23.137333| 19.583537|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x10,benchmark.png)
![](figures/rowMeans,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMeans | 4.117| 4.6205| 5.28609| 5.1735| 5.9055| 10.062|
|1  |colMeans | 4.367| 4.9375| 5.80413| 5.8025| 6.5600| 10.830|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.060724| 1.068607| 1.098001| 1.121581| 1.110829| 1.076327|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619996 33.2    1168576 62.5  1168576  62.5
Vcells 1071135  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619990 33.2    1168576 62.5  1168576  62.5
Vcells 1081178  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.009492| 0.0101015| 0.0106417| 0.0106770| 0.011092| 0.012477|
|1  |colMeans   | 0.012578| 0.0132605| 0.0144610| 0.0142950| 0.014866| 0.039419|
|3  |apply+mean | 0.589203| 0.6011925| 0.6409747| 0.6109135| 0.626916| 2.908985|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colMeans   |  1.325116|  1.312726|  1.358903|  1.338859|  1.340245|   3.159333|
|3  |apply+mean | 62.073641| 59.515171| 60.232531| 57.217711| 56.519654| 233.147792|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.028123| 0.0286905| 0.0294631| 0.0290410| 0.0293930| 0.046612|
|1  |rowMeans   | 0.030529| 0.0313050| 0.0326410| 0.0323605| 0.0330625| 0.051672|
|3  |apply+mean | 0.587656| 0.5985735| 0.6345071| 0.6053925| 0.6198455| 2.983547|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans   |  1.085553|  1.091128|  1.107859|  1.114304|  1.124843|  1.108556|
|3  |apply+mean | 20.895922| 20.863125| 21.535652| 20.846131| 21.088201| 64.008131|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x100,benchmark.png)
![](figures/rowMeans,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans | 12.578| 13.2605| 14.46100| 14.2950| 14.8660| 39.419|
|2  |rowMeans | 30.529| 31.3050| 32.64097| 32.3605| 33.0625| 51.672|


|   |expr     |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMeans | 2.427174| 2.360771| 2.257172| 2.263764| 2.224035| 1.31084|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620032 33.2    1168576 62.5  1168576  62.5
Vcells 1071159  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620026 33.2    1168576 62.5  1168576  62.5
Vcells 1081202  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.010304| 0.010737| 0.0114470| 0.0110950| 0.0118915| 0.020037|
|1  |colMeans   | 0.013068| 0.013628| 0.0146140| 0.0142240| 0.0154650| 0.020419|
|3  |apply+mean | 0.176515| 0.178381| 0.1968064| 0.1811835| 0.1836675| 1.511289|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.268245|  1.269256|  1.276671|  1.282019|  1.300509|  1.019065|
|3  |apply+mean | 17.130726| 16.613672| 17.192901| 16.330194| 15.445276| 75.424914|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.026632| 0.0293105| 0.0304156| 0.0297875| 0.0320490| 0.033648|
|1  |rowMeans   | 0.030992| 0.0324860| 0.0345113| 0.0344080| 0.0360735| 0.057188|
|3  |apply+mean | 0.181051| 0.1841675| 0.2092268| 0.1979085| 0.1998595| 1.607497|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowMeans   | 1.163713| 1.108340| 1.134656| 1.155115| 1.125573|  1.699596|
|3  |apply+mean | 6.798250| 6.283328| 6.878921| 6.644012| 6.236060| 47.773924|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x10,benchmark.png)
![](figures/rowMeans,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|    mean| median|      uq|    max|
|:--|:--------|------:|------:|-------:|------:|-------:|------:|
|1  |colMeans | 13.068| 13.628| 14.6140| 14.224| 15.4650| 20.419|
|2  |rowMeans | 30.992| 32.486| 34.5113| 34.408| 36.0735| 57.188|


|   |expr     |      min|       lq|     mean|  median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowMeans | 2.371595| 2.383769| 2.361523| 2.41901| 2.33259| 2.800725|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620070 33.2    1168576 62.5  1168576  62.5
Vcells 1072126  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620064 33.2    1168576 62.5  1168576  62.5
Vcells 1082169  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.010140| 0.0108455| 0.0130578| 0.0116850| 0.0143480| 0.024501|
|1  |colMeans   | 0.013287| 0.0143060| 0.0180940| 0.0158985| 0.0206525| 0.039587|
|3  |apply+mean | 4.366628| 4.5305450| 4.7506058| 4.6413185| 4.7885980| 5.923192|


|   |expr       |        min|         lq|       mean|     median|         uq|       max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|---------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|
|1  |colMeans   |   1.310355|   1.319072|   1.385681|   1.360591|   1.439399|   1.61573|
|3  |apply+mean | 430.633925| 417.735005| 363.812532| 397.203124| 333.746724| 241.75307|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|---------:|
|2  |.rowMeans  | 0.033466| 0.034116| 0.0355041| 0.0353135| 0.036336|  0.044897|
|1  |rowMeans   | 0.036289| 0.037108| 0.0397554| 0.0397615| 0.041446|  0.051098|
|3  |apply+mean | 4.335961| 4.532565| 4.7987496| 4.6308955| 4.796926| 10.522982|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.rowMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |rowMeans   |   1.084354|   1.087701|   1.119742|   1.125957|   1.140632|   1.138116|
|3  |apply+mean | 129.563169| 132.857442| 135.160395| 131.136690| 132.015811| 234.380515|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x1000,benchmark.png)
![](figures/rowMeans,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMeans | 13.287| 14.306| 18.09400| 15.8985| 20.6525| 39.587|
|2  |rowMeans | 36.289| 37.108| 39.75544| 39.7615| 41.4460| 51.098|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.731166| 2.593877| 2.197161| 2.500959| 2.006827| 1.290777|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620103 33.2    1168576 62.5  1168576  62.5
Vcells 1072147  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620097 33.2    1168576 62.5  1168576  62.5
Vcells 1172190  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.076866| 0.0785245| 0.0822799| 0.0808645| 0.0847295|  0.096950|
|1  |colMeans   | 0.080891| 0.0837740| 0.0880568| 0.0864205| 0.0925900|  0.106339|
|3  |apply+mean | 5.782096| 5.9073490| 6.5624699| 6.0077835| 7.2169605| 10.169963|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colMeans   |  1.052364|  1.066852|  1.070211|  1.068707|  1.092772|   1.096844|
|3  |apply+mean | 75.223063| 75.229374| 79.757903| 74.294449| 85.176479| 104.899051|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.260167| 0.261457| 0.2869088| 0.2638125| 0.2688205|  2.317973|
|1  |rowMeans   | 0.263966| 0.265028| 0.2732550| 0.2686910| 0.2775910|  0.330649|
|3  |apply+mean | 5.824419| 5.914147| 6.9958597| 6.0273270| 6.6576185| 51.481874|


|   |expr       |       min|        lq|       mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|----------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000|  1.0000000|
|1  |rowMeans   |  1.014602|  1.013658|  0.9524106|  1.018492|  1.032626|  0.1426458|
|3  |apply+mean | 22.387232| 22.619961| 24.3835663| 22.847011| 24.766037| 22.2098678|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x1000,benchmark.png)
![](figures/rowMeans,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|      mean|   median|      uq|     max|
|:--|:--------|-------:|-------:|---------:|--------:|-------:|-------:|
|1  |colMeans |  80.891|  83.774|  88.05682|  86.4205|  92.590| 106.339|
|2  |rowMeans | 263.966| 265.028| 273.25499| 268.6910| 277.591| 330.649|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 3.263231| 3.163607| 3.103167| 3.109112| 2.998067| 3.109386|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620140 33.2    1168576 62.5  1168576  62.5
Vcells 1073411  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620134 33.2    1168576 62.5  1168576  62.5
Vcells 1173454  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.085392| 0.0861830| 0.0893402| 0.0880695| 0.092753| 0.106206|
|1  |colMeans   | 0.089443| 0.0902405| 0.0941467| 0.0932765| 0.097015| 0.111878|
|3  |apply+mean | 1.581812| 1.6057485| 1.9789327| 1.6394725| 1.756517| 4.798272|


|   |expr       |      min|       lq|     mean|    median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|---------:|--------:|---------:|
|2  |.colMeans  |  1.00000|  1.00000|  1.00000|  1.000000|  1.00000|  1.000000|
|1  |colMeans   |  1.04744|  1.04708|  1.05380|  1.059124|  1.04595|  1.053406|
|3  |apply+mean | 18.52412| 18.63185| 22.15054| 18.615667| 18.93758| 45.178916|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.260542| 0.2615490| 0.2684035| 0.2630030| 0.2700090|  0.330888|
|1  |rowMeans   | 0.264266| 0.2650385| 0.2719700| 0.2681245| 0.2732785|  0.338579|
|3  |apply+mean | 1.599744| 1.6250670| 2.4350948| 1.6629655| 2.4148315| 45.169894|


|   |expr       |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|1  |rowMeans   | 1.014293| 1.013342| 1.013288| 1.019473| 1.012109|   1.023243|
|3  |apply+mean | 6.140062| 6.213241| 9.072516| 6.322991| 8.943522| 136.511128|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x100,benchmark.png)
![](figures/rowMeans,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colMeans |  89.443|  90.2405|  94.14668|  93.2765|  97.0150| 111.878|
|2  |rowMeans | 264.266| 265.0385| 271.96998| 268.1245| 273.2785| 338.579|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.954574| 2.937024| 2.88879| 2.874513| 2.816868| 3.026323|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x100,benchmark.png)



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
Total processing time was 13.52 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:13:55 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



