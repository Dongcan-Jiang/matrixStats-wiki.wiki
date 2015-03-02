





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
Ncells  650693 34.8    1168576 62.5  1168576  62.5
Vcells 1013573  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649320 34.7    1168576 62.5  1168576  62.5
Vcells 1009770  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |colDiffs    | 0.002311| 0.005005| 0.0070225| 0.0057750| 0.0077000| 0.081226|   100|a    |
|4  |diff        | 0.015784| 0.019249| 0.0258584| 0.0238680| 0.0282955| 0.085076|   100| b   |
|3  |apply+diff2 | 0.088540| 0.097009| 0.1180508| 0.0993190| 0.1484005| 0.426915|   100|  c  |
|2  |apply+diff  | 0.187858| 0.195943| 0.2326555| 0.1995995| 0.2900635| 0.488892|   100|   d |


|   |expr        |       min|        lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000| 1.000000|   100|a    |
|4  |diff        |  6.829944|  3.845954|  3.682225|  4.132987|  3.67474| 1.047399|   100| b   |
|3  |apply+diff2 | 38.312419| 19.382418| 16.810420| 17.198095| 19.27279| 5.255891|   100|  c  |
|2  |apply+diff  | 81.288620| 39.149451| 33.130104| 34.562684| 37.67058| 6.018910|   100|   d |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    | 0.003465| 0.0053910| 0.0100598| 0.008085| 0.0103950| 0.170920|   100|a    |
|4  |diff + t    | 0.037726| 0.0458110| 0.0537405| 0.049660| 0.0573590| 0.159757|   100| b   |
|3  |apply+diff2 | 0.139354| 0.1485935| 0.1737961| 0.151673| 0.1601415| 1.790806|   100|  c  |
|2  |apply+diff  | 0.281787| 0.2896790| 0.3135344| 0.295453| 0.3141230| 0.499671|   100|   d |


|   |expr        |      min|        lq|      mean|    median|        uq|        max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:----|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a    |
|4  |diff + t    | 10.88773|  8.497681|  5.342123|  6.142239|  5.517941|  0.9346887|   100| b   |
|3  |apply+diff2 | 40.21760| 27.563254| 17.276363| 18.759802| 15.405628| 10.4774514|   100|  c  |
|2  |apply+diff  | 81.32381| 53.733816| 31.167186| 36.543352| 30.218663|  2.9234203|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|     mean| median|     uq|     max| neval|cld |
|:--------|-----:|-----:|--------:|------:|------:|-------:|-----:|:---|
|colDiffs | 2.311| 5.005|  7.02248|  5.775|  7.700|  81.226|   100|a   |
|rowDiffs | 3.465| 5.391| 10.05976|  8.085| 10.395| 170.920|   100|a   |


|expr     |      min|       lq|     mean| median|   uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|------:|----:|--------:|-----:|:---|
|colDiffs | 1.000000| 1.000000| 1.000000|    1.0| 1.00| 1.000000|   100|a   |
|rowDiffs | 1.499351| 1.077123| 1.432508|    1.4| 1.35| 2.104252|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649420 34.7    1168576 62.5  1168576  62.5
Vcells 1011185  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649414 34.7    1168576 62.5  1168576  62.5
Vcells 1016228  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|        max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|----------:|-----:|:---|
|1  |colDiffs    | 0.020788| 0.039459| 0.0460915| 0.046196| 0.057167|   0.070447|   100|a   |
|4  |diff        | 0.194788| 0.227316| 0.2941096| 0.294683| 0.346652|   0.432304|   100|a   |
|3  |apply+diff2 | 0.706007| 0.826112| 2.3844397| 1.260340| 1.316350| 113.157184|   100| b  |
|2  |apply+diff  | 1.887044| 2.167292| 3.0248451| 3.059229| 3.155467|   9.837496|   100| b  |


