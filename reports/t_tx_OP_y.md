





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
Ncells 1741687 93.1    2637877 140.9  2637877 140.9
Vcells 1731589 13.3   16313868 124.5 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008235| 0.0090305| 0.0105679| 0.010647| 0.0112215| 0.045142|
|1  |t_tx_OP_y   | 0.016093| 0.0167695| 0.0184411| 0.017618| 0.0186015| 0.071573|


|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.95422| 1.856985| 1.745009| 1.654738| 1.657666| 1.585508|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741699 93.1    2637877 140.9  2637877 140.9
Vcells 1731400 13.3    8352700  63.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008422| 0.009121| 0.0106838| 0.011017| 0.0114275| 0.035738|
|1  |t_tx_OP_y   | 0.016109| 0.017217| 0.0187614| 0.018422| 0.0189760| 0.072516|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.912729| 1.887622| 1.756057| 1.672143| 1.660556| 2.029101|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741711 93.1    2637877 140.9  2637877 140.9
Vcells 1731920 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008137| 0.008893| 0.0104159| 0.009378| 0.0113055| 0.035085|
|1  |t_tx_OP_y   | 0.015752| 0.016678| 0.0182928| 0.017378| 0.0186070| 0.072318|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.935849| 1.875408| 1.756238| 1.85306| 1.645836| 2.061223|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741723 93.1    2637877 140.9  2637877 140.9
Vcells 1731928 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008733| 0.0093610| 0.0108177| 0.0098705| 0.0119015| 0.036435|
|1  |t_tx_OP_y   | 0.015604| 0.0165465| 0.0182965| 0.0174705| 0.0184500| 0.079060|


|   |expr        |      min|     lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.786786| 1.7676| 1.691352| 1.769971| 1.550225| 2.169892|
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
Ncells 1741735 93.1    2637877 140.9  2637877 140.9
Vcells 1731978 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.057914| 0.0610015| 0.0675900| 0.067100| 0.072936| 0.109425|
|1  |t_tx_OP_y   | 0.154963| 0.1582135| 0.1627877| 0.161816| 0.163960| 0.228858|


|   |expr        |      min|     lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|------:|--------:|--------:|--------:|-------:|
|2  |t_tx_OP_y_R | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |t_tx_OP_y   | 2.675743| 2.5936| 2.408459| 2.411565| 2.247998| 2.09146|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741747 93.1    2637877 140.9  2637877 140.9
Vcells 1732196 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.056730| 0.058034| 0.0608080| 0.0601125| 0.0610740| 0.101587|
|1  |t_tx_OP_y   | 0.155138| 0.156263| 0.1596228| 0.1581545| 0.1595525| 0.225058|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.734673| 2.692611| 2.625031| 2.630975| 2.612446| 2.215421|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741759 93.1    2637877 140.9  2637877 140.9
Vcells 1732456 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.066977| 0.0682425| 0.0706952| 0.0701045| 0.072024| 0.094941|
|1  |t_tx_OP_y   | 0.154040| 0.1567620| 0.1608980| 0.1588795| 0.161525| 0.221008|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.299894| 2.297132| 2.275941| 2.266324| 2.242655| 2.327846|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741771 93.1    2637877 140.9  2637877 140.9
Vcells 1732464 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.095605| 0.0972530| 0.1000924| 0.0986155| 0.1004865| 0.154102|
|1  |t_tx_OP_y   | 0.115134| 0.1163505| 0.1198770| 0.1180700| 0.1210275| 0.176539|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.204268| 1.196369| 1.197663| 1.197276| 1.204416| 1.145598|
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
Ncells 1741783 93.1    2637877 140.9  2637877 140.9
Vcells 1733244 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.060248| 0.0630855| 0.0658370| 0.0648425| 0.0661245| 0.114182|
|1  |t_tx_OP_y   | 0.154405| 0.1594385| 0.1626247| 0.1612345| 0.1623310| 0.212436|


