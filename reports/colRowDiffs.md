





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks

This report benchmark the performance of colDiffs() and rowDiffs() against alternative methods.

## Alternative methods

* apply() + diff()
* apply() + diff2()
* diff()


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
Ncells 615395 32.9    1168576 62.5  1168576  62.5
Vcells 947530  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614396 32.9    1168576 62.5  1168576  62.5
Vcells 945164  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.002882| 0.0040980| 0.0049260| 0.0046025| 0.0052550| 0.044127|
|4  |diff        | 0.008798| 0.0103155| 0.0116153| 0.0115895| 0.0123020| 0.030695|
|3  |apply+diff2 | 0.065963| 0.0680185| 0.0707167| 0.0687925| 0.0694475| 0.198947|
|2  |apply+diff  | 0.100389| 0.1034455| 0.1049152| 0.1043675| 0.1054970| 0.123954|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff        |  3.052741|  2.517203|  2.357988|  2.518088|  2.341009| 0.6956059|
|3  |apply+diff2 | 22.887925| 16.597975| 14.355944| 14.946768| 13.215509| 4.5085095|
|2  |apply+diff  | 34.833102| 25.242923| 21.298476| 22.676263| 20.075547| 2.8090285|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.002652| 0.0034200| 0.0052344| 0.0046360| 0.0055490| 0.073495|
|4  |diff + t    | 0.013327| 0.0151650| 0.0168942| 0.0170440| 0.0178790| 0.049190|
|3  |apply+diff2 | 0.071804| 0.0733395| 0.0745853| 0.0742120| 0.0751380| 0.111505|
|2  |apply+diff  | 0.107252| 0.1111805| 0.1122536| 0.1124495| 0.1134235| 0.118946|


|   |expr        |       min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  5.025264|  4.43421|  3.227546|  3.676445|  3.222022| 0.6692972|
|3  |apply+diff2 | 27.075415| 21.44430| 14.249116| 16.007765| 13.540818| 1.5171780|
|2  |apply+diff  | 40.441931| 32.50892| 21.445434| 24.255716| 20.440350| 1.6184230|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|    lq|    mean| median|    uq|    max|
|:--|:--------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colDiffs | 2.882| 4.098| 4.92595| 4.6025| 5.255| 44.127|
|2  |rowDiffs | 2.652| 3.420| 5.23438| 4.6360| 5.549| 73.495|


|   |expr     |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 0.9201943| 0.8345534| 1.062613| 1.007279| 1.055947| 1.665534|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614493 32.9    1168576 62.5  1168576  62.5
Vcells 946563  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614487 32.9    1168576 62.5  1168576  62.5
Vcells 951606  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.014319| 0.0155870| 0.0172978| 0.0173450| 0.0181815| 0.027464|
|4  |diff        | 0.117821| 0.1205915| 0.1236599| 0.1222460| 0.1257110| 0.146593|
|3  |apply+diff2 | 0.608607| 0.6171940| 0.6727337| 0.6205785| 0.6260565| 3.135729|
|2  |apply+diff  | 1.118097| 1.1292720| 1.2142051| 1.1366365| 1.1420385| 3.695245|


