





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
|1  |t_tx_OP_y_x_y_S                       | 0.014807| 0.0156035| 0.0166759| 0.0158975| 0.0161765| 0.064301|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015561| 0.0162125| 0.0169632| 0.0165620| 0.0168690| 0.036710|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017315| 0.0180165| 0.0183883| 0.0182745| 0.0186855| 0.022873|


|   |expr                                  |      min|       lq|    mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.050922| 1.039030| 1.01723| 1.041799| 1.042809| 0.5709087|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.169379| 1.154645| 1.10269| 1.149520| 1.155102| 0.3557176|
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
|1  |t_tx_OP_y_x_y_S                       | 0.015107| 0.0157145| 0.0161266| 0.0160235| 0.0163540| 0.024508|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015601| 0.0163580| 0.0168362| 0.0166765| 0.0169295| 0.030410|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017623| 0.0182050| 0.0189848| 0.0184720| 0.0187575| 0.065680|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.032700| 1.040949| 1.044006| 1.040753| 1.035190| 1.240819|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.166545| 1.158484| 1.177237| 1.152807| 1.146967| 2.679941|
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



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.015045| 0.0157305| 0.0166167| 0.016169| 0.0165695| 0.033103|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015713| 0.0165485| 0.0180452| 0.016862| 0.0172035| 0.070399|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017393| 0.0182105| 0.0186429| 0.018519| 0.0187750| 0.026966|


|   |expr                                  |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.044400| 1.052001| 1.085973| 1.04286| 1.038263| 2.1266653|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.156065| 1.157655| 1.121942| 1.14534| 1.133106| 0.8146089|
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
|1  |t_tx_OP_y_x_y_S                       | 0.014605| 0.0153850| 0.0157206| 0.0156380| 0.0159560| 0.021770|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015393| 0.0161715| 0.0165675| 0.0164095| 0.0167990| 0.022233|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017112| 0.0178705| 0.0187284| 0.0180910| 0.0184705| 0.066846|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.053954| 1.051121| 1.053874| 1.049335| 1.052833| 1.021268|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.171653| 1.161553| 1.191331| 1.156861| 1.157590| 3.070556|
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



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.088570| 0.0918825| 0.0931851| 0.092465| 0.0945415| 0.113770|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.095936| 0.0987915| 0.0997939| 0.099235| 0.1010590| 0.108747|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.107993| 0.1115115| 0.1142783| 0.112636| 0.1161165| 0.162844|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.083166| 1.075194| 1.070921| 1.073217| 1.068938| 0.9558495|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.219296| 1.213631| 1.226358| 1.218147| 1.228207| 1.4313439|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.083452| 0.0843180| 0.0860659| 0.0849100| 0.0867825| 0.129146|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.089989| 0.0907545| 0.0927458| 0.0912110| 0.0932970| 0.147731|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101593| 0.1023175| 0.1045657| 0.1026875| 0.1048780| 0.157893|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.078332| 1.076336| 1.077615| 1.074208| 1.075067| 1.143907|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.217382| 1.213472| 1.214949| 1.209369| 1.208516| 1.222593|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082869| 0.0837675| 0.0853599| 0.0844435| 0.0862960| 0.112203|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.089869| 0.0909085| 0.0928512| 0.0914920| 0.0932305| 0.147322|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.100936| 0.1019205| 0.1042157| 0.1024115| 0.1046610| 0.158867|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.084471| 1.085248| 1.087761| 1.083470| 1.080357| 1.312995|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.218019| 1.216707| 1.220897| 1.212781| 1.212814| 1.415889|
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
|1  |t_tx_OP_y_x_y_S                       | 0.063402| 0.0645625| 0.0661471| 0.0651055| 0.0665010| 0.088856|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.070507| 0.0716025| 0.0740255| 0.0719555| 0.0739995| 0.128880|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.081426| 0.0826445| 0.0850712| 0.0831145| 0.0851535| 0.113188|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.112063| 1.109042| 1.119104| 1.105214| 1.112758| 1.450437|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.284281| 1.280070| 1.286090| 1.276613| 1.280485| 1.273836|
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
|1  |t_tx_OP_y_x_y_S                       | 0.082986| 0.0839425| 0.0857199| 0.0843370| 0.0858860| 0.131819|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.091028| 0.0917150| 0.0935707| 0.0923050| 0.0937605| 0.139378|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.107829| 0.1087095| 0.1103686| 0.1092105| 0.1106795| 0.133966|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.096908| 1.092593| 1.091587| 1.094478| 1.091686| 1.057344|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.299364| 1.295047| 1.287550| 1.294930| 1.288679| 1.016288|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082570| 0.083812| 0.0848909| 0.0843035| 0.0848255| 0.094413|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.090972| 0.091728| 0.0932339| 0.0920860| 0.0930100| 0.151435|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.107779| 0.108783| 0.1110783| 0.1094805| 0.1114575| 0.166166|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.101756| 1.094450| 1.098278| 1.092315| 1.096486| 1.603963|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.305305| 1.297941| 1.308482| 1.298647| 1.313962| 1.759991|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.082346| 0.0831870| 0.0846688| 0.0837190| 0.0847085| 0.129500|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.091031| 0.0919095| 0.0941237| 0.0925235| 0.0944880| 0.139532|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.107562| 0.1081925| 0.1100675| 0.1089030| 0.1108865| 0.148362|


