





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks

This report benchmark the performance of colOrderStats() and rowOrderStats() against alternative methods.

## Alternative methods

* apply() + quantile(..., type=3L)
* Biobase::rowQ()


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
Ncells  771906 41.3    1442291 77.1  1168576  62.5
Vcells 1101949  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771127 41.2    1442291 77.1  1442291  77.1
Vcells 1100059  8.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.006221| 0.007776| 0.0108800| 0.0109055| 0.011821| 0.077459|
|3  |rowQ(t(X))     | 0.028280| 0.033622| 0.0380402| 0.0374050| 0.039978| 0.090712|
|2  |apply+quantile | 0.953582| 0.982172| 1.0221380| 0.9947415| 1.017021| 2.415700|


|   |expr           |        min|         lq|      mean|    median|        uq|       max|
|:--|:--------------|----------:|----------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |   4.545893|   4.323817|  3.496328|  3.429921|  3.381947|  1.171097|
|2  |apply+quantile | 153.284359| 126.308128| 93.946248| 91.214662| 86.035065| 31.186821|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.005819| 0.0079975| 0.0110546| 0.0111015| 0.0118225| 0.086224|
|3  |rowQ           | 0.022679| 0.0258375| 0.0306332| 0.0311385| 0.0327385| 0.072027|
|2  |apply+quantile | 0.961357| 0.9762085| 1.0142174| 0.9872680| 1.0115985| 2.642309|


|   |expr           |        min|         lq|      mean|    median|        uq|        max|
|:--|:--------------|----------:|----------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |rowQ           |   3.897405|   3.230697|  2.771078|  2.804891|  2.769169|  0.8353475|
|2  |apply+quantile | 165.210002| 122.064208| 91.746189| 88.931045| 85.565532| 30.6447045|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|-----:|------:|--------:|-------:|-------:|------:|
|1  |colOrderStats | 6.221| 7.7760| 10.88003| 10.9055| 11.8210| 77.459|
|2  |rowOrderStats | 5.819| 7.9975| 11.05460| 11.1015| 11.8225| 86.224|


|   |expr          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 0.9353802| 1.028485| 1.016045| 1.017973| 1.000127| 1.113157|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771338 41.2    1442291 77.1  1442291  77.1
Vcells 1101312  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771331 41.2    1442291 77.1  1442291  77.1
Vcells 1106418  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|--------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  | 0.147359|  0.1534970|  0.1639424|  0.1631785|  0.1691130|  0.257987|
|3  |rowQ(t(X))     | 0.455593|  0.4670575|  0.4872147|  0.4837575|  0.5009605|  0.577876|
|2  |apply+quantile | 9.908062| 10.0663275| 10.5011281| 10.1830395| 10.4430945| 15.484833|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  3.091722|  3.042779|  2.971865|  2.964591|  2.962283|  2.239942|
|2  |apply+quantile | 67.237576| 65.579962| 64.053770| 62.404297| 61.752169| 60.021757|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|--------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  | 0.149461|  0.1566505|  0.1671869|  0.1679290|  0.1731150|  0.205609|
|3  |rowQ           | 0.439555|  0.4532020|  0.4712268|  0.4690745|  0.4838935|  0.530380|
|2  |apply+quantile | 9.902395| 10.1451730| 10.5641981| 10.3233305| 10.6290485| 12.322221|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  2.940934|  2.893077|  2.818563|  2.793291|  2.795214|  2.579556|
|2  |apply+quantile | 66.254040| 64.763106| 63.187957| 61.474376| 61.398772| 59.930358|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colOrderStats | 147.359| 153.4970| 163.9424| 163.1785| 169.113| 257.987|
|2  |rowOrderStats | 149.461| 156.6505| 167.1869| 167.9290| 173.115| 205.609|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.014264| 1.020544| 1.019791| 1.029112| 1.023665| 0.7969743|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771374 41.2    1442291 77.1  1442291  77.1
Vcells 1101812  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771367 41.2    1442291 77.1  1442291  77.1
Vcells 1106918  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats  | 0.138121| 0.1418830| 0.1454987| 0.144818| 0.1484960| 0.179213|
|3  |rowQ(t(X))     | 0.432656| 0.4400075| 0.5182995| 0.444779| 0.4532835| 1.919391|
|2  |apply+quantile | 1.328629| 1.3594920| 1.3903981| 1.383579| 1.4107420| 1.539899|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 3.132442| 3.101200| 3.562227| 3.071296| 3.052496| 10.710110|
|2  |apply+quantile | 9.619312| 9.581782| 9.556086| 9.553916| 9.500202|  8.592563|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 0.140587| 0.145077| 0.1491053| 0.148363| 0.151785| 0.181056|
|3  |rowQ           | 0.414713| 0.420780| 0.4733369| 0.426177| 0.434296| 1.901616|
|2  |apply+quantile | 1.335048| 1.366157| 1.4102673| 1.391548| 1.418795| 2.808758|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ           | 2.949867| 2.900391| 3.174514| 2.872529| 2.861258| 10.50292|
|2  |apply+quantile | 9.496241| 9.416772| 9.458196| 9.379347| 9.347399| 15.51320|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|-------:|-------:|
|1  |colOrderStats | 138.121| 141.883| 145.4987| 144.818| 148.496| 179.213|
|2  |rowOrderStats | 140.587| 145.077| 149.1053| 148.363| 151.785| 181.056|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.017854| 1.022512| 1.024788| 1.024479| 1.022149| 1.010284|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771412 41.2    1442291 77.1  1442291  77.1
Vcells 1102519  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771405 41.2    1442291 77.1  1442291  77.1
Vcells 1107625  8.5    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |colOrderStats  |  0.142996|   0.1469805|   0.1595441|   0.1595040|   0.1689085|   0.218954|
|3  |rowQ(t(X))     |  0.411517|   0.4242895|   0.4433667|   0.4420265|   0.4570510|   0.522988|
|2  |apply+quantile | 95.930478| 100.3418630| 103.5252318| 102.9031435| 105.3358205| 160.186343|


