





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks

This report benchmark the performance of colMads() and rowMads() against alternative methods.

## Alternative methods

* apply() + mad()
* colMads2() and rowMads2()

where `rowMads2()` and `colMads2()` are:

```r
> rowMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- rowMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- rowMedians(x, na.rm = FALSE)
+     const * mad
+ }
> colMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- colMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- colMedians(x, na.rm = FALSE)
+     const * mad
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

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619080 33.1    1168576 62.5  1168576  62.5
Vcells 954539  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617922 33.1    1168576 62.5  1168576  62.5
Vcells 951192  7.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.007327| 0.0085100| 0.0109195| 0.0094810| 0.0114685| 0.109397|
|2  |colMads2  | 0.021282| 0.0231525| 0.0267741| 0.0266210| 0.0289340| 0.072121|
|3  |apply+mad | 0.458032| 0.4706000| 0.4835420| 0.4772465| 0.4907710| 0.659567|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colMads2  |  2.904599|  2.720623|  2.451954|  2.807826|  2.522911| 0.6592594|
|3  |apply+mad | 62.512898| 55.299647| 44.282512| 50.337148| 42.792955| 6.0291141|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.007245| 0.0086585| 0.0114130| 0.0095190| 0.0115240| 0.127337|
|2  |rowMads2  | 0.020184| 0.0226525| 0.0259243| 0.0243260| 0.0286065| 0.062053|
|3  |apply+mad | 0.456854| 0.4703295| 0.4839079| 0.4768875| 0.4937815| 0.566644|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowMads2  |  2.785921|  2.616215|  2.271467|  2.555521|  2.482341| 0.4873132|
|3  |apply+mad | 63.057833| 54.319975| 42.399597| 50.098487| 42.848100| 4.4499556|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|     mean| median|      uq|     max|
|:--|:-------|-----:|------:|--------:|------:|-------:|-------:|
|1  |colMads | 7.327| 8.5100| 10.91948|  9.481| 11.4685| 109.397|
|2  |rowMads | 7.245| 8.6585| 11.41303|  9.519| 11.5240| 127.337|


|   |expr    |       min|      lq|     mean|   median|       uq|     max|
|:--|:-------|---------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMads | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads | 0.9888085| 1.01745| 1.045199| 1.004008| 1.004839| 1.16399|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618225 33.1    1168576 62.5  1168576  62.5
Vcells 952809  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618219 33.1    1168576 62.5  1168576  62.5
Vcells 957852  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|     mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMads   | 0.506687| 0.5114810| 0.527122| 0.5193470| 0.5297620| 0.722158|
|2  |colMads2  | 0.646126| 0.6528565| 0.670975| 0.6640885| 0.6788905| 0.753334|
|3  |apply+mad | 5.379172| 5.5428090| 5.781415| 5.6192380| 5.6825620| 8.320635|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.275197|  1.276404|  1.272903|  1.278699|  1.281501|  1.043171|
|3  |apply+mad | 10.616361| 10.836784| 10.967889| 10.819814| 10.726632| 11.521904|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.507376| 0.511094| 0.5277381| 0.517481| 0.5329425| 0.688165|
|2  |rowMads2  | 0.640982| 0.648090| 0.6741071| 0.660865| 0.6810120| 0.826706|
|3  |apply+mad | 5.402092| 5.535520| 5.8150728| 5.613948| 5.7694765| 8.235845|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowMads2  |  1.263327|  1.268045|  1.277351|  1.277081|  1.277834|  1.20132|
|3  |apply+mad | 10.647118| 10.830729| 11.018861| 10.848607| 10.825702| 11.96783|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowMads | 507.376| 511.094| 527.7381| 517.481| 532.9425| 688.165|
|1  |colMads | 506.687| 511.481| 527.1220| 519.347| 529.7620| 722.158|


|   |expr    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |rowMads | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colMads | 0.998642| 1.000757| 0.9988325| 1.003606| 0.9940322| 1.049397|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618261 33.1    1168576 62.5  1168576  62.5
Vcells 953298  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618255 33.1    1168576 62.5  1168576  62.5
Vcells 958341  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.339512| 0.342992| 0.3553458| 0.3489240| 0.3606710| 0.396184|
|2  |colMads2  | 0.615292| 0.625226| 0.6490463| 0.6365165| 0.6718745| 0.833319|
|3  |apply+mad | 1.285167| 1.312658| 1.4100759| 1.3391275| 1.3903690| 2.811200|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.812283| 1.822859| 1.82652| 1.824227| 1.862846| 2.103364|
|3  |apply+mad | 3.785336| 3.827081| 3.96818| 3.837877| 3.854951| 7.095693|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.341313| 0.3468655| 0.3567257| 0.354395| 0.3597995| 0.417040|
|2  |rowMads2  | 0.633129| 0.6396300| 0.6600023| 0.653585| 0.6649325| 0.758502|
|3  |apply+mad | 1.289132| 1.3173375| 1.4037263| 1.340870| 1.3800630| 2.878287|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.854981| 1.844029| 1.850167| 1.844227| 1.848064| 1.818775|
|3  |apply+mad | 3.776979| 3.797834| 3.935030| 3.783547| 3.835645| 6.901705|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMads | 339.512| 342.9920| 355.3458| 348.924| 360.6710| 396.184|
|2  |rowMads | 341.313| 346.8655| 356.7257| 354.395| 359.7995| 417.040|


|   |expr    |      min|       lq|     mean|  median|        uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|---------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowMads | 1.005305| 1.011293| 1.003883| 1.01568| 0.9975837| 1.052642|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618299 33.1    1168576 62.5  1168576  62.5
Vcells 953638  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618293 33.1    1168576 62.5  1168576  62.5
Vcells 958681  7.4    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|---------:|----------:|----------:|----------:|---------:|
|1  |colMads   |  0.468088|  0.483642|  0.5032266|  0.5012755|  0.5198715|  0.578126|
|2  |colMads2  |  0.661405|  0.675863|  0.7036934|  0.7003515|  0.7181710|  0.973035|
|3  |apply+mad | 44.642975| 46.977392| 48.1798163| 47.7581090| 48.2900350| 93.886733|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colMads2  |  1.412993|  1.397445|  1.398363|  1.397139|  1.381439|   1.683085|
|3  |apply+mad | 95.373039| 97.132573| 95.741799| 95.273176| 92.888406| 162.398392|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowMads   |  0.467057|  0.4811205|  0.4989726|  0.4924620|  0.5114665|  0.576330|
|2  |rowMads2  |  0.660882|  0.6871630|  0.7075459|  0.7125075|  0.7256865|  0.781582|
|3  |apply+mad | 45.984009| 47.7315150| 48.8928083| 48.3911075| 48.7503115| 93.328697|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowMads2  |  1.414992|  1.428255|  1.418005|  1.446827|  1.418835|   1.356136|
|3  |apply+mad | 98.454812| 99.209065| 97.986954| 98.263638| 95.314769| 161.936212|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 467.057| 481.1205| 498.9726| 492.4620| 511.4665| 576.330|
|1  |colMads | 468.088| 483.6420| 503.2266| 501.2755| 519.8715| 578.126|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 1.002207| 1.005241| 1.008525| 1.017897| 1.016433| 1.003116|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618332 33.1    1168576 62.5  1168576  62.5
Vcells 954549  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618326 33.1    1168576 62.5  1168576  62.5
Vcells 1004592  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMads   |  4.979896|  5.017432|  5.117520|  5.081180|  5.157094|   5.582070|
|2  |colMads2  |  6.281380|  6.359119|  6.612227|  6.439764|  6.535870|   9.844204|
|3  |apply+mad | 54.699229| 58.199541| 59.312475| 58.780954| 59.177813| 105.931835|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colMads2  |  1.261348|  1.267405|  1.292076|  1.267376|  1.267355|  1.76354|
|3  |apply+mad | 10.984010| 11.599468| 11.590081| 11.568367| 11.475031| 18.97716|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  4.987483|  5.061342|  5.164540|  5.103772|  5.174851|   6.037281|
|2  |rowMads2  |  6.314809|  6.418876|  6.634543|  6.498356|  6.603384|   9.170166|
|3  |apply+mad | 54.460343| 57.671751| 59.005699| 58.633143| 59.170555| 100.842997|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.266131|  1.268216|  1.284634|  1.273246|  1.276053|  1.518923|
|3  |apply+mad | 10.919404| 11.394558| 11.425160| 11.488198| 11.434253| 16.703380|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMads | 4.979896| 5.017432| 5.11752| 5.081180| 5.157094| 5.582070|
|2  |rowMads | 4.987483| 5.061342| 5.16454| 5.103772| 5.174851| 6.037281|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.001524| 1.008751| 1.009188| 1.004446| 1.003443| 1.081549|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618369 33.1    1168576 62.5  1168576  62.5
Vcells 955113  7.3    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618363 33.1    1168576 62.5  1168576  62.5
Vcells 1005156  7.7    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  3.818235|  3.839981|  3.911936|  3.877645|  3.938620|  4.438277|
|2  |colMads2  |  5.935744|  5.989873|  6.580342|  6.056774|  6.159977| 47.896452|
|3  |apply+mad | 12.739837| 12.974215| 13.759831| 14.211861| 14.312548| 15.621673|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMads2  | 1.554578| 1.559870| 1.682119| 1.561972| 1.563994| 10.791677|
|3  |apply+mad | 3.336578| 3.378719| 3.517396| 3.665076| 3.633900|  3.519761|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  3.840070|  3.865947|  3.958203|  3.909058|  3.983592|  4.63001|
|2  |rowMads2  |  5.935349|  5.994318|  6.262429|  6.094295|  6.193634|  7.75454|
|3  |apply+mad | 12.839873| 13.027328| 14.181010| 14.111904| 14.363380| 54.79959|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMads2  | 1.545636| 1.550543| 1.582140| 1.559019| 1.554786|  1.674843|
|3  |apply+mad | 3.343656| 3.369764| 3.582689| 3.610052| 3.605635| 11.835739|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.818235| 3.839981| 3.911936| 3.877645| 3.938620| 4.438277|
|2  |rowMads | 3.840070| 3.865947| 3.958203| 3.909058| 3.983592| 4.630010|


|   |expr    |      min|       lq|     mean|   median|       uq|    max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowMads | 1.005719| 1.006762| 1.011827| 1.008101| 1.011418| 1.0432|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
Ncells  618414 33.1    1168576 62.5  1168576  62.5
Vcells 1070857  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618399 33.1    1168576 62.5  1168576  62.5
Vcells 1070985  8.2    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.011261| 0.0123875| 0.0138960| 0.0132700| 0.0154240| 0.024369|
|2  |colMads2  | 0.023475| 0.0252705| 0.0286259| 0.0284615| 0.0309130| 0.065363|
|3  |apply+mad | 0.457783| 0.4686515| 0.4850193| 0.4795655| 0.4935805| 0.572891|


|   |expr      |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|
|2  |colMads2  |  2.084628|  2.04000|  2.060003|  2.14480|  2.004214|  2.682219|
|3  |apply+mad | 40.652074| 37.83261| 34.903441| 36.13907| 32.000810| 23.509007|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.011020| 0.012666| 0.0144353| 0.0137425| 0.0156560| 0.031230|
|2  |rowMads2  | 0.023409| 0.025289| 0.0288261| 0.0277190| 0.0308570| 0.063573|
|3  |apply+mad | 0.458403| 0.473142| 0.5016456| 0.4902260| 0.5208665| 0.650784|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  2.124229|  1.996605|  1.996918|  2.017028|  1.970938|  2.035639|
|3  |apply+mad | 41.597368| 37.355282| 34.751312| 35.672258| 33.269449| 20.838425|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMads | 11.261| 12.3875| 13.89603| 13.2700| 15.424| 24.369|
|2  |rowMads | 11.020| 12.6660| 14.43530| 13.7425| 15.656| 31.230|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9785987| 1.022482| 1.038808| 1.035607| 1.015041| 1.281546|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618441 33.1    1168576 62.5  1168576  62.5
Vcells 1071651  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618435 33.1    1168576 62.5  1168576  62.5
Vcells 1081694  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.914349| 0.9202145| 0.9459986| 0.9404825| 0.9523090| 1.134875|
|2  |colMads2  | 0.923448| 0.9338020| 0.9534036| 0.9488515| 0.9594665| 1.090846|
|3  |apply+mad | 5.687132| 5.7983530| 6.0820418| 5.8949755| 6.0234250| 8.123848|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads2  | 1.009951| 1.014766| 1.007828| 1.008899| 1.007516| 0.9612037|
|3  |apply+mad | 6.219870| 6.301088| 6.429229| 6.268033| 6.325074| 7.1583637|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.914881| 0.919055| 0.9410849| 0.9282315| 0.9435350| 1.138919|
|2  |rowMads2  | 0.919064| 0.926733| 0.9548093| 0.9398990| 0.9558595| 1.162545|
|3  |apply+mad | 5.628103| 5.817473| 6.0821287| 5.8852720| 5.9894265| 8.400794|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.004572| 1.008354| 1.014584| 1.012570| 1.013062| 1.020744|
|3  |apply+mad | 6.151732| 6.329842| 6.462890| 6.340306| 6.347858| 7.376112|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowMads | 914.881| 919.0550| 941.0849| 928.2315| 943.535| 1138.919|
|1  |colMads | 914.349| 920.2145| 945.9986| 940.4825| 952.309| 1134.875|


|   |expr    |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads | 0.9994185| 1.001262| 1.005221| 1.013198| 1.009299| 0.9964493|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618477 33.1    1168576 62.5  1168576  62.5
Vcells 1071675  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618471 33.1    1168576 62.5  1168576  62.5
Vcells 1081718  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.879845| 0.884657| 0.9091997| 0.8947835| 0.9217295| 1.215303|
|2  |colMads2  | 0.891206| 0.895421| 0.9197012| 0.9047220| 0.9314060| 1.039923|
|3  |apply+mad | 1.574547| 1.594785| 1.7040230| 1.6206940| 1.6557185| 3.075177|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads2  | 1.012913| 1.012167| 1.011550| 1.011107| 1.010498| 0.8556903|
|3  |apply+mad | 1.789573| 1.802715| 1.874201| 1.811269| 1.796317| 2.5303788|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.880986| 0.884497| 0.9002137| 0.8903650| 0.9125095| 0.986070|
|2  |rowMads2  | 0.918038| 0.922038| 0.9517093| 0.9280895| 0.9499660| 2.304870|
|3  |apply+mad | 1.582313| 1.595074| 1.6788840| 1.6115995| 1.6460820| 3.054444|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.042057| 1.042443| 1.057204| 1.042370| 1.041048| 2.337430|
|3  |apply+mad | 1.796070| 1.803369| 1.864984| 1.810044| 1.803907| 3.097593|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 880.986| 884.497| 900.2137| 890.3650| 912.5095|  986.070|
|1  |colMads | 879.845| 884.657| 909.1997| 894.7835| 921.7295| 1215.303|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9987049| 1.000181| 1.009982| 1.004963| 1.010104| 1.232471|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618515 33.1    1168576 62.5  1168576  62.5
Vcells 1072646  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618509 33.1    1168576 62.5  1168576  62.5
Vcells 1082689  8.3    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|---------:|----------:|----------:|----------:|---------:|
|1  |colMads   |  0.838209|  0.843514|  0.8690061|  0.8669680|  0.8853700|  0.962738|
|2  |colMads2  |  0.898669|  0.924182|  0.9478238|  0.9395915|  0.9699405|  1.179625|
|3  |apply+mad | 44.433712| 47.007732| 48.1441116| 47.8259725| 48.2806095| 91.685152|


|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMads   |  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |colMads2  |  1.07213|  1.095633|  1.090699|  1.083767|  1.09552|  1.225281|
|3  |apply+mad | 53.01030| 55.728455| 55.401351| 55.164634| 54.53156| 95.233752|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowMads   |  0.837937|  0.8446105|  0.8695387|  0.8673445|  0.8829930|  0.952086|
|2  |rowMads2  |  0.896282|  0.9213670|  0.9428080|  0.9451300|  0.9559835|  1.043247|
|3  |apply+mad | 45.916887| 47.8071060| 48.8951736| 48.5254635| 48.7969685| 93.311908|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.069629|  1.090878|  1.084262|  1.089682|  1.082663|  1.095749|
|3  |apply+mad | 54.797541| 56.602548| 56.231163| 55.947162| 55.263143| 98.007856|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMads | 838.209| 843.5140| 869.0061| 866.9680| 885.370| 962.738|
|2  |rowMads | 837.937| 844.6105| 869.5387| 867.3445| 882.993| 952.086|


|   |expr    |       min|     lq|     mean|   median|        uq|       max|
|:--|:-------|---------:|------:|--------:|--------:|---------:|---------:|
|1  |colMads | 1.0000000| 1.0000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads | 0.9996755| 1.0013| 1.000613| 1.000434| 0.9973152| 0.9889357|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618548 33.1    1168576 62.5  1168576  62.5
Vcells 1072667  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618542 33.1    1168576 62.5  1168576  62.5
Vcells 1172710  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |colMads2  |  8.985098|  9.095587|  9.474999|  9.187860|  9.369340|  14.23770|
|1  |colMads   |  9.275131|  9.356203|  9.517770|  9.448405|  9.538213|  10.45166|
|3  |apply+mad | 57.122652| 60.579552| 62.093929| 61.179876| 61.861438| 106.33166|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads   | 1.032279| 1.028653| 1.004514| 1.028358| 1.018024| 0.7340833|
|3  |apply+mad | 6.357488| 6.660323| 6.553450| 6.658773| 6.602540| 7.4683183|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |rowMads2  |  9.007354|  9.202217|  9.731379|  9.346452|  9.685099|  14.41530|
|1  |rowMads   |  9.285208|  9.423293|  9.537955|  9.486963|  9.602435|  10.72734|
|3  |apply+mad | 57.880765| 60.395109| 62.106457| 61.029284| 61.904573| 104.25688|


|   |expr      |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMads2  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowMads   | 1.030847| 1.024024| 0.9801237| 1.015034| 0.9914649| 0.7441631|
|3  |apply+mad | 6.425945| 6.563105| 6.3820820| 6.529674| 6.3917340| 7.2323751|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.275131| 9.356203| 9.517770| 9.448405| 9.538213| 10.45166|
|2  |rowMads | 9.285208| 9.423293| 9.537955| 9.486963| 9.602435| 10.72734|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.001086| 1.007171| 1.002121| 1.004081| 1.006733| 1.026377|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618576 33.1    1168576 62.5  1168576  62.5
Vcells 1073800  8.2    2586694 19.8 46932326 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618579 33.1    1168576 62.5  1168576  62.5
Vcells 1173858  9.0    2586694 19.8 46932326 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMads2  |  8.875962|  8.977433|  9.655382|  9.055338|  9.192082| 51.27340|
|1  |colMads   |  9.180837|  9.264614|  9.448849|  9.360271|  9.474889| 10.56898|
|3  |apply+mad | 15.840615| 16.410243| 17.136087| 17.259394| 17.426929| 19.15315|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colMads2  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads   | 1.034348| 1.031989| 0.9786095| 1.033674| 1.030766| 0.2061298|
|3  |apply+mad | 1.784665| 1.827944| 1.7747705| 1.905991| 1.895863| 0.3735495|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMads2  |  8.777286|  8.898378|  9.149716|  8.983961|  9.203238| 10.75136|
|1  |rowMads   |  9.185135|  9.292428|  9.444864|  9.371645|  9.463047| 10.48629|
|3  |apply+mad | 15.829997| 17.195670| 18.154990| 17.349187| 17.700760| 58.53834|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMads   | 1.046466| 1.044283| 1.032258| 1.043153| 1.028230| 0.9753448|
|3  |apply+mad | 1.803518| 1.932450| 1.984214| 1.931129| 1.923319| 5.4447371|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.180837| 9.264614| 9.448849| 9.360271| 9.474889| 10.56898|
|2  |rowMads | 9.185135| 9.292428| 9.444864| 9.371645| 9.463047| 10.48629|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colMads | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads | 1.000468| 1.003002| 0.9995783| 1.001215| 0.9987502| 0.9921763|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 1.24 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMads')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:13:01 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



