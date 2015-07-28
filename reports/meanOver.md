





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
Ncells 1739297 92.9    2637877 140.9  2637877 140.9
Vcells 7166953 54.7   45790384 349.4 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|4  |mean.default       | 0.001924| 0.0020885| 0.0022786| 0.0022590| 0.002425| 0.003231|
|2  |meanOver_no_refine | 0.003200| 0.0034430| 0.0036983| 0.0036435| 0.003897| 0.004974|
|1  |meanOver           | 0.003183| 0.0034580| 0.0046628| 0.0036585| 0.003882| 0.102610|
|3  |mean               | 0.003680| 0.0041870| 0.0047345| 0.0046105| 0.004838| 0.020068|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |meanOver_no_refine | 1.663202| 1.648552| 1.623005| 1.612882| 1.607010|  1.539462|
|1  |meanOver           | 1.654366| 1.655734| 2.046304| 1.619522| 1.600825| 31.757970|
|3  |mean               | 1.912682| 2.004788| 2.077770| 2.040947| 1.995051|  6.211080|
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
Ncells 1739482 92.9    2637877 140.9  2637877 140.9
Vcells 7168596 54.7   29305845 223.6 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.003105| 0.0034525| 0.0037610| 0.0036810| 0.0040830| 0.004638|
|1  |meanOver           | 0.003122| 0.0034970| 0.0040506| 0.0038465| 0.0041865| 0.024091|
|4  |mean.default+[()   | 0.003993| 0.0044635| 0.0047986| 0.0048250| 0.0050940| 0.005839|
|3  |mean+[()           | 0.006613| 0.0072345| 0.0080783| 0.0079825| 0.0082450| 0.030050|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.005475| 1.012889| 1.076995| 1.044961| 1.025349| 5.194265|
|4  |mean.default+[()   | 1.285990| 1.292831| 1.275875| 1.310785| 1.247612| 1.258948|
|3  |mean+[()           | 2.129791| 2.095438| 2.147896| 2.168568| 2.019348| 6.479086|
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
Ncells 1739497 92.9    2637877 140.9  2637877 140.9
Vcells 7169224 54.7   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.003282| 0.0036500| 0.0039238| 0.0038620| 0.0042015| 0.004943|
|2  |meanOver_no_refine | 0.003265| 0.0036440| 0.0040902| 0.0038960| 0.0042095| 0.021544|
|4  |mean.default+[()   | 0.004582| 0.0050505| 0.0054404| 0.0053250| 0.0055775| 0.013887|
|3  |mean+[()           | 0.007164| 0.0077155| 0.0083091| 0.0082595| 0.0085750| 0.024006|


|   |expr               |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9948202| 0.9983562| 1.042395| 1.008804| 1.001904| 4.358487|
|4  |mean.default+[()   | 1.3960999| 1.3836986| 1.386486| 1.378819| 1.327502| 2.809427|
|3  |mean+[()           | 2.1828154| 2.1138356| 2.117586| 2.138659| 2.040938| 4.856565|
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
Ncells 1739509 92.9    2637877 140.9  2637877 140.9
Vcells 7169432 54.7   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.004157| 0.0046040| 0.0052012| 0.0048975| 0.0053315| 0.022017|
|2  |meanOver_no_refine | 0.004140| 0.0046455| 0.0049708| 0.0049185| 0.0052350| 0.007428|
|4  |mean.default+[()   | 0.006643| 0.0071575| 0.0076622| 0.0073580| 0.0077385| 0.015861|
|3  |mean+[()           | 0.008928| 0.0096545| 0.0104294| 0.0102610| 0.0106480| 0.025447|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 0.9959105| 1.009014| 0.955714| 1.004288| 0.981900| 0.3373757|
|4  |mean.default+[()   | 1.5980274| 1.554626| 1.473171| 1.502399| 1.451468| 0.7203979|
|3  |mean+[()           | 2.1477027| 2.096981| 2.005203| 2.095151| 1.997186| 1.1557887|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739456 92.9    2637877 140.9  2637877 140.9
Vcells 7169170 54.7   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.009382| 0.0096270| 0.0097974| 0.0098215| 0.0099660| 0.010589|
|3  |mean               | 0.011399| 0.0117635| 0.0123634| 0.0122980| 0.0125170| 0.029604|
|1  |meanOver           | 0.013244| 0.0134915| 0.0137290| 0.0136875| 0.0139165| 0.014838|
|2  |meanOver_no_refine | 0.013296| 0.0135365| 0.0139568| 0.0136995| 0.0138720| 0.032669|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean               | 1.214986| 1.221928| 1.261898| 1.252151| 1.255970| 2.795731|
|1  |meanOver           | 1.411639| 1.401423| 1.401279| 1.393626| 1.396398| 1.401266|
|2  |meanOver_no_refine | 1.417182| 1.406097| 1.424537| 1.394848| 1.391933| 3.085183|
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
Ncells 1739533 93.0    2637877 140.9  2637877 140.9
Vcells 7170528 54.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.007271| 0.0076690| 0.0082637| 0.0081710| 0.0087485| 0.009729|
|1  |meanOver           | 0.007285| 0.0078505| 0.0085356| 0.0083095| 0.0087640| 0.028223|
|4  |mean.default+[()   | 0.012572| 0.0131340| 0.0135384| 0.0134580| 0.0138635| 0.017074|
|3  |mean+[()           | 0.015577| 0.0164620| 0.0170119| 0.0169045| 0.0172995| 0.036255|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.001926| 1.023667| 1.032903| 1.016950| 1.001772| 2.900915|
|4  |mean.default+[()   | 1.729061| 1.712609| 1.638294| 1.647044| 1.584672| 1.754959|
|3  |mean+[()           | 2.142346| 2.146564| 2.058625| 2.068841| 1.977425| 3.726488|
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
Ncells 1739545 93.0    2637877 140.9  2637877 140.9
Vcells 7171843 54.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.012234| 0.0127735| 0.0134310| 0.0133670| 0.0139485| 0.015020|
|2  |meanOver_no_refine | 0.012251| 0.0128425| 0.0138329| 0.0137185| 0.0141120| 0.034285|
|4  |mean.default+[()   | 0.022701| 0.0235260| 0.0246654| 0.0238365| 0.0244130| 0.032730|
|3  |mean+[()           | 0.025866| 0.0267950| 0.0281770| 0.0274795| 0.0281070| 0.042146|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 1.001390| 1.005402| 1.029927| 1.026296| 1.011722| 2.282623|
|4  |mean.default+[()   | 1.855566| 1.841782| 1.836456| 1.783235| 1.750224| 2.179095|
|3  |mean+[()           | 2.114272| 2.097702| 2.097913| 2.055772| 2.015055| 2.805992|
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
Ncells 1739557 93.0    2637877 140.9  2637877 140.9
Vcells 7174223 54.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.022987| 0.0235340| 0.0246024| 0.0244610| 0.0253770| 0.027521|
|1  |meanOver           | 0.022998| 0.0233765| 0.0247001| 0.0244670| 0.0253125| 0.044659|
|4  |mean.default+[()   | 0.044436| 0.0451575| 0.0473244| 0.0454710| 0.0460990| 0.063385|
|3  |mean+[()           | 0.047965| 0.0490765| 0.0510082| 0.0494295| 0.0499690| 0.074682|


|   |expr               |      min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 1.000479| 0.9933076| 1.003971| 1.000245| 0.9974583| 1.622724|
|4  |mean.default+[()   | 1.933093| 1.9188196| 1.923567| 1.858918| 1.8165662| 2.303150|
|3  |mean+[()           | 2.086614| 2.0853446| 2.073302| 2.020747| 1.9690665| 2.713637|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739504 92.9    2637877 140.9  2637877 140.9
Vcells 7174202 54.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.085235| 0.0855630| 0.0863960| 0.0859245| 0.0860880| 0.108424|
|3  |mean               | 0.088236| 0.0886535| 0.0893694| 0.0892135| 0.0894890| 0.103378|
|1  |meanOver           | 0.114501| 0.1149470| 0.1155879| 0.1151325| 0.1154425| 0.136259|
|2  |meanOver_no_refine | 0.114610| 0.1149475| 0.1153086| 0.1151820| 0.1155305| 0.118154|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |mean               | 1.035208| 1.036120| 1.034415| 1.038278| 1.039506| 0.9534605|
|1  |meanOver           | 1.343357| 1.343419| 1.337884| 1.339926| 1.340982| 1.2567236|
|2  |meanOver_no_refine | 1.344635| 1.343425| 1.334652| 1.340502| 1.342005| 1.0897403|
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
Ncells 1739581 93.0    2637877 140.9  2637877 140.9
Vcells 7180686 54.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.055899| 0.0575605| 0.0604313| 0.0590140| 0.0605185| 0.087955|
|1  |meanOver           | 0.055649| 0.0576555| 0.0598992| 0.0595620| 0.0611095| 0.067524|
|4  |mean.default+[()   | 0.108456| 0.1114535| 0.1142620| 0.1131065| 0.1156490| 0.156468|
|3  |mean+[()           | 0.112931| 0.1163865| 0.1200389| 0.1192890| 0.1211055| 0.155548|


|   |expr               |       min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 0.9955276| 1.001650| 0.9911945| 1.009286| 1.009766| 0.7677108|
|4  |mean.default+[()   | 1.9402136| 1.936284| 1.8907732| 1.916605| 1.910969| 1.7789551|
|3  |mean+[()           | 2.0202687| 2.021986| 1.9863687| 2.021368| 2.001132| 1.7684953|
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
Ncells 1739584 93.0    2637877 140.9  2637877 140.9
Vcells 7191214 54.9   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.103935| 0.1043745| 0.1077456| 0.1051355| 0.1068425| 0.143685|
|1  |meanOver           | 0.103958| 0.1045235| 0.1086124| 0.1052215| 0.1151725| 0.131027|
|4  |mean.default+[()   | 0.206423| 0.2084140| 0.2364378| 0.2096310| 0.2702360| 0.334265|
|3  |mean+[()           | 0.211153| 0.2136770| 0.2421219| 0.2149610| 0.2770970| 0.329151|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.000221| 1.001428| 1.008045| 1.000818| 1.077965| 0.9119045|
|4  |mean.default+[()   | 1.986078| 1.996790| 2.194408| 1.993913| 2.529293| 2.3263737|
|3  |mean+[()           | 2.031587| 2.047215| 2.247162| 2.044609| 2.593509| 2.2907819|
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
Ncells 1739605 93.0    2637877 140.9  2637877 140.9
Vcells 7211237 55.1   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.204213| 0.2047165| 0.2094442| 0.2056415| 0.2079035| 0.232996|
|1  |meanOver           | 0.203939| 0.2046905| 0.2093174| 0.2058775| 0.2078690| 0.228276|
|3  |mean+[()           | 0.418162| 0.4209975| 0.4809514| 0.4464065| 0.5413725| 0.563370|
|4  |mean.default+[()   | 0.410221| 0.4134460| 0.4772111| 0.5199485| 0.5340610| 0.572598|


|   |expr               |       min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |meanOver           | 0.9986583| 0.999873| 0.9993946| 1.001148| 0.9998341| 0.9797421|
|3  |mean+[()           | 2.0476757| 2.056490| 2.2963228| 2.170800| 2.6039605| 2.4179385|
|4  |mean.default+[()   | 2.0087898| 2.019603| 2.2784645| 2.528422| 2.5687927| 2.4575443|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739552 93.0    2637877 140.9  2637877 140.9
Vcells 7211413 55.1   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.839582| 0.8425275| 0.8735772| 0.8647270| 0.8902450| 0.971527|
|3  |mean               | 0.842876| 0.8442865| 0.8741896| 0.8682475| 0.8943135| 0.970444|
|1  |meanOver           | 1.117277| 1.1183720| 1.1559128| 1.1497775| 1.1833695| 1.240517|
|2  |meanOver_no_refine | 1.117184| 1.1244630| 1.1592087| 1.1498795| 1.1706690| 1.299961|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |mean               | 1.003923| 1.002088| 1.000701| 1.004071| 1.004570| 0.9988853|
|1  |meanOver           | 1.330754| 1.327401| 1.323195| 1.329642| 1.329263| 1.2768734|
|2  |meanOver_no_refine | 1.330643| 1.334631| 1.326968| 1.329760| 1.314996| 1.3380596|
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
Ncells 1739629 93.0    2637877 140.9  2637877 140.9
Vcells 7271897 55.5   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.529438| 0.5432345| 0.5707933| 0.570618| 0.5883670| 0.684645|
|1  |meanOver           | 0.529629| 0.5503280| 0.5802744| 0.580709| 0.6003215| 0.772332|
|4  |mean.default+[()   | 1.090905| 1.1026360| 1.2387460| 1.155452| 1.4368690| 1.508640|
|3  |mean+[()           | 1.116471| 1.1276780| 1.3160932| 1.220916| 1.4627890| 3.106758|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.000361| 1.013058| 1.016610| 1.017684| 1.020318| 1.128077|
|4  |mean.default+[()   | 2.060496| 2.029761| 2.170218| 2.024914| 2.442131| 2.203536|
|3  |mean+[()           | 2.108785| 2.075859| 2.305726| 2.139638| 2.486185| 4.537765|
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
Ncells 1739641 93.0    2637877 140.9  2637877 140.9
Vcells 7371905 56.3   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.015197| 1.034442| 1.066088| 1.053810| 1.083389|  1.180866|
|2  |meanOver_no_refine | 1.014694| 1.044202| 1.076861| 1.068111| 1.100640|  1.341796|
|4  |mean.default+[()   | 2.084904| 2.156725| 2.642467| 2.744201| 2.825198| 11.253571|
|3  |mean+[()           | 2.118233| 2.228576| 2.741169| 2.776728| 2.898293| 12.376871|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |meanOver_no_refine | 0.9995045| 1.009435| 1.010105| 1.013570| 1.015924|  1.136281|
|4  |mean.default+[()   | 2.0536940| 2.084917| 2.478657| 2.604074| 2.607743|  9.529931|
|3  |mean+[()           | 2.0865241| 2.154375| 2.571241| 2.634940| 2.675212| 10.481182|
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
Ncells 1739653 93.0    2637877 140.9  2637877 140.9
Vcells 7572690 57.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 2.034454| 2.056674| 2.123756| 2.096589| 2.201176| 2.311833|
|1  |meanOver           | 2.034077| 2.049828| 2.117864| 2.101551| 2.155066| 2.406332|
|4  |mean.default+[()   | 4.166043| 4.267159| 4.517061| 4.318035| 4.543074| 6.723756|
|3  |mean+[()           | 4.207545| 4.314249| 4.635855| 4.419456| 4.673058| 6.906563|


|   |expr               |       min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 0.9998147| 0.9966713| 0.9972253| 1.002367| 0.9790521| 1.040876|
|4  |mean.default+[()   | 2.0477450| 2.0747870| 2.1269207| 2.059552| 2.0639304| 2.908409|
|3  |mean+[()           | 2.0681446| 2.0976832| 2.1828564| 2.107927| 2.1229827| 2.987484|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739600 93.0    2637877 140.9  2637877 140.9
Vcells 7572222 57.8   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|4  |mean.default       |  8.569182|  8.583423|  8.797929|  8.618241|  8.969466|  9.573604|
|3  |mean               |  8.584334|  8.598626|  8.752238|  8.635093|  8.818682|  9.575890|
|1  |meanOver           | 11.214357| 11.227222| 11.464071| 11.258946| 11.570417| 12.631977|
|2  |meanOver_no_refine | 11.213419| 11.235425| 11.552482| 11.298236| 11.708617| 12.725589|


|   |expr               |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|3  |mean               | 1.001768| 1.001771| 0.9948066| 1.001955| 0.9831892| 1.000239|
|1  |meanOver           | 1.308685| 1.308012| 1.3030419| 1.306409| 1.2899784| 1.319459|
|2  |meanOver_no_refine | 1.308575| 1.308968| 1.3130910| 1.310968| 1.3053863| 1.329237|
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
Ncells 1739677 93.0    2637877 140.9  2637877 140.9
Vcells 8172706 62.4   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|        max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |meanOver_no_refine |  5.677546|  5.693180|  5.807956|  5.709047|  5.853681|   6.316959|
|1  |meanOver           |  5.670664|  5.695102|  5.803028|  5.712593|  5.835925|   6.472821|
|3  |mean+[()           | 11.011697| 11.068359| 11.744170| 11.317239| 12.214547|  14.315978|
|4  |mean.default+[()   | 10.942949| 10.996431| 13.141018| 11.575337| 12.970016| 134.531425|


|   |expr               |       min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000|  1.000000|
|1  |meanOver           | 0.9987879| 1.000338| 0.9991517| 1.000621| 0.9969668|  1.024674|
|3  |mean+[()           | 1.9395170| 1.944144| 2.0220833| 1.982334| 2.0866439|  2.266277|
|4  |mean.default+[()   | 1.9274082| 1.931510| 2.2625894| 2.027543| 2.2157028| 21.296865|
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
Ncells 1739689   93    2637877 140.9  2637877 140.9
Vcells 9173632   70   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 10.23350| 10.25468| 10.45195| 10.28353| 10.54392|  11.49791|
|2  |meanOver_no_refine | 10.23196| 10.24999| 10.45713| 10.30019| 10.55325|  11.49397|
|4  |mean.default+[()   | 21.38465| 22.08319| 25.42989| 23.15403| 23.59638| 144.97114|
|3  |mean+[()           | 21.52606| 21.84581| 28.07325| 23.40795| 24.09039| 146.60505|


|   |expr               |       min|        lq|     mean|   median|       uq|        max|
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|----------:|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |meanOver_no_refine | 0.9998498| 0.9995427| 1.000495| 1.001619| 1.000885|  0.9996575|
|4  |mean.default+[()   | 2.0896718| 2.1534739| 2.433028| 2.251563| 2.237914| 12.6084794|
|3  |mean+[()           | 2.1034899| 2.1303254| 2.685934| 2.276256| 2.284766| 12.7505845|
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
Ncells  1739701 93.0    2637877 140.9  2637877 140.9
Vcells 11173640 85.3   23444676 178.9 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 20.28911| 20.31772| 20.72092| 20.35326| 20.86725|  22.49012|
|2  |meanOver_no_refine | 20.28758| 20.31995| 20.74291| 20.38156| 20.91304|  23.07464|
|4  |mean.default+[()   | 42.96375| 44.73163| 48.77035| 46.71695| 47.63192| 165.42404|
|3  |mean+[()           | 42.91849| 45.20909| 55.31106| 47.08146| 48.10336| 170.58666|


|   |expr               |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9999244| 1.000110| 1.001061| 1.001390| 1.002194| 1.025990|
|4  |mean.default+[()   | 2.1175764| 2.201608| 2.353676| 2.295305| 2.282616| 7.355408|
|3  |mean+[()           | 2.1153457| 2.225107| 2.669334| 2.313214| 2.305208| 7.584958|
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
Ncells  1739648  93.0    2637877 140.9  2637877 140.9
Vcells 16728672 127.7   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.002704| 0.0029495| 0.0030820| 0.0030810| 0.0031940| 0.003509|
|2  |meanOver_no_refine | 0.002840| 0.0031170| 0.0033534| 0.0032990| 0.0035690| 0.004331|
|1  |meanOver           | 0.003757| 0.0039645| 0.0043776| 0.0041960| 0.0043965| 0.023257|
|3  |mean               | 0.004608| 0.0050005| 0.0055067| 0.0053635| 0.0056440| 0.022905|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 1.050296| 1.056789| 1.088066| 1.070756| 1.117408| 1.234255|
|1  |meanOver           | 1.389423| 1.344126| 1.420360| 1.361895| 1.376487| 6.627814|
|3  |mean               | 1.704142| 1.695372| 1.786720| 1.740831| 1.767063| 6.527501|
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
Ncells  1739716 93.0    2637877 140.9  2637877 140.9
Vcells 12730352 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.003038| 0.0034625| 0.0037357| 0.0037010| 0.0040085| 0.004438|
|1  |meanOver           | 0.003184| 0.0036815| 0.0041762| 0.0039145| 0.0042865| 0.021159|
|4  |mean.default+[()   | 0.003915| 0.0045110| 0.0048354| 0.0048150| 0.0051440| 0.005780|
|3  |mean+[()           | 0.006803| 0.0075925| 0.0081734| 0.0079465| 0.0083330| 0.031259|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.048058| 1.063249| 1.117928| 1.057687| 1.069353| 4.767688|
|4  |mean.default+[()   | 1.288677| 1.302816| 1.294383| 1.301000| 1.283273| 1.302388|
|3  |mean+[()           | 2.239302| 2.192780| 2.187931| 2.147122| 2.078832| 7.043488|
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
Ncells  1739737 93.0    2637877 140.9  2637877 140.9
Vcells 12730475 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.003227| 0.0036385| 0.0040877| 0.0038565| 0.0041855| 0.020736|
|1  |meanOver           | 0.003720| 0.0040885| 0.0043784| 0.0043000| 0.0046720| 0.005265|
|4  |mean.default+[()   | 0.004945| 0.0054590| 0.0057678| 0.0056340| 0.0059415| 0.014412|
|3  |mean+[()           | 0.007309| 0.0080925| 0.0086552| 0.0085375| 0.0088830| 0.024384|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.152773| 1.123677| 1.071124| 1.115001| 1.116235| 0.2539062|
|4  |mean.default+[()   | 1.532383| 1.500344| 1.411036| 1.460910| 1.419544| 0.6950231|
|3  |mean+[()           | 2.264952| 2.224131| 2.117380| 2.213795| 2.122327| 1.1759259|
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
Ncells  1739749 93.0    2637877 140.9  2637877 140.9
Vcells 12730683 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.004284| 0.0046200| 0.0051571| 0.0049160| 0.0054240| 0.021553|
|1  |meanOver           | 0.005266| 0.0056020| 0.0059454| 0.0058630| 0.0063035| 0.006990|
|4  |mean.default+[()   | 0.007269| 0.0076690| 0.0080694| 0.0079595| 0.0082095| 0.016798|
|3  |mean+[()           | 0.009650| 0.0104485| 0.0110765| 0.0109450| 0.0113085| 0.026841|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.229225| 1.212554| 1.152852| 1.192636| 1.162150| 0.3243168|
|4  |mean.default+[()   | 1.696779| 1.659957| 1.564732| 1.619101| 1.513551| 0.7793811|
|3  |mean+[()           | 2.252568| 2.261580| 2.147832| 2.226404| 2.084900| 1.2453487|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739696 93.0    2637877 140.9  2637877 140.9
Vcells 12730215 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.010677| 0.0109240| 0.0114708| 0.0111250| 0.0113735| 0.027541|
|4  |mean.default       | 0.017732| 0.0180275| 0.0183426| 0.0182330| 0.0184285| 0.027135|
|1  |meanOver           | 0.019061| 0.0193290| 0.0195396| 0.0194845| 0.0197500| 0.020448|
|3  |mean               | 0.019808| 0.0205220| 0.0210660| 0.0209460| 0.0211885| 0.043157|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |mean.default       | 1.660766| 1.650265| 1.599069| 1.638921| 1.620302| 0.9852583|
|1  |meanOver           | 1.785239| 1.769407| 1.703415| 1.751416| 1.736493| 0.7424567|
|3  |mean               | 1.855203| 1.878616| 1.836485| 1.882786| 1.862971| 1.5670092|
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
Ncells  1739773 93.0    2637877 140.9  2637877 140.9
Vcells 12732629 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.007675| 0.0080685| 0.0087578| 0.0088330| 0.0093275| 0.010574|
|1  |meanOver           | 0.010049| 0.0104640| 0.0112887| 0.0111245| 0.0117465| 0.028356|
|4  |mean.default+[()   | 0.014997| 0.0157590| 0.0160140| 0.0160315| 0.0162860| 0.017686|
|3  |mean+[()           | 0.018547| 0.0193655| 0.0200673| 0.0198145| 0.0200930| 0.049020|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.309316| 1.296895| 1.288985| 1.259425| 1.259341| 2.681672|
|4  |mean.default+[()   | 1.954006| 1.953151| 1.828539| 1.814955| 1.746020| 1.672593|
|3  |mean+[()           | 2.416547| 2.400136| 2.291359| 2.243236| 2.154168| 4.635899|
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
Ncells  1739785 93.0    2637877 140.9  2637877 140.9
Vcells 12733637 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.012536| 0.0128910| 0.0136858| 0.0137845| 0.0141750| 0.015479|
|1  |meanOver           | 0.017025| 0.0173755| 0.0185073| 0.0182390| 0.0188315| 0.040156|
|4  |mean.default+[()   | 0.026499| 0.0271250| 0.0288893| 0.0274960| 0.0279290| 0.041367|
|3  |mean+[()           | 0.030056| 0.0306110| 0.0321465| 0.0312295| 0.0316195| 0.051549|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.358089| 1.347878| 1.352299| 1.323153| 1.328501| 2.594224|
|4  |mean.default+[()   | 2.113832| 2.104181| 2.110896| 1.994704| 1.970300| 2.672459|
|3  |mean+[()           | 2.397575| 2.374602| 2.348888| 2.265552| 2.230653| 3.330254|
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
Ncells  1739797 93.0    2637877 140.9  2637877 140.9
Vcells 12735645 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.024574| 0.025665| 0.0269351| 0.0266330| 0.0273575| 0.048176|
|1  |meanOver           | 0.034449| 0.035061| 0.0363592| 0.0362950| 0.0372605| 0.039900|
|4  |mean.default+[()   | 0.055014| 0.057004| 0.0668280| 0.0602235| 0.0773095| 0.084657|
|3  |mean+[()           | 0.058959| 0.061720| 0.0733095| 0.0799410| 0.0819355| 0.093189|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.401847| 1.366102| 1.349884| 1.362783| 1.361985| 0.8282132|
|4  |mean.default+[()   | 2.238708| 2.221079| 2.481076| 2.261236| 2.825898| 1.7572443|
|3  |mean+[()           | 2.399243| 2.404831| 2.721712| 3.001577| 2.994992| 1.9343449|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739744 93.0    2637877 140.9  2637877 140.9
Vcells 12735177 97.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.086846| 0.0873670| 0.0879452| 0.0876470| 0.0879865| 0.110416|
|4  |mean.default       | 0.168471| 0.1688740| 0.1696566| 0.1692050| 0.1693570| 0.191597|
|1  |meanOver           | 0.170591| 0.1709355| 0.1716246| 0.1711425| 0.1715630| 0.191588|
|3  |mean               | 0.171537| 0.1724830| 0.1741553| 0.1729505| 0.1731640| 0.201446|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default       | 1.939882| 1.932927| 1.929118| 1.930528| 1.924807| 1.735229|
|1  |meanOver           | 1.964293| 1.956522| 1.951496| 1.952634| 1.949879| 1.735147|
|3  |mean               | 1.975186| 1.974235| 1.980270| 1.973262| 1.968075| 1.824428|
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
Ncells  1739821 93.0    2637877 140.9  2637877 140.9
Vcells 12741661 97.3   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.059533| 0.0600415| 0.0619802| 0.0609705| 0.0636700| 0.081732|
|1  |meanOver           | 0.086827| 0.0873665| 0.0899382| 0.0882885| 0.0924430| 0.118276|
|4  |mean.default+[()   | 0.129232| 0.1371955| 0.1631986| 0.1780610| 0.1793735| 0.207296|
|3  |mean+[()           | 0.133712| 0.1421115| 0.1657319| 0.1830585| 0.1848265| 0.192951|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.458468| 1.455102| 1.451080| 1.448053| 1.451908| 1.447120|
|4  |mean.default+[()   | 2.170762| 2.285011| 2.633077| 2.920445| 2.817237| 2.536289|
|3  |mean+[()           | 2.246015| 2.366888| 2.673949| 3.002411| 2.902882| 2.360777|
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
Ncells  1739833 93.0    2637877 140.9  2637877 140.9
Vcells 12753261 97.3   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.104087| 0.1059595| 0.1123823| 0.1124675| 0.1146880| 0.146839|
|1  |meanOver           | 0.148772| 0.1537505| 0.1599400| 0.1607690| 0.1634535| 0.179650|
|4  |mean.default+[()   | 0.256570| 0.2642380| 0.3063350| 0.3018660| 0.3480415| 0.380917|
|3  |mean+[()           | 0.262011| 0.2702990| 0.3148842| 0.3427140| 0.3544485| 0.377230|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.429304| 1.451031| 1.423178| 1.429471| 1.425201| 1.223449|
|4  |mean.default+[()   | 2.464957| 2.493764| 2.725829| 2.684029| 3.034681| 2.594113|
|3  |mean+[()           | 2.517231| 2.550965| 2.801902| 3.047227| 3.090546| 2.569004|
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
Ncells  1739845 93.0    2637877 140.9  2637877 140.9
Vcells 12773269 97.5   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.204359| 0.2062475| 0.2188545| 0.2166670| 0.2283815| 0.253469|
|1  |meanOver           | 0.293423| 0.2985455| 0.3144971| 0.3101970| 0.3261765| 0.369503|
|4  |mean.default+[()   | 0.480328| 0.4826435| 0.6307149| 0.6873175| 0.7262920| 0.845722|
|3  |mean+[()           | 0.486517| 0.4929550| 0.6574135| 0.7128850| 0.7429210| 2.418091|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.435821| 1.447511| 1.437015| 1.431676| 1.428209| 1.457784|
|4  |mean.default+[()   | 2.350413| 2.340118| 2.881891| 3.172230| 3.180170| 3.336590|
|3  |mean+[()           | 2.380698| 2.390114| 3.003884| 3.290233| 3.252982| 9.539987|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739792 93.0    2637877 140.9  2637877 140.9
Vcells 12772801 97.5   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 0.874065| 0.8840865| 0.9237475| 0.899267| 0.959965| 1.002856|
|3  |mean               | 1.733298| 1.7405125| 1.8110841| 1.754530| 1.892086| 1.964573|
|1  |meanOver           | 1.735269| 1.7467195| 1.8005730| 1.759310| 1.886951| 1.974549|
|4  |mean.default       | 1.713870| 1.7204575| 1.8068451| 1.760512| 1.881983| 2.096213|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean               | 1.983031| 1.968713| 1.960583| 1.951067| 1.970994| 1.958978|
|1  |meanOver           | 1.985286| 1.975734| 1.949205| 1.956383| 1.965646| 1.968926|
|4  |mean.default       | 1.960804| 1.946028| 1.955995| 1.957719| 1.960470| 2.090243|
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
Ncells  1739869   93    2637877 140.9  2637877 140.9
Vcells 12833285   98   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|       uq|       max|
|:--|:------------------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |meanOver_no_refine | 0.696899| 0.7409435| 0.7678934| 0.7574045| 0.789956|  1.058538|
|1  |meanOver           | 1.106569| 1.1486750| 1.1925868| 1.1857350| 1.233037|  1.386493|
|4  |mean.default+[()   | 1.410523| 1.6582045| 2.0043311| 1.9450420| 2.040318| 13.616867|
|3  |mean+[()           | 1.431738| 1.8859125| 1.9950770| 1.9743585| 2.004637| 12.294560|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.587847| 1.550287| 1.553063| 1.565524| 1.560893|  1.309819|
|4  |mean.default+[()   | 2.023999| 2.237964| 2.610168| 2.568036| 2.582825| 12.863843|
|3  |mean+[()           | 2.054441| 2.545285| 2.598117| 2.606743| 2.537657| 11.614661|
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
Ncells  1739881 93.0    2637877 140.9  2637877 140.9
Vcells 12933293 98.7   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.117843| 1.142413| 1.193453| 1.184409| 1.223637| 1.326049|
|1  |meanOver           | 1.670469| 1.693588| 1.761291| 1.745636| 1.811104| 2.123844|
|4  |mean.default+[()   | 2.517055| 2.565564| 2.805757| 2.630039| 2.764644| 5.019125|
|3  |mean+[()           | 2.539869| 2.598915| 2.828032| 2.740683| 2.848524| 4.665283|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.494368| 1.482466| 1.475794| 1.473846| 1.480100| 1.601633|
|4  |mean.default+[()   | 2.251707| 2.245741| 2.350957| 2.220550| 2.259367| 3.785022|
|3  |mean+[()           | 2.272116| 2.274935| 2.369621| 2.313967| 2.327917| 3.518183|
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
Ncells  1739893  93.0    2637877 140.9  2637877 140.9
Vcells 13133301 100.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 2.043666| 2.056380| 2.099124| 2.068616| 2.114679| 2.332870|
|1  |meanOver           | 2.957919| 2.975173| 3.035139| 2.986085| 3.057113| 3.364079|
|4  |mean.default+[()   | 4.871001| 4.925468| 5.336608| 4.970408| 5.201684| 7.526327|
|3  |mean+[()           | 4.901678| 4.962870| 5.258000| 4.995114| 5.149070| 7.714177|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.447359| 1.446801| 1.445908| 1.443518| 1.445663| 1.442035|
|4  |mean.default+[()   | 2.383462| 2.395212| 2.542303| 2.402770| 2.459799| 3.226209|
|3  |mean+[()           | 2.398473| 2.413401| 2.504855| 2.414713| 2.434918| 3.306732|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739840  93.0    2637877 140.9  2637877 140.9
Vcells 13132833 100.2   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  8.432789|  8.441807|  8.666817|  8.477308|  8.824769|  9.507336|
|4  |mean.default       | 16.798985| 16.814611| 17.225298| 16.873772| 17.517292| 18.950739|
|3  |mean               | 16.821192| 16.838076| 17.261746| 16.887721| 17.328053| 19.058829|
|1  |meanOver           | 16.833178| 16.857928| 17.396950| 16.925155| 18.091265| 18.958484|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default       | 1.992103| 1.991826| 1.987500| 1.990464| 1.985014| 1.993275|
|3  |mean               | 1.994736| 1.994606| 1.991705| 1.992109| 1.963570| 2.004644|
|1  |meanOver           | 1.996158| 1.996957| 2.007306| 1.996525| 2.050055| 1.994090|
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
Ncells  1739917  93.0    2637877 140.9  2637877 140.9
Vcells 13735248 104.8   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|       lq|      mean|    median|        uq|        max|
|:--|:------------------|---------:|--------:|---------:|---------:|---------:|----------:|
|2  |meanOver_no_refine |  7.468704|  7.49111|  7.627611|  7.520709|  7.632033|   9.270003|
|1  |meanOver           | 12.129798| 12.16271| 12.380637| 12.217095| 12.545141|  13.522233|
|4  |mean.default+[()   | 14.578002| 14.65386| 20.362825| 15.118874| 16.598067| 137.557233|
|3  |mean+[()           | 14.626796| 14.71790| 15.745910| 15.603929| 16.693891|  18.019576|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.624083| 1.623620| 1.623134| 1.624461| 1.643748|  1.458709|
|4  |mean.default+[()   | 1.951878| 1.956167| 2.669620| 2.010299| 2.174790| 14.838963|
|3  |mean+[()           | 1.958411| 1.964716| 2.064331| 2.074795| 2.187345|  1.943859|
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
Ncells  1739929  93.0    2637877 140.9  2637877 140.9
Vcells 14735256 112.5   28213611 215.3 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 11.06224| 11.08471| 11.28856| 11.13066| 11.35457|  12.58187|
|1  |meanOver           | 16.56572| 16.58616| 16.86113| 16.64396| 16.94190|  18.21454|
|4  |mean.default+[()   | 25.59554| 26.20413| 47.74232| 27.48730| 28.93323| 151.41854|
|3  |mean+[()           | 25.69339| 26.66621| 41.93598| 27.59692| 28.50310| 152.80452|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.497501| 1.496310| 1.493648| 1.495325| 1.492077|  1.447682|
|4  |mean.default+[()   | 2.313775| 2.363990| 4.229267| 2.469512| 2.548157| 12.034663|
|3  |mean+[()           | 2.322620| 2.405675| 3.714911| 2.479360| 2.510275| 12.144820|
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
Ncells  1739941  93.0    2637877 140.9  2637877 140.9
Vcells 16735264 127.7   33936333 259.0 86222569 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 20.31421| 20.34804| 20.70324| 20.39975| 20.90351|  23.01127|
|1  |meanOver           | 29.37959| 29.41635| 29.95977| 29.47287| 30.22291|  33.57299|
|4  |mean.default+[()   | 51.46473| 52.78437| 79.94180| 54.77004| 57.84917| 175.87626|
|3  |mean+[()           | 51.10321| 52.89521| 63.92820| 54.86896| 56.05438| 177.42575|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.446258| 1.445660| 1.447105| 1.444766| 1.445829| 1.458980|
|4  |mean.default+[()   | 2.533435| 2.594077| 3.861318| 2.684838| 2.767437| 7.643048|
|3  |mean+[()           | 2.515639| 2.599524| 3.087835| 2.689687| 2.681577| 7.710384|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.8,benchmark.png)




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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 1.72 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-28 00:07:33 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