|   |expr        |       min|        lq|      mean|   median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|4  |diff        |  8.228298|  7.736672|  7.148874|  7.04791|  6.914226|   5.337642|
|3  |apply+diff2 | 42.503457| 39.596715| 38.891242| 35.77852| 34.433710| 114.175976|
|2  |apply+diff  | 78.084852| 72.449605| 70.194110| 65.53108| 62.813217| 134.548682|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.014497| 0.0163455| 0.0176960| 0.0176030| 0.0188085| 0.033521|
|4  |diff + t    | 0.133968| 0.1388660| 0.1696828| 0.1434880| 0.1509780| 2.604395|
|3  |apply+diff2 | 0.611185| 0.6197265| 0.6682780| 0.6267355| 0.6733110| 3.194596|
|2  |apply+diff  | 1.116163| 1.1318695| 1.2500035| 1.1528435| 1.2255790| 3.793508|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |diff + t    |  9.241084|  8.495672|  9.588784|  8.151338|  8.027115|  77.69443|
|3  |apply+diff2 | 42.159412| 37.914197| 37.764420| 35.603903| 35.798229|  95.30133|
|2  |apply+diff  | 76.992688| 69.246551| 70.637750| 65.491308| 65.160911| 113.16810|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|1  |colDiffs | 14.319| 15.5870| 17.29782| 17.345| 18.1815| 27.464|
|2  |rowDiffs | 14.497| 16.3455| 17.69597| 17.603| 18.8085| 33.521|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 1.012431| 1.048662| 1.023017| 1.014875| 1.034486| 1.220543|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614530 32.9    1168576 62.5  1168576  62.5
Vcells 947053  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614524 32.9    1168576 62.5  1168576  62.5
Vcells 952096  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.014210| 0.0161645| 0.0170828| 0.0167840| 0.0176035| 0.027911|
|4  |diff        | 0.134207| 0.1366345| 0.1421580| 0.1378720| 0.1422580| 0.221010|
|3  |apply+diff2 | 0.269471| 0.2735045| 0.3106909| 0.2751995| 0.2807210| 1.743627|
|2  |apply+diff  | 0.437643| 0.4418295| 0.4974871| 0.4447970| 0.4546255| 2.048336|


|   |expr        |       min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|4  |diff        |  9.444546|  8.452751|  8.321729|  8.21449|  8.081234|  7.918383|
|3  |apply+diff2 | 18.963476| 16.920072| 18.187405| 16.39654| 15.946886| 62.470961|
|2  |apply+diff  | 30.798241| 27.333323| 29.122190| 26.50125| 25.825858| 73.388126|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.013402| 0.0149760| 0.0156724| 0.0156185| 0.0161870| 0.028633|
|4  |diff + t    | 0.151193| 0.1537410| 0.1717326| 0.1548125| 0.1562575| 1.601808|
|3  |apply+diff2 | 0.270422| 0.2735075| 0.3050837| 0.2751345| 0.2776210| 1.720249|
|2  |apply+diff  | 0.436025| 0.4412450| 0.4745840| 0.4440670| 0.4476505| 1.907183|


|   |expr        |      min|       lq|     mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|  1.00000|
|4  |diff + t    | 11.28138| 10.26583| 10.95761|  9.912123|  9.653271| 55.94272|
|3  |apply+diff2 | 20.17773| 18.26305| 19.46624| 17.615936| 17.150862| 60.07924|
|2  |apply+diff  | 32.53432| 29.46347| 30.28142| 28.432116| 27.654939| 66.60787|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 13.402| 14.9760| 15.67245| 15.6185| 16.1870| 28.633|
|1  |colDiffs | 14.210| 16.1645| 17.08275| 16.7840| 17.6035| 27.911|


|   |expr     |     min|      lq|     mean|   median|       uq|       max|
|:--|:--------|-------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.06029| 1.07936| 1.089986| 1.074623| 1.087508| 0.9747843|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614569 32.9    1168576 62.5  1168576  62.5
Vcells 947750  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614563 32.9    1168576 62.5  1168576  62.5
Vcells 952793  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    | 0.012222| 0.0144240| 0.0188934| 0.017505| 0.0214620|  0.033399|
|4  |diff        | 0.106039| 0.1120395| 0.1172345| 0.117072| 0.1196015|  0.155422|
|3  |apply+diff2 | 3.716789| 3.7938210| 3.9861051| 3.874630| 3.9951620|  5.454013|
|2  |apply+diff  | 7.409985| 7.6161210| 8.0133614| 7.840997| 8.0608300| 13.046742|


|   |expr        |        min|         lq|       mean|     median|        uq|        max|
|:--|:-----------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|
|4  |diff        |   8.676076|   7.767575|   6.205055|   6.687918|   5.57271|   4.653493|
|3  |apply+diff2 | 304.106447| 263.021423| 210.978930| 221.344216| 186.15050| 163.298692|
|2  |apply+diff  | 606.282523| 528.017263| 424.135938| 447.928992| 375.58615| 390.632714|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.013130| 0.0155485| 0.0189212| 0.0173825| 0.0220830| 0.030117|
|4  |diff + t    | 0.122539| 0.1329720| 0.1389672| 0.1388880| 0.1427185| 0.221437|
|3  |apply+diff2 | 3.701132| 3.7858990| 3.9750257| 3.8898955| 4.0373705| 5.550191|
|2  |apply+diff  | 7.384239| 7.6512460| 7.9908423| 7.8567900| 7.9750170| 9.900839|


