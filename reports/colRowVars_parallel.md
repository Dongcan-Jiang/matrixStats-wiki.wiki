





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks on multicore processing

This report benchmark the performance of colVars() and rowVars() on multicore processing.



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
Ncells 1733596 92.6    2637877 140.9  2637877 140.9
Vcells 1720286 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732669 92.6    2637877 140.9  2637877 140.9
Vcells 1717716 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars              | 0.004352| 0.0047625| 0.0061449| 0.005861| 0.0070685| 0.031310|
|2  |colVars(mc.cores=2L) | 0.015203| 0.0175170| 0.0223122| 0.018089| 0.0199850| 0.129142|


|   |expr                 |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 3.493336| 3.67811| 3.631032| 3.086333| 2.827332| 4.124625|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.004441| 0.004991| 0.0062739| 0.0068185| 0.0072205| 0.015340|
|2  |rowVars(mc.cores=2L) | 0.015853| 0.017105| 0.0210931| 0.0184310| 0.0205465| 0.077757|


|   |expr                 |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 3.569691| 3.427169| 3.36202| 2.703087| 2.845579| 5.068905|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|   max|
|:--|:-------|-----:|------:|-------:|------:|------:|-----:|
|1  |colVars | 4.352| 4.7625| 6.14486| 5.8610| 7.0685| 31.31|
|2  |rowVars | 4.441| 4.9910| 6.27394| 6.8185| 7.2205| 15.34|


|   |expr    |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.02045| 1.047979| 1.021006| 1.163368| 1.021504| 0.4899393|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732731 92.6    2637877 140.9  2637877 140.9
Vcells 1718741 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732725 92.6    2637877 140.9  2637877 140.9
Vcells 1723784 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colVars(mc.cores=2L) | 0.048674| 0.0511500| 0.0692248| 0.053087| 0.0812185| 0.160164|
|1  |colVars              | 0.059163| 0.0631335| 0.0684459| 0.064229| 0.0654140| 0.118211|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars              | 1.215495| 1.234282| 0.9887478| 1.209882| 0.8054076| 0.7380622|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.059819| 0.0631135| 0.0752570| 0.065281| 0.0808775| 0.109795|
|2  |rowVars(mc.cores=2L) | 0.048620| 0.0541295| 0.0927641| 0.086567| 0.1097410| 0.174915|


|   |expr                 |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 0.8127852| 0.8576533| 1.232631| 1.326067| 1.356879| 1.593105|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|     max|
|:--|:-------|------:|-------:|--------:|------:|-------:|-------:|
|1  |colVars | 59.163| 63.1335| 68.44591| 64.229| 65.4140| 118.211|
|2  |rowVars | 59.819| 63.1135| 75.25696| 65.281| 80.8775| 109.795|


|   |expr    |      min|        lq|    mean|   median|       uq|       max|
|:--|:-------|--------:|---------:|-------:|--------:|--------:|---------:|
|1  |colVars | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.011088| 0.9996832| 1.09951| 1.016379| 1.236394| 0.9288053|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732766 92.6    2637877 140.9  2637877 140.9
Vcells 1718983 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732760 92.6    2637877 140.9  2637877 140.9
Vcells 1724026 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |colVars(mc.cores=2L) | 0.051334| 0.0561765| 0.1009677| 0.097240| 0.121883| 0.204949|
|1  |colVars              | 0.057620| 0.0675405| 0.1077430| 0.123952| 0.129977| 0.161098|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars              | 1.122453| 1.202291| 1.067104| 1.274702| 1.066408| 0.7860395|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.059817| 0.064243| 0.0767742| 0.066741| 0.0945725| 0.109382|
|2  |rowVars(mc.cores=2L) | 0.050575| 0.070079| 0.0862573| 0.079269| 0.1043960| 0.188064|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 0.8454954| 1.090843| 1.123521| 1.187711| 1.103873| 1.719332|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|      mean|  median|       uq|     max|
|:--|:-------|------:|-------:|---------:|-------:|--------:|-------:|
|2  |rowVars | 59.817| 64.2430|  76.77415|  66.741|  94.5725| 109.382|
|1  |colVars | 57.620| 67.5405| 107.74297| 123.952| 129.9770| 161.098|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 0.9632713| 1.051329| 1.403376| 1.857209| 1.374364| 1.472802|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732801 92.6    2637877 140.9  2637877 140.9
Vcells 1719560 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732795 92.6    2637877 140.9  2637877 140.9
Vcells 1724603 13.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.066275| 0.0668790| 0.0825938| 0.0691865| 0.1082875| 0.116100|
|2  |colVars(mc.cores=2L) | 0.052922| 0.0872045| 0.1192809| 0.1129305| 0.1310765| 0.255659|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 0.7985213| 1.303915| 1.444187| 1.632262| 1.210449| 2.202059|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars              | 0.063259| 0.066828| 0.0786027| 0.0689785| 0.0805695| 0.117961|
|2  |rowVars(mc.cores=2L) | 0.051263| 0.056660| 0.1023528| 0.0944065| 0.1239590| 0.248506|


