





[matrixStats]: Benchmark report

---------------------------------------



# t_tx_OP_y() benchmarks

This report benchmark the performance of t_tx_OP_y() against alternative methods.

## Alternative methods

* t_tx_OP_y_R()

as below

```r
> t_tx_OP_y_R <- function(x, y, OP, na.rm = FALSE) {
+     x <- t(x)
+     if (na.rm) {
+         xnok <- is.na(x)
+         ynok <- is.na(y)
+         anok <- xnok & ynok
+         unit <- switch(OP, `+` = 0, `-` = NA_real_, `*` = 1, `/` = NA_real_, stop("Unknown 'OP' operator: ", 
+             OP))
+         x[xnok] <- unit
+         y[ynok] <- unit
+     }
+     ans <- switch(OP, `+` = x + y, `-` = x - y, `*` = x * y, `/` = x/y, stop("Unknown 'OP' operator: ", 
+         OP))
+     if (na.rm) {
+         ans[anok] <- NA_real_
+     }
+     t(ans)
+ }
```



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

### 10x10 vector

#### All elements
```r
> x <- data[["10x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1754970 93.8    2637877 140.9  2637877 140.9
Vcells 1786241 13.7   10147376  77.5 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|t_tx_OP_y   | 0.038496| 0.041191| 0.0454332| 0.044655| 0.046773| 0.143204|   100|a   |
|t_tx_OP_y_R | 0.020018| 0.054087| 0.0579904| 0.059861| 0.061979| 0.124341|   100| b  |


|expr        |       min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-----------|---------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|t_tx_OP_y   | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|t_tx_OP_y_R | 0.5200021| 1.313078| 1.276387| 1.340522| 1.325102| 0.8682788|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1754982 93.8    2637877 140.9  2637877 140.9
Vcells 1786254 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.018864| 0.0204035| 0.0267822| 0.025408| 0.028488| 0.081612|   100|a   |
|1  |t_tx_OP_y   | 0.023868| 0.0267550| 0.0351433| 0.030412| 0.039651| 0.204412|   100| b  |


|   |expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.265267| 1.311295| 1.31219| 1.196946| 1.391849| 2.504681|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1754994 93.8    2637877 140.9  2637877 140.9
Vcells 1786774 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.018093| 0.019633| 0.0232214| 0.0207890| 0.0254080| 0.083921|   100|a   |
|1  |t_tx_OP_y   | 0.023483| 0.025023| 0.0292921| 0.0263705| 0.0304125| 0.180160|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.297905| 1.274538| 1.261427| 1.268483| 1.196965| 2.146781|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755006 93.8    2637877 140.9  2637877 140.9
Vcells 1786782 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.030027| 0.035801| 0.0722414| 0.0396515| 0.0456185| 2.867137|   100|a   |
|1  |t_tx_OP_y   | 0.040806| 0.048505| 0.0596457| 0.0511990| 0.0531250| 0.563188|   100|a   |


|   |expr        |      min|      lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|-------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.358977| 1.35485| 0.8256439| 1.291225| 1.164549| 0.1964287|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,div,benchmark.png)


### 100x100 vector

#### All elements
```r
> x <- data[["100x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755018 93.8    2637877 140.9  2637877 140.9
Vcells 1786832 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.118566| 0.1391615| 0.1699504| 0.179389| 0.1868960| 0.235207|   100|a   |
|1  |t_tx_OP_y   | 0.168610| 0.1847790| 0.2203832| 0.232898| 0.2371325| 0.328367|   100| b  |


|   |expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.422077| 1.327803| 1.29675| 1.298285| 1.268794| 1.396077|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755030 93.8    2637877 140.9  2637877 140.9
Vcells 1787067 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.100859| 0.108173| 0.1421760| 0.1595645| 0.1649535| 0.227124|   100|a   |
|1  |t_tx_OP_y   | 0.172845| 0.181507| 0.2359007| 0.2623470| 0.2660040| 0.396504|   100| b  |


|   |expr        |      min|       lq|     mean|   median|     uq|     max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|------:|-------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.713729| 1.677933| 1.659217| 1.644144| 1.6126| 1.74576|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755042 93.8    2637877 140.9  2637877 140.9
Vcells 1787334 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.144743| 0.161489| 0.1719329| 0.168033| 0.1747700| 0.238287|   100|a   |
|1  |t_tx_OP_y   | 0.222889| 0.231936| 0.2691029| 0.239057| 0.2509905| 1.388530|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.539895| 1.436234| 1.565163| 1.422679| 1.436119| 5.827133|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755054 93.8    2637877 140.9  2637877 140.9
Vcells 1787657 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.143974| 0.1528275| 0.2250180| 0.189976| 0.1938255| 4.522054|   100|a   |
|1  |t_tx_OP_y   | 0.160141| 0.1828545| 0.2321089| 0.251375| 0.2534930| 0.389189|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.112291| 1.196476| 1.031513| 1.323193| 1.307841| 0.0860647|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,div,benchmark.png)


### 1000x10 vector

#### All elements
```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755066 93.8    2637877 140.9  2637877 140.9
Vcells 1788115 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.176695| 0.1890135| 0.1980136| 0.192670| 0.1994070| 0.331447|   100|a   |
|1  |t_tx_OP_y   | 0.226739| 0.2296255| 0.2407819| 0.232898| 0.2429065| 0.348769|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.283222| 1.214863| 1.215986| 1.208792| 1.218144| 1.052262|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755078 93.8    2637877 140.9  2637877 140.9
Vcells 1788492 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.131270| 0.138584| 0.1683259| 0.177850| 0.1928625| 0.261769|   100|a   |
|1  |t_tx_OP_y   | 0.172845| 0.179775| 0.2167415| 0.228856| 0.2417520| 0.320668|   100| b  |


|   |expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.316714| 1.297228| 1.28763| 1.286792| 1.253494| 1.225004|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755090 93.8    2637877 140.9  2637877 140.9
Vcells 1788500 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.160527| 0.167841| 0.1763984| 0.172845| 0.1778490| 0.292951|   100|a   |
|1  |t_tx_OP_y   | 0.224044| 0.228086| 0.2462290| 0.232898| 0.2377095| 0.965465|   100| b  |


|   |expr        |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.395678| 1.358941| 1.395869| 1.347438| 1.33658| 3.295653|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755102 93.8    2637877 140.9  2637877 140.9
Vcells 1788960 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.142434| 0.1443585| 0.1864418| 0.1482085| 0.150518| 3.623186|   100|a   |
|1  |t_tx_OP_y   | 0.160141| 0.1624510| 0.1732610| 0.1659160| 0.167840| 0.326057|   100|a   |


|   |expr        |      min|      lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|-------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.124317| 1.12533| 0.9293031| 1.119477| 1.115083| 0.0899918|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,div,benchmark.png)


### 10x1000 vector

#### All elements
```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755114 93.8    2637877 140.9  2637877 140.9
Vcells 1788476 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.123186| 0.154753| 0.1615700| 0.158602| 0.1647610| 0.273318|   100|a   |
|1  |t_tx_OP_y   | 0.219810| 0.229241| 0.2456015| 0.234823| 0.2631165| 0.354543|   100| b  |


|   |expr        |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.784375| 1.481335| 1.520093| 1.48058| 1.596959| 1.297181|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755126 93.8    2637877 140.9  2637877 140.9
Vcells 1789015 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.095854| 0.097009| 0.1157565| 0.1020140| 0.1064405| 0.279862|   100|a   |
|1  |t_tx_OP_y   | 0.173615| 0.175925| 0.2000384| 0.1815065| 0.2311655| 0.354159|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.811244| 1.813492| 1.728096| 1.779231| 2.171781| 1.265477|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755138 93.8    2637877 140.9  2637877 140.9
Vcells 1789023 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.164376| 0.1674555| 0.1767332| 0.1722675| 0.1774650| 0.285251|   100|a   |
|1  |t_tx_OP_y   | 0.224044| 0.2275090| 0.2766173| 0.2317430| 0.2380955| 3.489993|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.362997| 1.358624| 1.565168| 1.345251| 1.341648| 12.23481|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755150 93.8    2637877 140.9  2637877 140.9
Vcells 1789031 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.137814| 0.153598| 0.2129920| 0.1705355| 0.185548| 4.442754|   100|a   |
|1  |t_tx_OP_y   | 0.159372| 0.208838| 0.2269005| 0.2352075| 0.250606| 0.321437|   100|a   |


|   |expr        |      min|      lq|   mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|-------:|------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.0000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.156428| 1.35964| 1.0653| 1.379229| 1.350626| 0.0723508|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,div,benchmark.png)


