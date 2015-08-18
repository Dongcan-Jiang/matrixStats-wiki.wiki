





[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks

This report benchmark the performance of colCounts() and rowCounts() against alternative methods.

## Alternative methods

* colSums() and rowSums()
* apply() + sum()



## Data type "logical"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.005310| 0.006250| 0.0091074| 0.0078070| 0.0086035| 0.168565|
|2  |colSums   | 0.007470| 0.008475| 0.0094131| 0.0095345| 0.0098395| 0.018771|
|3  |apply+sum | 0.041059| 0.042827| 0.0441816| 0.0438870| 0.0444835| 0.088005|


|   |expr      |      min|      lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   | 1.406780| 1.35600| 1.033572| 1.221276| 1.143663| 0.1113576|
|3  |apply+sum | 7.732392| 6.85232| 4.851196| 5.621493| 5.170396| 0.5220835|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.004849| 0.0058355| 0.0082373| 0.0065570| 0.0076315| 0.159625|
|2  |rowSums   | 0.005998| 0.0069665| 0.0079752| 0.0077960| 0.0084035| 0.017565|
|3  |apply+sum | 0.036346| 0.0380760| 0.0397196| 0.0389935| 0.0400075| 0.076260|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   | 1.236956| 1.193814| 0.9681741| 1.188958| 1.101160| 0.1100392|
|3  |apply+sum | 7.495566| 6.524891| 4.8219069| 5.946851| 5.242416| 0.4777447|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|     max|
|:--|:---------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowCounts | 4.849| 5.8355| 8.23732|  6.557| 7.6315| 159.625|
|1  |colCounts | 5.310| 6.2500| 9.10736|  7.807| 8.6035| 168.565|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.095071| 1.071031| 1.105622| 1.190636| 1.127367| 1.056006|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.040286| 0.0448280| 0.0475773| 0.0477790| 0.0492265| 0.073517|
|2  |colSums   | 0.087062| 0.0885470| 0.1382071| 0.0901400| 0.0910390| 2.509038|
|3  |apply+sum | 0.382269| 0.3919285| 0.4024467| 0.3983665| 0.4035620| 0.469697|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 2.161098| 1.975261| 2.904895| 1.886603| 1.849390| 34.128678|
|3  |apply+sum | 9.488879| 8.742940| 8.458794| 8.337690| 8.198064|  6.388958|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.041710| 0.0444740| 0.0473127| 0.0470855| 0.0488225| 0.069275|
|2  |rowSums   | 0.105772| 0.1072445| 0.1373823| 0.1082890| 0.1142365| 2.462246|
|3  |apply+sum | 0.384954| 0.3909660| 0.4235851| 0.3950260| 0.4030220| 2.799062|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowSums   | 2.535891| 2.411398| 2.903712| 2.299838| 2.339833| 35.54307|
|3  |apply+sum | 9.229297| 8.790889| 8.952891| 8.389547| 8.254841| 40.40508|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCounts | 41.710| 44.474| 47.31266| 47.0855| 48.8225| 69.275|
|1  |colCounts | 40.286| 44.828| 47.57731| 47.7790| 49.2265| 73.517|


|   |expr      |       min|      lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 0.9658595| 1.00796| 1.005594| 1.014728| 1.008275| 1.061234|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.039667| 0.0429680| 0.0459307| 0.0451150| 0.0476165| 0.082996|
|2  |colSums   | 0.086292| 0.0873745| 0.0919209| 0.0882485| 0.0898405| 0.128925|
|3  |apply+sum | 0.204596| 0.2079740| 0.2374904| 0.2094825| 0.2129410| 1.512796|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 2.175410| 2.033478| 2.001294| 1.956079| 1.886751|  1.553388|
|3  |apply+sum | 5.157839| 4.840207| 5.170621| 4.643300| 4.472000| 18.227336|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.040941| 0.0444505| 0.0474832| 0.046677| 0.0496495| 0.075241|
|2  |rowSums   | 0.106859| 0.1078370| 0.1131405| 0.108870| 0.1115355| 0.143286|
|3  |apply+sum | 0.204252| 0.2081870| 0.2386046| 0.211166| 0.2140135| 1.522066|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 2.610073| 2.426002| 2.382749| 2.332412| 2.246458|  1.904361|
|3  |apply+sum | 4.988935| 4.683569| 5.025033| 4.523984| 4.310486| 20.229210|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 39.667| 42.9680| 45.93074| 45.115| 47.6165| 82.996|
|2  |rowCounts | 40.941| 44.4505| 47.48319| 46.677| 49.6495| 75.241|


|   |expr      |      min|       lq|   mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.032117| 1.034502| 1.0338| 1.034623| 1.042695| 0.9065618|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.042342| 0.0469035| 0.0528494| 0.0509635| 0.0574785| 0.076011|
|2  |colSums   | 0.089336| 0.0915760| 0.0977049| 0.0938135| 0.0993615| 0.146127|
|3  |apply+sum | 2.017680| 2.0660650| 2.1828257| 2.1361900| 2.2224785| 3.360357|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  2.109867|  1.952434|  1.848744|  1.840798|  1.728673|  1.922445|
|3  |apply+sum | 47.651977| 44.049271| 41.302776| 41.916077| 38.666258| 44.208825|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.041970| 0.045188| 0.0500976| 0.0490595| 0.0524055| 0.071090|
|2  |rowSums   | 0.106436| 0.107706| 0.1142031| 0.1087205| 0.1126445| 0.143665|
|3  |apply+sum | 1.985602| 2.068837| 2.1622803| 2.1071340| 2.1615165| 3.298346|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  2.536002|  2.383509|  2.279615|  2.216095|  2.149479|  2.020889|
|3  |apply+sum | 47.310031| 45.782874| 43.161389| 42.950580| 41.245986| 46.396765|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCounts | 41.970| 45.1880| 50.09756| 49.0595| 52.4055| 71.090|
|1  |colCounts | 42.342| 46.9035| 52.84937| 50.9635| 57.4785| 76.011|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colCounts | 1.008863| 1.037964| 1.054929| 1.03881| 1.096803| 1.069222|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colCounts | 0.418970| 0.4310465| 0.4424784| 0.440439| 0.4529555|  0.510831|
|2  |colSums   | 0.792816| 0.8051415| 1.0591256| 0.817528| 0.8304535|  3.220430|
|3  |apply+sum | 3.665633| 3.7489625| 4.6521724| 3.831777| 4.0617625| 45.175339|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.892298| 1.867876|  2.393621| 1.856166| 1.833411|  6.304296|
|3  |apply+sum | 8.749154| 8.697351| 10.513897| 8.699903| 8.967244| 88.434999|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCounts | 0.412446| 0.4170135| 0.4360724| 0.433792| 0.446605| 0.497789|
|2  |rowSums   | 0.986772| 0.9965610| 1.2623275| 1.015245| 1.077300| 3.166703|
|3  |apply+sum | 3.681555| 3.7909990| 4.4046985| 3.919385| 4.432232| 6.560104|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 2.392488| 2.389757|  2.894766| 2.340396| 2.412200|  6.361537|
|3  |apply+sum | 8.926150| 9.090830| 10.100842| 9.035170| 9.924279| 13.178483|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowCounts | 412.446| 417.0135| 436.0724| 433.792| 446.6050| 497.789|
|1  |colCounts | 418.970| 431.0465| 442.4784| 440.439| 452.9555| 510.831|


|   |expr      |      min|       lq|    mean|   median|      uq|    max|
|:--|:---------|--------:|--------:|-------:|--------:|-------:|------:|
|2  |rowCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.0000|
|1  |colCounts | 1.015818| 1.033651| 1.01469| 1.015323| 1.01422| 1.0262|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.413381| 0.4241060| 0.4424786| 0.4396830| 0.4581015| 0.496138|
|2  |colSums   | 0.790737| 0.8026445| 1.0463799| 0.8247135| 0.8782600| 2.311764|
|3  |apply+sum | 1.877379| 1.9152735| 2.1749712| 1.9746665| 2.0912160| 3.490716|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   | 1.912853| 1.892556| 2.364815| 1.875700| 1.917173| 4.659518|
|3  |apply+sum | 4.541522| 4.516025| 4.915427| 4.491114| 4.564962| 7.035776|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts | 0.417164| 0.4215805| 0.4357646| 0.4292835| 0.4384675|  0.555663|
|2  |rowSums   | 0.991657| 0.9978665| 1.5784068| 1.0223880| 1.0804190| 42.408566|
|3  |apply+sum | 1.892324| 1.9134455| 2.2407818| 1.9533080| 2.0942130|  3.686672|


|   |expr      |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.000000|
|2  |rowSums   | 2.377139| 2.366966| 3.622155| 2.381615| 2.46408| 76.320658|
|3  |apply+sum | 4.536163| 4.538743| 5.142184| 4.550159| 4.77621|  6.634726|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCounts | 417.164| 421.5805| 435.7646| 429.2835| 438.4675| 555.663|
|1  |colCounts | 413.381| 424.1060| 442.4785| 439.6830| 458.1015| 496.138|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 0.9909316| 1.005991| 1.015407| 1.024225| 1.044779| 0.8928757|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x100,benchmark.png)



