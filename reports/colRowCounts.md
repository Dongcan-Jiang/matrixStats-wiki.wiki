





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



|expr      |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCounts | 0.010009| 0.0115500| 0.0173623| 0.014629| 0.0163615| 0.291796|   100|a   |
|colSums   | 0.015400| 0.0177090| 0.0199377| 0.020403| 0.0211740| 0.035416|   100|a   |
|apply+sum | 0.111638| 0.1222235| 0.1278364| 0.124534| 0.1274210| 0.282557|   100| b  |


|expr      |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|colSums   |  1.538615|  1.533247| 1.148333| 1.394696| 1.294136| 0.1213725|   100|a   |
|apply+sum | 11.153762| 10.582121| 7.362884| 8.512817| 7.787856| 0.9683375|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCounts | 0.008470| 0.0103940| 0.0159496| 0.0130895| 0.014629| 0.308349|   100|a   |
|rowSums   | 0.012705| 0.0150145| 0.0176164| 0.0180940| 0.019249| 0.031952|   100|a   |
|apply+sum | 0.099704| 0.1062480| 0.1131620| 0.1089430| 0.114140| 0.283327|   100| b  |


|expr      |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCounts |  1.00000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowSums   |  1.50000|  1.444535| 1.104502| 1.382329| 1.315811| 0.1036228|   100|a   |
|apply+sum | 11.77143| 10.222051| 7.094960| 8.322931| 7.802310| 0.9188517|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:--|:---------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowCounts |  8.470| 10.394| 15.94963| 13.0895| 14.6290| 308.349|   100|a   |
|1  |colCounts | 10.009| 11.550| 17.36228| 14.6290| 16.3615| 291.796|   100|a   |


|   |expr      |    min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCounts | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCounts | 1.1817| 1.111218| 1.088569| 1.117613| 1.118429| 0.9463173|   100|a   |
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



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCounts | 0.068522| 0.0756445| 0.0873161| 0.0798785| 0.098164| 0.171305|   100|a   |
|colSums   | 0.112793| 0.1693805| 0.1774339| 0.1755400| 0.185934| 0.284097|   100|a   |
|apply+sum | 0.664046| 1.0913450| 1.3604587| 1.1198320| 1.161792| 8.101355|   100| b  |


|expr      |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts | 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colSums   | 1.646084|  2.239165|  2.032086|  2.197588|  1.894116|  1.658428|   100|a   |
|apply+sum | 9.690990| 14.427288| 15.580840| 14.019192| 11.835214| 47.291994|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCounts | 0.063133| 0.0758365| 0.0860150| 0.085653| 0.0912350| 0.184009|   100|a   |
|rowSums   | 0.119336| 0.1312705| 0.1734727| 0.184779| 0.1967125| 0.294876|   100|a   |
|apply+sum | 0.594755| 0.6740550| 1.1052612| 1.079411| 1.2049065| 7.646724|   100| b  |


|expr      |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts | 1.000000| 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowSums   | 1.890232| 1.730967|  2.016772|  2.157297|  2.156108|  1.602509|   100|a   |
|apply+sum | 9.420668| 8.888266| 12.849631| 12.602139| 13.206626| 41.556250|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|     uq|     max| neval|cld |
|:---------|------:|-------:|--------:|-------:|------:|-------:|-----:|:---|
|colCounts | 68.522| 75.6445| 87.31613| 79.8785| 98.164| 171.305|   100|a   |
|rowCounts | 63.133| 75.8365| 86.01502| 85.6530| 91.235| 184.009|   100|a   |