### 100x1000 vector

#### All elements
```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755162 93.8    2637877 140.9  2637877 140.9
Vcells 1789727 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.070173| 1.189701| 1.745455| 1.716317| 1.760395| 6.416797|   100|a   |
|1  |t_tx_OP_y   | 1.492467| 1.555407| 1.933682| 2.030441| 2.051998| 6.256271|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.394604| 1.307394| 1.107838| 1.183021| 1.165646| 0.9749835|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755174 93.8    2637877 140.9  2637877 140.9
Vcells 1789735 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.905798| 1.218958| 1.650564| 1.578889| 1.703807| 6.047241|   100|a   |
|1  |t_tx_OP_y   | 1.555214| 2.041218| 2.152062| 2.073362| 2.112435| 6.421416|   100| b  |


|   |expr        |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.716955| 1.67456| 1.303835| 1.313178| 1.239833| 1.061875|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755186 93.8    2637877 140.9  2637877 140.9
Vcells 1789743 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.922735| 0.9620005| 1.498576| 1.509790| 1.571960| 5.968326|   100|a   |
|1  |t_tx_OP_y   | 1.476684| 1.5419340| 2.081092| 2.088954| 2.395954| 4.799991|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.600334| 1.602841| 1.388713| 1.383605| 1.524182| 0.8042441|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755198 93.8    2637877 140.9  2637877 140.9
Vcells 1789751 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.302300| 1.358503| 1.790987| 1.586396| 1.684174| 6.380611|   100|a   |
|1  |t_tx_OP_y   | 1.393918| 1.453010| 1.980381| 2.056039| 2.073940| 6.394469|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.070351| 1.069567| 1.105748| 1.296044| 1.231429| 1.002172|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,div,benchmark.png)


### 1000x100 vector

#### All elements
```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755210 93.8    2637877 140.9  2637877 140.9
Vcells 1790986 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.240707| 1.653955| 1.789182| 1.710928| 1.825260| 6.067259|   100|a   |
|1  |t_tx_OP_y   | 1.543666| 1.974429| 2.164454| 2.007728| 2.230424| 6.507261|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.244183| 1.193762| 1.209745| 1.173473| 1.221976| 1.072521|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755222 93.8    2637877 140.9  2637877 140.9
Vcells 1790994 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.245711| 1.613727| 1.916513| 1.747499| 1.927850| 6.496482|   100|a   |
|1  |t_tx_OP_y   | 1.540202| 1.795040| 2.213609| 2.391719| 2.412507| 7.040807|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.236404| 1.112356| 1.155019| 1.368653| 1.251398| 1.083788|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755234 93.8    2637877 140.9  2637877 140.9
Vcells 1791002 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.975859| 1.601024| 1.895110| 1.694760| 1.727866| 6.68280|   100|a   |
|1  |t_tx_OP_y   | 1.505941| 1.985208| 2.091786| 2.019084| 2.074133| 6.09305|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.543195| 1.239961| 1.103781| 1.191368| 1.200401| 0.9117511|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755246 93.8    2637877 140.9  2637877 140.9
Vcells 1791010 13.7    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.376980| 1.779065| 2.547987| 1.847779| 1.925540| 39.063192|   100|a   |
|1  |t_tx_OP_y   | 1.408547| 2.069513| 2.203515| 2.077405| 2.150738|  7.162837|   100|a   |


