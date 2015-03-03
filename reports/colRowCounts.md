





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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0054| 0.0067| 0.0109| 0.0083| 0.0104| 0.2314|
|colSums   | 0.0089| 0.0102| 0.0120| 0.0116| 0.0135| 0.0258|
|apply+sum | 0.0685| 0.0731| 0.0771| 0.0747| 0.0772| 0.2171|


|expr      |    min|     lq|  mean| median|    uq|    max|
|:---------|------:|------:|-----:|------:|-----:|------:|
|colCounts |  1.000|  1.000| 1.000|  1.000| 1.000| 1.0000|
|colSums   |  1.643|  1.514| 1.103|  1.395| 1.296| 0.1115|
|apply+sum | 12.713| 10.855| 7.095|  9.022| 7.426| 0.9384|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0054| 0.0069| 0.0110| 0.0085| 0.0100| 0.2341|
|rowSums   | 0.0081| 0.0102| 0.0122| 0.0119| 0.0139| 0.0243|
|apply+sum | 0.0701| 0.0729| 0.0767| 0.0747| 0.0766| 0.2179|


|expr      |  min|     lq|  mean| median|    uq|    max|
|:---------|----:|------:|-----:|------:|-----:|------:|
|rowCounts |  1.0|  1.000| 1.000|  1.000| 1.000| 1.0000|
|rowSums   |  1.5|  1.472| 1.114|  1.409| 1.385| 0.1036|
|apply+sum | 13.0| 10.527| 6.989|  8.817| 7.653| 0.9309|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |  min|    lq|  mean| median|    uq|   max|
|:---------|----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 5.39| 6.738| 10.87|  8.277| 10.39| 231.4|
|rowCounts | 5.39| 6.930| 10.97|  8.470| 10.01| 234.1|


|expr      | min|    lq|  mean| median|     uq|   max|
|:---------|---:|-----:|-----:|------:|------:|-----:|
|colCounts |   1| 1.000| 1.000|  1.000| 1.0000| 1.000|
|rowCounts |   1| 1.028| 1.009|  1.023| 0.9631| 1.012|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0585| 0.0631| 0.0728| 0.0697| 0.0835| 0.1039|
|colSums   | 0.0997| 0.1020| 0.1209| 0.1109| 0.1184| 0.1990|
|apply+sum | 0.5882| 0.6163| 0.7457| 0.6742| 0.7512| 1.3504|


|expr      |    min|    lq|  mean| median|    uq|    max|
|:---------|------:|-----:|-----:|------:|-----:|------:|
|colCounts |  1.000| 1.000|  1.00|  1.000| 1.000|  1.000|
|colSums   |  1.704| 1.616|  1.66|  1.591| 1.417|  1.915|
|apply+sum | 10.053| 9.762| 10.24|  9.677| 8.993| 12.992|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0635| 0.0681| 0.0781| 0.0751| 0.0874| 0.1251|
|rowSums   | 0.1213| 0.1243| 0.1556| 0.1334| 0.1958| 0.2683|
|apply+sum | 0.5905| 0.6358| 0.7733| 0.6868| 0.9774| 1.2011|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCounts | 1.000| 1.000| 1.000|  1.000|  1.00| 1.000|
|rowSums   | 1.909| 1.825| 1.991|  1.777|  2.24| 2.145|
|apply+sum | 9.297| 9.330| 9.896|  9.149| 11.18| 9.600|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 58.51| 63.13| 72.83|  69.68| 83.54| 103.9|
|rowCounts | 63.52| 68.14| 78.14|  75.07| 87.39| 125.1|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCounts | 1.085| 1.079| 1.073|  1.077| 1.046| 1.204|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0566| 0.0589| 0.0671| 0.0654| 0.0708| 0.1340|
|colSums   | 0.0989| 0.1024| 0.1180| 0.1059| 0.1128| 0.2036|
|apply+sum | 0.3245| 0.3416| 0.3931| 0.3944| 0.4125| 0.6171|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|colSums   | 1.748| 1.738| 1.758|  1.618| 1.592| 1.520|
|apply+sum | 5.735| 5.801| 5.856|  6.026| 5.823| 4.606|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0635| 0.0704| 0.0783| 0.0741| 0.0833| 0.1209|
|rowSums   | 0.1216| 0.1305| 0.1711| 0.1813| 0.1902| 0.2706|
|apply+sum | 0.3334| 0.4100| 0.4709| 0.4820| 0.5230| 0.7052|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowSums   | 1.915| 1.852| 2.186|  2.447| 2.282| 2.239|
|apply+sum | 5.248| 5.820| 6.018|  6.504| 6.275| 5.834|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 56.59| 58.90| 67.13|  65.44| 70.83| 134.0|
|rowCounts | 63.52| 70.45| 78.26|  74.10| 83.34| 120.9|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCounts | 1.122| 1.196| 1.166|  1.132| 1.177| 0.9023|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0585| 0.0639| 0.0789| 0.0714| 0.0949| 0.1286|
|colSums   | 0.1032| 0.1074| 0.1456| 0.1444| 0.1717| 0.2121|
|apply+sum | 3.1720| 3.4296| 4.3260| 3.6261| 5.7052| 9.3274|


