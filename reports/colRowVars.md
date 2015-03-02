





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
+ }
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

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749278 93.5    2637877 140.9  2164898 115.7
Vcells 1780869 13.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749265 93.5    2637877 140.9  2164898 115.7
Vcells 1781111 13.6    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |colVars                   | 0.003851| 0.0090475| 0.0154530| 0.0115490| 0.0134740| 0.314123|   100|a    |
|2  |colVarColMeans            | 0.019634| 0.0361865| 0.0420572| 0.0392665| 0.0440785| 0.088925|   100| b   |
|4  |genefilter::rowVars(t(.)) | 0.052740| 0.0804560| 0.0910156| 0.0839210| 0.0941220| 0.179004|   100|  c  |
|3  |apply+var                 | 0.325672| 0.5256555| 0.5175868| 0.5418235| 0.5520250| 0.828037|   100|   d |


|   |expr                      |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a    |
|2  |colVarColMeans            |  5.098416|  3.999613|  2.721617|  3.399991|  3.271374| 0.2830897|   100| b   |
|4  |genefilter::rowVars(t(.)) | 13.695144|  8.892622|  5.889825|  7.266517|  6.985454| 0.5698532|   100|  c  |
|3  |apply+var                 | 84.568164| 58.099530| 33.494213| 46.915188| 40.969645| 2.6360279|   100|   d |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowVars             | 0.003466| 0.0063530| 0.0121501| 0.0084700| 0.0111650| 0.289487|   100|a    |
|2  |rowVarRowMeans      | 0.020403| 0.0292570| 0.0341155| 0.0342620| 0.0379190| 0.062748|   100| b   |
|4  |genefilter::rowVars | 0.035802| 0.0423460| 0.0545528| 0.0558190| 0.0615935| 0.123186|   100|  c  |
|3  |apply+var           | 0.318742| 0.3310615| 0.4242201| 0.4140185| 0.5004410| 0.765289|   100|   d |


|   |expr                |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a    |
|2  |rowVarRowMeans      |  5.886613|  4.605226|  2.807835|  4.045100|  3.396238| 0.2167558|   100| b   |
|4  |genefilter::rowVars | 10.329486|  6.665512|  4.489899|  6.590201|  5.516659| 0.4255321|   100|  c  |
|3  |apply+var           | 91.962493| 52.111050| 34.914916| 48.880578| 44.822302| 2.6436040|   100|   d |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|     mean| median|     uq|     max| neval|cld |
|:--|:-------|-----:|------:|--------:|------:|------:|-------:|-----:|:---|
|2  |rowVars | 3.466| 6.3530| 12.15011|  8.470| 11.165| 289.487|   100|a   |
|1  |colVars | 3.851| 9.0475| 15.45302| 11.549| 13.474| 314.123|   100|a   |


|   |expr    |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowVars | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colVars | 1.111079| 1.42413| 1.271842| 1.363518| 1.206807| 1.085102|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749817 93.5    2637877 140.9  2637877 140.9
Vcells 1782926 13.7    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749811 93.5    2637877 140.9  2637877 140.9
Vcells 1787969 13.7    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colVars                   | 0.070832| 0.0879625| 0.0976098| 0.0941220| 0.1095200|  0.143973|   100|a   |
|2  |colVarColMeans            | 0.091620| 0.1451285| 0.1707203| 0.1701505| 0.2005620|  0.259075|   100|a   |
|4  |genefilter::rowVars(t(.)) | 0.242522| 0.3460740| 0.4692713| 0.4211405| 0.4967845|  6.068029|   100| b  |
|3  |apply+var                 | 3.099265| 3.7806330| 4.9661596| 5.1932205| 5.4145690| 10.675156|   100|  c |


|   |expr                      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |colVarColMeans            |  1.293483|  1.649891|  1.749007|  1.807765|  1.831282|  1.799469|   100|a   |
|4  |genefilter::rowVars(t(.)) |  3.423904|  3.934336|  4.807623|  4.474411|  4.536016| 42.146993|   100| b  |
|3  |apply+var                 | 43.755153| 42.980054| 50.877654| 55.175416| 49.439089| 74.146930|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowVars             | 0.070832| 0.0868080| 0.0971287| 0.0912350| 0.1072105| 0.145899|   100|a   |
|2  |rowVarRowMeans      | 0.131655| 0.1393540| 0.1930745| 0.2049885| 0.2286635| 0.325672|   100|a   |
|4  |genefilter::rowVars | 0.206721| 0.2738955| 0.4789605| 0.3096960| 0.3678240| 6.087661|   100| b  |
|3  |apply+var           | 3.083866| 3.2605605| 4.4001658| 4.8579260| 5.2342185| 8.572923|   100|  c |