|   |expr        |      min|      lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|-------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |t_tx_OP_y   | 2.562824| 2.52734| 2.470113| 2.486556| 2.45493| 1.860503|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741795 93.1    2637877 140.9  2637877 140.9
Vcells 1733617 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.057082| 0.0580495| 0.0602085| 0.0600140| 0.060627| 0.091789|
|1  |t_tx_OP_y   | 0.154050| 0.1554060| 0.1604233| 0.1574775| 0.160828| 0.223334|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.698749| 2.677129| 2.664461| 2.624013| 2.652745| 2.433124|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741807 93.1    2637877 140.9  2637877 140.9
Vcells 1733625 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.072159| 0.0737355| 0.0760211| 0.0757790| 0.0768530| 0.113683|
|1  |t_tx_OP_y   | 0.166577| 0.1679045| 0.1713223| 0.1698775| 0.1707365| 0.249645|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.308472| 2.277119| 2.253615| 2.241749| 2.221598| 2.195975|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741819 93.1    2637877 140.9  2637877 140.9
Vcells 1733633 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.096375| 0.0985760| 0.1008798| 0.0995915| 0.101120| 0.137922|
|1  |t_tx_OP_y   | 0.114754| 0.1157555| 0.1185133| 0.1172295| 0.118447| 0.163683|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |t_tx_OP_y   | 1.190703| 1.174277| 1.174797| 1.177104| 1.171351| 1.18678|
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
Ncells 1741831 93.1    2637877 140.9  2637877 140.9
Vcells 1733619 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.057829| 0.0597275| 0.0620898| 0.061273| 0.0636065| 0.090936|
|1  |t_tx_OP_y   | 0.156534| 0.1574465| 0.1632836| 0.159813| 0.1636515| 0.224253|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.706843| 2.63608| 2.629797| 2.608212| 2.572874| 2.466053|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741843 93.1    2637877 140.9  2637877 140.9
Vcells 1733627 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.056807| 0.0581915| 0.0609349| 0.0601395| 0.0616085| 0.093771|
|1  |t_tx_OP_y   | 0.156182| 0.1575480| 0.1603586| 0.1596460| 0.1608815| 0.200120|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.749344| 2.707406| 2.631638| 2.654595| 2.611352| 2.134135|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741855 93.1    2637877 140.9  2637877 140.9
Vcells 1734169 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.066948| 0.067923| 0.0701053| 0.0698065| 0.070484| 0.101819|
|1  |t_tx_OP_y   | 0.155536| 0.156770| 0.1606016| 0.1586260| 0.160489| 0.226583|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.323236| 2.308055| 2.290863| 2.272367| 2.276956| 2.225351|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741867 93.1    2637877 140.9  2637877 140.9
Vcells 1734177 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.092990| 0.0940510| 0.0971875| 0.0951430| 0.0967740| 0.152595|
|1  |t_tx_OP_y   | 0.115325| 0.1165145| 0.1193710| 0.1179995| 0.1194555| 0.168149|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |t_tx_OP_y   | 1.240187| 1.238844| 1.228256| 1.240233| 1.234376| 1.10193|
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
Ncells 1741879 93.1    2637877 140.9  2637877 140.9
Vcells 1734227 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.506324| 0.516243| 0.6169935| 0.5257285| 0.5403445| 2.267640|
|1  |t_tx_OP_y   | 1.405378| 1.409606| 1.4390867| 1.4238805| 1.4553855| 1.553496|


|   |expr        |     min|      lq|     mean|   median|      uq|       max|
|:--|:-----------|-------:|-------:|--------:|--------:|-------:|---------:|
|2  |t_tx_OP_y_R | 1.00000| 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |t_tx_OP_y   | 2.77565| 2.73051| 2.332418| 2.708395| 2.69344| 0.6850717|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741891 93.1    2637877 140.9  2637877 140.9
Vcells 1734874 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.490943| 0.494864| 0.5743301| 0.4996265| 0.5107145| 2.301564|
|1  |t_tx_OP_y   | 1.405553| 1.408432| 1.4482160| 1.4145205| 1.4494480| 3.220870|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.862966| 2.846098| 2.521574| 2.831156| 2.838079| 1.399427|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741903 93.1    2637877 140.9  2637877 140.9
Vcells 1734882 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.593405| 0.602861| 0.6909868| 0.614587| 0.638042| 2.377948|
|1  |t_tx_OP_y   | 1.394448| 1.412205| 1.4772495| 1.441075| 1.502335| 3.159001|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.349909| 2.342504| 2.137884| 2.344787| 2.354602| 1.328457|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741915 93.1    2637877 140.9  2637877 140.9
Vcells 1734890 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.868216| 0.874212| 1.006257| 0.882831| 0.9023215| 2.621405|
|1  |t_tx_OP_y   | 0.997701| 1.003680| 1.085399| 1.030525| 1.0470910| 2.793308|