|expr      |    min|     lq|   mean| median|     uq|   max|
|:---------|------:|------:|------:|------:|------:|-----:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.00|
|colSums   |  1.763|  1.681|  1.845|  2.022|  1.809|  1.65|
|apply+sum | 54.210| 53.668| 54.814| 50.778| 60.123| 72.54|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0631| 0.0676| 0.0842| 0.0905| 0.0985| 0.1166|
|rowSums   | 0.1236| 0.1268| 0.1722| 0.1640| 0.2031| 0.2702|
|apply+sum | 3.2871| 3.4711| 4.4294| 3.6240| 5.8009| 9.0884|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowSums   |  1.957|  1.877|  2.045|  1.813|  2.061|  2.317|
|apply+sum | 52.066| 51.378| 52.616| 40.059| 58.863| 77.917|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 58.51| 63.90| 78.92|  71.41| 94.89| 128.6|
|rowCounts | 63.13| 67.56| 84.18|  90.47| 98.55| 116.6|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.0000|
|rowCounts | 1.079| 1.057| 1.067|  1.267| 1.038| 0.9072|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.5185| 0.5632| 0.5924| 0.5865| 0.6051|  0.778|
|colSums   | 0.9454| 1.0092| 1.2610| 1.0453| 1.6122|  1.865|
|apply+sum | 5.7250| 5.9464| 8.4657| 7.0458| 9.6138| 27.261|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|colSums   |  1.823|  1.792|  2.129|  1.782|  2.664|  2.397|
|apply+sum | 11.041| 10.558| 14.290| 12.014| 15.887| 35.039|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|rowCounts | 0.5901| 0.6257| 0.6416| 0.6352|  0.655|  0.8688|
|rowSums   | 1.1564| 1.2263| 1.4662| 1.2929|  1.860|  1.9771|
|apply+sum | 5.8525| 6.4740| 8.8210| 7.7372| 10.000| 28.2629|


