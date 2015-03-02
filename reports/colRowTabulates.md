





[matrixStats]: Benchmark report

---------------------------------------



# colTabulates() and rowTabulates() benchmarks

This report benchmark the performance of colTabulates() and rowTabulates() against alternative methods.

## Alternative methods

* ???


## Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = "integer", range = c(-10, 10))
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  805349 43.1    1442291 77.1  1442291  77.1
Vcells 1166900  9.0    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803642 43.0    1442291 77.1  1442291  77.1
Vcells 1161335  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|      mean|   median|       uq|      max| neval|
|:------------|-------:|--------:|---------:|--------:|--------:|--------:|-----:|
|colTabulates | 0.25638| 0.265619| 0.3467328| 0.278323| 0.406128| 0.990102|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|  median|        uq|      max| neval|
|:------------|--------:|--------:|---------:|-------:|---------:|--------:|-----:|
|rowTabulates | 0.316433| 0.399391| 0.4364963| 0.40709| 0.4629075| 1.065939|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 10x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x10,benchmark.png)
![](figures/rowTabulates,10x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|      lq|     mean|  median|       uq|      max| neval|cld |
|:------------|-------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|colTabulates | 256.380| 265.619| 346.7328| 278.323| 406.1280|  990.102|   100|a   |
|rowTabulates | 316.433| 399.391| 436.4963| 407.090| 462.9075| 1065.939|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowTabulates | 1.234234| 1.503624| 1.258884| 1.462653| 1.139807| 1.076595|   100| b  |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803771 43.0    1442291 77.1  1442291  77.1
Vcells 1162315  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803765   43    1442291 77.1  1442291  77.1
Vcells 1167358    9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max| neval|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colTabulates | 0.908107| 0.997224| 1.297072| 1.209141| 1.375249| 4.528213|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max| neval|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowTabulates | 0.921966| 1.610456| 1.704527| 1.671086| 1.739992| 6.865652|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 100x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x100,benchmark.png)
![](figures/rowTabulates,100x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colTabulates | 908.107|  997.224| 1297.072| 1209.141| 1375.248| 4528.213|   100|a   |
|rowTabulates | 921.966| 1610.456| 1704.527| 1671.085| 1739.992| 6865.652|   100| b  |


|expr         |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowTabulates | 1.015261| 1.614939| 1.314134| 1.382043| 1.26522| 1.516195|   100| b  |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803798 43.0    1442291 77.1  1442291  77.1
Vcells 1162324  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803801   43    1442291 77.1  1442291  77.1
Vcells 1167382    9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max| neval|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colTabulates | 0.814949| 1.066901| 1.207655| 1.158135| 1.348686| 5.972945|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max| neval|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowTabulates | 0.96893| 0.991642| 1.104857| 1.003768| 1.041686| 4.294931|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 1000x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x10,benchmark.png)
![](figures/rowTabulates,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowTabulates | 968.930|  991.642| 1104.857| 1003.768| 1041.686| 4294.931|   100|a   |
|1  |colTabulates | 814.949| 1066.900| 1207.655| 1158.134| 1348.687| 5972.945|   100|a   |


|   |expr         |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowTabulates | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colTabulates | 0.8410814| 1.075893| 1.093042| 1.153787| 1.294715| 1.390696|   100|a   |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803843 43.0    1442291 77.1  1442291  77.1
Vcells 1162826  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803837   43    1442291 77.1  1442291  77.1
Vcells 1167869    9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|     uq|      max| neval|
|:------------|--------:|--------:|--------:|--------:|------:|--------:|-----:|
|colTabulates | 1.503246| 2.019277| 2.379497| 2.201937| 2.3794| 8.449738|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|  median|      uq|      max| neval|
|:------------|--------:|--------:|--------:|-------:|-------:|--------:|-----:|
|rowTabulates | 1.409317| 2.000028| 2.212808| 2.09107| 2.27758| 6.926861|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 10x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x1000,benchmark.png)
![](figures/rowTabulates,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowTabulates | 1.409317| 2.000028| 2.212808| 2.091070| 2.27758| 6.926861|   100|a   |
|1  |colTabulates | 1.503246| 2.019277| 2.379497| 2.201937| 2.37940| 8.449738|   100|a   |


|   |expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colTabulates | 1.066649| 1.009624| 1.075329| 1.053019| 1.044705| 1.219851|   100|a   |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803879 43.0    1442291 77.1  1442291  77.1
Vcells 1163150  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803873 43.0    1442291 77.1  1442291  77.1
Vcells 1213193  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max| neval|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colTabulates | 7.247912| 9.117441| 11.36854| 10.38625| 13.03666| 31.19435|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|     max| neval|
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|
|rowTabulates | 7.279093| 10.02073| 12.73642| 11.68027| 14.56261| 34.8133|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 100x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x1000,benchmark.png)
![](figures/rowTabulates,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|colTabulates | 7.247912|  9.117441| 11.36854| 10.38625| 13.03666| 31.19435|   100|a   |
|rowTabulates | 7.279093| 10.020734| 12.73642| 11.68027| 14.56261| 34.81330|   100| b  |


|expr         |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowTabulates | 1.004302| 1.099073| 1.120321| 1.12459| 1.117051| 1.116013|   100| b  |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803915 43.0    1442291 77.1  1442291  77.1
Vcells 1163558  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  803909 43.0    1442291 77.1  1442291  77.1
Vcells 1213601  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max| neval|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colTabulates | 6.38908| 8.435687| 11.69135| 9.897165| 11.49588| 148.1272|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|colTabulates |   1|  1|    1|      1|  1|   1|   100|
_Table: Benchmarking of rowTabulates() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max| neval|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowTabulates | 6.84525| 9.116863| 10.94642| 10.33717| 12.43112| 17.59432|   100|


|expr         | min| lq| mean| median| uq| max| neval|
|:------------|---:|--:|----:|------:|--:|---:|-----:|
|rowTabulates |   1|  1|    1|      1|  1|   1|   100|
_Figure: Benchmarking of colTabulates() on 1000x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x100,benchmark.png)
![](figures/rowTabulates,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|    median|       uq|       max| neval|cld |
|:------------|-------:|--------:|--------:|---------:|--------:|---------:|-----:|:---|
|colTabulates | 6.38908| 8.435687| 11.69135|  9.897165| 11.49588| 148.12716|   100|a   |
|rowTabulates | 6.84525| 9.116863| 10.94642| 10.337167| 12.43112|  17.59432|   100|a   |


|expr         |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colTabulates | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowTabulates | 1.071398| 1.080749| 0.9362835| 1.044457| 1.081355| 0.1187785|   100|a   |
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         BiocGenerics_0.13.6 splines_3.2.0      
 [4] MASS_7.3-39         munsell_0.4.2       lattice_0.20-30    
 [7] colorspace_1.2-4    R.cache_0.11.1-9000 multcomp_1.3-9     
[10] stringr_0.6.2       plyr_1.8.1          tools_3.2.0        
[13] parallel_3.2.0      grid_3.2.0          Biobase_2.27.2     
[16] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[19] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[22] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[25] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[28] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[31] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 23.24 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colTabulates')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:32:51 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



