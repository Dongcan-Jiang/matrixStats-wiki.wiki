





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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.004933| 0.0056015| 0.0083311| 0.0069290| 0.0078695| 0.159666|
|2  |colSums   | 0.006680| 0.0074610| 0.0083164| 0.0084250| 0.0088140| 0.017028|
|3  |apply+sum | 0.036984| 0.0387160| 0.0403096| 0.0397775| 0.0407305| 0.083634|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   | 1.354146| 1.331965| 0.9982367| 1.215904| 1.120020| 0.1066476|
|3  |apply+sum | 7.497263| 6.911720| 4.8384417| 5.740727| 5.175742| 0.5238059|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.005122| 0.0056475| 0.0082774| 0.0065200| 0.0078295| 0.157748|
|2  |rowSums   | 0.006011| 0.0069270| 0.0076694| 0.0077595| 0.0082285| 0.012947|
|3  |apply+sum | 0.037672| 0.0387135| 0.0401200| 0.0395885| 0.0404115| 0.079259|


|   |expr      |      min|      lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   | 1.173565| 1.22656| 0.9265481| 1.190107| 1.050961| 0.0820739|
|3  |apply+sum | 7.354940| 6.85498| 4.8469421| 6.071856| 5.161441| 0.5024406|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|     max|
|:--|:---------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowCounts | 5.122| 5.6475| 8.27739|  6.520| 7.8295| 157.748|
|1  |colCounts | 4.933| 5.6015| 8.33111|  6.929| 7.8695| 159.666|


|   |expr      |       min|        lq|    mean|  median|       uq|      max|
|:--|:---------|---------:|---------:|-------:|-------:|--------:|--------:|
|2  |rowCounts | 1.0000000| 1.0000000| 1.00000| 1.00000| 1.000000| 1.000000|
|1  |colCounts | 0.9631004| 0.9918548| 1.00649| 1.06273| 1.005109| 1.012159|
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
|1  |colCounts | 0.040423| 0.0435865| 0.0465529| 0.0465480| 0.0483720| 0.071620|
|2  |colSums   | 0.086707| 0.0880125| 0.1398455| 0.0887245| 0.0981740| 2.541144|
|3  |apply+sum | 0.384334| 0.3896130| 0.3966692| 0.3923530| 0.3990915| 0.455064|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 2.144992| 2.019261| 3.004011| 1.906086| 2.029563| 35.480927|
|3  |apply+sum | 9.507805| 8.938846| 8.520822| 8.428998| 8.250465|  6.353868|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.041795| 0.0445110| 0.0476570| 0.0471815| 0.0495880| 0.069653|
|2  |rowSums   | 0.106102| 0.1075950| 0.1376919| 0.1095320| 0.1146175| 2.508841|
|3  |apply+sum | 0.384533| 0.3919865| 0.4312120| 0.4018335| 0.4173695| 2.774173|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowSums   | 2.538629| 2.417268| 2.889225| 2.321503| 2.311396| 36.01914|
|3  |apply+sum | 9.200455| 8.806508| 9.048233| 8.516760| 8.416744| 39.82848|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts | 40.423| 43.5865| 46.55293| 46.5480| 48.372| 71.620|
|2  |rowCounts | 41.795| 44.5110| 47.65704| 47.1815| 49.588| 69.653|


|   |expr      |      min|       lq|     mean|  median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCounts | 1.033941| 1.021211| 1.023717| 1.01361| 1.025138| 0.9725356|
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
|1  |colCounts | 0.039630| 0.0421555| 0.0451682| 0.0445995| 0.0466155| 0.072951|
|2  |colSums   | 0.086288| 0.0874000| 0.0904730| 0.0879810| 0.0897700| 0.125945|
|3  |apply+sum | 0.205925| 0.2080230| 0.2412431| 0.2101270| 0.2135115| 1.681256|


