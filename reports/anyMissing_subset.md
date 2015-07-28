





[matrixStats]: Benchmark report

---------------------------------------



# anyMissing() benchmarks on subsetted computation

This report benchmark the performance of anyMissing() on subsetted computation.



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  598983 32.0    1168576  62.5  1168576  62.5
Vcells 6367617 48.6   20339374 155.2 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.001749| 0.0018685| 0.0019888| 0.0019510| 0.0020715| 0.003466|
|2  |anyMissing(x,idxs)  | 0.003033| 0.0031535| 0.0032813| 0.0032525| 0.0033595| 0.004296|
|3  |anyMissing(x[idxs]) | 0.005837| 0.0060435| 0.0064256| 0.0061805| 0.0063050| 0.028118|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.734134| 1.687717| 1.649886| 1.667094| 1.621772| 1.239469|
|3  |anyMissing(x[idxs]) | 3.337336| 3.234413| 3.230951| 3.167863| 3.043688| 8.112522|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597716 32.0    1168576  62.5  1168576  62.5
Vcells 6370611 48.7   20339374 155.2 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.005372| 0.0056025| 0.0057349| 0.0056955| 0.0058545| 0.006580|
|2  |anyMissing(x,idxs)  | 0.017212| 0.0174170| 0.0176441| 0.0175900| 0.0177445| 0.019398|
|3  |anyMissing(x[idxs]) | 0.036572| 0.0371215| 0.0380012| 0.0374265| 0.0378145| 0.062279|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 3.204021| 3.108791| 3.076633| 3.088403| 3.030916| 2.948024|
|3  |anyMissing(x[idxs]) | 6.807893| 6.625881| 6.626345| 6.571241| 6.459049| 9.464894|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597728 32.0    1168576  62.5  1168576  62.5
Vcells 6434131 49.1   20339374 155.2 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.041249| 0.041609| 0.0423821| 0.0418305| 0.0421780| 0.060752|
|2  |anyMissing(x,idxs)  | 0.182303| 0.182619| 0.1840046| 0.1828195| 0.1831200| 0.262335|
|3  |anyMissing(x[idxs]) | 0.380096| 0.490177| 0.4801115| 0.4916065| 0.4944415| 0.733877|


|   |expr                |      min|       lq|      mean|    median|       uq|       max|
|:--|:-------------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |anyMissing_x_S      | 1.000000|  1.00000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |anyMissing(x,idxs)  | 4.419574|  4.38893|  4.341566|  4.370483|  4.34160|  4.318129|
|3  |anyMissing(x[idxs]) | 9.214672| 11.78055| 11.328173| 11.752346| 11.72273| 12.079882|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  597740 32.0    1168576  62.5  1168576  62.5
Vcells 7064139 53.9   20339374 155.2 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |anyMissing_x_S      | 0.394809| 0.407937| 0.4179722| 0.4157535| 0.422272| 0.479731|
|2  |anyMissing(x,idxs)  | 2.864712| 3.056290| 3.2937002| 3.2244815| 3.457224| 4.171500|
|3  |anyMissing(x[idxs]) | 6.139926| 6.313855| 7.2372846| 7.3440320| 7.734718| 9.845138|


