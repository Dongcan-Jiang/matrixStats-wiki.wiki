





[matrixStats]: Benchmark report

---------------------------------------



# product() benchmarks

This report benchmark the performance of product() against alternative methods.

## Alternative methods

* product_R()
* prod()

where

```r
> product_R <- function(x, na.rm = FALSE, ...) {
+     if (length(x) == 0L) 
+         return(0)
+     if (na.rm) {
+         x <- x[!is.na(x)]
+     }
+     if (is.integer(x) && any(x == 0)) 
+         return(0)
+     sign <- if (sum(x < 0)%%2 == 0) 
+         +1     else -1
+     x <- abs(x)
+     x <- log(x)
+     x <- sum(x, na.rm = FALSE)
+     x <- exp(x)
+     y <- sign * x
+     y
+ }
```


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
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1755685  93.8    2637877 140.9  2637877 140.9
Vcells 13893768 106.1   39569060 301.9 68120027 519.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|   mean| median|     uq|    max|
|:--|:---------|------:|------:|------:|------:|------:|------:|
|3  |prod      | 0.0019| 0.0023| 0.0026| 0.0027| 0.0027| 0.0035|
|1  |product   | 0.0458| 0.0512| 0.0535| 0.0524| 0.0539| 0.1124|
|2  |product_R | 0.0843| 0.0862| 0.0891| 0.0878| 0.0889| 0.1447|


|   |expr      |   min|    lq|  mean| median|    uq|   max|
|:--|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|3  |prod      |  1.00|  1.00|  1.00|   1.00|  1.00|  1.00|
|1  |product   | 23.80| 22.15| 20.77|  19.43| 19.99| 32.44|
|2  |product_R | 43.79| 37.31| 34.60|  32.57| 32.98| 41.77|
_Figure: Benchmarking of product(), product_R() and prod() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1755707  93.8    2637877 140.9  2637877 140.9
Vcells 13894141 106.1   39569060 301.9 68120027 519.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|   mean| median|     uq|    max|
|:--|:---------|------:|------:|------:|------:|------:|------:|
|1  |product   | 0.3492| 0.3763| 0.4537| 0.4608| 0.4812| 1.4112|
|3  |prod      | 0.6121| 0.6150| 0.6663| 0.6381| 0.6952| 1.5683|
|2  |product_R | 0.4874| 0.5195| 0.6644| 0.7127| 0.7485| 0.8542|


|   |expr      |   min|    lq|  mean| median|    uq|    max|
|:--|:---------|-----:|-----:|-----:|------:|-----:|------:|
|1  |product   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|3  |prod      | 1.753| 1.634| 1.469|  1.385| 1.445| 1.1113|
|2  |product_R | 1.396| 1.381| 1.464|  1.547| 1.556| 0.6053|
_Figure: Benchmarking of product(), product_R() and prod() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1755719  93.8    2637877 140.9  2637877 140.9
Vcells 13894661 106.1   39569060 301.9 68120027 519.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|product   | 3.525| 3.554| 3.842|  3.565| 4.111| 4.930|
|product_R | 4.934| 5.061| 5.995|  5.460| 6.966| 7.949|
|prod      | 8.124| 8.541| 8.645|  8.573| 8.780| 9.549|


|expr      |   min|    lq| mean| median|    uq|   max|
|:---------|-----:|-----:|----:|------:|-----:|-----:|
|product   | 1.000| 1.000| 1.00|  1.000| 1.000| 1.000|
|product_R | 1.400| 1.424| 1.56|  1.532| 1.694| 1.612|
|prod      | 2.305| 2.403| 2.25|  2.405| 2.136| 1.937|
_Figure: Benchmarking of product(), product_R() and prod() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1755731  93.8    2637877 140.9  2637877 140.9
Vcells 13894669 106.1   39569060 301.9 68120027 519.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|product   | 35.00| 37.64| 40.95|  40.87| 43.81|  51.92|
|product_R | 51.63| 62.23| 68.28|  67.28| 73.05|  95.47|
|prod      | 85.77| 89.29| 92.80|  91.56| 94.94| 112.04|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|product   | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|product_R | 1.475| 1.653| 1.667|  1.646| 1.667| 1.839|
|prod      | 2.450| 2.372| 2.266|  2.241| 2.167| 2.158|
_Figure: Benchmarking of product(), product_R() and prod() on n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=1000000,benchmark.png)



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
Total processing time was 29.72 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('product')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 17:34:15 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



