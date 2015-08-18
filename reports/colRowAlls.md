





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
Ncells 602661 32.2    1168576 62.5  1168576  62.5
Vcells 934858  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 601555 32.2    1168576 62.5  1168576  62.5
Vcells 931862  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.002980| 0.0036525| 0.0058738| 0.0050010| 0.0056140| 0.122680|
|3  |colSums==n | 0.005773| 0.0065720| 0.0079222| 0.0077495| 0.0082850| 0.047693|
|2  |apply+all  | 0.027415| 0.0287460| 0.0301687| 0.0297140| 0.0304595| 0.061244|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums==n | 1.937248| 1.799316| 1.348737| 1.549590| 1.475775| 0.3887594|
|2  |apply+all  | 9.199664| 7.870226| 5.136131| 5.941612| 5.425632| 0.4992175|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.003134| 0.0038005| 0.0059293| 0.0051055| 0.0054575| 0.126460|
|3  |rowSums==n | 0.004668| 0.0057140| 0.0066544| 0.0066655| 0.0071475| 0.026309|
|2  |apply+all  | 0.026835| 0.0281090| 0.0294179| 0.0291675| 0.0299560| 0.056590|


|   |expr       |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowSums==n | 1.48947| 1.503486| 1.122282| 1.305553| 1.309666| 0.2080421|
|2  |apply+all  | 8.56254| 7.396132| 4.961431| 5.712957| 5.488960| 0.4474933|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls | 2.980| 3.6525| 5.87382| 5.0010| 5.6140| 122.68|
|2  |rowAlls | 3.134| 3.8005| 5.92932| 5.1055| 5.4575| 126.46|


|   |expr    |      min|      lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|---------:|--------:|
|1  |colAlls | 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowAlls | 1.051678| 1.04052| 1.009449| 1.020896| 0.9721233| 1.030812|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602555 32.2    1168576 62.5  1168576  62.5
Vcells 934532  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602549 32.2    1168576 62.5  1168576  62.5
Vcells 939575  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.003525| 0.0043330| 0.0060502| 0.0059425| 0.0067210| 0.023713|
|3  |colSums==n | 0.015186| 0.0162135| 0.0178837| 0.0176475| 0.0181145| 0.044975|
|2  |apply+all  | 0.212468| 0.2156720| 0.2206047| 0.2172645| 0.2226280| 0.275205|


|   |expr       |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |colSums==n |  4.308085|  3.741865|  2.955866|  2.96971|  2.695209|  1.896639|
|2  |apply+all  | 60.274610| 49.774290| 36.462135| 36.56113| 33.124237| 11.605659|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.009839| 0.0106275| 0.0120416| 0.0123565| 0.0127665| 0.029743|
|3  |rowSums==n | 0.034491| 0.0357150| 0.0370536| 0.0368095| 0.0372325| 0.046697|
|2  |apply+all  | 0.211997| 0.2160830| 0.2211614| 0.2187240| 0.2221435| 0.286166|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums==n |  3.505539|  3.360621|  3.077123|  2.978958|  2.916422| 1.570016|
|2  |apply+all  | 21.546600| 20.332439| 18.366368| 17.701129| 17.400501| 9.621289|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|      lq|     mean|  median|      uq|    max|
|:--|:-------|-----:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls | 3.525|  4.3330|  6.05024|  5.9425|  6.7210| 23.713|
|2  |rowAlls | 9.839| 10.6275| 12.04165| 12.3565| 12.7665| 29.743|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 2.791206| 2.452689| 1.990276| 2.079344| 1.899494| 1.254291|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602591 32.2    1168576 62.5  1168576  62.5
Vcells 934762  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602585 32.2    1168576 62.5  1168576  62.5
Vcells 939805  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.003093| 0.0036590| 0.0050669| 0.0049555| 0.0060060| 0.020864|
|3  |colSums==n | 0.014227| 0.0151865| 0.0165433| 0.0164535| 0.0172715| 0.026492|
|2  |apply+all  | 0.113504| 0.1155465| 0.1181087| 0.1168240| 0.1191110| 0.152854|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|3  |colSums==n |  4.599741|  4.150451|  3.264961|  3.32025|  2.875708| 1.269747|
|2  |apply+all  | 36.697058| 31.578710| 23.309716| 23.57461| 19.832001| 7.326208|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAlls    | 0.010382| 0.0111475| 0.0124088| 0.012702| 0.0132785| 0.028973|
|3  |rowSums==n | 0.034497| 0.0353980| 0.0368391| 0.036868| 0.0374930| 0.048983|
|2  |apply+all  | 0.113976| 0.1153945| 0.1184987| 0.116292| 0.1184835| 0.156933|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls    |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums==n |  3.32277|  3.17542| 2.968797| 2.902535| 2.823587| 1.690643|
|2  |apply+all  | 10.97823| 10.35160| 9.549597| 9.155409| 8.922958| 5.416526|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls |  3.093|  3.6590|  5.06693|  4.9555|  6.0060| 20.864|
|2  |rowAlls | 10.382| 11.1475| 12.40876| 12.7020| 13.2785| 28.973|


