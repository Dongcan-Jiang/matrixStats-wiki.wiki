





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
Ncells 641909 34.3    1168576  62.5  1168576  62.5
Vcells 940043  7.2   16344836 124.8 42431529 323.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|       uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|binCounts |  7.010396|  7.839971|  8.922323|  8.400464|  9.08087|  22.41817|   100|a   |
|hist      | 14.193250| 15.328285| 18.362515| 16.778407| 18.11246| 143.18474|   100| b  |


|expr      |    min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|binCounts | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|hist      | 2.0246| 1.955146| 2.058042| 1.997319| 1.994574| 6.386994|   100| b  |
_Figure: Benchmarking of binCounts() and hist() on integer+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,integer,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 642218 34.3    1168576 62.5  1168576  62.5
Vcells 939627  7.2    8368555 63.9 42431529 323.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|binCounts | 3.327542| 3.99024| 4.678568| 4.205622| 4.886605| 13.69704|   100|a   |
|hist      | 6.712441| 7.56011| 9.115462| 8.057855| 9.802851| 20.53036|   100| b  |


|expr      |      min|      lq|     mean|   median|       uq|     max| neval|cld |
|:---------|--------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|binCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|hist      | 2.017237| 1.89465| 1.948344| 1.915972| 2.006066| 1.49889|   100| b  |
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
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 642230 34.3    1168576 62.5  1168576  62.5
Vcells 989635  7.6    5355875 40.9 42431529 323.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|binCounts | 10.46074| 10.65244| 12.02784| 11.67604| 12.45614| 17.19396|   100|a   |
|hist      | 14.24329| 14.79782| 16.86580| 16.38787| 18.29724| 26.35818|   100| b  |


|expr      |      min|       lq|    mean|   median|       uq|     max| neval|cld |
|:---------|--------:|--------:|-------:|--------:|--------:|-------:|-----:|:---|
|binCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|   100|a   |
|hist      | 1.361596| 1.389148| 1.40223| 1.403547| 1.468933| 1.53299|   100| b  |
_Figure: Benchmarking of binCounts() and hist() on double+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,double,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 642245 34.3    1168576 62.5  1168576  62.5
Vcells 990157  7.6    3427760 26.2 42431529 323.8
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|        uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|---------:|---------:|-----:|:---|
|binCounts | 3.805270| 4.024308| 6.661269| 5.195723|  6.613123| 105.06700|   100|a   |
|hist      | 7.037727| 7.660390| 9.615351| 9.773402| 10.318304|  16.64964|   100| b  |


|expr      |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|binCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|hist      | 1.849468| 1.90353| 1.443471| 1.881047| 1.560277| 0.1584669|   100| b  |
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
Total processing time was 12.5 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:05:07 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