|   |expr                 |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 0.8103669| 0.8478482| 1.302155| 1.368637| 1.538535| 2.106679|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+10x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|       uq|     max|
|:--|:-------|------:|------:|--------:|-------:|--------:|-------:|
|2  |rowVars | 63.259| 66.828| 78.60267| 68.9785|  80.5695| 117.961|
|1  |colVars | 66.275| 66.879| 82.59383| 69.1865| 108.2875| 116.100|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 1.047677| 1.000763| 1.050776| 1.003015| 1.344026| 0.9842236|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732838 92.6    2637877 140.9  2637877 140.9
Vcells 1719957 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732832 92.6    2637877 140.9  2637877 140.9
Vcells 1770000 13.6    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colVars(mc.cores=2L) | 0.343874| 0.372871| 0.3912897| 0.3882445| 0.4009705| 0.694574|
|1  |colVars              | 0.556899| 0.561401| 0.5812527| 0.5795115| 0.5953850| 0.654662|


|   |expr                 |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colVars              | 1.619486| 1.505617| 1.485479| 1.492646| 1.48486| 0.9425374|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.373564| 0.450952| 0.6257537| 0.4873840| 0.7415290| 1.515591|
|1  |rowVars              | 0.568168| 0.616997| 0.7787199| 0.6701215| 0.9512415| 1.140775|


|   |expr                 |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowVars              | 1.520939| 1.36821| 1.244451| 1.374935| 1.282811| 0.7526932|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+100x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colVars | 556.899| 561.401| 581.2527| 579.5115| 595.3850|  654.662|
|2  |rowVars | 568.168| 616.997| 778.7199| 670.1215| 951.2415| 1140.775|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowVars | 1.020235| 1.099031| 1.339727| 1.156356| 1.597691| 1.74254|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732876 92.6    2637877 140.9  2637877 140.9
Vcells 1720439 13.2    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732870 92.6    2637877 140.9  2637877 140.9
Vcells 1770482 13.6    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVars(mc.cores=2L) | 0.384603| 0.4326865| 0.4899921| 0.4720920| 0.5192650| 0.932350|
|1  |colVars              | 0.551738| 0.5855595| 0.5949014| 0.5916985| 0.6057765| 0.650629|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars              | 1.434565| 1.353311| 1.214104| 1.253354| 1.166604| 0.6978377|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.473602| 0.5397385| 0.6277996| 0.586056| 0.6880515| 1.451164|
|1  |rowVars              | 0.611135| 0.6129245| 0.6361156| 0.639551| 0.6522985| 0.702515|