|   |expr                |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |rowVarRowMeans      |  1.858694|  1.605313|  1.987821|  2.246819|  2.132846|  2.232174|   100|a   |
|4  |genefilter::rowVars |  2.918469|  3.155187|  4.931195|  3.394487|  3.430858| 41.725173|   100| b  |
|3  |apply+var           | 43.537751| 37.560599| 45.302427| 53.246298| 48.821883| 58.759299|   100|  c |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|       uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|------:|--------:|-------:|-----:|:---|
|2  |rowVars | 70.832| 86.8080| 97.12870| 91.235| 107.2105| 145.899|   100|a   |
|1  |colVars | 70.832| 87.9625| 97.60984| 94.122| 109.5200| 143.973|   100|a   |


|   |expr    | min|     lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|---:|------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowVars |   1| 1.0000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colVars |   1| 1.0133| 1.004954| 1.031644| 1.021542| 0.9867991|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749852 93.5    2637877 140.9  2637877 140.9
Vcells 1783775 13.7    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749846 93.5    2637877 140.9  2637877 140.9
Vcells 1788818 13.7    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colVars                   | 0.070832| 0.0794945| 0.0895489| 0.0877705| 0.0970095| 0.119337|   100|a   |
|2  |colVarColMeans            | 0.087000| 0.1068255| 0.1499520| 0.1555225| 0.1713050| 0.363398|   100|a   |
|4  |genefilter::rowVars(t(.)) | 0.240597| 0.2719710| 0.4766238| 0.3547365| 0.4032400| 4.877366|   100| b  |
|3  |apply+var                 | 0.571272| 0.6480705| 0.9047427| 0.8859720| 1.0732525| 5.545261|   100|  c |


|   |expr                      |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colVars                   | 1.000000| 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |colVarColMeans            | 1.228258| 1.343810|  1.674527|  1.771922|  1.765858|  3.045141|   100|a   |
|4  |genefilter::rowVars(t(.)) | 3.396727| 3.421256|  5.322497|  4.041637|  4.156706| 40.870526|   100| b  |
|3  |apply+var                 | 8.065168| 8.152394| 10.103335| 10.094189| 11.063375| 46.467240|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowVars             | 0.073527| 0.0823810| 0.0894873| 0.0866160| 0.0935450| 0.184779|   100|a   |
|2  |rowVarRowMeans      | 0.131270| 0.1412790| 0.1766832| 0.1905530| 0.2065290| 0.234053|   100|a   |
|4  |genefilter::rowVars | 0.204411| 0.2138430| 0.3802852| 0.2498360| 0.2991100| 4.828477|   100| b  |
|3  |apply+var           | 0.566653| 0.6245885| 0.7893296| 0.8293835| 0.9183085| 1.601409|   100|  c |


|   |expr                |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|2  |rowVarRowMeans      | 1.785331| 1.714946| 1.974393| 2.199975| 2.207804|  1.266665|   100|a   |
|4  |genefilter::rowVars | 2.780081| 2.595781| 4.249598| 2.884409| 3.197499| 26.131092|   100| b  |
|3  |apply+var           | 7.706734| 7.581706| 8.820573| 9.575408| 9.816757|  8.666618|   100|  c |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowVars | 73.527| 82.3810| 89.48734| 86.6160| 93.5450| 184.779|   100|a   |
|1  |colVars | 70.832| 79.4945| 89.54891| 87.7705| 97.0095| 119.337|   100|a   |


|   |expr    |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowVars | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colVars | 0.9633468| 0.9649616| 1.000688| 1.013329| 1.037036| 0.6458364|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749895 93.5    2637877 140.9  2637877 140.9
Vcells 1784645 13.7    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749889 93.5    2637877 140.9  2637877 140.9
Vcells 1789688 13.7    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|       max| neval|cld |
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |colVars                   |  0.075067|  0.0983565|  0.1070489|  0.1022065|  0.1191440|  0.138969|   100|a   |
|2  |colVarColMeans            |  0.106249|  0.1574470|  0.1918350|  0.1892055|  0.2226965|  0.545865|   100|a   |
|4  |genefilter::rowVars(t(.)) |  0.273319|  0.3784100|  0.4217794|  0.3980435|  0.4869675|  0.608228|   100|a   |
|3  |apply+var                 | 30.317426| 38.9467435| 43.8277202| 44.0473825| 48.2339485| 65.272776|   100| b  |


