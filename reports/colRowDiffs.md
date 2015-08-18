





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
Ncells 615284 32.9    1168576 62.5  1168576  62.5
Vcells 947373  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614337 32.9    1168576 62.5  1168576  62.5
Vcells 945096  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs    | 0.002968| 0.0041265| 0.0049939| 0.0048265| 0.005213| 0.038957|
|4  |diff        | 0.008879| 0.0102410| 0.0115026| 0.0114335| 0.012067| 0.031840|
|3  |apply+diff2 | 0.065123| 0.0670860| 0.0711330| 0.0681535| 0.070085| 0.213655|
|2  |apply+diff  | 0.096760| 0.0991715| 0.1016364| 0.1006250| 0.102559| 0.119440|


|   |expr        |       min|        lq|     mean|    median|       uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.00000| 1.0000000|
|4  |diff        |  2.991577|  2.481764|  2.30335|  2.368901|  2.31479| 0.8173114|
|3  |apply+diff2 | 21.941712| 16.257361| 14.24406| 14.120688| 13.44427| 5.4843802|
|2  |apply+diff  | 32.601078| 24.032836| 20.35222| 20.848441| 19.67370| 3.0659445|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    | 0.002811| 0.0032350| 0.0049285| 0.004437| 0.0050685| 0.067739|
|4  |diff + t    | 0.012031| 0.0137595| 0.0151150| 0.015165| 0.0158640| 0.046147|
|3  |apply+diff2 | 0.065275| 0.0669400| 0.0688804| 0.068005| 0.0691075| 0.105285|
|2  |apply+diff  | 0.095806| 0.0989740| 0.1007132| 0.100808| 0.1018100| 0.114423|


|   |expr        |       min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.00000| 1.0000000|
|4  |diff + t    |  4.279972|  4.253323|  3.066848|  3.41785|  3.12992| 0.6812471|
|3  |apply+diff2 | 23.221274| 20.692427| 13.975871| 15.32680| 13.63470| 1.5542745|
|2  |apply+diff  | 34.082533| 30.594745| 20.434782| 22.71986| 20.08681| 1.6891746|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 2.811| 3.2350| 4.92852| 4.4370| 5.0685| 67.739|
|1  |colDiffs | 2.968| 4.1265| 4.99387| 4.8265| 5.2130| 38.957|


|   |expr     |      min|      lq|    mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|-------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.055852| 1.27558| 1.01326| 1.087784| 1.028509| 0.5751044|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614435 32.9    1168576 62.5  1168576  62.5
Vcells 946499  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614429 32.9    1168576 62.5  1168576  62.5
Vcells 951542  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.013206| 0.0150335| 0.0166684| 0.0162760| 0.0176910| 0.030003|
|4  |diff        | 0.116782| 0.1200770| 0.1474458| 0.1215125| 0.1245245| 2.532000|
|3  |apply+diff2 | 0.608559| 0.6195305| 0.6863594| 0.6307840| 0.6596980| 3.006805|
|2  |apply+diff  | 1.077690| 1.0940750| 1.1962337| 1.1067755| 1.1690090| 3.581259|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |diff        |  8.843102|  7.987295|  8.845841|  7.465747|  7.038862|  84.39156|
|3  |apply+diff2 | 46.082008| 41.209998| 41.177333| 38.755468| 37.290034| 100.21681|
|2  |apply+diff  | 81.606088| 72.775801| 71.766647| 68.000461| 66.079306| 119.36336|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    | 0.012966| 0.0149930| 0.0164742| 0.015916| 0.0169525| 0.038246|
|4  |diff + t    | 0.134350| 0.1374330| 0.1444673| 0.139390| 0.1470485| 0.239138|
|3  |apply+diff2 | 0.609226| 0.6189675| 0.7084132| 0.629455| 0.6448995| 2.963400|
|2  |apply+diff  | 1.078426| 1.0948980| 1.1987777| 1.115035| 1.1540515| 3.542069|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    | 10.36172|  9.166478|  8.769283|  8.757854|  8.674148|  6.252628|
|3  |apply+diff2 | 46.98643| 41.283766| 43.001268| 39.548567| 38.041557| 77.482613|
|2  |apply+diff  | 83.17338| 73.027279| 72.766798| 70.057489| 68.075594| 92.612796|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowDiffs | 12.966| 14.9930| 16.47424| 15.916| 16.9525| 38.246|
|1  |colDiffs | 13.206| 15.0335| 16.66838| 16.276| 17.6910| 30.003|


