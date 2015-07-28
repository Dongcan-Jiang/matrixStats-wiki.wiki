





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
Ncells 1782536 95.2    3205452 171.2  2637877 140.9
Vcells 1754264 13.4    9966480  76.1 86222569 657.9
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |weightedMedian         | 0.057333| 0.0633775| 0.0677285| 0.067086| 0.0708140| 0.100164|
|2  |limma::weighted.median | 0.128183| 0.1327825| 0.1378546| 0.135267| 0.1421300| 0.180398|
|4  |laeken::weightedMedian | 0.164245| 0.1705735| 0.1802195| 0.175789| 0.1844040| 0.372432|
|3  |cwhmisc::w.median      | 0.174860| 0.1817525| 0.1905649| 0.185138| 0.1965555| 0.260695|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 2.235763| 2.095105| 2.035400| 2.016322| 2.007089| 1.801026|
|4  |laeken::weightedMedian | 2.864755| 2.691389| 2.660910| 2.620353| 2.604061| 3.718222|
|3  |cwhmisc::w.median      | 3.049901| 2.867776| 2.813658| 2.759711| 2.775659| 2.602682|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1782930 95.3    3205452 171.2  2898550 154.8
Vcells 1764207 13.5    6378547  48.7 86222569 657.9
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |weightedMedian         | 0.663404| 0.6846615| 0.6990705| 0.693369| 0.707469| 0.797201|
|2  |limma::weighted.median | 1.460147| 1.4670530| 1.5464985| 1.471034| 1.535297| 3.553168|
|4  |laeken::weightedMedian | 1.542920| 1.5500345| 1.6296258| 1.556323| 1.618257| 3.671489|
|3  |cwhmisc::w.median      | 1.675352| 1.6867165| 1.7635443| 1.715223| 1.784525| 3.939936|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 2.200992| 2.142742| 2.212221| 2.121574| 2.170126| 4.457054|
|4  |laeken::weightedMedian | 2.325762| 2.263943| 2.331132| 2.244581| 2.287389| 4.605475|
|3  |cwhmisc::w.median      | 2.525387| 2.463577| 2.522699| 2.473752| 2.522407| 4.942212|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1782942 95.3    3205452 171.2  2898550 154.8
Vcells 1854727 14.2    6378547  48.7 86222569 657.9
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |       min|       lq|      mean|   median|        uq|        max|
|:--|:----------------------|---------:|--------:|---------:|--------:|---------:|----------:|
|1  |weightedMedian         |  7.777759|  7.93567|  8.067226|  7.96413|  8.131982|   9.191075|
|2  |limma::weighted.median | 20.590422| 20.75526| 22.875564| 20.89377| 22.736860| 145.267123|
|4  |laeken::weightedMedian | 21.162252| 21.28764| 22.390458| 21.88123| 23.556800|  25.846475|
|3  |cwhmisc::w.median      | 21.773814| 22.68562| 23.597381| 23.65837| 24.539399|  26.553655|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |limma::weighted.median | 2.647346| 2.615439| 2.835617| 2.623485| 2.795980| 15.805238|
|4  |laeken::weightedMedian | 2.720868| 2.682526| 2.775484| 2.747473| 2.896809|  2.812127|
|3  |cwhmisc::w.median      | 2.799497| 2.858690| 2.925092| 2.970616| 3.017641|  2.889070|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=100000,benchmark.png)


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
 [4] GenomeInfoDb_1.4.0   cwhmisc_5.0          base64enc_0.1-2     
 [7] tools_3.2.1          boot_1.3-16          digest_0.6.8        
[10] lattice_0.20-31      annotate_1.46.0      RSQLite_1.0.0       
[13] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[16] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[19] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[22] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[25] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[28] XML_3.98-1.2         laeken_0.4.6         limma_3.24.7        
[31] reshape2_1.4.1       magrittr_1.5         splines_3.2.1       
[34] scales_0.2.4         MASS_7.3-40          BiocGenerics_0.14.0 
[37] mime_0.3.1           colorspace_1.2-6     xtable_1.7-4        
[40] labeling_0.3         stringi_0.4-1        munsell_0.4.2       
```
Total processing time was 10.84 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-28 00:14:04 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



