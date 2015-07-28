





[matrixStats]: Benchmark report

---------------------------------------



# t_tx_OP_y() benchmarks on subsetted computation

This report benchmark the performance of t_tx_OP_y() on subsetted computation.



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


```r
> x <- data[["10x10"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014688| 0.0155120| 0.0164484| 0.0159100| 0.0162190| 0.067396|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015578| 0.0163000| 0.0167196| 0.0165715| 0.0169250| 0.027040|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017145| 0.0178675| 0.0183003| 0.0182550| 0.0185675| 0.022214|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.060594| 1.050799| 1.016488| 1.041578| 1.043529| 0.4012108|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.167279| 1.151850| 1.112591| 1.147392| 1.144799| 0.3296041|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.015666| 0.0160830| 0.0164202| 0.0163405| 0.0166400| 0.018324|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.016073| 0.0168330| 0.0172393| 0.0170435| 0.0174205| 0.024436|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017967| 0.0185485| 0.0193360| 0.0188705| 0.0191380| 0.065882|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.025980| 1.046633| 1.049883| 1.043022| 1.046905| 1.333552|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.146879| 1.153299| 1.177577| 1.154830| 1.150120| 3.595394|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.015301| 0.0160750| 0.0164770| 0.0164335| 0.016769| 0.020634|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.016070| 0.0167490| 0.0176225| 0.0170165| 0.017256| 0.073983|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017580| 0.0184525| 0.0188575| 0.0187090| 0.019064| 0.025836|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.050258| 1.041929| 1.069517| 1.035476| 1.029042| 3.585490|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.148945| 1.147900| 1.144470| 1.138467| 1.136860| 1.252108|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014696| 0.0154290| 0.0158072| 0.0157855| 0.0161330| 0.017741|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015540| 0.0162725| 0.0165974| 0.0164940| 0.0168030| 0.021687|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017160| 0.0179095| 0.0186869| 0.0181700| 0.0184255| 0.064868|


|   |expr                                  |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.057431| 1.054670| 1.049988| 1.044883| 1.04153| 1.222423|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.167665| 1.160769| 1.182181| 1.151056| 1.14210| 3.656389|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x10,div,benchmark.png)


### 100x100 vector


```r
> x <- data[["100x100"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.083430| 0.0846200| 0.0862160| 0.0855285| 0.087279| 0.099273|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.090438| 0.0912490| 0.0924573| 0.0918205| 0.093717| 0.100087|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101618| 0.1022865| 0.1050149| 0.1030520| 0.106931| 0.153750|


|   |expr                                  |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.083999| 1.078339| 1.072392| 1.073566| 1.073763| 1.00820|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.218003| 1.208775| 1.218044| 1.204885| 1.225163| 1.54876|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082974| 0.0840560| 0.0850425| 0.084560| 0.0850290| 0.129929|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.090151| 0.0909365| 0.0913530| 0.091196| 0.0915995| 0.094882|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101126| 0.1019715| 0.1025528| 0.102375| 0.1027125| 0.113885|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086497| 1.081856| 1.074204| 1.078477| 1.077274| 0.7302604|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.218767| 1.213138| 1.205900| 1.210679| 1.207970| 0.8765172|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082888| 0.083926| 0.0847254| 0.0843710| 0.0847890| 0.103094|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.090056| 0.090862| 0.0920960| 0.0913685| 0.0917540| 0.146205|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.100865| 0.101602| 0.1024348| 0.1019695| 0.1023745| 0.117631|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086478| 1.082644| 1.086993| 1.082937| 1.082145| 1.418172|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.216883| 1.210614| 1.209020| 1.208585| 1.207403| 1.141007|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.065091| 0.0663370| 0.0669620| 0.0668475| 0.0672100| 0.078056|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.072537| 0.0733725| 0.0744031| 0.0737535| 0.0742525| 0.126910|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.083418| 0.0846505| 0.0853766| 0.0850845| 0.0856085| 0.098448|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.114394| 1.106057| 1.111123| 1.103310| 1.104783| 1.625884|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.281560| 1.276068| 1.275000| 1.272815| 1.273746| 1.261248|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x100,div,benchmark.png)


### 1000x10 vector


```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.092564| 0.0936350| 0.0946017| 0.0940265| 0.0946105| 0.140506|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.102054| 0.1030490| 0.1037473| 0.1033820| 0.1038530| 0.115738|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.120661| 0.1214985| 0.1220386| 0.1217780| 0.1222940| 0.126174|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.102524| 1.100539| 1.096674| 1.099498| 1.097690| 0.8237228|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.303541| 1.297576| 1.290025| 1.295146| 1.292605| 0.8979972|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.084785| 0.0857985| 0.0863455| 0.0861095| 0.0865430| 0.095687|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.093455| 0.0943795| 0.0957370| 0.0948570| 0.0952100| 0.151186|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.110711| 0.1115780| 0.1121120| 0.1118845| 0.1123905| 0.115668|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.102259| 1.100013| 1.108766| 1.101586| 1.100147| 1.580006|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.305785| 1.300466| 1.298411| 1.299328| 1.298667| 1.208816|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082388| 0.0832095| 0.0844122| 0.083539| 0.0839870| 0.128215|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.090718| 0.0918055| 0.0923628| 0.092188| 0.0925620| 0.104960|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.107129| 0.1080970| 0.1085323| 0.108449| 0.1087885| 0.113373|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.101107| 1.103306| 1.094188| 1.103533| 1.102099| 0.8186250|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.300299| 1.299095| 1.285742| 1.298184| 1.295302| 0.8842413|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.063445| 0.0644230| 0.0650062| 0.064905| 0.0654125| 0.069182|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.072531| 0.0738160| 0.0754276| 0.074391| 0.0749290| 0.128087|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.088401| 0.0895625| 0.0901415| 0.089927| 0.0903690| 0.099839|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.143211| 1.145802| 1.160314| 1.146152| 1.145484| 1.851450|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.393349| 1.390225| 1.386661| 1.385517| 1.381525| 1.443135|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x10,div,benchmark.png)


### 10x1000 vector


```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.084060| 0.085069| 0.0860047| 0.0855205| 0.0859120| 0.131754|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.092986| 0.093821| 0.0946362| 0.0941735| 0.0945885| 0.114704|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101515| 0.102054| 0.1027250| 0.1023790| 0.1028510| 0.114967|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.106186| 1.102881| 1.100361| 1.101180| 1.100993| 0.8705922|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.207649| 1.199661| 1.194411| 1.197128| 1.197167| 0.8725883|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.084391| 0.0851735| 0.0874015| 0.0859695| 0.088013| 0.123354|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.093156| 0.0939530| 0.0971435| 0.0946350| 0.097354| 0.135452|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101691| 0.1023205| 0.1050810| 0.1028840| 0.105637| 0.155042|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.103862| 1.103078| 1.111462| 1.100797| 1.106132| 1.098075|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.204998| 1.201318| 1.202278| 1.196750| 1.200243| 1.256887|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.083721| 0.0850900| 0.0884407| 0.0857040| 0.0886655| 0.146543|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.092813| 0.0938965| 0.0980706| 0.0946650| 0.1023900| 0.155291|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101038| 0.1019625| 0.1052194| 0.1025235| 0.1052995| 0.131610|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.108599| 1.103496| 1.108886| 1.104558| 1.154790| 1.0596958|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.206842| 1.198290| 1.189718| 1.196251| 1.187604| 0.8980982|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.064008| 0.0673200| 0.0691725| 0.0676740| 0.0684405| 0.112019|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.073769| 0.0768035| 0.0781224| 0.0772075| 0.0781255| 0.101537|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.081153| 0.0847975| 0.0866388| 0.0853335| 0.0860800| 0.122498|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.152497| 1.140872| 1.129385| 1.140874| 1.141510| 0.9064266|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.267857| 1.259618| 1.252503| 1.260950| 1.257735| 1.0935466|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,10x1000,div,benchmark.png)