|   |expr     |     min|       lq|     mean|   median|       uq|       max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.01851| 1.002701| 1.011785| 1.022619| 1.043563| 0.7844742|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614472 32.9    1168576 62.5  1168576  62.5
Vcells 946993  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614466 32.9    1168576 62.5  1168576  62.5
Vcells 952036  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colDiffs    | 0.012688| 0.0138260| 0.0287322| 0.015231| 0.015797| 1.345234|
|4  |diff        | 0.133969| 0.1364775| 0.1677401| 0.137783| 0.142193| 1.499561|
|3  |apply+diff2 | 0.268990| 0.2727300| 0.2789604| 0.275730| 0.281643| 0.331524|
|2  |apply+diff  | 0.432919| 0.4376280| 0.4887304| 0.441469| 0.453465| 1.866580|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff        | 10.55872|  9.871076|  5.838052|  9.046221|  9.001266| 1.1147213|
|3  |apply+diff2 | 21.20035| 19.725879|  9.708983| 18.103211| 17.828892| 0.2464434|
|2  |apply+diff  | 34.12035| 31.652539| 17.009851| 28.984899| 28.705767| 1.3875504|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    | 0.013387| 0.0153010| 0.0173338| 0.016968| 0.0177850| 0.043857|
|4  |diff + t    | 0.150969| 0.1552010| 0.1619874| 0.158435| 0.1666105| 0.220410|
|3  |apply+diff2 | 0.267429| 0.2735675| 0.2987674| 0.278923| 0.2945090| 1.602360|
|2  |apply+diff  | 0.430495| 0.4389190| 0.5243950| 0.450221| 0.4697610| 1.913203|


|   |expr        |      min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    | 11.27728| 10.14319|  9.345175|  9.337282|  9.368035|  5.025652|
|3  |apply+diff2 | 19.97677| 17.87906| 17.236115| 16.438178| 16.559404| 36.536015|
|2  |apply+diff  | 32.15769| 28.68564| 30.252743| 26.533534| 26.413326| 43.623663|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|    mean| median|     uq|      max|
|:--|:--------|------:|------:|-------:|------:|------:|--------:|
|1  |colDiffs | 12.688| 13.826| 28.7322| 15.231| 15.797| 1345.234|
|2  |rowDiffs | 13.387| 15.301| 17.3338| 16.968| 17.785|   43.857|


|   |expr     |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.055091| 1.106683| 0.6032883| 1.114044| 1.125847| 0.0326018|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614511 32.9    1168576 62.5  1168576  62.5
Vcells 947698  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614505 32.9    1168576 62.5  1168576  62.5
Vcells 952741  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colDiffs    | 0.012511| 0.015673| 0.0196788| 0.018255| 0.0244575| 0.030506|
|4  |diff        | 0.105423| 0.109612| 0.1147149| 0.114042| 0.1174145| 0.153440|
|3  |apply+diff2 | 3.662995| 3.775371| 3.9695639| 3.856911| 3.9417835| 8.217450|
|2  |apply+diff  | 7.027473| 7.216508| 7.5954966| 7.481666| 7.6480435| 9.115501|


|   |expr        |        min|         lq|      mean|     median|         uq|       max|
|:--|:-----------|----------:|----------:|---------:|----------:|----------:|---------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.00000|
|4  |diff        |   8.426425|   6.993683|   5.82938|   6.247165|   4.800756|   5.02983|
|3  |apply+diff2 | 292.781952| 240.883717| 201.71830| 211.279704| 161.168701| 269.37160|
|2  |apply+diff  | 561.703541| 460.442034| 385.97454| 409.841989| 312.707493| 298.81010|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.011886| 0.0142325| 0.0181961| 0.0164925| 0.0221310| 0.032280|
|4  |diff + t    | 0.120347| 0.1249605| 0.1350164| 0.1361515| 0.1406385| 0.167461|
|3  |apply+diff2 | 3.636987| 3.7563220| 3.9334584| 3.8457820| 3.9519290| 5.375722|
|2  |apply+diff  | 7.019086| 7.2501250| 7.6171583| 7.4443075| 7.7226975| 9.146640|