|   |expr                                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.10547| 1.104854| 1.111669| 1.105167| 1.115449| 1.077467|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.30622| 1.300594| 1.299976| 1.300816| 1.309036| 1.145652|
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
|1  |t_tx_OP_y_x_y_S                       | 0.062986| 0.0643480| 0.0656537| 0.064863| 0.0653250| 0.111613|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.072230| 0.0729920| 0.0747584| 0.073426| 0.0745655| 0.128511|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.088501| 0.0895055| 0.0905518| 0.090042| 0.0914765| 0.098151|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.146763| 1.134332| 1.138677| 1.132017| 1.141454| 1.1513981|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.405090| 1.390960| 1.379234| 1.388187| 1.400329| 0.8793868|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.088540| 0.0916650| 0.0951355| 0.0931945| 0.0942265| 0.140954|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.093694| 0.0943825| 0.0980508| 0.0950585| 0.0976715| 0.132943|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.106194| 0.1087125| 0.1118182| 0.1101150| 0.1129530| 0.138419|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.058211| 1.029646| 1.030644| 1.020001| 1.036561| 0.9431659|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.199390| 1.185976| 1.175358| 1.181561| 1.198739| 0.9820154|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.084576| 0.0889965| 0.0912167| 0.0895525| 0.0915605| 0.140553|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.093483| 0.0942040| 0.0954084| 0.0948250| 0.0966020| 0.103610|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101961| 0.1061645| 0.1087874| 0.1068005| 0.1098135| 0.165511|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.105314| 1.058514| 1.045953| 1.058876| 1.055062| 0.7371596|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.205555| 1.192907| 1.192627| 1.192602| 1.199355| 1.1775700|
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
|1  |t_tx_OP_y_x_y_S                       | 0.084250| 0.0851475| 0.0877611| 0.0857050| 0.0878670| 0.141941|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.093171| 0.0939395| 0.0966459| 0.0945740| 0.0966155| 0.153262|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.101591| 0.1023065| 0.1042878| 0.1027265| 0.1033535| 0.140519|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.105887| 1.103256| 1.101238| 1.103483| 1.099565| 1.0797585|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.205828| 1.201521| 1.188314| 1.198606| 1.176249| 0.9899818|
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



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.064084| 0.0653090| 0.0673035| 0.065831| 0.0673485| 0.110522|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.073549| 0.0747525| 0.0766071| 0.075072| 0.0756790| 0.115870|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.081572| 0.0825025| 0.0850876| 0.083040| 0.0847980| 0.121842|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.147697| 1.144597| 1.138233| 1.140375| 1.123692| 1.048389|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.272892| 1.263264| 1.264238| 1.261412| 1.259093| 1.102423|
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
|1  |t_tx_OP_y_x_y_S                       | 0.699845| 0.7012530| 0.7161115| 0.7140570| 0.7214505| 0.782962|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.757957| 0.7594535| 0.7928282| 0.7613615| 0.7816205| 2.498717|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.874120| 0.8764220| 0.9108276| 0.8796270| 0.9018815| 2.606688|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.083036| 1.082995| 1.107130| 1.066248| 1.083401| 3.191364|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.249019| 1.249794| 1.271907| 1.231872| 1.250095| 3.329265|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.700001| 0.701564| 0.7116953| 0.7025500| 0.7208110| 0.814657|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.758446| 0.759397| 0.7739648| 0.7610810| 0.7821235| 0.909815|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.874522| 0.876144| 0.9232936| 0.8784885| 0.9010720| 2.664390|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.083493| 1.082434| 1.087495| 1.083312| 1.085060| 1.116807|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.249315| 1.248844| 1.297316| 1.250428| 1.250081| 3.270567|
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



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.694126| 0.6950980| 0.7053492| 0.6957650| 0.714705| 0.783411|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.759602| 0.7607595| 0.7965133| 0.7638265| 0.784330| 2.501477|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.868152| 0.8699440| 0.9071913| 0.8734155| 0.894363| 3.254803|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.094329| 1.094464| 1.129247| 1.097822| 1.097418| 3.193058|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.250712| 1.251542| 1.286159| 1.255331| 1.251374| 4.154656|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |t_tx_OP_y_x_y_S                       | 0.493964| 0.4992775| 0.5232430| 0.5192065| 0.5424755|   0.573924|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.558284| 0.5621410| 0.5904404| 0.5763710| 0.6103185|   0.779591|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.671020| 0.6761665| 1.9202369| 0.6954915| 0.7377595| 116.269251|


