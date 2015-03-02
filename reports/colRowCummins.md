





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks

This report benchmark the performance of colCummins() and rowCummins() against alternative methods.

## Alternative methods

* apply() + cummin()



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

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  649130 34.7    1168576 62.5  1168576  62.5
Vcells 1011946  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647444 34.6    1168576 62.5  1168576  62.5
Vcells 1006939  7.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCummins   | 0.002311| 0.005391| 0.0096633| 0.006160| 0.009625| 0.133195|   100|a   |
|apply+cummin | 0.069677| 0.075259| 0.1139165| 0.124341| 0.127806| 0.295260|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.00000|   100|a   |
|apply+cummin | 30.15015| 13.96012| 11.78857| 20.18523| 13.27855| 2.21675|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.002310| 0.0034650| 0.0072804| 0.0050055| 0.0057750| 0.136659|   100|a   |
|apply+cummin | 0.068523| 0.0712175| 0.0798096| 0.0723730| 0.0744895| 0.299110|   100| b  |


|expr         |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 29.66364| 20.55339| 10.96226| 14.4587| 12.89861| 2.188732|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|   mean| median|    uq|     max| neval|cld |
|:--|:----------|-----:|-----:|------:|------:|-----:|-------:|-----:|:---|
|2  |rowCummins | 2.310| 3.465| 7.2804| 5.0055| 5.775| 136.659|   100|a   |
|1  |colCummins | 2.311| 5.391| 9.6633| 6.1600| 9.625| 133.195|   100|a   |


|   |expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCummins | 1.000433| 1.555844| 1.327303| 1.230646| 1.666667| 0.9746522|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647534 34.6    1168576 62.5  1168576  62.5
Vcells 1008018  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647528 34.6    1168576 62.5  1168576  62.5
Vcells 1013061  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCummins   | 0.026563| 0.0363795| 0.0480163| 0.0423460| 0.0483125| 0.519689|   100|a   |
|apply+cummin | 0.512760| 0.6449910| 0.8963082| 0.8594105| 0.9006005| 6.364058|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cummin | 19.30354| 17.72952| 18.66675| 20.29496| 18.64115| 12.2459|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.023098| 0.024253| 0.0285799| 0.025408| 0.0300280| 0.084691|   100|a   |
|apply+cummin | 0.505061| 0.519304| 0.6350054| 0.530083| 0.5880175| 4.922405|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 21.86601| 21.41195| 22.21861| 20.86284| 19.58231| 58.12194|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|     max| neval|cld |
|:--|:----------|------:|-------:|--------:|------:|-------:|-------:|-----:|:---|
|2  |rowCummins | 23.098| 24.2530| 28.57989| 25.408| 30.0280|  84.691|   100|a   |
|1  |colCummins | 26.563| 36.3795| 48.01629| 42.346| 48.3125| 519.689|   100| b  |


|   |expr       |      min|  lq|     mean|  median|       uq|      max| neval|cld |
|:--|:----------|--------:|---:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.0| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |colCummins | 1.150013| 1.5| 1.680073| 1.66664| 1.608915| 6.136296|   100| b  |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647569 34.6    1168576 62.5  1168576  62.5
Vcells 1008264  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647563 34.6    1168576 62.5  1168576  62.5
Vcells 1013307  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCummins   | 0.029642| 0.0409985| 0.0469653| 0.045810| 0.051585| 0.095085|   100|a   |
|apply+cummin | 0.375716| 0.5907130| 0.6563241| 0.620546| 0.671168| 4.056259|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 12.67512| 14.40816| 13.97466| 13.54608| 13.01091| 42.65929|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.047735| 0.0533175| 0.0597111| 0.0585140| 0.0633260| 0.105863|   100|a   |
|apply+cummin | 0.545481| 0.5728125| 0.7123774| 0.6326725| 0.6667415| 4.266444|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 11.42728| 10.74342| 11.9304| 10.81233| 10.52872| 40.30156|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|      lq|     mean| median|     uq|     max| neval|cld |
|:----------|------:|-------:|--------:|------:|------:|-------:|-----:|:---|
|colCummins | 29.642| 40.9985| 46.96530| 45.810| 51.585|  95.085|   100|a   |
|rowCummins | 47.735| 53.3175| 59.71112| 58.514| 63.326| 105.863|   100| b  |


