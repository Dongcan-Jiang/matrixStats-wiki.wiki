





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks

This report benchmark the performance of colCummins() and rowCummins() against alternative methods.

## Alternative methods

* apply() + cummin()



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
Ncells 610376 32.6    1168576 62.5  1168576  62.5
Vcells 942691  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609282 32.6    1168576 62.5  1168576  62.5
Vcells 939808  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins   | 0.002662| 0.0033655| 0.0049952| 0.0042490| 0.0049730| 0.077721|
|2  |apply+cummin | 0.035081| 0.0367200| 0.0389235| 0.0374775| 0.0386235| 0.087389|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+cummin | 13.17844| 10.91071| 7.792258| 8.820311| 7.76664| 1.124394|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.002784| 0.0033725| 0.0049854| 0.003965| 0.0050420| 0.064377|
|2  |apply+cummin | 0.035136| 0.0364165| 0.0387791| 0.037259| 0.0385455| 0.084921|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |apply+cummin | 12.62069| 10.79807| 7.778549| 9.396973| 7.644883| 1.31912|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|    uq|    max|
|:--|:----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCummins | 2.784| 3.3725| 4.98539|  3.965| 5.042| 64.377|
|1  |colCummins | 2.662| 3.3655| 4.99515|  4.249| 4.973| 77.721|


|   |expr       |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 0.9561782| 0.9979244| 1.001958| 1.071627| 0.986315| 1.207279|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609377 32.6    1168576 62.5  1168576  62.5
Vcells 940895  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609371 32.6    1168576 62.5  1168576  62.5
Vcells 945938  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins   | 0.025611| 0.0265020| 0.0281143| 0.0278965| 0.0287655| 0.046081|
|2  |apply+cummin | 0.328573| 0.3356115| 0.3665775| 0.3412015| 0.3446160| 2.529899|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 12.82937| 12.66363| 13.03884| 12.23098| 11.98018| 54.90113|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.018790| 0.019408| 0.0212314| 0.0205620| 0.0214890| 0.038452|
|2  |apply+cummin | 0.330927| 0.334288| 0.3649610| 0.3400705| 0.3478915| 2.486947|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 17.61187| 17.22424| 17.18972| 16.53879| 16.18928| 64.67666|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|      uq|    max|
|:--|:----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCummins | 18.790| 19.408| 21.23135| 20.5620| 21.4890| 38.452|
|1  |colCummins | 25.611| 26.502| 28.11427| 27.8965| 28.7655| 46.081|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.363012| 1.365519| 1.324187| 1.356702| 1.338615| 1.198403|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609412 32.6    1168576 62.5  1168576  62.5
Vcells 941132  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609406 32.6    1168576 62.5  1168576  62.5
Vcells 946175  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCummins   | 0.022884| 0.0233815| 0.0247705| 0.024926| 0.0254165| 0.041811|
|2  |apply+cummin | 0.247367| 0.2489550| 0.2663258| 0.250064| 0.2536550| 1.556053|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.0000|  1.00000|  1.00000|  1.00000| 1.000000|  1.00000|
|2  |apply+cummin | 10.8096| 10.64752| 10.75175| 10.03226| 9.979934| 37.21635|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.022528| 0.0231885| 0.0376279| 0.024768| 0.0252365| 1.314862|
|2  |apply+cummin | 0.243101| 0.2491865| 0.2542294| 0.251071| 0.2565965| 0.311994|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cummin | 10.79106| 10.74612| 6.756406| 10.13691| 10.16767| 0.2372827|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|      max|
|:--|:----------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowCummins | 22.528| 23.1885| 37.62791| 24.768| 25.2365| 1314.862|
|1  |colCummins | 22.884| 23.3815| 24.77047| 24.926| 25.4165|   41.811|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.015803| 1.008323| 0.6583004| 1.006379| 1.007132| 0.0317988|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609450 32.6    1168576 62.5  1168576  62.5
Vcells 941722  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609444 32.6    1168576 62.5  1168576  62.5
Vcells 946765  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.038046| 0.0393335| 0.0425652| 0.0419755| 0.044106| 0.057695|
|2  |apply+cummin | 1.071919| 1.0945800| 1.1422251| 1.1128945| 1.143537| 2.279065|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 28.17429| 27.82819| 26.8347| 26.51295| 25.92702| 39.50195|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.017154| 0.0180945| 0.0209118| 0.0196935| 0.0215655| 0.049564|
|2  |apply+cummin | 1.077711| 1.1095390| 1.1754072| 1.1446090| 1.1933135| 2.368417|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 62.82564| 61.31913| 56.20787| 58.12116| 55.33438| 47.78503|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins | 17.154| 18.0945| 20.91179| 19.6935| 21.5655| 49.564|
|1  |colCummins | 38.046| 39.3335| 42.56523| 41.9755| 44.1060| 57.695|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 2.217908| 2.173782| 2.035466| 2.131439| 2.045211| 1.164051|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609485 32.6    1168576 62.5  1168576  62.5
Vcells 942116  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609479 32.6    1168576 62.5  1168576  62.5
Vcells 992159  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins   | 0.237575| 0.239987| 0.6828793| 0.246151| 0.257013| 41.946832|
|2  |apply+cummin | 3.044885| 3.127296| 3.6349210| 3.172404| 3.336777|  5.575099|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cummin | 12.81652| 13.03111| 5.322934| 12.88804| 12.98291| 0.1329087|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCummins   | 0.145331| 0.1464995| 0.2322992| 0.1528255| 0.161410| 2.223939|
|2  |apply+cummin | 3.060387| 3.1803195| 3.6851965| 3.2714240| 3.418679| 5.731221|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 21.05805| 21.70874| 15.86401| 21.40627| 21.18009| 2.577059|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCummins | 145.331| 146.4995| 232.2992| 152.8255| 161.410|  2223.939|
|1  |colCummins | 237.575| 239.9870| 682.8793| 246.1510| 257.013| 41946.832|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|1  |colCummins | 1.634717| 1.638142| 2.939655| 1.610667| 1.592299| 18.8615|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609521 32.6    1168576 62.5  1168576  62.5
Vcells 942577  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609515 32.6    1168576 62.5  1168576  62.5
Vcells 992620  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCummins   | 0.203734| 0.2091785| 0.2929319| 0.216930| 0.229474| 1.556756|
|2  |apply+cummin | 2.219791| 2.2635745| 2.5737144| 2.324986| 2.505530| 3.805428|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.00000|
|2  |apply+cummin | 10.89554| 10.82126| 8.786051| 10.71768| 10.91858| 2.44446|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowCummins   | 0.160400| 0.161555| 0.5893301| 0.1652985| 0.175984| 40.901268|
|2  |apply+cummin | 2.231308| 2.250358| 2.5946502| 2.3006155| 2.496040|  4.107015|