|   |expr      |     min|       lq|     mean|   median|       uq|       max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 2.17734| 2.073276| 2.003023| 1.972690| 1.925754|  1.726433|
|3  |apply+sum | 5.19619| 4.934659| 5.340990| 4.711421| 4.580268| 23.046374|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts | 0.040334| 0.0440635| 0.0470686| 0.0460090| 0.0488730|  0.075516|
|2  |rowSums   | 0.106783| 0.1076660| 0.1094575| 0.1083400| 0.1089890|  0.139570|
|3  |apply+sum | 0.205094| 0.2083065| 0.6449452| 0.2109615| 0.2132095| 42.207659|


|   |expr      |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCounts | 1.000000| 1.000000|  1.00000| 1.000000| 1.000000|   1.000000|
|2  |rowSums   | 2.647469| 2.443428|  2.32549| 2.354757| 2.230045|   1.848218|
|3  |apply+sum | 5.084891| 4.727416| 13.70224| 4.585223| 4.362521| 558.923394|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 39.630| 42.1555| 45.16823| 44.5995| 46.6155| 72.951|
|2  |rowCounts | 40.334| 44.0635| 47.06858| 46.0090| 48.8730| 75.516|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.017764| 1.045261| 1.042073| 1.031603| 1.048428| 1.035161|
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
|1  |colCounts | 0.043671| 0.0475855| 0.0524824| 0.0511935| 0.0553970| 0.075607|
|2  |colSums   | 0.089089| 0.0902760| 0.0941444| 0.0913755| 0.0930115| 0.130224|
|3  |apply+sum | 1.999206| 2.0673640| 2.1507330| 2.0978365| 2.1378795| 3.271371|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  2.040004|  1.897133|  1.793829|  1.784904|  1.678999|  1.72238|
|3  |apply+sum | 45.778801| 43.445251| 40.980088| 40.978572| 38.591972| 43.26810|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.041306| 0.0451385| 0.0497402| 0.0490305| 0.0512440| 0.080585|
|2  |rowSums   | 0.106177| 0.1075525| 0.1108500| 0.1081795| 0.1102155| 0.141026|
|3  |apply+sum | 2.016083| 2.0622405| 2.1496014| 2.0898500| 2.1398495| 3.569906|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  2.570498|  2.382722|  2.228579|  2.206371|  2.150798|  1.750028|
|3  |apply+sum | 48.808478| 45.686952| 43.216556| 42.623469| 41.758050| 44.299882|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowCounts | 41.306| 45.1385| 49.74023| 49.0305| 51.244| 80.585|
|1  |colCounts | 43.671| 47.5855| 52.48239| 51.1935| 55.397| 75.607|


|   |expr      |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 1.057256| 1.054211| 1.05513| 1.044115| 1.081044| 0.9382267|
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



|   |expr      |      min|        lq|     mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |colCounts | 0.412078| 0.4180655| 0.431319| 0.4275125| 0.439454| 0.494749|
|2  |colSums   | 0.793756| 0.7969425| 1.065911| 0.8049340| 0.823396| 3.601904|
|3  |apply+sum | 3.669092| 3.7267150| 4.274210| 3.7912220| 4.261317| 6.503725|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.926228| 1.906262| 2.471282| 1.882831| 1.873680|  7.280265|
|3  |apply+sum | 8.903877| 8.914189| 9.909625| 8.868096| 9.696845| 13.145504|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.408414| 0.4119615| 0.4270658| 0.4231155| 0.4358535| 0.488024|
|2  |rowSums   | 0.988126| 0.9958295| 1.3623606| 1.0169505| 1.1085910| 3.328530|
|3  |apply+sum | 3.680719| 3.7864150| 4.2837096| 3.8931330| 4.1509065| 7.049316|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 2.419422| 2.417288|  3.190049| 2.403482| 2.543494|  6.820423|
|3  |apply+sum | 9.012225| 9.191187| 10.030562| 9.201112| 9.523628| 14.444609|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCounts | 408.414| 411.9615| 427.0657| 423.1155| 435.8535| 488.024|
|1  |colCounts | 412.078| 418.0655| 431.3190| 427.5125| 439.4540| 494.749|