|expr       |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowCummins | 1.610384| 1.300474| 1.271388| 1.277319| 1.227605| 1.113351|   100| b  |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647607 34.6    1168576 62.5  1168576  62.5
Vcells 1008853  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647601 34.6    1168576 62.5  1168576  62.5
Vcells 1013896  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCummins   | 0.034647| 0.041961| 0.0529706| 0.0506225| 0.066213| 0.079301|   100|a   |
|apply+cummin | 1.829687| 2.079521| 3.1153170| 3.3352410| 3.456694| 8.689949|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|   100|a   |
|apply+cummin | 52.80939| 49.55844| 58.81219| 65.88456| 52.20567| 109.5818|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|        max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|----------:|-----:|:---|
|rowCummins   | 0.021943| 0.0238685| 0.0396127| 0.0408065| 0.048120|   0.077762|   100|a   |
|apply+cummin | 1.783107| 1.8789610| 3.4307558| 1.9788560| 2.343408| 117.019811|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|    1.000|   100|a   |
|apply+cummin | 81.26086| 78.72137| 86.60745| 48.49365| 48.69924| 1504.846|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|     uq|    max| neval|cld |
|:--|:----------|------:|-------:|--------:|-------:|------:|------:|-----:|:---|
|2  |rowCummins | 21.943| 23.8685| 39.61271| 40.8065| 48.120| 77.762|   100|a   |
|1  |colCummins | 34.647| 41.9610| 52.97060| 50.6225| 66.213| 79.301|   100| b  |


|   |expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |colCummins | 1.578955| 1.758007| 1.337212| 1.24055| 1.375997| 1.019791|   100| b  |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647642 34.6    1168576 62.5  1168576  62.5
Vcells 1009247  7.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647636 34.6    1168576 62.5  1168576  62.5
Vcells 1059290  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|       max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCummins   | 0.247911| 0.266004| 0.5076011| 0.3275965| 0.3699415|  5.929061|   100|a   |
|apply+cummin | 4.896229| 5.973330| 8.0808635| 8.3300170| 9.1926990| 14.671747|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 19.74995| 22.45579| 15.91971| 25.42767| 24.84906| 2.474548|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|        max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|----------:|-----:|:---|
|rowCummins   | 0.205181| 0.210186| 0.4673349| 0.253493| 0.2644645|   4.646394|   100|a   |
|apply+cummin | 4.992467| 5.462688| 8.1157404| 5.870547| 8.7833005| 109.158669|   100| b  |


|expr         |      min|       lq|   mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|------:|--------:|--------:|-------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cummin | 24.33201| 25.98978| 17.366| 23.15862| 33.21164| 23.4932|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 205.181| 210.186| 467.3349| 253.4930| 264.4645| 4646.394|   100|a   |
|1  |colCummins | 247.911| 266.004| 507.6011| 327.5965| 369.9415| 5929.061|   100|a   |


|   |expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |colCummins | 1.208255| 1.265565| 1.086161| 1.29233| 1.398832| 1.276056|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647679 34.6    1168576 62.5  1168576  62.5
Vcells 1009737  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647673 34.6    1168576 62.5  1168576  62.5
Vcells 1059780  8.1    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|colCummins   | 0.264849| 0.2750505| 0.3901632| 0.3198975| 0.3990055|  2.913717|   100|a   |
|apply+cummin | 3.456116| 4.3880900| 5.8642840| 5.6311060| 6.3996665| 11.868128|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 13.04938| 15.95376| 15.03033| 17.60284| 16.03904| 4.073192|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|        max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowCummins   | 0.220579| 0.224044| 0.3489346| 0.2685065| 0.2960305|   4.080512|   100|a   |
|apply+cummin | 3.455732| 3.732899| 6.2947201| 4.9649435| 6.2316340| 112.360330|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 15.66664| 16.66145| 18.03983| 18.49096| 21.05065| 27.53584|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 220.579| 224.0440| 348.9346| 268.5065| 296.0305| 4080.512|   100|a   |
|1  |colCummins | 264.849| 275.0505| 390.1633| 319.8975| 399.0055| 2913.717|   100|a   |


|   |expr       |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCummins | 1.200699| 1.227663| 1.118156| 1.191396| 1.347853| 0.7140567|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x100,benchmark.png)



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

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647722 34.6    1168576 62.5  1168576  62.5
Vcells 1126088  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647707 34.6    1168576 62.5  1168576  62.5
Vcells 1126216  8.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCummins   | 0.002310| 0.005391| 0.0077578| 0.006545| 0.010010| 0.022328|   100|a   |
|apply+cummin | 0.068138| 0.111445| 0.1153447| 0.117027| 0.121647| 0.272549|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|-------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cummin | 29.49697| 20.67242| 14.8683| 17.88037| 12.15255| 12.2066|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|rowCummins   | 0.004235| 0.005006| 0.0076885| 0.0063525| 0.008855| 0.055434|   100|a   |
|apply+cummin | 0.108943| 0.111252| 0.1198178| 0.1131770| 0.114332| 0.621316|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 25.72444| 22.22373| 15.58409| 17.81614| 12.91158| 11.20821|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|     uq|    max| neval|cld |
|:--|:----------|-----:|-----:|-------:|------:|------:|------:|-----:|:---|
|2  |rowCummins | 4.235| 5.006| 7.68847| 6.3525|  8.855| 55.434|   100|a   |
|1  |colCummins | 2.310| 5.391| 7.75776| 6.5450| 10.010| 22.328|   100|a   |


