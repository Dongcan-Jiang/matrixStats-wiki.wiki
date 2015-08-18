






[matrixStats]: Benchmark report

---------------------------------------



# product() benchmarks on subsetted computation

This report benchmark the performance of product() on subsetted computation.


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
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739687 93.0    2637877 140.9  2637877 140.9
Vcells 2720893 20.8   12425682  94.9 86222577 657.9
> stats <- microbenchmark(product_x_S = product(x_S, na.rm = FALSE), `product(x,idxs)` = product(x, 
+     idxs = idxs, na.rm = FALSE), `product(x[idxs])` = product(x[idxs], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |product_x_S      | 0.024097| 0.0245280| 0.0250653| 0.024781| 0.0251915| 0.033733|
|2  |product(x,idxs)  | 0.025424| 0.0263185| 0.0272369| 0.026567| 0.0269465| 0.036336|
|3  |product(x[idxs]) | 0.028572| 0.0291980| 0.0304653| 0.029425| 0.0298670| 0.063752|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |product_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |product(x,idxs)  | 1.055069| 1.072998| 1.086637| 1.072071| 1.069666| 1.077165|
|3  |product(x[idxs]) | 1.185708| 1.190395| 1.215438| 1.187402| 1.185598| 1.889900|
_Figure: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product_x_S,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739707 93.0    2637877 140.9  2637877 140.9
Vcells 2730916 20.9    7952436  60.7 86222577 657.9
> stats <- microbenchmark(product_x_S = product(x_S, na.rm = FALSE), `product(x,idxs)` = product(x, 
+     idxs = idxs, na.rm = FALSE), `product(x[idxs])` = product(x[idxs], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |product_x_S      | 0.274938| 0.2934190| 0.3028501| 0.3010925| 0.3040220| 0.384098|
|2  |product(x,idxs)  | 0.300688| 0.3199660| 0.3311757| 0.3274130| 0.3307895| 0.445318|
|3  |product(x[idxs]) | 0.311953| 0.3380415| 0.3494457| 0.3402505| 0.3501915| 0.431734|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |product_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |product(x,idxs)  | 1.093657| 1.090475| 1.093530| 1.087417| 1.088045| 1.159386|
|3  |product(x[idxs]) | 1.134630| 1.152078| 1.153857| 1.130053| 1.151862| 1.124020|
_Figure: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product_x_S,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739719 93.0    2637877 140.9  2637877 140.9
Vcells 2825936 21.6    7952436  60.7 86222577 657.9
> stats <- microbenchmark(product_x_S = product(x_S, na.rm = FALSE), `product(x,idxs)` = product(x, 
+     idxs = idxs, na.rm = FALSE), `product(x[idxs])` = product(x[idxs], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |product_x_S      | 2.683802| 2.700347| 2.774693| 2.757769| 2.788074| 3.251433|
|3  |product(x[idxs]) | 3.042589| 3.058399| 3.194892| 3.115404| 3.238434| 5.070734|
|2  |product(x,idxs)  | 3.271551| 3.290018| 3.385015| 3.333800| 3.401754| 4.688950|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |product_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |product(x[idxs]) | 1.133686| 1.132595| 1.151440| 1.129683| 1.161531| 1.559538|
|2  |product(x,idxs)  | 1.218999| 1.218369| 1.219961| 1.208876| 1.220109| 1.442118|
_Figure: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product_x_S,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739731 93.0    2637877 140.9  2637877 140.9
Vcells 3770944 28.8    7952436  60.7 86222577 657.9
> stats <- microbenchmark(product_x_S = product(x_S, na.rm = FALSE), `product(x,idxs)` = product(x, 
+     idxs = idxs, na.rm = FALSE), `product(x[idxs])` = product(x[idxs], na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |product_x_S      | 27.08013| 27.25380| 27.52051| 27.34635| 27.45398|  29.62349|
|3  |product(x[idxs]) | 37.18532| 37.33741| 40.68484| 38.75022| 39.10355| 153.35529|
|2  |product(x,idxs)  | 54.05539| 54.95159| 55.64403| 55.34808| 55.96058|  60.93340|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |product_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |product(x[idxs]) | 1.373159| 1.369989| 1.478346| 1.417016| 1.424331| 5.176814|
|2  |product(x,idxs)  | 1.996127| 2.016291| 2.021911| 2.023966| 2.038341| 2.056929|
_Figure: Benchmarking of product_x_S(), product(x,idxs)() and product(x[idxs])() on n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product_x_S,n=1000000,benchmark.png)



## Appendix

### Session information
```r
R version 3.2.1 RC (2015-06-10 r68509)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 14.04.3 LTS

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
Total processing time was 15.58 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('product_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:38:57 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