|   |expr        |       min|        lq|      mean|    median|        uq|         max| neval|cld |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|-----------:|-----:|:---|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|    1.000000|   100|a   |
|4  |diff        |  9.370214|  5.760815|  6.380997|  6.378972|  6.063848|    6.136585|   100|a   |
|3  |apply+diff2 | 33.962238| 20.935959| 51.732765| 27.282449| 23.026405| 1606.273993|   100| b  |
|2  |apply+diff  | 90.775640| 54.925150| 65.626991| 66.222812| 55.197360|  139.643931|   100| b  |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |rowDiffs    | 0.020019| 0.0294495| 0.0389275| 0.0398435| 0.047350| 0.067368|   100|a    |
|4  |diff + t    | 0.226353| 0.2354005| 0.2843702| 0.2748585| 0.303922| 0.498902|   100| b   |
|3  |apply+diff2 | 0.729103| 0.8184130| 1.1556632| 0.8671095| 1.128493| 7.762981|   100|  c  |
|2  |apply+diff  | 1.972504| 2.0783665| 2.4704384| 2.1486210| 2.999561| 7.560495|   100|   d |


|   |expr        |      min|        lq|      mean|    median|        uq|        max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:----|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a    |
|4  |diff + t    | 11.30691|  7.993361|  7.305131|  6.898453|  6.418627|   7.405623|   100| b   |
|3  |apply+diff2 | 36.42055| 27.790387| 29.687609| 21.762885| 23.833009| 115.232469|   100|  c  |
|2  |apply+diff  | 98.53159| 70.573915| 63.462616| 53.926513| 63.348712| 112.226799|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|    max| neval|cld |
|:--|:--------|------:|-------:|--------:|-------:|------:|------:|-----:|:---|
|2  |rowDiffs | 20.019| 29.4495| 38.92746| 39.8435| 47.350| 67.368|   100|a   |
|1  |colDiffs | 20.788| 39.4590| 46.09148| 46.1960| 57.167| 70.447|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colDiffs | 1.038414| 1.339887| 1.184035| 1.159436| 1.207328| 1.045704|   100| b  |
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649455 34.7    1168576 62.5  1168576  62.5
Vcells 1011667  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649449 34.7    1168576 62.5  1168576  62.5
Vcells 1016710  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |colDiffs    | 0.019248| 0.0234830| 0.0607505| 0.032722| 0.0400360| 2.795536|   100|a    |
|4  |diff        | 0.205182| 0.2138425| 0.2847822| 0.223274| 0.2985325| 3.052685|   100| b   |
|3  |apply+diff2 | 0.394579| 0.4715695| 0.6089594| 0.486775| 0.6805995| 4.424660|   100|  c  |
|2  |apply+diff  | 0.685988| 0.7650965| 0.9176731| 0.782227| 0.8245720| 4.882370|   100|   d |


|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |colDiffs    |  1.00000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|   100|a    |
|4  |diff        | 10.65991|  9.106268|  4.687732|  6.82336|  7.456602| 1.091986|   100| b   |
|3  |apply+diff2 | 20.49974| 20.081314| 10.023937| 14.87608| 16.999688| 1.582759|   100|  c  |
|2  |apply+diff  | 35.63944| 32.580867| 15.105601| 23.90523| 20.595764| 1.746488|   100|   d |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    | 0.023868| 0.0294495| 0.0387042| 0.0388810| 0.0465800| 0.061979|   100|a    |
|4  |diff + t    | 0.236747| 0.2479115| 0.2940480| 0.2694685| 0.3437650| 0.486197|   100| b   |
|3  |apply+diff2 | 0.389959| 0.4170985| 0.6755333| 0.5193035| 0.6434515| 4.679500|   100|  c  |
|2  |apply+diff  | 0.684449| 0.7385350| 0.9857099| 0.9893330| 1.1277235| 3.650133|   100|   d |


|   |expr        |       min|       lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |rowDiffs    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|4  |diff + t    |  9.919013|  8.41819|  7.597309|  6.930596|  7.380099|  7.844544|   100| b   |
|3  |apply+diff2 | 16.338151| 14.16318| 17.453734| 13.356228| 13.813901| 75.501379|   100|  c  |
|2  |apply+diff  | 28.676429| 25.07801| 25.467757| 25.445153| 24.210466| 58.893061|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean| median|     uq|      max| neval|cld |
|:--------|------:|-------:|--------:|------:|------:|--------:|-----:|:---|
|colDiffs | 19.248| 23.4830| 60.75052| 32.722| 40.036| 2795.536|   100|a   |
|rowDiffs | 23.868| 29.4495| 38.70423| 38.881| 46.580|   61.979|   100|a   |