|   |expr         |     min|       lq|     mean|   median|       uq|       max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins   |  1.0000|  1.00000| 1.000000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cummin | 13.9109| 13.92936| 4.402711| 13.91795| 14.18333| 0.1004129|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCummins | 160.400| 161.5550| 589.3301| 165.2985| 175.984| 40901.268|
|1  |colCummins | 203.734| 209.1785| 292.9319| 216.9300| 229.474|  1556.756|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.270162| 1.294782| 0.4970591| 1.312353| 1.303948| 0.0380613|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x100,benchmark.png)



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
Ncells  609565 32.6    1168576 62.5  1168576  62.5
Vcells 1058195  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609550 32.6    1168576 62.5  1168576  62.5
Vcells 1058323  8.1    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.003051| 0.0035920| 0.0046917| 0.0050485| 0.005416| 0.020057|
|2  |apply+cummin | 0.035710| 0.0374075| 0.0390496| 0.0384765| 0.039415| 0.089111|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 11.70436| 10.41411| 8.323191| 7.621373| 7.277511| 4.442888|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.003187| 0.0037185| 0.0047179| 0.0046810| 0.0054080| 0.020566|
|2  |apply+cummin | 0.036245| 0.0377245| 0.0397390| 0.0389755| 0.0396185| 0.090849|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 11.37276| 10.14509| 8.422962| 8.326319| 7.325906| 4.417436|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|    uq|    max|
|:--|:----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCummins | 3.187| 3.7185| 4.71794| 4.6810| 5.408| 20.566|
|1  |colCummins | 3.051| 3.5920| 4.69166| 5.0485| 5.416| 20.057|


