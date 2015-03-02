





[matrixStats]: Benchmark report

---------------------------------------



# x_OP_y() benchmarks

This report benchmark the performance of x_OP_y() against alternative methods.

## Alternative methods

* x_OP_y_R()

as below

```r
> x_OP_y_R <- function(x, y, OP, na.rm = FALSE) {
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
+     ans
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
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1787978 95.5    3205452 171.2  3205452 171.2
Vcells 1811211 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.002695| 0.004620| 0.0059754| 0.0053900| 0.007315| 0.045811|   100|a   |
|1  |x_OP_y   | 0.021559| 0.024638| 0.0344659| 0.0354165| 0.037726| 0.257920|   100| b  |


|   |expr     |      min|     lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 7.999629| 5.3329| 5.767972| 6.570779| 5.157348| 5.630089|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1787990 95.5    3205452 171.2  3205452 171.2
Vcells 1810822 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.004620| 0.005390| 0.0068917| 0.007315| 0.007700| 0.025023|   100|a   |
|1  |x_OP_y   | 0.036187| 0.040229| 0.0440282| 0.041576| 0.042731| 0.287561|   100| b  |


|   |expr     |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|   100|a   |
|1  |x_OP_y   | 7.832684| 7.463636| 6.388568| 5.683664| 5.54948| 11.49187|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788002 95.5    3205452 171.2  3205452 171.2
Vcells 1811342 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.004620| 0.005390| 0.0066953| 0.005775| 0.008085| 0.025023|   100|a   |
|1  |x_OP_y   | 0.037726| 0.039651| 0.0432312| 0.040806| 0.041961| 0.177464|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 8.165801| 7.356401| 6.456952| 7.065974| 5.189981| 7.092035|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788014 95.5    3205452 171.2  3205452 171.2
Vcells 1811350 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.003080| 0.0038500| 0.0046820| 0.004428| 0.005390| 0.020788|   100|a   |
|1  |x_OP_y   | 0.021944| 0.0242535| 0.0268785| 0.025023| 0.026178| 0.158217|   100| b  |


|   |expr     |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 7.124675| 6.29961| 5.740844| 5.651084| 4.856772| 7.610977|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x10,div,benchmark.png)


### 100x100 vector

#### All elements
```r
> x <- data[["100x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788026 95.5    3205452 171.2  3205452 171.2
Vcells 1811400 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|x_OP_y   | 0.055435| 0.059669| 0.0736658| 0.062748| 0.0877705| 0.163606|   100| b  |
|x_OP_y_R | 0.058514| 0.062363| 0.0676604| 0.064673| 0.0716030| 0.108173|   100|a   |


|expr     |      min|       lq|      mean|   median|       uq|       max| neval|cld |
|:--------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100| b  |
|x_OP_y_R | 1.055543| 1.045149| 0.9184787| 1.030678| 0.815798| 0.6611799|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788038 95.5    3205452 171.2  3205452 171.2
Vcells 1811623 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.054664| 0.0662130| 0.0751440| 0.073335| 0.0808410| 0.183624|   100|a   |
|1  |x_OP_y   | 0.083921| 0.0973945| 0.1161955| 0.102399| 0.1070185| 0.699462|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.535215| 1.470927| 1.546304| 1.396318| 1.323815| 3.809208|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788050 95.5    3205452 171.2  3205452 171.2
Vcells 1811879 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.063134| 0.087000| 0.0877165| 0.088156| 0.0900800| 0.109327|   100|a   |
|1  |x_OP_y   | 0.084690| 0.098934| 0.1050433| 0.102014| 0.1052855| 0.243292|   100| b  |


|   |expr     |      min|       lq|     mean|   median|     uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.341433| 1.137172| 1.197532| 1.157199| 1.1688| 2.225361|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788062 95.5    3205452 171.2  3205452 171.2
Vcells 1812186 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.085461| 0.088540| 0.0946419| 0.0902725| 0.0931600| 0.240597|   100|a   |
|1  |x_OP_y   | 0.123571| 0.128575| 0.1417718| 0.1305005| 0.1391615| 0.369942|   100| b  |


|   |expr     |      min|       lq|     mean|   median|      uq|    max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|-------:|------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000|   100|a   |
|1  |x_OP_y   | 1.445934| 1.452168| 1.497982| 1.445628| 1.49379| 1.5376|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x100,div,benchmark.png)


### 1000x10 vector

#### All elements
```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788074 95.5    3205452 171.2  3205452 171.2
Vcells 1812644 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.083536| 0.0945075| 0.1032995| 0.099704| 0.1104830| 0.173615|   100|a   |
|1  |x_OP_y   | 0.073912| 0.0960470| 0.1031878| 0.104323| 0.1097125| 0.214421|   100|a   |


|   |expr     |       min|      lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|---------:|-------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|a   |
|1  |x_OP_y   | 0.8847922| 1.01629| 0.9989191| 1.046327| 0.9930261| 1.235037|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788086 95.5    3205452 171.2  3205452 171.2
Vcells 1813012 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.072372| 0.0750670| 0.0824696| 0.0773770| 0.0898875| 0.106249|   100|a   |
|1  |x_OP_y   | 0.056589| 0.0602465| 0.0857456| 0.0783385| 0.1070180| 0.240212|   100|a   |


|   |expr     |       min|        lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|---------:|---------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |x_OP_y   | 0.7819184| 0.8025697| 1.039723| 1.012426| 1.190577| 2.26084|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788098 95.5    3205452 171.2  3205452 171.2
Vcells 1813020 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.065058| 0.0864235| 0.0928557| 0.088925| 0.090850| 0.538166|   100|a   |
|1  |x_OP_y   | 0.089695| 0.0950840| 0.1034534| 0.099319| 0.103361| 0.213650|   100| b  |


|   |expr     |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.378693| 1.10021| 1.114131| 1.116885| 1.137711| 0.3969965|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788110 95.5    3205452 171.2  3205452 171.2
Vcells 1813467 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.083536| 0.0862305| 0.1081268| 0.0891175| 0.0929670| 1.299991|   100|a   |
|1  |x_OP_y   | 0.119722| 0.1241485| 0.1455443| 0.1303075| 0.1372375| 1.197207|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.433178| 1.439728| 1.346052| 1.462199| 1.476196| 0.9209348|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x10,div,benchmark.png)


### 10x1000 vector

#### All elements
```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788122 95.5    3205452 171.2  3205452 171.2
Vcells 1812983 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.036571| 0.037534| 0.0414220| 0.0392665| 0.0404215| 0.106633|   100|a   |
|1  |x_OP_y   | 0.055434| 0.057744| 0.0645116| 0.0600535| 0.0629410| 0.210571|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.515791| 1.538445| 1.557423| 1.529383| 1.557117| 1.974726|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788134 95.5    3205452 171.2  3205452 171.2
Vcells 1812991 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.036956| 0.0569740| 0.0582252| 0.058899| 0.061209| 0.093160|   100|a   |
|1  |x_OP_y   | 0.056974| 0.1050935| 0.1051357| 0.107018| 0.109135| 0.202102|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.541671| 1.844587| 1.805673| 1.816975| 1.782989| 2.169408|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788146 95.5    3205452 171.2  3205452 171.2
Vcells 1813555 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|     mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|--------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.065058| 0.0866155| 0.088294| 0.087771| 0.0898880| 0.161682|   100|a   |
|1  |x_OP_y   | 0.085461| 0.0985490| 0.101902| 0.100474| 0.1031685| 0.205182|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.313613| 1.137776| 1.154122| 1.144729| 1.147745| 1.269047|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788158 95.5    3205452 171.2  3205452 171.2
Vcells 1813563 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.074297| 0.0764145| 0.0806296| 0.0785315| 0.0821885| 0.127421|   100|a   |
|1  |x_OP_y   | 0.100859| 0.1033610| 0.1131119| 0.1108675| 0.1195290| 0.224814|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |x_OP_y   | 1.357511| 1.352636| 1.402858| 1.411758| 1.454328| 1.76434|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,10x1000,div,benchmark.png)