|   |expr      |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCounts | 1.008971| 1.014817| 1.009959| 1.010392| 1.008261| 1.01378|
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



|   |expr      |      min|        lq|     mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|--------:|---------:|--------:|---------:|
|1  |colCounts | 0.406522| 0.4120175| 0.419430| 0.4186730| 0.425538|  0.461506|
|2  |colSums   | 0.792822| 0.7956495| 1.031845| 0.7999695| 0.810340|  2.299525|
|3  |apply+sum | 1.884242| 1.9046705| 2.547357| 1.9191505| 1.942101| 45.163910|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.950256| 1.931106| 2.460112| 1.910726| 1.904272|  4.982655|
|3  |apply+sum | 4.635031| 4.622790| 6.073379| 4.583889| 4.563871| 97.862021|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 0.413984| 0.420166| 0.439657| 0.435661| 0.454491| 0.515846|
|2  |rowSums   | 0.992677| 0.996812| 1.193629| 1.004768| 1.089879| 2.596128|
|3  |apply+sum | 1.908842| 1.929904| 2.287194| 1.993960| 2.263974| 3.583261|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 2.397863| 2.372424| 2.714910| 2.306308| 2.398021| 5.032758|
|3  |apply+sum | 4.610908| 4.593195| 5.202224| 4.576861| 4.981338| 6.946377|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|    mean|  median|      uq|     max|
|:--|:---------|-------:|--------:|-------:|-------:|-------:|-------:|
|1  |colCounts | 406.522| 412.0175| 419.430| 418.673| 425.538| 461.506|
|2  |rowCounts | 413.984| 420.1660| 439.657| 435.661| 454.491| 515.846|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.018356| 1.019777| 1.048225| 1.040576| 1.068039| 1.117745|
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



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts | 0.004640| 0.0054945| 0.0068904| 0.006961| 0.0077415| 0.026648|
|2  |colSums   | 0.006432| 0.0074425| 0.0083540| 0.008482| 0.0089150| 0.017389|
|3  |apply+sum | 0.036225| 0.0378515| 0.0394744| 0.038966| 0.0401795| 0.080724|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   | 1.386207| 1.354536| 1.212398| 1.218503| 1.151586| 0.6525443|
|3  |apply+sum | 7.807112| 6.888980| 5.728851| 5.597759| 5.190144| 3.0292705|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.004943| 0.0056655| 0.0068812| 0.006530| 0.0076950| 0.025386|
|2  |rowSums   | 0.006049| 0.0067955| 0.0076620| 0.007744| 0.0082765| 0.013289|
|3  |apply+sum | 0.035988| 0.0377795| 0.0392574| 0.038668| 0.0395890| 0.079679|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   | 1.223751| 1.199453| 1.113473| 1.185911| 1.075569| 0.5234775|
|3  |apply+sum | 7.280599| 6.668343| 5.705013| 5.921593| 5.144769| 3.1386985|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCounts | 4.943| 5.6655| 6.88122|  6.530| 7.6950| 25.386|
|1  |colCounts | 4.640| 5.4945| 6.89045|  6.961| 7.7415| 26.648|


|   |expr      |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 0.9387012| 0.9698173| 1.001341| 1.066003| 1.006043| 1.049712|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.017028| 0.0176365| 0.0201460| 0.0201415| 0.0209090| 0.045013|
|2  |colSums   | 0.086742| 0.0875310| 0.1368907| 0.0880905| 0.0886590| 2.545285|
|3  |apply+sum | 0.374627| 0.3800140| 0.3867740| 0.3827135| 0.3889455| 0.445433|


