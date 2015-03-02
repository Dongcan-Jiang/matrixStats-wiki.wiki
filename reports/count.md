





[matrixStats]: Benchmark report

---------------------------------------



# count() benchmarks

This report benchmark the performance of count() against alternative methods.

## Alternative methods

* sum(x == value)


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
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751253 93.6    2637877 140.9  2637877 140.9
Vcells 7216657 55.1   20929274 159.7 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |     min|      lq|      mean|   median|       uq|      max| neval|cld |
|:---------------|-------:|-------:|---------:|--------:|--------:|--------:|-----:|:---|
|count           | 0.00539| 0.00616| 0.0094400| 0.006545| 0.006931| 0.284482|   100|a   |
|sum(x == value) | 0.00924| 0.01001| 0.0105871| 0.010394| 0.010779| 0.021173|   100|a   |


|expr            |      min|    lq|     mean|   median|       uq|       max| neval|cld |
|:---------------|--------:|-----:|--------:|--------:|--------:|---------:|-----:|:---|
|count           | 1.000000| 1.000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|sum(x == value) | 1.714286| 1.625| 1.121513| 1.588083| 1.555187| 0.0744265|   100|a   |
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751175 93.6    2637877 140.9  2637877 140.9
Vcells 7216951 55.1   20929274 159.7 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:---------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|count           | 0.018094| 0.019056| 0.0223436| 0.019634| 0.0232910| 0.085846|   100|a   |
|sum(x == value) | 0.090850| 0.092005| 0.1016557| 0.092775| 0.1124075| 0.151287|   100| b  |


|expr            |      min|       lq|    mean|   median|      uq|      max| neval|cld |
|:---------------|--------:|--------:|-------:|--------:|-------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.000000|   100|a   |
|sum(x == value) | 5.021001| 4.828138| 4.54965| 4.725222| 4.82622| 1.762307|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751187 93.6    2637877 140.9  2637877 140.9
Vcells 7216959 55.1   20929274 159.7 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:---------------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|count           | 0.149748| 0.1888205| 0.2347766| 0.226354| 0.2760125|  0.388804|   100|a   |
|sum(x == value) | 0.934284| 1.2524480| 1.8129218| 1.785224| 1.8972455| 18.886607|   100| b  |


|expr            |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|   100|a   |
|sum(x == value) | 6.239042| 6.633009| 7.721901| 7.88687| 6.873767| 48.57616|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751199 93.6    2637877 140.9  2637877 140.9
Vcells 7217479 55.1   20929274 159.7 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|count           |  1.59525|  1.624313|  2.025732|  1.773098|  2.486995|  3.483063|   100|a   |
|sum(x == value) | 12.56220| 13.624673| 19.087210| 18.643893| 19.364912| 48.541911|   100| b  |


|expr            |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000|  1.00000| 1.00000|  1.00000|   100|a   |
|sum(x == value) | 7.874753| 8.387957| 9.422377| 10.51487| 7.78647| 13.93656|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1751211 93.6    2637877 140.9  2637877 140.9
Vcells 7217487 55.1   20929274 159.7 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|count           |  15.4251|  15.78157|  17.23067|  16.53935|  17.62069|  31.80527|   100|a   |
|sum(x == value) | 149.6154| 165.58212| 184.94287| 172.13731| 182.02196| 504.67873|   100| b  |


|expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|count           | 1.000000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|sum(x == value) | 9.699475| 10.49212| 10.73335| 10.40774| 10.33002| 15.86777|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000000,benchmark.png)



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
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751223 93.6    2637877 140.9  2637877 140.9
Vcells 12773206 97.5   26930680 205.5 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|count           | 0.011935| 0.013475| 0.0157225| 0.0142450| 0.015784| 0.107018|   100|a   |
|sum(x == value) | 0.013090| 0.014244| 0.0168927| 0.0146295| 0.015399| 0.158987|   100|a   |


|expr            |      min|       lq|    mean|   median|        uq|     max| neval|cld |
|:---------------|--------:|--------:|-------:|--------:|---------:|-------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.00000|   100|a   |
|sum(x == value) | 1.096774| 1.057069| 1.07443| 1.026992| 0.9756082| 1.48561|   100|a   |
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751235 93.6    2637877 140.9  2637877 140.9
Vcells 12773464 97.5   26930680 205.5 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|count           | 0.034647| 0.0440785| 0.0636338| 0.0667905| 0.0741045| 0.192478|   100|a   |
|sum(x == value) | 0.075452| 0.0769915| 0.1089583| 0.1143320| 0.1328100| 0.288331|   100| b  |


|expr            |      min|       lq|     mean| median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|sum(x == value) | 2.177735| 1.746691| 1.712271| 1.7118| 1.792199| 1.497995|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751247 93.6    2637877 140.9  2637877 140.9
Vcells 12773771 97.5   26930680 205.5 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|count           | 0.319128| 0.4097845| 0.5513781| 0.562996| 0.6376775| 0.945062|   100|a   |
|sum(x == value) | 0.839971| 0.8823155| 1.2066273| 1.262072| 1.4337615| 1.555984|   100| b  |


|expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum(x == value) | 2.632082| 2.153121| 2.188385| 2.241708| 2.248412| 1.646436|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751259 93.6    2637877 140.9  2637877 140.9
Vcells 12773779 97.5   26930680 205.5 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|count           | 3.847614|  4.877366|  5.920656|  6.085351|  6.441433| 26.63496|   100|a   |
|sum(x == value) | 8.907063| 11.089173| 13.203167| 13.139631| 14.290258| 40.04867|   100| b  |


|expr            |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|sum(x == value) | 2.314957| 2.273599| 2.230017| 2.159223| 2.21849| 1.503613|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1751271 93.6    2637877 140.9  2637877 140.9
Vcells 12774143 97.5   26930680 205.5 42431529 323.8
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|count           | 37.77860|  40.39513|  45.28989|  44.07221|  49.63903|  60.76343|   100|a   |
|sum(x == value) | 89.16609| 104.08055| 114.60079| 113.31502| 123.77575| 187.40747|   100| b  |


|expr            |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|sum(x == value) | 2.360227| 2.576562| 2.530383| 2.571122| 2.493517| 3.084215|   100| b  |
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000000,benchmark.png)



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
Total processing time was 58.93 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('count')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:37:13 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