|expr     |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowDiffs | 1.240025| 1.254077| 0.6371012| 1.188222| 1.163453| 0.0221707|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649492 34.7    1168576 62.5  1168576  62.5
Vcells 1012405  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649486 34.7    1168576 62.5  1168576  62.5
Vcells 1017448  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|     median|         uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |colDiffs    |  0.022328|  0.036187|  0.0440705|  0.0435005|  0.0508145|  0.200947|   100|a   |
|4  |diff        |  0.179774|  0.183239|  0.2359045|  0.2248140|  0.2492590|  0.523538|   100|a   |
|3  |apply+diff2 |  4.034703|  4.339008|  5.4888770|  4.5337950|  7.1522515| 12.278104|   100| b  |
|2  |apply+diff  | 13.765565| 14.511221| 17.2936946| 16.3047215| 19.8822900| 25.466238|   100|  c |


|   |expr        |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|4  |diff        |   8.051505|   5.063669|   5.352892|   5.168079|   4.905273|   2.605354|   100|a   |
|3  |apply+diff2 | 180.701496| 119.905159| 124.547701| 104.223974| 140.752177|  61.101206|   100| b  |
|2  |apply+diff  | 616.515810| 401.006480| 392.409944| 374.816876| 391.271979| 126.731118|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|    median|         uq|       max| neval|cld |
|:--|:-----------|---------:|----------:|----------:|---------:|----------:|---------:|-----:|:---|
|1  |rowDiffs    |  0.017709|  0.0302195|  0.0372298|  0.037726|  0.0461955|  0.065058|   100|a   |
|4  |diff + t    |  0.212111|  0.2731255|  0.2916921|  0.287946|  0.3012270|  0.416521|   100|a   |
|3  |apply+diff2 |  4.024308|  4.3780815|  5.1390732|  4.510121|  6.2541535|  8.007041|   100| b  |
|2  |apply+diff  | 13.744393| 14.3093130| 16.8832375| 15.668777| 18.2982050| 26.757758|   100|  c |


|   |expr        |       min|         lq|       mean|     median|       uq|        max| neval|cld |
|:--|:-----------|---------:|----------:|----------:|----------:|--------:|----------:|-----:|:---|
|1  |rowDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.0000|   1.000000|   100|a   |
|4  |diff + t    |  11.97758|   9.038055|   7.834899|   7.632561|   6.5207|   6.402303|   100|a   |
|3  |apply+diff2 | 227.24648| 144.876040| 138.036367| 119.549396| 135.3845| 123.075425|   100| b  |
|2  |apply+diff  | 776.12474| 473.512566| 453.486584| 415.331005| 396.1036| 411.290817|   100|  c |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:--------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowDiffs | 17.709| 30.2195| 37.22985| 37.7260| 46.1955|  65.058|   100|a   |
|1  |colDiffs | 22.328| 36.1870| 44.07048| 43.5005| 50.8145| 200.947|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colDiffs | 1.260828| 1.197472| 1.183741| 1.153064| 1.099988| 3.088736|   100| b  |
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649531 34.7    1168576 62.5  1168576  62.5
Vcells 1013415  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649525 34.7    1168576 62.5  1168576  62.5
Vcells 1063458  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|     median|         uq|        max| neval|cld |
|:--|:-----------|---------:|---------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colDiffs    |  0.187474|  0.222119|  0.4656566|  0.2407895|  0.2511835|   5.938684|   100|a   |
|4  |diff        |  2.231963|  2.465438|  2.9628868|  2.5732250|  3.0904105|  10.207437|   100|a   |
|3  |apply+diff2 |  7.104324|  8.226272| 10.6122431| 10.6141405| 12.2609730|  18.737630|   100| b  |
|2  |apply+diff  | 19.137982| 20.507455| 27.7046829| 25.0720455| 29.2326260| 131.374741|   100|  c |


|   |expr        |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colDiffs    |   1.00000|  1.00000|  1.000000|   1.00000|   1.00000|  1.000000|   100|a   |
|4  |diff        |  11.90545| 11.09963|  6.362815|  10.68662|  12.30340|  1.718805|   100|a   |
|3  |apply+diff2 |  37.89498| 37.03543| 22.789850|  44.08058|  48.81281|  3.155182|   100| b  |
|2  |apply+diff  | 102.08339| 92.32643| 59.495957| 104.12433| 116.37956| 22.121861|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|      mean|    median|        uq|        max| neval|cld  |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:----|
|1  |rowDiffs    |  0.175155|  0.230011|  0.471450|  0.235015|  0.378025|   5.831281|   100|a    |
|4  |diff + t    |  2.453697|  2.643479|  3.474113|  2.719315|  3.316187|   9.092225|   100| b   |
|3  |apply+diff2 |  7.216346|  8.947098| 11.448832| 11.394443| 13.111914|  20.049937|   100|  c  |
|2  |apply+diff  | 19.593766| 23.939896| 29.153537| 26.377039| 30.728556| 132.273223|   100|   d |


