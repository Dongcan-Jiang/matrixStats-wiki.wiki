





[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks on multicore processing

This report benchmark the performance of colCounts() and rowCounts() on multicore processing.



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
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.004623| 0.004853| 0.0050788| 0.0049920| 0.0052615| 0.006077|
|2  |colCounts(mc.cores=2L) | 0.004712| 0.004947| 0.0054788| 0.0051375| 0.0053385| 0.035752|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.019252| 1.01937| 1.078769| 1.029147| 1.014635| 5.883166|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|-------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.00453| 0.004836| 0.0050954| 0.005043| 0.0052765| 0.007407|
|2  |rowCounts(mc.cores=2L) | 0.00471| 0.004886| 0.0053467| 0.005068| 0.0052570| 0.029699|


|   |expr                   |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.039735| 1.010339| 1.049319| 1.004957| 0.9963044| 4.009586|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|     uq|   max|
|:--|:---------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colCounts | 4.623| 4.853| 5.07879|  4.992| 5.2615| 6.077|
|2  |rowCounts | 4.530| 4.836| 5.09539|  5.043| 5.2765| 7.407|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 0.9798832| 0.996497| 1.003268| 1.010216| 1.002851| 1.218858|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.037578| 0.0386105| 0.0396089| 0.0390600| 0.0395250| 0.072220|
|2  |colCounts(mc.cores=2L) | 0.037749| 0.0387895| 0.0394828| 0.0390915| 0.0396205| 0.048661|


|   |expr                   |     min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.00455| 1.004636| 0.9968151| 1.000806| 1.002416| 0.6737884|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.036681| 0.037551| 0.0386017| 0.038086| 0.0388325| 0.053835|
|2  |rowCounts(mc.cores=2L) | 0.037008| 0.037881| 0.0392623| 0.038402| 0.0393415| 0.071695|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.008915| 1.008788| 1.017114| 1.008297| 1.013108| 1.331754|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCounts | 36.681| 37.5510| 38.60169| 38.086| 38.8325| 53.835|
|1  |colCounts | 37.578| 38.6105| 39.60894| 39.060| 39.5250| 72.220|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.024454| 1.028215| 1.026093| 1.025574| 1.017833| 1.341506|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.038382| 0.0390560| 0.0394717| 0.039340| 0.0397365| 0.042137|
|1  |colCounts              | 0.038141| 0.0390255| 0.0397666| 0.039352| 0.0396840| 0.070132|


|   |expr                   |      min|        lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colCounts              | 0.993721| 0.9992191| 1.007471| 1.000305| 0.9986788| 1.664381|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.036169| 0.0371950| 0.0384605| 0.037661| 0.0383605| 0.079523|
|2  |rowCounts(mc.cores=2L) | 0.036509| 0.0372485| 0.0380742| 0.037842| 0.0383080| 0.044396|


|   |expr                   |    min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowCounts              | 1.0000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCounts(mc.cores=2L) | 1.0094| 1.001438| 0.9899565| 1.004806| 0.9986314| 0.5582787|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCounts | 36.169| 37.1950| 38.46052| 37.661| 38.3605| 79.523|
|1  |colCounts | 38.141| 39.0255| 39.76662| 39.352| 39.6840| 70.132|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 1.054522| 1.049214| 1.033959| 1.044901| 1.034502| 0.8819084|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCounts              | 0.039106| 0.0399210| 0.0410575| 0.040432| 0.041249| 0.079456|
|2  |colCounts(mc.cores=2L) | 0.039411| 0.0401625| 0.0410850| 0.040649| 0.041235| 0.051372|


|   |expr                   |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.007799| 1.006049| 1.000669| 1.005367| 0.9996606| 0.6465465|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.037603| 0.0383695| 0.0390698| 0.0386795| 0.0394730| 0.044613|
|2  |rowCounts(mc.cores=2L) | 0.037933| 0.0384510| 0.0396342| 0.0388700| 0.0395815| 0.073841|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.008776| 1.002124| 1.014446| 1.004925| 1.002749| 1.655145|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowCounts | 37.603| 38.3695| 39.06982| 38.6795| 39.473| 44.613|
|1  |colCounts | 39.106| 39.9210| 41.05753| 40.4320| 41.249| 79.456|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.03997| 1.040436| 1.050876| 1.045308| 1.044993| 1.781006|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.423643| 0.4259275| 0.4407115| 0.4500275| 0.4514805| 0.456238|
|2  |colCounts(mc.cores=2L) | 0.423611| 0.4266550| 0.4433886| 0.4506265| 0.4521020| 0.498473|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.9999245| 1.001708| 1.006075| 1.001331| 1.001377| 1.092572|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.408585| 0.4193890| 0.4191876| 0.4205020| 0.4218360| 0.443239|
|1  |rowCounts              | 0.408024| 0.4192645| 0.4195684| 0.4206455| 0.4218695| 0.453386|


|   |expr                   |      min|        lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCounts(mc.cores=2L) | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowCounts              | 0.998627| 0.9997031| 1.000908| 1.000341| 1.000079| 1.022893|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCounts | 408.024| 419.2645| 419.5684| 420.6455| 421.8695| 453.386|
|1  |colCounts | 423.643| 425.9275| 440.7115| 450.0275| 451.4805| 456.238|


|   |expr      |     min|       lq|     mean|  median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowCounts | 1.00000| 1.000000| 1.000000| 1.00000| 1.00000| 1.00000|
|1  |colCounts | 1.03828| 1.015892| 1.050393| 1.06985| 1.07019| 1.00629|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts              | 0.406051| 0.4172030| 0.4260530| 0.4185865| 0.435793| 0.486140|
|2  |colCounts(mc.cores=2L) | 0.405983| 0.4167495| 0.4272764| 0.4190130| 0.442667| 0.549781|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.9998325| 0.998913| 1.002871| 1.001019| 1.015774| 1.130911|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.412159| 0.4164760| 0.4373784| 0.4394620| 0.4521345| 0.487585|
|2  |rowCounts(mc.cores=2L) | 0.412891| 0.4164015| 0.4387327| 0.4498175| 0.4520740| 0.501029|


|   |expr                   |      min|        lq|     mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |rowCounts              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.001776| 0.9998211| 1.003096| 1.023564| 0.9998662| 1.027573|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 406.051| 417.203| 426.0530| 418.5865| 435.7930| 486.140|
|2  |rowCounts | 412.159| 416.476| 437.3784| 439.4620| 452.1345| 487.585|


|   |expr      |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.015042| 0.9982574| 1.026582| 1.049871| 1.037498| 1.002972|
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
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.004385| 0.0046395| 0.0048795| 0.004797| 0.0049870| 0.008514|
|2  |colCounts(mc.cores=2L) | 0.004500| 0.0047620| 0.0051922| 0.004856| 0.0050905| 0.028879|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.026226| 1.026404| 1.064097| 1.012299| 1.020754| 3.391943|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.004527| 0.0047440| 0.0049235| 0.0048610| 0.0050200| 0.007057|
|2  |rowCounts(mc.cores=2L) | 0.004645| 0.0048495| 0.0052397| 0.0049675| 0.0051735| 0.028655|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.026066| 1.022239| 1.064221| 1.021909| 1.030578| 4.060507|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|    uq|   max|
|:--|:---------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colCounts | 4.385| 4.6395| 4.87948|  4.797| 4.987| 8.514|
|2  |rowCounts | 4.527| 4.7440| 4.92348|  4.861| 5.020| 7.057|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.032383| 1.022524| 1.009017| 1.013342| 1.006617| 0.8288701|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.018264| 0.018778| 0.0193615| 0.0189030| 0.0190655| 0.043921|
|2  |colCounts(mc.cores=2L) | 0.018587| 0.018903| 0.0192246| 0.0190045| 0.0191635| 0.027867|


|   |expr                   |      min|       lq|      mean|  median|      uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|-------:|---------:|
|1  |colCounts              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.00000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.017685| 1.006657| 0.9929303| 1.00537| 1.00514| 0.6344801|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.019678| 0.0200505| 0.0202823| 0.0202445| 0.0203765| 0.024322|
|2  |rowCounts(mc.cores=2L) | 0.019914| 0.0201985| 0.0205747| 0.0203280| 0.0204485| 0.045025|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.011993| 1.007381| 1.014414| 1.004125| 1.003534| 1.851205|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 18.264| 18.7780| 19.36147| 18.9030| 19.0655| 43.921|
|2  |rowCounts | 19.678| 20.0505| 20.28234| 20.2445| 20.3765| 24.322|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.07742| 1.067765| 1.047562| 1.070968| 1.068763| 0.553767|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.016098| 0.016329| 0.0167974| 0.0164515| 0.0165845| 0.041827|
|2  |colCounts(mc.cores=2L) | 0.016253| 0.016502| 0.0166103| 0.0166175| 0.0167145| 0.017337|


|   |expr                   |      min|       lq|      mean|  median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|-------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.009629| 1.010595| 0.9888578| 1.01009| 1.007839| 0.414493|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.019465| 0.0197435| 0.0201786| 0.0198805| 0.0200330| 0.044421|
|2  |rowCounts(mc.cores=2L) | 0.019465| 0.0198740| 0.0200216| 0.0200100| 0.0201385| 0.020898|


|   |expr                   | min|      lq|      mean|   median|       uq|       max|
|:--|:----------------------|---:|-------:|---------:|--------:|--------:|---------:|
|1  |rowCounts              |   1| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(mc.cores=2L) |   1| 1.00661| 0.9922185| 1.006514| 1.005266| 0.4704532|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 16.098| 16.3290| 16.79744| 16.4515| 16.5845| 41.827|
|2  |rowCounts | 19.465| 19.7435| 20.17860| 19.8805| 20.0330| 44.421|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.209156| 1.209107| 1.20129| 1.208431| 1.207935| 1.062017|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.017280| 0.017545| 0.0180218| 0.0176710| 0.0178235| 0.043939|
|2  |colCounts(mc.cores=2L) | 0.017394| 0.017677| 0.0178539| 0.0178035| 0.0179440| 0.020468|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.006597| 1.007524| 0.9906868| 1.007498| 1.006761| 0.4658276|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.019631| 0.0200105| 0.0201923| 0.020101| 0.0203000| 0.022820|
|2  |rowCounts(mc.cores=2L) | 0.019937| 0.0201115| 0.0205509| 0.020271| 0.0203915| 0.045972|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.015588| 1.005047| 1.017762| 1.008457| 1.004507| 2.014549|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 17.280| 17.5450| 18.02176| 17.671| 17.8235| 43.939|
|2  |rowCounts | 19.631| 20.0105| 20.19230| 20.101| 20.3000| 22.820|


|   |expr      |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.136053| 1.140524| 1.12044| 1.137513| 1.138946| 0.5193564|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.127525| 0.1279795| 0.1286278| 0.128153| 0.1283535| 0.150768|
|2  |colCounts(mc.cores=2L) | 0.127790| 0.1281405| 0.1289534| 0.128285| 0.1285100| 0.156719|


|   |expr                   |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.002078| 1.001258| 1.002532| 1.00103| 1.001219| 1.039471|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCounts              | 0.149706| 0.1501410| 0.1509597| 0.150283| 0.150467| 0.183313|
|2  |rowCounts(mc.cores=2L) | 0.149798| 0.1502215| 0.1505658| 0.150400| 0.150606| 0.153950|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(mc.cores=2L) | 1.000614| 1.000536| 0.997391| 1.000779| 1.000924| 0.8398204|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colCounts | 127.525| 127.9795| 128.6278| 128.153| 128.3535| 150.768|
|2  |rowCounts | 149.706| 150.1410| 150.9597| 150.283| 150.4670| 183.313|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.173935| 1.173164| 1.173617| 1.172684| 1.172286| 1.215861|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.121811| 0.122142| 0.1229645| 0.1222905| 0.1224535| 0.148353|
|2  |colCounts(mc.cores=2L) | 0.121929| 0.122293| 0.1228328| 0.1224715| 0.1226255| 0.143733|


|   |expr                   |      min|       lq|      mean|  median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colCounts              | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.000969| 1.001236| 0.9989292| 1.00148| 1.001405| 0.9688581|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.155021| 0.155449| 0.1580811| 0.155688| 0.1561340| 0.198135|
|2  |rowCounts(mc.cores=2L) | 0.155267| 0.155620| 0.1585141| 0.155801| 0.1561815| 0.197448|


|   |expr                   |      min|     lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|------:|--------:|--------:|--------:|---------:|
|1  |rowCounts              | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(mc.cores=2L) | 1.001587| 1.0011| 1.002739| 1.000726| 1.000304| 0.9965327|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 121.811| 122.142| 122.9645| 122.2905| 122.4535| 148.353|
|2  |rowCounts | 155.021| 155.449| 158.0811| 155.6880| 156.1340| 198.135|


|   |expr      |      min|       lq|     mean| median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowCounts | 1.272636| 1.272691| 1.285583| 1.2731| 1.275047| 1.335565|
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
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.004671| 0.0048165| 0.0049724| 0.004948| 0.0050845| 0.005583|
|2  |colCounts(mc.cores=2L) | 0.004710| 0.0049110| 0.0053239| 0.005045| 0.0051875| 0.029292|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.008349| 1.01962| 1.070688| 1.019604| 1.020258| 5.246642|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.004769| 0.005040| 0.0051976| 0.0051645| 0.0053045| 0.007351|
|2  |rowCounts(mc.cores=2L) | 0.004809| 0.005172| 0.0056226| 0.0053055| 0.0054935| 0.029995|


|   |expr                   |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.008387| 1.026191| 1.081772| 1.027302| 1.03563| 4.080397|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|   max|
|:--|:---------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCounts | 4.671| 4.8165| 4.97240| 4.9480| 5.0845| 5.583|
|2  |rowCounts | 4.769| 5.0400| 5.19762| 5.1645| 5.3045| 7.351|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.020981| 1.046403| 1.045294| 1.043755| 1.043269| 1.316676|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.044608| 0.0448675| 0.0452616| 0.0449765| 0.0450965| 0.071984|
|2  |colCounts(mc.cores=2L) | 0.044690| 0.0449975| 0.0452985| 0.0452190| 0.0454085| 0.048418|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.001838| 1.002897| 1.000815| 1.005392| 1.006919| 0.6726217|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.051642| 0.052112| 0.0523012| 0.0522545| 0.0524395| 0.054294|
|2  |rowCounts(mc.cores=2L) | 0.051928| 0.052218| 0.0527146| 0.0523190| 0.0526145| 0.077525|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.005538| 1.002034| 1.007904| 1.001234| 1.003337| 1.427874|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 44.608| 44.8675| 45.26162| 44.9765| 45.0965| 71.984|
|2  |rowCounts | 51.642| 52.1120| 52.30120| 52.2545| 52.4395| 54.294|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.157685| 1.161464| 1.155531| 1.161818| 1.162829| 0.7542509|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.043710| 0.0439535| 0.0443730| 0.044084| 0.0442430| 0.068695|
|2  |colCounts(mc.cores=2L) | 0.043838| 0.0440660| 0.0442517| 0.044181| 0.0443065| 0.048334|


|   |expr                   |      min|      lq|     mean| median|       uq|       max|
|:--|:----------------------|--------:|-------:|--------:|------:|--------:|---------:|
|1  |colCounts              | 1.000000| 1.00000| 1.000000| 1.0000| 1.000000| 1.0000000|
|2  |colCounts(mc.cores=2L) | 1.002928| 1.00256| 0.997267| 1.0022| 1.001435| 0.7036029|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.051227| 0.051559| 0.0520728| 0.0517130| 0.0518415| 0.077107|
|2  |rowCounts(mc.cores=2L) | 0.051403| 0.051638| 0.0518062| 0.0517565| 0.0519285| 0.053097|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(mc.cores=2L) | 1.003436| 1.001532| 0.9948806| 1.000841| 1.001678| 0.6886145|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 43.710| 43.9535| 44.37295| 44.084| 44.2430| 68.695|
|2  |rowCounts | 51.227| 51.5590| 52.07277| 51.713| 51.8415| 77.107|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.171974| 1.173035| 1.173525| 1.173056| 1.171745| 1.122454|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.046036| 0.0465170| 0.0506640| 0.0519575| 0.0521635| 0.071372|
|2  |colCounts(mc.cores=2L) | 0.046205| 0.0470925| 0.0524683| 0.0521920| 0.0524260| 0.076960|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.003671| 1.012372| 1.035612| 1.004513| 1.005032| 1.078294|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts              | 0.051524| 0.0518825| 0.0521285| 0.0520605| 0.052247| 0.054458|
|2  |rowCounts(mc.cores=2L) | 0.051616| 0.0519920| 0.0530404| 0.0521565| 0.052403| 0.079747|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.001786| 1.00211| 1.017493| 1.001844| 1.002986| 1.464376|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 46.036| 46.5170| 50.66404| 51.9575| 52.1635| 71.372|
|2  |rowCounts | 51.524| 51.8825| 52.12852| 52.0605| 52.2470| 54.458|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.119211| 1.115345| 1.028906| 1.001982| 1.001601| 0.7630163|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts              | 0.402798| 0.4032530| 0.4063273| 0.4034005| 0.404090| 0.445246|
|2  |colCounts(mc.cores=2L) | 0.403067| 0.4034225| 0.4059734| 0.4036360| 0.404271| 0.445978|


|   |expr                   |      min|      lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|---------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.000668| 1.00042| 0.9991289| 1.000584| 1.000448| 1.001644|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.453990| 0.4803540| 0.4862059| 0.4948545| 0.4953915| 0.537927|
|2  |rowCounts(mc.cores=2L) | 0.453637| 0.4686245| 0.4844738| 0.4949630| 0.4953380| 0.543721|


|   |expr                   |       min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 0.9992224| 0.9755816| 0.9964375| 1.000219| 0.999892| 1.010771|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 402.798| 403.253| 406.3273| 403.4005| 404.0900| 445.246|
|2  |rowCounts | 453.990| 480.354| 486.2059| 494.8545| 495.3915| 537.927|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.127091| 1.191198| 1.196587| 1.226708| 1.225944| 1.208157|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), `colCounts(mc.cores=2L)` = colCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), `rowCounts(mc.cores=2L)` = rowCounts(X, 
+     value = value, na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.397117| 0.3974295| 0.3990702| 0.3976445| 0.3978495| 0.427536|
|2  |colCounts(mc.cores=2L) | 0.397340| 0.3975890| 0.3992010| 0.3977965| 0.3983295| 0.430476|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.000562| 1.000401| 1.000328| 1.000382| 1.001207| 1.006877|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|     mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.459123| 0.4596245| 0.475682| 0.4601540| 0.4869115| 0.557000|
|2  |rowCounts(mc.cores=2L) | 0.459135| 0.4598660| 0.476833| 0.4603915| 0.4880385| 0.604671|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.000026| 1.000525| 1.00242| 1.000516| 1.002315| 1.085585|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 397.117| 397.4295| 399.0702| 397.6445| 397.8495| 427.536|
|2  |rowCounts | 459.123| 459.6245| 475.6820| 460.1540| 486.9115| 557.000|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.15614| 1.156493| 1.191976| 1.157199| 1.223858| 1.302814|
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
Total processing time was 11.84 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCounts_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:39:15 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



