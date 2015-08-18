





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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.005430| 0.0059685| 0.0075363| 0.0081195| 0.0085290| 0.017396|
|2  |colCounts(mc.cores=2L) | 0.016905| 0.0195235| 0.0252260| 0.0202175| 0.0222055| 0.131706|


|   |expr                   |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 3.11326| 3.27109| 3.347241| 2.489993| 2.603529| 7.571051|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.005626| 0.0067905| 0.0106295| 0.010777| 0.0146390| 0.022634|
|2  |rowCounts(mc.cores=2L) | 0.016950| 0.0201575| 0.0328098| 0.033670| 0.0407585| 0.081470|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 3.012798| 2.968485| 3.086679| 3.124246| 2.784241| 3.599452|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|     mean|  median|     uq|    max|
|:--|:---------|-----:|------:|--------:|-------:|------:|------:|
|1  |colCounts | 5.430| 5.9685|  7.53634|  8.1195|  8.529| 17.396|
|2  |rowCounts | 5.626| 6.7905| 10.62947| 10.7770| 14.639| 22.634|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.036096| 1.137723| 1.410429| 1.327298| 1.716379| 1.301104|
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



|   |expr                   |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.034154| 0.037524| 0.0513128| 0.039987| 0.062788| 0.138134|
|1  |colCounts              | 0.040802| 0.042582| 0.0503372| 0.044360| 0.046339| 0.111441|


|   |expr                   |      min|       lq|      mean|  median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|-------:|---------:|---------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|1  |colCounts              | 1.194648| 1.134794| 0.9809878| 1.10936| 0.7380232| 0.8067601|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|     max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|-------:|
|1  |rowCounts              | 0.044469| 0.0456820| 0.0526830| 0.0480315| 0.0516550| 0.10453|
|2  |rowCounts(mc.cores=2L) | 0.043017| 0.0491875| 0.0639371| 0.0544425| 0.0802145| 0.13817|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 0.967348| 1.076737| 1.21362| 1.133475| 1.552889| 1.321821|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|    mean|  median|     uq|     max|
|:--|:---------|------:|------:|-------:|-------:|------:|-------:|
|1  |colCounts | 40.802| 42.582| 50.3372| 44.3600| 46.339| 111.441|
|2  |rowCounts | 44.469| 45.682| 52.6830| 48.0315| 51.655| 104.530|


|   |expr      |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCounts | 1.089873| 1.072801| 1.046602| 1.082766| 1.11472| 0.9379851|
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



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.035755| 0.038254| 0.0495768| 0.0406780| 0.0647660| 0.094488|
|1  |colCounts              | 0.040226| 0.042354| 0.0453402| 0.0441425| 0.0456345| 0.080524|


|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colCounts              | 1.125045| 1.107178| 0.9145438| 1.085169| 0.7046058| 0.852214|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.041653| 0.043285| 0.0594129| 0.0475135| 0.0816960| 0.090009|
|2  |rowCounts(mc.cores=2L) | 0.059977| 0.104651| 0.1149708| 0.1187265| 0.1321035| 0.174837|


|   |expr                   |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.43992| 2.41772| 1.935115| 2.498795| 1.617013| 1.942439|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts | 40.226| 42.354| 45.34020| 44.1425| 45.6345| 80.524|
|2  |rowCounts | 41.653| 43.285| 59.41293| 47.5135| 81.6960| 90.009|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.035475| 1.021981| 1.310381| 1.076366| 1.790225| 1.117791|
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
|1  |colCounts              | 0.040389| 0.0419125| 0.0457581| 0.043880| 0.045238| 0.116086|
|2  |colCounts(mc.cores=2L) | 0.037752| 0.0409140| 0.0565663| 0.052702| 0.065254| 0.196630|


|   |expr                   |       min|        lq|     mean|   median|      uq|     max|
|:--|:----------------------|---------:|---------:|--------:|--------:|-------:|-------:|
|1  |colCounts              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |colCounts(mc.cores=2L) | 0.9347099| 0.9761766| 1.236202| 1.201048| 1.44246| 1.69383|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.042758| 0.0439725| 0.0474830| 0.0455855| 0.0466355| 0.090737|
|2  |rowCounts(mc.cores=2L) | 0.038555| 0.0423155| 0.0580512| 0.0550835| 0.0661225| 0.152547|


