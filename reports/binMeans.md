





[matrixStats]: Benchmark report

---------------------------------------



# binMeans() benchmarks

This report benchmark the performance of binMeans() against alternative methods.

## Alternative methods

* binMeans_R()

which is defined as

```r
> binMeans_R <- function(y, x, bx, na.rm = FALSE, count = TRUE, right = FALSE) {
+     B <- length(bx) - 1L
+     res <- double(B)
+     counts <- integer(B)
+     for (kk in seq(length = B)) {
+         if (right) {
+             idxs <- which(bx[kk] < x & x <= bx[kk + 1L])
+         }         else {
+             idxs <- which(bx[kk] <= x & x < bx[kk + 1L])
+         }
+         yKK <- y[idxs]
+         muKK <- mean(yKK)
+         res[kk] <- muKK
+         counts[kk] <- length(idxs)
+     }
+     if (count) 
+         attr(res, "count") <- counts
+     res
+ }
```

## Results

### Non-sorted simulated data
```r
> nx <- 10000
> set.seed(48879)
> x <- runif(nx, min = 0, max = 1)
> y <- runif(nx, min = 0, max = 1)
> nb <- 1000
> bx <- seq(from = 0, to = 1, length.out = nb + 1L)
> bx <- c(-1, bx, 2)
```


```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 643937 34.4    1168576 62.5  1168576  62.5
Vcells 906371  7.0    2742208 21.0 42431529 323.8
> stats <- microbenchmark(binMeans = binMeans(x = x, y = y, bx = bx, count = TRUE), binMeans_R = binMeans_R(x = x, 
+     y = y, bx = bx, count = TRUE), unit = "ms")
```

_Table: Benchmarking of binMeans() and binMeans_R() on unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |        min|         lq|       mean|     median|         uq|       max| neval|cld |
|:----------|----------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|binMeans   |   1.221845|   1.301722|   1.576429|   1.414514|   1.661654|   5.97025|   100|a   |
|binMeans_R | 443.977667| 491.070804| 523.745748| 511.764768| 545.813359| 684.83328|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|binMeans   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   100|a   |
|binMeans_R | 363.3666| 377.2471| 332.2355| 361.7953| 328.4759| 114.7076|   100| b  |
_Figure: Benchmarking of binMeans() and binMeans_R() on unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binMeans,unsorted,benchmark.png)


### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 642990 34.4    1168576 62.5  1168576  62.5
Vcells 903238  6.9    2742208 21.0 42431529 323.8
> stats <- microbenchmark(binMeans = binMeans(x = x, y = y, bx = bx, count = TRUE), binMeans_R = binMeans_R(x = x, 
+     y = y, bx = bx, count = TRUE), unit = "ms")
```

_Table: Benchmarking of binMeans() and binMeans_R() on sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |        min|          lq|        mean|      median|         uq|       max| neval|cld |
|:----------|----------:|-----------:|-----------:|-----------:|----------:|---------:|-----:|:---|
|binMeans   |   0.579741|   0.6463385|   0.9393384|   0.8114835|   1.018589|   4.79999|   100|a   |
|binMeans_R | 406.876586| 443.8369670| 472.8918589| 465.0519655| 493.013473| 602.61484|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|binMeans   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.000|   100|a   |
|binMeans_R | 701.8248| 686.6943| 503.4308| 573.0886| 484.0161| 125.545|   100| b  |
_Figure: Benchmarking of binMeans() and binMeans_R() on sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binMeans,sorted,benchmark.png)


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
Total processing time was 1.69 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('binMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:06:53 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