|expr      |   min|    lq|   mean| median|    uq|    max|
|:---------|-----:|-----:|------:|------:|-----:|------:|
|rowCounts | 1.000|  1.00|  1.000|  1.000|  1.00|  1.000|
|rowSums   | 1.960|  1.96|  2.285|  2.035|  2.84|  2.276|
|apply+sum | 9.917| 10.35| 13.748| 12.181| 15.27| 32.529|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 518.5| 563.2| 592.4|  586.5| 605.1| 778.0|
|rowCounts | 590.1| 625.7| 641.6|  635.2| 655.0| 868.8|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCounts | 1.138| 1.111| 1.083|  1.083| 1.082| 1.117|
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



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|colCounts | 0.5097| 0.5626| 0.5874| 0.5807| 0.6021|  0.6783|
|colSums   | 0.9416| 1.0373| 1.5799| 1.5402| 1.6507| 15.9590|
|apply+sum | 3.0057| 3.6698| 4.3511| 4.5892| 4.9723|  6.9596|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000|  1.00|
|colSums   | 1.847| 1.844| 2.690|  2.652| 2.742| 23.53|
|apply+sum | 5.897| 6.523| 7.407|  7.903| 8.259| 10.26|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.5786| 0.6304| 0.6663| 0.6404| 0.6741|  1.473|
|rowSums   | 1.1618| 1.2457| 1.6215| 1.5331| 1.8934|  2.794|
|apply+sum | 3.0612| 4.1442| 5.1845| 5.0718| 5.6946| 18.999|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|rowCounts | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|rowSums   | 2.008| 1.976| 2.434|  2.394| 2.809|  1.897|
|apply+sum | 5.291| 6.574| 7.782|  7.920| 8.448| 12.900|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colCounts | 509.7| 562.6| 587.4|  580.7| 602.1|  678.3|
|rowCounts | 578.6| 630.4| 666.3|  640.4| 674.1| 1472.8|


|expr      |   min|   lq|  mean| median|   uq|   max|
|:---------|-----:|----:|-----:|------:|----:|-----:|
|colCounts | 1.000| 1.00| 1.000|  1.000| 1.00| 1.000|
|rowCounts | 1.135| 1.12| 1.134|  1.103| 1.12| 2.171|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0054| 0.0065| 0.0094| 0.0087| 0.0098| 0.0778|
|colSums   | 0.0085| 0.0104| 0.0124| 0.0123| 0.0139| 0.0269|
|apply+sum | 0.0670| 0.0728| 0.0787| 0.0747| 0.0770| 0.2221|


|expr      |    min|     lq| mean| median|    uq|    max|
|:---------|------:|------:|----:|------:|-----:|------:|
|colCounts |  1.000|  1.000| 1.00|  1.000| 1.000| 1.0000|
|colSums   |  1.571|  1.588| 1.32|  1.422| 1.412| 0.3465|
|apply+sum | 12.427| 11.116| 8.39|  8.621| 7.843| 2.8564|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0054| 0.0065| 0.0086| 0.0081| 0.0096| 0.0320|
|rowSums   | 0.0077| 0.0102| 0.0119| 0.0117| 0.0135| 0.0262|
|apply+sum | 0.0685| 0.0720| 0.0789| 0.0741| 0.0768| 0.2356|


|expr      |    min|     lq|  mean| median|    uq|    max|
|:---------|------:|------:|-----:|------:|-----:|------:|
|rowCounts |  1.000|  1.000| 1.000|  1.000| 1.000| 1.0000|
|rowSums   |  1.429|  1.559| 1.392|  1.452| 1.400| 0.8193|
|apply+sum | 12.713| 10.999| 9.197|  9.166| 7.979| 7.3733|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |  min|    lq|  mean| median|    uq|   max|
|:--|:---------|----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 5.39| 6.545| 8.574|  8.085| 9.625| 31.95|
|1  |colCounts | 5.39| 6.545| 9.382|  8.662| 9.817| 77.76|