|   |expr                   |       min|        lq|    mean|   median|       uq|      max|
|:--|:----------------------|---------:|---------:|-------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 0.9017026| 0.9623174| 1.22257| 1.208356| 1.417858| 1.681199|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colCounts | 40.389| 41.9125| 45.75809| 43.8800| 45.2380| 116.086|
|2  |rowCounts | 42.758| 43.9725| 47.48298| 45.5855| 46.6355|  90.737|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.058655| 1.04915| 1.037696| 1.038867| 1.030892| 0.781636|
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



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.429863| 0.4597045| 0.4776709| 0.473562| 0.5003485| 0.525182|
|2  |colCounts(mc.cores=2L) | 0.259490| 0.4712445| 0.5263754| 0.506698| 0.5511335| 1.061884|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.6036574| 1.025103| 1.101963| 1.069972| 1.101499| 2.021935|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.424068| 0.4581115| 0.4812821| 0.4803365| 0.4989195| 0.552402|
|2  |rowCounts(mc.cores=2L) | 0.379047| 0.4959865| 0.6297926| 0.6445705| 0.7010520| 1.377854|


|   |expr                   |       min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 0.8938354| 1.082676| 1.308573| 1.341914| 1.40514| 2.494296|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 429.863| 459.7045| 477.6709| 473.5620| 500.3485| 525.182|
|2  |rowCounts | 424.068| 458.1115| 481.2821| 480.3365| 498.9195| 552.402|


|   |expr      |      min|        lq|    mean|   median|       uq|     max|
|:--|:---------|--------:|---------:|-------:|--------:|--------:|-------:|
|1  |colCounts | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowCounts | 0.986519| 0.9965347| 1.00756| 1.014305| 0.997144| 1.05183|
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



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCounts              | 0.415891| 0.492333| 0.5048192| 0.499672| 0.5262065| 0.577901|
|2  |colCounts(mc.cores=2L) | 0.435411| 0.474901| 0.5354969| 0.510293| 0.5639865| 1.061125|


|   |expr                   |      min|        lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|-------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.046935| 0.9645931| 1.06077| 1.021256| 1.071797| 1.836171|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.388581| 0.4640525| 0.5455862| 0.4845310| 0.5747295| 1.327949|
|1  |rowCounts              | 0.455869| 0.5538955| 0.7158690| 0.7088915| 0.8776535| 1.006816|


