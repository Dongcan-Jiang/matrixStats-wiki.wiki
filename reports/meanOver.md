





[matrixStats]: Benchmark report

---------------------------------------



# meanOver() benchmarks

This report benchmark the performance of meanOver() against alternative methods.

## Alternative methods

* mean() + [()
* mean.default() + [() - avoids method dispatching

as below

```r
> meanOver_R_v1 <- function(x, na.rm = FALSE, idxs) {
+     mean(x[idxs], na.rm = na.rm)
+ }
```
and
```r
> meanOver_R_v2 <- function(x, na.rm = FALSE, idxs) {
+     mean.default(x[idxs], na.rm = na.rm)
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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1752830 93.7    2637877 140.9  2637877 140.9
Vcells 7221772 55.1   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|4  |mean.default       | 0.004235| 0.004621| 0.0050015| 0.0050050| 0.005390| 0.008469|   100|a   |
|1  |meanOver           | 0.005775| 0.006545| 0.0098095| 0.0069300| 0.007315| 0.288717|   100|ab  |
|2  |meanOver_no_refine | 0.005775| 0.006545| 0.0069647| 0.0069300| 0.007315| 0.010010|   100|a   |
|3  |mean               | 0.011549| 0.013089| 0.0143713| 0.0138595| 0.014629| 0.060824|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 1.363636| 1.416360| 1.961308| 1.384615| 1.357143| 34.091038|   100|ab  |
|2  |meanOver_no_refine | 1.363636| 1.416360| 1.392520| 1.384615| 1.357143|  1.181958|   100|a   |
|3  |mean               | 2.727037| 2.832504| 2.873377| 2.769131| 2.714100|  7.181958|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753090 93.7    2637877 140.9  2637877 140.9
Vcells 7223573 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 0.002696| 0.0046205| 0.0070841| 0.0057750| 0.0067380| 0.131655|   100|a   |
|2  |meanOver_no_refine | 0.002695| 0.0046200| 0.0057214| 0.0057755| 0.0067380| 0.012320|   100|a   |
|4  |mean.default+[()   | 0.005390| 0.0080850| 0.0095670| 0.0096245| 0.0103940| 0.067753|   100|a   |
|3  |mean+[()           | 0.011935| 0.0173240| 0.0212658| 0.0200180| 0.0219435| 0.156677|   100| b  |


|   |expr               |       min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 0.9996291| 0.9998918| 0.8076303| 1.000087| 1.000000| 0.0935779|   100|a   |
|4  |mean.default+[()   | 1.9992582| 1.7498106| 1.3504924| 1.666580| 1.542594| 0.5146253|   100|a   |
|3  |mean+[()           | 4.4269288| 3.7493778| 3.0018944| 3.466320| 3.256679| 1.1900573|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753105 93.7    2637877 140.9  2637877 140.9
Vcells 7224201 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |meanOver           | 0.003081| 0.003850| 0.0044434| 0.004235| 0.004620| 0.025023|   100|a   |
|2  |meanOver_no_refine | 0.003080| 0.003466| 0.0040930| 0.004235| 0.004620| 0.005391|   100|a   |
|4  |mean.default+[()   | 0.006160| 0.007315| 0.0081966| 0.007700| 0.008085| 0.063134|   100| b  |
|3  |mean+[()           | 0.012705| 0.014244| 0.0151681| 0.014629| 0.015207| 0.056589|   100|  c |


|   |expr               |       min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 0.9996754| 0.9002597| 0.9211541| 1.000000| 1.000000| 0.2154418|   100|a   |
|4  |mean.default+[()   | 1.9993509| 1.9000000| 1.8446893| 1.818182| 1.750000| 2.5230388|   100| b  |
|3  |mean+[()           | 4.1236611| 3.6997403| 3.4136699| 3.454309| 3.291558| 2.2614794|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753117 93.7    2637877 140.9  2637877 140.9
Vcells 7224409 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.006160| 0.008085| 0.0089473| 0.008470| 0.0094320| 0.031952|   100|a   |
|1  |meanOver           | 0.005776| 0.008470| 0.0089511| 0.008855| 0.0096250| 0.011549|   100|a   |
|4  |mean.default+[()   | 0.013859| 0.017709| 0.0190101| 0.018479| 0.0192490| 0.076992|   100| b  |
|3  |mean+[()           | 0.026563| 0.028295| 0.0300466| 0.028873| 0.0300275| 0.075067|   100|  c |


|   |expr               |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |meanOver           | 0.9376623| 1.047619| 1.000427| 1.045454| 1.020462| 0.3614484|   100|a   |
|4  |mean.default+[()   | 2.2498377| 2.190352| 2.124672| 2.181700| 2.040818| 2.4096144|   100| b  |
|3  |mean+[()           | 4.3121753| 3.499691| 3.358169| 3.408855| 3.183577| 2.3493678|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753064 93.7    2637877 140.9  2637877 140.9
Vcells 7224452 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|4  |mean.default       | 0.011164| 0.0119350| 0.0169005| 0.0157840| 0.022328| 0.023869|   100|a   |
|1  |meanOver           | 0.015015| 0.0165540| 0.0221127| 0.0204040| 0.025793| 0.051585|   100| b  |
|2  |meanOver_no_refine | 0.015014| 0.0173235| 0.0222204| 0.0207880| 0.025792| 0.043116|   100| b  |
|3  |mean               | 0.016554| 0.0192490| 0.0275791| 0.0263705| 0.031952| 0.124726|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |meanOver           | 1.344948| 1.387013| 1.308407| 1.292701| 1.155186| 2.161171|   100| b  |
|2  |meanOver_no_refine | 1.344858| 1.451487| 1.314781| 1.317030| 1.155142| 1.806360|   100| b  |
|3  |mean               | 1.482802| 1.612819| 1.631853| 1.670711| 1.431028| 5.225439|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753141 93.7    2637877 140.9  2637877 140.9
Vcells 7225536 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 0.008470| 0.0123190| 0.0186674| 0.013475| 0.0153990| 0.463100|   100|a   |
|2  |meanOver_no_refine | 0.010010| 0.0127040| 0.0143328| 0.014244| 0.0153990| 0.036186|   100|a   |
|4  |mean.default+[()   | 0.026563| 0.0304125| 0.0372991| 0.031952| 0.0334910| 0.521998|   100| b  |
|3  |mean+[()           | 0.039651| 0.0458100| 0.0485744| 0.046966| 0.0481205| 0.152827|   100| b  |


|   |expr               |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 1.181818| 1.031252| 0.7677961| 1.057069| 1.000000| 0.0781386|   100|a   |
|4  |mean.default+[()   | 3.136128| 2.468748| 1.9980897| 2.371206| 2.174882| 1.1271820|   100| b  |
|3  |mean+[()           | 4.681346| 3.718646| 2.6020992| 3.485417| 3.124911| 0.3300086|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753153 93.7    2637877 140.9  2637877 140.9
Vcells 7226927 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 0.010010| 0.0157840| 0.0187328| 0.0192480| 0.0207885| 0.075837|   100|a   |
|2  |meanOver_no_refine | 0.010394| 0.0163615| 0.0185942| 0.0192490| 0.0205960| 0.033877|   100|a   |
|4  |mean.default+[()   | 0.032722| 0.0542795| 0.0556576| 0.0604385| 0.0619790| 0.109328|   100| b  |
|3  |mean+[()           | 0.040421| 0.0675605| 0.0676951| 0.0717950| 0.0754510| 0.100859|   100|  c |


|   |expr               |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 1.038362| 1.036588| 0.9926028| 1.000052| 0.9907401| 0.4467081|   100|a   |
|4  |mean.default+[()   | 3.268931| 3.438894| 2.9711340| 3.139989| 2.9814080| 1.4416182|   100| b  |
|3  |mean+[()           | 4.038062| 4.280316| 3.6137222| 3.729998| 3.6294586| 1.3299445|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753165 93.7    2637877 140.9  2637877 140.9
Vcells 7229333 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.024254| 0.0307970| 0.0337344| 0.031760| 0.0327220| 0.230589|   100|a   |
|1  |meanOver           | 0.023098| 0.0307980| 0.0328414| 0.032337| 0.0346465| 0.065443|   100|a   |
|4  |mean.default+[()   | 0.083536| 0.0946995| 0.0995808| 0.098742| 0.1010510| 0.155137|   100| b  |
|3  |mean+[()           | 0.100089| 0.1133700| 0.1190326| 0.115487| 0.1214535| 0.236748|   100|  c |


|   |expr               |       min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |meanOver           | 0.9523378| 1.000033| 0.9735291| 1.018167| 1.058814| 0.2838080|   100|a   |
|4  |mean.default+[()   | 3.4442154| 3.074959| 2.9519040| 3.109005| 3.088167| 0.6727858|   100| b  |
|3  |mean+[()           | 4.1267008| 3.681203| 3.5285182| 3.636241| 3.711677| 1.0267099|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753112 93.7    2637877 140.9  2637877 140.9
Vcells 7229339 55.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|4  |mean.default       | 0.102783| 0.1056705| 0.1664665| 0.1922855| 0.1947880| 0.225199|   100|a   |
|2  |meanOver_no_refine | 0.135890| 0.1418565| 0.1901682| 0.2046045| 0.2103785| 0.301804|   100| b  |
|3  |mean               | 0.111252| 0.1141400| 0.1778920| 0.2051810| 0.2113405| 0.255610|   100|ab  |
|1  |meanOver           | 0.135889| 0.1391615| 0.1914154| 0.2061440| 0.2121110| 0.252146|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|2  |meanOver_no_refine | 1.322106| 1.342442| 1.142381| 1.064066| 1.080038| 1.340166|   100| b  |
|3  |mean               | 1.082397| 1.080150| 1.068635| 1.067064| 1.084977| 1.135041|   100|ab  |
|1  |meanOver           | 1.322096| 1.316938| 1.149873| 1.072072| 1.088933| 1.119659|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753189 93.7    2637877 140.9  2637877 140.9
Vcells 7235823 55.3   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 0.041191| 0.045425| 0.0612702| 0.0538945| 0.0793015| 0.097009|   100|a   |
|2  |meanOver_no_refine | 0.040036| 0.045041| 0.0623134| 0.0579365| 0.0816110| 0.108173|   100|a   |
|4  |mean.default+[()   | 0.147053| 0.150518| 0.2063208| 0.1666860| 0.2787070| 0.302959|   100| b  |
|3  |mean+[()           | 0.158602| 0.164761| 0.2271700| 0.2078760| 0.2950680| 0.336066|   100|  c |


|   |expr               |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|2  |meanOver_no_refine | 0.9719599| 0.9915465| 1.017027| 1.074998| 1.029123| 1.115082|   100|a   |
|4  |mean.default+[()   | 3.5700274| 3.3135498| 3.367394| 3.092820| 3.514524| 3.122999|   100| b  |
|3  |mean+[()           | 3.8504042| 3.6270996| 3.707676| 3.857091| 3.720838| 3.464276|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753201 93.7    2637877 140.9  2637877 140.9
Vcells 7246398 55.3   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 0.078532| 0.1262650| 0.1348464| 0.1314630| 0.1547520| 0.177080|   100|a   |
|2  |meanOver_no_refine | 0.075452| 0.1226085| 0.1347925| 0.1355050| 0.1551375| 0.176310|   100|a   |
|4  |mean.default+[()   | 0.289101| 0.4863905| 0.5081978| 0.5179565| 0.5622260| 0.695612|   100| b  |
|3  |mean+[()           | 0.299880| 0.4881225| 0.5233226| 0.5581840| 0.5991815| 0.773373|   100| b  |


|   |expr               |       min|        lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 0.9607803| 0.9710411| 0.9996006| 1.030746| 1.002491| 0.9956517|   100|a   |
|4  |mean.default+[()   | 3.6813146| 3.8521403| 3.7687170| 3.939941| 3.633077| 3.9282358|   100| b  |
|3  |mean+[()           | 3.8185708| 3.8658575| 3.8808802| 4.245940| 3.871882| 4.3673650|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753213 93.7    2637877 140.9  2637877 140.9
Vcells 7266406 55.5   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 0.145128| 0.2109560| 0.2437152| 0.2440620| 0.2740880|  0.345305|   100|a   |
|1  |meanOver           | 0.145898| 0.2248140| 0.2554255| 0.2454095| 0.2742805|  0.944678|   100|a   |
|4  |mean.default+[()   | 0.600529| 0.9333215| 1.0938434| 1.0613190| 1.1221415| 10.859549|   100| b  |
|3  |mean+[()           | 0.624781| 1.0012660| 1.0733563| 1.1027015| 1.1900855|  1.795811|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 1.005306| 1.065691| 1.048049| 1.005521| 1.000702|  2.735778|   100|a   |
|4  |mean.default+[()   | 4.137926| 4.424247| 4.488204| 4.348563| 4.094092| 31.449151|   100| b  |
|3  |mean+[()           | 4.305034| 4.746326| 4.404142| 4.518120| 4.341983|  5.200652|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753160 93.7    2637877 140.9  2637877 140.9
Vcells 7266615 55.5   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|4  |mean.default       | 1.185658| 1.252833| 1.794055| 1.873186| 2.075865| 5.258085|   100|a   |
|3  |mean               | 1.247251| 1.315389| 1.828100| 1.976161| 2.146503| 2.595360|   100|a   |
|2  |meanOver_no_refine | 1.520184| 1.561374| 2.031379| 2.166521| 2.272576| 3.056150|   100| b  |
|1  |meanOver           | 1.519414| 1.575425| 2.033208| 2.178647| 2.277966| 2.846349|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|3  |mean               | 1.051948| 1.049931| 1.018977| 1.054974| 1.034028| 0.4935942|   100|a   |
|2  |meanOver_no_refine | 1.282144| 1.246275| 1.132284| 1.156597| 1.094761| 0.5812287|   100| b  |
|1  |meanOver           | 1.281494| 1.257490| 1.133303| 1.163071| 1.097357| 0.5413281|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753237 93.7    2637877 140.9  2637877 140.9
Vcells 7327099 56.0   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 0.830346| 0.9271625| 1.059767| 1.056892| 1.150243|  1.614882|   100|a   |
|2  |meanOver_no_refine | 0.836505| 0.9723945| 1.077506| 1.076332| 1.142929|  1.653378|   100|a   |
|4  |mean.default+[()   | 2.000606| 2.5553245| 3.038730| 2.974154| 3.296746| 12.684616|   100| b  |
|3  |mean+[()           | 2.057194| 2.5888155| 3.103226| 3.033245| 3.438986| 13.001432|   100| b  |


|   |expr               |      min|       lq|     mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|1  |meanOver           | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|2  |meanOver_no_refine | 1.007417| 1.048785| 1.016738| 1.018394| 0.9936413| 1.023838|   100|a   |
|4  |mean.default+[()   | 2.409364| 2.756070| 2.867356| 2.814058| 2.8661300| 7.854825|   100| b  |
|3  |mean+[()           | 2.477514| 2.792192| 2.928214| 2.869968| 2.9897913| 8.051011|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753249 93.7    2637877 140.9  2637877 140.9
Vcells 7427107 56.7   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.082491| 1.183348| 1.467372| 1.508635| 1.739030|  2.374011|   100|a   |
|1  |meanOver           | 1.095580| 1.202212| 1.508674| 1.541549| 1.738452|  2.095304|   100|a   |
|4  |mean.default+[()   | 3.506931| 3.808927| 5.462438| 5.581639| 6.352510| 15.019745|   100| b  |
|3  |mean+[()           | 3.586231| 4.381738| 5.710248| 5.694046| 6.299963| 15.802357|   100| b  |


|   |expr               |      min|       lq|     mean|   median|        uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|1  |meanOver           | 1.012092| 1.015941| 1.028147| 1.021817| 0.9996679| 0.8826008|   100|a   |
|4  |mean.default+[()   | 3.239686| 3.218770| 3.722600| 3.699794| 3.6529050| 6.3267377|   100| b  |
|3  |mean+[()           | 3.312943| 3.702830| 3.891480| 3.774303| 3.6226890| 6.6563959|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753261 93.7    2637877 140.9  2637877 140.9
Vcells 7627967 58.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:------------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|meanOver           | 1.768864| 1.855863|  2.445201|  2.525683|  2.801310|  3.563519|   100|a   |
|meanOver_no_refine | 1.762704| 2.011770|  2.468340|  2.571686|  2.709691|  3.440719|   100|a   |
|mean+[()           | 6.897219| 9.025821| 10.809155| 10.695367| 11.782284| 23.275850|   100| b  |
|mean.default+[()   | 6.847175| 9.998984| 11.732836| 11.018534| 12.702516| 22.315391|   100|  c |


|expr               |       min|       lq|     mean|   median|        uq|       max| neval|cld |
|:------------------|---------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|meanOver_no_refine | 0.9965175| 1.084008| 1.009463| 1.018214| 0.9672942| 0.9655397|   100|a   |
|mean+[()           | 3.8992365| 4.863409| 4.420559| 4.234643| 4.2059908| 6.5317036|   100| b  |
|mean.default+[()   | 3.8709449| 5.387781| 4.798312| 4.362596| 4.5344912| 6.2621782|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753208 93.7    2637877 140.9  2637877 140.9
Vcells 7627499 58.2   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |mean               | 11.76650| 12.04848| 14.41893| 13.75652| 16.23139| 20.58772|   100|a   |
|4  |mean.default       | 11.76342| 11.94396| 14.70928| 14.43019| 16.57400| 22.29691|   100|a   |
|1  |meanOver           | 14.69677| 14.98433| 17.04610| 16.59363| 18.70876| 22.47823|   100| b  |
|2  |meanOver_no_refine | 14.75798| 15.51826| 17.46495| 17.38413| 18.97495| 23.08414|   100| b  |


|   |expr               |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |mean               | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|4  |mean.default       | 0.9997383| 0.9913255| 1.020136| 1.048971| 1.021108| 1.083020|   100|a   |
|1  |meanOver           | 1.2490349| 1.2436698| 1.182202| 1.206238| 1.152628| 1.091827|   100| b  |
|2  |meanOver_no_refine | 1.2542368| 1.2879850| 1.211251| 1.263701| 1.169028| 1.121258|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753285 93.7    2637877 140.9  2637877 140.9
Vcells 8227983 62.8   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           |  8.611803| 10.32889| 11.35010| 10.86494| 11.64331|  32.18137|   100|a   |
|2  |meanOver_no_refine |  8.362353| 10.21206| 11.68856| 11.10399| 11.99728|  42.32375|   100|a   |
|4  |mean.default+[()   | 21.572045| 32.87833| 40.59105| 37.06567| 40.86401| 332.07312|   100| b  |
|3  |mean+[()           | 24.929997| 34.01606| 39.24500| 38.09542| 44.29452|  81.83541|   100| b  |


|   |expr               |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|2  |meanOver_no_refine | 0.9710339| 0.9886887| 1.029820| 1.022003| 1.030401|  1.315163|   100|a   |
|4  |mean.default+[()   | 2.5049394| 3.1831428| 3.576272| 3.411494| 3.509654| 10.318799|   100| b  |
|3  |mean+[()           | 2.8948638| 3.2932932| 3.457679| 3.506271| 3.804288|  2.542944|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753297 93.7    2637877 140.9  2637877 140.9
Vcells 9228968 70.5   20934734 159.8 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 10.58816| 12.00941| 13.92006| 14.11568| 15.01878|  22.75000|   100|a   |
|1  |meanOver           | 10.66399| 13.23375| 14.61025| 14.54779| 15.54925|  24.97812|   100|a   |
|3  |mean+[()           | 38.49924| 47.71388| 72.90174| 54.76738| 63.34608| 391.57544|   100| b  |
|4  |mean.default+[()   | 38.13815| 51.69738| 73.34065| 57.79120| 65.51953| 396.85046|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 1.007162| 1.101949| 1.049583| 1.030612| 1.035320|  1.097939|   100|a   |
|3  |mean+[()           | 3.636066| 3.973042| 5.237171| 3.879897| 4.217790| 17.212105|   100| b  |
|4  |mean.default+[()   | 3.601963| 4.304741| 5.268702| 4.094113| 4.362506| 17.443974|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753300 93.7    2637877 140.9  2637877 140.9
Vcells 11228961 85.7   25201680 192.3 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:------------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|meanOver           | 17.27904| 20.15349|  22.61631|  22.36620|  24.39241|  39.57095|   100|a   |
|meanOver_no_refine | 16.66773| 19.90019|  23.29011|  22.69919|  26.03558|  40.05175|   100|a   |
|mean+[()           | 81.51975| 99.98791| 131.43035| 112.06334| 125.16813| 426.82412|   100| b  |
|mean.default+[()   | 78.69342| 99.53232| 140.27799| 113.59026| 126.25928| 476.95051|   100| b  |


|expr               |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|meanOver_no_refine | 0.9646215| 0.9874315| 1.029792| 1.014888| 1.067364|  1.01215|   100|a   |
|mean+[()           | 4.7178407| 4.9613201| 5.811307| 5.010387| 5.131438| 10.78630|   100| b  |
|mean.default+[()   | 4.5542707| 4.9387140| 6.202514| 5.078656| 5.176171| 12.05305|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.8,benchmark.png)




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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753257  93.7    2637877 140.9  2637877 140.9
Vcells 16784016 128.1   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|4  |mean.default       | 0.003465| 0.0050060| 0.0053249| 0.005391| 0.0057755| 0.009240|   100|a   |
|2  |meanOver_no_refine | 0.003080| 0.0053900| 0.0057906| 0.005776| 0.0065450| 0.008470|   100|a   |
|1  |meanOver           | 0.004236| 0.0069300| 0.0077462| 0.007700| 0.0080850| 0.055049|   100| b  |
|3  |mean               | 0.008470| 0.0127045| 0.0142019| 0.013860| 0.0153990| 0.060824|   100|  c |


|   |expr               |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|4  |mean.default       | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |meanOver_no_refine | 0.8888889| 1.076708| 1.087457| 1.071415| 1.133235| 0.9166667|   100|a   |
|1  |meanOver           | 1.2225108| 1.384339| 1.454715| 1.428306| 1.399879| 5.9576840|   100| b  |
|3  |mean               | 2.4444444| 2.537855| 2.667067| 2.570952| 2.666263| 6.5826840|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753334 93.7    2637877 140.9  2637877 140.9
Vcells 12785777 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.005005| 0.005776| 0.0079772| 0.0065450| 0.0077005| 0.045426|   100|a   |
|1  |meanOver           | 0.004620| 0.006160| 0.0079155| 0.0069300| 0.0080850| 0.061208|   100|a   |
|4  |mean.default+[()   | 0.008470| 0.010010| 0.0122887| 0.0107795| 0.0115500| 0.055435|   100|a   |
|3  |mean+[()           | 0.018863| 0.020403| 0.0519351| 0.0215590| 0.0242535| 2.853278|   100|a   |


|   |expr               |       min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 0.9230769| 1.066482| 0.9922642| 1.058823| 1.049932|  1.347422|   100|a   |
|4  |mean.default+[()   | 1.6923077| 1.733033| 1.5404752| 1.646982| 1.499903|  1.220336|   100|a   |
|3  |mean+[()           | 3.7688312| 3.532375| 6.5104059| 3.293965| 3.149601| 62.811562|   100|a   |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753346 93.7    2637877 140.9  2637877 140.9
Vcells 12785885 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.005390| 0.006161| 0.0074383| 0.0069300| 0.007700| 0.044271|   100|a   |
|1  |meanOver           | 0.006160| 0.007315| 0.0088279| 0.0080850| 0.008855| 0.064288|   100|a   |
|4  |mean.default+[()   | 0.011165| 0.012705| 0.0158265| 0.0134740| 0.013860| 0.227124|   100| b  |
|3  |mean+[()           | 0.021174| 0.023099| 0.0263318| 0.0240605| 0.024638| 0.191708|   100|  c |


|   |expr               |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |meanOver           | 1.142857| 1.187307| 1.186829| 1.166667| 1.15000| 1.452147|   100|a   |
|4  |mean.default+[()   | 2.071429| 2.062165| 2.127710| 1.944300| 1.80000| 5.130311|   100| b  |
|3  |mean+[()           | 3.928386| 3.749229| 3.540044| 3.471934| 3.19974| 4.330329|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753358 93.7    2637877 140.9  2637877 140.9
Vcells 12786093 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.005776| 0.008085| 0.0103292| 0.0090470| 0.010972| 0.064288|   100|a   |
|1  |meanOver           | 0.006930| 0.009625| 0.0123040| 0.0107800| 0.012320| 0.071603|   100|a   |
|4  |mean.default+[()   | 0.015014| 0.018479| 0.0204728| 0.0204040| 0.021558| 0.053125|   100| b  |
|3  |mean+[()           | 0.026948| 0.031183| 0.0359904| 0.0342615| 0.036572| 0.108943|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |meanOver           | 1.199792| 1.190476| 1.191190| 1.191555| 1.122858| 1.1137848|   100|a   |
|4  |mean.default+[()   | 2.599377| 2.285591| 1.982034| 2.255333| 1.964819| 0.8263595|   100| b  |
|3  |mean+[()           | 4.665513| 3.856895| 3.484328| 3.787056| 3.333212| 1.6946086|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753305 93.7    2637877 140.9  2637877 140.9
Vcells 12785625 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.016939| 0.018479| 0.0218317| 0.019633| 0.0225205| 0.085845|   100|a   |
|4  |mean.default       | 0.024253| 0.027332| 0.0293152| 0.027718| 0.0311830| 0.043116|   100| b  |
|1  |meanOver           | 0.030412| 0.033107| 0.0393163| 0.034262| 0.0361860| 0.234438|   100|  c |
|3  |mean               | 0.036571| 0.038111| 0.0412257| 0.039651| 0.0417685| 0.091235|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|4  |mean.default       | 1.431785| 1.479084| 1.342780| 1.411807| 1.384650| 0.5022541|   100| b  |
|1  |meanOver           | 1.795383| 1.791601| 1.800883| 1.745123| 1.606803| 2.7309453|   100|  c |
|3  |mean               | 2.158982| 2.062395| 1.888342| 2.019610| 1.854688| 1.0627876|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753382 93.7    2637877 140.9  2637877 140.9
Vcells 12788120 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 0.005390| 0.006160| 0.0070225| 0.006545| 0.0080850| 0.010395|   100|a    |
|1  |meanOver           | 0.007700| 0.008855| 0.0102061| 0.009625| 0.0103950| 0.071217|   100| b   |
|4  |mean.default+[()   | 0.020788| 0.021943| 0.0229095| 0.022328| 0.0230985| 0.046195|   100|  c  |
|3  |mean+[()           | 0.029258| 0.030797| 0.0319598| 0.031567| 0.0323370| 0.077762|   100|   d |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a    |
|1  |meanOver           | 1.428571| 1.437500| 1.453355| 1.470588| 1.285714| 6.851082|   100| b   |
|4  |mean.default+[()   | 3.856772| 3.562175| 3.262319| 3.411459| 2.856957| 4.443963|   100|  c  |
|3  |mean+[()           | 5.428200| 4.999513| 4.551073| 4.823071| 3.999629| 7.480712|   100|   d |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753394 93.7    2637877 140.9  2637877 140.9
Vcells 12789128 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 0.008854| 0.009625| 0.0108643| 0.010780| 0.0119345| 0.014629|   100|a    |
|1  |meanOver           | 0.013089| 0.015014| 0.0162498| 0.015784| 0.0169390| 0.035032|   100| b   |
|4  |mean.default+[()   | 0.036572| 0.038881| 0.0397590| 0.039651| 0.0404210| 0.046195|   100|  c  |
|3  |mean+[()           | 0.045811| 0.048505| 0.0509496| 0.049660| 0.0510070| 0.163221|   100|   d |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a    |
|1  |meanOver           | 1.478315| 1.559896| 1.495707| 1.464193| 1.419331|  2.394696|   100| b   |
|4  |mean.default+[()   | 4.130562| 4.039584| 3.659597| 3.678200| 3.386903|  3.157769|   100|  c  |
|3  |mean+[()           | 5.174046| 5.039480| 4.689629| 4.606679| 4.273912| 11.157359|   100|   d |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753406 93.7    2637877 140.9  2637877 140.9
Vcells 12791136 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 0.015784| 0.018286| 0.0242146| 0.0188640| 0.030797| 0.104708|   100|a    |
|1  |meanOver           | 0.023483| 0.026948| 0.0350779| 0.0292570| 0.046003| 0.060823|   100| b   |
|4  |mean.default+[()   | 0.069293| 0.071410| 0.0889060| 0.0731420| 0.103938| 0.244062|   100|  c  |
|3  |mean+[()           | 0.078916| 0.081227| 0.1016134| 0.0837285| 0.129730| 0.188243|   100|   d |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a    |
|1  |meanOver           | 1.487772| 1.473696| 1.448630| 1.550944| 1.493749| 0.5808821|   100| b   |
|4  |mean.default+[()   | 4.390079| 3.905173| 3.671593| 3.877333| 3.374939| 2.3308821|   100|  c  |
|3  |mean+[()           | 4.999747| 4.442032| 4.196374| 4.438534| 4.212423| 1.7977900|   100|   d |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753353 93.7    2637877 140.9  2637877 140.9
Vcells 12790668 97.6   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.102398| 0.102784| 0.1134083| 0.103554| 0.1052865| 0.192863|   100|a   |
|4  |mean.default       | 0.199407| 0.199984| 0.2092310| 0.200177| 0.2017165| 0.276013|   100| b  |
|1  |meanOver           | 0.201331| 0.201717| 0.2265925| 0.202872| 0.2057590| 0.358393|   100|  c |
|3  |mean               | 0.208261| 0.209416| 0.2241712| 0.210186| 0.2161525| 0.352619|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|4  |mean.default       | 1.947372| 1.945672| 1.844936| 1.933069| 1.915882| 1.431135|   100| b  |
|1  |meanOver           | 1.966161| 1.962533| 1.998024| 1.959094| 1.954277| 1.858278|   100|  c |
|3  |mean               | 2.033839| 2.037438| 1.976674| 2.029724| 2.052993| 1.828339|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753430 93.7    2637877 140.9  2637877 140.9
Vcells 12797152 97.7   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 0.041576| 0.0423460| 0.0456872| 0.0435010| 0.0454250| 0.181700|   100|a    |
|1  |meanOver           | 0.073912| 0.0750670| 0.0776346| 0.0758370| 0.0773760| 0.117412|   100| b   |
|4  |mean.default+[()   | 0.175540| 0.1820845| 0.1908841| 0.1851635| 0.1886285| 0.326442|   100|  c  |
|3  |mean+[()           | 0.186318| 0.1938255| 0.2023789| 0.1963280| 0.1995995| 0.379566|   100|   d |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a    |
|1  |meanOver           | 1.777756| 1.772706| 1.699262| 1.743339| 1.703379| 0.646186|   100| b   |
|4  |mean.default+[()   | 4.222147| 4.299922| 4.178062| 4.256534| 4.152526| 1.796599|   100|  c  |
|3  |mean+[()           | 4.481383| 4.577186| 4.429659| 4.513184| 4.394045| 2.088971|   100|   d |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753442 93.7    2637877 140.9  2637877 140.9
Vcells 12808853 97.8   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 0.070833| 0.0731420| 0.0949651| 0.0771840| 0.1214540| 0.169380|   100|a   |
|1  |meanOver           | 0.118182| 0.1278055| 0.1698234| 0.1378150| 0.2159600| 0.279863|   100| b  |
|4  |mean.default+[()   | 0.337220| 0.4267225| 0.4894274| 0.4717615| 0.5714645| 0.697153|   100|  c |
|3  |mean+[()           | 0.346844| 0.4355765| 0.4956676| 0.4729165| 0.5862860| 0.720250|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |meanOver           | 1.668460| 1.747361| 1.788271| 1.785538| 1.778122| 1.652279|   100| b  |
|4  |mean.default+[()   | 4.760775| 5.834165| 5.153759| 6.112167| 4.705193| 4.115911|   100|  c |
|3  |mean+[()           | 4.896644| 5.955217| 5.219469| 6.127131| 4.827227| 4.252273|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753454 93.7    2637877 140.9  2637877 140.9
Vcells 12828861 97.9   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 0.136659| 0.1381995| 0.1701044| 0.1534050| 0.1740000|  0.316048|   100|a   |
|1  |meanOver           | 0.217115| 0.2429070| 0.3004728| 0.2606140| 0.3247095|  0.637485|   100|a   |
|4  |mean.default+[()   | 0.692148| 0.7123575| 0.9793774| 0.7356475| 0.9575740| 13.534208|   100| b  |
|3  |mean+[()           | 0.694073| 0.7473885| 0.9222080| 0.8776960| 0.9731640|  1.565994|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 1.588736| 1.757655| 1.766403| 1.698862| 1.866147|  2.017051|   100|a   |
|4  |mean.default+[()   | 5.064782| 5.154559| 5.757509| 4.795460| 5.503299| 42.823267|   100| b  |
|3  |mean+[()           | 5.078868| 5.408041| 5.421425| 5.721430| 5.592897|  4.954925|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753401 93.7    2637877 140.9  2637877 140.9
Vcells 12828393 97.9   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.287672| 1.313463| 1.456635| 1.389492| 1.510944| 2.236583|   100|a   |
|4  |mean.default       | 2.472945| 2.583426| 2.758218| 2.692368| 2.862325| 3.631656|   100| b  |
|3  |mean               | 2.514134| 2.573033| 2.799201| 2.711038| 2.932195| 4.833482|   100| b  |
|1  |meanOver           | 2.544931| 2.605368| 2.824211| 2.775711| 2.944320| 4.084746|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|4  |mean.default       | 1.920477| 1.966881| 1.893554| 1.937663| 1.894394| 1.623752|   100| b  |
|3  |mean               | 1.952465| 1.958968| 1.921689| 1.951100| 1.940637| 2.161101|   100| b  |
|1  |meanOver           | 1.976381| 1.983586| 1.938859| 1.997644| 1.948662| 1.826333|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753478 93.7    2637877 140.9  2637877 140.9
Vcells 12888877 98.4   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.228774| 1.249176| 1.322456| 1.265152| 1.341373|  2.118787|   100|a   |
|1  |meanOver           | 2.386330| 2.416741| 2.588307| 2.487766| 2.633278|  3.994667|   100| b  |
|3  |mean+[()           | 2.750497| 2.910830| 3.215574| 3.214751| 3.443414|  4.588266|   100|  c |
|4  |mean.default+[()   | 2.706227| 2.879263| 3.589030| 3.245739| 3.471129| 16.881767|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |meanOver           | 1.942041| 1.934667| 1.957197| 1.966376| 1.963121| 1.885356|   100| b  |
|3  |mean+[()           | 2.238408| 2.330199| 2.431517| 2.540999| 2.567081| 2.165516|   100|  c |
|4  |mean.default+[()   | 2.202380| 2.304929| 2.713912| 2.565492| 2.587744| 7.967657|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753490 93.7    2637877 140.9  2637877 140.9
Vcells 12988885 99.1   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.455126| 1.496317| 1.677149| 1.589475| 1.836231|  2.445613|   100|a   |
|1  |meanOver           | 2.826717| 2.922763| 3.183896| 3.072703| 3.438409|  4.668721|   100| b  |
|4  |mean.default+[()   | 4.583262| 5.147219| 6.545771| 5.820695| 6.934752| 18.881602|   100|  c |
|3  |mean+[()           | 4.606744| 5.213046| 6.408408| 5.891912| 6.780578| 18.697979|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |meanOver           | 1.942593| 1.953305| 1.898399| 1.933156| 1.872537| 1.909019|   100| b  |
|4  |mean.default+[()   | 3.149735| 3.439927| 3.902917| 3.662024| 3.776624| 7.720601|   100|  c |
|3  |mean+[()           | 3.165873| 3.483919| 3.821014| 3.706829| 3.692662| 7.645518|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753502  93.7    2637877 140.9  2637877 140.9
Vcells 13188893 100.7   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.885120|  2.020624|  2.551510|  2.604021|  3.023620|  4.159043|   100|a   |
|1  |meanOver           | 3.542731|  3.704604|  4.472907|  4.157888|  5.320832|  6.745547|   100| b  |
|4  |mean.default+[()   | 8.737299| 10.752532| 12.892386| 11.814619| 14.420756| 26.311597|   100|  c |
|3  |mean+[()           | 8.718821| 10.683433| 13.672749| 12.256355| 15.613729| 26.912509|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |meanOver           | 1.879313| 1.833396| 1.753043| 1.596718| 1.759755| 1.621899|   100| b  |
|4  |mean.default+[()   | 4.634877| 5.321392| 5.052846| 4.537067| 4.769367| 6.326359|   100|  c |
|3  |mean+[()           | 4.625075| 5.287195| 5.358690| 4.706702| 5.163918| 6.470842|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753449  93.7    2637877 140.9  2637877 140.9
Vcells 13188425 100.7   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 13.37753| 18.18426| 22.56312| 21.50333| 25.49453| 56.21789|   100|a   |
|3  |mean               | 28.51931| 35.09605| 40.77531| 39.25836| 45.43456| 67.82694|   100| b  |
|4  |mean.default       | 28.85537| 35.50988| 41.88422| 40.63015| 44.61442| 88.84465|   100| b  |
|1  |meanOver           | 30.23274| 36.53847| 42.99750| 44.00330| 46.99247| 65.30473|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |mean               | 2.131881| 1.930024| 1.807166| 1.825688| 1.782130| 1.206501|   100| b  |
|4  |mean.default       | 2.157003| 1.952781| 1.856313| 1.889482| 1.749960| 1.580363|   100| b  |
|1  |meanOver           | 2.259964| 2.009346| 1.905654| 2.046348| 1.843237| 1.161636|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753526  93.7    2637877 140.9  2637877 140.9
Vcells 13790986 105.3   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 14.64711| 15.34965| 16.94465| 16.02139| 17.57314|  30.87368|   100|a   |
|1  |meanOver           | 28.59091| 30.25641| 32.74398| 31.80393| 34.06341|  52.34757|   100| b  |
|4  |mean.default+[()   | 34.94842| 40.95293| 53.43596| 44.98725| 52.15798| 440.89919|   100|  c |
|3  |mean+[()           | 35.24907| 42.93583| 50.89557| 46.73263| 52.04461| 336.12900|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |meanOver           | 1.951983| 1.971147| 1.932409| 1.985091| 1.938379|  1.69554|   100| b  |
|4  |mean.default+[()   | 2.386028| 2.668004| 3.153560| 2.807948| 2.968050| 14.28074|   100|  c |
|3  |mean+[()           | 2.406554| 2.797186| 3.003637| 2.916889| 2.961599| 10.88723|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753538  93.7    2637877 140.9  2637877 140.9
Vcells 14790994 112.9   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 16.08376| 18.10303|  20.09438| 19.08005| 21.62709|  27.84448|   100|a   |
|1  |meanOver           | 33.36973| 35.68984|  39.88037| 37.90082| 41.51689| 102.72571|   100| b  |
|4  |mean.default+[()   | 56.67676| 73.60895| 104.36942| 79.63271| 91.09355| 439.02909|   100|  c |
|3  |mean+[()           | 65.63040| 75.02885|  90.97685| 81.51995| 88.08437| 386.02402|   100|  c |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 2.074747| 1.971484| 1.984653| 1.986412| 1.919670|  3.689266|   100| b  |
|4  |mean.default+[()   | 3.523851| 4.066111| 5.193962| 4.173612| 4.212011| 15.767184|   100|  c |
|3  |mean+[()           | 4.080539| 4.144546| 4.527478| 4.272524| 4.072871| 13.863573|   100|  c |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1753550  93.7    2637877 140.9  2637877 140.9
Vcells 16791002 128.2   30322016 231.4 42431529 323.8
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |meanOver_no_refine |  20.84641|  23.41309|  24.82313|  23.93297|  25.91221|  32.18753|   100|a   |
|1  |meanOver           |  39.69952|  45.30599|  47.77819|  46.97015|  49.20249|  60.12055|   100|a   |
|3  |mean+[()           | 116.96438| 134.56081| 197.73648| 141.39528| 158.88720| 463.49945|   100| b  |
|4  |mean.default+[()   | 114.33707| 131.83014| 192.26434| 141.76541| 160.01511| 462.33766|   100| b  |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|1  |meanOver           | 1.904382| 1.935071| 1.924745| 1.962571| 1.898815|  1.867821|   100|a   |
|3  |mean+[()           | 5.610769| 5.747248| 7.965817| 5.907971| 6.131751| 14.399968|   100| b  |
|4  |mean.default+[()   | 5.484737| 5.630618| 7.745372| 5.923437| 6.175279| 14.363874|   100| b  |
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.8,benchmark.png)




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
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 4.42 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('meanOver')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:44:33 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