|   |expr      | min| lq|  mean| median|   uq|   max|
|:--|:---------|---:|--:|-----:|------:|----:|-----:|
|2  |rowCounts |   1|  1| 1.000|  1.000| 1.00| 1.000|
|1  |colCounts |   1|  1| 1.094|  1.071| 1.02| 2.434|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0204| 0.0364| 0.0475| 0.0418| 0.0595| 0.0778|
|colSums   | 0.1001| 0.1690| 0.1744| 0.1732| 0.1892| 0.2572|
|apply+sum | 0.5740| 1.0502| 1.0888| 1.1106| 1.1616| 2.1442|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|colSums   |  4.905|  4.645|  3.673|  4.147|  3.181|  3.307|
|apply+sum | 28.130| 28.867| 22.934| 26.589| 19.530| 27.574|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0231| 0.0248| 0.0332| 0.0283| 0.0383| 0.0601|
|rowSums   | 0.1205| 0.1226| 0.1413| 0.1286| 0.1380| 0.2179|
|apply+sum | 0.5690| 0.5946| 0.6758| 0.6485| 0.6725| 1.0763|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowSums   |  5.216|  4.938|  4.258|  4.544|  3.603|  3.628|
|apply+sum | 24.633| 23.945| 20.371| 22.917| 17.557| 17.923|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |  min|    lq|  mean| median|    uq|   max|
|:--|:---------|----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 23.1| 24.83| 33.17|  28.30| 38.30| 60.05|
|1  |colCounts | 20.4| 36.38| 47.47|  41.77| 59.48| 77.76|


|   |expr      |    min|    lq|  mean| median|    uq|   max|
|:--|:---------|------:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCounts | 0.8834| 1.465| 1.431|  1.476| 1.553| 1.295|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0192| 0.0244| 0.0368| 0.0320| 0.0429| 0.1971|
|colSums   | 0.0982| 0.1020| 0.1384| 0.1124| 0.1705| 0.4192|
|apply+sum | 0.3230| 0.3520| 0.5019| 0.4974| 0.5805| 1.2122|


|expr      |   min|     lq|   mean| median|     uq|   max|
|:---------|-----:|------:|------:|------:|------:|-----:|
|colCounts |  1.00|  1.000|  1.000|  1.000|  1.000| 1.000|
|colSums   |  5.10|  4.173|  3.758|  3.518|  3.973| 2.127|
|apply+sum | 16.78| 14.401| 13.632| 15.566| 13.524| 6.150|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0258| 0.0304| 0.0348| 0.0329| 0.0379| 0.0704|
|rowSums   | 0.1213| 0.1259| 0.1538| 0.1326| 0.1844| 0.2202|
|apply+sum | 0.3211| 0.3511| 0.4282| 0.4175| 0.4823| 0.5751|


|expr      |    min|     lq|   mean| median|     uq|   max|
|:---------|------:|------:|------:|------:|------:|-----:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000| 1.000|
|rowSums   |  4.701|  4.139|  4.416|  4.029|  4.863| 3.126|
|apply+sum | 12.447| 11.544| 12.293| 12.684| 12.720| 8.164|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colCounts | 19.25| 24.45| 36.82|  31.95| 42.92| 197.10|
|rowCounts | 25.79| 30.41| 34.83|  32.91| 37.92|  70.45|


|expr      |  min|    lq|  mean| median|     uq|    max|
|:---------|----:|-----:|-----:|------:|------:|------:|
|colCounts | 1.00| 1.000| 1.000|   1.00| 1.0000| 1.0000|
|rowCounts | 1.34| 1.244| 0.946|   1.03| 0.8834| 0.3574|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0296| 0.0329| 0.0476| 0.0375| 0.0622| 0.0835|
|colSums   | 0.1028| 0.1053| 0.1427| 0.1394| 0.1511| 0.3699|
|apply+sum | 3.0057| 3.3004| 4.1693| 3.5040| 5.4392| 7.4962|


|expr      |     min|      lq|   mean| median|    uq|    max|
|:---------|-------:|-------:|------:|------:|-----:|------:|
|colCounts |   1.000|   1.000|  1.000|  1.000|  1.00|  1.000|
|colSums   |   3.467|   3.199|  2.996|  3.713|  2.43|  4.428|
|apply+sum | 101.401| 100.272| 87.541| 93.358| 87.49| 89.736|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0243| 0.0285| 0.0470| 0.0491| 0.0635| 0.0989|
|rowSums   | 0.1228| 0.1257| 0.1567| 0.1546| 0.1675| 0.2483|
|apply+sum | 3.1532| 3.3291| 4.1146| 3.4686| 5.2015| 8.9929|


