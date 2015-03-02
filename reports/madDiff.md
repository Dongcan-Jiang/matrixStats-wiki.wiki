





[matrixStats]: Benchmark report

---------------------------------------



# madDiff() benchmarks

This report benchmark the performance of madDiff() against alternative methods.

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
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |diff    | 0.031567| 0.0477350| 0.0526896| 0.0513925| 0.0577440| 0.089696|   100|a   |
|1  |madDiff | 0.114332| 0.1639910| 0.1742888| 0.1701500| 0.1818915| 0.663276|   100| b  |
|2  |mad     | 0.162837| 0.2323205| 0.2404739| 0.2411745| 0.2654270| 0.357239|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |madDiff | 3.621884| 3.435446| 3.307841| 3.310794| 3.149964| 7.394711|   100| b  |
|2  |mad     | 5.158457| 4.866880| 4.563973| 4.692796| 4.596616| 3.982775|   100|  c |
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |diff    | 0.208261| 0.2404045| 0.2809095| 0.2790925| 0.3104665| 0.444622|   100|a   |
|1  |madDiff | 0.490047| 0.5054450| 0.6053909| 0.5437480| 0.6220865| 4.067038|   100| b  |
|2  |mad     | 0.862682| 0.8880895| 1.0139077| 0.9691220| 1.1065505| 1.474374|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |madDiff | 2.353043| 2.102477| 2.155110| 1.948272| 2.003715| 9.147181|   100| b  |
|2  |mad     | 4.142312| 3.694147| 3.609375| 3.472404| 3.564154| 3.316017|   100|  c |
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |diff    | 2.036407| 2.767049|  3.316652|  2.968187|  3.318110|  9.486804|   100|a   |
|1  |madDiff | 4.125936| 4.618485|  5.678494|  5.233834|  6.023758| 12.464037|   100| b  |
|2  |mad     | 7.802630| 9.872720| 10.989086| 10.806619| 12.048286| 16.715082|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |madDiff | 2.026086| 1.669101| 1.712116| 1.763310| 1.815418| 1.313829|   100| b  |
|2  |mad     | 3.831567| 3.567960| 3.313307| 3.640815| 3.631069| 1.761930|   100|  c |
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |diff    | 23.03987| 28.32125|  35.22305|  31.52965|  34.86700| 321.9565|   100|a   |
|1  |madDiff | 58.53300| 64.78311| 109.51225|  69.22086|  75.09064| 409.1932|   100| b  |
|2  |mad     | 84.39998| 96.25502| 135.78218| 103.62688| 113.29288| 432.5064|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |madDiff | 2.540509| 2.287438| 3.109108| 2.195422| 2.153630| 1.270958|   100| b  |
|2  |mad     | 3.663213| 3.398686| 3.854924| 3.286649| 3.249286| 1.343369|   100| b  |
_Figure: Benchmarking of madDiff(), mad() and diff() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,integer,n=1000000,benchmark.png)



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
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |diff    | 0.024638| 0.0340690| 0.0455794| 0.0467725| 0.0511995| 0.079687|   100|a   |
|1  |madDiff | 0.163221| 0.1730375| 0.2308115| 0.2492585| 0.2583050| 0.423451|   100| b  |
|2  |mad     | 0.187858| 0.2636940| 0.2696650| 0.2837120| 0.2987250| 0.431149|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |madDiff | 6.624767| 5.079031| 5.063942| 5.329168| 5.045069| 5.313928|   100| b  |
|2  |mad     | 7.624726| 7.739998| 5.916376| 6.065786| 5.834530| 5.410531|   100|  c |
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|3  |diff    | 0.157447| 0.2228895| 0.3006576| 0.2665815| 0.283904| 4.821933|   100|a   |
|2  |mad     | 1.081336| 1.4376110| 1.5353817| 1.5159495| 1.719205| 4.580567|   100| b  |
|1  |madDiff | 1.228003| 1.2690015| 1.7251717| 1.6872535| 1.928043| 6.418337|   100|  c |


|   |expr    |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|2  |mad     | 6.867936| 6.449882| 5.106745| 5.686627| 6.055584| 0.9499441|   100| b  |
|1  |madDiff | 7.799469| 5.693411| 5.737994| 6.329222| 6.791178| 1.3310714|   100|  c |
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:-------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|3  |diff    |  1.639519|  2.282392|  2.871102|  2.581309|  2.770129|  11.25336|   100|a   |
|1  |madDiff |  9.057196| 12.679611| 17.263980| 14.205568| 16.381135| 299.90561|   100| b  |
|2  |mad     | 11.505501| 14.734687| 16.934590| 16.653682| 18.305903|  38.46420|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |madDiff | 5.524301| 5.555405| 6.013015| 5.503243| 5.913492| 26.65032|   100| b  |
|2  |mad     | 7.017608| 6.455809| 5.898289| 6.451643| 6.608322|  3.41802|   100| b  |
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(madDiff = madDiff(x), mad = mad(x), diff = diff(x), unit = "ms")
```

_Table: Benchmarking of madDiff(), mad() and diff() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|3  |diff    | 23.13842|  29.21319|  93.03212|  33.34663|  38.84954| 338.0645|   100|a   |
|2  |mad     | 97.67934| 107.25411| 158.96613| 113.13274| 123.04915| 434.6853|   100| b  |
|1  |madDiff | 98.10241| 111.00183| 192.33639| 119.94585| 376.70410| 413.6025|   100| b  |


|   |expr    |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|2  |mad     | 4.221521| 3.671428| 1.708723| 3.392629| 3.167326| 1.285805|   100| b  |
|1  |madDiff | 4.239806| 3.799717| 2.067419| 3.596941| 9.696487| 1.223442|   100| b  |
_Figure: Benchmarking of madDiff(), mad() and diff() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff,double,n=1000000,benchmark.png)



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
Total processing time was 1.54 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('madDiff')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:40:02 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