|expr      |       min|       lq|      mean|   median|       uq|     max| neval|cld |
|:---------|---------:|--------:|---------:|--------:|--------:|-------:|-----:|:---|
|colCounts | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowCounts | 0.9213537| 1.002538| 0.9850989| 1.072291| 0.929414| 1.07416|   100|a   |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.057359| 0.0696780| 0.0799405| 0.0771845| 0.0893110| 0.140124|   100|a   |
|colSums   | 0.098934| 0.1133700| 0.1896792| 0.1607195| 0.1705355| 3.764850|   100| b  |
|apply+sum | 0.335680| 0.5385515| 0.5936729| 0.5945625| 0.6430660| 3.311759|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|colSums   | 1.724821| 1.627056| 2.372755| 2.082277| 1.909457| 26.86799|   100| b  |
|apply+sum | 5.852264| 7.729147| 7.426434| 7.703133| 7.200300| 23.63449|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.062748| 0.069293| 0.0819037| 0.0806490| 0.0921975| 0.115872|   100|a   |
|rowSums   | 0.121261| 0.128190| 0.2145780| 0.1922855| 0.2036415| 3.990048|   100| b  |
|apply+sum | 0.333371| 0.408052| 0.5333391| 0.5289270| 0.5668450| 4.375386|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|rowSums   | 1.932508| 1.849970| 2.619881| 2.384227| 2.208753| 34.43496|   100| b  |
|apply+sum | 5.312855| 5.888791| 6.511781| 6.558383| 6.148160| 37.76051|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:---------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|colCounts | 57.359| 69.678| 79.94051| 77.1845| 89.3110| 140.124|   100|a   |
|rowCounts | 62.748| 69.293| 81.90372| 80.6490| 92.1975| 115.872|   100|a   |


|expr      |      min|        lq|     mean|   median|      uq|       max| neval|cld |
|:---------|--------:|---------:|--------:|--------:|-------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|rowCounts | 1.093952| 0.9944746| 1.024558| 1.044886| 1.03232| 0.8269247|   100|a   |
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



|expr      |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts | 0.058899| 0.069677| 0.0842018| 0.0793015| 0.0989340|  0.128576|   100|a   |
|colSums   | 0.103169| 0.138007| 0.1630752| 0.1672635| 0.1963275|  0.266389|   100|a   |
|apply+sum | 3.222065| 3.640317| 5.4439490| 5.7652625| 6.3411530| 12.562585|   100| b  |


|expr      |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   100|a   |
|colSums   |  1.751626|  1.980668|  1.936717|  2.10921|  1.984429|  2.071841|   100|a   |
|apply+sum | 54.704919| 52.245605| 64.653563| 72.70055| 64.094780| 97.705521|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCounts | 0.062748| 0.0675605| 0.0858572| 0.0856535| 0.101821| 0.127806|   100|a   |
|rowSums   | 0.122416| 0.1266500| 0.1681912| 0.1612965| 0.203064| 0.240597|   100|a   |
|apply+sum | 3.193964| 3.5500450| 4.9017953| 5.2994685| 5.816077| 9.141500|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowSums   |  1.950915|  1.874616|  1.958963|  1.883128|  1.994323|  1.882517|   100|a   |
|apply+sum | 50.901447| 52.546162| 57.092400| 61.871009| 57.120599| 71.526376|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:---------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colCounts | 58.899| 69.6770| 84.20184| 79.3015|  98.934| 128.576|   100|a   |
|rowCounts | 62.748| 67.5605| 85.85723| 85.6535| 101.821| 127.806|   100|a   |


|expr      |      min|        lq|    mean|   median|       uq|       max| neval|cld |
|:---------|--------:|---------:|-------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCounts | 1.065349| 0.9696241| 1.01966| 1.080099| 1.029181| 0.9940113|   100|a   |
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



|expr      |      min|       lq|      mean|   median|         uq|        max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|----------:|----------:|-----:|:---|
|colCounts | 0.543941| 0.568770| 0.6300857| 0.585708|  0.6043785|   5.079467|   100|a   |
|colSums   | 0.931589| 1.000881| 1.7588859| 1.074407|  1.5910150|   6.936484|   100|a   |
|apply+sum | 5.748132| 6.323638| 9.6447502| 7.809945| 10.3970270| 112.871549|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colSums   |  1.712665|  1.759728|  2.791502|  1.834373|  2.632481|  1.365593|   100|a   |
|apply+sum | 10.567565| 11.118093| 15.307044| 13.334195| 17.202841| 22.221140|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|     mean|   median|        uq|       max| neval|cld |
|:---------|--------:|---------:|--------:|--------:|---------:|---------:|-----:|:---|
|rowCounts | 0.578972| 0.6161195| 0.631791| 0.628631|  0.645761|  0.753356|   100|a   |
|rowSums   | 1.146394| 1.1950900| 1.913376| 1.243594|  1.819870|  6.753247|   100| b  |
|apply+sum | 5.690003| 6.3086250| 8.706471| 7.543365| 10.553126| 15.655689|   100|  c |