|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  5.09408|  4.96306|  6.794949|  4.373582|  4.240232| 56.545553|
|3  |apply+sum | 22.00065| 21.54702| 19.198596| 19.001241| 18.601822|  9.895652|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020029| 0.0207360| 0.0228012| 0.0226520| 0.0235265| 0.040932|
|2  |rowSums   | 0.105514| 0.1068015| 0.1341107| 0.1072605| 0.1080960| 2.516946|
|3  |apply+sum | 0.374952| 0.3804880| 0.4105644| 0.3835045| 0.3896700| 2.757416|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  5.268061|  5.150535|  5.881724|  4.735145|  4.594649| 61.49091|
|3  |apply+sum | 18.720455| 18.349151| 18.006223| 16.930271| 16.563025| 67.36578|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 17.028| 17.6365| 20.14595| 20.1415| 20.9090| 45.013|
|2  |rowCounts | 20.029| 20.7360| 22.80125| 22.6520| 23.5265| 40.932|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.176239| 1.175744| 1.131803| 1.124643| 1.125185| 0.9093373|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.016212| 0.0170825| 0.0189603| 0.0191795| 0.0199665| 0.037391|
|2  |colSums   | 0.086298| 0.0870640| 0.1033772| 0.0875395| 0.0882320| 1.528738|
|3  |apply+sum | 0.204318| 0.2067455| 0.2227854| 0.2081525| 0.2103210| 1.563261|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  5.323094|  5.096678|  5.452308|  4.564222|  4.419002| 40.88519|
|3  |apply+sum | 12.602887| 12.102766| 11.750125| 10.852864| 10.533694| 41.80848|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020517| 0.021883| 0.0236436| 0.0237620| 0.0245885| 0.047375|
|2  |rowSums   | 0.109830| 0.112755| 0.1161508| 0.1141410| 0.1173940| 0.146697|
|3  |apply+sum | 0.209712| 0.215728| 0.2481866| 0.2204815| 0.2240185| 1.608999|


|   |expr      |       min|       lq|      mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   |  5.353122| 5.152630|  4.912578| 4.803510| 4.774346|  3.096507|
|3  |apply+sum | 10.221377| 9.858246| 10.497012| 9.278743| 9.110702| 33.963040|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 16.212| 17.0825| 18.96026| 19.1795| 19.9665| 37.391|
|2  |rowCounts | 20.517| 21.8830| 23.64355| 23.7620| 24.5885| 47.375|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.265544| 1.281019| 1.247006| 1.238927| 1.231488| 1.267016|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.017760| 0.018602| 0.0224614| 0.0211390| 0.0234650| 0.040664|
|2  |colSums   | 0.088942| 0.089926| 0.0928370| 0.0910175| 0.0921135| 0.121633|
|3  |apply+sum | 1.942010| 1.976204| 2.0610016| 2.0019060| 2.0344095| 3.238055|


|   |expr      |        min|         lq|      mean|    median|       uq|       max|
|:--|:---------|----------:|----------:|---------:|---------:|--------:|---------:|
|1  |colCounts |   1.000000|   1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |colSums   |   5.007995|   4.834211|  4.133172|  4.305667|  3.92557|  2.991172|
|3  |apply+sum | 109.347410| 106.236104| 91.757364| 94.702020| 86.69974| 79.629525|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.020209| 0.0222135| 0.0258749| 0.0245025| 0.0264325| 0.054144|
|2  |rowSums   | 0.106513| 0.1088015| 0.1151700| 0.1115500| 0.1175890| 0.157119|
|3  |apply+sum | 1.962912| 2.0101690| 2.1196269| 2.0564350| 2.1584940| 3.318908|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  5.270573|  4.89799|  4.451027|  4.552597|  4.448652|  2.901873|
|3  |apply+sum | 97.130585| 90.49312| 81.918203| 83.927558| 81.660607| 61.297798|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 17.760| 18.6020| 22.46143| 21.1390| 23.4650| 40.664|
|2  |rowCounts | 20.209| 22.2135| 25.87492| 24.5025| 26.4325| 54.144|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.137894| 1.194146| 1.151971| 1.159113| 1.126465| 1.331497|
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



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts | 0.128380| 0.1330695| 0.1430857| 0.1413585| 0.1513435|  0.172200|
|2  |colSums   | 0.794298| 0.7979510| 1.5110338| 0.8082210| 0.8671740| 43.344038|
|3  |apply+sum | 3.554229| 3.6509695| 4.1898019| 3.7855475| 4.0661165|  6.428038|