|   |expr        |       min|        lq|      mean|     median|         uq|        max|
|:--|:-----------|---------:|---------:|---------:|----------:|----------:|----------:|
|1  |rowDiffs    |   1.00000|   1.00000|   1.00000|   1.000000|   1.000000|   1.000000|
|4  |diff + t    |  10.12511|   8.77994|   7.42007|   8.255358|   6.354819|   5.187763|
|3  |apply+diff2 | 305.98915| 263.92566| 216.17029| 233.183690| 178.569834| 166.534139|
|2  |apply+diff  | 590.53391| 509.40629| 418.61466| 451.375322| 348.953843| 283.353160|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 11.886| 14.2325| 18.19611| 16.4925| 22.1310| 32.280|
|1  |colDiffs | 12.511| 15.6730| 19.67875| 18.2550| 24.4575| 30.506|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.052583| 1.101212| 1.081481| 1.106867| 1.105124| 0.9450434|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614535 32.9    1168576 62.5  1168576  62.5
Vcells 948139  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614538 32.9    1168576 62.5  1168576  62.5
Vcells 998197  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|----------:|---------:|---------:|---------:|
|1  |colDiffs    |  0.107024|  0.110905|  0.1806313|  0.118520|  0.126862|  2.472930|
|4  |diff        |  1.096608|  1.128510|  1.3432144|  1.225496|  1.258874|  3.653821|
|3  |apply+diff2 |  5.853453|  5.982785|  6.5812571|  6.096158|  7.146743|  8.678999|
|2  |apply+diff  | 10.637069| 10.958409| 13.1015953| 12.831323| 13.206107| 54.374713|


|   |expr        |      min|       lq|      mean|    median|         uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|----------:|---------:|
|1  |colDiffs    |  1.00000|  1.00000|  1.000000|   1.00000|   1.000000|  1.000000|
|4  |diff        | 10.24637| 10.17547|  7.436222|  10.33999|   9.923176|  1.477527|
|3  |apply+diff2 | 54.69290| 53.94513| 36.434755|  51.43569|  56.334781|  3.509602|
|2  |apply+diff  | 99.38957| 98.80897| 72.532254| 108.26293| 104.098209| 21.987971|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|        uq|       max|
|:--|:-----------|---------:|----------:|----------:|----------:|---------:|---------:|
|1  |rowDiffs    |  0.099433|  0.1051235|  0.2797748|  0.1114675|  0.120078|  2.807357|
|4  |diff + t    |  1.229440|  1.2927815|  1.7113405|  1.3078985|  1.401860|  3.784688|
|3  |apply+diff2 |  5.873345|  6.0567895|  7.0715420|  6.1736575|  7.666345| 48.969893|
|2  |apply+diff  | 10.584418| 11.0302745| 12.4776643| 11.7408975| 13.056290| 53.742597|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |   1.00000|   1.00000|  1.000000|   1.00000|   1.00000|  1.000000|
|4  |diff + t    |  12.36451|  12.29774|  6.116851|  11.73345|  11.67458|  1.348132|
|3  |apply+diff2 |  59.06837|  57.61594| 25.275838|  55.38527|  63.84471| 17.443415|
|2  |apply+diff  | 106.44774| 104.92682| 44.598960| 105.33023| 108.73174| 19.143485|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowDiffs |  99.433| 105.1235| 279.7748| 111.4675| 120.078| 2807.357|
|1  |colDiffs | 107.024| 110.9050| 180.6313| 118.5200| 126.862| 2472.930|


|   |expr     |      min|       lq|      mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|---------:|-------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|1  |colDiffs | 1.076343| 1.054997| 0.6456311| 1.06327| 1.056497| 0.8808748|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614579 32.9    1168576 62.5  1168576  62.5
Vcells 948709  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614573 32.9    1168576 62.5  1168576  62.5
Vcells 998752  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    | 0.099885| 0.1043175| 0.1491085| 0.109500| 0.1168345|  1.420367|
|4  |diff        | 1.110158| 1.1471860| 1.3131641| 1.190276| 1.2481745|  2.781519|
|3  |apply+diff2 | 2.439295| 2.5074245| 3.3596614| 2.585155| 3.7428135| 43.540526|
|2  |apply+diff  | 4.121837| 4.2192510| 5.3104162| 4.612916| 5.5629700| 47.006909|