|expr      |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|rowCounts | 1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   100|a   |
|rowSums   | 1.980051|  1.939705|  3.028494|  1.978258|  2.81818|  8.964217|   100| b  |
|apply+sum | 9.827769| 10.239288| 13.780619| 11.999670| 16.34215| 20.781263|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|  median|       uq|      max| neval|cld |
|:---------|-------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colCounts | 543.941| 568.7700| 630.0857| 585.708| 604.3785| 5079.467|   100|a   |
|rowCounts | 578.972| 616.1195| 631.7910| 628.631| 645.7610|  753.356|   100|a   |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCounts | 1.064402| 1.083249| 1.002706| 1.073284| 1.068471| 0.148314|   100|a   |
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



|expr      |      min|        lq|      mean|   median|        uq|        max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|---------:|----------:|-----:|:---|
|colCounts | 0.537396| 0.5616490| 0.5888726| 0.578202| 0.5953325|   0.806479|   100|a   |
|colSums   | 0.914652| 0.9616155| 1.4994001| 1.025325| 1.5534825|   5.791632|   100|a   |
|apply+sum | 3.097725| 3.1681705| 5.3927077| 4.153845| 5.5233185| 102.072824|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.00000|   100|a   |
|colSums   | 1.702007| 1.712129| 2.546222| 1.773300| 2.609437|   7.18138|   100|a   |
|apply+sum | 5.764325| 5.640837| 9.157682| 7.184072| 9.277704| 126.56600|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowCounts | 0.580511| 0.6209315| 0.6410145| 0.635560| 0.664816| 0.836891|   100|a   |
|rowSums   | 1.141774| 1.1879685| 1.7545475| 1.242247| 1.790999| 5.455566|   100| b  |
|apply+sum | 3.141224| 3.3027125| 4.6916567| 4.125552| 5.792401| 9.559175|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|rowSums   | 1.966843| 1.913204| 2.737142| 1.954571| 2.693977|  6.518849|   100| b  |
|apply+sum | 5.411136| 5.318964| 7.319112| 6.491207| 8.712788| 11.422246|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:---------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colCounts | 537.396| 561.6490| 588.8726| 578.202| 595.3325| 806.479|   100|a   |
|rowCounts | 580.511| 620.9315| 641.0145| 635.560| 664.8160| 836.891|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowCounts | 1.080229| 1.105551| 1.088545| 1.099201| 1.116714| 1.03771|   100| b  |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.005390| 0.0090470| 0.0118460| 0.0111640| 0.0142445| 0.031952|   100|a   |
|colSums   | 0.008085| 0.0111650| 0.0163615| 0.0142440| 0.0207885| 0.056589|   100|a   |
|apply+sum | 0.068523| 0.0731425| 0.1024911| 0.0808415| 0.1287680| 0.219425|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCounts |  1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|colSums   |  1.50000| 1.234111| 1.381183| 1.275887| 1.459405| 1.771063|   100|a   |
|apply+sum | 12.71299| 8.084724| 8.651973| 7.241267| 9.039840| 6.867332|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.005006| 0.0067380| 0.0098404| 0.0092400| 0.0102025| 0.055049|   100|a   |
|rowSums   | 0.008470| 0.0103945| 0.0134628| 0.0127050| 0.0142440| 0.032722|   100|a   |
|apply+sum | 0.068138| 0.0719870| 0.0830085| 0.0739125| 0.0777615| 0.218270|   100| b  |


|expr      |      min|        lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCounts |  1.00000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowSums   |  1.69197|  1.542668| 1.368118| 1.375000| 1.396128| 0.5944159|   100|a   |
|apply+sum | 13.61127| 10.683734| 8.435492| 7.999188| 7.621808| 3.9650130|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|     mean| median|      uq|    max| neval|cld |
|:--|:---------|-----:|-----:|--------:|------:|-------:|------:|-----:|:---|
|2  |rowCounts | 5.006| 6.738|  9.84039|  9.240| 10.2025| 55.049|   100|a   |
|1  |colCounts | 5.390| 9.047| 11.84598| 11.164| 14.2445| 31.952|   100| b  |


