





[matrixStats]: Benchmark report

---------------------------------------




# weightedMedian() benchmarks

This report benchmark the performance of weightedMedian() against alternative methods.

## Alternative methods

* apply() + limma::weighted.median()
* apply() + cwhmisc::w.median()
* apply() + laeken::weightedMedian()


## Data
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
> data <- rvectors(mode = "double")
> data <- data[1:3]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1788837 95.6    3205452 171.2  2637877 140.9
Vcells 12918317 98.6   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|   mean| median|     uq|    max|
|:--|:----------------------|------:|------:|------:|------:|------:|------:|
|1  |weightedMedian         | 0.0785| 0.0820| 0.0954| 0.0916| 0.1059| 0.1336|
|2  |limma::weighted.median | 0.1678| 0.1721| 0.1766| 0.1752| 0.1782| 0.2171|
|4  |laeken::weightedMedian | 0.2325| 0.2402| 0.2554| 0.2433| 0.2556| 0.6590|
|3  |cwhmisc::w.median      | 0.2414| 0.2460| 0.2614| 0.2525| 0.2600| 0.3588|


|   |expr                   |   min|    lq|  mean| median|    uq|   max|
|:--|:----------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMedian         | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|2  |limma::weighted.median | 2.137| 2.099| 1.851|  1.912| 1.684| 1.625|
|4  |laeken::weightedMedian | 2.961| 2.930| 2.677|  2.655| 2.414| 4.934|
|3  |cwhmisc::w.median      | 3.074| 3.000| 2.740|  2.756| 2.456| 2.686|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1789230 95.6    3205452 171.2  3091232 165.1
Vcells 12928252 98.7   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|  mean| median|    uq|   max|
|:--|:----------------------|------:|------:|-----:|------:|-----:|-----:|
|1  |weightedMedian         | 0.8692| 0.9597| 1.077|  1.109| 1.137| 1.353|
|2  |limma::weighted.median | 1.8636| 1.9265| 2.428|  2.576| 2.724| 3.130|
|4  |laeken::weightedMedian | 2.0045| 2.1527| 2.720|  2.855| 2.997| 5.832|
|3  |cwhmisc::w.median      | 2.2508| 2.3153| 2.954|  3.062| 3.272| 9.682|


|   |expr                   |   min|    lq|  mean| median|    uq|   max|
|:--|:----------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMedian         | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|2  |limma::weighted.median | 2.144| 2.007| 2.253|  2.323| 2.395| 2.313|
|4  |laeken::weightedMedian | 2.306| 2.243| 2.525|  2.575| 2.635| 4.309|
|3  |cwhmisc::w.median      | 2.590| 2.413| 2.741|  2.761| 2.877| 7.153|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1789242 95.6    3205452 171.2  3091232 165.1
Vcells 13018772 99.4   35157265 268.3 68120027 519.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |   min|    lq|  mean| median|    uq|   max|
|:--|:----------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMedian         | 11.09| 11.88| 13.12|  13.20| 14.03| 25.16|
|2  |limma::weighted.median | 29.75| 34.22| 38.78|  37.84| 43.25| 57.00|
|4  |laeken::weightedMedian | 30.65| 35.56| 40.99|  41.16| 44.96| 72.48|
|3  |cwhmisc::w.median      | 32.99| 38.22| 44.08|  44.30| 49.54| 63.38|


|   |expr                   |   min|    lq|  mean| median|    uq|   max|
|:--|:----------------------|-----:|-----:|-----:|------:|-----:|-----:|
|1  |weightedMedian         | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|2  |limma::weighted.median | 2.683| 2.881| 2.956|  2.866| 3.083| 2.265|
|4  |laeken::weightedMedian | 2.765| 2.994| 3.124|  3.118| 3.204| 2.881|
|3  |cwhmisc::w.median      | 2.976| 3.217| 3.360|  3.356| 3.530| 2.519|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=100000,benchmark.png)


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
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            cwhmisc_5.0           base64enc_0.1-3      
 [7] tools_3.2.0           boot_1.3-15           digest_0.6.8         
[10] RSQLite_1.0.0         annotate_1.45.2       evaluate_0.5.7       
[13] gtable_0.1.2          R.cache_0.11.1-9000   lattice_0.20-30      
[16] DBI_0.3.1             parallel_3.2.0        mvtnorm_1.0-2        
[19] proto_0.3-10          R.rsp_0.20.0          genefilter_1.49.2    
[22] stringr_0.6.2         IRanges_2.1.41        S4Vectors_0.5.21     
[25] stats4_3.2.0          grid_3.2.0            Biobase_2.27.2       
[28] AnnotationDbi_1.29.17 XML_3.98-1.1          survival_2.38-1      
[31] laeken_0.4.6          multcomp_1.3-9        limma_3.23.9         
[34] TH.data_1.0-6         reshape2_1.4.1        scales_0.2.4         
[37] MASS_7.3-39           splines_3.2.0         BiocGenerics_0.13.6  
[40] xtable_1.8-0          mime_0.2.1            colorspace_1.2-4     
[43] labeling_0.3          sandwich_2.3-2        munsell_0.4.2        
[46] Cairo_1.5-6           zoo_1.7-12           
```
Total processing time was 21.89 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMedian')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:39:47 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