|   |expr    |      min|       lq|    mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |colAlls | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowAlls | 3.356612| 3.046597| 2.44897| 2.563213| 2.210872| 1.38866|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602629 32.2    1168576 62.5  1168576  62.5
Vcells 935376  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602623 32.2    1168576 62.5  1168576  62.5
Vcells 940419  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.012241| 0.0137430| 0.0160642| 0.0151860| 0.0168770| 0.032048|
|3  |colSums==n | 0.023557| 0.0251725| 0.0271512| 0.0265755| 0.0275775| 0.047654|
|2  |apply+all  | 1.066329| 1.1040325| 1.1740536| 1.1366495| 1.1962860| 2.273152|


|   |expr       |       min|       lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colAlls    |  1.000000|  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |colSums==n |  1.924434|  1.83166|  1.690168|  1.75000|  1.634029|  1.486957|
|2  |apply+all  | 87.111265| 80.33417| 73.085233| 74.84851| 70.882621| 70.929606|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.022124| 0.0236220| 0.0257921| 0.0251370| 0.0266210| 0.046755|
|3  |rowSums==n | 0.041369| 0.0428735| 0.0443160| 0.0435725| 0.0446935| 0.064549|
|2  |apply+all  | 1.061044| 1.0925630| 1.1641675| 1.1301595| 1.1926395| 2.347593|


|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowSums==n |  1.86987|  1.814982|  1.718203|  1.733401|  1.678881|  1.38058|
|2  |apply+all  | 47.95896| 46.251926| 45.136611| 44.959999| 44.800702| 50.21052|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|     uq|    max|
|:--|:-------|------:|------:|--------:|------:|------:|------:|
|1  |colAlls | 12.241| 13.743| 16.06417| 15.186| 16.877| 32.048|
|2  |rowAlls | 22.124| 23.622| 25.79209| 25.137| 26.621| 46.755|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 1.807369| 1.718839| 1.605566| 1.655275| 1.577354| 1.458905|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602662 32.2    1168576 62.5  1168576  62.5
Vcells 935770  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602656 32.2    1168576 62.5  1168576  62.5
Vcells 985813  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAlls    | 0.015326| 0.016807| 0.0205282| 0.0187810| 0.022629| 0.038420|
|3  |colSums==n | 0.099042| 0.102218| 0.1069586| 0.1043085| 0.109980| 0.171140|
|2  |apply+all  | 1.944722| 1.972330| 2.2380708| 2.0185210| 2.099088| 4.655515|


|   |expr       |        min|         lq|       mean|     median|        uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |colAlls    |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|
|3  |colSums==n |   6.462352|   6.081871|   5.210328|   5.553937|  4.860135|   4.454451|
|2  |apply+all  | 126.890382| 117.351669| 109.024265| 107.476758| 92.760970| 121.174258|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.072086| 0.0747950| 0.0799725| 0.0779035| 0.0830525| 0.104485|
|3  |rowSums==n | 0.293795| 0.2952515| 0.3053225| 0.2979665| 0.3070925| 0.367606|
|2  |apply+all  | 1.950998| 1.9855995| 2.2389014| 2.0194000| 2.0627095| 5.022451|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  4.075618|  3.947476|  3.817842|  3.824815|  3.697571|  3.518266|
|2  |apply+all  | 27.064867| 26.547222| 27.995877| 25.921813| 24.836212| 48.068632|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|     max|
|:--|:-------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colAlls | 15.326| 16.807| 20.52819| 18.7810| 22.6290|  38.420|
|2  |rowAlls | 72.086| 74.795| 79.97254| 77.9035| 83.0525| 104.485|


|   |expr    |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAlls | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAlls | 4.70351| 4.450229| 3.895742| 4.147995| 3.67018| 2.719547|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602699 32.2    1168576 62.5  1168576  62.5
Vcells 936303  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 602693 32.2    1168576 62.5  1168576  62.5
Vcells 986346  7.6    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.003822| 0.0046180| 0.0078024| 0.006870| 0.0087985| 0.022314|
|3  |colSums==n | 0.092672| 0.0934265| 0.0980086| 0.094889| 0.1014155| 0.128328|
|2  |apply+all  | 0.964011| 0.9728040| 1.1028498| 0.991842| 1.0471375| 2.440546|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAlls    |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.000000|
|3  |colSums==n |  24.24699|  20.23094|  12.56134|  13.81208|  11.52645|   5.751008|
|2  |apply+all  | 252.22684| 210.65483| 141.34751| 144.37293| 119.01318| 109.372860|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.066403| 0.0674640| 0.0717239| 0.0701050| 0.0737600| 0.098838|
|3  |rowSums==n | 0.293652| 0.2945320| 0.3000615| 0.2955265| 0.3002475| 0.349665|
|2  |apply+all  | 0.976872| 0.9837205| 1.1163976| 0.9902235| 1.0230720| 2.355258|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  4.42227|  4.365765|  4.183561|  4.215484|  4.070601|  3.537759|
|2  |apply+all  | 14.71126| 14.581414| 15.565202| 14.124863| 13.870282| 23.829479|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colAlls |  3.822|  4.618|  7.80240|  6.870|  8.7985| 22.314|
|2  |rowAlls | 66.403| 67.464| 71.72394| 70.105| 73.7600| 98.838|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls |  1.00000|  1.00000| 1.000000|  1.00000| 1.000000| 1.000000|
|2  |rowAlls | 17.37389| 14.60892| 9.192548| 10.20451| 8.383247| 4.429417|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 4.78 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:07:04 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