|   |expr      |       min|        lq|     mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|   1.00000|
|2  |colSums   |  6.187085|  5.996498| 10.56034|  5.717527|  5.72984| 251.70754|
|3  |apply+sum | 27.685224| 27.436561| 29.28176| 26.779766| 26.86681|  37.32891|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.150044| 0.1515345| 0.1613546| 0.1583205| 0.1710975| 0.194487|
|2  |rowSums   | 0.988175| 0.9941390| 1.3987724| 1.0006300| 1.0890465| 3.539713|
|3  |apply+sum | 3.565207| 3.6505605| 4.0480248| 3.7255920| 3.8655210| 6.428524|


|   |expr      |       min|       lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  6.585902|  6.56048|  8.668936|  6.320281|  6.365064| 18.20025|
|3  |apply+sum | 23.761077| 24.09062| 25.087761| 23.531962| 22.592504| 33.05375|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 128.380| 133.0695| 143.0857| 141.3585| 151.3435| 172.200|
|2  |rowCounts | 150.044| 151.5345| 161.3546| 158.3205| 171.0975| 194.487|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.168749| 1.138762| 1.127678| 1.119993| 1.130524| 1.129425|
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



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts | 0.122395| 0.1236350| 0.1314291| 0.129282| 0.1384265| 0.161045|
|2  |colSums   | 0.792325| 0.7956305| 0.9356182| 0.800651| 0.8212315| 2.617659|
|3  |apply+sum | 1.876211| 1.8947995| 2.2060253| 1.914899| 2.0287085| 3.506670|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  6.473508|  6.435318|  7.118806|  6.193059|  5.932618| 16.25421|
|3  |apply+sum | 15.329147| 15.325753| 16.784909| 14.811799| 14.655492| 21.77447|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowCounts | 0.155813| 0.1576625| 0.1676119| 0.1626695| 0.175301|  0.239298|
|2  |rowSums   | 0.993846| 0.9972640| 1.1037738| 1.0042305| 1.066909|  2.464200|
|3  |apply+sum | 1.885011| 1.9178385| 2.7143777| 1.9790800| 2.676747| 44.681991|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |rowSums   |  6.378454|  6.325309|  6.585295|  6.173441|  6.086152|  10.29762|
|3  |apply+sum | 12.097906| 12.164202| 16.194420| 12.166263| 15.269434| 186.72112|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 122.395| 123.6350| 131.4291| 129.2820| 138.4265| 161.045|
|2  |rowCounts | 155.813| 157.6625| 167.6119| 162.6695| 175.3010| 239.298|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.273034| 1.275225| 1.275303| 1.258253| 1.266383| 1.485908|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.004804| 0.005556| 0.0069880| 0.0070330| 0.0078530| 0.026924|
|2  |colSums   | 0.005986| 0.006954| 0.0077699| 0.0078545| 0.0083605| 0.016838|
|3  |apply+sum | 0.035875| 0.037133| 0.0386184| 0.0381365| 0.0390015| 0.078193|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   | 1.246045| 1.251620| 1.111889| 1.116807| 1.064625| 0.625390|
|3  |apply+sum | 7.467735| 6.683405| 5.526405| 5.422508| 4.966446| 2.904212|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.005407| 0.0063235| 0.0076279| 0.007365| 0.0085070| 0.026884|
|2  |rowSums   | 0.005828| 0.0067965| 0.0077049| 0.007824| 0.0082515| 0.013474|
|3  |apply+sum | 0.038308| 0.0398460| 0.0414215| 0.040773| 0.0417675| 0.083098|