|   |expr        |       min|        lq|      mean|    median|       uq|       max| neval|cld  |
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:----|
|1  |rowDiffs    |   1.00000|   1.00000|  1.000000|   1.00000|  1.00000|  1.000000|   100|a    |
|4  |diff + t    |  14.00872|  11.49284|  7.368996|  11.57081|  8.77240|  1.559216|   100| b   |
|3  |apply+diff2 |  41.19977|  38.89857| 24.284299|  48.48389| 34.68531|  3.438342|   100|  c  |
|2  |apply+diff  | 111.86530| 104.08153| 61.838028| 112.23555| 81.28710| 22.683390|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|-------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowDiffs | 175.155| 230.011| 471.4500| 235.0150| 378.0250| 5831.281|   100|a   |
|1  |colDiffs | 187.474| 222.119| 465.6566| 240.7895| 251.1835| 5938.684|   100|a   |


|   |expr     |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |rowDiffs | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |colDiffs | 1.070332| 0.9656886| 0.9877115| 1.024571| 0.6644627| 1.018418|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649567 34.7    1168576 62.5  1168576  62.5
Vcells 1014079  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649561 34.7    1168576 62.5  1168576  62.5
Vcells 1064122  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|       mean|     median|        uq|        max| neval|cld |
|:--|:-----------|--------:|---------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |colDiffs    | 0.177850| 0.2282785|  0.4058424|  0.2552255|  0.364552|   4.027388|   100|a   |
|4  |diff        | 1.887429| 2.2452440|  3.2341291|  2.7418345|  3.916906|   7.515840|   100| b  |
|3  |apply+diff2 | 3.632425| 4.4327445|  5.8114876|  5.7975985|  6.449709|  10.099651|   100| b  |
|2  |apply+diff  | 6.679335| 8.0757555| 12.3886126| 10.2765360| 12.186293| 118.125398|   100|  c |


|   |expr        |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |colDiffs    |  1.00000|  1.000000|  1.00000|  1.00000|  1.00000|  1.000000|   100|a   |
|4  |diff        | 10.61248|  9.835547|  7.96893| 10.74279| 10.74444|  1.866182|   100| b  |
|3  |apply+diff2 | 20.42409| 19.418143| 14.31957| 22.71559| 17.69215|  2.507742|   100| b  |
|2  |apply+diff  | 37.55600| 35.376768| 30.52568| 40.26453| 33.42813| 29.330523|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|       mean|    median|        uq|        max| neval|cld  |
|:--|:-----------|--------:|---------:|----------:|---------:|---------:|----------:|-----:|:----|
|1  |rowDiffs    | 0.187473| 0.2438695|  0.4394334|  0.309119|  0.398428|   4.373076|   100|a    |
|4  |diff + t    | 2.195007| 2.3316665|  3.3035401|  2.899666|  3.391059|   7.806480|   100| b   |
|3  |apply+diff2 | 3.664762| 4.6775750|  7.0068269|  5.915394|  7.081419| 109.214488|   100|  c  |
|2  |apply+diff  | 6.721680| 7.9862535| 11.3135520| 10.189922| 12.105068| 112.385353|   100|   d |


|   |expr        |      min|        lq|      mean|   median|        uq|       max| neval|cld  |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:----|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a    |
|4  |diff + t    | 11.70839|  9.561124|  7.517726|  9.38042|  8.511097|  1.785123|   100| b   |
|3  |apply+diff2 | 19.54821| 19.180648| 15.945138| 19.13630| 17.773398| 24.974294|   100|  c  |
|2  |apply+diff  | 35.85412| 32.748062| 25.745769| 32.96440| 30.382070| 25.699382|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--------|-------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colDiffs | 177.850| 228.2785| 405.8424| 255.2255| 364.552| 4027.388|   100|a   |
|rowDiffs | 187.473| 243.8695| 439.4334| 309.1190| 398.428| 4373.076|   100|a   |