|   |expr       |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:----------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowCummins | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colCummins | 0.5454545| 1.076908| 1.009012| 1.030303| 1.130435| 0.4027853|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647750 34.6    1168576 62.5  1168576  62.5
Vcells 1126099  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647744 34.6    1168576 62.5  1168576  62.5
Vcells 1136142  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCummins   | 0.041576| 0.0546645| 0.0724223| 0.0712175| 0.082189| 0.251760|   100|a   |
|apply+cummin | 0.558184| 0.7279490| 1.0893088| 0.9560335| 1.015702| 6.155798|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 13.42563| 13.31667| 15.04107| 13.42414| 12.35812| 24.45106|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.051584| 0.0700625| 0.1221083| 0.072180| 0.0850755| 4.629841|   100|a   |
|apply+cummin | 0.912341| 0.9668125| 1.1424477| 0.999341| 1.0382215| 5.740432|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 17.68651| 13.79929| 9.356017| 13.84512| 12.20353| 1.239877|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |    min|      lq|      mean|  median|      uq|      max| neval|cld |
|:----------|------:|-------:|---------:|-------:|-------:|--------:|-----:|:---|
|colCummins | 41.576| 54.6645|  72.42231| 71.2175| 82.1890|  251.760|   100|a   |
|rowCummins | 51.584| 70.0625| 122.10834| 72.1800| 85.0755| 4629.841|   100|a   |


|expr       |      min|       lq|    mean|   median|      uq|     max| neval|cld |
|:----------|--------:|--------:|-------:|--------:|-------:|-------:|-----:|:---|
|colCummins | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|  1.0000|   100|a   |
|rowCummins | 1.240716| 1.281682| 1.68606| 1.013515| 1.03512| 18.3899|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647785 34.6    1168576 62.5  1168576  62.5
Vcells 1126906  8.6    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647779 34.6    1168576 62.5  1168576  62.5
Vcells 1136949  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|colCummins   | 0.041961| 0.0446560| 0.0941952| 0.0535095| 0.066983| 3.619722|   100|a   |
|apply+cummin | 0.436154| 0.4527065| 0.6377732| 0.4919720| 0.696190| 3.704027|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000| 1.000000| 1.000000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 10.39427| 10.13764| 6.770758| 9.194106| 10.39353| 1.023291|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.039266| 0.0404215| 0.0505800| 0.044656| 0.0538945| 0.157448|   100|a   |
|apply+cummin | 0.434229| 0.4482800| 0.6343164| 0.461753| 0.5354720| 4.182910|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|  1.00000|   100|a   |
|apply+cummin | 11.05865| 11.09014| 12.54085| 10.34022| 9.935559| 26.56693|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|      max| neval|cld |
|:--|:----------|------:|-------:|--------:|-------:|-------:|--------:|-----:|:---|
|2  |rowCummins | 39.266| 40.4215| 50.58002| 44.6560| 53.8945|  157.448|   100|a   |
|1  |colCummins | 41.961| 44.6560| 94.19525| 53.5095| 66.9830| 3619.722|   100|a   |


|   |expr       |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|   100|a   |
|1  |colCummins | 1.068634| 1.104759| 1.862302| 1.19826| 1.242854| 22.98995|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647823 34.6    1168576 62.5  1168576  62.5
Vcells 1127881  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647817 34.6    1168576 62.5  1168576  62.5
Vcells 1137924  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colCummins   | 0.042730| 0.063519| 0.0763873| 0.071025| 0.085075| 0.630170|   100|a   |
|apply+cummin | 1.980589| 2.164019| 2.8800486| 2.698913| 3.457657| 6.949958|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|   100|a   |
|apply+cummin | 46.35125| 34.06885| 37.70322| 37.99947| 40.64245| 11.0287|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.036572| 0.053702| 0.0666211| 0.067753| 0.0806485| 0.145898|   100|a   |
|apply+cummin | 1.952872| 2.173450| 2.9469496| 2.632700| 3.5492755| 6.990763|   100| b  |


|expr         |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 53.39801| 40.47243| 44.2345| 38.85733| 44.00919| 47.91541|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean| median|      uq|     max| neval|cld |
|:--|:----------|------:|------:|--------:|------:|-------:|-------:|-----:|:---|
|2  |rowCummins | 36.572| 53.702| 66.62107| 67.753| 80.6485| 145.898|   100|a   |
|1  |colCummins | 42.730| 63.519| 76.38733| 71.025| 85.0750| 630.170|   100|a   |