|expr      |     min|      lq|   mean| median|     uq|   max|
|:---------|-------:|-------:|------:|------:|------:|-----:|
|rowCounts |   1.000|   1.000|  1.000|  1.000|  1.000|  1.00|
|rowSums   |   5.063|   4.412|  3.333|  3.149|  2.636|  2.51|
|apply+sum | 130.011| 116.863| 87.510| 70.670| 81.890| 90.90|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 29.64| 32.91| 47.63|  37.53| 62.17| 83.54|
|rowCounts | 24.25| 28.49| 47.02|  49.08| 63.52| 98.93|


|expr      |    min|     lq|   mean| median|    uq|   max|
|:---------|------:|------:|------:|------:|-----:|-----:|
|colCounts | 1.0000| 1.0000| 1.0000|  1.000| 1.000| 1.000|
|rowCounts | 0.8182| 0.8655| 0.9872|  1.308| 1.022| 1.184|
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



|expr      |    min|    lq|   mean| median|      uq|     max|
|:---------|------:|-----:|------:|------:|-------:|-------:|
|colCounts | 0.1621| 0.179| 0.2197| 0.2121|  0.2377|  0.4404|
|colSums   | 0.9451| 1.052| 1.4560| 1.5106|  1.7105|  4.1537|
|apply+sum | 5.7304| 7.102| 9.7842| 9.1459| 10.3670| 31.0658|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|colSums   |  5.831|  5.875|  6.627|  7.122|  7.196|  9.432|
|apply+sum | 35.359| 39.677| 44.534| 43.119| 43.612| 70.542|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|rowCounts | 0.1879| 0.2265| 0.2464| 0.2418| 0.2712|  0.4138|
|rowSums   | 1.1487| 1.2353| 1.5082| 1.3656| 1.8676|  2.3351|
|apply+sum | 5.6419| 6.7923| 8.8783| 7.5828| 9.9083| 28.8973|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowSums   |  6.115|  5.453|  6.121|  5.649|  6.886|  5.643|
|apply+sum | 30.033| 29.982| 36.033| 31.366| 36.535| 69.830|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 162.1| 179.0| 219.7|  212.1| 237.7| 440.4|
|rowCounts | 187.9| 226.5| 246.4|  241.8| 271.2| 413.8|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|colCounts | 1.000| 1.000| 1.000|   1.00| 1.000| 1.0000|
|rowCounts | 1.159| 1.266| 1.121|   1.14| 1.141| 0.9397|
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



|expr      |    min|     lq|  mean| median|     uq|    max|
|:---------|------:|------:|-----:|------:|------:|------:|
|colCounts | 0.1528| 0.1898| 0.211| 0.2029| 0.2202| 0.4646|
|colSums   | 0.9293| 1.0159| 1.478| 1.4422| 1.6337| 9.3190|
|apply+sum | 2.9403| 3.0958| 4.175| 4.1435| 4.9109| 6.8202|


|expr      |    min|     lq|   mean| median|    uq|   max|
|:---------|------:|------:|------:|------:|-----:|-----:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.00|  1.00|
|colSums   |  6.081|  5.353|  7.004|  7.109|  7.42| 20.06|
|apply+sum | 19.239| 16.312| 19.790| 20.424| 22.30| 14.68|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|rowCounts | 0.1917| 0.2323| 0.2561| 0.2469| 0.2675|  0.5093|
|rowSums   | 1.1599| 1.2365| 1.5647| 1.3164| 1.8955|  4.3584|
|apply+sum | 3.0977| 3.9691| 4.8852| 4.4689| 5.6596| 14.8839|