|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000|  1.00000|
|4  |diff        | 11.11436| 10.99706|  8.806771| 10.87010| 10.68327|  1.95831|
|3  |apply+diff2 | 24.42103| 24.03647| 22.531662| 23.60873| 32.03517| 30.65442|
|2  |apply+diff  | 41.26583| 40.44624| 35.614452| 42.12709| 47.61410| 33.09490|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs    | 0.105886| 0.1100195| 0.1793333| 0.114414| 0.124797|  1.386878|
|4  |diff + t    | 1.243068| 1.2826060| 1.5165279| 1.322226| 1.392007|  2.775026|
|3  |apply+diff2 | 2.426272| 2.4950070| 3.3023026| 2.562919| 3.695875| 44.534190|
|2  |apply+diff  | 4.150880| 4.2412950| 5.3556027| 5.350873| 5.549336| 47.374650|


|   |expr        |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000|  1.000000|
|4  |diff + t    | 11.73968| 11.65799|  8.456477| 11.55651| 11.15417|  2.000916|
|3  |apply+diff2 | 22.91400| 22.67786| 18.414329| 22.40040| 29.61509| 32.111109|
|2  |apply+diff  | 39.20141| 38.55039| 29.863959| 46.76765| 44.46691| 34.159205|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colDiffs |  99.885| 104.3175| 149.1085| 109.500| 116.8345| 1420.367|
|2  |rowDiffs | 105.886| 110.0195| 179.3333| 114.414| 124.7970| 1386.878|


|   |expr     |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.060079| 1.05466| 1.202704| 1.044877| 1.068152| 0.9764223|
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
Ncells  614623 32.9    1168576 62.5  1168576  62.5
Vcells 1064425  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614608 32.9    1168576 62.5  1168576  62.5
Vcells 1064553  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.003095| 0.0042275| 0.0047968| 0.0047345| 0.0052290| 0.013961|
|4  |diff        | 0.008802| 0.0101185| 0.0112393| 0.0113145| 0.0120280| 0.026810|
|3  |apply+diff2 | 0.065560| 0.0671700| 0.0696554| 0.0684780| 0.0694490| 0.128426|
|2  |apply+diff  | 0.095524| 0.0991280| 0.1013536| 0.1009250| 0.1028755| 0.112591|