|   |expr           |        min|         lq|      mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|---------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   2.877822|   2.886706|   2.77896|   2.771256|   2.705909|   2.388575|
|2  |apply+quantile | 670.861269| 682.688268| 648.88157| 645.144595| 623.626523| 731.598158|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|     median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|----------:|-----------:|----------:|
|1  |rowOrderStats  |  0.141773|   0.1507310|   0.1632198|   0.164267|   0.1716755|   0.215190|
|3  |rowQ           |  0.388612|   0.4084365|   0.4259172|   0.427258|   0.4377095|   0.503964|
|2  |apply+quantile | 95.703241| 100.6335100| 104.1261000| 103.690459| 106.1781745| 162.745292|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   2.741086|   2.709705|   2.609469|   2.600997|   2.549633|   2.341949|
|2  |apply+quantile | 675.045608| 667.636452| 637.949980| 631.231218| 618.481813| 756.286500|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats | 142.996| 146.9805| 159.5441| 159.504| 168.9085| 218.954|
|2  |rowOrderStats | 141.773| 150.7310| 163.2199| 164.267| 171.6755| 215.190|


|   |expr          |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 0.9914473| 1.025517| 1.023039| 1.029861| 1.016382| 0.9828092|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771445 41.2    1442291 77.1  1442291  77.1
Vcells 1102986  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771438 41.2    1442291 77.1  1442291  77.1
Vcells 1153092  8.8    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.443316|   1.461896|   1.544155|   1.475885|   1.503215|   7.189396|
|3  |rowQ(t(X))     |   4.300387|   4.386670|   4.950266|   4.483359|   4.838304|  10.953745|
|2  |apply+quantile | 101.269362| 105.276601| 108.028421| 106.819375| 108.616128| 162.687251|


|   |expr           |       min|        lq|     mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.979519|  3.000673|  3.20581|  3.037744|  3.218637|  1.523597|
|2  |apply+quantile | 70.164373| 72.013766| 69.95959| 72.376514| 72.255884| 22.628779|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.447767|   1.463680|   1.508557|   1.495039|   1.538874|   1.875394|
|3  |rowQ           |   4.146421|   4.259004|   5.298955|   4.329937|   4.447602|  62.148262|
|2  |apply+quantile | 101.299858| 104.906764| 107.855145| 106.680377| 108.389975| 162.595842|