## Data type "integer"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.004859| 0.0055665| 0.0069071| 0.0068285| 0.0077040| 0.024684|
|2  |colSums   | 0.006680| 0.0077710| 0.0084990| 0.0086160| 0.0089450| 0.016536|
|3  |apply+sum | 0.036394| 0.0376225| 0.0389455| 0.0385395| 0.0393685| 0.079962|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   | 1.374769| 1.396030| 1.230477| 1.261770| 1.161085| 0.6699076|
|3  |apply+sum | 7.490018| 6.758735| 5.638510| 5.643919| 5.110138| 3.2394263|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.004812| 0.0057850| 0.0068593| 0.0065635| 0.0076185| 0.024007|
|2  |rowSums   | 0.006088| 0.0067475| 0.0079023| 0.0079105| 0.0083420| 0.016248|
|3  |apply+sum | 0.035890| 0.0371280| 0.0386445| 0.0380435| 0.0390985| 0.078787|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   | 1.265170| 1.166379| 1.152057| 1.205226| 1.094966| 0.6768026|
|3  |apply+sum | 7.458437| 6.417978| 5.633907| 5.796221| 5.132047| 3.2818345|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCounts | 4.812| 5.7850| 6.85927| 6.5635| 7.6185| 24.007|
|1  |colCounts | 4.859| 5.5665| 6.90706| 6.8285| 7.7040| 24.684|