|   |expr                                  |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.130212| 1.125909| 1.128425| 1.110100| 1.125062|   1.358352|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.358439| 1.354290| 3.669876| 1.339528| 1.359987| 202.586494|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.695314| 0.6965250| 0.7052283| 0.6978820| 0.7157705| 0.758805|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.752574| 0.7536315| 0.7836561| 0.7558865| 0.7752220| 2.486122|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.856137| 0.8601870| 0.8890321| 0.8619610| 0.8814335| 2.628763|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.082351| 1.081988| 1.111209| 1.083115| 1.083059| 3.276365|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.231296| 1.234969| 1.260630| 1.235110| 1.231447| 3.464346|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.695579| 0.696586| 0.7115795| 0.6998845| 0.7168285| 0.793505|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.752883| 0.753837| 0.7678712| 0.7553740| 0.7759890| 0.870236|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.856332| 0.859700| 0.9140372| 0.8626510| 0.8841570| 2.742917|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.082383| 1.082188| 1.079108| 1.079284| 1.082531| 1.096699|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.231107| 1.234162| 1.284519| 1.232562| 1.233429| 3.456710|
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



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.689491| 0.6909675| 0.7199758| 0.7098755| 0.748442| 0.926963|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.754068| 0.7556080| 0.7861198| 0.7761325| 0.799534| 0.966189|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.850449| 0.8547050| 0.9229458| 0.8755920| 0.929217| 2.727615|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.093659| 1.093551| 1.091870| 1.093336| 1.068264| 1.042317|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.233445| 1.236968| 1.281912| 1.233445| 1.241535| 2.942528|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.496555| 0.4980205| 0.5221606| 0.4985970| 0.5119415| 2.173217|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.557214| 0.5587015| 0.5703993| 0.5602065| 0.5742670| 0.668303|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.657431| 0.6613305| 0.7205048| 0.6633355| 0.6776435| 2.427026|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.122160| 1.121844| 1.092383| 1.123566| 1.121743| 0.3075178|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.323984| 1.327918| 1.379853| 1.330404| 1.323674| 1.1167895|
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
|1  |t_tx_OP_y_x_y_S                       | 0.014561| 0.0153500| 0.0162455| 0.0155725| 0.0159055| 0.062218|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015503| 0.0161400| 0.0168429| 0.0164855| 0.0168240| 0.027402|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017185| 0.0178795| 0.0186596| 0.0181845| 0.0185270| 0.044921|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.064693| 1.051466| 1.036772| 1.058629| 1.057747| 0.4404192|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.180207| 1.164788| 1.148601| 1.167732| 1.164817| 0.7219936|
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



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014637| 0.0152485| 0.0155355| 0.0155075| 0.015758| 0.017165|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015436| 0.0161530| 0.0164987| 0.0163495| 0.016659| 0.025005|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017082| 0.0177705| 0.0186275| 0.0180260| 0.018416| 0.066486|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.054588| 1.059317| 1.062003| 1.054296| 1.057177| 1.456743|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.167042| 1.165393| 1.199029| 1.162405| 1.168676| 3.873347|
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