|   |expr        |        min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff + t    |   9.332749|   8.552079|   7.344503|   7.990105|   6.462822|   7.352558|
|3  |apply+diff2 | 281.883625| 243.489661| 210.082616| 223.782281| 182.827084| 184.287645|
|2  |apply+diff  | 562.394440| 492.089012| 422.321058| 451.994247| 361.138296| 328.745858|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowDiffs | 13.130| 15.5485| 18.92125| 17.3825| 22.083| 30.117|
|1  |colDiffs | 12.222| 14.4240| 18.89338| 17.5050| 21.462| 33.399|


|   |expr     |       min|        lq|      mean|   median|        uq|      max|
|:--|:--------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowDiffs | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colDiffs | 0.9308454| 0.9276779| 0.9985271| 1.007047| 0.9718788| 1.108975|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614602 32.9    1168576 62.5  1168576  62.5
Vcells 948215  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614596 32.9    1168576 62.5  1168576  62.5
Vcells 998258  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|      mean|     median|         uq|       max|
|:--|:-----------|---------:|---------:|---------:|----------:|----------:|---------:|
|1  |colDiffs    |  0.115950|  0.120210|  0.258894|  0.1281215|  0.1365245|  2.996669|
|4  |diff        |  1.126713|  1.149278|  1.437849|  1.2642730|  1.3473025|  3.953562|
|3  |apply+diff2 |  5.857466|  5.956809|  7.497317|  6.0598965|  7.7736810| 51.305757|
|2  |apply+diff  | 11.005344| 11.164483| 12.373663| 11.7535950| 13.6575690| 15.310325|


|   |expr        |       min|        lq|      mean|    median|         uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|----------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|  1.000000|
|4  |diff        |  9.717232|  9.560586|  5.553813|  9.867766|   9.868577|  1.319319|
|3  |apply+diff2 | 50.517171| 49.553357| 28.959018| 47.298045|  56.939824| 17.120929|
|2  |apply+diff  | 94.914567| 92.874823| 47.794314| 91.737882| 100.037495|  5.109114|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|    median|         uq|       max|
|:--|:-----------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |rowDiffs    |  0.115698|  0.1212625|  0.2407033|  0.128877|  0.1358465|  3.044057|
|4  |diff + t    |  1.267397|  1.3768090|  1.6251803|  1.438612|  1.4983115|  4.114716|
|3  |apply+diff2 |  5.870746|  6.0512680|  6.8056352|  6.214412|  7.4594575|  9.623523|
|2  |apply+diff  | 11.041873| 11.2979875| 13.0537961| 12.624994| 13.8334130| 57.207862|


|   |expr        |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|   1.00000|  1.000000|
|4  |diff + t    | 10.95436| 11.35396|  6.751799| 11.16267|  11.02945|  1.351721|
|3  |apply+diff2 | 50.74198| 49.90222| 28.273959| 48.21972|  54.91093|  3.161414|
|2  |apply+diff  | 95.43703| 93.16967| 54.231895| 97.96158| 101.83121| 18.793295|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 115.950| 120.2100| 258.8940| 128.1215| 136.5245| 2996.669|
|2  |rowDiffs | 115.698| 121.2625| 240.7033| 128.8770| 135.8465| 3044.057|