|   |expr      |      min|        lq|     mean|   median|       uq|    max|
|:--|:---------|--------:|---------:|--------:|--------:|--------:|------:|
|2  |rowCounts | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000|
|1  |colCounts | 1.009767| 0.9622299| 1.006967| 1.040375| 1.011223| 1.0282|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.017424| 0.019587| 0.0216401| 0.0210815| 0.0223335| 0.045427|
|2  |colSums   | 0.086931| 0.090501| 0.1459738| 0.0962615| 0.0988650| 2.576696|
|3  |apply+sum | 0.377966| 0.398042| 0.4165536| 0.4202280| 0.4260690| 0.550379|


|   |expr      |       min|        lq|      mean|   median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|
|2  |colSums   |  4.989153|  4.620463|  6.745527|  4.56616|  4.426758| 56.72169|
|3  |apply+sum | 21.692263| 20.321744| 19.249164| 19.93350| 19.077574| 12.11568|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020200| 0.0210445| 0.0232899| 0.0229365| 0.0237545| 0.057071|
|2  |rowSums   | 0.106087| 0.1069260| 0.1376148| 0.1078865| 0.1106645| 2.516110|
|3  |apply+sum | 0.374692| 0.3792185| 0.4122264| 0.3867580| 0.3930230| 2.718462|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  5.251832|  5.080947|  5.908776|  4.703704|  4.658675| 44.08736|
|3  |apply+sum | 18.549109| 18.019839| 17.699794| 16.862119| 16.545202| 47.63298|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 17.424| 19.5870| 21.64009| 21.0815| 22.3335| 45.427|
|2  |rowCounts | 20.200| 21.0445| 23.28990| 22.9365| 23.7545| 57.071|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.15932| 1.074412| 1.076239| 1.087992| 1.063626| 1.256323|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts | 0.016591| 0.0171350| 0.0190634| 0.0193660| 0.019808| 0.036997|
|2  |colSums   | 0.086403| 0.0876060| 0.1084011| 0.0886250| 0.096156| 1.394992|
|3  |apply+sum | 0.203707| 0.2059735| 0.2238924| 0.2082735| 0.213224| 1.475288|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  5.207823|  5.112693|  5.686333|  4.576319|  4.854402| 37.70554|
|3  |apply+sum | 12.278163| 12.020630| 11.744591| 10.754596| 10.764540| 39.87588|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020006| 0.0206375| 0.0227705| 0.0228305| 0.0233415| 0.044631|
|2  |rowSums   | 0.106682| 0.1075020| 0.1132720| 0.1083185| 0.1112995| 0.142961|
|3  |apply+sum | 0.202614| 0.2051990| 0.2369341| 0.2074390| 0.2122675| 1.522832|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts |  1.00000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   |  5.33250| 5.209061|  4.974497| 4.744465| 4.768310|  3.203177|
|3  |apply+sum | 10.12766| 9.943016| 10.405291| 9.086047| 9.093996| 34.120499|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 16.591| 17.1350| 19.06345| 19.3660| 19.8080| 36.997|
|2  |rowCounts | 20.006| 20.6375| 22.77054| 22.8305| 23.3415| 44.631|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.205834| 1.204406| 1.194461| 1.178896| 1.178387| 1.206341|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.017751| 0.0186475| 0.0228512| 0.0210810| 0.0238915| 0.041543|
|2  |colSums   | 0.089112| 0.0903320| 0.0961726| 0.0919105| 0.0962815| 0.197972|
|3  |apply+sum | 1.877668| 1.9645425| 2.0873335| 2.0045045| 2.0591145| 6.178831|


