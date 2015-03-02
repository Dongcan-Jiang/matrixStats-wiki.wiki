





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
Ncells 1786556 95.5    3205452 171.2  2637877 140.9
Vcells 1802000 13.8   10002906  76.4 42431529 323.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                   |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|weightedMedian         | 0.077762| 0.1043230| 0.1201643| 0.1145250| 0.1331955| 0.176694|   100|a   |
|limma::weighted.median | 0.165531| 0.2198100| 0.2369208| 0.2388650| 0.2538785| 0.689838|   100| b  |
|cwhmisc::w.median      | 0.241367| 0.2746660| 0.3894972| 0.3439575| 0.3913065| 3.752531|   100|  c |
|laeken::weightedMedian | 0.231359| 0.3431875| 0.3923806| 0.3591630| 0.3970805| 1.876266|   100|  c |


|expr                   |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|limma::weighted.median | 2.128687| 2.107014| 1.971640| 2.085702| 1.906059|  3.904139|   100| b  |
|cwhmisc::w.median      | 3.103920| 2.632842| 3.241372| 3.003340| 2.937836| 21.237456|   100|  c |
|laeken::weightedMedian | 2.975219| 3.289663| 3.265366| 3.136110| 2.981186| 10.618731|   100|  c |
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786949 95.5    3205452 171.2  3110196 166.2
Vcells 1811935 13.9    6401859  48.9 42431529 323.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMedian         | 0.880005| 1.050155| 1.116148| 1.126569| 1.187391| 1.493622|   100|a   |
|2  |limma::weighted.median | 1.916301| 2.616532| 2.685297| 2.689866| 2.804197| 9.366698|   100| b  |
|4  |laeken::weightedMedian | 2.103004| 2.752229| 3.076275| 2.955100| 3.120630| 7.823418|   100|  c |
|3  |cwhmisc::w.median      | 2.311264| 3.160665| 3.336908| 3.210323| 3.390482| 9.202707|   100|  c |


|   |expr                   |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|2  |limma::weighted.median | 2.177602| 2.491567| 2.405861| 2.387663| 2.361646| 6.271130|   100| b  |
|4  |laeken::weightedMedian | 2.389764| 2.620783| 2.756154| 2.623098| 2.628140| 5.237883|   100|  c |
|3  |cwhmisc::w.median      | 2.626421| 3.009712| 2.989665| 2.849648| 2.855405| 6.161336|   100|  c |
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786961 95.5    3205452 171.2  3110196 166.2
Vcells 1902455 14.6    6401859  48.9 42431529 323.8
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |weightedMedian         | 11.14172| 11.35364| 12.63575| 12.29138| 13.40044|  19.2092|   100|a   |
|2  |limma::weighted.median | 30.80478| 35.47061| 44.47509| 38.33621| 44.42964| 324.6805|   100| b  |
|4  |laeken::weightedMedian | 31.53504| 35.19344| 41.25062| 38.76890| 43.44108| 119.6852|   100| b  |
|3  |cwhmisc::w.median      | 33.92290| 37.93701| 49.57266| 41.94091| 47.60089| 463.5249|   100| b  |


|   |expr                   |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|2  |limma::weighted.median | 2.764813| 3.124163| 3.519783| 3.118949| 3.315537| 16.902344|   100| b  |
|4  |laeken::weightedMedian | 2.830356| 3.099751| 3.264598| 3.154152| 3.241766|  6.230621|   100| b  |
|3  |cwhmisc::w.median      | 3.044674| 3.341397| 3.923208| 3.412221| 3.552190| 24.130360|   100| b  |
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
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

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
Total processing time was 24.15 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:51:12 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