|   |expr                                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014544| 0.015361| 0.0156808| 0.015585| 0.0159310| 0.019528|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015456| 0.016026| 0.0167965| 0.016313| 0.0165785| 0.062605|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017253| 0.017815| 0.0182064| 0.018109| 0.0184250| 0.024144|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.062706| 1.043292| 1.071153| 1.046712| 1.040644| 3.205910|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.186262| 1.159755| 1.161064| 1.161951| 1.156550| 1.236379|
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



|   |expr                                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.014541| 0.015394| 0.0158608| 0.015737| 0.0160680| 0.023882|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.015255| 0.016196| 0.0166510| 0.016435| 0.0169370| 0.028690|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.017435| 0.017968| 0.0190496| 0.018343| 0.0186375| 0.067609|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.049103| 1.052098| 1.049821| 1.044354| 1.054083| 1.201323|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.199024| 1.167208| 1.201054| 1.165597| 1.159914| 2.830961|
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



|   |expr                                  |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058397| 0.059707| 0.0609130| 0.0602390| 0.061173| 0.073705|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.066177| 0.067484| 0.0685913| 0.0680575| 0.069173| 0.080837|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.077155| 0.078389| 0.0804251| 0.0789280| 0.080102| 0.136239|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.133226| 1.130253| 1.126053| 1.129791| 1.130777| 1.096764|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.321215| 1.312895| 1.320326| 1.310248| 1.309434| 1.848436|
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
|1  |t_tx_OP_y_x_y_S                       | 0.060660| 0.0639195| 0.0679592| 0.0662855| 0.0676905| 0.123550|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.068741| 0.0718265| 0.0759384| 0.0752175| 0.0771505| 0.106439|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.079898| 0.0836675| 0.0891439| 0.0877595| 0.0907515| 0.138272|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.133218| 1.123703| 1.117412| 1.134750| 1.139754| 0.8615055|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.317145| 1.308951| 1.311727| 1.323962| 1.340683| 1.1191582|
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
|1  |t_tx_OP_y_x_y_S                       | 0.058453| 0.0598335| 0.0607534| 0.0603735| 0.0610840| 0.069344|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067124| 0.0678725| 0.0706947| 0.0683700| 0.0695020| 0.124998|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.077305| 0.0782675| 0.0795500| 0.0788220| 0.0799855| 0.098502|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.148341| 1.134356| 1.163634| 1.132451| 1.137810| 1.802578|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.322515| 1.308088| 1.309392| 1.305573| 1.309435| 1.420483|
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



|   |expr                                  |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.061421| 0.062646| 0.0637664| 0.063295| 0.0639880| 0.072505|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067986| 0.068967| 0.0707012| 0.069456| 0.0702395| 0.126908|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.080263| 0.081221| 0.0828666| 0.081739| 0.0832205| 0.122293|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.106885| 1.100900| 1.108754| 1.097338| 1.097698| 1.750334|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.306768| 1.296507| 1.299535| 1.291397| 1.300564| 1.686684|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058730| 0.060010| 0.0625209| 0.0604835| 0.0620885| 0.114018|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067974| 0.068954| 0.0710640| 0.0694300| 0.0713770| 0.092558|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.085610| 0.086432| 0.0890750| 0.0870930| 0.0898690| 0.127535|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.157398| 1.149042| 1.136645| 1.147916| 1.149601| 0.8117841|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.457688| 1.440293| 1.424725| 1.439946| 1.447434| 1.1185515|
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
|1  |t_tx_OP_y_x_y_S                       | 0.058534| 0.0596880| 0.0611021| 0.0602465| 0.0606210| 0.106850|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.067924| 0.0687385| 0.0702429| 0.0692050| 0.0701995| 0.125345|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.084819| 0.0861440| 0.0873444| 0.0865625| 0.0880425| 0.104194|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.160420| 1.151630| 1.149598| 1.148697| 1.158006| 1.1730931|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.449055| 1.443238| 1.429483| 1.436805| 1.452343| 0.9751427|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.058336| 0.0598475| 0.0609570| 0.0604010| 0.0610185| 0.103305|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.068595| 0.0694055| 0.0708665| 0.0698030| 0.0703845| 0.117014|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.085884| 0.0864860| 0.0878260| 0.0870065| 0.0881280| 0.107607|