|   |expr                      |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|2  |colVarColMeans            |   1.415389|   1.600779|   1.792031|   1.851208|   1.869137|   3.927962|   100|a   |
|4  |genefilter::rowVars(t(.)) |   3.641001|   3.847331|   3.940062|   3.894503|   4.087218|   4.376717|   100|a   |
|3  |apply+var                 | 403.871555| 395.975289| 409.417716| 430.964591| 404.837411| 469.693068|   100| b  |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|     median|         uq|       max| neval|cld |
|:--|:-------------------|---------:|---------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |rowVars             |  0.073527|  0.083536|  0.1045160|  0.1004740|  0.1168345|  0.173230|   100|a   |
|2  |rowVarRowMeans      |  0.155137|  0.166301|  0.2298954|  0.2130725|  0.2561880|  1.173340|   100|a   |
|4  |genefilter::rowVars |  0.239057|  0.285444|  0.3365391|  0.3214375|  0.3814900|  0.561264|   100|a   |
|3  |apply+var           | 28.129733| 35.697541| 40.9031450| 38.9892815| 44.2331230| 74.911250|   100| b  |


|   |expr                |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|2  |rowVarRowMeans      |   2.109932|   1.990770|   2.199620|   2.120673|   2.192743|   6.773307|   100|a   |
|4  |genefilter::rowVars |   3.251282|   3.417018|   3.219978|   3.199211|   3.265217|   3.239993|   100|a   |
|3  |apply+var           | 382.576917| 427.331229| 391.357885| 388.053442| 378.596416| 432.438088|   100| b  |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowVars | 73.527| 83.5360| 104.5160| 100.4740| 116.8345| 173.230|   100|a   |
|1  |colVars | 75.067| 98.3565| 107.0489| 102.2065| 119.1440| 138.969|   100|a   |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colVars | 1.020945| 1.177415| 1.024235| 1.017243| 1.019767| 0.8022225|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749928 93.5    2637877 140.9  2637877 140.9
Vcells 1785205 13.7    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749922 93.5    2637877 140.9  2637877 140.9
Vcells 1835248 14.1    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:-------------------------|---------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |colVars                   |  0.675980|  0.7258315|  0.8602573|  0.8309235|  0.869227|   3.510780|   100|a   |
|2  |colVarColMeans            |  0.724099|  0.8532510|  1.5706666|  1.3207780|  1.472642|   7.174386|   100|a   |
|4  |genefilter::rowVars(t(.)) |  2.319733|  3.3860550|  8.2426636|  3.9078600|  8.314426| 302.440146|   100|a   |
|3  |apply+var                 | 30.513368| 38.9484765| 50.9586515| 49.0404260| 56.307971| 327.483319|   100| b  |


|   |expr                      |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colVars                   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |colVarColMeans            |  1.071184|  1.17555|  1.825810|  1.589530|  1.694197|  2.043531|   100|a   |
|4  |genefilter::rowVars(t(.)) |  3.431659|  4.66507|  9.581626|  4.703032|  9.565311| 86.146140|   100|a   |
|3  |apply+var                 | 45.139454| 53.66049| 59.236522| 59.019183| 64.779362| 93.279362|   100| b  |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|     median|        uq|        max| neval|cld |
|:--|:-------------------|---------:|---------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |rowVars             |  0.686758|  0.755858|  0.8822305|  0.8178355|  0.880775|   4.965136|   100|a   |
|2  |rowVarRowMeans      |  1.143699|  1.228004|  1.7820101|  1.2793950|  1.780990|   7.714091|   100|a   |
|4  |genefilter::rowVars |  1.816599|  2.220607|  3.6248150|  2.3847905|  3.469013|   8.892820|   100|a   |
|3  |apply+var           | 30.638478| 34.898569| 43.5049904| 39.6533270| 44.733177| 335.981560|   100| b  |


|   |expr                |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |rowVarRowMeans      |  1.665360|  1.624648|  2.019892|  1.564367|  2.022072|  1.553651|   100|a   |
|4  |genefilter::rowVars |  2.645181|  2.937863|  4.108694|  2.915978|  3.938592|  1.791053|   100|a   |
|3  |apply+var           | 44.613209| 46.170801| 49.312501| 48.485700| 50.788428| 67.668149|   100| b  |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowVars | 686.758| 755.8580| 882.2305| 817.8355| 880.775| 4965.136|   100|a   |
|1  |colVars | 675.980| 725.8315| 860.2573| 830.9235| 869.227| 3510.780|   100|a   |