|   |expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCounts | 1.076708| 1.342683| 1.203812| 1.208225| 1.396177| 0.5804283|   100| b  |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.020404| 0.0267550| 0.0385041| 0.0365720| 0.0479275| 0.068138|   100|a   |
|colSums   | 0.098549| 0.1035535| 0.1820918| 0.1237635| 0.1720750| 4.580567|   100|a   |
|apply+sum | 0.569733| 0.6409490| 0.9499515| 1.0185890| 1.1015465| 7.250607|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|colSums   |  4.829886|  3.870435|  4.729153|  3.384105|  3.590319|  67.22485|   100|a   |
|apply+sum | 27.922613| 23.956232| 24.671438| 27.851608| 22.983600| 106.41062|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.023098| 0.0277175| 0.0374416| 0.0354170| 0.0411910| 0.084691|   100|a   |
|rowSums   | 0.120876| 0.1243410| 0.2023788| 0.1403165| 0.1859335| 4.628301|   100| b  |
|apply+sum | 0.580896| 0.6394095| 0.8642454| 0.6821390| 1.0014585| 7.344151|   100|  c |


|expr      |      min|        lq|     mean|   median|        uq|      max| neval|cld |
|:---------|--------:|---------:|--------:|--------:|---------:|--------:|-----:|:---|
|rowCounts |  1.00000|  1.000000|  1.00000|  1.00000|  1.000000|  1.00000|   100|a   |
|rowSums   |  5.23318|  4.486011|  5.40518|  3.96184|  4.513935| 54.64927|   100| b  |
|apply+sum | 25.14919| 23.068801| 23.08246| 19.26021| 24.312556| 86.71702|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|2  |rowCounts | 23.098| 27.7175| 37.44165| 35.417| 41.1910| 84.691|   100|a   |
|1  |colCounts | 20.404| 26.7550| 38.50410| 36.572| 47.9275| 68.138|   100|a   |


|   |expr      |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCounts | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCounts | 0.8833665| 0.9652746| 1.028376| 1.032612| 1.163543| 0.8045483|   100|a   |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.019249| 0.0240605| 0.0335074| 0.0298350| 0.0377265| 0.173616|   100|a   |
|colSums   | 0.098934| 0.1022060| 0.1685376| 0.1145245| 0.1664935| 3.632810|   100| b  |
|apply+sum | 0.324517| 0.3437650| 0.5039826| 0.5169935| 0.5866710| 3.428015|   100|  c |


|expr      |       min|        lq|     mean|    median|        uq|      max| neval|cld |
|:---------|---------:|---------:|--------:|---------:|---------:|--------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|   100|a   |
|colSums   |  5.139696|  4.247875|  5.02987|  3.838596|  4.413171| 20.92440|   100| b  |
|apply+sum | 16.858902| 14.287525| 15.04096| 17.328423| 15.550634| 19.74481|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.026178| 0.0286805| 0.0342810| 0.0315670| 0.0365720| 0.097010|   100|a   |
|rowSums   | 0.120877| 0.1235710| 0.1567926| 0.1249180| 0.1295375| 2.842501|   100| b  |
|apply+sum | 0.322592| 0.3399155| 0.4190541| 0.4061275| 0.4157515| 2.994942|   100|  c |


|expr      |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|rowSums   |  4.617503|  4.308537|  4.573741|  3.957234|  3.541986| 29.30111|   100| b  |
|apply+sum | 12.323019| 11.851798| 12.224074| 12.865572| 11.368028| 30.87251|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean| median|      uq|     max| neval|cld |
|:---------|------:|-------:|--------:|------:|-------:|-------:|-----:|:---|
|colCounts | 19.249| 24.0605| 33.50735| 29.835| 37.7265| 173.616|   100|a   |
|rowCounts | 26.178| 28.6805| 34.28105| 31.567| 36.5720|  97.010|   100|a   |


|expr      |      min|       lq|    mean|   median|        uq|       max| neval|cld |
|:---------|--------:|--------:|-------:|--------:|---------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowCounts | 1.359967| 1.192016| 1.02309| 1.058053| 0.9693982| 0.5587619|   100|a   |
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



|expr      |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts | 0.028873| 0.0379190| 0.0527782| 0.0438855| 0.0687155|  0.110098|   100|a   |
|colSums   | 0.102783| 0.1430115| 0.1680525| 0.1630285| 0.1982525|  0.378411|   100|a   |
|apply+sum | 3.021119| 4.2362255| 5.2840507| 5.5425670| 5.8998040| 10.817204|   100| b  |