|   |expr        |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.149139| 1.148096| 1.07865| 1.167296| 1.160441| 1.065577|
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
Ncells 1741927 93.1    2637877 140.9  2637877 140.9
Vcells 1735348 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.517090| 0.524299| 0.6079188| 0.5353875| 0.544070| 2.260991|
|1  |t_tx_OP_y   | 1.400505| 1.410840| 1.4695738| 1.4420635| 1.471917| 3.080696|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.708436| 2.690908| 2.417385| 2.693495| 2.705383| 1.362542|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741939 93.1    2637877 140.9  2637877 140.9
Vcells 1736128 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.491828| 0.494890| 0.5777078| 0.4982925| 0.512937| 2.350571|
|1  |t_tx_OP_y   | 1.399976| 1.402412| 1.4413764| 1.4083700| 1.439664| 3.215083|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.846475| 2.833785| 2.494992| 2.826392| 2.806708| 1.367788|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741951 93.1    2637877 140.9  2637877 140.9
Vcells 1736136 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.592046| 0.598869| 0.7135234| 0.6153935| 0.6563945| 2.442911|
|1  |t_tx_OP_y   | 1.387880| 1.398311| 1.4534886| 1.4320790| 1.4911540| 1.759600|


|   |expr        |     min|      lq|     mean|   median|       uq|       max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.34421| 2.33492| 2.037058| 2.327095| 2.271734| 0.7202882|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,integer,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741963 93.1    2637877 140.9  2637877 140.9
Vcells 1736144 13.3    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on integer+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.887332| 0.8948090| 1.053132| 0.903972| 0.923293| 2.713447|
|1  |t_tx_OP_y   | 0.994172| 0.9975615| 1.069536| 1.004763| 1.038034| 2.764122|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.120406| 1.114832| 1.015576| 1.111498| 1.124273| 1.018676|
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
Ncells 1741975 93.1    2637877 140.9  2637877 140.9
Vcells 1850718 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008392| 0.0090115| 0.0108316| 0.0107710| 0.0114515| 0.038382|
|1  |t_tx_OP_y   | 0.015503| 0.0165890| 0.0184024| 0.0175025| 0.0184180| 0.059160|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.847355| 1.84087| 1.698955| 1.624965| 1.608348| 1.541348|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741987 93.1    2637877 140.9  2637877 140.9
Vcells 1851678 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.009089| 0.009999| 0.0116848| 0.0120665| 0.012493| 0.037304|
|1  |t_tx_OP_y   | 0.017132| 0.018140| 0.0198347| 0.0195900| 0.020076| 0.066032|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |t_tx_OP_y   | 1.884916| 1.814181| 1.697483| 1.623503| 1.60698| 1.770105|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1741999 93.1    2637877 140.9  2637877 140.9
Vcells 1851686 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008393| 0.0088865| 0.0103718| 0.0094315| 0.0114925| 0.034823|
|1  |t_tx_OP_y   | 0.015774| 0.0165055| 0.0180196| 0.0170585| 0.0184440| 0.063033|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.879423| 1.857368| 1.737372| 1.808673| 1.604873| 1.810097|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742011 93.1    2637877 140.9  2637877 140.9
Vcells 1851694 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.008589| 0.0094835| 0.0110721| 0.0100395| 0.0120315| 0.036344|
|1  |t_tx_OP_y   | 0.015946| 0.0168675| 0.0184820| 0.0179865| 0.0190495| 0.063687|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.856561| 1.778615| 1.669248| 1.791573| 1.583302| 1.752339|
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
Ncells 1742023 93.1    2637877 140.9  2637877 140.9
Vcells 1851786 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.048631| 0.0501100| 0.0706363| 0.0512740| 0.052954| 1.877289|
|1  |t_tx_OP_y   | 0.104442| 0.1061635| 0.1085028| 0.1068945| 0.108115| 0.173318|