|   |expr                 |      min|       lq|     mean|  median|        uq|       max|
|:--|:--------------------|--------:|--------:|--------:|-------:|---------:|---------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|1  |rowVars              | 1.290398| 1.135595| 1.013246| 1.09128| 0.9480373| 0.4841045|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on integer+1000x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 551.738| 585.5595| 594.9014| 591.6985| 605.7765| 650.629|
|2  |rowVars | 611.135| 612.9245| 636.1156| 639.5510| 652.2985| 702.515|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.107654| 1.046733| 1.069279| 1.080873| 1.076797| 1.079747|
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
Ncells 1732920 92.6    2637877 140.9  2637877 140.9
Vcells 1836760 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732905 92.6    2637877 140.9  2637877 140.9
Vcells 1836888 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.004064| 0.0045535| 0.0061606| 0.0064575| 0.0069275| 0.032653|
|2  |colVars(mc.cores=2L) | 0.015088| 0.0173165| 0.0269450| 0.0180110| 0.0200040| 0.180236|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colVars              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 3.712598| 3.802899| 4.373773| 2.78916| 2.887622| 5.519738|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowVars              | 0.003999| 0.0045495| 0.0057825| 0.0059330| 0.006823| 0.012642|
|2  |rowVars(mc.cores=2L) | 0.015215| 0.0175445| 0.0218432| 0.0185695| 0.019964| 0.094039|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 3.804701| 3.856358| 3.777478| 3.129867| 2.925986| 7.438617|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowVars | 3.999| 4.5495| 5.78248| 5.9330| 6.8230| 12.642|
|1  |colVars | 4.064| 4.5535| 6.16058| 6.4575| 6.9275| 32.653|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.016254| 1.000879| 1.065387| 1.088404| 1.015316| 2.582898|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732947 92.6    2637877 140.9  2637877 140.9
Vcells 1836770 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732941 92.6    2637877 140.9  2637877 140.9
Vcells 1846813 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colVars              | 0.047484| 0.0510975| 0.0602683| 0.0527335| 0.061999| 0.108701|
|2  |colVars(mc.cores=2L) | 0.044418| 0.0479945| 0.0724306| 0.0621170| 0.090285| 0.185028|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 0.9354309| 0.939273| 1.201803| 1.177942| 1.456233| 1.702174|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.044080| 0.0460365| 0.0555646| 0.0482490| 0.0619175| 0.125820|
|1  |rowVars              | 0.047666| 0.0510380| 0.0538088| 0.0529515| 0.0533680| 0.071339|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowVars              | 1.081352| 1.108642| 0.9683999| 1.097463| 0.8619211| 0.5669925|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colVars | 47.484| 51.0975| 60.26827| 52.7335| 61.999| 108.701|
|2  |rowVars | 47.666| 51.0380| 53.80876| 52.9515| 53.368|  71.339|


|   |expr    |      min|        lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colVars | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowVars | 1.003833| 0.9988356| 0.8928207| 1.004134| 0.8607881| 0.6562865|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732982 92.6    2637877 140.9  2637877 140.9
Vcells 1837577 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732976 92.6    2637877 140.9  2637877 140.9
Vcells 1847620 14.1    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars              | 0.046930| 0.0511825| 0.0605632| 0.0531795| 0.0720875| 0.099817|
|2  |colVars(mc.cores=2L) | 0.045268| 0.0478685| 0.0788300| 0.0750010| 0.0963650| 0.194066|


|   |expr                 |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 0.9645856| 0.9352513| 1.301616| 1.410337| 1.336778| 1.944218|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars              | 0.046595| 0.0510220| 0.0658884| 0.053579| 0.0889365| 0.117031|
|2  |rowVars(mc.cores=2L) | 0.045998| 0.0743775| 0.0971903| 0.092509| 0.1122825| 0.175570|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(mc.cores=2L) | 0.9871875| 1.457753| 1.475074| 1.726591| 1.262502| 1.500201|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x10 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colVars | 46.930| 51.1825| 60.56320| 53.1795| 72.0875|  99.817|
|2  |rowVars | 46.595| 51.0220| 65.88842| 53.5790| 88.9365| 117.031|