|   |expr                |       min|        lq|     mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |anyMissing(x,idxs)  |  7.255944|  7.492063|  7.88019|  7.755753|  8.187196|  8.695498|
|3  |anyMissing(x[idxs]) | 15.551636| 15.477526| 17.31523| 17.664390| 18.316911| 20.522205|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597752   32    1168576  62.5  1168576  62.5
Vcells 13364360  102   20339374 155.2 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |        min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |anyMissing_x_S      |   3.974644|   3.979049|   4.076265|   3.984224|   4.094529|   4.51569|
|2  |anyMissing(x,idxs)  |  67.264952|  67.383020|  67.862109|  67.526352|  68.092595|  69.74383|
|3  |anyMissing(x[idxs]) | 115.069084| 116.184939| 120.121349| 117.220465| 118.421644| 160.66997|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x,idxs)  | 16.92352| 16.93445| 16.64811| 16.94843| 16.63014| 15.44478|
|3  |anyMissing(x[idxs]) | 28.95079| 29.19917| 29.46849| 29.42115| 28.92192| 35.58038|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n=10000000,benchmark.png)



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597773   32    1168576  62.5  1168576  62.5
Vcells 11921184   91   29728806 226.9 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.003339| 0.0034745| 0.0036073| 0.0035465| 0.0036950| 0.005111|
|2  |anyMissing(x,idxs)  | 0.004447| 0.0045700| 0.0047134| 0.0046900| 0.0047895| 0.005587|
|3  |anyMissing(x[idxs]) | 0.007553| 0.0077135| 0.0080545| 0.0078225| 0.0079640| 0.026518|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.331836| 1.315297| 1.306626| 1.322431| 1.296211| 1.093133|
|3  |anyMissing(x[idxs]) | 2.262055| 2.220032| 2.232837| 2.205696| 2.155345| 5.188417|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597776 32.0    1168576  62.5  1168576  62.5
Vcells 11930932 91.1   29728806 226.9 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.021018| 0.021251| 0.0214032| 0.021361| 0.0214820| 0.024537|
|2  |anyMissing(x,idxs)  | 0.030916| 0.031165| 0.0313741| 0.031300| 0.0314000| 0.033343|
|3  |anyMissing(x[idxs]) | 0.053070| 0.053734| 0.0546111| 0.054129| 0.0543625| 0.088777|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.470930| 1.466519| 1.465864| 1.465287| 1.461689| 1.358887|
|3  |anyMissing(x[idxs]) | 2.524979| 2.528540| 2.551543| 2.534011| 2.530607| 3.618087|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597788 32.0    1168576  62.5  1168576  62.5
Vcells 12025802 91.8   29728806 226.9 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.197143| 0.1976115| 0.1999138| 0.197944| 0.1987090| 0.225021|
|2  |anyMissing(x,idxs)  | 0.294938| 0.2952890| 0.3017916| 0.295826| 0.2965350| 0.472432|
|3  |anyMissing(x[idxs]) | 0.538541| 0.7034685| 0.6983461| 0.705621| 0.7090045| 0.796863|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 1.496061| 1.494291| 1.509609| 1.494493| 1.492308| 2.099502|
|3  |anyMissing(x[idxs]) | 2.731728| 3.559856| 3.493236| 3.564751| 3.568054| 3.541283|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597800   32    1168576  62.5  1168576  62.5
Vcells 12970810   99   29728806 226.9 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  1.958101|  1.967435|  2.012843|  1.983864|  2.023323|  2.231676|
|2  |anyMissing(x,idxs)  |  7.291187|  7.377772|  7.458312|  7.393828|  7.515456|  8.613957|
|3  |anyMissing(x[idxs]) | 12.274462| 12.328475| 12.690738| 12.406117| 13.016659| 14.044506|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 3.723601| 3.749945| 3.705361| 3.726984| 3.714412| 3.859860|
|3  |anyMissing(x[idxs]) | 6.268554| 6.266268| 6.304881| 6.253513| 6.433308| 6.293255|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   597812  32.0    1168576  62.5  1168576  62.5
Vcells 22421251 171.1   35754567 272.8 46931553 358.1
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x,idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  19.61126|  19.63620|  20.05325|  19.67459|  20.25353|  21.90180|
|2  |anyMissing(x,idxs)  |  83.78498|  83.91215|  84.36345|  84.02770|  84.60132|  86.68614|
|3  |anyMissing(x[idxs]) | 137.45993| 139.36384| 144.04126| 140.39864| 141.94488| 183.66979|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x,idxs)  | 4.272290| 4.273340| 4.206970| 4.270874| 4.177115| 3.957947|
|3  |anyMissing(x[idxs]) | 7.009235| 7.097293| 7.182937| 7.136039| 7.008403| 8.386061|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x,idxs)() and anyMissing(x[idxs])() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n=10000000,benchmark.png)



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
Total processing time was 51.5 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('anyMissing_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:36:07 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