|   |expr           |       min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowQ           |  2.864011|  2.909793|  3.512598|  2.896203|  2.890165| 33.13878|
|2  |apply+quantile | 69.969724| 71.673316| 71.495566| 71.356250| 70.434577| 86.69956|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.443316| 1.461896| 1.544155| 1.475885| 1.503215| 7.189396|
|2  |rowOrderStats | 1.447767| 1.463680| 1.508557| 1.495039| 1.538874| 1.875394|


|   |expr          |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.003084| 1.00122| 0.976947| 1.012978| 1.023722| 0.2608556|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771482 41.3    1442291 77.1  1442291  77.1
Vcells 1103545  8.5    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771475 41.3    1442291 77.1  1442291  77.1
Vcells 1153651  8.9    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.399333|  1.418455|  1.453170|  1.427793|  1.465355|  1.890659|
|3  |rowQ(t(X))     |  4.309913|  4.444670|  5.669258|  4.642440|  5.911429| 59.135376|
|2  |apply+quantile | 13.112699| 13.319016| 14.474217| 13.516898| 14.810102| 68.457232|


|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     | 3.079977| 3.133459| 3.901305| 3.251480|  4.034128| 31.27765|
|2  |apply+quantile | 9.370678| 9.389805| 9.960445| 9.466987| 10.106836| 36.20813|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.440772|  1.462676|  1.493304|  1.476911|  1.509772|  1.926219|
|3  |rowQ           |  4.160830|  4.264998|  4.850185|  4.377381|  5.758123|  6.469323|
|2  |apply+quantile | 13.159335| 13.372518| 14.677006| 13.571166| 15.129686| 68.081881|


|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.00000|
|3  |rowQ           | 2.887917| 2.915886| 3.247956| 2.963876|  3.813901|  3.35856|
|2  |apply+quantile | 9.133531| 9.142498| 9.828547| 9.188885| 10.021169| 35.34483|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.399333| 1.418455| 1.453170| 1.427793| 1.465355| 1.890659|
|2  |rowOrderStats | 1.440772| 1.462676| 1.493304| 1.476911| 1.509772| 1.926219|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.029613| 1.031176| 1.027618| 1.034401| 1.030312| 1.018808|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x100,benchmark.png)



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
Ncells  771527 41.3    1442291 77.1  1442291  77.1
Vcells 1219285  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771511 41.3    1442291 77.1  1442291  77.1
Vcells 1219476  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.008676| 0.0100685| 0.0135655| 0.0139930| 0.015344| 0.042653|
|3  |rowQ(t(X))     | 0.014780| 0.0179710| 0.0238395| 0.0236425| 0.026136| 0.060107|
|2  |apply+quantile | 0.962062| 1.0476335| 1.0938342| 1.0668975| 1.095662| 2.616144|


|   |expr           |       min|         lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|----------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |   1.00000|   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |   1.70355|   1.784874|  1.757356|  1.689595|  1.703337|  1.409209|
|2  |apply+quantile | 110.88774| 104.050603| 80.633418| 76.245087| 71.406511| 61.335521|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.008849| 0.0106080| 0.0134461| 0.0136770| 0.015115| 0.035679|
|3  |rowQ           | 0.010510| 0.0123385| 0.0163095| 0.0162385| 0.018863| 0.045793|
|2  |apply+quantile | 1.036144| 1.0638195| 1.1091215| 1.0803595| 1.104844| 3.034686|


|   |expr           |        min|         lq|     mean|    median|        uq|       max|
|:--|:--------------|----------:|----------:|--------:|---------:|---------:|---------:|
|1  |rowOrderStats  |   1.000000|   1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |   1.187705|   1.163132|  1.21296|  1.187285|  1.247966|  1.283472|
|2  |apply+quantile | 117.091649| 100.284644| 82.48673| 78.990970| 73.095832| 85.055243|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|      lq|     mean| median|     uq|    max|
|:--|:-------------|-----:|-------:|--------:|------:|------:|------:|
|2  |rowOrderStats | 8.849| 10.6080| 13.44606| 13.677| 15.115| 35.679|
|1  |colOrderStats | 8.676| 10.0685| 13.56552| 13.993| 15.344| 42.653|