|   |expr     |       min|       lq|      mean|   median|        uq|      max|
|:--|:--------|---------:|--------:|---------:|--------:|---------:|--------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowDiffs | 0.9978266| 1.008755| 0.9297368| 1.005897| 0.9950339| 1.015814|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614637 32.9    1168576 62.5  1168576  62.5
Vcells 948762  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614631 32.9    1168576 62.5  1168576  62.5
Vcells 998805  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |colDiffs    | 0.116519| 0.119646| 0.1763752| 0.1219775| 0.127756|  1.529150|
|4  |diff        | 1.117307| 1.150305| 1.3089187| 1.1783265| 1.247224|  2.758139|
|3  |apply+diff2 | 2.444814| 2.467404| 3.2851795| 2.4881790| 2.781302| 46.230531|
|2  |apply+diff  | 4.169987| 4.203036| 5.3153493| 4.5528950| 5.623931| 48.536486|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  9.589054|  9.614241|  7.421217|  9.660196|  9.762551|  1.803707|
|3  |apply+diff2 | 20.982106| 20.622541| 18.626084| 20.398672| 21.770422| 30.232829|
|2  |apply+diff  | 35.788043| 35.128926| 30.136601| 37.325695| 44.020872| 31.740827|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowDiffs    | 0.117652| 0.123604| 0.1552385| 0.126174| 0.1331235|  1.482757|
|4  |diff + t    | 1.254860| 1.342374| 1.6341153| 1.433944| 1.4837020|  2.980188|
|3  |apply+diff2 | 2.448706| 2.493101| 2.8238705| 2.534235| 2.6102715|  4.137185|
|2  |apply+diff  | 4.180575| 4.225082| 5.3951557| 4.577574| 5.6564620| 48.648964|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|4  |diff + t    | 10.66586| 10.86028| 10.52648| 11.36481| 11.14530|  2.009896|
|3  |apply+diff2 | 20.81313| 20.17007| 18.19053| 20.08524| 19.60789|  2.790198|
|2  |apply+diff  | 35.53340| 34.18241| 34.75398| 36.27985| 42.49033| 32.809802|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 116.519| 119.646| 176.3752| 121.9775| 127.7560| 1529.150|
|2  |rowDiffs | 117.652| 123.604| 155.2385| 126.1740| 133.1235| 1482.757|


|   |expr     |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.009724| 1.033081| 0.8801607| 1.034404| 1.042014| 0.9696609|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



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
Ncells  614681 32.9    1168576 62.5  1168576  62.5
Vcells 1064505  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614666 32.9    1168576 62.5  1168576  62.5
Vcells 1064633  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.002707| 0.0041885| 0.0045478| 0.0045385| 0.0052095| 0.007943|
|4  |diff        | 0.009229| 0.0102705| 0.0113938| 0.0113515| 0.0122155| 0.025963|
|3  |apply+diff2 | 0.065805| 0.0679380| 0.0693695| 0.0687015| 0.0695410| 0.130732|
|2  |apply+diff  | 0.099921| 0.1024520| 0.1049892| 0.1049525| 0.1059185| 0.133417|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  3.409309|  2.452071|  2.505355|  2.501157|  2.344851|  3.268664|
|3  |apply+diff2 | 24.309198| 16.220126| 15.253529| 15.137490| 13.348882| 16.458769|
|2  |apply+diff  | 36.912080| 24.460308| 23.085864| 23.124931| 20.331798| 16.796802|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.002667| 0.0031750| 0.0043440| 0.0043070| 0.0050975| 0.019932|
|4  |diff + t    | 0.012946| 0.0141870| 0.0157994| 0.0157365| 0.0165910| 0.047327|
|3  |apply+diff2 | 0.065966| 0.0676200| 0.0689641| 0.0685270| 0.0693200| 0.103172|
|2  |apply+diff  | 0.099877| 0.1024735| 0.1043432| 0.1045425| 0.1059120| 0.111199|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  4.854143|  4.468346|  3.637066|  3.653703|  3.254733| 2.374423|
|3  |apply+diff2 | 24.734158| 21.297638| 15.875748| 15.910611| 13.598823| 5.176199|
|2  |apply+diff  | 37.449194| 32.275118| 24.020127| 24.272696| 20.777244| 5.578918|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 2.667| 3.1750| 4.34399| 4.3070| 5.0975| 19.932|
|1  |colDiffs | 2.707| 4.1885| 4.54777| 4.5385| 5.2095|  7.943|


