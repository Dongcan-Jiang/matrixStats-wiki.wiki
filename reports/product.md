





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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753404 93.7    2637877 140.9  2637877 140.9
Vcells 2777452 21.2   22445926 171.3 42431529 323.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |prod      | 0.001925| 0.002311| 0.0026148| 0.0025030| 0.0026960| 0.004621|   100|a   |
|1  |product   | 0.047350| 0.049660| 0.0528282| 0.0519700| 0.0544720| 0.095854|   100| b  |
|2  |product_R | 0.075067| 0.080842| 0.1041964| 0.0844985| 0.0887335| 0.824957|   100|  c |


|   |expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|3  |prod      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.00000|   100|a   |
|1  |product   | 24.59740| 21.48853| 20.20351| 20.76308| 20.20475|  20.74313|   100| b  |
|2  |product_R | 38.99584| 34.98139| 39.84871| 33.75889| 32.91302| 178.52348|   100|  c |
_Figure: Benchmarking of product(), product_R() and prod() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753426 93.7    2637877 140.9  2637877 140.9
Vcells 2777825 21.2   11492313  87.7 42431529 323.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|product   | 0.348384| 0.3564685| 0.4110008| 0.3732135| 0.4733015| 0.515454|   100|a   |
|product_R | 0.483888| 0.4921645| 0.5776281| 0.5035205| 0.6940730| 0.779147|   100| b  |
|prod      | 0.610538| 0.6128475| 0.6400175| 0.6157345| 0.6399870| 0.742962|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|product   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|product_R | 1.388950| 1.380668| 1.405418| 1.349149| 1.466450| 1.511574|   100| b  |
|prod      | 1.752486| 1.719219| 1.557217| 1.649818| 1.352176| 1.441374|   100|  c |
_Figure: Benchmarking of product(), product_R() and prod() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753438 93.7    2637877 140.9  2637877 140.9
Vcells 2778345 21.2    9193850  70.2 42431529 323.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|product   | 3.524638| 3.558321| 3.974857| 3.616450| 4.431398| 4.893149|   100|a   |
|product_R | 4.914321| 4.944348| 5.867960| 5.265784| 6.773072| 8.673782|   100| b  |
|prod      | 8.152938| 8.591594| 8.775832| 8.759241| 8.880116| 9.781294|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|product   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|product_R | 1.394277| 1.389517| 1.476269| 1.456065| 1.528428| 1.772638|   100| b  |
|prod      | 2.313128| 2.414507| 2.207836| 2.422055| 2.003909| 1.998977|   100|  c |
_Figure: Benchmarking of product(), product_R() and prod() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1753450 93.7    2637877 140.9  2637877 140.9
Vcells 2778353 21.2    9193850  70.2 42431529 323.8
> stats <- microbenchmark(product = product(x, na.rm = FALSE), product_R = product_R(x, na.rm = FALSE), 
+     prod = prod(x, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|product   | 35.00308| 39.40638| 42.52991| 42.50526| 44.67678|  62.81562|   100|a   |
|product_R | 51.17769| 60.66507| 72.08392| 65.46121| 70.55550| 353.04310|   100| b  |
|prod      | 86.26662| 89.36646| 94.03892| 91.22540| 96.83168| 134.26651|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|product   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|product_R | 1.462091| 1.539473| 1.694899| 1.540073| 1.579243| 5.620308|   100| b  |
|prod      | 2.464543| 2.267817| 2.211124| 2.146215| 2.167382| 2.137470|   100|  c |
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
Total processing time was 30.27 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:45:10 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



