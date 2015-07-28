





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
Ncells  598557 32.0    1168576  62.5  1168576  62.5
Vcells 6366182 48.6   33000286 251.8 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.000675| 0.0006950| 0.0007688| 0.0007395| 0.000773| 0.003740|
|1  |anyMissing | 0.001977| 0.0021990| 0.0032459| 0.0023405| 0.002458| 0.091479|
|3  |any_is.na  | 0.003234| 0.0033605| 0.0036148| 0.0036095| 0.003736| 0.007762|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |anyMissing | 2.928889| 3.164029| 4.222021| 3.164976| 3.179819| 24.459626|
|3  |any_is.na  | 4.791111| 4.835252| 4.701925| 4.881001| 4.833118|  2.075401|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597553 32.0    1168576  62.5  1168576  62.5
Vcells 6363402 48.6   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.005701| 0.0057245| 0.0058968| 0.0057665| 0.0058280| 0.008618|
|1  |anyMissing | 0.007087| 0.0073525| 0.0078651| 0.0076045| 0.0078825| 0.023898|
|3  |any_is.na  | 0.025804| 0.0260955| 0.0263465| 0.0263300| 0.0265110| 0.028628|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.243115| 1.284392| 1.333792| 1.318737| 1.352522| 2.773033|
|3  |any_is.na  | 4.526224| 4.558564| 4.467936| 4.566028| 4.548902| 3.321884|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597565 32.0    1168576  62.5  1168576  62.5
Vcells 6363922 48.6   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.057510| 0.0575370| 0.0576953| 0.0576625| 0.057715| 0.061802|
|1  |anyMissing | 0.059520| 0.0602015| 0.0607844| 0.0604460| 0.061048| 0.074735|
|3  |any_is.na  | 0.259165| 0.2608255| 0.3228566| 0.3472965| 0.348879| 0.371473|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.034950| 1.046309| 1.053542| 1.048272| 1.057749| 1.209265|
|3  |any_is.na  | 4.506434| 4.533179| 5.595892| 6.022918| 6.044858| 6.010695|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597577 32.0    1168576  62.5  1168576  62.5
Vcells 6363930 48.6   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.557143| 0.5582395| 0.5851656| 0.5736475| 0.608238| 0.706661|
|1  |anyMissing | 0.560713| 0.5670700| 0.5909295| 0.5851635| 0.612023| 0.656778|
|3  |any_is.na  | 2.535263| 3.0834835| 3.2756017| 3.1029190| 3.215697| 7.678312|


|   |expr       |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |anyMissing | 1.006408| 1.015818| 1.009850| 1.020075| 1.006223|  0.9294103|
|3  |any_is.na  | 4.550471| 5.523585| 5.597735| 5.409104| 5.286906| 10.8656230|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597589 32.0    1168576  62.5  1168576  62.5
Vcells 6363938 48.6   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |anyNA      |  5.622823|  5.637223|  5.842758|  5.668667|  6.140381|  6.358541|
|1  |anyMissing |  5.647868|  5.661214|  5.850460|  5.691482|  6.111336|  6.489338|
|3  |any_is.na  | 27.696958| 27.814334| 28.986152| 29.179415| 29.387980| 32.626237|


|   |expr       |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |anyMissing | 1.004454| 1.004256| 1.001318| 1.004025| 0.9952699| 1.020570|
|3  |any_is.na  | 4.925810| 4.934049| 4.961039| 5.147491| 4.7860194| 5.131089|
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
Ncells   597610   32    1168576  62.5  1168576  62.5
Vcells 11919677   91   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.002597| 0.0026225| 0.0026898| 0.0026720| 0.0027170| 0.003854|
|1  |anyMissing | 0.004215| 0.0044365| 0.0048138| 0.0045475| 0.0047015| 0.020334|
|3  |any_is.na  | 0.005143| 0.0053480| 0.0056492| 0.0055260| 0.0057090| 0.014084|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.623027| 1.691706| 1.789626| 1.701909| 1.730401| 5.276077|
|3  |any_is.na  | 1.980362| 2.039276| 2.100214| 2.068114| 2.101215| 3.654385|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597613   32    1168576  62.5  1168576  62.5
Vcells 11919951   91   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.025182| 0.0252255| 0.0253129| 0.0252830| 0.0253305| 0.027720|
|1  |anyMissing | 0.029434| 0.0298125| 0.0305199| 0.0301000| 0.0303655| 0.046467|
|3  |any_is.na  | 0.045398| 0.0457370| 0.0462682| 0.0460115| 0.0462450| 0.057889|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.168851| 1.181840| 1.205709| 1.190523| 1.198772| 1.676299|
|3  |any_is.na  | 1.802796| 1.813126| 1.827854| 1.819859| 1.825665| 2.088348|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597625   32    1168576  62.5  1168576  62.5
Vcells 11920274   91   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.250765| 0.2508260| 0.2513590| 0.2509515| 0.2510255| 0.272804|
|1  |anyMissing | 0.280851| 0.2813195| 0.2827136| 0.2818685| 0.2823635| 0.311846|
|3  |any_is.na  | 0.446721| 0.5328575| 0.5170024| 0.5341890| 0.5357320| 0.559132|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.119977| 1.121572| 1.124740| 1.123199| 1.124840| 1.143114|
|3  |any_is.na  | 1.781433| 2.124411| 2.056829| 2.128654| 2.134174| 2.049574|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597637   32    1168576  62.5  1168576  62.5
Vcells 11920282   91   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 2.517205| 2.523817| 2.564379| 2.530883| 2.546131| 2.944615|
|1  |anyMissing | 2.811644| 2.821948| 2.873765| 2.826754| 2.841931| 3.215139|
|3  |any_is.na  | 5.013166| 5.049351| 5.339042| 5.061392| 5.295799| 9.076355|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.116971| 1.118127| 1.120648| 1.116904| 1.116176| 1.091871|
|3  |any_is.na  | 1.991561| 2.000680| 2.082002| 1.999852| 2.079939| 3.082357|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597649   32    1168576  62.5  1168576  62.5
Vcells 11920657   91   21120182 161.2 46931553 358.1
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 25.18769| 25.22407| 25.81185| 25.27832| 26.05361| 28.35145|
|1  |anyMissing | 28.01458| 28.05397| 28.75068| 28.11371| 28.88737| 31.56834|
|3  |any_is.na  | 47.24804| 47.34042| 49.56277| 48.71633| 49.16463| 88.22534|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.112233| 1.112190| 1.113856| 1.112167| 1.108766| 1.113465|
|3  |any_is.na  | 1.875838| 1.876795| 1.920156| 1.927198| 1.887056| 3.111845|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000000,benchmark.png)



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
Total processing time was 19.31 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:35:14 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