### 100x1000 vector

#### All elements
```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788170 95.5    3205452 171.2  3205452 171.2
Vcells 1813613 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|x_OP_y   | 0.331062| 0.3514635| 0.5572294| 0.4336515| 0.6667410|   4.922021|   100|a   |
|x_OP_y_R | 0.563959| 0.6030310| 3.6464994| 0.7223665| 0.9088765| 286.501517|   100|a   |


|expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|x_OP_y_R | 1.703485| 1.715771| 6.543983| 1.665777| 1.363163| 58.20811|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788182 95.5    3205452 171.2  3205452 171.2
Vcells 1814269 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.411902| 0.437693| 0.6630917| 0.570503| 0.6802145| 4.953587|   100|a   |
|1  |x_OP_y   | 0.331062| 0.353196| 0.5995627| 0.643259| 0.7129350| 5.012485|   100|a   |


|   |expr     |       min|        lq|      mean|  median|       uq|     max| neval|cld |
|:--|:--------|---------:|---------:|---------:|-------:|--------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.000000| 1.00000|   100|a   |
|1  |x_OP_y   | 0.8037397| 0.8069492| 0.9041928| 1.12753| 1.048103| 1.01189|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788194 95.5    3205452 171.2  3205452 171.2
Vcells 1814277 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|x_OP_y   | 0.395349| 0.5708875| 0.6924327| 0.6344050| 0.6933030| 4.918941|   100|a   |
|x_OP_y_R | 0.453476| 0.6875285| 0.7828893| 0.8033995| 0.8324635| 5.012870|   100|a   |


|expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|x_OP_y_R | 1.147027| 1.204315| 1.130636| 1.266383| 1.200721| 1.019095|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788206 95.6    3205452 171.2  3205452 171.2
Vcells 1814285 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.765289| 0.783767| 0.8496133| 0.799935| 0.8109060| 5.329687|   100|a   |
|1  |x_OP_y   | 0.808789| 0.866339| 1.1059618| 0.906182| 0.9365935| 5.356633|   100| b  |


|   |expr     |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.056841| 1.105353| 1.301724| 1.13282| 1.154996| 1.005056|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,100x1000,div,benchmark.png)


### 1000x100 vector

#### All elements
```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788218 95.6    3205452 171.2  3205452 171.2
Vcells 1815505 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|x_OP_y   | 0.330676| 0.3826450| 0.6490524| 0.6413345| 0.7262165| 5.347395|   100|a   |
|x_OP_y_R | 0.735263| 0.7458495| 0.9063671| 0.8594100| 0.8757710| 4.049330|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|x_OP_y_R | 2.223515| 1.949194| 1.396447| 1.340034| 1.205936| 0.7572528|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788230 95.6    3205452 171.2  3205452 171.2
Vcells 1815513 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|x_OP_y   | 0.333371| 0.3547355| 0.5674191| 0.4357685| 0.674825| 4.221020|   100|a   |
|x_OP_y_R | 0.738342| 0.7445020| 0.9592983| 0.7620175| 0.937748| 6.554225|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|x_OP_y_R | 2.214776| 2.098752| 1.690635| 1.748675| 1.389617| 1.552759|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788242 95.6    3205452 171.2  3205452 171.2
Vcells 1815521 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|x_OP_y   | 0.391884| 0.403048| 0.6086631| 0.4521295| 0.5901355| 5.013640|   100|a   |
|x_OP_y_R | 0.451167| 0.457711| 0.5628650| 0.4629085| 0.7090855| 0.904642|   100|a   |


