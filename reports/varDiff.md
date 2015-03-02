





[matrixStats]: Benchmark report

---------------------------------------



# varDiff() benchmarks

This report benchmark the performance of varDiff() against alternative methods.

## Alternative methods

* N/A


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

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |var     | 0.031567| 0.033877| 0.0360827| 0.0350320| 0.038304| 0.043116|   100|a   |
|3  |diff    | 0.031567| 0.033492| 0.0372491| 0.0377270| 0.038881| 0.086615|   100|a   |
|1  |varDiff | 0.041576| 0.044655| 0.0510997| 0.0469655| 0.050815| 0.403047|   100| b  |


|   |expr    |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |diff    | 1.000000| 0.9886354| 1.032325| 1.076930| 1.015064| 2.008883|   100|a   |
|1  |varDiff | 1.317072| 1.3181510| 1.416182| 1.340646| 1.326624| 9.347968|   100| b  |
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |var     | 0.098549| 0.1085580| 0.1581554| 0.1549445| 0.1726525| 0.675980|   100|a   |
|1  |varDiff | 0.125881| 0.1306925| 0.1892943| 0.2019095| 0.2215420| 0.314893|   100| b  |
|3  |diff    | 0.208646| 0.2906410| 0.3116442| 0.3239395| 0.3520415| 0.414596|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |var     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |varDiff | 1.277344| 1.203896| 1.196888| 1.303109| 1.283167| 0.4658318|   100| b  |
|3  |diff    | 2.117180| 2.677288| 1.970493| 2.090681| 2.039018| 0.6133258|   100|  c |
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 0.759900| 0.8134085| 1.182587| 1.098659| 1.326552| 5.625716|   100|a   |
|1  |varDiff | 0.985098| 1.0116595| 1.370787| 1.103086| 1.591400| 4.287232|   100|a   |
|3  |diff    | 2.034097| 2.0504575| 2.989818| 2.979351| 3.264025| 7.577047|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |var     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |varDiff | 1.296352| 1.243729| 1.159143| 1.004029| 1.199651| 0.7620776|   100|a   |
|3  |diff    | 2.676796| 2.520821| 2.528202| 2.711807| 2.460533| 1.3468591|   100| b  |
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     |  9.701993| 13.21604| 17.67760| 14.70832| 16.33148| 301.2422|   100|a   |
|1  |varDiff | 11.979765| 16.41501| 30.78389| 18.53360| 22.11502| 325.0931|   100|ab  |
|3  |diff    | 24.577379| 29.39046| 41.89348| 33.89884| 37.20829| 320.6685|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |varDiff | 1.234774| 1.242052| 1.741407| 1.260076| 1.354135| 1.079175|   100|ab  |
|3  |diff    | 2.533230| 2.223847| 2.369863| 2.304740| 2.278318| 1.064487|   100| b  |
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=1000000,benchmark.png)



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

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |var     | 0.046965| 0.0504300| 0.0525087| 0.0513925| 0.055434| 0.061209|   100|a   |
|3  |diff    | 0.040806| 0.0575515| 0.0598382| 0.0594765| 0.061786| 0.112793|   100| b  |
|1  |varDiff | 0.065443| 0.0677530| 0.0716486| 0.0692930| 0.072372| 0.202102|   100|  c |


|   |expr    |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |diff    | 0.8688598| 1.141215| 1.139587| 1.157299| 1.114587| 1.842752|   100| b  |
|1  |varDiff | 1.3934419| 1.343506| 1.364509| 1.348310| 1.305552| 3.301835|   100|  c |
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |var     | 0.118182| 0.1470530| 0.1545560| 0.1516725| 0.1597560| 0.260230|   100|a   |
|1  |varDiff | 0.155907| 0.1901680| 0.2004772| 0.1953650| 0.2042185| 0.306424|   100| b  |
|3  |diff    | 0.229048| 0.2681215| 0.2930202| 0.2823645| 0.2966080| 0.535857|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |varDiff | 1.319211| 1.293194| 1.297117| 1.288071| 1.278315| 1.177512|   100| b  |
|3  |diff    | 1.938095| 1.823298| 1.895884| 1.861672| 1.856631| 2.059167|   100|  c |
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|varDiff | 0.817643| 0.873654| 1.2170633| 0.964695| 1.520954| 6.187749|   100| b  |
|var     | 0.598604| 0.622471| 0.9143472| 0.967005| 1.163716| 1.244172|   100|a   |
|diff    | 1.610648| 1.684559| 2.5243742| 2.430407| 2.756848| 7.226355|   100|  c |


|expr    |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:-------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|varDiff | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100| b  |
|var     | 0.7321092| 0.7124914| 0.7512733| 1.002395| 0.7651227| 0.2010702|   100|a   |
|diff    | 1.9698670| 1.9281758| 2.0741520| 2.519353| 1.8125784| 1.1678488|   100|  c |
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |var     |  7.294876|  8.846048| 10.35845| 10.45323| 11.80981|  17.22322|   100|a   |
|1  |varDiff | 10.578533| 13.822731| 27.47037| 15.09462| 17.83568| 364.22447|   100|a   |
|3  |diff    | 19.755062| 28.023294| 53.98266| 30.30684| 32.47875| 347.08209|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |var     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |varDiff | 1.450132| 1.562588| 2.651978| 1.444015| 1.510243| 21.14729|   100|a   |
|3  |diff    | 2.708074| 3.167889| 5.211463| 2.899280| 2.750151| 20.15198|   100| b  |
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=1000000,benchmark.png)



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
Total processing time was 33.46 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('varDiff')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:49:59 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