|expr      |        min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|----------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts |   1.000000|   1.0000|   1.00000|   1.00000|  1.000000|  1.000000|   100|a   |
|colSums   |   3.559831|   3.7715|   3.18413|   3.71486|  2.885121|  3.437038|   100|a   |
|apply+sum | 104.634745| 111.7178| 100.11811| 126.29609| 85.858416| 98.250686|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts | 0.024253| 0.0388815| 0.0569703| 0.0569740| 0.0762210|  0.104323|   100|a   |
|rowSums   | 0.123956| 0.1822765| 0.1995995| 0.2001765| 0.2196175|  0.339145|   100|a   |
|apply+sum | 3.108119| 5.6020420| 6.0222382| 5.9729450| 6.5130355| 10.624342|   100| b  |


|expr      |        min|         lq|       mean|     median|        uq|        max| neval|cld |
|:---------|----------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|rowCounts |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|   100|a   |
|rowSums   |   5.110955|   4.688001|   3.503572|   3.513471|  2.881325|   3.250913|   100|a   |
|apply+sum | 128.154002| 144.079884| 105.708400| 104.836329| 85.449358| 101.840840|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:---------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colCounts | 28.873| 37.9190| 52.77817| 43.8855| 68.7155| 110.098|   100|a   |
|rowCounts | 24.253| 38.8815| 56.97029| 56.9740| 76.2210| 104.323|   100|a   |


|expr      |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCounts | 0.8399889| 1.025383| 1.079429| 1.298242| 1.109226| 0.9475467|   100|a   |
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



|expr      |      min|       lq|      mean|   median|         uq|       max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|----------:|---------:|-----:|:---|
|colCounts | 0.162067| 0.176695| 0.2236822| 0.209801|  0.2479115|  0.516224|   100|a   |
|colSums   | 0.906567| 1.015509| 1.6263925| 1.432029|  1.5376990|  6.909538|   100| b  |
|apply+sum | 5.502146| 6.321135| 9.2982801| 9.460049| 10.2569035| 23.680437|   100|  c |


|expr      |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|colSums   |  5.593779|  5.747242|  7.270998|  6.825654|  6.202613| 13.38477|   100| b  |
|apply+sum | 33.949823| 35.774275| 41.569164| 45.090581| 41.373246| 45.87241|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|       mean|   median|        uq|        max| neval|cld |
|:---------|--------:|---------:|----------:|--------:|---------:|----------:|-----:|:---|
|rowCounts | 0.186704| 0.2244295|  0.2410475| 0.236555|  0.254648|   0.391499|   100|a   |
|rowSums   | 1.122142| 1.1692980|  1.7172724| 1.224347|  1.694376|   9.533768|   100|a   |
|apply+sum | 5.779698| 6.6589330| 10.1213538| 7.994146| 11.110924| 113.796208|   100| b  |


|expr      |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|rowSums   |  6.010273|  5.21009|  7.124207|  5.175739|  6.653795|  24.35196|   100|a   |
|apply+sum | 30.956477| 29.67049| 41.989041| 33.794025| 43.632479| 290.66794|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|  median|       uq|     max| neval|cld |
|:---------|-------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|colCounts | 162.067| 176.6950| 223.6822| 209.801| 247.9115| 516.224|   100|a   |
|rowCounts | 186.704| 224.4295| 241.0475| 236.555| 254.6480| 391.499|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCounts | 1.152017| 1.270152| 1.077634| 1.127521| 1.027173| 0.7583898|   100| b  |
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



|expr      |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCounts | 0.151673| 0.197097| 0.2334138| 0.225199| 0.2719705| 0.362628|   100|a   |
|colSums   | 0.913496| 0.972009| 1.5952767| 1.453394| 1.5627215| 6.992302|   100| b  |
|apply+sum | 2.993402| 3.838376| 5.2757549| 5.158767| 6.4129475| 9.113784|   100|  c |


|expr      |       min|        lq|      mean|    median|        uq|     max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|-------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000|   100|a   |
|colSums   |  6.022799|  4.931628|  6.834542|  6.453821|  5.745923| 19.2823|   100| b  |
|apply+sum | 19.735892| 19.474553| 22.602581| 22.907595| 23.579570| 25.1326|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowCounts | 0.190938| 0.2148055| 0.2377754| 0.2373245| 0.2507985|   0.387649|   100|a   |
|rowSums   | 1.133305| 1.1879690| 1.6989216| 1.2511010| 1.7359500|   5.284262|   100|a   |
|apply+sum | 3.010341| 3.1974275| 5.7511229| 4.5784495| 5.6428465| 107.566885|   100| b  |