|expr     |      min|       lq|      mean|  median|       uq|       max| neval|cld |
|:--------|--------:|--------:|---------:|-------:|--------:|---------:|-----:|:---|
|x_OP_y   | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|x_OP_y_R | 1.151277| 1.135624| 0.9247564| 1.02384| 1.201564| 0.1804362|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788254 95.6    3205452 171.2  3205452 171.2
Vcells 1815529 13.9    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.794931| 0.8022445| 0.8486509| 0.8109065| 0.8234175| 4.116697|   100|a   |
|1  |x_OP_y   | 0.830347| 0.8511340| 1.0844699| 0.8954040| 0.9304345| 5.521779|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.044552| 1.060941| 1.277875| 1.104201| 1.129967| 1.341313|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on integer+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,integer,1000x100,div,benchmark.png)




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
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788266 95.6    3205452 171.2  3205452 171.2
Vcells 1931164 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.003850| 0.005006| 0.0072804| 0.006545| 0.0073150| 0.054279|   100|a   |
|1  |x_OP_y   | 0.030412| 0.035032| 0.0402940| 0.038689| 0.0413835| 0.148978|   100| b  |


|   |expr     |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 7.899221| 6.998002| 5.534569| 5.91123| 5.657348| 2.744671|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788278 95.6    3205452 171.2  3205452 171.2
Vcells 1931172 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.002695| 0.0034655| 0.004324| 0.004236| 0.004621| 0.019249|   100|a   |
|1  |x_OP_y   | 0.021558| 0.0238680| 0.027683| 0.025023| 0.025793| 0.167456|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 7.999258| 6.887318| 6.402235| 5.907224| 5.581692| 8.699465|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788290 95.6    3205452 171.2  3205452 171.2
Vcells 1931180 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.003850| 0.005005| 0.0062603| 0.005391| 0.0075075| 0.023098|   100|a   |
|1  |x_OP_y   | 0.037341| 0.039267| 0.0419147| 0.040421| 0.0415760| 0.174385|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 9.698961| 7.845554| 6.695334| 7.497867| 5.537929| 7.549788|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788302 95.6    3205452 171.2  3205452 171.2
Vcells 1931188 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.004235| 0.005006| 0.0067261| 0.005968| 0.008085| 0.023868|   100|a   |
|1  |x_OP_y   | 0.036187| 0.039651| 0.0421534| 0.040806| 0.042153| 0.175925|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 8.544746| 7.920695| 6.267126| 6.837466| 5.213729| 7.370747|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x10,div,benchmark.png)


