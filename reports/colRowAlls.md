





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks

This report benchmark the performance of colAlls() and rowAlls() against alternative methods.

## Alternative methods

* apply() + all()
* colSums() == n or rowSums() == n


## Data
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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645099 34.5    1168576 62.5  1168576  62.5
Vcells 1005646  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644055 34.4    1168576 62.5  1168576  62.5
Vcells 1002833  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAlls    | 0.002695| 0.005775| 0.0092091| 0.0071230| 0.0096240| 0.185549|   100|a   |
|3  |colSums==n | 0.007700| 0.013089| 0.0159573| 0.0152065| 0.0180935| 0.098164|   100| b  |
|2  |apply+all  | 0.053124| 0.059668| 0.0812531| 0.0881550| 0.0898880| 0.146668|   100|  c |


|   |expr       |       min|        lq|     mean|    median|       uq|       max| neval|cld |
|:--|:----------|---------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|1  |colAlls    |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|   100|a   |
|3  |colSums==n |  2.857143|  2.266494| 1.732783|  2.134845| 1.880040| 0.5290462|   100| b  |
|2  |apply+all  | 19.712059| 10.332121| 8.823174| 12.376106| 9.339983| 0.7904543|   100|  c |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAlls    | 0.002696| 0.005776| 0.0090974| 0.007315| 0.0092400| 0.170535|   100|a   |
|3  |rowSums==n | 0.006930| 0.011935| 0.0150642| 0.014244| 0.0173240| 0.099319|   100| b  |
|2  |apply+all  | 0.053125| 0.068330| 0.0823465| 0.088348| 0.0896955| 0.142049|   100|  c |


|   |expr       |       min|        lq|     mean|    median|       uq|       max| neval|cld |
|:--|:----------|---------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|1  |rowAlls    |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|   100|a   |
|3  |rowSums==n |  2.570475|  2.066309| 1.655874|  1.947232| 1.874892| 0.5823966|   100| b  |
|2  |apply+all  | 19.705119| 11.829986| 9.051621| 12.077649| 9.707305| 0.8329610|   100|  c |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|    mean| median|    uq|     max| neval|cld |
|:-------|-----:|-----:|-------:|------:|-----:|-------:|-----:|:---|
|colAlls | 2.695| 5.775| 9.20906|  7.123| 9.624| 185.549|   100|a   |
|rowAlls | 2.696| 5.776| 9.09743|  7.315| 9.240| 170.535|   100|a   |


|expr    |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:-------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|colAlls | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowAlls | 1.000371| 1.000173| 0.9878782| 1.026955| 0.9600998| 0.9190834|   100|a   |
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644929 34.5    1168576 62.5  1168576  62.5
Vcells 1005464  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644923 34.5    1168576 62.5  1168576  62.5
Vcells 1010507  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |colAlls    | 0.004235| 0.0053910| 0.0092360| 0.008855| 0.0107795| 0.025023|   100|a   |
|3  |colSums==n | 0.018863| 0.0211735| 0.0259045| 0.025023| 0.0271400| 0.108558|   100| b  |
|2  |apply+all  | 0.356468| 0.3755235| 0.4144808| 0.429417| 0.4390415| 0.585901|   100|  c |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums==n |  4.454073|  3.927564|  2.804728|  2.825861|  2.517742|  4.338329|   100| b  |
|2  |apply+all  | 84.171901| 69.657485| 44.876655| 48.494297| 40.729301| 23.414499|   100|  c |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAlls    | 0.015784| 0.0177090| 0.0243916| 0.0244455| 0.0284880| 0.042345|   100|a   |
|3  |rowSums==n | 0.039651| 0.0423450| 0.0528898| 0.0490825| 0.0642880| 0.085461|   100| b  |
|2  |apply+all  | 0.369557| 0.4407735| 0.5198272| 0.5216135| 0.5922525| 0.749121|   100|  c |