|expr     |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colDiffs | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowDiffs | 1.054107| 1.068298| 1.082769| 1.21116| 1.092925| 1.085834|   100|a   |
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
Ncells  649613 34.7    1168576 62.5  1168576  62.5
Vcells 1129933  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649598 34.7    1168576 62.5  1168576  62.5
Vcells 1130061  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |colDiffs    | 0.002696| 0.004813| 0.0061949| 0.0057755| 0.007700| 0.011934|   100|a    |
|4  |diff        | 0.016939| 0.022713| 0.0264781| 0.0248305| 0.031375| 0.054279|   100| b   |
|3  |apply+diff2 | 0.091620| 0.097202| 0.1190903| 0.1018210| 0.149363| 0.272548|   100|  c  |
|2  |apply+diff  | 0.189013| 0.196713| 0.2349614| 0.2009470| 0.292566| 0.389574|   100|   d |


|   |expr        |       min|        lq|      mean|    median|        uq|       max| neval|cld  |
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:----|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a    |
|4  |diff        |  6.283012|  4.719094|  4.274198|  4.299281|  4.074675|  4.548266|   100| b   |
|3  |apply+diff2 | 33.983680| 20.195720| 19.224050| 17.629816| 19.397792| 22.837942|   100|  c  |
|2  |apply+diff  | 70.108679| 40.871182| 37.928444| 34.793005| 37.995584| 32.644042|   100|   d |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    | 0.001926| 0.003465| 0.0056098| 0.0050060| 0.0057750| 0.053125|   100|a    |
|4  |diff + t    | 0.025408| 0.028295| 0.0344621| 0.0336840| 0.0356090| 0.128576|   100| b   |
|3  |apply+diff2 | 0.092390| 0.097009| 0.1019444| 0.0987415| 0.1006665| 0.176310|   100|  c  |
|2  |apply+diff  | 0.188628| 0.194788| 0.2042537| 0.1967130| 0.1995995| 0.396118|   100|   d |


|   |expr        |      min|        lq|     mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|---------:|--------:|---------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    |  1.00000|  1.000000|  1.00000|  1.000000|  1.000000| 1.000000|   100|a    |
|4  |diff + t    | 13.19211|  8.165945|  6.14320|  6.728726|  6.166061| 2.420254|   100| b   |
|3  |apply+diff2 | 47.96989| 27.996825| 18.17258| 19.724630| 17.431429| 3.318776|   100|  c  |
|2  |apply+diff  | 97.93769| 56.215873| 36.41022| 39.295445| 34.562684| 7.456339|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|    lq|    mean| median|    uq|    max| neval|cld |
|:--|:--------|-----:|-----:|-------:|------:|-----:|------:|-----:|:---|
|2  |rowDiffs | 1.926| 3.465| 5.60979| 5.0060| 5.775| 53.125|   100|a   |
|1  |colDiffs | 2.696| 4.813| 6.19486| 5.7755| 7.700| 11.934|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |colDiffs | 1.399792| 1.389033| 1.104294| 1.153715| 1.333333| 0.22464|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649636 34.7    1168576 62.5  1168576  62.5
Vcells 1130858  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649630 34.7    1168576 62.5  1168576  62.5
Vcells 1140901  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colDiffs    | 0.019249| 0.0321445| 0.0972826| 0.0423460| 0.058129| 5.353939|   100|a   |
|4  |diff        | 0.142049| 0.2071060| 0.3996716| 0.2436765| 0.326826| 5.634185|   100|a   |
|3  |apply+diff2 | 0.781458| 0.8474765| 1.2356605| 1.2611095| 1.347340| 6.184669|   100| b  |
|2  |apply+diff  | 1.960186| 2.1532400| 3.0262002| 3.0611540| 3.167786| 8.580622|   100|  c |


|   |expr        |        min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|----------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colDiffs    |   1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|   100|a   |
|4  |diff        |   7.379552|  6.442969|  4.108356|  5.754416|  5.622426| 1.052344|   100|a   |
|3  |apply+diff2 |  40.597330| 26.364588| 12.701761| 29.781077| 23.178448| 1.155162|   100| b  |
|2  |apply+diff  | 101.833134| 66.986265| 31.107309| 72.289095| 54.495794| 1.602675|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowDiffs    | 0.019633| 0.0242530| 0.0381345| 0.0352240| 0.0523545| 0.092005|   100|a   |
|4  |diff + t    | 0.172075| 0.1780425| 0.2666584| 0.2282785| 0.2425215| 3.943083|   100|a   |
|3  |apply+diff2 | 0.779147| 0.8322710| 1.3183871| 0.9025250| 1.2711190| 6.653544|   100| b  |
|2  |apply+diff  | 1.928234| 2.0377540| 2.5123792| 2.1155145| 2.6219220| 6.250497|   100|  c |