### 100x100 vector

#### All elements
```r
> x <- data[["100x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788314 95.6    3205452 171.2  3205452 171.2
Vcells 1931280 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.023098| 0.024253| 0.0261586| 0.025793| 0.0265630| 0.080071|   100|a   |
|1  |x_OP_y   | 0.048890| 0.050815| 0.0543025| 0.051970| 0.0535095| 0.161296|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 2.116633| 2.095205| 2.075898| 2.014888| 2.014437| 2.014412|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788326 95.6    3205452 171.2  3205452 171.2
Vcells 1931288 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.037341| 0.040036| 0.0417262| 0.0408065| 0.042731| 0.091620|   100|a   |
|1  |x_OP_y   | 0.073142| 0.076221| 0.0791205| 0.0769920| 0.078532| 0.181314|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.958759| 1.903812| 1.896186| 1.886758| 1.837823| 1.978978|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788338 95.6    3205452 171.2  3205452 171.2
Vcells 1932422 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.035801| 0.041191| 0.0438510| 0.043116| 0.044848| 0.063134|   100|a   |
|1  |x_OP_y   | 0.070448| 0.077762| 0.0834936| 0.079301| 0.081804| 0.218655|   100| b  |


|   |expr     |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.967766| 1.88784| 1.904028| 1.839248| 1.824028| 3.463348|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788350 95.6    3205452 171.2  3205452 171.2
Vcells 1932430 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.078147| 0.0796865| 0.0820307| 0.0816110| 0.0837280| 0.096240|   100|a   |
|1  |x_OP_y   | 0.114717| 0.1166420| 0.1213384| 0.1181815| 0.1210685| 0.261384|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |x_OP_y   | 1.467964| 1.463761| 1.479183| 1.448108| 1.445974| 2.71596|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x100,div,benchmark.png)


### 1000x10 vector

#### All elements
```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788362 95.6    3205452 171.2  3205452 171.2
Vcells 1933338 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.032337| 0.0431160| 0.0442167| 0.044656| 0.046580| 0.099319|   100|a   |
|1  |x_OP_y   | 0.069293| 0.0810335| 0.0832087| 0.081996| 0.083151| 0.188628|   100| b  |