|   |expr     |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colDiffs | 1.014998| 1.319213| 1.046911| 1.05375| 1.021972| 0.3985049|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614709 32.9    1168576 62.5  1168576  62.5
Vcells 1065384  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614703 32.9    1168576 62.5  1168576  62.5
Vcells 1075427  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.012470| 0.0136790| 0.0155552| 0.0151325| 0.0164355| 0.026958|
|4  |diff        | 0.073928| 0.0758965| 0.0788738| 0.0770265| 0.0792075| 0.115989|
|3  |apply+diff2 | 0.619178| 0.6310800| 0.7726054| 0.6414840| 0.6508515| 3.011526|
|2  |apply+diff  | 1.096198| 1.1076285| 1.2161456| 1.1187485| 1.1416360| 3.332758|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  5.928468|  5.548395|  5.070591|  5.090137|  4.819294|   4.302582|
|3  |apply+diff2 | 49.653408| 46.134951| 49.668788| 42.391145| 39.600347| 111.711774|
|2  |apply+diff  | 87.906816| 80.972915| 78.182828| 73.930183| 69.461592| 123.627791|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowDiffs    | 0.012385| 0.0140680| 0.0606137| 0.014842| 0.0162155|  2.215357|
|4  |diff + t    | 0.090266| 0.0931300| 0.0971303| 0.094839| 0.0983830|  0.127606|
|3  |apply+diff2 | 0.618230| 0.6260475| 0.6766395| 0.631076| 0.6367535|  2.851691|
|2  |apply+diff  | 1.095554| 1.1049775| 1.6573059| 1.110511| 1.1204050| 44.790397|


|   |expr        |       min|        lq|      mean|    median|       uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.0000000|
|4  |diff + t    |  7.288333|  6.619989|  1.602447|  6.389907|  6.06722|  0.0576006|
|3  |apply+diff2 | 49.917642| 44.501528| 11.163140| 42.519607| 39.26820|  1.2872377|
|2  |apply+diff  | 88.458135| 78.545458| 27.342092| 74.822194| 69.09469| 20.2181396|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|      max|
|:--|:--------|------:|------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs | 12.385| 14.068| 60.61372| 14.8420| 16.2155| 2215.357|
|1  |colDiffs | 12.470| 13.679| 15.55515| 15.1325| 16.4355|   26.958|


|   |expr     |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.006863| 0.9723486| 0.2566275| 1.019573| 1.013567| 0.0121687|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614746 32.9    1168576 62.5  1168576  62.5
Vcells 1066349  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614740 32.9    1168576 62.5  1168576  62.5
Vcells 1076392  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.012609| 0.0140275| 0.0153699| 0.0151605| 0.0160280| 0.022916|
|4  |diff        | 0.094168| 0.0964600| 0.1300342| 0.1039260| 0.1057040| 1.505823|
|3  |apply+diff2 | 0.278550| 0.2951075| 0.3577027| 0.3056640| 0.3085545| 1.729440|
|2  |apply+diff  | 0.408772| 0.4387570| 0.4967234| 0.4453755| 0.4507870| 1.859136|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff        |  7.468316|  6.876493|  8.460301|  6.855051|  6.594959| 65.71055|
|3  |apply+diff2 | 22.091363| 21.037783| 23.272891| 20.161868| 19.250967| 75.46867|
|2  |apply+diff  | 32.419066| 31.278346| 32.317868| 29.377362| 28.124969| 81.12829|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.012068| 0.013729| 0.0146470| 0.0144945| 0.0151225| 0.027465|
|4  |diff + t    | 0.113328| 0.114788| 0.1712116| 0.1160125| 0.1191125| 1.470128|
|3  |apply+diff2 | 0.279725| 0.282855| 0.3290128| 0.2846620| 0.2908885| 1.703953|
|2  |apply+diff  | 0.404940| 0.412398| 0.4734631| 0.4160155| 0.4213200| 1.788722|