|   |expr        |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.147642| 2.118609| 1.536076| 2.08477| 2.041678| 0.0923236|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742035 93.1    2637877 140.9  2637877 140.9
Vcells 1851794 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.048109| 0.0497385| 0.0524754| 0.0510125| 0.0526615| 0.097471|
|1  |t_tx_OP_y   | 0.104612| 0.1054075| 0.1263613| 0.1067825| 0.1091100| 1.902883|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |t_tx_OP_y   | 2.174479| 2.119234| 2.408009| 2.093262| 2.071912| 19.52256|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742047 93.1    2637877 140.9  2637877 140.9
Vcells 1852911 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|      uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|-------:|--------:|
|2  |t_tx_OP_y_R | 0.048526| 0.0497605| 0.0533931| 0.0514040| 0.05330| 0.088842|
|1  |t_tx_OP_y   | 0.104620| 0.1057210| 0.1261159| 0.1069035| 0.10881| 1.895950|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |t_tx_OP_y   | 2.155958| 2.124597| 2.362028| 2.079673| 2.041463| 21.34069|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742059 93.1    2637877 140.9  2637877 140.9
Vcells 1852919 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.074256| 0.075087| 0.0776925| 0.0763160| 0.0772255| 0.113709|
|1  |t_tx_OP_y   | 0.111576| 0.112932| 0.1322219| 0.1140965| 0.1150555| 1.818664|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |t_tx_OP_y   | 1.502586| 1.504015| 1.701862| 1.495054| 1.489864| 15.99402|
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
Ncells 1742071 93.1    2637877 140.9  2637877 140.9
Vcells 1853827 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.049186| 0.0516510| 0.0724137| 0.052975| 0.0545765| 1.896460|
|1  |t_tx_OP_y   | 0.104394| 0.1056085| 0.1086245| 0.107493| 0.1090900| 0.148167|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.122433| 2.044656| 1.500055| 2.029127| 1.998846| 0.0781282|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742083 93.1    2637877 140.9  2637877 140.9
Vcells 1853835 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.050034| 0.0526815| 0.0548773| 0.053813| 0.0561385| 0.085554|
|1  |t_tx_OP_y   | 0.107001| 0.1082350| 0.1300284| 0.109116| 0.1145815| 1.979583|


|   |expr        |      min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|-------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.0000|
|1  |t_tx_OP_y   | 2.138566| 2.054516| 2.369439| 2.027689| 2.04105| 23.1384|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742095 93.1    2637877 140.9  2637877 140.9
Vcells 1853843 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.049323| 0.0511030| 0.0717617| 0.0524085| 0.0549495| 1.835098|
|1  |t_tx_OP_y   | 0.104128| 0.1054315| 0.1086349| 0.1063660| 0.1078465| 0.149203|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.111145| 2.063118| 1.513828| 2.029556| 1.962648| 0.0813052|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742107 93.1    2637877 140.9  2637877 140.9
Vcells 1853851 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.074626| 0.076603| 0.0787741| 0.0780235| 0.0794645| 0.110478|
|1  |t_tx_OP_y   | 0.110915| 0.112087| 0.1323603| 0.1127715| 0.1137900| 1.917999|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|1  |t_tx_OP_y   | 1.486278| 1.463219| 1.680251| 1.445353| 1.43196| 17.36091|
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
Ncells 1742119 93.1    2637877 140.9  2637877 140.9
Vcells 1854207 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.050526| 0.0519645| 0.0724706| 0.052921| 0.0544655| 1.853252|
|1  |t_tx_OP_y   | 0.104839| 0.1063525| 0.1110074| 0.107609| 0.1098860| 0.282866|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.074952| 2.046638| 1.531757| 2.033389| 2.017534| 0.1526322|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742131 93.1    2637877 140.9  2637877 140.9
Vcells 1854215 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.050491| 0.051623| 0.0727848| 0.0525545| 0.0543435| 1.959855|
|1  |t_tx_OP_y   | 0.099489| 0.100665| 0.1048040| 0.1016950| 0.1056530| 0.167596|


|   |expr        |     min|       lq|     mean|   median|      uq|       max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|---------:|
|2  |t_tx_OP_y_R | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |t_tx_OP_y   | 1.97043| 1.950003| 1.439915| 1.935039| 1.94417| 0.0855145|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742143 93.1    2637877 140.9  2637877 140.9
Vcells 1854223 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.050214| 0.0518025| 0.0716635| 0.0525655| 0.0540275| 1.860862|
|1  |t_tx_OP_y   | 0.100011| 0.1014560| 0.1047132| 0.1027495| 0.1041190| 0.170888|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 1.991696| 1.958516| 1.461178| 1.954695| 1.927148| 0.0918327|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742155 93.1    2637877 140.9  2637877 140.9
Vcells 1854231 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.076109| 0.077562| 0.0971360| 0.0783350| 0.079628| 1.868071|
|1  |t_tx_OP_y   | 0.108108| 0.112080| 0.1146019| 0.1133985| 0.115080| 0.161203|


