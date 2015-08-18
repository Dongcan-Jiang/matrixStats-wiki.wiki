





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
Ncells 1742711 93.1    2637877 140.9  2637877 140.9
Vcells 2168672 16.6   13356636 102.0 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |weightedMean                  | 0.004824| 0.0053465| 0.0067254| 0.0061335| 0.006445| 0.080225|
|3  |stats:::weighted.mean.default | 0.016676| 0.0176030| 0.0183303| 0.0180260| 0.018560| 0.028566|
|2  |stats::weighted.mean          | 0.019573| 0.0206385| 0.0214064| 0.0210630| 0.021650| 0.042094|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |stats:::weighted.mean.default | 3.456882| 3.292434| 2.725548| 2.938942| 2.879752| 0.3560735|
|2  |stats::weighted.mean          | 4.057421| 3.860189| 3.182940| 3.434092| 3.359193| 0.5246993|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742773 93.1    2637877 140.9  2637877 140.9
Vcells 2178318 16.7    6838596  52.2 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.027543| 0.0283890| 0.0300339| 0.0298615| 0.0304105| 0.048266|
|3  |stats:::weighted.mean.default | 0.144283| 0.1453770| 0.1523641| 0.1457850| 0.1503330| 0.233156|
|2  |stats::weighted.mean          | 0.148145| 0.1489715| 0.1742353| 0.1499625| 0.1578865| 1.978520|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |stats:::weighted.mean.default | 5.238463| 5.120892| 5.073076| 4.882039| 4.943457|  4.830647|
|2  |stats::weighted.mean          | 5.378681| 5.247508| 5.801294| 5.021935| 5.191842| 40.992003|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742785 93.1    2637877 140.9  2637877 140.9
Vcells 2268838 17.4    6838596  52.2 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |weightedMean                  | 0.254594| 0.258939| 0.2663702| 0.267191| 0.270908| 0.304293|
|2  |stats::weighted.mean          | 1.432295| 1.442824| 1.5720915| 1.460273| 1.483591| 3.277476|
|3  |stats:::weighted.mean.default | 1.421841| 1.438401| 1.6214672| 1.468573| 1.485136| 3.225245|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |stats::weighted.mean          | 5.625800| 5.572063| 5.901904| 5.465278| 5.476365| 10.77079|
|3  |stats:::weighted.mean.default | 5.584739| 5.554980| 6.087269| 5.496340| 5.482068| 10.59914|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742797 93.1    2637877 140.9  2637877 140.9
Vcells 3168846 24.2    6838596  52.2 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean                  |  2.542505|  2.557053|  2.616243|  2.603394|  2.644579|   2.872347|
|2  |stats::weighted.mean          | 16.213502| 16.334076| 16.542785| 16.367987| 16.601131|  17.999707|
|3  |stats:::weighted.mean.default | 14.686104| 16.331961| 18.788079| 16.372870| 16.517853| 132.909863|


|   |expr                          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |stats::weighted.mean          | 6.376979| 6.387853| 6.323108| 6.287174| 6.27742|  6.26655|
|3  |stats:::weighted.mean.default | 5.776234| 6.387026| 7.181321| 6.289049| 6.24593| 46.27222|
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
Ncells 1742809 93.1    2637877 140.9  2637877 140.9
Vcells 2725828 20.8   11138648  85.0 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.003981| 0.004471| 0.0053166| 0.0053435| 0.0056720| 0.021165|
|3  |stats:::weighted.mean.default | 0.015848| 0.016351| 0.0171149| 0.0167820| 0.0173215| 0.028232|
|2  |stats::weighted.mean          | 0.018619| 0.019538| 0.0202604| 0.0200145| 0.0204080| 0.035208|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |stats:::weighted.mean.default | 3.980909| 3.657124| 3.219163| 3.140638| 3.053861| 1.333900|
|2  |stats::weighted.mean          | 4.676966| 4.369940| 3.810799| 3.745579| 3.598025| 1.663501|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742821 93.1    2637877 140.9  2637877 140.9
Vcells 2734836 20.9    8910918  68.0 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.017358| 0.0184355| 0.0198764| 0.0196380| 0.0203890| 0.041462|
|3  |stats:::weighted.mean.default | 0.130680| 0.1320875| 0.1363622| 0.1329255| 0.1358915| 0.184254|
|2  |stats::weighted.mean          | 0.134593| 0.1360340| 0.1599180| 0.1387680| 0.1415045| 2.028441|


|   |expr                          |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.000000|
|3  |stats:::weighted.mean.default | 7.528517| 7.164845| 6.860506| 6.76879| 6.664942|  4.443925|
|2  |stats::weighted.mean          | 7.753946| 7.378916| 8.045615| 7.06630| 6.940237| 48.922893|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742833 93.1    2637877 140.9  2637877 140.9
Vcells 2825210 21.6    8910918  68.0 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|     mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.151455| 0.1559545| 0.165772| 0.1678755| 0.1723745| 0.227184|
|3  |stats:::weighted.mean.default | 1.298703| 1.3134890| 1.476156| 1.3312110| 1.3601210| 3.169996|
|2  |stats::weighted.mean          | 1.303529| 1.3237275| 1.423381| 1.3422875| 1.3675850| 3.196893|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 8.574844| 8.422258| 8.904739| 7.929752| 7.890500| 13.95343|
|2  |stats::weighted.mean          | 8.606708| 8.487908| 8.586377| 7.995732| 7.933801| 14.07182|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742845 93.1    2637877 140.9  2637877 140.9
Vcells 3725603 28.5    8910918  68.0 86222577 657.9
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|       lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |weightedMean                  |  1.523253|  1.54258|  1.588334|  1.572161|  1.616352|   1.746544|
|2  |stats::weighted.mean          | 15.466502| 15.58673| 21.459502| 15.636405| 15.759277| 131.237539|
|3  |stats:::weighted.mean.default | 14.054276| 15.60250| 22.713493| 15.658722| 16.099479| 131.665861|


|   |expr                          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  |  1.000000|  1.00000|  1.00000| 1.000000| 1.000000|  1.00000|
|2  |stats::weighted.mean          | 10.153600| 10.10433| 13.51069| 9.945804| 9.749904| 75.14127|
|3  |stats:::weighted.mean.default |  9.226488| 10.11455| 14.30020| 9.959999| 9.960379| 75.38651|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000000,benchmark.png)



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
Total processing time was 14.43 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:42:26 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