|   |expr      |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowSums   | 1.077862| 1.074800| 1.010105| 1.062322| 0.9699659| 0.5011903|
|3  |apply+sum | 7.084890| 6.301257| 5.430290| 5.536049| 4.9097802| 3.0909835|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|    uq|    max|
|:--|:---------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCounts | 4.804| 5.5560| 6.98798|  7.033| 7.853| 26.924|
|2  |rowCounts | 5.407| 6.3235| 7.62786|  7.365| 8.507| 26.884|


|   |expr      |     min|       lq|     mean|   median|      uq|       max|
|:--|:---------|-------:|--------:|--------:|--------:|-------:|---------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCounts | 1.12552| 1.138139| 1.091569| 1.047206| 1.08328| 0.9985143|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.044700| 0.045467| 0.0474297| 0.0477745| 0.0483500| 0.070535|
|2  |colSums   | 0.076689| 0.077695| 0.0814519| 0.0785970| 0.0793295| 0.111771|
|3  |apply+sum | 0.365167| 0.371295| 0.4231554| 0.3746580| 0.3796225| 2.724475|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.715638| 1.708822| 1.717319| 1.645166| 1.640734|  1.584618|
|3  |apply+sum | 8.169284| 8.166252| 8.921736| 7.842217| 7.851551| 38.625859|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.050531| 0.0512685| 0.0531159| 0.052808| 0.0538985| 0.071587|
|2  |rowSums   | 0.095866| 0.0972950| 0.1000377| 0.097849| 0.0986165| 0.129200|
|3  |apply+sum | 0.364981| 0.3723770| 0.4245505| 0.376688| 0.3827335| 2.690297|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.897172| 1.897754| 1.883385| 1.852920| 1.829671|  1.804797|
|3  |apply+sum | 7.222913| 7.263271| 7.992907| 7.133162| 7.101005| 37.580804|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 44.700| 45.4670| 47.42971| 47.7745| 48.3500| 70.535|
|2  |rowCounts | 50.531| 51.2685| 53.11591| 52.8080| 53.8985| 71.587|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.130447| 1.127598| 1.119887| 1.10536| 1.114757| 1.014915|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.044006| 0.044570| 0.0463725| 0.0464370| 0.0473805| 0.064841|
|2  |colSums   | 0.076441| 0.077368| 0.0800675| 0.0782455| 0.0786970| 0.109237|
|3  |apply+sum | 0.200852| 0.204775| 0.2218361| 0.2074990| 0.2110485| 1.543016|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colSums   | 1.737059| 1.735876| 1.726617| 1.684982| 1.660958|  1.68469|
|3  |apply+sum | 4.564196| 4.594458| 4.783789| 4.468398| 4.454332| 23.79692|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.051698| 0.0522415| 0.0540468| 0.0544450| 0.0547820| 0.076510|
|2  |rowSums   | 0.097039| 0.0977925| 0.1008395| 0.0984365| 0.0990055| 0.129717|
|3  |apply+sum | 0.202028| 0.2056445| 0.2227176| 0.2078420| 0.2115550| 1.545526|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.877036| 1.871931| 1.865781| 1.807999| 1.807263|  1.695425|
|3  |apply+sum | 3.907849| 3.936420| 4.120827| 3.817467| 3.861761| 20.200314|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 44.006| 44.5700| 46.37247| 46.437| 47.3805| 64.841|
|2  |rowCounts | 51.698| 52.2415| 54.04681| 54.445| 54.7820| 76.510|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.174794| 1.172122| 1.165493| 1.172449| 1.156214| 1.179963|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.046234| 0.0471885| 0.0520171| 0.0497515| 0.0533485| 0.080924|
|2  |colSums   | 0.079490| 0.0807560| 0.0848499| 0.0824780| 0.0852600| 0.129045|
|3  |apply+sum | 1.869192| 1.9357840| 2.0393460| 1.9777975| 2.0391155| 3.176801|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |colSums   |  1.719297|  1.711349|  1.631194|  1.657799|  1.59817|  1.594644|
|3  |apply+sum | 40.428948| 41.022368| 39.205316| 39.753525| 38.22255| 39.256599|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.050466| 0.051367| 0.0550779| 0.0538460| 0.0557185| 0.076905|
|2  |rowSums   | 0.096720| 0.097794| 0.1013314| 0.0985445| 0.0997495| 0.132005|
|3  |apply+sum | 1.855723| 1.908940| 1.9914944| 1.9375890| 1.9759300| 3.081275|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |rowSums   |  1.916538|  1.903829|  1.839782|  1.830117|  1.79024|  1.716468|
|3  |apply+sum | 36.771747| 37.162760| 36.157769| 35.983899| 35.46273| 40.065990|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 46.234| 47.1885| 52.01708| 49.7515| 53.3485| 80.924|
|2  |rowCounts | 50.466| 51.3670| 55.07791| 53.8460| 55.7185| 76.905|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.091534| 1.088549| 1.058843| 1.082299| 1.044425| 0.9503361|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.403558| 0.4082870| 0.4193831| 0.4163915| 0.4248715| 0.475975|
|2  |colSums   | 0.707675| 0.7137445| 0.7902634| 0.7190555| 0.7364505| 3.032721|
|3  |apply+sum | 3.489471| 3.5498560| 4.1417425| 3.6305740| 3.9986920| 6.454641|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 1.753589| 1.748144| 1.884347| 1.726874| 1.733349|  6.371597|
|3  |apply+sum | 8.646764| 8.694512| 9.875797| 8.719136| 9.411533| 13.560882|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowCounts | 0.454302| 0.462133| 0.4778296| 0.4703685| 0.4957815|  0.553584|
|2  |rowSums   | 0.901673| 0.905538| 1.0206076| 0.9105705| 0.9849865|  3.285312|
|3  |apply+sum | 3.516760| 3.597609| 4.6937670| 3.7550225| 4.7786270| 49.423484|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.984744| 1.959475| 2.135924| 1.935866| 1.986735|  5.934622|
|3  |apply+sum | 7.741018| 7.784793| 9.823097| 7.983150| 9.638575| 89.279105|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 403.558| 408.287| 419.3831| 416.3915| 424.8715| 475.975|
|2  |rowCounts | 454.302| 462.133| 477.8296| 470.3685| 495.7815| 553.584|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.125741| 1.131883| 1.139363| 1.12963| 1.166897| 1.163053|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.397829| 0.405594| 0.4177970| 0.4121265| 0.4242645| 0.516374|
|2  |colSums   | 0.706945| 0.709308| 0.7772789| 0.7169915| 0.7526235| 2.215748|
|3  |apply+sum | 1.844178| 1.907695| 2.2850908| 1.9593580| 2.7172485| 3.580215|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   | 1.777007| 1.748813| 1.860423| 1.739737| 1.773949| 4.290975|
|3  |apply+sum | 4.635605| 4.703460| 5.469381| 4.754264| 6.404610| 6.933376|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowCounts | 0.459568| 0.4613580| 0.4668495| 0.4647670| 0.469734|  0.486908|
|2  |rowSums   | 0.906573| 0.9087905| 1.4075803| 0.9111355| 0.915078| 44.191033|
|3  |apply+sum | 1.890425| 1.9279670| 2.2681437| 1.9512930| 2.074526|  3.440643|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowSums   | 1.972663| 1.969816| 3.015062| 1.960414| 1.948077| 90.75849|
|3  |apply+sum | 4.113483| 4.178896| 4.858405| 4.198433| 4.416385|  7.06631|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 397.829| 405.594| 417.7970| 412.1265| 424.2645| 516.374|
|2  |rowCounts | 459.568| 461.358| 466.8495| 464.7670| 469.7340| 486.908|


|   |expr      |     min|       lq|     mean|   median|       uq|       max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.15519| 1.137487| 1.117408| 1.127729| 1.107172| 0.9429367|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
Total processing time was 19.06 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:39:02 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