|   |expr    |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:-------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |rowVars | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|1  |colVars | 0.984306| 0.9602749| 0.9750936| 1.016003| 0.9868888| 0.7070864|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749963 93.5    2637877 140.9  2637877 140.9
Vcells 1785879 13.7    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749957 93.5    2637877 140.9  2637877 140.9
Vcells 1835922 14.1    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |colVars                   | 0.669050| 0.7189025| 0.8007318| 0.8055165| 0.8309235|   1.763859|   100|a   |
|2  |colVarColMeans            | 0.690994| 0.8114835| 1.4921629| 1.3207770| 1.4245230|   7.077763|   100|a   |
|4  |genefilter::rowVars(t(.)) | 2.064509| 2.8430780| 7.5651178| 3.6870890| 6.9963445| 290.536988|   100| b  |
|3  |apply+var                 | 5.375496| 6.8573760| 9.1499305| 9.2354285| 9.8182490|  18.470471|   100| b  |


|   |expr                      |      min|       lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |colVars                   | 1.000000| 1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|2  |colVarColMeans            | 1.032799| 1.128781|  1.863499|  1.639665|  1.714385|   4.012658|   100|a   |
|4  |genefilter::rowVars(t(.)) | 3.085732| 3.954748|  9.447755|  4.577298|  8.419962| 164.716674|   100| b  |
|3  |apply+var                 | 8.034521| 9.538673| 11.426960| 11.465226| 11.816069|  10.471626|   100| b  |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|        max| neval|cld |
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|----------:|-----:|:---|
|1  |rowVars             | 0.734878| 0.8124455| 0.9278975| 0.899831|  1.044766|   1.202597|   100|a   |
|2  |rowVarRowMeans      | 1.138694| 1.2343555| 1.8264376| 1.270925|  1.898401|   6.960351|   100|ab  |
|4  |genefilter::rowVars | 1.832381| 2.4471525| 6.6271739| 3.060192|  5.795096| 281.718851|   100| bc |
|3  |apply+var           | 5.345855| 6.6096585| 9.1299937| 9.367275| 10.178565|  16.339367|   100|  c |


|   |expr                |      min|       lq|     mean|    median|       uq|        max| neval|cld |
|:--|:-------------------|--------:|--------:|--------:|---------:|--------:|----------:|-----:|:---|
|1  |rowVars             | 1.000000| 1.000000| 1.000000|  1.000000| 1.000000|   1.000000|   100|a   |
|2  |rowVarRowMeans      | 1.549501| 1.519309| 1.968361|  1.412405| 1.817059|   5.787767|   100|ab  |
|4  |genefilter::rowVars | 2.493449| 3.012082| 7.142140|  3.400851| 5.546788| 234.258734|   100| bc |
|3  |apply+var           | 7.274480| 8.135510| 9.839442| 10.410039| 9.742436|  13.586735|   100|  c |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|        uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|colVars | 669.050| 718.9025| 800.7318| 805.5165|  830.9235| 1763.859|   100|a   |
|rowVars | 734.878| 812.4455| 927.8975| 899.8310| 1044.7660| 1202.597|   100| b  |


|expr    |     min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|-------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colVars | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowVars | 1.09839| 1.130119| 1.158812| 1.117086| 1.257355| 0.6817988|   100| b  |
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750013 93.5    2637877 140.9  2637877 140.9
Vcells 1901749 14.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1749998 93.5    2637877 140.9  2637877 140.9
Vcells 1901877 14.6    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |colVars                   | 0.003851| 0.0082775| 0.0116420| 0.0103950| 0.0132815| 0.028873|   100|a    |
|2  |colVarColMeans            | 0.018479| 0.0296420| 0.0361673| 0.0342615| 0.0404210| 0.072757|   100| b   |
|4  |genefilter::rowVars(t(.)) | 0.049275| 0.0627485| 0.0819422| 0.0766070| 0.0891175| 0.172076|   100|  c  |
|3  |apply+var                 | 0.312583| 0.3252865| 0.4678776| 0.5006335| 0.5177640| 0.768369|   100|   d |