|   |expr        |       min|        lq|     mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000| 1.000000|
|4  |diff        |  2.843942|  2.393495|  2.34309|  2.389798|  2.300249| 1.920349|
|3  |apply+diff2 | 21.182552| 15.888823| 14.52125| 14.463618| 13.281507| 9.198911|
|2  |apply+diff  | 30.863974| 23.448374| 21.12946| 21.316929| 19.674029| 8.064680|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs    | 0.002712| 0.0031780| 0.0044467| 0.0043950| 0.005175| 0.019868|
|4  |diff + t    | 0.012384| 0.0139325| 0.0157033| 0.0153975| 0.016215| 0.046850|
|3  |apply+diff2 | 0.065660| 0.0672930| 0.0693652| 0.0684530| 0.069768| 0.109017|
|2  |apply+diff  | 0.095954| 0.0996380| 0.1014010| 0.1012470| 0.102886| 0.115022|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  4.566372|  4.384047|  3.531476|  3.503413|  3.133333| 2.358063|
|3  |apply+diff2 | 24.210915| 21.174638| 15.599356| 15.575199| 13.481739| 5.487065|
|2  |apply+diff  | 35.381268| 31.352423| 22.803808| 23.036860| 19.881353| 5.789309|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|    uq|    max|
|:--|:--------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowDiffs | 2.712| 3.1780| 4.44667| 4.3950| 5.175| 19.868|
|1  |colDiffs | 3.095| 4.2275| 4.79679| 4.7345| 5.229| 13.961|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.141224| 1.330239| 1.078738| 1.077247| 1.010435| 0.7026877|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614651 32.9    1168576 62.5  1168576  62.5
Vcells 1065300  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614645 32.9    1168576 62.5  1168576  62.5
Vcells 1075343  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.011516| 0.0134850| 0.0355905| 0.0148155| 0.0164165| 2.024417|
|4  |diff        | 0.073772| 0.0759725| 0.1021447| 0.0796045| 0.0829530| 2.209132|
|3  |apply+diff2 | 0.619040| 0.6335895| 0.7028870| 0.6452495| 0.6916955| 2.815161|
|2  |apply+diff  | 1.054060| 1.0712400| 1.2601900| 1.1188745| 1.1638570| 3.263659|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff        |  6.406044|  5.633852|  2.870001|  5.373055|  5.053026| 1.091244|
|3  |apply+diff2 | 53.754776| 46.984761| 19.749299| 43.552327| 42.134164| 1.390603|
|2  |apply+diff  | 91.530045| 79.439377| 35.408065| 75.520536| 70.895562| 1.612148|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.011166| 0.0130435| 0.0551473| 0.0145510| 0.0165215| 2.117600|
|4  |diff + t    | 0.090178| 0.0931055| 0.1171270| 0.0954855| 0.1024580| 1.940633|
|3  |apply+diff2 | 0.616406| 0.6317230| 0.7115038| 0.6441785| 0.6592915| 2.723458|
|2  |apply+diff  | 1.046156| 1.0717870| 1.2354086| 1.0822930| 1.1127775| 3.171860|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  8.076124|  7.138076|  2.123893|  6.562126|  6.201495| 0.9164304|
|3  |apply+diff2 | 55.203833| 48.432016| 12.901877| 44.270394| 39.905063| 1.2861060|
|2  |apply+diff  | 93.691205| 82.170200| 22.401973| 74.379287| 67.353297| 1.4978561|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|      max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs | 11.166| 13.0435| 55.14731| 14.5510| 16.5215| 2117.600|
|1  |colDiffs | 11.516| 13.4850| 35.59048| 14.8155| 16.4165| 2024.417|


|   |expr     |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colDiffs | 1.031345| 1.033848| 0.6453711| 1.018177| 0.9936446| 0.9559959|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614688 32.9    1168576 62.5  1168576  62.5
Vcells 1066261  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614682 32.9    1168576 62.5  1168576  62.5
Vcells 1076304  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.010927| 0.0122295| 0.0138537| 0.0139435| 0.0146960| 0.020799|
|4  |diff        | 0.094555| 0.0979950| 0.1133474| 0.1004390| 0.1031260| 1.354195|
|3  |apply+diff2 | 0.277187| 0.2806625| 0.3679395| 0.2901345| 0.2985095| 1.613782|
|2  |apply+diff  | 0.400332| 0.4069065| 0.4850813| 0.4178275| 0.4305805| 1.757404|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff        |  8.653336|  8.013001|  8.181746|  7.203285|  7.017284| 65.10866|
|3  |apply+diff2 | 25.367164| 22.949630| 26.558953| 20.807868| 20.312296| 77.58940|
|2  |apply+diff  | 36.636954| 33.272538| 35.014595| 29.965755| 29.299163| 84.49464|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.012565| 0.0141060| 0.0149544| 0.0147725| 0.0152530| 0.028022|
|4  |diff + t    | 0.112181| 0.1137360| 0.1433400| 0.1151940| 0.1185950| 1.470507|
|3  |apply+diff2 | 0.277985| 0.2807555| 0.3262879| 0.2837525| 0.2907350| 1.554207|
|2  |apply+diff  | 0.401124| 0.4069590| 0.5019067| 0.4104645| 0.4191805| 1.694890|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff + t    |  8.928054|  8.062952|  9.585105|  7.797868|  7.775192| 52.47688|
|3  |apply+diff2 | 22.123756| 19.903268| 21.818781| 19.208157| 19.060841| 55.46381|
|2  |apply+diff  | 31.923916| 28.850064| 33.562366| 27.785717| 27.481840| 60.48426|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|------:|------:|
|1  |colDiffs | 10.927| 12.2295| 13.85369| 13.9435| 14.696| 20.799|
|2  |rowDiffs | 12.565| 14.1060| 14.95445| 14.7725| 15.253| 28.022|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 1.149904| 1.153441| 1.079456| 1.059454| 1.037902| 1.347276|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614727 32.9    1168576 62.5  1168576  62.5
Vcells 1066288  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614721 32.9    1168576 62.5  1168576  62.5
Vcells 1076331  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs    | 0.011077| 0.0130375| 0.0182461| 0.016258| 0.0246815| 0.032148|
|4  |diff        | 0.079642| 0.0826195| 0.1044478| 0.088871| 0.0917685| 1.705892|
|3  |apply+diff2 | 3.716521| 3.8334635| 4.0091299| 3.895225| 4.0124945| 5.450393|
|2  |apply+diff  | 7.076729| 7.3361945| 7.6602273| 7.568156| 7.8206465| 9.263130|