|expr      |       min|       lq|     mean|    median|        uq|       max| neval|cld |
|:---------|---------:|--------:|--------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.00000|  1.00000|  1.000000|  1.000000|   1.00000|   100|a   |
|rowSums   |  5.935461|  5.53044|  7.14507|  5.271689|  6.921692|  13.63156|   100|a   |
|apply+sum | 15.766065| 14.88522| 24.18721| 19.291938| 22.499523| 277.48526|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCounts | 151.673| 197.0970| 233.4138| 225.1990| 271.9705| 362.628|   100|a   |
|rowCounts | 190.938| 214.8055| 237.7754| 237.3245| 250.7985| 387.649|   100|a   |


|expr      |      min|       lq|     mean|   median|        uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|rowCounts | 1.258879| 1.089847| 1.018686| 1.053843| 0.9221533| 1.068999|   100|a   |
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



|expr      |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCounts | 0.005006| 0.0065450| 0.0083352| 0.0078925| 0.009817| 0.031952|   100|a   |
|colSums   | 0.007315| 0.0092390| 0.0108413| 0.0105875| 0.012319| 0.026562|   100|a   |
|apply+sum | 0.065828| 0.0694855| 0.0724724| 0.0712170| 0.072757| 0.212880|   100| b  |


|expr      |       min|        lq|     mean|   median|       uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|colSums   |  1.461246|  1.411612| 1.300672| 1.341463| 1.254864| 0.8313095|   100|a   |
|apply+sum | 13.149820| 10.616578| 8.694791| 9.023377| 7.411327| 6.6624937|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowCounts | 0.007700| 0.011164| 0.0131509| 0.013089| 0.014629| 0.038881|   100|a   |
|rowSums   | 0.008085| 0.014244| 0.0163423| 0.016939| 0.018671| 0.032337|   100|a   |
|apply+sum | 0.067368| 0.108558| 0.1119340| 0.112407| 0.114910| 0.288717|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowSums   | 1.050000| 1.275887| 1.242671| 1.294140| 1.276301| 0.8316916|   100|a   |
|apply+sum | 8.749091| 9.723934| 8.511492| 8.587898| 7.854946| 7.4256578|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|     lq|     mean|  median|     uq|    max| neval|cld |
|:---------|-----:|------:|--------:|-------:|------:|------:|-----:|:---|
|colCounts | 5.006|  6.545|  8.33515|  7.8925|  9.817| 31.952|   100|a   |
|rowCounts | 7.700| 11.164| 13.15092| 13.0890| 14.629| 38.881|   100| b  |


|expr      |      min|      lq|     mean|  median|      uq|      max| neval|cld |
|:---------|--------:|-------:|--------:|-------:|-------:|--------:|-----:|:---|
|colCounts | 1.000000| 1.00000| 1.000000| 1.00000| 1.00000| 1.000000|   100|a   |
|rowCounts | 1.538154| 1.70573| 1.577766| 1.65841| 1.49017| 1.216857|   100| b  |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.035417| 0.0377270| 0.0474272| 0.0415755| 0.0498525| 0.107403|   100|a   |
|colSums   | 0.083151| 0.0852680| 0.0984722| 0.0885405| 0.0950850| 0.176310|   100|a   |
|apply+sum | 0.540476| 0.5604935| 0.7462956| 0.6014910| 0.6471085| 4.975915|   100| b  |


|expr      |       min|        lq|     mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   100|a   |
|colSums   |  2.347771|  2.260132|  2.07628|  2.129632|  1.907327|  1.641574|   100|a   |
|apply+sum | 15.260355| 14.856562| 15.73560| 14.467439| 12.980462| 46.329386|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.039266| 0.0421535| 0.0535288| 0.0458105| 0.0648655| 0.105863|   100|a   |
|rowSums   | 0.104708| 0.1064405| 0.1225664| 0.1110600| 0.1193365| 0.256381|   100|a   |
|apply+sum | 0.548560| 0.6421040| 0.8632253| 0.6646235| 0.9454470| 6.663552|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowSums   |  2.666633|  2.525069|  2.289728|  2.424335|  1.839753|  2.421819|   100|a   |
|apply+sum | 13.970356| 15.232519| 16.126371| 14.508104| 14.575499| 62.945052|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:---------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colCounts | 35.417| 37.7270| 47.42721| 41.5755| 49.8525| 107.403|   100|a   |
|rowCounts | 39.266| 42.1535| 53.52880| 45.8105| 64.8655| 105.863|   100| b  |