|   |expr      |        min|         lq|      mean|    median|        uq|        max|
|:--|:---------|----------:|----------:|---------:|---------:|---------:|----------:|
|1  |colCounts |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colSums   |   5.020111|   4.844188|  4.208637|  4.359874|  4.029948|   4.765472|
|3  |apply+sum | 105.778153| 105.351522| 91.344432| 95.085836| 86.186070| 148.733385|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020124| 0.020954| 0.0252081| 0.0233390| 0.0255540| 0.062277|
|2  |rowSums   | 0.106597| 0.107705| 0.1140639| 0.1090645| 0.1139855| 0.167825|
|3  |apply+sum | 1.881510| 1.967135| 2.0538170| 1.9990170| 2.0545240| 3.063932|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  5.297008|  5.140069|  4.524885|  4.673058|  4.460574|  2.694815|
|3  |apply+sum | 93.495826| 93.878758| 81.474391| 85.651356| 80.399311| 49.198452|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 17.751| 18.6475| 22.85124| 21.081| 23.8915| 41.543|
|2  |rowCounts | 20.124| 20.9540| 25.20813| 23.339| 25.5540| 62.277|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.133683| 1.12369| 1.103141| 1.107111| 1.069585| 1.499097|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.127894| 0.1315985| 0.1406959| 0.1378130| 0.1490005| 0.169753|
|2  |colSums   | 0.792870| 0.8027405| 1.0961461| 0.8160615| 0.8568690| 3.454991|
|3  |apply+sum | 3.563527| 3.6526695| 4.1321047| 3.7178500| 4.0135000| 6.462139|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  6.199431|  6.099921|  7.790889|  5.921513|  5.750779| 20.35305|
|3  |apply+sum | 27.863129| 27.756164| 29.369048| 26.977498| 26.936151| 38.06789|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowCounts | 0.150514| 0.152774| 0.1631929| 0.1595225| 0.171436|  0.212634|
|2  |rowSums   | 0.986982| 0.996994| 1.8130555| 1.0160580| 1.087428| 43.292929|
|3  |apply+sum | 3.583331| 3.665120| 4.0523785| 3.7463460| 3.887036|  6.342201|