|   |expr     |     min|      lq|     mean|  median|       uq|      max| neval|cld |
|:--|:--------|-------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.00000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 2.14284| 1.87943| 1.881837| 1.83617| 1.785122| 1.899214|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788374 95.6    3205452 171.2  3205452 171.2
Vcells 1933346 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.028872| 0.0413835| 0.0441090| 0.0446555| 0.046581| 0.092390|   100|a   |
|1  |x_OP_y   | 0.073527| 0.0787240| 0.0826737| 0.0812260| 0.083151| 0.230589|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 2.546654| 1.902304| 1.874307| 1.818947| 1.785084| 2.495822|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788386 95.6    3205452 171.2  3205452 171.2
Vcells 1933354 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.038881| 0.041576| 0.0455988| 0.043501| 0.0450405| 0.100089|   100|a   |
|1  |x_OP_y   | 0.074297| 0.077377| 0.0894720| 0.079302| 0.0831510| 0.368787|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.910882| 1.861098| 1.962158| 1.822993| 1.846138| 3.684591|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788398 95.6    3205452 171.2  3205452 171.2
Vcells 1933362 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.075452| 0.0806485| 0.0911119| 0.0831510| 0.0862310| 0.815334|   100|a   |
|1  |x_OP_y   | 0.102399| 0.1181820| 0.1279904| 0.1216465| 0.1283835| 0.334526|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.357141| 1.465396| 1.404761| 1.462959| 1.488832| 0.4102932|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x10,div,benchmark.png)


### 10x1000 vector

#### All elements
```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788410 95.6    3205452 171.2  3205452 171.2
Vcells 1933743 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.037341| 0.039651| 0.0452484| 0.041960| 0.043116| 0.210185|   100|a   |
|1  |x_OP_y   | 0.073142| 0.076607| 0.0873161| 0.078339| 0.080456| 0.481193|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.958759| 1.932032| 1.929704| 1.866992| 1.866036| 2.289378|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788422 95.6    3205452 171.2  3205452 171.2
Vcells 1933751 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.022713| 0.024253| 0.0290303| 0.0259855| 0.0273330| 0.193633|   100|a   |
|1  |x_OP_y   | 0.049660| 0.051970| 0.0569395| 0.0531240| 0.0558195| 0.150903|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 2.186413| 2.142828| 1.961382| 2.044371| 2.042202| 0.7793248|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788434 95.6    3205452 171.2  3205452 171.2
Vcells 1933759 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.026177| 0.027717| 0.0317789| 0.029258| 0.0304125| 0.092775|   100|a   |
|1  |x_OP_y   | 0.047735| 0.050430| 0.0566585| 0.051969| 0.0531250| 0.176695|   100| b  |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.823547| 1.819461| 1.782898| 1.776232| 1.746815| 1.904554|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788446 95.6    3205452 171.2  3205452 171.2
Vcells 1933767 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.075452| 0.077761| 0.0803216| 0.079301| 0.0816115| 0.130116|   100|a   |
|1  |x_OP_y   | 0.102014| 0.103938| 0.1129426| 0.105863| 0.1189520| 0.223659|   100| b  |


|   |expr     |      min|       lq|    mean|   median|      uq|     max| neval|cld |
|:--|:--------|--------:|--------:|-------:|--------:|-------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000| 1.00000|   100|a   |
|1  |x_OP_y   | 1.352038| 1.336634| 1.40613| 1.334952| 1.45754| 1.71892|   100| b  |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,10x1000,div,benchmark.png)


### 100x1000 vector

#### All elements
```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788458 95.6    3205452 171.2  3205452 171.2
Vcells 1933859 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.209030| 0.218462| 0.4042410| 0.2275085| 0.2629245| 5.035967|   100|a   |
|1  |x_OP_y   | 0.233668| 0.250991| 0.3869874| 0.3043065| 0.3766785| 3.777554|   100|a   |


|   |expr     |      min|     lq|      mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|------:|---------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.0000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.117868| 1.1489| 0.9573185| 1.337561| 1.432649| 0.7501149|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788470 95.6    3205452 171.2  3205452 171.2
Vcells 1933867 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.213266| 0.2282785| 0.3988170| 0.3545435| 0.3676320| 5.047131|   100|a   |
|1  |x_OP_y   | 0.233667| 0.3249015| 0.5778782| 0.3830300| 0.4609835| 5.197648|   100|a   |


|   |expr     |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.09566| 1.423268| 1.448981| 1.080347| 1.253926| 1.029822|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788482 95.6    3205452 171.2  3205452 171.2
Vcells 1933875 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.217115| 0.2523380| 0.3693064| 0.264849| 0.3961185| 4.975144|   100|a   |
|1  |x_OP_y   | 0.231358| 0.2723555| 0.5638698| 0.365515| 0.4544385| 5.047130|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.065601| 1.079328| 1.526835| 1.380088| 1.147229| 1.014469|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788494 95.6    3205452 171.2  3205452 171.2
Vcells 1933883 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.736418| 0.7545105| 0.9111982| 0.7702940| 0.7895415| 5.693469|   100|a   |
|1  |x_OP_y   | 0.781072| 0.8186050| 1.0009463| 0.8726915| 0.8992530| 5.666906|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.060637| 1.084949| 1.098495| 1.132933| 1.138956| 0.9953345|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,100x1000,div,benchmark.png)