|   |expr                                  |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.17586| 1.159706| 1.162566| 1.155660| 1.153494| 1.132704|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.47223| 1.445106| 1.440786| 1.440481| 1.444283| 1.041644|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.061638| 0.063103| 0.0652366| 0.0637820| 0.0650580| 0.109576|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.070200| 0.070940| 0.0731068| 0.0714090| 0.0732950| 0.128442|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.088414| 0.089655| 0.0925768| 0.0903655| 0.0932775| 0.155779|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.138908| 1.124194| 1.120641| 1.119579| 1.126610| 1.172173|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.434407| 1.420772| 1.419093| 1.416787| 1.433759| 1.421653|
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



|   |expr                                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.059981| 0.0622865| 0.0648609| 0.0653010| 0.066006| 0.103684|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069832| 0.0718520| 0.0760468| 0.0766415| 0.077189| 0.110476|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.080185| 0.0822095| 0.0866774| 0.0875440| 0.088082| 0.120591|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.164235| 1.153573| 1.172460| 1.173665| 1.169424| 1.065507|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.336840| 1.319861| 1.336358| 1.340623| 1.334454| 1.163063|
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
|1  |t_tx_OP_y_x_y_S                       | 0.056277| 0.0574035| 0.0584897| 0.0579450| 0.0584970| 0.078808|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069568| 0.0706305| 0.0722557| 0.0711765| 0.0719500| 0.118795|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.076803| 0.0776045| 0.0794379| 0.0780420| 0.0799045| 0.134620|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.236171| 1.230422| 1.235358| 1.228346| 1.229978| 1.507398|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.364732| 1.351912| 1.358152| 1.346829| 1.365959| 1.708202|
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
|1  |t_tx_OP_y_x_y_S                       | 0.056899| 0.0590565| 0.0636562| 0.0619810| 0.0654345| 0.108051|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.069989| 0.0717705| 0.0773023| 0.0743615| 0.0792555| 0.140465|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.077762| 0.0807240| 0.0856804| 0.0856400| 0.0881695| 0.107830|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.230057| 1.215285| 1.214372| 1.199747| 1.211219| 1.2999880|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.366667| 1.366894| 1.345987| 1.381714| 1.347447| 0.9979547|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.060076| 0.0613625| 0.0629497| 0.0619385| 0.0629445| 0.105464|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.070740| 0.0721815| 0.0732895| 0.0726170| 0.0733145| 0.111394|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.080430| 0.0818550| 0.0831256| 0.0822915| 0.0832800| 0.101548|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.177509| 1.176313| 1.164254| 1.172405| 1.164748| 1.0562277|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.338804| 1.333958| 1.320508| 1.328600| 1.323070| 0.9628688|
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
|1  |t_tx_OP_y_x_y_S                       | 0.443174| 0.4442935| 0.4690737| 0.4450650| 0.4569260| 2.127886|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.510690| 0.5116790| 0.5403219| 0.5127845| 0.5259855| 2.350471|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.628672| 0.6308965| 0.6942885| 0.6357740| 0.6494735| 2.404411|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.152346| 1.151669| 1.151891| 1.152156| 1.151139| 1.104604|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.418567| 1.419999| 1.480127| 1.428497| 1.421398| 1.129953|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.439555| 0.4440295| 0.5023803| 0.4449440| 0.4565595| 2.222494|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.510199| 0.5116820| 0.5562326| 0.5127800| 0.5252080| 2.275713|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.625824| 0.6299950| 0.6410773| 0.6332585| 0.6467365| 0.732261|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.160717| 1.152360| 1.107194| 1.152460| 1.150360| 1.0239456|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.423767| 1.418813| 1.276080| 1.423232| 1.416544| 0.3294772|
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
|1  |t_tx_OP_y_x_y_S                       | 0.440774| 0.4421255| 0.4689403| 0.444305| 0.4552370| 2.119315|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.515189| 0.5164375| 0.5438426| 0.517869| 0.5301620| 2.365283|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.626301| 0.6292305| 0.6963202| 0.633824| 0.6496345| 2.493135|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.168828| 1.168079| 1.159727| 1.165571| 1.164585| 1.116060|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.420912| 1.423194| 1.484880| 1.426552| 1.427025| 1.176387|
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
|1  |t_tx_OP_y_x_y_S                       | 0.472646| 0.4743755| 0.5388872| 0.4832555| 0.4943945| 2.198292|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.528729| 0.5300945| 0.5445746| 0.5341240| 0.5485845| 0.618897|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.658411| 0.6613470| 0.7201794| 0.6706445| 0.6827685| 2.524060|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.118658| 1.117458| 1.010554| 1.105262| 1.109609| 0.2815354|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.393032| 1.394142| 1.336420| 1.387764| 1.381020| 1.1481914|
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