|   |expr      |      min|       lq|     mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|--------:|---------:|---------:|---------:|
|1  |rowCounts |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|   1.00000|
|2  |rowSums   |  6.55741|  6.52594| 11.10989|  6.369371|  6.343055| 203.60304|
|3  |apply+sum | 23.80729| 23.99047| 24.83183| 23.484750| 22.673394|  29.82684|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 127.894| 131.5985| 140.6959| 137.8130| 149.0005| 169.753|
|2  |rowCounts | 150.514| 152.7740| 163.1929| 159.5225| 171.4360| 212.634|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.176865| 1.16091| 1.159898| 1.157529| 1.150573| 1.252608|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.122119| 0.1257115| 0.1340813| 0.1333275| 0.1410005| 0.169589|
|2  |colSums   | 0.791668| 0.7969380| 0.9287488| 0.8162940| 0.8492405| 2.269192|
|3  |apply+sum | 1.872705| 1.8980535| 2.2317465| 1.9490110| 2.0657100| 3.414019|


|   |expr      |       min|       lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  6.482759|  6.33942|  6.926759|  6.122473|  6.022961| 13.38054|
|3  |apply+sum | 15.335083| 15.09849| 16.644726| 14.618222| 14.650374| 20.13113|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.155856| 0.1583540| 0.1653313| 0.1629985| 0.170020| 0.216118|
|2  |rowSums   | 0.993168| 0.9964635| 1.1001127| 1.0022730| 1.032558| 2.564998|
|3  |apply+sum | 1.880636| 1.9059960| 2.2851250| 1.9536795| 2.753738| 3.428686|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  6.372344|  6.292632|  6.653991|  6.148971|  6.073153| 11.86851|
|3  |apply+sum | 12.066497| 12.036298| 13.821494| 11.985874| 16.196556| 15.86488|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 122.119| 125.7115| 134.0813| 133.3275| 141.0005| 169.589|
|2  |rowCounts | 155.856| 158.3540| 165.3313| 162.9985| 170.0200| 216.118|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.276263| 1.259662| 1.233067| 1.222542| 1.205811| 1.274363|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x100,benchmark.png)



## Data type "double"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.005164| 0.0058145| 0.0073249| 0.0073845| 0.0079835| 0.025158|
|2  |colSums   | 0.006360| 0.0071435| 0.0080125| 0.0080335| 0.0085325| 0.016599|
|3  |apply+sum | 0.035115| 0.0370500| 0.0385625| 0.0378145| 0.0386770| 0.077763|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   | 1.231603| 1.228566| 1.093870| 1.087887| 1.068767| 0.6597901|
|3  |apply+sum | 6.799961| 6.372001| 5.264574| 5.120794| 4.844617| 3.0909850|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowSums   | 0.005586| 0.0063295| 0.0072531| 0.0074030| 0.0079300| 0.013370|
|1  |rowCounts | 0.005093| 0.0059475| 0.0075542| 0.0074180| 0.0079795| 0.026352|
|3  |apply+sum | 0.035132| 0.0366405| 0.0383772| 0.0374425| 0.0382785| 0.075727|