|   |expr          |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9804498| 0.9491422| 1.008884| 1.023105| 1.015151| 1.195465|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771554 41.3    1442291 77.1  1442291  77.1
Vcells 1220158  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771547 41.3    1442291 77.1  1442291  77.1
Vcells 1230264  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|    median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |colOrderStats  |  0.379029|  0.3925865|  0.4182431|  0.410742|  0.4330135|  0.546970|
|3  |rowQ(t(X))     |  0.436343|  0.4592825|  0.4871989|  0.481694|  0.5107615|  0.603968|
|2  |apply+quantile | 10.286436| 10.5417300| 11.1621661| 10.752861| 11.5413520| 15.457420|


|   |expr           |       min|        lq|     mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.151213|  1.169889|  1.16487|  1.172741|  1.179551|  1.104207|
|2  |apply+quantile | 27.138915| 26.851993| 26.68822| 26.179112| 26.653562| 28.260087|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  |  0.381011|  0.3934625|  0.4168663|  0.4154585|  0.4351375|  0.546452|
|3  |rowQ           |  0.418592|  0.4389970|  0.4632527|  0.4600770|  0.4819805|  0.632840|
|2  |apply+quantile | 10.382705| 10.8334915| 11.5074218| 11.4736105| 11.8155695| 13.876599|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.098635|  1.115728|  1.111274|  1.107396|  1.107651|  1.158089|
|2  |apply+quantile | 27.250408| 27.533733| 27.604586| 27.616743| 27.153646| 25.393994|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 379.029| 392.5865| 418.2431| 410.7420| 433.0135| 546.970|
|2  |rowOrderStats | 381.011| 393.4625| 416.8663| 415.4585| 435.1375| 546.452|


|   |expr          |      min|       lq|      mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.005229| 1.002231| 0.9967081| 1.011483| 1.004905| 0.999053|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771581 41.3    1442291 77.1  1442291  77.1
Vcells 1221103  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771583 41.3    1442291 77.1  1442291  77.1
Vcells 1231224  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.339927| 0.343827| 0.3533360| 0.3490380| 0.3558575| 0.457296|
|3  |rowQ(t(X))     | 0.396273| 0.401596| 0.4439019| 0.4092955| 0.4196235| 1.993264|
|2  |apply+quantile | 1.670100| 1.720233| 1.8175370| 1.7544785| 1.8149390| 3.284906|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ(t(X))     | 1.165759| 1.168018| 1.256317| 1.172639| 1.179190| 4.358805|
|2  |apply+quantile | 4.913114| 5.003195| 5.143934| 5.026612| 5.100185| 7.183325|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.345198| 0.3503400| 0.3638117| 0.3570610| 0.3642035| 0.452353|
|3  |rowQ           | 0.378683| 0.3823095| 0.4122691| 0.3902945| 0.4004450| 1.833712|
|2  |apply+quantile | 1.684645| 1.7217705| 1.8060297| 1.7479905| 1.7951395| 3.399989|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ           | 1.097002| 1.091253| 1.133194| 1.093075| 1.099509| 4.053719|
|2  |apply+quantile | 4.880228| 4.914570| 4.964188| 4.895495| 4.928946| 7.516230|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats | 339.927| 343.827| 353.3360| 349.038| 355.8575| 457.296|
|2  |rowOrderStats | 345.198| 350.340| 363.8117| 357.061| 364.2035| 452.353|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.015506| 1.018943| 1.029648| 1.022986| 1.023453| 0.9891908|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771628 41.3    1442291 77.1  1442291  77.1
Vcells 1221144  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771621 41.3    1442291 77.1  1442291  77.1
Vcells 1231250  9.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |colOrderStats  |  0.333408|   0.3395955|   0.3536189|   0.3500700|   0.3598575|   0.434524|
|3  |rowQ(t(X))     |  0.393494|   0.4067740|   0.4264368|   0.4272795|   0.4392305|   0.522961|
|2  |apply+quantile | 96.878413| 102.4810675| 105.1088601| 104.5924420| 106.6590330| 160.667159|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.180218|   1.197819|   1.205922|   1.220554|   1.220568|   1.203526|
|2  |apply+quantile | 290.570151| 301.773927| 297.237651| 298.775793| 296.392414| 369.754396|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |rowOrderStats  |  0.336691|   0.3410370|   0.3572213|   0.3556165|   0.3697725|   0.418869|
|3  |rowQ           |  0.372622|   0.3852185|   0.4008090|   0.4040100|   0.4092150|   0.473338|
|2  |apply+quantile | 96.546946| 101.1692430| 103.5276532| 102.8938230| 105.0441585| 162.542096|