|expr      |   min|     lq|   mean| median|     uq|    max|
|:---------|-----:|------:|------:|------:|------:|------:|
|rowCounts |  1.00|  1.000|  1.000|   1.00|  1.000|  1.000|
|rowSums   |  6.05|  5.322|  6.109|   5.33|  7.085|  8.558|
|apply+sum | 16.16| 17.084| 19.072|  18.10| 21.154| 29.224|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 152.8| 189.8| 211.0|  202.9| 220.2| 464.6|
|rowCounts | 191.7| 232.3| 256.1|  246.9| 267.5| 509.3|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCounts | 1.254| 1.224| 1.214|  1.217| 1.215| 1.096|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0089| 0.0108| 0.0136| 0.0135| 0.0152| 0.0385|
|colSums   | 0.0131| 0.0154| 0.0178| 0.0177| 0.0192| 0.0335|
|apply+sum | 0.1012| 0.1074| 0.1168| 0.1109| 0.1207| 0.2725|


|expr      |    min|    lq|  mean| median|    uq|  max|
|:---------|------:|-----:|-----:|------:|-----:|----:|
|colCounts |  1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|colSums   |  1.478| 1.429| 1.313|  1.314| 1.266| 0.87|
|apply+sum | 11.433| 9.964| 8.590|  8.228| 7.936| 7.08|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0058| 0.0069| 0.0102| 0.0096| 0.0108| 0.0393|
|rowSums   | 0.0073| 0.0096| 0.0131| 0.0123| 0.0154| 0.0320|
|apply+sum | 0.0647| 0.0704| 0.0886| 0.0730| 0.1082| 0.2853|


|expr      |    min|     lq|  mean| median|     uq|    max|
|:---------|------:|------:|-----:|------:|------:|------:|
|rowCounts |  1.000|  1.000| 1.000|  1.000|  1.000| 1.0000|
|rowSums   |  1.267|  1.389| 1.280|  1.280|  1.429| 0.8137|
|apply+sum | 11.199| 10.166| 8.689|  7.579| 10.036| 7.2646|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|  mean| median|    uq|   max|
|:--|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 5.775|  6.93| 10.20|  9.625| 10.78| 39.27|
|1  |colCounts | 8.855| 10.78| 13.59| 13.474| 15.21| 38.50|


|   |expr      |   min|    lq|  mean| median|    uq|    max|
|:--|:---------|-----:|-----:|-----:|------:|-----:|------:|
|2  |rowCounts | 1.000| 1.000| 1.000|    1.0| 1.000| 1.0000|
|1  |colCounts | 1.533| 1.556| 1.332|    1.4| 1.411| 0.9804|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0358| 0.0456| 0.0675| 0.0701| 0.0820| 0.1190|
|colSums   | 0.0843| 0.0982| 0.1367| 0.1505| 0.1594| 0.2899|
|apply+sum | 0.5590| 0.5953| 0.8496| 0.9447| 1.0043| 1.8867|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|colSums   |  2.355|  2.152|  2.026|  2.148|  1.944|  2.437|
|apply+sum | 15.613| 13.050| 12.592| 13.483| 12.249| 15.861|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0389| 0.0433| 0.0665| 0.0666| 0.0801| 0.1066|
|rowSums   | 0.1051| 0.1134| 0.1537| 0.1650| 0.1844| 0.2595|
|apply+sum | 0.5628| 0.6598| 0.9048| 0.9976| 1.0573| 1.3035|


|expr      |    min|     lq|  mean| median|     uq|    max|
|:---------|------:|------:|-----:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.00|  1.000|  1.000|  1.000|
|rowSums   |  2.703|  2.618|  2.31|  2.477|  2.303|  2.433|
|apply+sum | 14.475| 15.235| 13.60| 14.980| 13.204| 12.224|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|  mean| median|    uq|   max|
|:--|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 38.88| 43.31| 66.53|  66.60| 80.07| 106.6|
|1  |colCounts | 35.80| 45.62| 67.47|  70.06| 82.00| 119.0|


