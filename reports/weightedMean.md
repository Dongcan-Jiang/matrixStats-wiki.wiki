





[matrixStats]: Benchmark report

---------------------------------------


# weightedMean() benchmarks

This report benchmark the performance of weightedMean() against alternative methods.

## Alternative methods

* stats::weighted.mean()
* stats:::weighted.mean.default()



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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755144 93.8    2637877 140.9  2637877 140.9
Vcells 2222877 17.0   13398649 102.3 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------------------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |weightedMean                  | 0.006160| 0.006930| 0.0106911| 0.008085| 0.0096250| 0.166301|   100|a   |
|3  |stats:::weighted.mean.default | 0.020403| 0.021558| 0.0275329| 0.022136| 0.0361865| 0.095084|   100| b  |
|2  |stats::weighted.mean          | 0.026563| 0.028488| 0.0378997| 0.029258| 0.0498525| 0.114717|   100|  c |


|   |expr                          |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|3  |stats:::weighted.mean.default | 3.312175| 3.110822| 2.575308| 2.73791| 3.759636| 0.5717584|   100| b  |
|2  |stats::weighted.mean          | 4.312175| 4.110823| 3.544975| 3.61880| 5.179481| 0.6898155|   100|  c |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755204 93.8    2637877 140.9  2637877 140.9
Vcells 2232520 17.1    6860108  52.4 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |weightedMean                  | 0.042346| 0.0461960| 0.0758869| 0.0744895| 0.0848835| 0.788772|   100|a   |
|3  |stats:::weighted.mean.default | 0.172845| 0.1765025| 0.2349036| 0.1843940| 0.2937205| 0.437693|   100| b  |
|2  |stats::weighted.mean          | 0.181315| 0.1890130| 0.2960612| 0.2898720| 0.3281740| 3.563904|   100| b  |


|   |expr                          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|3  |stats:::weighted.mean.default | 4.081732| 3.820731| 3.095445| 2.475436| 3.460278| 0.5549043|   100| b  |
|2  |stats::weighted.mean          | 4.281750| 4.091545| 3.901350| 3.891448| 3.866169| 4.5182943|   100| b  |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755216 93.8    2637877 140.9  2637877 140.9
Vcells 2323040 17.8    6860108  52.4 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |weightedMean                  | 0.404973| 0.7498915| 0.7575516| 0.8047475| 0.8305385|   0.885009|   100|a   |
|3  |stats:::weighted.mean.default | 1.892049| 3.0444085| 6.3670914| 3.1252490| 3.3096420| 302.026321|   100|a   |
|2  |stats::weighted.mean          | 1.950947| 2.9142940| 3.5043744| 3.1841465| 3.3781635|   9.411353|   100|a   |


|   |expr                          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.00000|   100|a   |
|3  |stats:::weighted.mean.default | 4.672037| 4.059799| 8.404829| 3.883515| 3.984935| 341.26921|   100|a   |
|2  |stats::weighted.mean          | 4.817474| 3.886287| 4.625922| 3.956703| 4.067438|  10.63419|   100|a   |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755228 93.8    2637877 140.9  2637877 140.9
Vcells 3223048 24.6    6860108  52.4 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|1  |weightedMean                  |  4.369997|  6.062062|  7.077362|  7.861529|  8.111363|   9.145735|   100|a   |
|3  |stats:::weighted.mean.default | 25.987850| 31.132952| 37.990045| 34.695121| 37.441382| 430.525840|   100| b  |
|2  |stats::weighted.mean          | 25.813467| 31.411080| 34.827823| 36.247641| 38.138726|  42.472729|   100| b  |


|   |expr                          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |stats:::weighted.mean.default | 5.946880| 5.135704| 5.367826| 4.413279| 4.615917| 47.073946|   100| b  |
|2  |stats::weighted.mean          | 5.906976| 5.181584| 4.921017| 4.610762| 4.701889|  4.643993|   100| b  |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000000,benchmark.png)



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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755240 93.8    2637877 140.9  2637877 140.9
Vcells 2780106 21.3   11180284  85.3 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------------------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMean                  | 0.010009| 0.0111645| 0.0132395| 0.013859| 0.014629| 0.029258|   100|a   |
|3  |stats:::weighted.mean.default | 0.031182| 0.0334920| 0.0349047| 0.034262| 0.035032| 0.089695|   100| b  |
|2  |stats::weighted.mean          | 0.045041| 0.0565895| 0.0574900| 0.058129| 0.059284| 0.104709|   100|  c |


|   |expr                          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |stats:::weighted.mean.default | 3.115396| 2.999866| 2.636404| 2.472184| 2.394696| 3.065657|   100| b  |
|2  |stats::weighted.mean          | 4.500050| 5.068700| 4.342305| 4.194314| 4.052498| 3.578816|   100|  c |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755252 93.8    2637877 140.9  2637877 140.9
Vcells 2789114 21.3    8944227  68.3 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |weightedMean                  | 0.073142| 0.0779540| 0.0827237| 0.0808410| 0.084691| 0.127806|   100|a   |
|3  |stats:::weighted.mean.default | 0.257535| 0.2675440| 0.3208638| 0.2702385| 0.273318| 4.973604|   100| b  |
|2  |stats::weighted.mean          | 0.279477| 0.2919885| 0.3046919| 0.2958385| 0.302190| 0.627476|   100| b  |


|   |expr                          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |stats:::weighted.mean.default | 3.521028| 3.432075| 3.878742| 3.342840| 3.227238| 38.915262|   100| b  |
|2  |stats::weighted.mean          | 3.821019| 3.745651| 3.683249| 3.659511| 3.568148|  4.909597|   100| b  |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755264 93.8    2637877 140.9  2637877 140.9
Vcells 2879506 22.0    8944227  68.3 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|1  |weightedMean                  | 0.382260| 0.4594435| 0.6819005| 0.765289| 0.8001275| 1.539432|   100|a   |
|3  |stats:::weighted.mean.default | 1.835846| 2.0548845| 2.9425458| 2.993402| 3.1267885| 7.495438|   100| b  |
|2  |stats::weighted.mean          | 1.895898| 2.0712450| 2.9814838| 3.039019| 3.1751005| 8.258031|   100| b  |


|   |expr                          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |stats:::weighted.mean.default | 4.802611| 4.472551| 4.315213| 3.911466| 3.907863| 4.868963|   100| b  |
|2  |stats::weighted.mean          | 4.959708| 4.508160| 4.372315| 3.971074| 3.968243| 5.364336|   100| b  |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755276 93.8    2637877 140.9  2637877 140.9
Vcells 3779907 28.9    8944227  68.3 42431529 323.8
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                          |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|weightedMean                  |  4.502806|  5.337963|  6.712437|  7.294299|  7.760092|   8.576773|   100|a   |
|stats::weighted.mean          | 25.882373| 29.923426| 51.251270| 34.306318| 37.314925| 362.253890|   100| b  |
|stats:::weighted.mean.default | 25.857736| 29.962306| 50.060250| 34.683573| 36.562917| 329.320319|   100| b  |


|expr                          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|stats::weighted.mean          | 5.748054| 5.605776| 7.635270| 4.703169| 4.808567| 42.23662|   100| b  |
|stats:::weighted.mean.default | 5.742583| 5.613059| 7.457835| 4.754888| 4.711660| 38.39676|   100| b  |
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000000,benchmark.png)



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
Total processing time was 36.88 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMean')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:50:41 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