|   |expr       |       min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   100|a   |
|3  |rowSums==n |  2.512101|  2.391157|  2.168357|  2.007834|  2.25667|  2.018208|   100| b  |
|2  |apply+all  | 23.413393| 24.889802| 21.311714| 21.337813| 20.78954| 17.690896|   100|  c |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean|  median|      uq|    max| neval|cld |
|:-------|------:|------:|--------:|-------:|-------:|------:|-----:|:---|
|colAlls |  4.235|  5.391|  9.23600|  8.8550| 10.7795| 25.023|   100|a   |
|rowAlls | 15.784| 17.709| 24.39162| 24.4455| 28.4880| 42.345|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAlls | 3.727037| 3.284919| 2.640929| 2.760644| 2.642794| 1.692243|   100| b  |
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644970 34.5    1168576 62.5  1168576  62.5
Vcells 1005956  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644964 34.5    1168576 62.5  1168576  62.5
Vcells 1010999  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |colAlls    | 0.003081| 0.0050050| 0.0077655| 0.006930| 0.0092400| 0.057359|   100|a   |
|3  |colSums==n | 0.016554| 0.0192490| 0.0269054| 0.023868| 0.0358020| 0.046581|   100| b  |
|2  |apply+all  | 0.220580| 0.2269315| 0.3030212| 0.297185| 0.3803355| 0.598220|   100|  c |


|   |expr       |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|3  |colSums==n |  5.372931|  3.845954|  3.464747|  3.444156|  3.874675|  0.8120957|   100| b  |
|2  |apply+all  | 71.593638| 45.340959| 39.021619| 42.883838| 41.161851| 10.4294008|   100|  c |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAlls    | 0.019248| 0.0227130| 0.0276792| 0.0263700| 0.0306050| 0.053124|   100|a   |
|3  |rowSums==n | 0.040036| 0.0538945| 0.0618977| 0.0650580| 0.0685230| 0.108943|   100| b  |
|2  |apply+all  | 0.222119| 0.2929500| 0.3474718| 0.3476145| 0.4001605| 0.635559|   100|  c |


|   |expr       |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowSums==n |  2.080008|  2.372848|  2.236257|  2.467122|  2.238948|  2.05073|   100| b  |
|2  |apply+all  | 11.539848| 12.897900| 12.553553| 13.182196| 13.075004| 11.96369|   100|  c |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean| median|     uq|    max| neval|cld |
|:-------|------:|------:|--------:|------:|------:|------:|-----:|:---|
|colAlls |  3.081|  5.005|  7.76547|   6.93|  9.240| 57.359|   100|a   |
|rowAlls | 19.248| 22.713| 27.67916|  26.37| 30.605| 53.124|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAlls | 6.247322| 4.538062| 3.564389| 3.805195| 3.312229| 0.9261668|   100| b  |
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645000 34.5    1168576 62.5  1168576  62.5
Vcells 1006635  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  644994 34.5    1168576 62.5  1168576  62.5
Vcells 1011678  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |colAlls    | 0.016169| 0.0196335| 0.0341310| 0.0348395| 0.045426| 0.098164|   100|a   |
|3  |colSums==n | 0.027718| 0.0311825| 0.0559579| 0.0560115| 0.066598| 0.144743|   100|a   |
|2  |apply+all  | 1.818138| 1.9313145| 2.5445806| 2.0564245| 3.271531| 6.862188|   100| b  |


|   |expr       |        min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|----------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAlls    |   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums==n |   1.714268|  1.588229|  1.639506|  1.607701|  1.466077|  1.474502|   100|a   |
|2  |apply+all  | 112.445915| 98.368324| 74.553444| 59.025661| 72.018910| 69.905342|   100| b  |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAlls    | 0.033877| 0.0394585| 0.0531361| 0.054472| 0.0646730| 0.082766|   100|a   |
|3  |rowSums==n | 0.048505| 0.0714100| 0.0818960| 0.079687| 0.1041305| 0.134349|   100|a   |
|2  |apply+all  | 1.860483| 2.0477635| 2.8477163| 3.119667| 3.3812435| 6.693964|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums==n |  1.431797|  1.809749|  1.541248|  1.462898|  1.610108|  1.623239|   100|a   |
|2  |apply+all  | 54.918765| 51.896638| 53.592834| 57.271011| 52.282150| 80.878187|   100| b  |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|     uq|    max| neval|cld |
|:-------|------:|-------:|--------:|-------:|------:|------:|-----:|:---|
|colAlls | 16.169| 19.6335| 34.13096| 34.8395| 45.426| 98.164|   100|a   |
|rowAlls | 33.877| 39.4585| 53.13614| 54.4720| 64.673| 82.766|   100| b  |


|expr    |      min|       lq|     mean|   median|     uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|------:|---------:|-----:|:---|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.0000000|   100|a   |
|rowAlls | 2.095182| 2.009754| 1.556831| 1.563513| 1.4237| 0.8431401|   100| b  |
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645044 34.5    1168576 62.5  1168576  62.5
Vcells 1007104  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645038 34.5    1168576 62.5  1168576  62.5
Vcells 1057147  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAlls    | 0.019634| 0.0246380| 0.0963395| 0.0361860| 0.0704475|  5.031348|   100|a   |
|3  |colSums==n | 0.129346| 0.1322325| 0.1924433| 0.1872815| 0.2271230|  0.498132|   100|a   |
|2  |apply+all  | 3.348715| 4.0481755| 4.9886410| 4.2317985| 5.7768110| 10.383746|   100| b  |


