





[matrixStats]: Benchmark report

---------------------------------------



# varDiff() benchmarks on subsetted computation

This report benchmark the performance of varDiff() on subsetted computation.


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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742547 93.1    2637877 140.9  2637877 140.9
Vcells 2167807 16.6   16695165 127.4 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |varDiff_x_S      | 0.027302| 0.0282030| 0.0287384| 0.0285355| 0.029019| 0.037716|
|2  |varDiff(x,idxs)  | 0.031357| 0.0327010| 0.0333369| 0.0331135| 0.033587| 0.042188|
|3  |varDiff(x[idxs]) | 0.032222| 0.0331405| 0.0346477| 0.0336320| 0.033981| 0.089451|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.148524| 1.159487| 1.160011| 1.160432| 1.157414| 1.118570|
|3  |varDiff(x[idxs]) | 1.180207| 1.175070| 1.205621| 1.178602| 1.170991| 2.371699|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,integer,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742567 93.1    2637877 140.9  2637877 140.9
Vcells 2174680 16.6   10684905  81.6 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |varDiff_x_S      | 0.074168| 0.0754130| 0.0794015| 0.0778275| 0.0804710| 0.098011|
|2  |varDiff(x,idxs)  | 0.106015| 0.1072535| 0.1118011| 0.1103835| 0.1116530| 0.137890|
|3  |varDiff(x[idxs]) | 0.106376| 0.1078920| 0.1136284| 0.1111910| 0.1142165| 0.171430|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.429390| 1.422215| 1.408047| 1.418310| 1.387494| 1.406883|
|3  |varDiff(x[idxs]) | 1.434257| 1.430682| 1.431061| 1.428685| 1.419350| 1.749089|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,integer,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742579 93.1    2637877 140.9  2637877 140.9
Vcells 2238200 17.1    6838339  52.2 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |varDiff_x_S      | 0.525709| 0.5281385| 0.5362983| 0.5300670| 0.5324360| 0.609996|
|2  |varDiff(x,idxs)  | 0.866383| 0.8710610| 1.0208097| 0.8818620| 0.9070710| 3.116063|
|3  |varDiff(x[idxs]) | 0.870317| 0.8742045| 0.9749692| 0.8850845| 0.9065285| 2.896024|


|   |expr             |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.648028| 1.649304| 1.903437| 1.66368| 1.703625| 5.108333|
|3  |varDiff(x[idxs]) | 1.655511| 1.655256| 1.817961| 1.66976| 1.702606| 4.747611|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742591 93.1    2637877 140.9  2637877 140.9
Vcells 2868208 21.9    6838339  52.2 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|     mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |varDiff_x_S      |  5.139865|  5.161471| 10.79618|  5.341229|  6.963504| 128.5782|
|2  |varDiff(x,idxs)  | 10.498390| 11.420207| 12.22807| 12.378044| 12.511584|  15.2923|
|3  |varDiff(x[idxs]) | 10.507816| 11.732650| 14.69244| 12.407608| 12.646466| 132.7405|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |varDiff(x,idxs)  | 2.042542| 2.212588| 1.132629| 2.317452| 1.796737| 0.1189338|
|3  |varDiff(x[idxs]) | 2.044376| 2.273121| 1.360893| 2.322987| 1.816107| 1.0323713|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,integer,n=1000000,benchmark.png)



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742603 93.1    2637877 140.9  2637877 140.9
Vcells 2724972 20.8   13634639 104.1 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |varDiff_x_S      | 0.026413| 0.0274990| 0.0282023| 0.0281445| 0.0287150| 0.036698|
|2  |varDiff(x,idxs)  | 0.031661| 0.0324915| 0.0333113| 0.0332700| 0.0337805| 0.042546|
|3  |varDiff(x[idxs]) | 0.031548| 0.0328550| 0.0340878| 0.0335700| 0.0340955| 0.090119|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.198690| 1.181552| 1.181156| 1.182114| 1.176406| 1.159355|
|3  |varDiff(x[idxs]) | 1.194412| 1.194771| 1.208690| 1.192773| 1.187376| 2.455692|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,double,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742615 93.1    2637877 140.9  2637877 140.9
Vcells 2734682 20.9    8726168  66.6 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |varDiff_x_S      | 0.067194| 0.068199| 0.0687616| 0.0686275| 0.0691285| 0.072457|
|2  |varDiff(x,idxs)  | 0.100495| 0.101303| 0.1025846| 0.1015010| 0.1021615| 0.126695|
|3  |varDiff(x[idxs]) | 0.100742| 0.101565| 0.1034578| 0.1020790| 0.1026790| 0.162608|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.495595| 1.485403| 1.491888| 1.479013| 1.477849| 1.748554|
|3  |varDiff(x[idxs]) | 1.499271| 1.489245| 1.504587| 1.487436| 1.485335| 2.244200|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,double,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742627 93.1    2637877 140.9  2637877 140.9
Vcells 2829491 21.6    8726168  66.6 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |varDiff_x_S      | 0.452231| 0.4682980| 0.5455255| 0.4931575| 0.5081995| 2.331985|
|2  |varDiff(x,idxs)  | 0.816955| 0.8307265| 0.9269753| 0.8652340| 0.9118635| 2.992522|
|3  |varDiff(x[idxs]) | 0.818577| 0.8362295| 0.9190644| 0.8666605| 0.9064615| 2.836035|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |varDiff(x,idxs)  | 1.806499| 1.773927| 1.699234| 1.754478| 1.794302| 1.283251|
|3  |varDiff(x[idxs]) | 1.810086| 1.785678| 1.684732| 1.757371| 1.783673| 1.216146|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,double,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742639 93.1    2637877 140.9  2637877 140.9
Vcells 3774863 28.8    8726168  66.6 86222569 657.9
> stats <- microbenchmark(varDiff_x_S = varDiff(x_S), `varDiff(x,idxs)` = varDiff(x, idxs = idxs), 
+     `varDiff(x[idxs])` = varDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|       lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |varDiff_x_S      |  4.582899|  4.60085|  4.960098|  4.618676|  4.748776|   6.772868|
|2  |varDiff(x,idxs)  | 14.645963| 14.87888| 18.692522| 16.583346| 17.366398| 140.481716|
|3  |varDiff(x[idxs]) | 14.654301| 14.96145| 18.670300| 16.697520| 17.236345| 139.335125|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |varDiff(x,idxs)  | 3.195786| 3.233941| 3.768579| 3.590498| 3.657026| 20.74184|
|3  |varDiff(x[idxs]) | 3.197605| 3.251887| 3.764099| 3.615218| 3.629639| 20.57254|
_Figure: Benchmarking of varDiff_x_S(), varDiff(x,idxs)() and varDiff(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff_x_S,double,n=1000000,benchmark.png)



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
Total processing time was 13.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('varDiff_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-28 00:13:21 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