|   |expr        |       min|        lq|     mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|4  |diff + t    |  9.390785|  8.360988| 11.68921|  8.003898|  7.876508| 53.52733|
|3  |apply+diff2 | 23.179069| 20.602739| 22.46286| 19.639312| 19.235477| 62.04089|
|2  |apply+diff  | 33.554856| 30.038459| 32.32498| 28.701611| 27.860473| 65.12733|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 12.068| 13.7290| 14.64697| 14.4945| 15.1225| 27.465|
|1  |colDiffs | 12.609| 14.0275| 15.36993| 15.1605| 16.0280| 22.916|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.044829| 1.021742| 1.049359| 1.045948| 1.059878| 0.834371|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614785 32.9    1168576 62.5  1168576  62.5
Vcells 1066376  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614779 32.9    1168576 62.5  1168576  62.5
Vcells 1076419  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.010958| 0.013147| 0.0181329| 0.0163490| 0.0218905| 0.032842|
|4  |diff        | 0.080088| 0.084098| 0.0894463| 0.0897275| 0.0926415| 0.108179|
|3  |apply+diff2 | 3.737048| 3.850167| 4.0454511| 3.9321810| 4.0347725| 5.467262|
|2  |apply+diff  | 7.458116| 7.790610| 8.0966539| 7.9841605| 8.1850520| 9.876790|


|   |expr        |        min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff        |   7.308633|   6.396744|   4.932814|   5.488256|   4.232041|   3.293922|
|3  |apply+diff2 | 341.033765| 292.855176| 223.099937| 240.515077| 184.316142| 166.471652|
|2  |apply+diff  | 680.609235| 592.577052| 446.517074| 488.357728| 373.908865| 300.736557|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.011514| 0.013440| 0.0180331| 0.0157175| 0.0213310| 0.040819|
|4  |diff + t    | 0.095128| 0.099387| 0.1088392| 0.1086820| 0.1161985| 0.130411|
|3  |apply+diff2 | 3.755033| 3.828893| 4.0371889| 3.9000670| 3.9771690| 8.934791|
|2  |apply+diff  | 7.502526| 7.813123| 8.1521161| 8.0146340| 8.2964645| 9.795702|


|   |expr        |        min|         lq|       mean|     median|       uq|       max|
|:--|:-----------|----------:|----------:|----------:|----------:|--------:|---------:|
|1  |rowDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.0000|   1.00000|
|4  |diff + t    |   8.261942|   7.394866|   6.035535|   6.914713|   5.4474|   3.19486|
|3  |apply+diff2 | 326.127584| 284.887909| 223.877083| 248.135327| 186.4502| 218.88804|
|2  |apply+diff  | 651.600313| 581.333519| 452.065047| 509.917862| 388.9393| 239.97898|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 11.514| 13.440| 18.03306| 15.7175| 21.3310| 40.819|
|1  |colDiffs | 10.958| 13.147| 18.13291| 16.3490| 21.8905| 32.842|


|   |expr     |      min|        lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 0.951711| 0.9781994| 1.005537| 1.040178| 1.026229| 0.8045763|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614818 32.9    1168576 62.5  1168576  62.5
Vcells 1067516  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614812 32.9    1168576 62.5  1168576  62.5
Vcells 1167559  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|        uq|       max|
|:--|:-----------|---------:|----------:|----------:|----------:|---------:|---------:|
|1  |colDiffs    |  0.096232|  0.1072295|  0.7839337|  0.1280610|  0.144619| 44.313010|
|4  |diff        |  0.703412|  0.7621275|  1.2461909|  0.9451765|  1.203699|  3.536885|
|3  |apply+diff2 |  5.996762|  6.1792880|  8.4510859|  6.8342225|  8.061098| 52.378908|
|2  |apply+diff  | 10.810460| 12.4186945| 13.6971664| 12.9627720| 13.489399| 55.625557|


|   |expr        |        min|         lq|      mean|     median|        uq|      max|
|:--|:-----------|----------:|----------:|---------:|----------:|---------:|--------:|
|1  |colDiffs    |   1.000000|   1.000000|  1.000000|   1.000000|  1.000000| 1.000000|
|4  |diff        |   7.309544|   7.107442|  1.589664|   7.380674|  8.323242| 0.079816|
|3  |apply+diff2 |  62.315675|  57.626754| 10.780358|  53.366931| 55.740238| 1.182021|
|2  |apply+diff  | 112.337476| 115.814160| 17.472354| 101.223417| 93.275427| 1.255287|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|     median|        uq|       max|
|:--|:-----------|---------:|----------:|---------:|----------:|---------:|---------:|
|1  |rowDiffs    |  0.092362|  0.1129370|  1.158237|  0.1294605|  0.144272| 43.726637|
|4  |diff + t    |  0.906749|  0.9984805|  2.007233|  1.0789625|  2.544935| 44.377149|
|3  |apply+diff2 |  6.162253|  6.4276260|  7.403523|  7.7603745|  8.062524|  9.098061|
|2  |apply+diff  | 10.912202| 12.3017930| 14.644854| 13.0504265| 13.589346| 57.040834|