|   |expr    |       min|        lq|     mean|   median|      uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|-------:|--------:|
|1  |colVars | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowVars | 0.9928617| 0.9968642| 1.087928| 1.007512| 1.23373| 1.172456|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733017 92.6    2637877 140.9  2637877 140.9
Vcells 1838532 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733011 92.6    2637877 140.9  2637877 140.9
Vcells 1848575 14.2    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars              | 0.053265| 0.0540255| 0.0713956| 0.056241| 0.0929855| 0.101114|
|2  |colVars(mc.cores=2L) | 0.044177| 0.0715390| 0.0977404| 0.090268| 0.1155995| 0.185811|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(mc.cores=2L) | 0.8293814| 1.324171| 1.368998| 1.605021| 1.243199| 1.837639|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|      uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|-------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.043547| 0.045087| 0.0570889| 0.0476695| 0.06512| 0.169300|
|1  |rowVars              | 0.049811| 0.054059| 0.0567839| 0.0559325| 0.05641| 0.081586|


|   |expr                 |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowVars              | 1.143845| 1.198993| 0.9946576| 1.173339| 0.8662469| 0.4819019|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+10x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowVars | 49.811| 54.0590| 56.78389| 55.9325| 56.4100|  81.586|
|1  |colVars | 53.265| 54.0255| 71.39559| 56.2410| 92.9855| 101.114|


|   |expr    |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.069342| 0.9993803| 1.257321| 1.005516| 1.648387| 1.239355|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733054 92.6    2637877 140.9  2637877 140.9
Vcells 1838557 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733048 92.6    2637877 140.9  2637877 140.9
Vcells 1938600 14.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVars(mc.cores=2L) | 0.299649| 0.3796255| 0.4285796| 0.4065025| 0.4299800| 0.857282|
|1  |colVars              | 0.442895| 0.6542790| 0.7432304| 0.7368425| 0.8185635| 1.000897|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars              | 1.478046| 1.723485| 1.734171| 1.812639| 1.903725| 1.167524|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.318046| 0.415617| 0.4802219| 0.4506275| 0.4817855| 0.807888|
|1  |rowVars              | 0.474672| 0.482361| 0.5050187| 0.4993840| 0.5150875| 0.614137|


|   |expr                 |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowVars              | 1.492463| 1.16059| 1.051636| 1.108197| 1.069122| 0.7601759|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+100x1000 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 474.672| 482.361| 505.0187| 499.3840| 515.0875|  614.137|
|1  |colVars | 442.895| 654.279| 743.2305| 736.8425| 818.5635| 1000.897|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 0.9330548| 1.356409| 1.471689| 1.475503| 1.589174| 1.629762|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733092 92.6    2637877 140.9  2637877 140.9
Vcells 1839701 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), `colVars(mc.cores=2L)` = colVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733086 92.6    2637877 140.9  2637877 140.9
Vcells 1939744 14.8    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), `rowVars(mc.cores=2L)` = rowVars(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVars(mc.cores=2L) | 0.356238| 0.4054765| 0.5077654| 0.4905655| 0.5609425| 1.229251|
|1  |colVars              | 0.437591| 0.4791890| 0.5214538| 0.5082865| 0.5670410| 0.631713|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars              | 1.228367| 1.181792| 1.026958| 1.036124| 1.010872| 0.5139007|
_Table: Benchmarking of rowVars() and rowVars(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |rowVars(mc.cores=2L) | 0.311675| 0.3923150| 0.4922426| 0.4156060| 0.634339| 0.744168|
|1  |rowVars              | 0.470332| 0.5219945| 0.6395752| 0.6556345| 0.730953| 0.811390|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowVars              | 1.509046| 1.330549| 1.299309| 1.577539| 1.152307| 1.090332|
_Figure: Benchmarking of colVars() and colVars(mc.cores=2L)() on double+1000x100 data  as well as rowVars() and rowVars(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars | 437.591| 479.1890| 521.4538| 508.2865| 567.041| 631.713|
|2  |rowVars | 470.332| 521.9945| 639.5752| 655.6345| 730.953| 811.390|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.074821| 1.089329| 1.226523| 1.289892| 1.289065| 1.284428|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 12.17 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowVars_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:23:39 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