|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|4  |diff + t    |  8.76458|  7.341051|  6.992576|  6.480766|  4.632295| 42.85727|   100|a   |
|3  |apply+diff2 | 39.68558| 34.316208| 34.572021| 25.622445| 24.279078| 72.31720|   100| b  |
|2  |apply+diff  | 98.21393| 84.020698| 65.882037| 60.058895| 50.080165| 67.93649|   100|  c |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|      max| neval|cld |
|:--|:--------|------:|-------:|--------:|------:|-------:|--------:|-----:|:---|
|2  |rowDiffs | 19.633| 24.2530| 38.13451| 35.224| 52.3545|   92.005|   100|a   |
|1  |colDiffs | 19.249| 32.1445| 97.28261| 42.346| 58.1290| 5353.939|   100|a   |


|   |expr     |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colDiffs | 0.9804411| 1.325382| 2.551039| 1.202192| 1.110296| 58.19183|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649671 34.7    1168576 62.5  1168576  62.5
Vcells 1130881  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649665 34.7    1168576 62.5  1168576  62.5
Vcells 1140924  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colDiffs    | 0.019248| 0.0279105| 0.1089467| 0.0377260| 0.0446555| 3.656293|   100|a   |
|4  |diff        | 0.152443| 0.1720750| 0.2719477| 0.2665815| 0.2946825| 2.781677|   100|a   |
|3  |apply+diff2 | 0.404587| 0.4933195| 0.7368142| 0.6881060| 0.7316055| 4.225640|   100| b  |
|2  |apply+diff  | 0.653653| 0.7864620| 1.1851507| 1.0932700| 1.1718005| 5.221900|   100|  c |


|   |expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|4  |diff        |  7.91994|  6.165242|  2.496153|  7.066254|  6.599019| 0.7607916|   100|a   |
|3  |apply+diff2 | 21.01969| 17.675051|  6.763069| 18.239570| 16.383323| 1.1557170|   100| b  |
|2  |apply+diff  | 33.95953| 28.177998| 10.878260| 28.979219| 26.240900| 1.4281952|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    | 0.019248| 0.024253| 0.0317095| 0.0290650| 0.0369565| 0.075837|   100|a    |
|4  |diff + t    | 0.186704| 0.205567| 0.3139847| 0.2215420| 0.2923730| 4.330347|   100| b   |
|3  |apply+diff2 | 0.403433| 0.421333| 0.6834711| 0.5027505| 0.6394095| 4.723385|   100|  c  |
|2  |apply+diff  | 0.666356| 0.690223| 0.9853443| 0.7870390| 1.0468825| 3.538496|   100|   d |


|   |expr        |       min|        lq|     mean|    median|        uq|      max| neval|cld  |
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|--------:|-----:|:----|
|1  |rowDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|   100|a    |
|4  |diff + t    |  9.699917|  8.475941|  9.90190|  7.622295|  7.911274| 57.10072|   100| b   |
|3  |apply+diff2 | 20.959736| 17.372408| 21.55411| 17.297454| 17.301679| 62.28338|   100|  c  |
|2  |apply+diff  | 34.619493| 28.459283| 31.07406| 27.078582| 28.327426| 46.65923|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|      mean| median|      uq|      max| neval|cld |
|:--|:--------|------:|-------:|---------:|------:|-------:|--------:|-----:|:---|
|2  |rowDiffs | 19.248| 24.2530|  31.70954| 29.065| 36.9565|   75.837|   100|a   |
|1  |colDiffs | 19.248| 27.9105| 108.94672| 37.726| 44.6555| 3656.293|   100|a   |