|   |expr       |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowCummins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |colCummins | 1.16838| 1.182805| 1.146594| 1.048293| 1.054886| 4.31925|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647858 34.6    1168576 62.5  1168576  62.5
Vcells 1127904  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647852 34.6    1168576 62.5  1168576  62.5
Vcells 1227947  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|colCummins   | 0.382645| 0.4910095|  1.754771|  0.578202|  0.645569| 109.1383|   100|a   |
|apply+cummin | 5.768149| 8.4890035| 12.615235| 10.126212| 12.971213| 119.6610|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+cummin | 15.07441| 17.28888| 7.189107| 17.51328| 20.09268| 1.096416|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|       mean|    median|         uq|        max| neval|cld |
|:------------|--------:|---------:|----------:|---------:|----------:|----------:|-----:|:---|
|rowCummins   | 0.348769| 0.4442375|  0.8822998|  0.510835|  0.6605815|   5.465576|   100|a   |
|apply+cummin | 6.061100| 9.1692165| 12.9285027| 10.665724| 13.4820475| 108.541973|   100| b  |


|expr         |      min|       lq|     mean| median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|------:|--------:|-------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.000|  1.00000|  1.0000|   100|a   |
|apply+cummin | 17.37855| 20.64035| 14.65319| 20.879| 20.40936| 19.8592|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|      mean|  median|       uq|        max| neval|cld |
|:--|:----------|-------:|--------:|---------:|-------:|--------:|----------:|-----:|:---|
|2  |rowCummins | 348.769| 444.2375|  882.2998| 510.835| 660.5815|   5465.576|   100|a   |
|1  |colCummins | 382.645| 491.0095| 1754.7707| 578.202| 645.5690| 109138.266|   100|a   |


|   |expr       |     min|       lq|    mean|   median|        uq|     max| neval|cld |
|:--|:----------|-------:|--------:|-------:|--------:|---------:|-------:|-----:|:---|
|2  |rowCummins | 1.00000| 1.000000| 1.00000| 1.000000| 1.0000000|  1.0000|   100|a   |
|1  |colCummins | 1.09713| 1.105286| 1.98886| 1.131876| 0.9772738| 19.9683|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647886 34.7    1168576 62.5  1168576  62.5
Vcells 1129046  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colCummins = colCummins(X), `apply+cummin` = apply(X, MARGIN = 2L, FUN = cummin), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  647889 34.7    1168576 62.5  1168576  62.5
Vcells 1229104  9.4    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowCummins = rowCummins(X), `apply+cummin` = apply(X, MARGIN = 1L, FUN = cummin), 
+     unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|        max| neval|cld |
|:------------|--------:|--------:|---------:|--------:|--------:|----------:|-----:|:---|
|colCummins   | 0.374561| 0.455016| 0.8036691| 0.558377| 0.645184|   4.261055|   100|a   |
|apply+cummin | 4.125936| 6.005473| 9.3465534| 6.774033| 8.678593| 122.052313|   100| b  |


|expr         |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+cummin | 11.01539| 13.19838| 11.62985| 12.13165| 13.45135| 28.64368|   100| b  |
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|        uq|      max| neval|cld |
|:------------|--------:|--------:|--------:|--------:|---------:|--------:|-----:|:---|
|rowCummins   | 0.357238| 0.381875| 1.892615| 0.487160| 0.6707825| 108.6440|   100|a   |
|apply+cummin | 4.284922| 5.729076| 8.452490| 7.239635| 9.1517015| 114.9942|   100| b  |


|expr         |      min|       lq|     mean|  median|       uq|     max| neval|cld |
|:------------|--------:|--------:|--------:|-------:|--------:|-------:|-----:|:---|
|rowCummins   |  1.00000|  1.00000| 1.000000|  1.0000|  1.00000| 1.00000|   100|a   |
|apply+cummin | 11.99459| 15.00249| 4.466038| 14.8609| 13.64332| 1.05845|   100| b  |
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|      mean|  median|       uq|        max| neval|cld |
|:--|:----------|-------:|-------:|---------:|-------:|--------:|----------:|-----:|:---|
|2  |rowCummins | 357.238| 381.875| 1892.6151| 487.160| 670.7825| 108643.986|   100|a   |
|1  |colCummins | 374.561| 455.016|  803.6691| 558.377| 645.1840|   4261.055|   100|a   |


|   |expr       |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|   100|a   |
|1  |colCummins | 1.048491| 1.191531| 0.4246342| 1.146188| 0.9618379| 0.0392203|   100|a   |
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
Total processing time was 39.18 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCummins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:10:20 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



