





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks

This report benchmark the performance of colAnyMissings() and rowAnyMissings() against alternative methods.

## Alternative methods

* colAnyMissings() and rowAnyMissings()
* apply() + anyMissing()
* colSums() + is.na() and rowSums() + is.na()

where

```r
> colAnyMissings <- function(x, ...) colAnys(x, value = NA)
```

and

```r
> rowAnyMissings <- function(x, ...) rowAnys(x, value = NA)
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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647393 34.6    1168576 62.5  1168576  62.5
Vcells 1011859  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645532 34.5    1168576 62.5  1168576  62.5
Vcells 1006396  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnyMissings   | 0.005005| 0.0069300| 0.0104024| 0.0096250| 0.0103945| 0.167071|   100|a   |
|3  |colSums          | 0.006160| 0.0242530| 0.0259391| 0.0269475| 0.0277180| 0.078146|   100| b  |
|2  |apply+anyMissing | 0.109713| 0.1127925| 0.1163416| 0.1139470| 0.1151020| 0.317203|   100|  c |


|   |expr             |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.0000000|   100|a   |
|3  |colSums          |  1.230769|  3.499711|  2.493562|  2.79974|  2.666603| 0.4677413|   100| b  |
|2  |apply+anyMissing | 21.920679| 16.275974| 11.184073| 11.83865| 11.073356| 1.8986120|   100|  c |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.003080| 0.0046205| 0.0070341| 0.006160| 0.006546| 0.138584|   100|a   |
|3  |rowSums          | 0.005390| 0.0077000| 0.0098904| 0.009625| 0.010780| 0.076221|   100|a   |
|2  |apply+anyMissing | 0.069293| 0.0723720| 0.0748784| 0.073912| 0.074682| 0.177849|   100| b  |


|   |expr             |      min|        lq|      mean|  median|        uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|-------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   |  1.00000|  1.000000|  1.000000|  1.0000|  1.000000| 1.0000000|   100|a   |
|3  |rowSums          |  1.75000|  1.666486|  1.406071|  1.5625|  1.646807| 0.5499986|   100|a   |
|2  |apply+anyMissing | 22.49773| 15.663240| 10.645115| 11.9987| 11.408799| 1.2833300|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|     mean| median|      uq|     max| neval|cld |
|:--|:--------------|-----:|------:|--------:|------:|-------:|-------:|-----:|:---|
|2  |rowAnyMissings | 3.080| 4.6205|  7.03406|  6.160|  6.5460| 138.584|   100|a   |
|1  |colAnyMissings | 5.005| 6.9300| 10.40244|  9.625| 10.3945| 167.071|   100|a   |


|   |expr           |   min|       lq|     mean| median|       uq|      max| neval|cld |
|:--|:--------------|-----:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|2  |rowAnyMissings | 1.000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|1  |colAnyMissings | 1.625| 1.499838| 1.478867| 1.5625| 1.587916| 1.205558|   100|a   |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645674 34.5    1168576 62.5  1168576  62.5
Vcells 1007721  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645668 34.5    1168576 62.5  1168576  62.5
Vcells 1012764  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnyMissings   | 0.010779| 0.0186715| 0.0261008| 0.0234830| 0.0319520| 0.077762|   100|a   |
|3  |colSums          | 0.018094| 0.0306050| 0.0430311| 0.0408065| 0.0531245| 0.120107|   100|a   |
|2  |apply+anyMissing | 0.483118| 0.5706950| 0.8265161| 0.8971360| 1.0070405| 1.860098|   100| b  |


|   |expr             |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums          |  1.678634|  1.639129|  1.64865|  1.737704|  1.662635|  1.544546|   100|a   |
|2  |apply+anyMissing | 44.820299| 30.565032| 31.66627| 38.203637| 31.517292| 23.920398|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.015014| 0.016939| 0.0258506| 0.0250230| 0.0325295| 0.055434|   100|a   |
|3  |rowSums          | 0.037727| 0.040036| 0.0540601| 0.0485055| 0.0588990| 0.267159|   100|a   |
|2  |apply+anyMissing | 0.490817| 0.518149| 0.7104487| 0.6039935| 0.9069525| 1.250716|   100| b  |


|   |expr             |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums          |  2.512788|  2.36354|  2.091254|  1.938437|  1.810633|  4.819407|   100|a   |
|2  |apply+anyMissing | 32.690622| 30.58911| 27.482924| 24.137533| 27.880924| 22.562254|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:--------------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|colAnyMissings | 10.779| 18.6715| 26.10084| 23.483| 31.9520| 77.762|   100|a   |
|rowAnyMissings | 15.014| 16.9390| 25.85055| 25.023| 32.5295| 55.434|   100|a   |


|expr           |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|colAnyMissings | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAnyMissings | 1.392894| 0.9072115| 0.9904107| 1.065579| 1.018074| 0.7128675|   100|a   |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645714 34.5    1168576 62.5  1168576  62.5
Vcells 1008220  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645708 34.5    1168576 62.5  1168576  62.5
Vcells 1013263  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnyMissings   | 0.010010| 0.011934| 0.0157802| 0.0146290| 0.0163615| 0.108943|   100|a   |
|3  |colSums          | 0.015784| 0.017901| 0.0240953| 0.0215580| 0.0238685| 0.052740|   100|a   |
|2  |apply+anyMissing | 0.236748| 0.244446| 0.2944906| 0.3127765| 0.3218220| 0.443468|   100| b  |


|   |expr             |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|3  |colSums          |  1.576823|  1.50000|  1.526931|  1.473648|  1.458821| 0.4841064|   100|a   |
|2  |apply+anyMissing | 23.651149| 20.48316| 18.662046| 21.380580| 19.669468| 4.0706424|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.025023| 0.0298345| 0.0336151| 0.0323370| 0.0363795| 0.068908|   100|a   |
|3  |rowSums          | 0.053895| 0.0604390| 0.0702435| 0.0675605| 0.0762220| 0.134349|   100| b  |
|2  |apply+anyMissing | 0.342610| 0.3772555| 0.4416855| 0.4147885| 0.4717620| 1.325397|   100|  c |


|   |expr             |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums          |  2.153818|  2.025809|  2.08964|  2.089263|  2.095191|  1.949687|   100| b  |
|2  |apply+anyMissing | 13.691804| 12.644941| 13.13950| 12.827056| 12.967798| 19.234298|   100|  c |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean| median|      uq|     max| neval|cld |
|:--------------|------:|-------:|--------:|------:|-------:|-------:|-----:|:---|
|colAnyMissings | 10.010| 11.9340| 15.78019| 14.629| 16.3615| 108.943|   100|a   |
|rowAnyMissings | 25.023| 29.8345| 33.61510| 32.337| 36.3795|  68.908|   100| b  |


|expr           |    min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colAnyMissings | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAnyMissings | 2.4998| 2.499958| 2.130209| 2.210472| 2.223482| 0.6325143|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645744 34.5    1168576 62.5  1168576  62.5
Vcells 1008899  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645738 34.5    1168576 62.5  1168576  62.5
Vcells 1013942  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   | 0.021173| 0.023868| 0.0364869| 0.039074| 0.0456180|  0.082766|   100|a   |
|3  |colSums          | 0.021559| 0.025793| 0.0512807| 0.053895| 0.0598615|  0.102399|   100|a   |
|2  |apply+anyMissing | 3.039596| 3.176255| 3.8463828| 3.281925| 4.1421045| 10.438794|   100| b  |


|   |expr             |        min|         lq|       mean|    median|        uq|        max| neval|cld |
|:--|:----------------|----------:|----------:|----------:|---------:|---------:|----------:|-----:|:---|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|3  |colSums          |   1.018231|   1.080652|   1.405457|  1.379306|  1.312234|   1.237211|   100|a   |
|2  |apply+anyMissing | 143.560006| 133.075876| 105.418301| 83.992553| 90.799783| 126.124181|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.016169| 0.0275255| 0.0362136| 0.032337| 0.0469655| 0.065059|   100|a   |
|3  |rowSums          | 0.043500| 0.0706400| 0.0800791| 0.079686| 0.0837285| 0.161296|   100|a   |
|2  |apply+anyMissing | 3.141224| 3.4087675| 4.8127248| 4.987849| 5.7059795| 9.712771|   100| b  |


|   |expr             |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|1  |rowAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|3  |rowSums          |   2.690333|   2.566348|   2.211297|   2.464236|   1.782766|   2.479227|   100|a   |
|2  |apply+anyMissing | 194.274476| 123.840348| 132.898235| 154.245864| 121.493000| 149.291735|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|2  |rowAnyMissings | 16.169| 27.5255| 36.21361| 32.337| 46.9655| 65.059|   100|a   |
|1  |colAnyMissings | 21.173| 23.8680| 36.48686| 39.074| 45.6180| 82.766|   100|a   |


|   |expr           |      min|        lq|     mean|   median|        uq|      max| neval|cld |
|:--|:--------------|--------:|---------:|--------:|--------:|---------:|--------:|-----:|:---|
|2  |rowAnyMissings | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |colAnyMissings | 1.309481| 0.8671232| 1.007545| 1.208337| 0.9713087| 1.272168|   100|a   |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645788 34.5    1168576 62.5  1168576  62.5
Vcells 1009366  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645782 34.5    1168576 62.5  1168576  62.5
Vcells 1059409  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |colAnyMissings   | 0.087385| 0.0910425| 0.1223586| 0.1201070| 0.136467|  0.268314|   100|a   |
|3  |colSums          | 0.123186| 0.1480160| 0.1974784| 0.1807365| 0.246564|  0.318358|   100|a   |
|2  |apply+anyMissing | 4.667567| 5.5585415| 7.6425936| 7.3108520| 8.766747| 17.950014|   100| b  |


|   |expr             |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums          |  1.409693|  1.62579|  1.613932|  1.504796|  1.806766|  1.186513|   100|a   |
|2  |apply+anyMissing | 53.413824| 61.05436| 62.460627| 60.869491| 64.240787| 66.899282|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |rowAnyMissings   | 0.111252| 0.1149095| 0.1622859| 0.1559070| 0.186511|  0.859218|   100|a   |
|3  |rowSums          | 0.331061| 0.3385675| 0.4242702| 0.3747535| 0.500826|  0.734107|   100|a   |
|2  |apply+anyMissing | 4.649088| 5.0990995| 7.0672955| 6.1787030| 8.132535| 17.100420|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|3  |rowSums          |  2.975776|  2.946384|  2.614337|  2.403699|  2.685236|  0.8543897|   100|a   |
|2  |apply+anyMissing | 41.788804| 44.374917| 43.548421| 39.630696| 43.603517| 19.9023065|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|       lq|     mean|  median|      uq|     max| neval|cld |
|:--------------|-------:|--------:|--------:|-------:|-------:|-------:|-----:|:---|
|colAnyMissings |  87.385|  91.0425| 122.3586| 120.107| 136.467| 268.314|   100|a   |
|rowAnyMissings | 111.252| 114.9095| 162.2859| 155.907| 186.511| 859.218|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAnyMissings | 1.273125| 1.262152| 1.326314| 1.298068| 1.366711| 3.202285|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645819 34.5    1168576 62.5  1168576  62.5
Vcells 1010000  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645813 34.5    1168576 62.5  1168576  62.5
Vcells 1060043  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnyMissings   | 0.074297| 0.089695| 0.1125960| 0.1097125| 0.1253035| 0.224814|   100|a   |
|3  |colSums          | 0.112792| 0.119529| 0.1834238| 0.1653390| 0.2367475| 0.305654|   100|a   |
|2  |apply+anyMissing | 2.097615| 2.179995| 3.1007734| 2.9269975| 3.7355930| 7.369173|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums          |  1.518123|  1.332616|  1.629043|  1.507021|  1.889393|  1.359586|   100|a   |
|2  |apply+anyMissing | 28.232836| 24.304532| 27.538923| 26.678797| 29.812360| 32.778977|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   | 0.121261| 0.140124| 0.1854062| 0.1884355| 0.2090310|  0.474649|   100|a   |
|3  |rowSums          | 0.332216| 0.365129| 0.5299746| 0.4625230| 0.5196885|  7.152443|   100|a   |
|2  |apply+anyMissing | 2.217720| 3.313876| 4.4702736| 4.1014920| 4.8996940| 10.480369|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|3  |rowSums          |  2.739677|  2.605756|  2.858451|  2.454543|  2.486179| 15.06891|   100|a   |
|2  |apply+anyMissing | 18.288815| 23.649596| 24.110699| 21.766026| 23.440035| 22.08025|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:--------------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colAnyMissings |  74.297|  89.695| 112.5960| 109.7125| 125.3035| 224.814|   100|a   |
|rowAnyMissings | 121.261| 140.124| 185.4062| 188.4355| 209.0310| 474.649|   100| b  |


|expr           |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAnyMissings | 1.632112| 1.562228| 1.64665| 1.717539| 1.668198| 2.111296|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645856 34.5    1168576 62.5  1168576  62.5
Vcells 1125784  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645850 34.5    1168576 62.5  1168576  62.5
Vcells 1125927  8.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |colAnyMissings   | 0.005005| 0.007315| 0.0092860| 0.0100095| 0.0107790| 0.025793|   100|a   |
|3  |colSums          | 0.008085| 0.023868| 0.0259969| 0.0261780| 0.0277180| 0.094314|   100| b  |
|2  |apply+anyMissing | 0.110098| 0.112407| 0.1178468| 0.1133700| 0.1151025| 0.324902|   100|  c |


|   |expr             |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |colSums          |  1.615385|  3.262885|  2.799582|  2.615315|  2.571482|  3.656573|   100| b  |
|2  |apply+anyMissing | 21.997602| 15.366644| 12.690804| 11.326240| 10.678402| 12.596518|   100|  c |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.003850| 0.0065450| 0.0080272| 0.007315| 0.0100095| 0.021558|   100|a   |
|3  |rowSums          | 0.005390| 0.0100100| 0.0125582| 0.011165| 0.0146300| 0.084305|   100| b  |
|2  |apply+anyMissing | 0.071602| 0.0773765| 0.1015787| 0.108558| 0.1102905| 0.225199|   100|  c |


|   |expr             |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums          |  1.40000|  1.529412|  1.564455|  1.526316|  1.461612|  3.910613|   100| b  |
|2  |apply+anyMissing | 18.59792| 11.822231| 12.654331| 14.840465| 11.018582| 10.446192|   100|  c |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean|  median|      uq|    max| neval|cld |
|:--|:--------------|-----:|-----:|-------:|-------:|-------:|------:|-----:|:---|
|2  |rowAnyMissings | 3.850| 6.545| 8.02719|  7.3150| 10.0095| 21.558|   100|a   |
|1  |colAnyMissings | 5.005| 7.315| 9.28600| 10.0095| 10.7790| 25.793|   100| b  |


|   |expr           | min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------------|---:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowAnyMissings | 1.0| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colAnyMissings | 1.3| 1.117647| 1.156818| 1.368353| 1.076877| 1.196447|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645890 34.5    1168576 62.5  1168576  62.5
Vcells 1126698  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645884 34.5    1168576 62.5  1168576  62.5
Vcells 1136741  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |colSums          | 0.015399| 0.0177090| 0.0248729| 0.0225210| 0.0279100| 0.100089|   100|a   |
|1  |colAnyMissings   | 0.027332| 0.0292570| 0.0339923| 0.0325295| 0.0363790| 0.059284|   100|a   |
|2  |apply+anyMissing | 0.506215| 0.5318145| 0.6410300| 0.5554900| 0.6280525| 5.194953|   100| b  |


|   |expr             |      min|        lq|     mean|    median|       uq|        max| neval|cld |
|:--|:----------------|--------:|---------:|--------:|---------:|--------:|----------:|-----:|:---|
|3  |colSums          |  1.00000|  1.000000|  1.00000|  1.000000|  1.00000|  1.0000000|   100|a   |
|1  |colAnyMissings   |  1.77492|  1.652098|  1.36664|  1.444407|  1.30344|  0.5923128|   100|a   |
|2  |apply+anyMissing | 32.87324| 30.030747| 25.77220| 24.665423| 22.50278| 51.9033360|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |rowSums          | 0.030797| 0.0327220| 0.0422265| 0.0350320| 0.0435005| 0.399583|   100|a   |
|1  |rowAnyMissings   | 0.030797| 0.0325295| 0.0416875| 0.0359940| 0.0440780| 0.214420|   100|a   |
|2  |apply+anyMissing | 0.510065| 0.5358565| 0.6655862| 0.5934075| 0.6459540| 5.243457|   100| b  |


|   |expr             |      min|         lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------------|--------:|----------:|---------:|---------:|---------:|----------:|-----:|:---|
|3  |rowSums          |  1.00000|  1.0000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|1  |rowAnyMissings   |  1.00000|  0.9941171|  0.987236|  1.027461|  1.013276|  0.5366094|   100|a   |
|2  |apply+anyMissing | 16.56217| 16.3760314| 15.762275| 16.939013| 14.849347| 13.1223225|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|     uq|     max| neval|cld |
|:--------------|------:|-------:|--------:|-------:|------:|-------:|-----:|:---|
|colAnyMissings | 27.332| 29.2570| 33.99234| 32.5295| 36.379|  59.284|   100|a   |
|rowAnyMissings | 30.797| 32.5295| 41.68755| 35.9940| 44.078| 214.420|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowAnyMissings | 1.126775| 1.111854| 1.226381| 1.106503| 1.211633| 3.616827|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645930 34.5    1168576 62.5  1168576  62.5
Vcells 1127696  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645924 34.5    1168576 62.5  1168576  62.5
Vcells 1137739  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |colSums          | 0.016169| 0.0209805| 0.0261470| 0.0254075| 0.0298345| 0.051970|   100|a   |
|1  |colAnyMissings   | 0.026948| 0.0288720| 0.0379920| 0.0336840| 0.0461950| 0.094314|   100|a   |
|2  |apply+anyMissing | 0.261000| 0.2704310| 0.3785414| 0.3508860| 0.4036255| 2.935659|   100| b  |


|   |expr             |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a   |
|1  |colAnyMissings   |  1.666646|  1.376135|  1.453016|  1.32575|  1.548375|  1.814778|   100|a   |
|2  |apply+anyMissing | 16.142000| 12.889636| 14.477417| 13.81033| 13.528817| 56.487570|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.027718| 0.0409985| 0.0508187| 0.0540870| 0.0579365| 0.075452|   100|a   |
|3  |rowSums          | 0.032722| 0.0400360| 0.0544565| 0.0556265| 0.0639030| 0.106633|   100|a   |
|2  |apply+anyMissing | 0.266774| 0.3759085| 0.4837878| 0.4376935| 0.4850425| 4.848110|   100| b  |


|   |expr             |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowAnyMissings   | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |rowSums          | 1.180532| 0.9765235| 1.071584| 1.028463| 1.102983|  1.413256|   100|a   |
|2  |apply+anyMissing | 9.624576| 9.1688354| 9.519875| 8.092397| 8.371968| 64.254228|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:--------------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|colAnyMissings | 26.948| 28.8720| 37.99205| 33.684| 46.1950| 94.314|   100|a   |
|rowAnyMissings | 27.718| 40.9985| 50.81872| 54.087| 57.9365| 75.452|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAnyMissings | 1.028574| 1.420009| 1.337615| 1.605718| 1.254172| 0.8000085|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645960 34.5    1168576 62.5  1168576  62.5
Vcells 1127714  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645954 34.5    1168576 62.5  1168576  62.5
Vcells 1137757  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|3  |colSums          | 0.019633| 0.022328| 0.0450405| 0.045811| 0.062941| 0.105864|   100|a   |
|1  |colAnyMissings   | 0.027332| 0.030412| 0.0480470| 0.046773| 0.061593| 0.104708|   100|a   |
|2  |apply+anyMissing | 3.086561| 3.228994| 3.8884468| 3.320613| 4.417154| 6.193139|   100| b  |


|   |expr             |        min|         lq|     mean|    median|         uq|        max| neval|cld |
|:--|:----------------|----------:|----------:|--------:|---------:|----------:|----------:|-----:|:---|
|3  |colSums          |   1.000000|   1.000000|  1.00000|  1.000000|  1.0000000|  1.0000000|   100|a   |
|1  |colAnyMissings   |   1.392146|   1.362057|  1.06675|  1.020999|  0.9785831|  0.9890803|   100|a   |
|2  |apply+anyMissing | 157.212907| 144.616356| 86.33217| 72.485058| 70.1792790| 58.5008974|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|    median|       uq|      max| neval|cld |
|:--|:----------------|--------:|--------:|--------:|---------:|--------:|--------:|-----:|:---|
|1  |rowAnyMissings   | 0.031952| 0.034647| 0.052909| 0.0575515| 0.064673| 0.100089|   100|a   |
|3  |rowSums          | 0.035416| 0.038496| 0.061247| 0.0646730| 0.076607| 0.118567|   100|a   |
|2  |apply+anyMissing | 3.091565| 3.229764| 3.801455| 3.3446720| 3.634735| 7.271010|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|3  |rowSums          |  1.108413|  1.111092|  1.157592|  1.123741|  1.184528|  1.184616|   100|a   |
|2  |apply+anyMissing | 96.756541| 93.219153| 71.848899| 58.116157| 56.201738| 72.645446|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:--------------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colAnyMissings | 27.332| 30.412| 48.04698| 46.7730| 61.593| 104.708|   100|a   |
|rowAnyMissings | 31.952| 34.647| 52.90902| 57.5515| 64.673| 100.089|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowAnyMissings | 1.169033| 1.139254| 1.101193| 1.230443| 1.050006| 0.9558868|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646004 34.6    1168576 62.5  1168576  62.5
Vcells 1128912  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  645998 34.6    1168576 62.5  1168576  62.5
Vcells 1228955  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |colSums          | 0.099704| 0.1120225| 0.1609387| 0.1381995| 0.2280865|  0.286022|   100|a   |
|1  |colAnyMissings   | 0.242522| 0.2517610| 0.3100697| 0.2719705| 0.3479990|  0.580126|   100|a   |
|2  |apply+anyMissing | 5.028653| 5.8845975| 7.6274649| 6.3088170| 9.2515970| 17.580458|   100| b  |


|   |expr             |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |colSums          |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colAnyMissings   |  2.43242|  2.247415|  1.926633|  1.967956|  1.525733|  2.028257|   100|a   |
|2  |apply+anyMissing | 50.43582| 52.530496| 47.393615| 45.650071| 40.561791| 61.465405|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |rowSums          | 0.249451| 0.263310| 0.3572497| 0.3162405| 0.3595475|  3.614333|   100|a   |
|1  |rowAnyMissings   | 0.276013| 0.287946| 0.4287626| 0.3349110| 0.4752265|  4.491643|   100|a   |
|2  |apply+anyMissing | 5.200728| 6.877202| 8.5297198| 8.4476200| 9.8646360| 15.042073|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|   100|a   |
|1  |rowAnyMissings   |  1.106482|  1.093563|  1.200176|  1.059039|  1.321735| 1.242731|   100|a   |
|2  |apply+anyMissing | 20.848696| 26.118271| 23.876073| 26.712644| 27.436252| 4.161784|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--------------|-------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colAnyMissings | 242.522| 251.761| 310.0697| 271.9705| 347.9990|  580.126|   100|a   |
|rowAnyMissings | 276.013| 287.946| 428.7626| 334.9110| 475.2265| 4491.643|   100| b  |


|expr           |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowAnyMissings | 1.138095| 1.143728| 1.382794| 1.231424| 1.365597| 7.74253|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646026 34.6    1168576 62.5  1168576  62.5
Vcells 1128916  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  646029 34.6    1168576 62.5  1168576  62.5
Vcells 1228974  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------------|--------:|--------:|---------:|---------:|--------:|---------:|-----:|:---|
|3  |colSums          | 0.109713| 0.121647| 0.1731763| 0.1455135| 0.230011|  0.326442|   100|a   |
|1  |colAnyMissings   | 0.241367| 0.264849| 0.3690947| 0.3914990| 0.424990|  0.795315|   100|a   |
|2  |apply+anyMissing | 2.390180| 3.241505| 4.4738999| 4.1663565| 5.018067| 11.502037|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colAnyMissings   |  2.199985|  2.177193|  2.131323|  2.690465|  1.847694|  2.436313|   100|a   |
|2  |apply+anyMissing | 21.785750| 26.646810| 25.834360| 28.632096| 21.816639| 35.234550|   100| b  |
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |rowSums          | 0.250990| 0.2756280| 0.3223036| 0.3193205| 0.3649370| 0.425760|   100|a   |
|1  |rowAnyMissings   | 0.279478| 0.2958375| 0.3990595| 0.4290320| 0.4821555| 0.866917|   100|a   |
|2  |apply+anyMissing | 2.573802| 3.7950680| 4.9464076| 4.6248365| 5.8120345| 9.442919|   100| b  |


|   |expr             |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |rowSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowAnyMissings   |  1.113503|  1.073322|  1.238148|  1.343578|  1.321202|  2.036164|   100|a   |
|2  |apply+anyMissing | 10.254600| 13.768804| 15.347046| 14.483369| 15.926131| 22.178972|   100| b  |
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:--------------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colAnyMissings | 241.367| 264.8490| 369.0947| 391.499| 424.9900| 795.315|   100|a   |
|rowAnyMissings | 279.478| 295.8375| 399.0595| 429.032| 482.1555| 866.917|   100| b  |


|expr           |      min|       lq|     mean|  median|      uq|     max| neval|cld |
|:--------------|--------:|--------:|--------:|-------:|-------:|-------:|-----:|:---|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.00000|   100|a   |
|rowAnyMissings | 1.157897| 1.117004| 1.081184| 1.09587| 1.13451| 1.09003|   100| b  |
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 39.19 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnyMissings')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:08:01 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