|   |expr        |      min|       lq|     mean|  median|      uq|       max|
|:--|:-----------|--------:|--------:|--------:|-------:|-------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.0000000|
|1  |t_tx_OP_y   | 1.420437| 1.445037| 1.179809| 1.44761| 1.44522| 0.0862938|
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
Ncells 1742167 93.1    2637877 140.9  2637877 140.9
Vcells 1854323 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|     max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|-------:|
|2  |t_tx_OP_y_R | 0.419499| 0.4318195| 0.7147305| 0.4443140| 0.4833885| 2.75569|
|1  |t_tx_OP_y   | 0.890616| 0.8998165| 0.9625401| 0.9197355| 0.9529125| 2.68237|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |t_tx_OP_y   | 2.123047| 2.083779| 1.346718| 2.070012| 1.971318| 0.9733932|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742179 93.1    2637877 140.9  2637877 140.9
Vcells 1854331 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.423920| 0.4397055| 0.7072201| 0.4571435| 0.497868| 2.471686|
|1  |t_tx_OP_y   | 0.888134| 0.9164140| 0.9990895| 0.9453480| 0.982557| 2.605729|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.095051| 2.084154| 1.412699| 2.067946| 1.973529| 1.054231|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742191 93.1    2637877 140.9  2637877 140.9
Vcells 1854339 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |t_tx_OP_y_R | 0.421879| 0.4324335| 0.6187132| 0.4422185| 0.4554745|   2.221375|
|1  |t_tx_OP_y   | 0.890612| 0.8964315| 2.1271006| 0.9189960| 0.9411110| 116.487685|


|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |t_tx_OP_y   | 2.11106| 2.072993| 3.437943| 2.078149| 2.066221| 52.43945|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742203 93.1    2637877 140.9  2637877 140.9
Vcells 1854347 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.671954| 0.6815000| 0.9097085| 0.694967| 0.7236225| 2.606179|
|1  |t_tx_OP_y   | 0.954204| 0.9626085| 1.0219187| 0.984336| 1.0028065| 2.647361|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.420044| 1.412485| 1.123347| 1.416378| 1.385814| 1.015802|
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
Ncells 1742215 93.1    2637877 140.9  2637877 140.9
Vcells 1856855 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.417694| 0.427552| 0.6533409| 0.441724| 0.4676265| 2.298340|
|1  |t_tx_OP_y   | 0.884565| 0.894283| 0.9868316| 0.913886| 0.9346545| 2.638004|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |t_tx_OP_y   | 2.117735| 2.091636| 1.510439| 2.068907| 1.99872| 1.147787|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742227 93.1    2637877 140.9  2637877 140.9
Vcells 1856863 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |t_tx_OP_y_R | 0.416267| 0.4301950| 0.6683566| 0.4441815| 0.481280| 2.450089|
|1  |t_tx_OP_y   | 0.883577| 0.8964015| 1.0060093| 0.9246770| 0.995573| 2.753134|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.122621| 2.08371| 1.505198| 2.081755| 2.068594| 1.123687|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742239 93.1    2637877 140.9  2637877 140.9
Vcells 1856871 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.418897| 0.4280300| 0.6514705| 0.4400735| 0.4537825| 2.302894|
|1  |t_tx_OP_y   | 0.884336| 0.8892545| 0.9483759| 0.9125760| 0.9293145| 2.669162|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 2.111106| 2.077552| 1.455747| 2.07369| 2.047929| 1.159047|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y = t_tx_OP_y(x, y, OP = OP, na.rm = FALSE), t_tx_OP_y_R = t_tx_OP_y_R(x, 
+     y, OP = OP, na.rm = FALSE), unit = "ms")
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1742251 93.1    2637877 140.9  2637877 140.9
Vcells 1856879 14.2    5345728  40.8 86222577 657.9
```

_Table: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |t_tx_OP_y_R | 0.668420| 0.6820355| 0.9041952| 0.6931205| 0.7168905| 2.477012|
|1  |t_tx_OP_y   | 0.946588| 0.9529505| 1.0129594| 0.9778100| 0.9927405| 2.700309|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |t_tx_OP_y_R | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |t_tx_OP_y   | 1.416157| 1.397215| 1.120288| 1.410736| 1.384787| 1.090148|
_Figure: Benchmarking of t_tx_OP_y() and t_tx_OP_y_R() on double+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y,double,1000x100,div,benchmark.png)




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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 29.52 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:41:18 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