### 100x1000 vector


```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.696826| 0.6978620| 0.7192211| 0.6983125| 0.6993105| 2.553023|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.756970| 0.7586250| 0.7656565| 0.7590475| 0.7612835| 0.917019|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.869161| 0.8706665| 0.8934231| 0.8715955| 0.8734590| 2.694419|


|   |expr                                  |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086311| 1.08707| 1.064563| 1.086974| 1.088620| 0.3591895|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.247314| 1.24762| 1.242209| 1.248145| 1.249029| 1.0553838|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.696732| 0.6977620| 0.7242569| 0.698467| 0.700671| 2.509757|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.757235| 0.7580895| 0.7691796| 0.758741| 0.761563| 0.896746|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.869273| 0.8708055| 0.8961997| 0.871623| 0.874291| 2.699881|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086838| 1.086459| 1.062026| 1.086295| 1.086905| 0.3573039|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.247643| 1.247998| 1.237406| 1.247909| 1.247791| 1.0757539|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.693398| 0.6946065| 0.7110988| 0.6952255| 0.7073580| 0.905627|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.757064| 0.7583150| 0.7961620| 0.7591745| 0.7710710| 2.616813|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.865987| 0.8675805| 0.9172053| 0.8701860| 0.9143255| 2.924745|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.091817| 1.091719| 1.119622| 1.091983| 1.090072| 2.889504|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.248903| 1.249024| 1.289842| 1.251660| 1.292592| 3.229525|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.496437| 0.511235| 0.5499629| 0.5423600| 0.5431745| 2.431969|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.558868| 0.576135| 0.6167274| 0.6098850| 0.6114755| 2.514161|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.669827| 0.689654| 0.7519681| 0.7304025| 0.7315835| 2.608173|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.125758| 1.126947| 1.121398| 1.124502| 1.125744| 1.033797|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.349269| 1.348996| 1.367307| 1.346712| 1.346866| 1.072453|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,100x1000,div,benchmark.png)


### 1000x100 vector


```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.711862| 0.7127460| 0.7244173| 0.713495| 0.7163945| 0.790796|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.773701| 0.7750570| 0.8104178| 0.775898| 0.8008120| 2.639663|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.875376| 0.8784205| 0.9171615| 0.880755| 0.9286020| 2.725819|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086869| 1.087424| 1.118717| 1.087461| 1.117837| 3.337982|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.229699| 1.232445| 1.266068| 1.234423| 1.296216| 3.446931|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.691877| 0.6927285| 0.6949033| 0.6932405| 0.6951130| 0.737024|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.751582| 0.7525625| 0.7728602| 0.7530520| 0.7539660| 2.587441|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.851272| 0.8522435| 0.8751004| 0.8548620| 0.8567585| 2.731917|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.086294| 1.086374| 1.112184| 1.086278| 1.084667| 3.510660|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.230381| 1.230271| 1.259313| 1.233139| 1.232546| 3.706687|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.688324| 0.6891795| 0.7347912| 0.7018110| 0.7508900| 2.647292|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.752436| 0.7536470| 0.7801202| 0.7738805| 0.8070175| 0.851668|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.847116| 0.8503750| 0.8945496| 0.8536900| 0.9242570| 2.728593|