|   |expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.022925| 1.163258| 0.8648062| 1.124271| 1.116953| 0.1833654|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,div,benchmark.png)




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

### 10x10 vector

#### All elements
```r
> x <- data[["10x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755258 93.8    2637877 140.9  2637877 140.9
Vcells 1906512 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.018478| 0.028487| 0.0330954| 0.0340690| 0.0354170| 0.121261|   100|a   |
|1  |t_tx_OP_y   | 0.024253| 0.037149| 0.0442861| 0.0417685| 0.0442705| 0.271393|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.312534| 1.304069| 1.338134| 1.225997| 1.249979| 2.23809|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755270 93.8    2637877 140.9  2637877 140.9
Vcells 1906520 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.027718| 0.0373410| 0.0413642| 0.0400365| 0.0446560| 0.107018|   100|a   |
|1  |t_tx_OP_y   | 0.036186| 0.0483125| 0.0510497| 0.0504290| 0.0521625| 0.193633|   100| b  |


|   |expr        |      min|       lq|    mean|   median|       uq|     max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|-------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.305505| 1.293819| 1.23415| 1.259576| 1.168096| 1.80935|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755282 93.8    2637877 140.9  2637877 140.9
Vcells 1906528 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.017709| 0.019248| 0.0226671| 0.020019| 0.025408| 0.083536|   100|a   |
|1  |t_tx_OP_y   | 0.021943| 0.024446| 0.0285183| 0.025793| 0.030028| 0.155137|   100| b  |


|   |expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.239087| 1.270054| 1.25814| 1.288426| 1.181833| 1.857128|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755294 93.8    2637877 140.9  2637877 140.9
Vcells 1906536 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.027718| 0.0292570| 0.0493290| 0.034647| 0.0369560| 1.011275|   100|a   |
|1  |t_tx_OP_y   | 0.035417| 0.0386885| 0.0515116| 0.042923| 0.0479275| 0.433459|   100|a   |


|   |expr        |      min|       lq|     mean|   median|      uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.277762| 1.322367| 1.044247| 1.238866| 1.29688| 0.4286262|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,div,benchmark.png)


### 100x100 vector

#### All elements
```r
> x <- data[["100x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755306 93.8    2637877 140.9  2637877 140.9
Vcells 1907737 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|-------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.08777| 0.0927745| 0.1602264| 0.1376225| 0.1503255| 3.365267|   100|a   |
|1  |t_tx_OP_y   | 0.13512| 0.1408940| 0.1937406| 0.2159600| 0.2294340| 0.309889|   100|a   |


|   |expr        |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.539478| 1.518672| 1.209167| 1.56922| 1.526248| 0.0920845|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755318 93.8    2637877 140.9  2637877 140.9
Vcells 1907745 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.087770| 0.0941225| 0.1247184| 0.1322325| 0.1362745| 0.214036|   100|a   |
|1  |t_tx_OP_y   | 0.135505| 0.1420490| 0.2375290| 0.2092225| 0.2136500| 4.391939|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.543865| 1.509193| 1.904523| 1.582232| 1.567792| 20.51963|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755330 93.8    2637877 140.9  2637877 140.9
Vcells 1907753 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.124726| 0.137430| 0.1909842| 0.1407015| 0.1464760| 4.459691|   100|a   |
|1  |t_tx_OP_y   | 0.198253| 0.208261| 0.2175538| 0.2117255| 0.2161525| 0.357238|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.589508| 1.515397| 1.139119| 1.504785| 1.475685| 0.0801038|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755342 93.8    2637877 140.9  2637877 140.9
Vcells 1907761 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.163606| 0.183239| 0.2355004| 0.1892055| 0.193825| 4.797296|   100|a   |
|1  |t_tx_OP_y   | 0.239058| 0.242137| 0.2508292| 0.2456015| 0.250413| 0.375716|   100|a   |


|   |expr        |      min|       lq|    mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.461181| 1.321427| 1.06509| 1.298067| 1.291954| 0.0783183|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,div,benchmark.png)


### 1000x10 vector

#### All elements
```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755354 93.8    2637877 140.9  2637877 140.9
Vcells 1908669 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.126266| 0.1316555| 0.1819070| 0.135119| 0.1418565| 4.275298|   100|a   |
|1  |t_tx_OP_y   | 0.205951| 0.2082610| 0.2186664| 0.211148| 0.2180775| 0.313738|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.631088| 1.581863| 1.202078| 1.562682| 1.537311| 0.0733839|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755366 93.8    2637877 140.9  2637877 140.9
Vcells 1908677 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.087000| 0.0927750| 0.1204646| 0.1106750| 0.1380065| 0.555489|   100|a   |
|1  |t_tx_OP_y   | 0.133579| 0.1380065| 0.2265039| 0.1555225| 0.2263535| 4.467391|   100| b  |


|   |expr        |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.535391| 1.48754| 1.880254| 1.405218| 1.640165| 8.042267|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755378 93.8    2637877 140.9  2637877 140.9
Vcells 1910013 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.125881| 0.145129| 0.2021903| 0.151288| 0.1568695| 4.790367|   100|a   |
|1  |t_tx_OP_y   | 0.226739| 0.230973| 0.2475108| 0.233860| 0.2436770| 0.503135|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.801217| 1.591501| 1.224148| 1.545794| 1.553374| 0.1050306|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755390 93.8    2637877 140.9  2637877 140.9
Vcells 1910021 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.140124| 0.165531| 0.2080954| 0.1763095| 0.189398| 3.464201|   100|a   |
|1  |t_tx_OP_y   | 0.158602| 0.172076| 0.2180735| 0.2284705| 0.242137| 0.318743|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.131869| 1.039539| 1.047949| 1.295849| 1.278456| 0.0920105|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,div,benchmark.png)


### 10x1000 vector

#### All elements
```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755402 93.8    2637877 140.9  2637877 140.9
Vcells 1909045 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.089310| 0.0920050| 0.1186938| 0.0985495| 0.148208| 0.259459|   100|a   |
|1  |t_tx_OP_y   | 0.135505| 0.1378145| 0.2268619| 0.1445515| 0.230203| 4.816543|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.517243| 1.497902| 1.911321| 1.466791| 1.553243| 18.56379|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755414 93.8    2637877 140.9  2637877 140.9
Vcells 1909053 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.088925| 0.092775| 0.1501329| 0.0970095| 0.1335800| 3.809119|   100|a   |
|1  |t_tx_OP_y   | 0.135890| 0.139932| 0.1771913| 0.1535970| 0.2146125| 0.325672|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.528142| 1.508294| 1.180229| 1.583319| 1.606621| 0.085498|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755426 93.8    2637877 140.9  2637877 140.9
Vcells 1909061 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:-----------|-------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.09239| 0.0991270| 0.1303271| 0.132040| 0.1522505| 0.285252|   100|a   |
|1  |t_tx_OP_y   | 0.13512| 0.1428185| 0.2381603| 0.220002| 0.2348230| 3.819513|   100| b  |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|1  |t_tx_OP_y   | 1.462496| 1.440763| 1.827404| 1.666177| 1.542346| 13.38996|   100| b  |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755438 93.8    2637877 140.9  2637877 140.9
Vcells 1909069 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.141664| 0.147438| 0.2201291| 0.168418| 0.189013| 4.823088|   100|a   |
|1  |t_tx_OP_y   | 0.158602| 0.168418| 0.2317778| 0.233475| 0.245601| 0.807634|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.119565| 1.142297| 1.052917| 1.386283| 1.299387| 0.1674516|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,div,benchmark.png)