|   |expr     | min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|---:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowDiffs |   1| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |colDiffs |   1| 1.150806| 3.435771| 1.297987| 1.208326| 48.21252|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649711 34.7    1168576 62.5  1168576  62.5
Vcells 1132016  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649705 34.7    1168576 62.5  1168576  62.5
Vcells 1142059  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|        uq|       max| neval|cld |
|:--|:-----------|---------:|----------:|----------:|----------:|---------:|---------:|-----:|:---|
|1  |colDiffs    |  0.017709|  0.0223280|  0.0417068|  0.0494675|  0.053317|  0.073142|   100|a   |
|4  |diff        |  0.157447|  0.1612965|  0.2150092|  0.2134575|  0.234630|  0.436154|   100|a   |
|3  |apply+diff2 |  4.171361|  4.3902075|  5.2502518|  4.5222460|  6.134433|  9.230424|   100| b  |
|2  |apply+diff  | 13.742469| 14.4301885| 17.1997659| 16.0437225| 19.106416| 27.050708|   100|  c |


|   |expr        |       min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:-----------|---------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|1  |colDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   100|a   |
|4  |diff        |   8.89079|   7.223956|   5.155249|   4.315106|   4.40066|   5.963113|   100|a   |
|3  |apply+diff2 | 235.55034| 196.623410| 125.884639|  91.418527| 115.05585| 126.198682|   100| b  |
|2  |apply+diff  | 776.01609| 646.282179| 412.396666| 324.328549| 358.35504| 369.838233|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|     median|        uq|        max| neval|cld |
|:--|:-----------|---------:|----------:|---------:|----------:|---------:|----------:|-----:|:---|
|1  |rowDiffs    |  0.017709|  0.0302195|  0.068080|  0.0485055|  0.052740|   2.709691|   100|a   |
|4  |diff + t    |  0.190168|  0.2467560|  0.297143|  0.2642720|  0.285251|   3.134680|   100|a   |
|3  |apply+diff2 |  3.892654|  4.1228565|  5.019557|  4.2918510|  6.539982|   8.043996|   100| b  |
|2  |apply+diff  | 13.406019| 13.8756630| 17.499063| 14.7743370| 18.089367| 129.208220|   100|  c |


|   |expr        |       min|         lq|       mean|     median|         uq|       max| neval|cld |
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|1  |rowDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   100|a   |
|4  |diff + t    |  10.73849|   8.165456|   4.364611|   5.448289|   5.408627|  1.156840|   100|a   |
|3  |apply+diff2 | 219.81219| 136.430335|  73.730212|  88.481739| 124.004209|  2.968603|   100| b  |
|2  |apply+diff  | 757.01728| 459.162561| 257.036585| 304.590964| 342.991401| 47.683747|   100|  c |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|      max| neval|cld |
|:--|:--------|------:|-------:|--------:|-------:|------:|--------:|-----:|:---|
|2  |rowDiffs | 17.709| 30.2195| 68.08005| 48.5055| 52.740| 2709.691|   100|a   |
|1  |colDiffs | 17.709| 22.3280| 41.70685| 49.4675| 53.317|   73.142|   100|a   |


|   |expr     | min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:--------|---:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |rowDiffs |   1| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colDiffs |   1| 0.7388607| 0.6126149| 1.019833| 1.010941| 0.0269927|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649744 34.8    1168576 62.5  1168576  62.5
Vcells 1132037  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649738 34.7    1168576 62.5  1168576  62.5
Vcells 1232080  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|    median|         uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|----------:|---------:|----------:|---------:|-----:|:---|
|1  |colDiffs    |  0.177849|  0.280247|  0.5662296|  0.367439|  0.3734065|   5.76430|   100|a   |
|4  |diff        |  2.080676|  2.793419|  4.6704112|  2.930078|  3.9794610| 102.92742|   100|a   |
|3  |apply+diff2 |  7.542017| 10.980809| 12.4772251| 11.929528| 15.0899985|  20.50842|   100| b  |
|2  |apply+diff  | 19.610705| 23.580349| 32.6140801| 25.717806| 30.0290960| 140.51393|   100|  c |


|   |expr        |       min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |colDiffs    |   1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   100|a   |
|4  |diff        |  11.69912|  9.967704|  8.248264|  7.974325| 10.65718| 17.856014|   100|a   |
|3  |apply+diff2 |  42.40686| 39.182610| 22.035629| 32.466691| 40.41172|  3.557833|   100| b  |
|2  |apply+diff  | 110.26604| 84.141307| 57.598686| 69.992041| 80.41932| 24.376582|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|    median|         uq|       max| neval|cld  |
|:--|:-----------|---------:|---------:|----------:|---------:|----------:|---------:|-----:|:----|
|1  |rowDiffs    |  0.174000|  0.349539|  0.8333298|  0.365322|  0.4011225|   5.22344|   100|a    |
|4  |diff + t    |  2.509130|  2.759927|  7.3142280|  3.046911|  5.9667855| 121.02256|   100| b   |
|3  |apply+diff2 |  8.116368| 11.160968| 17.4562413| 13.368678| 15.4720655| 124.63959|   100|  c  |
|2  |apply+diff  | 20.098826| 23.852704| 30.0805640| 27.236255| 32.1786775| 127.70806|   100|   d |