### 1000x100 vector

#### All elements
```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788506 95.6    3205452 171.2  3205452 171.2
Vcells 1936427 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.209416| 0.232128| 0.4192427| 0.355506| 0.3974665| 4.994392|   100|a   |
|1  |x_OP_y   | 0.235593| 0.335103| 0.5713033| 0.409592| 0.4871595| 5.037892|   100|a   |


|   |expr     |   min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:--------|-----:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |x_OP_y_R | 1.000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|1  |x_OP_y   | 1.125| 1.443613| 1.362703| 1.152138| 1.225662| 1.00871|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788518 95.6    3205452 171.2  3205452 171.2
Vcells 1936435 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.267159| 0.296031| 0.5739171| 0.3102735| 0.3462670| 5.497527|   100|a   |
|1  |x_OP_y   | 0.322977| 0.366477| 0.5834563| 0.4240275| 0.4706065| 4.964751|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |x_OP_y   | 1.208932| 1.237968| 1.016621| 1.366625| 1.359086| 0.9030881|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788530 95.6    3205452 171.2  3205452 171.2
Vcells 1936443 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.218655| 0.253301| 0.4037059| 0.259460| 0.265619| 3.752916|   100|a   |
|1  |x_OP_y   | 0.237133| 0.248874| 0.3578079| 0.274858| 0.327597| 3.747527|   100|a   |


|   |expr     |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.084508| 0.9825228| 0.8863084| 1.059346| 1.233334| 0.998564|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(x_OP_y = x_OP_y(x, y, OP = OP, na.rm = FALSE), x_OP_y_R = x_OP_y_R(x, y, 
+     OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1788542 95.6    3205452 171.2  3205452 171.2
Vcells 1936451 14.8    5121487  39.1 42431529 323.8
```

_Table: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:--------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |x_OP_y_R | 0.739112| 0.760477| 0.8972321| 0.771641| 0.7803025| 5.101795|   100|a   |
|1  |x_OP_y   | 0.779147| 0.852289| 1.0117521| 0.873846| 0.9027180| 5.585681|   100|a   |


|   |expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |x_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |x_OP_y   | 1.054166| 1.120729| 1.127637| 1.132451| 1.156882| 1.094846|   100|a   |
_Figure: Benchmarking of x_OP_y() and x_OP_y_R() on double+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/x_OP_y,double,1000x100,div,benchmark.png)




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
 [4] plyr_1.8.1            cwhmisc_5.0           base64enc_0.1-3      
 [7] tools_3.2.0           boot_1.3-15           digest_0.6.8         
[10] RSQLite_1.0.0         annotate_1.45.2       evaluate_0.5.7       
[13] gtable_0.1.2          R.cache_0.11.1-9000   lattice_0.20-30      
[16] DBI_0.3.1             parallel_3.2.0        mvtnorm_1.0-2        
[19] proto_0.3-10          R.rsp_0.20.0          genefilter_1.49.2    
[22] stringr_0.6.2         IRanges_2.1.41        S4Vectors_0.5.21     
[25] stats4_3.2.0          grid_3.2.0            Biobase_2.27.2       
[28] AnnotationDbi_1.29.17 XML_3.98-1.1          survival_2.38-1      
[31] laeken_0.4.6          multcomp_1.3-9        limma_3.23.9         
[34] TH.data_1.0-6         reshape2_1.4.1        scales_0.2.4         
[37] MASS_7.3-39           splines_3.2.0         BiocGenerics_0.13.6  
[40] xtable_1.8-0          mime_0.2.1            colorspace_1.2-4     
[43] labeling_0.3          sandwich_2.3-2        munsell_0.4.2        
[46] Cairo_1.5-6           zoo_1.7-12           
```
Total processing time was 1.49 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('x_OP_y')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:52:47 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



