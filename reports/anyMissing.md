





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
Ncells  598916 32.0    1168576  62.5  1168576  62.5
Vcells 6366949 48.6   33001071 251.8 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.000657| 0.0006720| 0.0007689| 0.0007215| 0.0007765| 0.003691|
|1  |anyMissing | 0.001912| 0.0021325| 0.0031493| 0.0022715| 0.0023765| 0.089432|
|3  |any_is.na  | 0.003176| 0.0033680| 0.0035823| 0.0035650| 0.0036760| 0.008054|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |anyMissing | 2.910198| 3.173363| 4.095599| 3.148302| 3.060528| 24.229748|
|3  |any_is.na  | 4.834094| 5.011905| 4.658803| 4.941095| 4.734063|  2.182065|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597912 32.0    1168576  62.5  1168576  62.5
Vcells 6364169 48.6   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |anyNA      | 0.005866| 0.005893| 0.0060444| 0.005936| 0.0060005| 0.008854|
|1  |anyMissing | 0.007288| 0.007580| 0.0080137| 0.007773| 0.0080360| 0.025265|
|3  |any_is.na  | 0.026675| 0.026918| 0.0271656| 0.027173| 0.0273495| 0.029783|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.242414| 1.286272| 1.325815| 1.309468| 1.339222| 2.853512|
|3  |any_is.na  | 4.547392| 4.567792| 4.494379| 4.577662| 4.557870| 3.363790|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597924 32.0    1168576  62.5  1168576  62.5
Vcells 6364689 48.6   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.055895| 0.055980| 0.0577601| 0.0560995| 0.0562205| 0.103537|
|1  |anyMissing | 0.057995| 0.058501| 0.0595327| 0.0590160| 0.0596905| 0.079081|
|3  |any_is.na  | 0.252063| 0.325136| 0.3151412| 0.3263000| 0.3283350| 0.390222|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |anyMissing | 1.037570| 1.045034| 1.030689| 1.051988| 1.061721| 0.7637946|
|3  |any_is.na  | 4.509581| 5.808074| 5.456036| 5.816451| 5.840129| 3.7689135|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597936 32.0    1168576  62.5  1168576  62.5
Vcells 6364697 48.6   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.557727| 0.5615155| 0.5835219| 0.5742700| 0.5893890| 0.809386|
|1  |anyMissing | 0.560713| 0.5661075| 0.5900765| 0.5845105| 0.6051785| 0.658288|
|3  |any_is.na  | 2.535673| 3.0080560| 3.1468550| 3.0486510| 3.1293405| 6.009832|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |anyMissing | 1.005354| 1.008178| 1.011233| 1.017832| 1.026790| 0.8133177|
|3  |any_is.na  | 4.546441| 5.357031| 5.392865| 5.308742| 5.309465| 7.4251741|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597948 32.0    1168576  62.5  1168576  62.5
Vcells 6364705 48.6   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |anyNA      |  5.622769|  5.655104|  5.780775|  5.726802|  5.822575|  6.456590|
|1  |anyMissing |  5.635257|  5.676414|  5.787840|  5.744285|  5.820715|  6.396178|
|3  |any_is.na  | 27.839553| 28.024321| 28.868345| 29.206797| 29.399992| 31.593644|


|   |expr       |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |anyMissing | 1.002221| 1.003768| 1.001222| 1.003053| 0.9996806| 0.9906434|
|3  |any_is.na  | 4.951218| 4.955581| 4.993854| 5.100018| 5.0493111| 4.8932399|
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
Ncells   597969   32    1168576  62.5  1168576  62.5
Vcells 11920444   91   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.002597| 0.0026285| 0.0026875| 0.0026735| 0.002726| 0.003730|
|1  |anyMissing | 0.004224| 0.0043995| 0.0047120| 0.0045550| 0.004675| 0.020585|
|3  |any_is.na  | 0.005151| 0.0054425| 0.0056879| 0.0055690| 0.005679| 0.017227|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.626492| 1.673768| 1.753311| 1.703759| 1.714967| 5.518767|
|3  |any_is.na  | 1.983442| 2.070573| 2.116420| 2.083037| 2.083272| 4.618499|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597972   32    1168576  62.5  1168576  62.5
Vcells 11920719   91   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.025179| 0.0252225| 0.0254039| 0.0252805| 0.025364| 0.033760|
|1  |anyMissing | 0.029409| 0.0297495| 0.0302890| 0.0299050| 0.030302| 0.046057|
|3  |any_is.na  | 0.045486| 0.0458740| 0.0466895| 0.0461055| 0.046299| 0.076449|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.167997| 1.179483| 1.192297| 1.182928| 1.194685| 1.364248|
|3  |any_is.na  | 1.806505| 1.818773| 1.837884| 1.823757| 1.825382| 2.264485|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597984   32    1168576  62.5  1168576  62.5
Vcells 11921040   91   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |anyNA      | 0.250762| 0.2508085| 0.2541939| 0.250996| 0.2580710| 0.317976|
|1  |anyMissing | 0.280780| 0.2813300| 0.2856789| 0.282003| 0.2892625| 0.352245|
|3  |any_is.na  | 0.446996| 0.5210540| 0.5210973| 0.522857| 0.5359320| 0.607502|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.119707| 1.121692| 1.123862| 1.123536| 1.120864| 1.107772|
|3  |any_is.na  | 1.782551| 2.077497| 2.050000| 2.083129| 2.076684| 1.910528|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597996   32    1168576  62.5  1168576  62.5
Vcells 11921048   91   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 2.519100| 2.531922| 2.594677| 2.567655| 2.615693| 3.005903|
|1  |anyMissing | 2.811804| 2.826704| 2.893668| 2.867386| 2.914722| 3.171905|
|3  |any_is.na  | 4.940856| 4.981280| 5.255974| 5.078803| 5.159439| 8.897379|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.116194| 1.116426| 1.115232| 1.116733| 1.114321| 1.055225|
|3  |any_is.na  | 1.961358| 1.967390| 2.025675| 1.977993| 1.972494| 2.959969|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   598008   32    1168576  62.5  1168576  62.5
Vcells 11921424   91   21120684 161.2 46932326 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 25.29280| 25.50725| 25.95361| 25.61938| 26.07339| 28.59799|
|1  |anyMissing | 28.19264| 28.39500| 28.93217| 28.48743| 29.23406| 31.75947|
|3  |any_is.na  | 47.57462| 47.99742| 50.05618| 49.13532| 49.70260| 88.55099|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.114651| 1.113213| 1.114765| 1.111948| 1.121222| 1.110549|
|3  |any_is.na  | 1.880955| 1.881717| 1.928679| 1.917896| 1.906258| 3.096407|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000000,benchmark.png)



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
Total processing time was 19.36 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:04:35 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