|   |expr      |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowSums   | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowCounts | 0.9117436| 0.9396477| 1.041511| 1.002026| 1.006242| 1.970980|
|3  |apply+sum | 6.2892947| 5.7888459| 5.291168| 5.057747| 4.827049| 5.663949|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts | 5.164| 5.8145| 7.32490| 7.3845| 7.9835| 25.158|
|2  |rowCounts | 5.093| 5.9475| 7.55415| 7.4180| 7.9795| 26.352|


|   |expr      |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCounts | 0.986251| 1.022874| 1.031297| 1.004536| 0.999499| 1.04746|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.044715| 0.0460265| 0.0480133| 0.0478965| 0.0487820| 0.071117|
|2  |colSums   | 0.077229| 0.0784440| 0.0811215| 0.0790605| 0.0809475| 0.111645|
|3  |apply+sum | 0.361941| 0.3690705| 0.4243034| 0.3754260| 0.3828710| 2.700662|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.727138| 1.704322| 1.689564| 1.650653| 1.659372|  1.569878|
|3  |apply+sum | 8.094398| 8.018652| 8.837211| 7.838276| 7.848612| 37.974915|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.047888| 0.0502940| 0.0519772| 0.0513795| 0.0527030| 0.070873|
|2  |rowSums   | 0.096616| 0.0996260| 0.1086787| 0.1026055| 0.1085650| 0.142608|
|3  |apply+sum | 0.365721| 0.3812215| 0.4362497| 0.3879045| 0.3983665| 2.727239|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 2.017541| 1.980873| 2.090893| 1.997012| 2.059940|  2.012163|
|3  |apply+sum | 7.637007| 7.579860| 8.393099| 7.549791| 7.558706| 38.480649|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts | 44.715| 46.0265| 48.01327| 47.8965| 48.782| 71.117|
|2  |rowCounts | 47.888| 50.2940| 51.97719| 51.3795| 52.703| 70.873|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.07096| 1.092718| 1.082559| 1.072719| 1.080378| 0.996569|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.044111| 0.0453570| 0.0475772| 0.0470895| 0.0478065| 0.069445|
|2  |colSums   | 0.076957| 0.0779555| 0.0840732| 0.0790380| 0.0850060| 0.120956|
|3  |apply+sum | 0.200423| 0.2047850| 0.2249055| 0.2087115| 0.2170745| 1.468124|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.744622| 1.718709| 1.767089| 1.678463| 1.778126|  1.741753|
|3  |apply+sum | 4.543606| 4.514959| 4.727166| 4.432230| 4.540690| 21.140816|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.048871| 0.0498930| 0.0520093| 0.0516635| 0.0521365| 0.086108|
|2  |rowSums   | 0.097086| 0.0984940| 0.1075396| 0.1002265| 0.1245880| 0.138675|
|3  |apply+sum | 0.201715| 0.2081215| 0.2257749| 0.2125305| 0.2166065| 1.470480|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.986577| 1.974105| 2.067700| 1.939987| 2.389650|  1.610478|
|3  |apply+sum | 4.127499| 4.171357| 4.341049| 4.113746| 4.154604| 17.077159|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts | 44.111| 45.357| 47.57724| 47.0895| 47.8065| 69.445|
|2  |rowCounts | 48.871| 49.893| 52.00930| 51.6635| 52.1365| 86.108|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.10791| 1.100007| 1.093155| 1.097134| 1.090574| 1.239945|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colCounts | 0.046437| 0.0484695| 0.0529594| 0.050802| 0.0543425|  0.102902|
|2  |colSums   | 0.079768| 0.0814345| 0.0907680| 0.083971| 0.0914320|  0.316033|
|3  |apply+sum | 1.831427| 1.9210390| 2.4620366| 1.974198| 2.0772025| 46.212681|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colSums   |  1.717768|  1.680118|  1.713918|  1.652907|  1.682514|   3.071204|
|3  |apply+sum | 39.438960| 39.633976| 46.489167| 38.860635| 38.224272| 449.094099|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.047571| 0.0488575| 0.0528998| 0.0512615| 0.053366| 0.081488|
|2  |rowSums   | 0.097126| 0.0985690| 0.1077090| 0.1009785| 0.107877| 0.154507|
|3  |apply+sum | 1.847355| 1.9065395| 2.0058925| 1.9502515| 2.024565| 3.024809|