|   |expr                                  |      min|       lq|    mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.093142| 1.093542| 1.06169| 1.102691| 1.074748| 0.3217129|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.230694| 1.233895| 1.21742| 1.216410| 1.230882| 1.0307110|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.496757| 0.4979345| 0.5417196| 0.502227| 0.5451995| 2.466535|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.563657| 0.5691790| 0.6142210| 0.580703| 0.6345835| 2.408204|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.656296| 0.6614080| 0.7375006| 0.696182| 0.7392955| 2.636802|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.134673| 1.143080| 1.133835| 1.156256| 1.163947| 0.976351|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.321161| 1.328303| 1.361406| 1.386190| 1.356009| 1.069031|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on integer+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,integer,1000x100,div,benchmark.png)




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


```r
> x <- data[["10x10"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014679| 0.0154640| 0.0162684| 0.0157040| 0.0161390| 0.061281|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015564| 0.0162695| 0.0166930| 0.0165135| 0.0168185| 0.028346|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017347| 0.0178070| 0.0182067| 0.0181800| 0.0184305| 0.022572|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.060290| 1.052089| 1.026099| 1.051547| 1.042103| 0.4625577|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.181756| 1.151513| 1.119149| 1.157667| 1.141985| 0.3683360|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.015323| 0.0160225| 0.0166952| 0.0165685| 0.0172800| 0.019553|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015931| 0.0167930| 0.0176742| 0.0174135| 0.0180825| 0.030697|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017736| 0.0185790| 0.0200180| 0.0193175| 0.0198535| 0.090822|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.039679| 1.048089| 1.058640| 1.051000| 1.046441| 1.569938|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.157476| 1.159557| 1.199028| 1.165917| 1.148929| 4.644914|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.015244| 0.015849| 0.0161802| 0.0161340| 0.0164335| 0.018093|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015909| 0.016595| 0.0173686| 0.0168450| 0.0171830| 0.063490|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017748| 0.018414| 0.0188182| 0.0186555| 0.0190080| 0.024303|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.043624| 1.047069| 1.073449| 1.044068| 1.045608| 3.509092|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.164261| 1.161840| 1.163042| 1.156285| 1.156662| 1.343227|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014556| 0.0155970| 0.0159474| 0.015844| 0.0161085| 0.024445|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015434| 0.0162225| 0.0167089| 0.016575| 0.0167675| 0.029428|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017318| 0.0179360| 0.0188250| 0.018288| 0.0185845| 0.065859|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.060319| 1.040104| 1.047748| 1.046137| 1.040910| 1.203845|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.189750| 1.149965| 1.180438| 1.154254| 1.153708| 2.694171|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x10,div,benchmark.png)


### 100x100 vector


```r
> x <- data[["100x100"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058038| 0.0591205| 0.0597388| 0.0596275| 0.0601045| 0.065190|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.065952| 0.0670520| 0.0675981| 0.0674910| 0.0679675| 0.072553|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.076436| 0.0776195| 0.0786256| 0.0780185| 0.0784775| 0.134009|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.136359| 1.134158| 1.131560| 1.131877| 1.130822| 1.112947|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.316999| 1.312903| 1.316156| 1.308431| 1.305684| 2.055668|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058400| 0.0594325| 0.0603390| 0.0599730| 0.0603570| 0.104530|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.065629| 0.0671200| 0.0676432| 0.0674415| 0.0678965| 0.072260|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.076916| 0.0778180| 0.0785327| 0.0783210| 0.0786770| 0.095059|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.123784| 1.129348| 1.121052| 1.124531| 1.124915| 0.6912848|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.317055| 1.309351| 1.301524| 1.305938| 1.303527| 0.9093944|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.063685| 0.0651875| 0.0663377| 0.0664635| 0.0675665| 0.068624|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.073651| 0.0749295| 0.0769709| 0.0763825| 0.0776270| 0.135371|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.083919| 0.0850220| 0.0869100| 0.0873625| 0.0881645| 0.093134|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.156489| 1.149446| 1.160288| 1.149240| 1.148898| 1.972648|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.317720| 1.304269| 1.310115| 1.314443| 1.304855| 1.357164|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.061167| 0.0628455| 0.0643095| 0.0632990| 0.0636635| 0.103821|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.068036| 0.0689725| 0.0704936| 0.0695140| 0.0698560| 0.126297|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.080437| 0.0812130| 0.0825754| 0.0815665| 0.0820875| 0.130821|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.112299| 1.097493| 1.096163| 1.098185| 1.097269| 1.216488|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.315039| 1.292264| 1.284033| 1.288591| 1.289397| 1.260063|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x100,div,benchmark.png)


### 1000x10 vector


```r
> x <- data[["1000x10"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058747| 0.0599205| 0.0609075| 0.0602915| 0.0606015| 0.105537|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067776| 0.0687675| 0.0693850| 0.0691895| 0.0695070| 0.084770|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.084994| 0.0857970| 0.0863270| 0.0862630| 0.0866180| 0.090827|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.153693| 1.147646| 1.139186| 1.147583| 1.146952| 0.8032254|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.446780| 1.431847| 1.417346| 1.430765| 1.429305| 0.8606176|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x10,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058599| 0.0597045| 0.0602144| 0.0601865| 0.0605505| 0.065480|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067710| 0.0686560| 0.0702174| 0.0690695| 0.0695435| 0.126537|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.084708| 0.0858155| 0.0864936| 0.0863215| 0.0867835| 0.096630|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.155480| 1.149930| 1.166123| 1.147591| 1.148521| 1.932453|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.445554| 1.437337| 1.436428| 1.434234| 1.433242| 1.475718|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x10,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058567| 0.0599025| 0.0612362| 0.0604660| 0.061119| 0.104459|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069449| 0.0704935| 0.0716365| 0.0710850| 0.071687| 0.092578|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.085050| 0.0862430| 0.0873509| 0.0868055| 0.087935| 0.105735|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.185804| 1.176804| 1.169839| 1.175619| 1.172909| 0.8862616|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.452183| 1.439723| 1.426459| 1.435608| 1.438751| 1.0122153|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x10,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.061829| 0.0627930| 0.0633571| 0.0631900| 0.0636600| 0.068215|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069814| 0.0708715| 0.0718757| 0.0712075| 0.0715965| 0.128607|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.088357| 0.0890550| 0.0894783| 0.0894265| 0.0898045| 0.093678|


|   |expr                                  |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.129147| 1.128653| 1.134454| 1.126879| 1.12467| 1.885318|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.429054| 1.418231| 1.412286| 1.415200| 1.41069| 1.373276|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x10+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x10,div,benchmark.png)


### 10x1000 vector


```r
> x <- data[["10x1000"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.057402| 0.0585700| 0.0600612| 0.0598465| 0.0606965| 0.101441|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069218| 0.0701185| 0.0709672| 0.0706450| 0.0710170| 0.088287|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.077366| 0.0787815| 0.0806755| 0.0805875| 0.0812515| 0.098214|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.205847| 1.197174| 1.181582| 1.180437| 1.170035| 0.8703286|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.347793| 1.345083| 1.343222| 1.346570| 1.338652| 0.9681884|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.066460| 0.0673055| 0.0678709| 0.0679110| 0.0683490| 0.070558|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.077894| 0.0793260| 0.0798880| 0.0797175| 0.0801360| 0.087123|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.089200| 0.0899775| 0.0911438| 0.0903355| 0.0907485| 0.147943|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.172043| 1.178596| 1.177058| 1.173852| 1.172453| 1.234771|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.342161| 1.336852| 1.342900| 1.330204| 1.327722| 2.096757|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.059013| 0.0611555| 0.0621238| 0.0621430| 0.0627070| 0.072391|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.070490| 0.0724040| 0.0741935| 0.0736760| 0.0741675| 0.138412|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.079617| 0.0811130| 0.0831025| 0.0829915| 0.0834930| 0.103461|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.194483| 1.183933| 1.194283| 1.185588| 1.182763| 1.912006|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.349143| 1.326340| 1.337691| 1.335492| 1.331478| 1.429197|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.061667| 0.062980| 0.0640701| 0.0636545| 0.0641490| 0.108299|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.070983| 0.071930| 0.0724650| 0.0724510| 0.0727965| 0.077355|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.082328| 0.083557| 0.0842232| 0.0838860| 0.0842910| 0.096714|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.151069| 1.142109| 1.131026| 1.138191| 1.134803| 0.7142725|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.335041| 1.326723| 1.314547| 1.317833| 1.313988| 0.8930276|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+10x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,10x1000,div,benchmark.png)


### 100x1000 vector


```r
> x <- data[["100x1000"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.440165| 0.4410165| 0.4685888| 0.4430440| 0.4555075| 2.267675|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.510917| 0.5120280| 0.5634873| 0.5148795| 0.5306520| 2.385936|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.623922| 0.6272590| 0.6788325| 0.6314615| 0.6458300| 2.663019|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.160740| 1.161018| 1.202520| 1.162141| 1.164969| 1.052151|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.417473| 1.422303| 1.448674| 1.425279| 1.417825| 1.174339|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x1000,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.443686| 0.444414| 0.4924962| 0.4451420| 0.4505900| 2.264187|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.511550| 0.512707| 0.5502137| 0.5134775| 0.5211345| 2.408790|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.626753| 0.629460| 0.6806155| 0.6321600| 0.6391555| 2.652658|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.152955| 1.153670| 1.117194| 1.153514| 1.156560| 1.063865|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.412605| 1.416382| 1.381971| 1.420131| 1.418486| 1.171572|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x1000,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.444252| 0.4451940| 0.5043394| 0.445828| 0.4498530| 2.264356|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.526679| 0.5286285| 0.5362122| 0.529398| 0.5336055| 0.666759|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.628519| 0.6303535| 0.6768241| 0.633572| 0.6386590| 2.527159|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.185541| 1.187412| 1.063197| 1.187449| 1.186178| 0.2944586|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.414780| 1.415907| 1.342001| 1.421113| 1.419706| 1.1160608|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x1000,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.474059| 0.4768605| 0.5138120| 0.4782940| 0.5191055| 2.328202|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.529170| 0.5304335| 0.6102774| 0.5327980| 0.5794385| 2.610856|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.659189| 0.6643490| 0.7114002| 0.6704625| 0.7231445| 2.547821|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.116254| 1.112345| 1.187744| 1.113955| 1.116225| 1.121404|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.390521| 1.393173| 1.384553| 1.401779| 1.393059| 1.094330|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+100x1000+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,100x1000,div,benchmark.png)


### 1000x100 vector


```r
> x <- data[["1000x100"]]
> y <- x[, 1L]
> xrows <- sample.int(nrow(x), size = nrow(x) * 0.7)
> xcols <- sample.int(ncol(x), size = ncol(x) * 0.7)
> x_S <- x[xrows, xcols]
> yidxs <- xrows
> y_S <- y[yidxs]
```

```r
> OP
[1] "+"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+add data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |t_tx_OP_y_x_y_S                       | 0.442531| 0.4438785| 0.4657313| 0.4443640| 0.4459675|   2.278112|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.508268| 0.5103060| 0.5349252| 0.5112305| 0.5129990|   2.377428|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.631130| 0.6330065| 1.8847898| 0.6359770| 0.6386690| 121.358927|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.148548| 1.149652| 1.148570| 1.150477| 1.150306|  1.043596|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.426183| 1.426081| 4.046947| 1.431207| 1.432098| 53.271712|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+add data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x100,add,benchmark.png)

```r
> OP
[1] "-"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+sub data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.442908| 0.4437920| 0.4488450| 0.4444015| 0.4467790| 0.499826|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.508977| 0.5105750| 0.5757417| 0.5113995| 0.5213275| 2.566039|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.631552| 0.6335175| 0.6800308| 0.6367925| 0.6433245| 2.525940|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.149171| 1.150483| 1.282718| 1.150760| 1.166858| 5.133865|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.425921| 1.427510| 1.515068| 1.432922| 1.439917| 5.053639|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+sub data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x100,sub,benchmark.png)

```r
> OP
[1] "*"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+mul data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.444585| 0.4451775| 0.4560935| 0.4457985| 0.4510630| 0.573431|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.526427| 0.5278055| 0.5838983| 0.5287060| 0.5432525| 2.640877|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.633110| 0.6371550| 0.7153710| 0.6397900| 0.6739540| 2.535230|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.184086| 1.185607| 1.280216| 1.185975| 1.204383| 4.605396|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.424047| 1.431238| 1.568474| 1.435155| 1.494146| 4.421160|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+mul data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x100,mul,benchmark.png)

```r
> OP
[1] "/"
> stats <- microbenchmark(t_tx_OP_y_x_y_S = t_tx_OP_y(x_S, y_S, OP = OP, na.rm = FALSE), `t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)` = t_tx_OP_y(x, 
+     y, OP = OP, xrows = xrows, xcols = xcols, yidxs = yidxs, na.rm = FALSE), `t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)` = t_tx_OP_y(x[xrows, 
+     xcols], y[yidxs], OP = OP, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+div data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.475015| 0.4763125| 0.4828715| 0.4770990| 0.4858280| 0.534639|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.528367| 0.5295530| 0.5565028| 0.5302320| 0.5353825| 2.405268|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.664081| 0.6660375| 0.7482457| 0.6689075| 0.6718410| 2.553822|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.112316| 1.111776| 1.152486| 1.111367| 1.102000| 4.498864|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.398021| 1.398320| 1.549575| 1.402031| 1.382878| 4.776722|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x100,div,benchmark.png)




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
Total processing time was 23.49 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('t_tx_OP_y_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-28 00:12:52 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