|   |expr           |        min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   1.106718|   1.12955|   1.122019|   1.136083|   1.106667|   1.130038|
|2  |apply+quantile | 286.752381| 296.65181| 289.813742| 289.339283| 284.077801| 388.049954|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 333.408| 339.5955| 353.6189| 350.0700| 359.8575| 434.524|
|2  |rowOrderStats | 336.691| 341.0370| 357.2213| 355.6165| 369.7725| 418.869|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.009847| 1.004245| 1.010187| 1.015844| 1.027553| 0.9639721|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771661 41.3    1442291 77.1  1442291  77.1
Vcells 1222292  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771654 41.3    1442291 77.1  1442291  77.1
Vcells 1322398 10.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   3.698849|   3.733475|   3.828069|   3.791359|   3.853687|   4.341574|
|3  |rowQ(t(X))     |   4.213653|   4.325591|   4.675412|   4.386222|   4.484427|  11.146576|
|2  |apply+quantile | 105.292660| 110.224555| 113.411341| 111.734941| 113.363509| 169.717509|


|   |expr           |      min|        lq|     mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.13918|  1.158596|  1.22135|  1.156899|  1.163672|  2.567404|
|2  |apply+quantile | 28.46633| 29.523310| 29.62626| 29.470943| 29.416896| 39.091240|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   3.715775|   3.737622|   3.809411|   3.782532|   3.839264|   4.229779|
|3  |rowQ           |   4.066466|   4.097741|   4.249567|   4.148389|   4.200814|  10.585436|
|2  |apply+quantile | 105.318356| 109.543740| 112.830078| 111.413554| 112.732540| 169.799507|


|   |expr           |       min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.094379|  1.09635|  1.115544|  1.096723|  1.094172|  2.502598|
|2  |apply+quantile | 28.343577| 29.30841| 29.618769| 29.454751| 29.363060| 40.143825|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 3.715775| 3.737622| 3.809411| 3.782532| 3.839264| 4.229779|
|1  |colOrderStats | 3.698849| 3.733475| 3.828069| 3.791359| 3.853687| 4.341574|


|   |expr          |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9954448| 0.9988906| 1.004898| 1.002334| 1.003757| 1.026431|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771698 41.3    1442291 77.1  1442291  77.1
Vcells 1222317  9.4    2586694 19.8 46932326 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771691 41.3    1442291 77.1  1442291  77.1
Vcells 1322423 10.1    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  3.839303|  3.865242|  3.956430|  3.921762|  3.984838|  4.564261|
|3  |rowQ(t(X))     |  4.344138|  4.427027|  4.724261|  4.476428|  4.609754|  6.584489|
|2  |apply+quantile | 17.093283| 17.274264| 18.803484| 18.594990| 18.920870| 72.310522|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 1.131491| 1.145342| 1.194072| 1.141433| 1.156823|  1.442619|
|2  |apply+quantile | 4.452184| 4.469128| 4.752639| 4.741488| 4.748215| 15.842767|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  3.883993|  3.912150|  3.974871|  3.953696|  4.006866|  4.436096|
|3  |rowQ           |  4.204432|  4.240483|  4.386751|  4.302161|  4.363202|  6.038812|
|2  |apply+quantile | 17.103301| 17.328292| 19.502826| 18.798230| 19.103452| 72.506773|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ           | 1.082502| 1.083927| 1.103621| 1.088136| 1.088931|  1.36129|
|2  |apply+quantile | 4.403536| 4.429353| 4.906531| 4.754596| 4.767679| 16.34473|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 3.839303| 3.865242| 3.956430| 3.921762| 3.984838| 4.564261|
|2  |rowOrderStats | 3.883993| 3.912150| 3.974871| 3.953696| 4.006866| 4.436096|


|   |expr          |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.01164| 1.012136| 1.004661| 1.008143| 1.005528| 0.9719199|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 1.89 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colOrderStats')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:17:32 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



