





[matrixStats]: Benchmark report

---------------------------------------



# binCounts() benchmarks on subsetted computation

This report benchmark the performance of binCounts() on subsetted computation.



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
```

### Results


```r
> x_S <- x[idxs]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 600730 32.1    1168576 62.5  1168576  62.5
Vcells 941630  7.2    4437780 33.9 46931553 358.1
> stats <- microbenchmark(binCounts_x_S = binCounts(x_S, bx = bx), `binCounts(x,idxs)` = binCounts(x, 
+     idxs = idxs, bx = bx), `binCounts(x[idxs])` = binCounts(x[idxs], bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on integer+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |binCounts_x_S      | 3.528035| 3.541869| 3.760080| 3.554793| 3.691060|  5.024450|
|2  |binCounts(x,idxs)  | 3.911005| 3.941516| 4.662470| 4.015495| 4.270353| 45.548638|
|3  |binCounts(x[idxs]) | 3.908885| 3.957186| 4.313227| 4.028296| 4.729851|  5.563102|


|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |binCounts_x_S      | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |binCounts(x,idxs)  | 1.10855| 1.112835| 1.239992| 1.129600| 1.156945| 9.065398|
|3  |binCounts(x[idxs]) | 1.10795| 1.117259| 1.147110| 1.133201| 1.281435| 1.107206|
_Figure: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on integer+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts_x_S,integer,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
> idxs <- sort(idxs)
```
```r
> x_S <- x[idxs]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 599038 32.0    1168576 62.5  1168576  62.5
Vcells 937061  7.2    3550224 27.1 46931553 358.1
> stats <- microbenchmark(binCounts_x_S = binCounts(x_S, bx = bx), `binCounts(x,idxs)` = binCounts(x, 
+     idxs = idxs, bx = bx), `binCounts(x[idxs])` = binCounts(x[idxs], bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on integer+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |binCounts_x_S      | 1.382741| 1.393023| 1.548608| 1.401391| 1.481145|  2.714696|
|2  |binCounts(x,idxs)  | 1.702235| 1.718309| 2.408052| 1.738857| 1.872289| 43.152313|
|3  |binCounts(x[idxs]) | 1.698021| 1.712325| 1.986065| 1.744999| 1.866493|  3.060006|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |binCounts_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |binCounts(x,idxs)  | 1.231059| 1.233510| 1.554978| 1.240808| 1.264083| 15.89582|
|3  |binCounts(x[idxs]) | 1.228011| 1.229214| 1.282484| 1.245191| 1.260169|  1.12720|
_Figure: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on integer+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts_x_S,integer,sorted,benchmark.png)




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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
```

### Results


```r
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  599050 32.0    1168576 62.5  1168576  62.5
Vcells 1022581  7.9    3550224 27.1 46931553 358.1
> stats <- microbenchmark(binCounts_x_S = binCounts(x_S, bx = bx), `binCounts(x,idxs)` = binCounts(x, 
+     idxs = idxs, bx = bx), `binCounts(x[idxs])` = binCounts(x[idxs], bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on double+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |binCounts_x_S      | 5.319892| 5.344243| 5.983487| 5.360081| 5.516607| 46.889456|
|3  |binCounts(x[idxs]) | 5.754601| 5.802479| 6.223033| 5.942451| 6.612725|  7.682878|
|2  |binCounts(x,idxs)  | 5.766351| 5.806213| 6.130907| 5.963731| 6.234571|  7.596884|


|   |expr               |      min|       lq|     mean|  median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |binCounts_x_S      | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|3  |binCounts(x[idxs]) | 1.081714| 1.085744| 1.040034| 1.10865| 1.198694| 0.1638509|
|2  |binCounts(x,idxs)  | 1.083923| 1.086443| 1.024638| 1.11262| 1.130146| 0.1620169|
_Figure: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on double+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts_x_S,double,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
> idxs <- sort(idxs)
```
```r
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  599062 32.0    1168576 62.5  1168576  62.5
Vcells 1022589  7.9    3550224 27.1 46931553 358.1
> stats <- microbenchmark(binCounts_x_S = binCounts(x_S, bx = bx), `binCounts(x,idxs)` = binCounts(x, 
+     idxs = idxs, bx = bx), `binCounts(x[idxs])` = binCounts(x[idxs], bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on double+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |binCounts_x_S      | 1.721702| 1.734296| 2.378972| 1.778023| 1.890157| 43.238174|
|2  |binCounts(x,idxs)  | 2.047993| 2.064621| 2.347209| 2.114218| 2.243110|  3.420587|
|3  |binCounts(x[idxs]) | 2.044619| 2.062356| 2.341375| 2.120579| 2.238595|  3.409154|


|   |expr               |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |binCounts_x_S      | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |binCounts(x,idxs)  | 1.189517| 1.190466| 0.9866488| 1.189084| 1.186732| 0.0791103|
|3  |binCounts(x[idxs]) | 1.187557| 1.189161| 0.9841963| 1.192661| 1.184343| 0.0788459|
_Figure: Benchmarking of binCounts_x_S(), binCounts(x,idxs)() and binCounts(x[idxs])() on double+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts_x_S,double,sorted,benchmark.png)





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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 5.48 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('binCounts_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:36:21 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