|   |expr      |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|2  |rowSums   |  2.041706|  2.017479|  2.036092|  1.96987|  2.021456|  1.896071|
|3  |apply+sum | 38.833638| 39.022453| 37.918687| 38.04515| 37.937357| 37.119686|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colCounts | 46.437| 48.4695| 52.95936| 50.8020| 54.3425| 102.902|
|2  |rowCounts | 47.571| 48.8575| 52.89984| 51.2615| 53.3660|  81.488|


|   |expr      |     min|       lq|      mean|   median|        uq|       max|
|:--|:---------|-------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCounts | 1.00000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCounts | 1.02442| 1.008005| 0.9988761| 1.009045| 0.9820306| 0.7918991|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts | 0.403361| 0.4053430| 0.4231764| 0.421022| 0.4335020| 0.480142|
|2  |colSums   | 0.706456| 0.7081465| 0.7953340| 0.719072| 0.7417935| 3.063652|
|3  |apply+sum | 3.468872| 3.5529210| 4.1191892| 3.634173| 4.1461185| 6.340387|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.751424| 1.747030| 1.879438| 1.707920| 1.711165|  6.380721|
|3  |apply+sum | 8.599919| 8.765221| 9.733976| 8.631788| 9.564243| 13.205233|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.425867| 0.4268845| 0.4414368| 0.4388985| 0.447693| 0.522593|
|2  |rowSums   | 0.900388| 0.9055350| 1.0250678| 0.9129375| 0.938506| 3.029995|
|3  |apply+sum | 3.502952| 3.5741420| 4.1488460| 3.6557325| 4.543690| 6.597422|


|   |expr      |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.000000|
|2  |rowSums   | 2.114247| 2.121265| 2.322117| 2.080065|  2.096316|  5.798001|
|3  |apply+sum | 8.225460| 8.372621| 9.398504| 8.329335| 10.149120| 12.624398|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCounts | 403.361| 405.3430| 423.1764| 421.0220| 433.502| 480.142|
|2  |rowCounts | 425.867| 426.8845| 441.4368| 438.8985| 447.693| 522.593|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.055796| 1.053144| 1.043151| 1.04246| 1.032736| 1.088413|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colCounts | 0.397546| 0.4015875| 0.4133287| 0.4101760| 0.418963|  0.478701|
|2  |colSums   | 0.705655| 0.7088095| 0.7834338| 0.7156355| 0.737153|  2.157611|
|3  |apply+sum | 1.838344| 1.8819135| 2.6675605| 1.9325330| 3.062763| 44.008916|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.775027| 1.765019| 1.895426| 1.744703| 1.759470|  4.507221|
|3  |apply+sum | 4.624230| 4.686185| 6.453848| 4.711473| 7.310344| 91.934038|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.431094| 0.4355855| 0.4489822| 0.4430560| 0.456583| 0.515881|
|2  |rowSums   | 0.906620| 0.9103650| 0.9697630| 0.9309195| 0.961577| 2.081443|
|3  |apply+sum | 1.867762| 1.9289795| 2.3469269| 2.0091900| 3.139943| 3.579080|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 2.103068| 2.089980| 2.159914| 2.101133| 2.106029| 4.034735|
|3  |apply+sum | 4.332610| 4.428475| 5.227216| 4.534844| 6.877046| 6.937801|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colCounts | 397.546| 401.5875| 413.3287| 410.176| 418.963| 478.701|
|2  |rowCounts | 431.094| 435.5855| 448.9822| 443.056| 456.583| 515.881|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.084388| 1.084659| 1.086259| 1.080161| 1.089793| 1.077668|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 18.74 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCounts')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:08:21 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



