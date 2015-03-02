





[matrixStats]: Benchmark report

---------------------------------------



# anyMissing() benchmarks

This report benchmark the performance of anyMissing() against alternative methods.

## Alternative methods

* anyNA()
* any() + is.na()

as below

```r
> any_is.na <- function(x) {
+     any(is.na(x))
+ }
```


## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  640915 34.3    1168576  62.5  1168576  62.5
Vcells 6435599 49.1   22016327 168.0 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |anyNA      | 0.000386| 0.000771| 0.0009325| 0.000771| 0.0007710| 0.011164|   100|a   |
|1  |anyMissing | 0.002696| 0.003465| 0.0056828| 0.003466| 0.0038510| 0.203257|   100| b  |
|3  |any_is.na  | 0.005390| 0.005775| 0.0111185| 0.006930| 0.0179015| 0.036572|   100|  c |


|   |expr       |       min|       lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------|---------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |anyNA      |  1.000000| 1.000000|  1.000000| 1.000000|  1.000000|  1.000000|   100|a   |
|1  |anyMissing |  6.984456| 4.494163|  6.094013| 4.495460|  4.994812| 18.206467|   100| b  |
|3  |any_is.na  | 13.963731| 7.490272| 11.922898| 8.988327| 23.218547|  3.275887|   100|  c |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  640999 34.3    1168576  62.5  1168576  62.5
Vcells 6436080 49.2   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 0.006930| 0.007700| 0.0090975| 0.008085| 0.010395| 0.029258|   100|a   |
|1  |anyMissing | 0.009240| 0.011742| 0.0140132| 0.013475| 0.014629| 0.046966|   100|a   |
|3  |any_is.na  | 0.032722| 0.036956| 0.0468691| 0.040036| 0.048313| 0.262540|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |anyMissing | 1.333333| 1.524935| 1.540346| 1.666667| 1.407311| 1.605236|   100|a   |
|3  |any_is.na  | 4.721789| 4.799480| 5.151880| 4.951886| 4.647715| 8.973272|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  641011 34.3    1168576  62.5  1168576  62.5
Vcells 6436600 49.2   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 0.065829| 0.0665980| 0.0757638| 0.0691005| 0.084306| 0.101244|   100|a   |
|1  |anyMissing | 0.068138| 0.0696780| 0.0848563| 0.0767995| 0.093929| 0.156677|   100|a   |
|3  |any_is.na  | 0.275243| 0.3374125| 0.3720318| 0.3468440| 0.419601| 0.557029|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |anyMissing | 1.035076| 1.046248| 1.120011| 1.111417| 1.114144| 1.547519|   100|a   |
|3  |any_is.na  | 4.181182| 5.066406| 4.910418| 5.019414| 4.977119| 5.501847|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  641023 34.3    1168576  62.5  1168576  62.5
Vcells 6436608 49.2   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |anyNA      | 0.841510| 0.892709| 1.042583| 0.951607| 1.099044|  4.981304|   100|a   |
|1  |anyMissing | 0.875771| 0.923120| 1.090152| 1.095579| 1.166988|  1.913606|   100|a   |
|3  |any_is.na  | 3.637815| 4.538030| 5.501419| 4.896998| 5.335462| 18.098221|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |anyMissing | 1.040714| 1.034066| 1.045626| 1.151294| 1.061821| 0.3841576|   100|a   |
|3  |any_is.na  | 4.322961| 5.083437| 5.276720| 5.146030| 4.854636| 3.6332296|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  641035 34.3    1168576  62.5  1168576  62.5
Vcells 6436616 49.2   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|2  |anyNA      |  8.559834|  8.877614|  9.945719|  9.379209| 10.28308|  22.99753|   100|a   |
|1  |anyMissing |  8.783108|  8.937475| 10.160523|  9.537233| 10.98447|  14.83150|   100|a   |
|3  |any_is.na  | 45.469595| 48.675875| 57.299800| 55.626217| 62.80946| 182.91352|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |anyMissing | 1.026084| 1.006743| 1.021598| 1.016848| 1.068208| 0.6449172|   100|a   |
|3  |any_is.na  | 5.311972| 5.482990| 5.761253| 5.930801| 6.108039| 7.9536161|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000000,benchmark.png)



## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   641047 34.3    1168576  62.5  1168576  62.5
Vcells 11992656 91.5   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 0.002696| 0.003466| 0.0039621| 0.003851| 0.004236| 0.008470|   100|a   |
|1  |anyMissing | 0.005006| 0.006545| 0.0078425| 0.007315| 0.008085| 0.050814|   100| b  |
|3  |any_is.na  | 0.006930| 0.009047| 0.0101137| 0.010010| 0.010780| 0.026563|   100|  c |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |anyMissing | 1.856825| 1.888344| 1.979367| 1.899507| 1.908640| 5.999292|   100| b  |
|3  |any_is.na  | 2.570475| 2.610213| 2.552608| 2.599325| 2.544854| 3.136128|   100|  c |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   641059 34.3    1168576  62.5  1168576  62.5
Vcells 11992664 91.5   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|anyMissing | 0.023868| 0.024830| 0.0330338| 0.0265630| 0.041576| 0.072372|   100|a   |
|anyNA      | 0.022713| 0.023098| 0.0320907| 0.0327220| 0.037534| 0.148978|   100|a   |
|any_is.na  | 0.043885| 0.045811| 0.0644769| 0.0635185| 0.073912| 0.242137|   100| b  |


|expr       |       min|        lq|      mean|   median|        uq|      max| neval|cld |
|:----------|---------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|anyMissing | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|anyNA      | 0.9516088| 0.9302457| 0.9714505| 1.231864| 0.9027805| 2.058503|   100|a   |
|any_is.na  | 1.8386543| 1.8449859| 1.9518454| 2.391240| 1.7777564| 3.345728|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   641071 34.3    1168576  62.5  1168576  62.5
Vcells 11992992 91.5   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |anyNA      | 0.231743| 0.2346305| 0.3133264| 0.267544| 0.3880340| 0.572427|   100|a   |
|1  |anyMissing | 0.235208| 0.2500285| 0.3338444| 0.358008| 0.3947715| 0.868457|   100|a   |
|3  |any_is.na  | 0.487737| 0.5164165| 0.6819082| 0.577047| 0.8174500| 3.245932|   100| b  |


|   |expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |anyMissing | 1.014952| 1.065627| 1.065484| 1.338128| 1.017363| 1.517149|   100|a   |
|3  |any_is.na  | 2.104646| 2.200978| 2.176351| 2.156830| 2.106645| 5.670473|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   641083 34.3    1168576  62.5  1168576  62.5
Vcells 11993379 91.6   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|anyMissing | 2.629621| 2.656760| 3.213988| 2.749726| 3.750414|  6.174275|   100|a   |
|anyNA      | 2.506051| 2.619227| 3.237012| 2.847698| 3.970223|  4.381930|   100|a   |
|any_is.na  | 5.741973| 5.973330| 7.511582| 6.477426| 8.091154| 16.732790|   100| b  |


|expr       |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:----------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|anyMissing | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|anyNA      | 0.9530084| 0.9858726| 1.007164| 1.035629| 1.058609| 0.7097076|   100|a   |
|any_is.na  | 2.1835744| 2.2483514| 2.337153| 2.355662| 2.157403| 2.7100818|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   641095 34.3    1168576  62.5  1168576  62.5
Vcells 11993387 91.6   17613061 134.4 42431529 323.8
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|anyMissing | 25.96052| 28.59610| 32.40209| 31.10273| 36.38064|  42.68907|   100|a   |
|anyNA      | 25.98400| 27.97979| 34.17254| 33.93388| 39.09091|  63.53702|   100|a   |
|any_is.na  | 59.57392| 71.61412| 80.56011| 79.40963| 85.37295| 193.92474|   100| b  |


|expr       |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|anyMissing | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|anyNA      | 1.000905| 0.9784477| 1.054640| 1.091025| 1.074498| 1.488367|   100|a   |
|any_is.na  | 2.294789| 2.5043313| 2.486263| 2.553140| 2.346659| 4.542725|   100| b  |
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000000,benchmark.png)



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
Total processing time was 37.06 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('anyMissing')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:04:49 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