|   |expr                                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.442698| 0.4456275| 0.4875440| 0.4630615| 0.4882760| 2.161957|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.508625| 0.5109560| 0.5686736| 0.5252595| 0.5566515| 2.224617|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.630927| 0.6355345| 0.7051135| 0.6541240| 0.6922775| 2.539968|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.148921| 1.146599| 1.166405| 1.134319| 1.140035| 1.028983|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.425186| 1.426156| 1.446256| 1.412607| 1.417800| 1.174847|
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



|   |expr                                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.442638| 0.443856| 0.4733327| 0.4483620| 0.4579980| 2.122015|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.508380| 0.510226| 0.5536880| 0.5122935| 0.5238025| 2.205460|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.630607| 0.632908| 0.6796568| 0.6355705| 0.6501970| 2.413055|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.148523| 1.149531| 1.169765| 1.142589| 1.143679| 1.039324|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.424656| 1.425931| 1.435897| 1.417539| 1.419650| 1.137153|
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
|1  |t_tx_OP_y_x_y_S                       | 0.443596| 0.4458850| 0.5377422| 0.4594380| 0.4862210| 2.281248|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.514184| 0.5161775| 0.5411479| 0.5305505| 0.5630425| 0.627022|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.632607| 0.6369565| 0.6857842| 0.6539185| 0.6969800| 2.317481|


|   |expr                                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.159127| 1.157647| 1.006333| 1.154781| 1.157997| 0.2748592|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.426088| 1.428522| 1.275303| 1.423301| 1.433463| 1.0158830|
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



|   |expr                                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 0.474639| 0.4762880| 0.4844754| 0.478376| 0.4891515| 0.542851|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 0.527835| 0.5296660| 0.5824181| 0.542937| 0.5507585| 2.234714|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 0.663625| 0.6658245| 0.7343663| 0.672986| 0.6893715| 2.453386|


|   |expr                                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |t_tx_OP_y_x_y_S                       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)   | 1.112077| 1.112071| 1.202162| 1.134959| 1.125947| 4.116625|
|3  |t_tx_OP_y(x[xrows,xcols],y[yidxs],OP) | 1.398168| 1.397945| 1.515797| 1.406814| 1.409321| 4.519446|
_Figure: Benchmarking of t_tx_OP_y_x_y_S(), t_tx_OP_y(x,y,OP,xrows,xcols,yidxs)() and t_tx_OP_y(x[xrows,xcols],y[yidxs],OP)() on double+1000x100+div data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/t_tx_OP_y_x_y_S,double,1000x100,div,benchmark.png)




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
Total processing time was 22.8 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:41:42 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