### 100x1000 vector

#### All elements
```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755450 93.8    2637877 140.9  2637877 140.9
Vcells 1909161 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.827652| 1.268809| 1.980419| 1.447812| 1.582546| 8.676091|   100|a   |
|1  |t_tx_OP_y   | 1.140619| 1.410472| 1.816310| 1.833536| 1.968270| 6.518040|   100|a   |


|   |expr        |      min|      lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|-------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.378138| 1.11165| 0.9171339| 1.266418| 1.243736| 0.7512646|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755462 93.8    2637877 140.9  2637877 140.9
Vcells 1910767 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.803784| 0.9568035| 1.794048| 1.417209| 1.544436| 6.412947|   100|a   |
|1  |t_tx_OP_y   | 1.141004| 1.2191500| 1.814058| 1.827954| 2.030247| 6.456447|   100|a   |


|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.419541| 1.274191| 1.011154| 1.289827| 1.314556| 1.006783|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755474 93.8    2637877 140.9  2637877 140.9
Vcells 1910775 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.842665| 1.051310| 1.712214| 1.483421| 1.621042| 6.092280|   100|a   |
|1  |t_tx_OP_y   | 1.137154| 1.233971| 1.984473| 1.849704| 2.062006| 6.752091|   100|a   |


|   |expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.349473| 1.173746| 1.15901| 1.246918| 1.272025| 1.108303|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755486 93.8    2637877 140.9  2637877 140.9
Vcells 1910783 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.400848| 1.681094| 2.231024| 1.853169| 2.014272| 7.725639|   100|a   |
|1  |t_tx_OP_y   | 1.404697| 1.475915| 2.092002| 2.045838| 2.179225| 6.888365|   100|a   |


|   |expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |t_tx_OP_y   | 1.002748| 0.8779488| 0.9376868| 1.103967| 1.081892| 0.891624|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,div,benchmark.png)


### 1000x100 vector

#### All elements
```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755498 93.8    2637877 140.9  2637877 140.9
Vcells 1911691 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.843820| 1.399885| 2.128988| 1.464174| 1.625661| 9.608064|   100|a   |
|1  |t_tx_OP_y   | 1.154093| 1.801200| 1.888889| 1.838348| 2.017929| 6.030688|   100|a   |