|   |expr        |        min|         lq|       mean|     median|         uq|       max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|
|4  |diff        |   7.189853|   6.337066|   5.724381|   5.466293|   3.718109|  53.06371|
|3  |apply+diff2 | 335.516927| 294.033634| 219.724944| 239.588203| 162.570934| 169.54066|
|2  |apply+diff  | 638.866931| 562.699482| 419.827511| 465.503537| 316.862691| 288.14016|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowDiffs    | 0.010158| 0.012979| 0.0178471| 0.015683| 0.0232855|  0.033754|
|4  |diff + t    | 0.094538| 0.099385| 0.1085018| 0.107585| 0.1155935|  0.164131|
|3  |apply+diff2 | 3.688517| 3.804946| 4.4560105| 3.907286| 4.0798495| 48.902968|
|2  |apply+diff  | 7.065125| 7.331186| 7.6535776| 7.505344| 7.7210915|  8.861018|


|   |expr        |        min|        lq|       mean|     median|         uq|         max|
|:--|:-----------|----------:|---------:|----------:|----------:|----------:|-----------:|
|1  |rowDiffs    |   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|    1.000000|
|4  |diff + t    |   9.306753|   7.65737|   6.079519|   6.859976|   4.964184|    4.862564|
|3  |apply+diff2 | 363.114491| 293.16168| 249.676867| 249.141491| 175.209873| 1448.805119|
|2  |apply+diff  | 695.523233| 564.84983| 428.841285| 478.565612| 331.583668|  262.517568|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowDiffs | 10.158| 12.9790| 17.84711| 15.683| 23.2855| 33.754|
|1  |colDiffs | 11.077| 13.0375| 18.24613| 16.258| 24.6815| 32.148|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.090471| 1.004507| 1.022358| 1.036664| 1.059951| 0.9524205|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614760 32.9    1168576 62.5  1168576  62.5
Vcells 1067422  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614754 32.9    1168576 62.5  1168576  62.5
Vcells 1167465  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|    median|        uq|       max|
|:--|:-----------|---------:|----------:|----------:|---------:|---------:|---------:|
|1  |colDiffs    |  0.081975|  0.0972805|  0.3746539|  0.113228|  0.137335|  2.328599|
|4  |diff        |  0.672588|  0.7848225|  1.7349048|  1.037257|  1.476242| 44.653042|
|3  |apply+diff2 |  6.043339|  6.3335100|  8.5914417|  7.719707|  8.039514| 51.086515|
|2  |apply+diff  | 10.545262| 12.4045455| 13.8209929| 12.620168| 12.942701| 54.829761|


|   |expr        |        min|         lq|      mean|     median|       uq|      max|
|:--|:-----------|----------:|----------:|---------:|----------:|--------:|--------:|
|1  |colDiffs    |   1.000000|   1.000000|  1.000000|   1.000000|  1.00000|  1.00000|
|4  |diff        |   8.204794|   8.067624|  4.630686|   9.160782| 10.74920| 19.17593|
|3  |apply+diff2 |  73.721732|  65.105648| 22.931673|  68.178428| 58.53944| 21.93873|
|2  |apply+diff  | 128.639976| 127.513176| 36.890024| 111.458014| 94.24182| 23.54624|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|    median|         uq|       max|
|:--|:-----------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |rowDiffs    |  0.083732|  0.1050375|  0.2706624|  0.127972|  0.1372275|  1.913469|
|4  |diff + t    |  0.842968|  1.1012400|  3.0376362|  1.270728|  2.5829520| 45.636242|
|3  |apply+diff2 |  6.172552|  6.4254690|  8.6592102|  7.769146|  7.9888640| 51.043136|
|2  |apply+diff  | 10.673398| 12.5018480| 14.8639105| 12.726075| 13.5098140| 55.939802|