|   |expr                      |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|2  |colVarColMeans            |  4.798494|  3.581033|  3.106626|  3.295960|  3.043406|  2.519897|   100| b   |
|4  |genefilter::rowVars(t(.)) | 12.795378|  7.580610|  7.038500|  7.369601|  6.709897|  5.959755|   100|  c  |
|3  |apply+var                 | 81.169307| 39.297674| 40.188768| 48.160991| 38.983850| 26.612025|   100|   d |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowVars             | 0.005776| 0.0073150| 0.0137515| 0.0111640| 0.0165540| 0.066213|   100|a    |
|2  |rowVarRowMeans      | 0.031182| 0.0354160| 0.0431658| 0.0411910| 0.0465805| 0.168996|   100| b   |
|4  |genefilter::rowVars | 0.056204| 0.0596685| 0.0702588| 0.0648660| 0.0754520| 0.157832|   100|  c  |
|3  |apply+var           | 0.493127| 0.5158395| 0.5295358| 0.5202665| 0.5295050| 0.787232|   100|   d |


|   |expr                |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|2  |rowVarRowMeans      |  5.398546|  4.841558|  3.138983|  3.689627|  2.813852|  2.552309|   100| b   |
|4  |genefilter::rowVars |  9.730609|  8.157006|  5.109169|  5.810283|  4.557932|  2.383701|   100|  c  |
|3  |apply+var           | 85.375173| 70.518045| 38.507439| 46.602159| 31.986529| 11.889387|   100|   d |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|     lq|     mean| median|      uq|    max| neval|cld |
|:-------|-----:|------:|--------:|------:|-------:|------:|-----:|:---|
|colVars | 3.851| 8.2775| 11.64200| 10.395| 13.2815| 28.873|   100|a   |
|rowVars | 5.776| 7.3150| 13.75152| 11.164| 16.5540| 66.213|   100|a   |


|expr    |     min|        lq|     mean|   median|       uq|     max| neval|cld |
|:-------|-------:|---------:|--------:|--------:|--------:|-------:|-----:|:---|
|colVars | 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowVars | 1.49987| 0.8837209| 1.181199| 1.073978| 1.246395| 2.29325|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750034 93.5    2637877 140.9  2637877 140.9
Vcells 1902683 14.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750028 93.5    2637877 140.9  2637877 140.9
Vcells 1912726 14.6    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colVars                   | 0.054279| 0.0898875| 0.0968092| 0.0966245| 0.1131780| 0.131655|   100|a   |
|2  |colVarColMeans            | 0.058899| 0.0927750| 0.1169807| 0.1131770| 0.1420490| 0.217115|   100|a   |
|4  |genefilter::rowVars(t(.)) | 0.247911| 0.3726360| 0.6617675| 0.4440455| 0.5092955| 6.462606|   100| b  |
|3  |apply+var                 | 3.076937| 4.8854500| 4.9466463| 5.1031420| 5.4386290| 6.962277|   100|  c |


|   |expr                      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|2  |colVarColMeans            |  1.085116|  1.032123|  1.208363|  1.171307|  1.255094|  1.649121|   100|a   |
|4  |genefilter::rowVars(t(.)) |  4.567347|  4.145582|  6.835790|  4.595579|  4.499951| 49.087433|   100| b  |
|3  |apply+var                 | 56.687430| 54.350716| 51.096851| 52.814162| 48.053765| 52.882739|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowVars             | 0.054279| 0.0598615| 0.0894411| 0.0846910| 0.1079805|  0.215575|   100|a   |
|2  |rowVarRowMeans      | 0.091235| 0.0954690| 0.1290913| 0.1330025| 0.1482085|  0.204412|   100|ab  |
|4  |genefilter::rowVars | 0.211725| 0.2509905| 0.3617998| 0.3062315| 0.3478065|  6.201607|   100| b  |
|3  |apply+var           | 3.093105| 3.2492040| 4.2677648| 3.4093445| 5.2834925| 10.326003|   100|  c |


|   |expr                |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|2  |rowVarRowMeans      |  1.680853|  1.594831|  1.443310|  1.570444|  1.372549|  0.9482176|   100|ab  |
|4  |genefilter::rowVars |  3.900680|  4.192854|  4.045116|  3.615868|  3.221012| 28.7677467|   100| b  |
|3  |apply+var           | 56.985298| 54.278693| 47.715904| 40.256279| 48.930061| 47.8998168|   100|  c |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|       uq|     max| neval|cld |
|:--|:-------|------:|-------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowVars | 54.279| 59.8615| 89.44114| 84.6910| 107.9805| 215.575|   100|a   |
|1  |colVars | 54.279| 89.8875| 96.80922| 96.6245| 113.1780| 131.655|   100| b  |