|expr      |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCounts | 1.108677| 1.11733| 1.128652| 1.101863| 1.301148| 0.9856615|   100| b  |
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



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCounts | 0.035416| 0.0404210| 0.0581829| 0.0525475| 0.0746820| 0.122417|   100|a   |
|colSums   | 0.083151| 0.0866155| 0.1862185| 0.1381990| 0.1470535| 4.078202|   100| b  |
|apply+sum | 0.309889| 0.3277885| 0.4737675| 0.5144915| 0.5597240| 1.150628|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|colSums   | 2.347837| 2.142834| 3.200573| 2.629982| 1.969062| 33.31402|   100| b  |
|apply+sum | 8.749972| 8.109362| 8.142733| 9.790980| 7.494764|  9.39925|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.042346| 0.0473500| 0.0624482| 0.0617865| 0.0754520| 0.102398|   100|a   |
|rowSums   | 0.105094| 0.1106750| 0.1508990| 0.1643765| 0.1749625| 0.250221|   100| b  |
|apply+sum | 0.308734| 0.3283665| 0.5134139| 0.4960140| 0.5223830| 3.816434|   100|  c |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|rowSums   | 2.481793| 2.337381| 2.416385| 2.660395| 2.318858|  2.443612|   100| b  |
|apply+sum | 7.290748| 6.934879| 8.221431| 8.027870| 6.923382| 37.270591|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|     mean|  median|     uq|     max| neval|cld |
|:---------|------:|------:|--------:|-------:|------:|-------:|-----:|:---|
|colCounts | 35.416| 40.421| 58.18286| 52.5475| 74.682| 122.417|   100|a   |
|rowCounts | 42.346| 47.350| 62.44824| 61.7865| 75.452| 102.398|   100|a   |


|expr      |      min|       lq|    mean|   median|      uq|       max| neval|cld |
|:---------|--------:|--------:|-------:|--------:|-------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.0000000|   100|a   |
|rowCounts | 1.195674| 1.171421| 1.07331| 1.175822| 1.01031| 0.8364688|   100|a   |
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



|expr      |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:---------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colCounts | 0.039266| 0.042731| 0.0696506| 0.068138| 0.0829585| 0.230588|   100|a   |
|colSums   | 0.086231| 0.099319| 0.1339957| 0.123379| 0.1701500| 0.195942|   100|a   |
|apply+sum | 2.913332| 3.249011| 4.6586393| 5.145872| 5.4324695| 8.617193|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|colSums   |  2.196073|  2.324285|  1.923826|  1.810722|  2.051026|  0.8497493|   100|a   |
|apply+sum | 74.194774| 76.034062| 66.885798| 75.521317| 65.484182| 37.3705180|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCounts | 0.038496| 0.0421535| 0.0662631| 0.0702555| 0.0802635| 0.115872|   100|a   |
|rowSums   | 0.106248| 0.1097125| 0.1392041| 0.1366595| 0.1616815| 0.221734|   100|a   |
|apply+sum | 2.892159| 3.0709705| 3.9568761| 3.2711460| 4.8494570| 8.408933|   100| b  |


|expr      |       min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowSums   |  2.759975|  2.60269|  2.100779|  1.945179|  2.014384|  1.913612|   100|a   |
|apply+sum | 75.128819| 72.85209| 59.714660| 46.560710| 60.419207| 72.570880|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:---------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|colCounts | 39.266| 42.7310| 69.65065| 68.1380| 82.9585| 230.588|   100|a   |
|rowCounts | 38.496| 42.1535| 66.26306| 70.2555| 80.2635| 115.872|   100|a   |


|expr      |       min|        lq|      mean|   median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|colCounts | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|rowCounts | 0.9803902| 0.9864852| 0.9513631| 1.031077| 0.9675139| 0.5025066|   100|a   |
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