|   |expr        |       min|        lq|     mean|    median|       uq|      max|
|:--|:-----------|---------:|---------:|--------:|---------:|--------:|--------:|
|1  |rowDiffs    |   1.00000|   1.00000|  1.00000|  1.000000|  1.00000|  1.00000|
|4  |diff + t    |  10.06745|  10.48426| 11.22297|  9.929738| 18.82241| 23.85000|
|3  |apply+diff2 |  73.71796|  61.17310| 31.99266| 60.709737| 58.21620| 26.67571|
|2  |apply+diff  | 127.47096| 119.02271| 54.91679| 99.444214| 98.44830| 29.23476|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|       lq|     mean|  median|       uq|      max|
|:--|:--------|------:|--------:|--------:|-------:|--------:|--------:|
|1  |colDiffs | 81.975|  97.2805| 374.6539| 113.228| 137.3350| 2328.599|
|2  |rowDiffs | 83.732| 105.0375| 270.6624| 127.972| 137.2275| 1913.469|


|   |expr     |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs | 1.021433| 1.079738| 0.7224331| 1.130215| 0.9992172| 0.8217254|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614795 32.9    1168576 62.5  1168576  62.5
Vcells 1067445  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614789 32.9    1168576 62.5  1168576  62.5
Vcells 1167488  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    | 0.079189| 0.0930160| 0.6464955| 0.110652| 0.134231| 41.967763|
|4  |diff        | 0.649778| 0.6903415| 1.1009774| 0.811633| 1.845729|  2.209145|
|3  |apply+diff2 | 2.534141| 2.6084655| 4.1472673| 3.707959| 3.812610| 43.701965|
|2  |apply+diff  | 3.818135| 5.0267360| 7.0340135| 5.094999| 5.195946| 48.188358|


|   |expr        |       min|       lq|      mean|    median|       uq|       max|
|:--|:-----------|---------:|--------:|---------:|---------:|--------:|---------:|
|1  |colDiffs    |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000| 1.0000000|
|4  |diff        |  8.205407|  7.42175|  1.702993|  7.335005| 13.75039| 0.0526391|
|3  |apply+diff2 | 32.001174| 28.04319|  6.414998| 33.510090| 28.40335| 1.0413222|
|2  |apply+diff  | 48.215472| 54.04163| 10.880220| 46.045250| 38.70899| 1.1482232|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    | 0.083067| 0.0983405| 0.7020713| 0.112869| 0.1265155| 43.73409|
|4  |diff + t    | 0.971492| 1.0875180| 2.3602454| 1.199064| 2.2095325| 43.92409|
|3  |apply+diff2 | 2.636430| 2.8479715| 4.8834841| 3.912597| 4.0564275| 45.34502|
|2  |apply+diff  | 3.959363| 5.1923530| 7.8006446| 5.316585| 5.4794505| 47.79924|


|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000| 1.000000|
|4  |diff + t    | 11.69528| 11.05870|  3.361832| 10.62350| 17.46452| 1.004345|
|3  |apply+diff2 | 31.73860| 28.96031|  6.955824| 34.66494| 32.06269| 1.036835|
|2  |apply+diff  | 47.66469| 52.79974| 11.110901| 47.10403| 43.31051| 1.092952|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|       uq|      max|
|:--|:--------|------:|-------:|--------:|-------:|--------:|--------:|
|1  |colDiffs | 79.189| 93.0160| 646.4955| 110.652| 134.2310| 41967.76|
|2  |rowDiffs | 83.067| 98.3405| 702.0713| 112.869| 126.5155| 43734.08|


|   |expr     |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowDiffs | 1.048971| 1.057243| 1.085965| 1.020036| 0.9425207| 1.042088|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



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
Total processing time was 28.01 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:10:59 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