|   |expr      |    min|    lq|  mean| median|    uq|   max|
|:--|:---------|------:|-----:|-----:|------:|-----:|-----:|
|2  |rowCounts | 1.0000| 1.000| 1.000|  1.000| 1.000| 1.000|
|1  |colCounts | 0.9208| 1.053| 1.014|  1.052| 1.024| 1.115|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.0350| 0.0366| 0.0423| 0.0404| 0.0439| 0.1128|
|colSums   | 0.0824| 0.0843| 0.0871| 0.0858| 0.0882| 0.1243|
|apply+sum | 0.3072| 0.3162| 0.3570| 0.3291| 0.3930| 0.6460|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|colSums   | 2.352| 2.305| 2.056|  2.124| 2.009| 1.102|
|apply+sum | 8.769| 8.647| 8.430|  8.143| 8.956| 5.727|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0420| 0.0454| 0.0551| 0.0483| 0.0581| 0.1062|
|rowSums   | 0.1051| 0.1068| 0.1168| 0.1097| 0.1136| 0.2448|
|apply+sum | 0.3080| 0.3228| 0.3818| 0.3867| 0.3977| 0.6717|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|rowCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowSums   | 2.505| 2.352| 2.120|  2.271| 1.954| 2.304|
|apply+sum | 7.339| 7.106| 6.931|  8.004| 6.841| 6.322|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 35.03| 36.57| 42.35|  40.42| 43.89| 112.8|
|rowCounts | 41.96| 45.43| 55.10|  48.31| 58.13| 106.2|


|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.000|
|rowCounts | 1.198| 1.242| 1.301|  1.195| 1.325| 0.942|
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



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|colCounts | 0.0393| 0.0429| 0.0652| 0.0691| 0.0797|  0.1163|
|colSums   | 0.0862| 0.0889| 0.1222| 0.1218| 0.1351|  0.1902|
|apply+sum | 2.9896| 3.1745| 3.9803| 3.2989| 4.9018| 15.1710|


|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.000|   1.000|
|colSums   |  2.196|  2.072|  1.875|  1.763|  1.696|   1.636|
|apply+sum | 76.136| 73.959| 61.051| 47.740| 61.514| 130.496|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts | 0.0397| 0.0441| 0.0715| 0.0758| 0.0845| 0.1405|
|rowSums   | 0.1066| 0.1089| 0.1455| 0.1394| 0.1786| 0.2498|
|apply+sum | 2.9518| 3.1560| 3.9312| 3.3262| 4.3727| 8.9760|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowSums   |  2.689|  2.472|  2.036|  1.838|  2.114|  1.778|
|apply+sum | 74.443| 71.601| 55.003| 43.860| 51.749| 63.882|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 39.27| 42.92| 65.20|  69.10| 79.69| 116.3|
|rowCounts | 39.65| 44.08| 71.47|  75.84| 84.50| 140.5|


|expr      |  min|    lq|  mean| median|   uq|   max|
|:---------|----:|-----:|-----:|------:|----:|-----:|
|colCounts | 1.00| 1.000| 1.000|  1.000| 1.00| 1.000|
|rowCounts | 1.01| 1.027| 1.096|  1.097| 1.06| 1.209|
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



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|colCounts | 0.3172| 0.3253| 0.4345| 0.3801| 0.5632|  0.7233|
|colSums   | 0.7653| 0.7926| 1.0380| 0.8377| 1.3289|  1.5544|
|apply+sum | 5.3339| 5.6717| 7.6726| 6.9423| 8.7100| 23.4602|