|   |expr    | min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|---:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowVars |   1| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colVars |   1| 1.501591| 1.082379| 1.140906| 1.048134| 0.6107155|   100| b  |
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750069 93.5    2637877 140.9  2637877 140.9
Vcells 1903824 14.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750063 93.5    2637877 140.9  2637877 140.9
Vcells 1913867 14.7    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |colVarColMeans            | 0.060054| 0.0737195| 0.0883902| 0.0816110| 0.0997045| 0.195172|   100|a   |
|1  |colVars                   | 0.054279| 0.0610165| 0.0815727| 0.0854615| 0.0968170| 0.121261|   100|a   |
|4  |genefilter::rowVars(t(.)) | 0.245602| 0.2675440| 0.3851318| 0.3593550| 0.4055500| 4.330732|   100| b  |
|3  |apply+var                 | 0.557029| 0.6513430| 0.9703156| 0.9029105| 0.9852895| 5.784703|   100|  c |


|   |expr                      |       min|        lq|       mean|    median|        uq|        max| neval|cld |
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|----------:|-----:|:---|
|2  |colVarColMeans            | 1.0000000| 1.0000000|  1.0000000|  1.000000| 1.0000000|  1.0000000|   100|a   |
|1  |colVars                   | 0.9038365| 0.8276847|  0.9228697|  1.047181| 0.9710394|  0.6213033|   100|a   |
|4  |genefilter::rowVars(t(.)) | 4.0896859| 3.6292162|  4.3571757|  4.403267| 4.0675195| 22.1893099|   100| b  |
|3  |apply+var                 | 9.2754687| 8.8354235| 10.9776331| 11.063588| 9.8820966| 29.6390005|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowVars             | 0.054664| 0.0773770| 0.1461794| 0.0983565| 0.1089430| 5.307744|   100|a   |
|2  |rowVarRowMeans      | 0.090850| 0.1043230| 0.1400317| 0.1372370| 0.1645685| 0.274088|   100|a   |
|4  |genefilter::rowVars | 0.211340| 0.2846745| 0.3752424| 0.3414550| 0.3772560| 4.277223|   100| b  |
|3  |apply+var           | 0.561263| 0.6630840| 0.9636675| 0.9635400| 1.0324475| 5.886715|   100|  c |


|   |expr                |       min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-------------------|---------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |rowVars             |  1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |rowVarRowMeans      |  1.661971| 1.348243| 0.9579441| 1.395302| 1.510593| 0.0516393|   100|a   |
|4  |genefilter::rowVars |  3.866164| 3.679058| 2.5669984| 3.471606| 3.462875| 0.8058458|   100| b  |
|3  |apply+var           | 10.267507| 8.569523| 6.5923598| 9.796404| 9.476951| 1.1090804|   100|  c |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|      mean|  median|      uq|      max| neval|cld |
|:-------|------:|-------:|---------:|-------:|-------:|--------:|-----:|:---|
|colVars | 54.279| 61.0165|  81.57267| 85.4615|  96.817|  121.261|   100|a   |
|rowVars | 54.664| 77.3770| 146.17945| 98.3565| 108.943| 5307.744|   100|a   |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|rowVars | 1.007093| 1.268132| 1.792015| 1.150887| 1.125247| 43.77124|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750111 93.5    2637877 140.9  2637877 140.9
Vcells 1903854 14.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750105 93.5    2637877 140.9  2637877 140.9
Vcells 1913897 14.7    3370649  25.8 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|    median|         uq|        max| neval|cld |
|:--|:-------------------------|---------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|1  |colVars                   |  0.056204|  0.0623630|  0.0847755|  0.082381|  0.1016285|   0.133195|   100|a   |
|2  |colVarColMeans            |  0.075837|  0.0844985|  0.1150174|  0.111060|  0.1397390|   0.218270|   100|a   |
|4  |genefilter::rowVars(t(.)) |  0.284097|  0.3052690|  0.3841156|  0.393424|  0.4161360|   0.569348|   100|a   |
|3  |apply+var                 | 27.615435| 31.0126530| 39.8902121| 35.424224| 42.8690385| 335.191635|   100| b  |