|   |expr        |       min|        lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |rowDiffs    |   1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|   100|a    |
|4  |diff + t    |  14.42029|  7.895907|  8.777111|  8.340342| 14.87522| 23.16913|   100| b   |
|3  |apply+diff2 |  46.64579| 31.930537| 20.947578| 36.594233| 38.57192| 23.86159|   100|  c  |
|2  |apply+diff  | 115.51049| 68.240465| 36.096829| 74.554107| 80.22157| 24.44903|   100|   d |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|     max| neval|cld |
|:--|:--------|-------:|-------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowDiffs | 174.000| 349.539| 833.3298| 365.322| 401.1225| 5223.44|   100|a   |
|1  |colDiffs | 177.849| 280.247| 566.2296| 367.439| 373.4065| 5764.30|   100|a   |


|   |expr     |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |rowDiffs | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |colDiffs | 1.022121| 0.8017617| 0.6794784| 1.005795| 0.9309039| 1.103545|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649778 34.8    1168576 62.5  1168576  62.5
Vcells 1133427  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649772 34.8    1168576 62.5  1168576  62.5
Vcells 1233470  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|     median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|----------:|---------:|--------:|-----:|:---|
|1  |colDiffs    | 0.179389| 0.280825|  1.578558|  0.3635905|  0.382453| 109.8397|   100|a   |
|4  |diff        | 1.660307| 1.952487|  4.144580|  2.2808525|  3.765426| 111.1266|   100|ab  |
|3  |apply+diff2 | 3.762925| 5.067341|  7.799663|  6.5598065|  8.095195| 107.0291|   100| b  |
|2  |apply+diff  | 6.407558| 9.293557| 14.327671| 10.0297810| 12.122005| 114.2812|   100|  c |


|   |expr        |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|1  |colDiffs    |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|4  |diff        |  9.255344|  6.952682| 2.625548|  6.273136|  9.845462| 1.0117162|   100|ab  |
|3  |apply+diff2 | 20.976342| 18.044480| 4.941004| 18.041743| 21.166509| 0.9744123|   100| b  |
|2  |apply+diff  | 35.718790| 33.093767| 9.076429| 27.585377| 31.695411| 1.0404371|   100|  c |
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|       mean|    median|        uq|        max| neval|cld |
|:--|:-----------|--------:|--------:|----------:|---------:|---------:|----------:|-----:|:---|
|1  |rowDiffs    | 0.178619| 0.337028|  0.5955823|  0.371289|  0.399968|   3.828752|   100|a   |
|4  |diff + t    | 1.945172| 2.233503|  5.6154921|  2.898126|  4.978610| 103.864398|   100|a   |
|3  |apply+diff2 | 3.895349| 5.392819| 11.1156819|  7.080649|  8.555215| 113.480546|   100| b  |
|2  |apply+diff  | 6.763255| 9.896009| 13.0878005| 10.385863| 12.715412| 113.885132|   100| b  |


|   |expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|   100|a   |
|4  |diff + t    | 10.89006|  6.627056|  9.428575|  7.80558| 12.44752| 27.12748|   100|a   |
|3  |apply+diff2 | 21.80814| 16.001101| 18.663553| 19.07045| 21.38975| 29.63904|   100| b  |
|2  |apply+diff  | 37.86414| 29.362574| 21.974798| 27.97245| 31.79107| 29.74471|   100| b  |
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|      lq|      mean|   median|      uq|        max| neval|cld |
|:--------|-------:|-------:|---------:|--------:|-------:|----------:|-----:|:---|
|colDiffs | 179.389| 280.825| 1578.5582| 363.5905| 382.453| 109839.653|   100|a   |
|rowDiffs | 178.619| 337.028|  595.5823| 371.2890| 399.968|   3828.752|   100|a   |


|expr     |       min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--------|---------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colDiffs | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowDiffs | 0.9957077| 1.200135| 0.3772951| 1.021173| 1.045797| 0.0348576|   100|a   |
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 1.32 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:13:07 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



