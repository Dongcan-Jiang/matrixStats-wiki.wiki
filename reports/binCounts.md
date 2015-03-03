





[matrixStats]: Benchmark report

---------------------------------------



# binCounts() benchmarks

This report benchmark the performance of binCounts() against alternative methods.

## Alternative methods

* hist()

as below

```r
> hist <- graphics::hist
> binCounts_hist <- function(x, bx, right = FALSE, ...) {
+     hist(x, breaks = bx, right = right, include.lowest = TRUE, plot = FALSE)$counts
+ }
```


## Data type "integer"

### Non-sorted simulated data
```r
> set.seed(48879)
> nx <- 1e+05
> xmax <- 0.01 * nx
> x <- runif(nx, min = 0, max = xmax)
> storage.mode(x) <- mode
> str(x)
 int [1:100000] 722 285 591 3 349 509 216 91 150 383 ...
> nb <- 10000
> bx <- seq(from = 0, to = xmax, length.out = nb + 1L)
> bx <- c(-1, bx, xmax + 1)
```

### Results


```r
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   643982 34.4    1168576  62.5  1168576  62.5
Vcells 12055808 92.0   35610798 271.7 68120027 519.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|   max|
|:---------|------:|------:|------:|------:|------:|-----:|
|binCounts |  6.917|  7.722|  8.341|  7.874|  8.148| 34.01|
|hist      | 14.301| 15.212| 16.446| 15.949| 17.026| 32.60|


|expr      |   min|   lq|  mean| median|   uq|    max|
|:---------|-----:|----:|-----:|------:|----:|------:|
|binCounts | 1.000| 1.00| 1.000|  1.000| 1.00| 1.0000|
|hist      | 2.068| 1.97| 1.972|  2.026| 2.09| 0.9587|
_Figure: Benchmarking of binCounts() and hist() on integer+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,integer,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   644516 34.5    1168576  62.5  1168576  62.5
Vcells 12055838 92.0   35610798 271.7 68120027 519.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|binCounts | 3.333| 3.355| 3.917|  3.683| 4.146| 16.74|
|hist      | 6.722| 6.802| 7.780|  7.439| 8.177| 19.44|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|binCounts | 1.000| 1.000| 1.000|   1.00| 1.000| 1.000|
|hist      | 2.017| 2.027| 1.986|   2.02| 1.972| 1.162|
_Figure: Benchmarking of binCounts() and hist() on integer+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,integer,sorted,benchmark.png)




## Data type "double"

### Non-sorted simulated data
```r
> set.seed(48879)
> nx <- 1e+05
> xmax <- 0.01 * nx
> x <- runif(nx, min = 0, max = xmax)
> storage.mode(x) <- mode
> str(x)
 num [1:100000] 722.11 285.54 591.33 3.42 349.14 ...
> nb <- 10000
> bx <- seq(from = 0, to = xmax, length.out = nb + 1L)
> bx <- c(-1, bx, xmax + 1)
```

### Results


```r
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   644528 34.5    1168576  62.5  1168576  62.5
Vcells 12106102 92.4   35610798 271.7 68120027 519.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|binCounts | 10.38| 10.60| 11.50|  11.25| 11.72| 32.57|
|hist      | 14.17| 14.38| 15.83|  15.28| 16.39| 32.34|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|binCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|hist      | 1.365| 1.357| 1.376|  1.358| 1.399| 0.9931|
_Figure: Benchmarking of binCounts() and hist() on double+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,double,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   644543 34.5    1168576  62.5  1168576  62.5
Vcells 12106624 92.4   35610798 271.7 68120027 519.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|binCounts | 3.833| 3.925| 4.960|  4.583| 5.124| 19.51|
|hist      | 6.980| 7.196| 8.582|  7.955| 9.526| 20.70|


|expr      |   min|    lq| mean| median|    uq|   max|
|:---------|-----:|-----:|----:|------:|-----:|-----:|
|binCounts | 1.000| 1.000| 1.00|  1.000| 1.000| 1.000|
|hist      | 1.821| 1.833| 1.73|  1.736| 1.859| 1.061|
_Figure: Benchmarking of binCounts() and hist() on double+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,double,sorted,benchmark.png)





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
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.0-9000
[4] ggplot2_1.0.0           knitr_1.9.3             R.devices_2.13.0       
[7] R.utils_2.0.0           R.oo_1.19.0             R.methodsS3_1.7.0      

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
Total processing time was 11.68 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('binCounts')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 16:55:02 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