|expr      |    min|     lq|   mean| median|    uq|    max|
|:---------|------:|------:|------:|------:|-----:|------:|
|colCounts |  1.000|  1.000|  1.000|  1.000|  1.00|  1.000|
|colSums   |  2.413|  2.437|  2.389|  2.204|  2.36|  2.149|
|apply+sum | 16.816| 17.436| 17.660| 18.262| 15.47| 32.434|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|rowCounts | 0.3445| 0.3871| 0.4704| 0.4088| 0.6127|  0.7545|
|rowSums   | 0.9909| 1.0022| 1.1953| 1.0294| 1.5108|  1.6861|
|apply+sum | 5.4348| 5.9127| 7.6071| 6.2971| 8.6590| 23.2339|


|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|rowCounts |  1.000|  1.000|  1.000|  1.000|  1.000|  1.000|
|rowSums   |  2.876|  2.589|  2.541|  2.518|  2.466|  2.235|
|apply+sum | 15.774| 15.275| 16.170| 15.403| 14.133| 30.793|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 317.2| 325.3| 434.5|  380.1| 563.2| 723.3|
|rowCounts | 344.5| 387.1| 470.4|  408.8| 612.7| 754.5|


|expr      |   min|   lq|  mean| median|    uq|   max|
|:---------|-----:|----:|-----:|------:|-----:|-----:|
|colCounts | 1.000| 1.00| 1.000|  1.000| 1.000| 1.000|
|rowCounts | 1.086| 1.19| 1.083|  1.075| 1.088| 1.043|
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



|expr      |    min|     lq|   mean| median|     uq|    max|
|:---------|------:|------:|------:|------:|------:|------:|
|colCounts | 0.3122| 0.3355| 0.3995| 0.3748| 0.3851|  0.629|
|colSums   | 0.7614| 0.7815| 0.9268| 0.8022| 0.9901|  1.404|
|apply+sum | 2.8186| 3.3882| 3.7768| 3.6476| 3.8440| 12.977|


|expr      |   min|     lq|  mean| median|    uq|    max|
|:---------|-----:|------:|-----:|------:|-----:|------:|
|colCounts | 1.000|  1.000| 1.000|  1.000| 1.000|  1.000|
|colSums   | 2.439|  2.329| 2.320|  2.141| 2.571|  2.233|
|apply+sum | 9.028| 10.099| 9.453|  9.733| 9.980| 20.630|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|   mean| median|     uq|     max|
|:---------|------:|------:|------:|------:|------:|-------:|
|rowCounts | 0.3518| 0.3876| 0.4728| 0.4132| 0.6281|  0.8303|
|rowSums   | 0.9924| 1.0024| 1.1428| 1.0230| 1.0967|  1.7173|
|apply+sum | 2.9260| 3.6134| 4.5849| 4.5860| 5.0412| 13.3302|


|expr      |   min|    lq|  mean| median|    uq|    max|
|:---------|-----:|-----:|-----:|------:|-----:|------:|
|rowCounts | 1.000| 1.000| 1.000|  1.000| 1.000|  1.000|
|rowSums   | 2.821| 2.586| 2.417|  2.475| 1.746|  2.068|
|apply+sum | 8.316| 9.321| 9.698| 11.097| 8.027| 16.054|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|  mean| median|    uq|   max|
|:---------|-----:|-----:|-----:|------:|-----:|-----:|
|colCounts | 312.2| 335.5| 399.5|  374.8| 385.1| 629.0|
|rowCounts | 351.8| 387.6| 472.8|  413.2| 628.1| 830.3|


|expr      |   min|    lq|  mean| median|    uq|  max|
|:---------|-----:|-----:|-----:|------:|-----:|----:|
|colCounts | 1.000| 1.000| 1.000|  1.000| 1.000| 1.00|
|rowCounts | 1.127| 1.155| 1.183|  1.103| 1.631| 1.32|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
[1] markdown_0.7.7          microbenchmark_1.4-2    matrixStats_0.14.0-9000
[4] ggplot2_1.0.0           knitr_1.9.3             R.devices_2.13.0       
[7] R.utils_2.0.0           R.oo_1.19.0             R.methodsS3_1.7.0      

loaded via a namespace (and not attached):
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 1.04 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 16:59:17 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