|   |expr        |        min|        lq|      mean|     median|       uq|       max|
|:--|:-----------|----------:|---------:|---------:|----------:|--------:|---------:|
|1  |rowDiffs    |   1.000000|   1.00000|  1.000000|   1.000000|  1.00000| 1.0000000|
|4  |diff + t    |   9.817338|   8.84104|  1.733008|   8.334299| 17.63984| 1.0148768|
|3  |apply+diff2 |  66.718488|  56.91338|  6.392062|  59.943956| 55.88419| 0.2080668|
|2  |apply+diff  | 118.146012| 108.92615| 12.644092| 100.806242| 94.19254| 1.3044871|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|       lq|      mean|   median|      uq|      max|
|:--|:--------|------:|--------:|---------:|--------:|-------:|--------:|
|1  |colDiffs | 96.232| 107.2295|  783.9337| 128.0610| 144.619| 44313.01|
|2  |rowDiffs | 92.362| 112.9370| 1158.2369| 129.4605| 144.272| 43726.64|


|   |expr     |       min|       lq|     mean|   median|        uq|       max|
|:--|:--------|---------:|--------:|--------:|--------:|---------:|---------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs | 0.9597847| 1.053227| 1.477468| 1.010928| 0.9976006| 0.9867675|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614853 32.9    1168576 62.5  1168576  62.5
Vcells 1067539  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614847 32.9    1168576 62.5  1168576  62.5
Vcells 1167582  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|    median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|---------:|--------:|---------:|
|1  |colDiffs    | 0.094230| 0.102528| 0.220435| 0.1121285| 0.124663|  1.576118|
|4  |diff        | 0.686820| 0.888730| 1.640403| 0.9966135| 1.098000| 45.322704|
|3  |apply+diff2 | 2.525932| 2.568083| 3.702697| 2.7900665| 3.910449| 48.662918|
|2  |apply+diff  | 3.851469| 5.157217| 6.977437| 5.2881000| 5.592465| 49.811255|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff        |  7.288761|  8.668169|  7.441664|  8.888137|  8.807742| 28.75591|
|3  |apply+diff2 | 26.806028| 25.047626| 16.797231| 24.882759| 31.368161| 30.87517|
|2  |apply+diff  | 40.873066| 50.300572| 31.653042| 47.161070| 44.860664| 31.60376|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs    | 0.096700| 0.107422| 0.648873| 0.116061| 0.126873| 44.51318|
|4  |diff + t    | 0.871370| 1.199844| 1.963571| 1.281448| 1.501594| 45.72872|
|3  |apply+diff2 | 2.604198| 2.798613| 4.426062| 3.899531| 4.202542| 47.43042|
|2  |apply+diff  | 3.957223| 5.284492| 6.674528| 5.462165| 5.675051| 49.63634|


|   |expr        |       min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.000000|  1.00000|  1.000000|  1.00000|  1.00000| 1.000000|
|4  |diff + t    |  9.011065| 11.16944|  3.026124| 11.04116| 11.83541| 1.027308|
|3  |apply+diff2 | 26.930693| 26.05251|  6.821152| 33.59898| 33.12401| 1.065537|
|2  |apply+diff  | 40.922678| 49.19376| 10.286338| 47.06288| 44.73017| 1.115093|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|    mean|   median|      uq|       max|
|:--|:--------|-----:|-------:|-------:|--------:|-------:|---------:|
|1  |colDiffs | 94.23| 102.528| 220.435| 112.1285| 124.663|  1576.118|
|2  |rowDiffs | 96.70| 107.422| 648.873| 116.0610| 126.873| 44513.178|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs | 1.026212| 1.047733| 2.943603| 1.035071| 1.017728| 28.24229|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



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
Total processing time was 27.93 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colDiffs')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:41:35 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