|   |expr                      |        min|         lq|       mean|     median|         uq|         max| neval|cld |
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|-----------:|-----:|:---|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.000000|   100|a   |
|2  |colVarColMeans            |   1.349317|   1.354946|   1.356728|   1.348126|   1.374998|    1.638725|   100|a   |
|4  |genefilter::rowVars(t(.)) |   5.054747|   4.895034|   4.530973|   4.775664|   4.094678|    4.274545|   100|a   |
|3  |apply+var                 | 491.342876| 497.292513| 470.539224| 430.004783| 421.821030| 2516.548181|   100| b  |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|        uq|       max| neval|cld |
|:--|:-------------------|---------:|----------:|----------:|----------:|---------:|---------:|-----:|:---|
|1  |rowVars             |  0.051585|  0.0573590|  0.0731460|  0.0706395|  0.087770|  0.186318|   100|a   |
|2  |rowVarRowMeans      |  0.105093|  0.1160645|  0.1428111|  0.1306925|  0.162836|  0.255610|   100|a   |
|4  |genefilter::rowVars |  0.224814|  0.2450235|  0.2889126|  0.2968005|  0.313353|  0.440388|   100|a   |
|3  |apply+var           | 25.275686| 28.2790950| 32.8882905| 30.9271930| 35.537785| 53.083981|   100| b  |


|   |expr                |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|2  |rowVarRowMeans      |   2.037278|   2.023475|   1.952410|   1.850133|   1.855258|   1.371902|   100|a   |
|4  |genefilter::rowVars |   4.358127|   4.271753|   3.949805|   4.201622|   3.570161|   2.363636|   100|a   |
|3  |apply+var           | 489.981312| 493.019317| 449.624969| 437.817269| 404.896719| 284.910642|   100| b  |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|       uq|     max| neval|cld |
|:--|:-------|------:|------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowVars | 51.585| 57.359| 73.14605| 70.6395|  87.7700| 186.318|   100|a   |
|1  |colVars | 56.204| 62.363| 84.77553| 82.3810| 101.6285| 133.195|   100| b  |


|   |expr    |      min|      lq|    mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|-------:|-------:|--------:|--------:|---------:|-----:|:---|
|2  |rowVars | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colVars | 1.089541| 1.08724| 1.15899| 1.166217| 1.157896| 0.7148799|   100| b  |
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750144 93.5    2637877 140.9  2637877 140.9
Vcells 1905222 14.6    3370649  25.8 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750138 93.5    2637877 140.9  2637877 140.9
Vcells 2005265 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|       mean|    median|        uq|        max| neval|cld |
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|----------:|-----:|:---|
|1  |colVars                   |  0.512375|  0.561264|  0.6848838|  0.591290|  0.852482|   1.257260|   100|a   |
|2  |colVarColMeans            |  0.379950|  0.557607|  0.8744159|  0.680792|  0.782612|   5.974869|   100|a   |
|4  |genefilter::rowVars(t(.)) |  2.204632|  2.857128|  9.9529904|  3.849732|  7.008279| 268.147687|   100| b  |
|3  |apply+var                 | 30.041030| 35.822651| 41.0112439| 40.006523| 44.552057|  61.828208|   100|  c |


|   |expr                      |        min|         lq|      mean|    median|         uq|        max| neval|cld |
|:--|:-------------------------|----------:|----------:|---------:|---------:|----------:|----------:|-----:|:---|
|1  |colVars                   |  1.0000000|  1.0000000|  1.000000|  1.000000|  1.0000000|   1.000000|   100|a   |
|2  |colVarColMeans            |  0.7415467|  0.9934843|  1.276736|  1.151367|  0.9180393|   4.752294|   100|a   |
|4  |genefilter::rowVars(t(.)) |  4.3027704|  5.0905251| 14.532377|  6.510734|  8.2210281| 213.279423|   100| b  |
|3  |apply+var                 | 58.6309441| 63.8249585| 59.880583| 67.659731| 52.2615809|  49.176947|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowVars             |  0.496976|  0.5397065|  0.6645313|  0.5974490|  0.7864615|   1.303839|   100|a   |
|2  |rowVarRowMeans      |  0.636329|  0.7701010|  1.0539469|  0.8480545|  0.9604610|   7.148209|   100|a   |
|4  |genefilter::rowVars |  1.688794|  2.0477630|  3.0314471|  2.1963555|  2.7601200|   8.325783|   100|a   |
|3  |apply+var           | 28.404205| 30.5389675| 35.9256110| 32.2706825| 35.6798340| 287.163637|   100| b  |