|expr      |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|colCounts | 0.316048| 0.3270190| 0.4221182| 0.380913| 0.5348935|  0.706391|   100|a   |
|colSums   | 0.756820| 0.8062865| 1.4060951| 1.174303| 1.2996055|  6.465685|   100| b  |
|apply+sum | 5.230754| 6.1072935| 8.2750574| 8.611034| 9.5027790| 15.215686|   100|  c |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|colSums   |  2.394636|  2.465565|  3.331046|  3.082864|  2.429653|  9.153125|   100| b  |
|apply+sum | 16.550505| 18.675653| 19.603648| 22.606301| 17.765740| 21.540034|   100|  c |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|       mean|   median|         uq|       max| neval|cld |
|:---------|--------:|---------:|----------:|--------:|----------:|---------:|-----:|:---|
|rowCounts | 0.341070| 0.3712890|  0.4423745| 0.404395|  0.5447105|   0.68137|   100|a   |
|rowSums   | 0.962001| 0.9852905|  1.2591734| 1.018396|  1.2653440|   5.13413|   100|a   |
|apply+sum | 5.435934| 7.2638875| 10.6843295| 9.664075| 11.3982920| 113.95173|   100| b  |


|expr      |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|   100|a   |
|rowSums   |  2.820538|  2.653702|  2.846397|  2.518319|  2.322966|   7.53501|   100|a   |
|apply+sum | 15.937884| 19.563972| 24.152227| 23.897613| 20.925413| 167.23913|   100| b  |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|  median|       uq|     max| neval|cld |
|:---------|-------:|-------:|--------:|-------:|--------:|-------:|-----:|:---|
|colCounts | 316.048| 327.019| 422.1182| 380.913| 534.8935| 706.391|   100|a   |
|rowCounts | 341.070| 371.289| 442.3745| 404.395| 544.7105| 681.370|   100|a   |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowCounts | 1.079171| 1.135374| 1.047987| 1.061647| 1.018353| 0.9645791|   100|a   |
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



|expr      |      min|        lq|     mean|    median|       uq|        max| neval|cld |
|:---------|--------:|---------:|--------:|---------:|--------:|----------:|-----:|:---|
|colCounts | 0.309888| 0.3428020| 0.496168| 0.5208435| 0.612655|   0.997032|   100|a   |
|colSums   | 0.745657| 0.7727955| 1.189173| 0.8114840| 1.313848|   5.495217|   100|a   |
|apply+sum | 2.884075| 3.8797585| 6.089270| 5.0284605| 5.694238| 106.785429|   100| b  |


|expr      |      min|        lq|      mean|   median|       uq|        max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|--------:|----------:|-----:|:---|
|colCounts | 1.000000|  1.000000|  1.000000| 1.000000| 1.000000|   1.000000|   100|a   |
|colSums   | 2.406214|  2.254349|  2.396715| 1.558019| 2.144516|   5.511575|   100|a   |
|apply+sum | 9.306830| 11.317783| 12.272599| 9.654456| 9.294364| 107.103312|   100| b  |
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|rowCounts | 0.349924| 0.3832225| 0.4746722| 0.415366| 0.598027|  0.722559|   100|a   |
|rowSums   | 0.965466| 0.9922195| 1.2504466| 1.024749| 1.427218|  5.130281|   100| b  |
|apply+sum | 2.958756| 3.4988460| 4.9853689| 4.686622| 6.153681| 10.196273|   100|  c |


|expr      |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:---------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowCounts | 1.000000| 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|rowSums   | 2.759073| 2.589147|  2.634337|  2.467098|  2.386544|  7.100155|   100| b  |
|apply+sum | 8.455425| 9.130064| 10.502762| 11.283113| 10.289971| 14.111336|   100|  c |
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|      uq|     max| neval|cld |
|:--|:---------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|2  |rowCounts | 349.924| 383.2225| 474.6722| 415.3660| 598.027| 722.559|   100|a   |
|1  |colCounts | 309.888| 342.8020| 496.1680| 520.8435| 612.655| 997.032|   100|a   |


|   |expr      |       min|        lq|     mean|   median|      uq|      max| neval|cld |
|:--|:---------|---------:|---------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowCounts | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |colCounts | 0.8855866| 0.8945247| 1.045286| 1.253939| 1.02446| 1.379862|   100|a   |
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
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.14.0  
[4] ggplot2_1.0.0        knitr_1.9.3          R.devices_2.13.0    
[7] R.utils_2.0.0        R.oo_1.19.0          R.methodsS3_1.7.0   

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
Total processing time was 1.05 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:09:35 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



