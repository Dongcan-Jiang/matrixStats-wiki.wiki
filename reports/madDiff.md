





[matrixStats]: Benchmark report

---------------------------------------



# madDiff() benchmarks

This report benchmark the performance of madDiff() against alternative methods.

## Alternative methods

* N/A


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

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|--------:|--------:|
|3  |diff    | 0.019189| 0.0213925| 0.0234070| 0.023182| 0.024260| 0.035975|
|1  |madDiff | 0.083316| 0.0858710| 0.0910565| 0.087839| 0.089772| 0.300754|
|2  |mad     | 0.129012| 0.1318920| 0.1345528| 0.133337| 0.135768| 0.154601|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |madDiff | 4.341863| 4.014070| 3.890133| 3.789104| 3.700412| 8.360083|
|2  |mad     | 6.723227| 6.165338| 5.748393| 5.751747| 5.596373| 4.297457|
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |diff    | 0.142473| 0.1447450| 0.1464559| 0.1458345| 0.1468035| 0.170717|
|1  |madDiff | 0.436220| 0.4395265| 0.4647722| 0.4411010| 0.4452120| 2.315515|
|2  |mad     | 0.808215| 0.8128195| 0.8208752| 0.8157315| 0.8190030| 0.981453|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |madDiff | 3.061773| 3.036557| 3.173461| 3.024668| 3.032707| 13.563470|
|2  |mad     | 5.672759| 5.615527| 5.604930| 5.593543| 5.578907|  5.749006|
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|3  |diff    | 1.369435| 1.386716| 1.639283| 1.416527| 1.503083|  3.427431|
|1  |madDiff | 3.423424| 3.452406| 3.654584| 3.531034| 3.737420|  5.533114|
|2  |mad     | 7.439424| 7.487096| 8.020080| 7.679411| 8.152729| 10.018186|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |madDiff | 2.499881| 2.489626| 2.229380| 2.492739| 2.486503| 1.614362|
|2  |mad     | 5.432477| 5.399154| 4.892433| 5.421294| 5.424005| 2.922943|
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |diff    | 13.80837| 15.56498| 25.37220| 15.63485| 16.90136| 140.0130|
|1  |madDiff | 46.21914| 47.82425| 60.16431| 49.22877| 51.45912| 172.1288|
|2  |mad     | 75.61490| 77.25938| 91.29415| 79.19983| 82.27089| 204.9845|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |madDiff | 3.347183| 3.072555| 2.371269| 3.148657| 3.044674| 1.229378|
|2  |mad     | 5.476019| 4.963667| 3.598196| 5.065597| 4.867709| 1.464039|
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=1000000,benchmark.png)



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

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|3  |diff    | 0.015590| 0.0170900| 0.0180577| 0.017991| 0.0185335| 0.031204|
|1  |madDiff | 0.133370| 0.1356460| 0.1383865| 0.136700| 0.1386250| 0.210737|
|2  |mad     | 0.150554| 0.1530555| 0.1559310| 0.155018| 0.1578010| 0.175496|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |madDiff | 8.554843| 7.937156| 7.663577| 7.598244| 7.479699| 6.753525|
|2  |mad     | 9.657088| 8.955851| 8.635155| 8.616419| 8.514366| 5.624151|
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|--------:|
|3  |diff    | 0.097315| 0.098951| 0.1212154| 0.106401| 0.1654125| 0.173035|
|2  |mad     | 1.078768| 1.086130| 1.1777508| 1.162576| 1.1784980| 3.149396|
|1  |madDiff | 1.231836| 1.235449| 1.2924550| 1.327487| 1.3428450| 1.369008|


|   |expr    |      min|       lq|      mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|---------:|--------:|--------:|--------:|
|3  |diff    |  1.00000|  1.00000|  1.000000|  1.00000| 1.000000|  1.00000|
|2  |mad     | 11.08532| 10.97644|  9.716184| 10.92636| 7.124601| 18.20092|
|1  |madDiff | 12.65823| 12.48546| 10.662469| 12.47626| 8.118159|  7.91174|
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|         lq|      mean|     median|        uq|        max|
|:--|:-------|---------:|----------:|---------:|----------:|---------:|----------:|
|3  |diff    |  0.916846|  0.9228225|  1.109959|  0.9297585|  0.993772|   2.956832|
|1  |madDiff |  8.590918|  8.6226195| 10.281161|  8.6571110|  9.386726| 132.213428|
|2  |mad     | 11.519830| 11.5608825| 11.987604| 11.6086910| 12.106394|  14.683726|


|   |expr    |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |diff    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |madDiff |  9.370077|  9.343746|  9.262647|  9.311139|  9.445553| 44.714555|
|2  |mad     | 12.564629| 12.527742| 10.800040| 12.485706| 12.182265|  4.966033|
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|       lq|      mean|   median|        uq|      max|
|:--|:-------|---------:|--------:|---------:|--------:|---------:|--------:|
|3  |diff    |  9.440526| 11.26353|  28.83329| 12.24145|  13.36661| 135.3058|
|1  |madDiff | 83.030572| 84.98478| 116.82424| 86.92122| 148.48948| 214.4808|
|2  |mad     | 87.657037| 89.12096| 116.45531| 91.69614|  97.15806| 219.3893|


|   |expr    |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|--------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000| 1.000000|
|1  |madDiff | 8.795121| 7.545130| 4.051714| 7.100563| 11.108987| 1.585156|
|2  |mad     | 9.285186| 7.912349| 4.038919| 7.490625|  7.268714| 1.621433|
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=1000000,benchmark.png)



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
Total processing time was 52.54 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('madDiff')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:58:40 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