|   |expr                |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|2  |rowVarRowMeans      |  1.280402|  1.426889|  1.586000|  1.419459|  1.221243|   5.482432|   100|a   |
|4  |genefilter::rowVars |  3.398140|  3.794216|  4.561782|  3.676223|  3.509542|   6.385591|   100|a   |
|3  |apply+var           | 57.154078| 56.584398| 54.061576| 54.014121| 45.367553| 220.244706|   100| b  |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|       uq|      max| neval|cld |
|:-------|-------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colVars | 512.375| 561.2640| 684.8839| 591.290| 852.4820| 1257.260|   100|a   |
|rowVars | 496.976| 539.7065| 664.5313| 597.449| 786.4615| 1303.839|   100|a   |


|expr    |       min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-------|---------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colVars | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowVars | 0.9699458| 0.9615912| 0.9702833| 1.010416| 0.922555| 1.037048|   100|a   |
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750179 93.5    2637877 140.9  2637877 140.9
Vcells 1905245 14.6    4124778  31.5 42431529 323.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1750173 93.5    2637877 140.9  2637877 140.9
Vcells 2005288 15.3    4124778  31.5 42431529 323.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|         uq|       max| neval|cld |
|:--|:-------------------------|--------:|---------:|---------:|--------:|----------:|---------:|-----:|:---|
|2  |colVarColMeans            | 0.441928| 0.6755950| 1.0343027| 0.763942|  0.8696115|  5.879016|   100|a   |
|1  |colVars                   | 0.503520| 0.5855155| 0.7647734| 0.774913|  0.8934785|  1.276893|   100|a   |
|4  |genefilter::rowVars(t(.)) | 2.047185| 3.0255460| 4.6517833| 3.688629|  6.9097300| 10.256327|   100| b  |
|3  |apply+var                 | 5.340466| 7.6829100| 9.4422683| 9.503165| 10.5794950| 16.710462|   100|  c |


|   |expr                      |       min|         lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------------------|---------:|----------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |colVarColMeans            |  1.000000|  1.0000000| 1.0000000|  1.000000|  1.000000| 1.000000|   100|a   |
|1  |colVars                   |  1.139371|  0.8666664| 0.7394096|  1.014361|  1.027446| 0.217195|   100|a   |
|4  |genefilter::rowVars(t(.)) |  4.632395|  4.4783428| 4.4975067|  4.828415|  7.945767| 1.744565|   100| b  |
|3  |apply+var                 | 12.084471| 11.3720646| 9.1291152| 12.439641| 12.165772| 2.842391|   100|  c |
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|         lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------|--------:|----------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowVars             | 0.520458|  0.7125500|  1.028398|  0.921388|  1.331364|   2.968380|   100|a   |
|2  |rowVarRowMeans      | 0.703697|  0.9802865|  1.333854|  1.147163|  1.218573|   6.442204|   100|a   |
|4  |genefilter::rowVars | 1.785032|  2.2129075|  3.430967|  2.901013|  3.349677|   8.794272|   100|a   |
|3  |apply+var           | 5.380501| 10.0611550| 14.287944| 11.211204| 12.393591| 302.924419|   100| b  |


|   |expr                |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|   1.000000|   100|a   |
|2  |rowVarRowMeans      |  1.352073|  1.375744|  1.297022|  1.245038| 0.9152812|   2.170276|   100|a   |
|4  |genefilter::rowVars |  3.429733|  3.105617|  3.336227|  3.148525| 2.5159738|   2.962650|   100|a   |
|3  |apply+var           | 10.338012| 14.119928| 13.893407| 12.167734| 9.3089422| 102.050418|   100| b  |
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|  median|        uq|      max| neval|cld |
|:-------|-------:|--------:|---------:|-------:|---------:|--------:|-----:|:---|
|colVars | 503.520| 585.5155|  764.7734| 774.913|  893.4785| 1276.893|   100|a   |
|rowVars | 520.458| 712.5500| 1028.3975| 921.388| 1331.3640| 2968.380|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowVars | 1.033639| 1.216962| 1.344709| 1.189021| 1.490091| 2.32469|   100| b  |
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




## Appendix

### Session information
```r
R Under development (unstable) (2015-02-27 r67909)
Platform: x86_64-w64-mingw32/x64 (64-bit)
Running under: Windows 7 x64 (build 7601) Service Pack 1

locale:
[1] LC_COLLATE=English_United States.1252 
[2] LC_CTYPE=English_United States.1252   
[3] LC_MONETARY=English_United States.1252
[4] LC_NUMERIC=C                          
[5] LC_TIME=English_United States.1252    

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 1.66 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:34:37 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