|   |expr       |        min|         lq|      mean|     median|        uq|       max| neval|cld |
|:--|:----------|----------:|----------:|---------:|----------:|---------:|---------:|-----:|:---|
|1  |colAlls    |   1.000000|   1.000000|  1.000000|   1.000000|  1.000000| 1.0000000|   100|a   |
|3  |colSums==n |   6.587858|   5.367014|  1.997553|   5.175524|  3.224004| 0.0990057|   100|a   |
|2  |apply+all  | 170.556942| 164.306173| 51.781875| 116.945739| 82.001647| 2.0638099|   100| b  |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |rowAlls    | 0.123571| 0.1297305| 0.1710167| 0.1545600| 0.185933|  1.328091|   100|a   |
|3  |rowSums==n | 0.336836| 0.3481915| 0.4229074| 0.3832225| 0.499671|  0.689453|   100|a   |
|2  |apply+all  | 3.396833| 4.3622980| 5.6178480| 5.2451900| 6.331144| 12.408603|   100| b  |


|   |expr       |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAlls    |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|3  |rowSums==n |  2.72585|  2.68396|  2.472901|  2.479442|  2.687371| 0.5191308|   100|a   |
|2  |apply+all  | 27.48892| 33.62585| 32.849702| 33.936271| 34.050677| 9.3431873|   100| b  |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|  median|       uq|      max| neval|cld |
|:-------|-------:|--------:|---------:|-------:|--------:|--------:|-----:|:---|
|colAlls |  19.634|  24.6380|  96.33952|  36.186|  70.4475| 5031.348|   100|a   |
|rowAlls | 123.571| 129.7305| 171.01671| 154.560| 185.9330| 1328.091|   100|a   |


|expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAlls | 6.293725| 5.265464| 1.775146| 4.271265| 2.639313| 0.2639633|   100|a   |
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645066 34.5    1168576 62.5  1168576  62.5
Vcells 1007628  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645069 34.5    1168576 62.5  1168576  62.5
Vcells 1057686  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |colAlls    | 0.004236| 0.008085| 0.0219472| 0.024638| 0.0313745| 0.074682|   100|a   |
|3  |colSums==n | 0.115102| 0.117797| 0.1752435| 0.171305| 0.2101860| 0.361858|   100|a   |
|2  |apply+all  | 2.631161| 2.662727| 3.3779402| 2.729516| 3.5696780| 8.136386|   100| b  |


|   |expr       |       min|        lq|       mean|     median|         uq|        max| neval|cld |
|:--|:----------|---------:|---------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |colAlls    |   1.00000|   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|3  |colSums==n |  27.17233|  14.56982|   7.984795|   6.952878|   6.699262|   4.845318|   100|a   |
|2  |apply+all  | 621.14282| 329.34156| 153.912478| 110.784804| 113.776411| 108.947082|   100| b  |
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAlls    | 0.113562| 0.1179895| 0.1492130| 0.137622| 0.1759250| 0.275243|   100|a   |
|3  |rowSums==n | 0.334525| 0.3399150| 0.4147079| 0.378411| 0.4913945| 0.901178|   100| b  |
|2  |apply+all  | 2.778213| 2.8686770| 3.6807641| 2.990900| 4.2071615| 7.508526|   100|  c |


|   |expr       |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a   |
|3  |rowSums==n |  2.945748|  2.880892|  2.779302|  2.74964|  2.793204|  3.274118|   100| b  |
|2  |apply+all  | 24.464284| 24.312985| 24.667851| 21.73272| 23.914518| 27.279626|   100|  c |
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|  median|       uq|     max| neval|cld |
|:-------|-------:|--------:|---------:|-------:|--------:|-------:|-----:|:---|
|colAlls |   4.236|   8.0850|  21.94715|  24.638|  31.3745|  74.682|   100|a   |
|rowAlls | 113.562| 117.9895| 149.21300| 137.622| 175.9250| 275.243|   100| b  |


|expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAlls |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAlls | 26.80878| 14.59363| 6.798742| 5.585762| 5.607261| 3.685533|   100| b  |
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 19.06 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAlls')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:07:17 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