|   |expr        |    min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.0000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.3677| 1.286677| 0.8872236| 1.255553| 1.241297| 0.6276694|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755510 93.8    2637877 140.9  2637877 140.9
Vcells 1911699 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|2  |t_tx_OP_y_R | 0.805709| 1.136000| 4.675023| 1.352343| 1.430104| 288.890926|   100|a   |
|1  |t_tx_OP_y   | 1.135999| 1.211644| 1.725487| 1.826222| 2.033327|   4.403103|   100|a   |


|   |expr        |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.409937| 1.066588| 0.3690864| 1.350413| 1.421803| 0.0152414|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755522 93.8    2637877 140.9  2637877 140.9
Vcells 1911707 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.316158| 1.369282| 2.375089| 1.403735| 1.549633| 11.19330|   100|a   |
|1  |t_tx_OP_y   | 1.770404| 1.985978| 2.197337| 1.996949| 2.056809|  6.93148|   100|a   |


|   |expr        |     min|      lq|      mean|   median|       uq|       max| neval|cld |
|:--|:-----------|-------:|-------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.00000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |t_tx_OP_y   | 1.34513| 1.45038| 0.9251597| 1.422597| 1.327288| 0.6192524|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1755534 93.8    2637877 140.9  2637877 140.9
Vcells 1911715 14.6    5195456  39.7 42431529 323.8
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.395074| 1.707271| 2.380094| 1.889547| 2.053923| 6.646614|   100|a   |
|1  |t_tx_OP_y   | 1.437803| 1.575617| 2.142327| 2.045453| 2.185192| 8.890510|   100|a   |


|   |expr        |      min|        lq|      mean|  median|       uq|    max| neval|cld |
|:--|:-----------|--------:|---------:|---------:|-------:|--------:|------:|-----:|:---|
|2  |t_tx_OP_y_R | 1.000000| 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000|   100|a   |
|1  |t_tx_OP_y   | 1.030628| 0.9228863| 0.9001019| 1.08251| 1.063911| 1.3376|   100|a   |
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,div,benchmark.png)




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
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 1.56 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('t_tx_OP_y')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:49:19 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