|   |expr                   |      min|       lq|    mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowCounts(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |rowCounts              | 1.173163| 1.193605| 1.31211| 1.463047| 1.527072| 0.7581737|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on logical+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 415.891| 492.3330| 504.8192| 499.6720| 526.2065|  577.901|
|2  |rowCounts | 455.869| 553.8955| 715.8690| 708.8915| 877.6535| 1006.816|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.096126| 1.125042| 1.41807| 1.418714| 1.667888| 1.742195|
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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.005195| 0.0058415| 0.0072459| 0.0070605| 0.0084120| 0.025681|
|2  |colCounts(mc.cores=2L) | 0.016760| 0.0198410| 0.0265445| 0.0220005| 0.0242535| 0.114633|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 3.226179| 3.396559| 3.663371| 3.115998| 2.883203| 4.463728|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowCounts              | 0.005164| 0.005902| 0.0071759| 0.007203| 0.0084095| 0.011075|
|2  |rowCounts(mc.cores=2L) | 0.017102| 0.018343| 0.0231189| 0.020291| 0.0222935| 0.095196|


|   |expr                   |      min|      lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|-------:|--------:|
|1  |rowCounts              | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 3.311774| 3.10793| 3.221753| 2.817021| 2.65099| 8.595576|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts | 5.195| 5.8415| 7.24591| 7.0605| 8.4120| 25.681|
|2  |rowCounts | 5.164| 5.9020| 7.17588| 7.2030| 8.4095| 11.075|


|   |expr      |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCounts | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCounts | 0.9940327| 1.010357| 0.9903352| 1.020183| 0.9997028| 0.4312527|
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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.017886| 0.0192475| 0.0210638| 0.0200170| 0.0218175| 0.041761|
|2  |colCounts(mc.cores=2L) | 0.027473| 0.0301445| 0.0394968| 0.0330075| 0.0458435| 0.085407|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.536006| 1.566151| 1.875106| 1.648973| 2.101226| 2.045138|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.021894| 0.0224615| 0.0243047| 0.0245110| 0.0248710| 0.035235|
|2  |rowCounts(mc.cores=2L) | 0.031343| 0.0336620| 0.0382787| 0.0348115| 0.0361945| 0.113109|


|   |expr                   |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.431579| 1.498653| 1.574951| 1.42024| 1.455289| 3.210132|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 17.886| 19.2475| 21.06375| 20.017| 21.8175| 41.761|
|2  |rowCounts | 21.894| 22.4615| 24.30468| 24.511| 24.8710| 35.235|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.224086| 1.166983| 1.153863| 1.224509| 1.139957| 0.8437298|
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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.016883| 0.0184395| 0.0203541| 0.0206205| 0.0209915| 0.040994|
|2  |colCounts(mc.cores=2L) | 0.026265| 0.0277010| 0.0330072| 0.0291785| 0.0310775| 0.083346|


|   |expr                   |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colCounts(mc.cores=2L) | 1.555707| 1.502264| 1.621647| 1.415024| 1.48048| 2.033127|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.019927| 0.0226665| 0.0282263| 0.0247445| 0.0256445| 0.058036|
|2  |rowCounts(mc.cores=2L) | 0.031729| 0.0352625| 0.0584486| 0.0381585| 0.0758045| 0.193537|


|   |expr                   |      min|      lq|     mean| median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.00000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.592262| 1.55571| 2.070714| 1.5421| 2.955975| 3.334775|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 16.883| 18.4395| 20.35413| 20.6205| 20.9915| 40.994|
|2  |rowCounts | 19.927| 22.6665| 28.22629| 24.7445| 25.6445| 58.036|


|   |expr      |    min|       lq|    mean|   median|       uq|      max|
|:--|:---------|------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts | 1.0000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.1803| 1.229236| 1.38676| 1.199995| 1.221661| 1.415719|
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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.018432| 0.0203625| 0.0230665| 0.0224735| 0.0232285| 0.042809|
|2  |colCounts(mc.cores=2L) | 0.029744| 0.0308925| 0.0703541| 0.0333600| 0.0523560| 2.267240|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCounts(mc.cores=2L) | 1.613715| 1.517127| 3.050059| 1.484415| 2.253955| 52.96176|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts              | 0.020161| 0.0223555| 0.0240134| 0.0241630| 0.024905| 0.042046|
|2  |rowCounts(mc.cores=2L) | 0.031171| 0.0320435| 0.0375981| 0.0336385| 0.034929| 0.111592|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 1.546104| 1.433361| 1.565709| 1.392149| 1.402489| 2.654046|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 18.432| 20.3625| 23.06648| 22.4735| 23.2285| 42.809|
|2  |rowCounts | 20.161| 22.3555| 24.01344| 24.1630| 24.9050| 42.046|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.093804| 1.097876| 1.041054| 1.075177| 1.072174| 0.9821766|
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
|1  |colCounts              | 0.131409| 0.1395745| 0.1524302| 0.143550| 0.1697125| 0.191254|
|2  |colCounts(mc.cores=2L) | 0.119829| 0.1719225| 0.2100857| 0.208864| 0.2498530| 0.418312|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.9118782| 1.231761| 1.378241| 1.454991| 1.472213| 2.187206|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.150284| 0.1804885| 0.2333833| 0.2117205| 0.2814320| 0.370528|
|2  |rowCounts(mc.cores=2L) | 0.153274| 0.1980080| 0.2549146| 0.2291170| 0.3162225| 0.616292|


|   |expr                   |      min|       lq|     mean|   median|      uq|     max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowCounts(mc.cores=2L) | 1.019896| 1.097067| 1.092258| 1.082167| 1.12362| 1.66328|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 131.409| 139.5745| 152.4302| 143.5500| 169.7125| 191.254|
|2  |rowCounts | 150.284| 180.4885| 233.3833| 211.7205| 281.4320| 370.528|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.143636| 1.293134| 1.531082| 1.47489| 1.658287| 1.937361|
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



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.121824| 0.174187| 0.2052246| 0.1958645| 0.227121| 0.346286|
|1  |colCounts              | 0.124031| 0.162880| 0.2194285| 0.2435690| 0.256085| 0.302338|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts              | 1.018116| 0.935087| 1.069211| 1.243559| 1.127527| 0.8730876|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.209972| 0.250795| 0.3077936| 0.2766635| 0.2959340| 0.715305|
|1  |rowCounts              | 0.195708| 0.244824| 0.3100105| 0.3293435| 0.3533295| 0.379708|


|   |expr                   |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------------------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowCounts(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowCounts              | 0.9320671| 0.9761917| 1.007202| 1.190412| 1.193947| 0.5308337|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on integer+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 124.031| 162.880| 219.4285| 243.5690| 256.0850| 302.338|
|2  |rowCounts | 195.708| 244.824| 310.0105| 329.3435| 353.3295| 379.708|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.577896| 1.503094| 1.412808| 1.352157| 1.379735| 1.255906|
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



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.005533| 0.0061410| 0.0075293| 0.0074410| 0.0086865| 0.017343|
|2  |colCounts(mc.cores=2L) | 0.016900| 0.0192245| 0.0235969| 0.0199725| 0.0221865| 0.092958|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 3.054401| 3.130516| 3.134018| 2.684115| 2.554136| 5.359972|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts              | 0.005474| 0.0062815| 0.0077086| 0.0075705| 0.008985| 0.017858|
|2  |rowCounts(mc.cores=2L) | 0.016748| 0.0180655| 0.0237105| 0.0204845| 0.022573| 0.101528|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 3.059554| 2.875985| 3.075832| 2.705832| 2.512298| 5.685295|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts | 5.533| 6.1410| 7.52928| 7.4410| 8.6865| 17.343|
|2  |rowCounts | 5.474| 6.2815| 7.70864| 7.5705| 8.9850| 17.858|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 0.9893367| 1.022879| 1.023822| 1.017404| 1.034364| 1.029695|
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



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.042973| 0.0455600| 0.0600883| 0.0479285| 0.069417| 0.144972|
|1  |colCounts              | 0.045543| 0.0496155| 0.0554957| 0.0514715| 0.052188| 0.096454|


|   |expr                   |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCounts              | 1.059805| 1.089014| 0.923569| 1.073923| 0.7518043| 0.6653285|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts              | 0.051032| 0.0551245| 0.0806540| 0.0705385| 0.1080855| 0.122123|
|2  |rowCounts(mc.cores=2L) | 0.046593| 0.0611815| 0.0944424| 0.0801375| 0.1243845| 0.227178|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(mc.cores=2L) | 0.9130154| 1.109878| 1.170957| 1.136082| 1.150797| 1.860239|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|       uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|--------:|-------:|
|1  |colCounts | 45.543| 49.6155| 55.49569| 51.4715|  52.1880|  96.454|
|2  |rowCounts | 51.032| 55.1245| 80.65403| 70.5385| 108.0855| 122.123|


|   |expr      |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts | 1.120524| 1.111034| 1.453339| 1.370438| 2.07108| 1.266127|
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



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts              | 0.044309| 0.048593| 0.0587891| 0.0508000| 0.0628675| 0.097540|
|2  |colCounts(mc.cores=2L) | 0.042062| 0.051224| 0.0817744| 0.0749795| 0.0941735| 0.189747|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts              | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.949288| 1.054144| 1.39098| 1.475974| 1.497968| 1.945325|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.048133| 0.0507150| 0.0719679| 0.0527330| 0.0837505| 0.227700|
|1  |rowCounts              | 0.050561| 0.0537675| 0.0599660| 0.0557275| 0.0562100| 0.095938|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCounts(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowCounts              | 1.050444| 1.060189| 0.8332324| 1.056786| 0.6711602| 0.4213351|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x10 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 44.309| 48.5930| 58.78908| 50.8000| 62.8675| 97.540|
|2  |rowCounts | 50.561| 53.7675| 59.96602| 55.7275| 56.2100| 95.938|


|   |expr      |    min|       lq|    mean|   median|        uq|      max|
|:--|:---------|------:|--------:|-------:|--------:|---------:|--------:|
|1  |colCounts | 1.0000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|2  |rowCounts | 1.1411| 1.106486| 1.02002| 1.096998| 0.8941027| 0.983576|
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



|   |expr                   |      min|       lq|     mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|---------:|--------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.045575| 0.075825| 0.100007| 0.0951190| 0.117041| 0.188839|
|1  |colCounts              | 0.046962| 0.083784| 0.095798| 0.1046515| 0.106556| 0.150808|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts              | 1.030433| 1.104965| 0.9579137| 1.100217| 0.910416| 0.7986062|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.046287| 0.0483610| 0.0582190| 0.0494885| 0.0645840| 0.186908|
|1  |rowCounts              | 0.051906| 0.0523975| 0.0550704| 0.0545505| 0.0549645| 0.080904|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCounts(mc.cores=2L) | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowCounts              | 1.121395| 1.083466| 0.9459179| 1.102286| 0.8510544| 0.4328547|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+10x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|   median|       uq|     max|
|:--|:---------|------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowCounts | 51.906| 52.3975| 55.07044|  54.5505|  54.9645|  80.904|
|1  |colCounts | 46.962| 83.7840| 95.79803| 104.6515| 106.5560| 150.808|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 0.9047509| 1.599008| 1.739554| 1.918433| 1.938633| 1.864036|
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



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCounts(mc.cores=2L) | 0.268354| 0.2940170| 0.3144695| 0.309017| 0.3240185| 0.577408|
|1  |colCounts              | 0.414838| 0.4276705| 0.4373561| 0.440497| 0.4439695| 0.466328|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colCounts(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts              | 1.545861| 1.454578| 1.390774| 1.425478| 1.370198| 0.807623|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.310627| 0.379211| 0.4388056| 0.418446| 0.4675320| 0.788793|
|1  |rowCounts              | 0.426676| 0.464568| 0.4981016| 0.467777| 0.4880765| 1.009491|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCounts(mc.cores=2L) | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |rowCounts              | 1.373596| 1.225091| 1.13513| 1.117891| 1.043942| 1.279792|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+100x1000 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 414.838| 427.6705| 437.3561| 440.497| 443.9695|  466.328|
|2  |rowCounts | 426.676| 464.5680| 498.1016| 467.777| 488.0765| 1009.491|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.028536| 1.086275| 1.138893| 1.06193| 1.099347| 2.164766|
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



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCounts              | 0.398832| 0.447156| 0.4575356| 0.4571325| 0.475347| 0.545293|
|2  |colCounts(mc.cores=2L) | 0.381186| 0.445681| 0.5266982| 0.4929230| 0.547447| 1.119782|


|   |expr                   |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCounts              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(mc.cores=2L) | 0.9557558| 0.9967014| 1.151164| 1.078294| 1.151679| 2.053542|
_Table: Benchmarking of rowCounts() and rowCounts(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowCounts(mc.cores=2L) | 0.360403| 0.4189875| 0.5100011| 0.4441605| 0.4852745| 1.335408|
|1  |rowCounts              | 0.471353| 0.5699420| 0.6893377| 0.6849445| 0.7591920| 1.006560|


|   |expr                   |     min|       lq|    mean|  median|       uq|       max|
|:--|:----------------------|-------:|--------:|-------:|-------:|--------:|---------:|
|2  |rowCounts(mc.cores=2L) | 1.00000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|1  |rowCounts              | 1.30785| 1.360284| 1.35164| 1.54211| 1.564459| 0.7537472|
_Figure: Benchmarking of colCounts() and colCounts(mc.cores=2L)() on double+1000x100 data  as well as rowCounts() and rowCounts(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|      uq|      max|
|:--|:---------|-------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCounts | 398.832| 447.156| 457.5356| 457.1325| 475.347|  545.293|
|2  |rowCounts | 471.353| 569.942| 689.3377| 684.9445| 759.192| 1006.560|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.181833| 1.274593| 1.506632| 1.49835| 1.597132| 1.845907|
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
Total processing time was 12.28 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:08:35 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