|   |expr       |       min|        lq|      mean|   median|       uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 0.9573266| 0.9659809| 0.9944298| 1.078509| 1.001479| 0.9752504|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609593 32.6    1168576 62.5  1168576  62.5
Vcells 1058882  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609587 32.6    1168576 62.5  1168576  62.5
Vcells 1068925  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCummins   | 0.051388| 0.0520845| 0.0541861| 0.053354| 0.054226| 0.092347|
|2  |apply+cummin | 0.385935| 0.3948615| 0.4582998| 0.401091| 0.409114| 2.254193|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |apply+cummin | 7.510216| 7.581171| 8.457884| 7.517543| 7.54461| 24.41003|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.046134| 0.0468435| 0.0485703| 0.0481655| 0.0489685| 0.065410|
|2  |apply+cummin | 0.393125| 0.3983705| 0.4682945| 0.4056270| 0.4158745| 2.427138|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cummin | 8.521373| 8.504285| 9.641586| 8.421526| 8.492694| 37.10653|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins | 46.134| 46.8435| 48.57028| 48.1655| 48.9685| 65.410|
|1  |colCummins | 51.388| 52.0845| 54.18611| 53.3540| 54.2260| 92.347|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.113886| 1.111883| 1.115623| 1.107722| 1.107365| 1.411818|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609628 32.6    1168576 62.5  1168576  62.5
Vcells 1059678  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609622 32.6    1168576 62.5  1168576  62.5
Vcells 1069721  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.048475| 0.050315| 0.0650028| 0.0511325| 0.054506| 1.270271|
|2  |apply+cummin | 0.302500| 0.311302| 0.3485576| 0.3150415| 0.342703| 1.534885|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 6.24033| 6.187062| 5.362195| 6.161277| 6.287436| 1.208313|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins   | 0.047939| 0.0485885| 0.0621689| 0.0499440| 0.0503715| 1.241302|
|2  |apply+cummin | 0.300797| 0.3061890| 0.3361694| 0.3081005| 0.3135235| 1.522253|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cummin | 6.274578| 6.301676| 5.407359| 6.168919| 6.224224| 1.226336|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins | 47.939| 48.5885| 62.16888| 49.9440| 50.3715| 1241.302|
|1  |colCummins | 48.475| 50.3150| 65.00278| 51.1325| 54.5060| 1270.271|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCummins | 1.011181| 1.035533| 1.045584| 1.023797| 1.08208| 1.023338|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609666 32.6    1168576 62.5  1168576  62.5
Vcells 1059704  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609660 32.6    1168576 62.5  1168576  62.5
Vcells 1069747  8.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins   | 0.063648| 0.0645405| 0.0679112| 0.0664185| 0.068737| 0.087140|
|2  |apply+cummin | 1.158535| 1.1906690| 1.2492709| 1.2016025| 1.222594| 2.338008|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCummins   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cummin | 18.20222| 18.4484| 18.39566| 18.09138| 17.78655| 26.83048|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|     mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.044633| 0.0457675| 0.059889| 0.046689| 0.0489805| 1.185822|
|2  |apply+cummin | 1.152270| 1.1889820| 1.251435| 1.207728| 1.2281215| 2.404861|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 25.81655| 25.97874| 20.89589| 25.86752| 25.07368| 2.028012|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCummins | 44.633| 45.7675| 59.88905| 46.6890| 48.9805| 1185.822|
|1  |colCummins | 63.648| 64.5405| 67.91117| 66.4185| 68.7370|   87.140|


|   |expr       |     min|       lq|    mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowCummins | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.42603| 1.410182| 1.13395| 1.422573| 1.403354| 0.0734849|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609701 32.6    1168576 62.5  1168576  62.5
Vcells 1060654  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609695 32.6    1168576 62.5  1168576  62.5
Vcells 1160697  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|       max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colCummins   | 0.482032| 0.492316| 0.6532619| 0.5131865| 0.5408305|  2.226018|
|2  |apply+cummin | 3.680031| 3.887872| 5.5555921| 4.8051915| 5.4838445| 46.885153|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|
|2  |apply+cummin | 7.634412| 7.897108| 8.504387| 9.363441| 10.13967| 21.06234|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCummins   | 0.424063| 0.431382| 0.9444025| 0.438914| 0.4492115| 42.85236|
|2  |apply+cummin | 3.745485| 3.914178| 5.2453998| 5.306718| 5.6453955| 46.15451|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.000000|  1.00000|  1.00000| 1.000000|
|2  |apply+cummin | 8.832379| 9.073578| 5.554199| 12.09057| 12.56734| 1.077059|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|       max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowCummins | 424.063| 431.382| 944.4025| 438.9140| 449.2115| 42852.364|
|1  |colCummins | 482.032| 492.316| 653.2619| 513.1865| 540.8305|  2226.018|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.136699| 1.141253| 0.6917198| 1.169219| 1.203955| 0.0519462|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609737 32.6    1168576 62.5  1168576  62.5
Vcells 1060678  8.1    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609731 32.6    1168576 62.5  1168576  62.5
Vcells 1160721  8.9    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colCummins   | 0.454526| 0.4655145| 0.5915576| 0.471921| 0.488658|  1.741961|
|2  |apply+cummin | 2.809021| 2.8965990| 4.2986068| 3.194970| 4.087072| 44.739798|


|   |expr         |      min|      lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCummins   | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |apply+cummin | 6.180111| 6.22236| 7.266591| 6.770137| 8.36387| 25.68358|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowCummins   | 0.431591| 0.4393125| 0.5693054| 0.446483| 0.4617945|  1.784681|
|2  |apply+cummin | 2.856332| 2.9850760| 4.3781812| 3.269750| 4.1632765| 44.832560|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cummin | 6.618145| 6.794881| 7.690391| 7.323346| 9.015431| 25.12077|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins | 431.591| 439.3125| 569.3054| 446.483| 461.7945| 1784.681|
|1  |colCummins | 454.526| 465.5145| 591.5575| 471.921| 488.6580| 1741.961|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.053141| 1.059643| 1.039087| 1.056974| 1.058172| 0.9760629|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
Total processing time was 11.72 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCummins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:09:01 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



