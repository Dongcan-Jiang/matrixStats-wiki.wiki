





[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks

This report benchmark the performance of colProds() and rowProds() against alternative methods.

## Alternative methods

* colProds()/rowProds() using method="expSumLog"
* apply() + prod()
* apply() + product()


## Data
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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.013034| 0.0150100| 0.0156718| 0.0155620| 0.0163275| 0.026028|
|3  |apply+prod            | 0.028279| 0.0296280| 0.0315550| 0.0313250| 0.0323445| 0.070919|
|2  |colProds w/ expSumLog | 0.038274| 0.0400765| 0.0421718| 0.0414180| 0.0422365| 0.134111|
|4  |apply+product         | 0.060176| 0.0619830| 0.0637656| 0.0628345| 0.0639800| 0.140604|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 2.169633| 1.973884| 2.013484| 2.012916| 1.980983| 2.724719|
|2  |colProds w/ expSumLog | 2.936474| 2.669987| 2.690928| 2.661483| 2.586832| 5.152566|
|4  |apply+product         | 4.616848| 4.129447| 4.068805| 4.037688| 3.918542| 5.402029|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.012511| 0.0143135| 0.0164073| 0.0151995| 0.0160560| 0.134893|
|3  |apply+prod            | 0.028074| 0.0308420| 0.0319464| 0.0319205| 0.0330800| 0.036647|
|2  |rowProds w/ expSumLog | 0.038993| 0.0399855| 0.0414869| 0.0414695| 0.0423540| 0.059389|
|4  |apply+product         | 0.059863| 0.0621845| 0.0645402| 0.0630690| 0.0643715| 0.119017|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 2.243945| 2.154749| 1.947092| 2.100102| 2.060289| 0.2716746|
|2  |rowProds w/ expSumLog | 3.116697| 2.793551| 2.528568| 2.728346| 2.637892| 0.4402675|
|4  |apply+product         | 4.784829| 4.344465| 3.933634| 4.149413| 4.009187| 0.8823067|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowProds w/ direct | 12.511| 14.3135| 16.40726| 15.1995| 16.0560| 134.893|
|1  |colProds w/ direct | 13.034| 15.0100| 15.67183| 15.5620| 16.3275|  26.028|


|   |expr               |      min|      lq|      mean|  median|      uq|       max|
|:--|:------------------|--------:|-------:|---------:|-------:|-------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.00000| 1.0000000| 1.00000| 1.00000| 1.0000000|
|1  |colProds w/ direct | 1.041803| 1.04866| 0.9551765| 1.02385| 1.01691| 0.1929529|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.177163| 0.1812085| 0.1887032| 0.1856920| 0.1947770| 0.218771|
|3  |apply+prod            | 0.234778| 0.2436225| 0.2797275| 0.2478800| 0.2597915| 3.006372|
|2  |colProds w/ expSumLog | 0.784257| 0.7934865| 0.8763423| 0.8015530| 0.8434890| 3.803020|
|4  |apply+product         | 0.891792| 0.9046725| 0.9829816| 0.9108615| 0.9249830| 3.760246|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |apply+prod            | 1.325209| 1.344432| 1.482367| 1.334899| 1.333789| 13.74210|
|2  |colProds w/ expSumLog | 4.426754| 4.378859| 4.644024| 4.316573| 4.330537| 17.38357|
|4  |apply+product         | 5.033737| 4.992440| 5.209141| 4.905227| 4.748933| 17.18805|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.150767| 0.158356| 0.1925366| 0.1655600| 0.1686925| 2.935232|
|3  |apply+prod            | 0.236122| 0.244484| 0.3083283| 0.2498945| 0.2624750| 3.038650|
|2  |rowProds w/ expSumLog | 0.764632| 0.777389| 0.8025061| 0.7927090| 0.8191600| 0.928515|
|4  |apply+product         | 0.897115| 0.914101| 0.9955252| 0.9318980| 0.9762620| 3.703643|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.566139| 1.543888| 1.601401| 1.509389| 1.555938| 1.0352333|
|2  |rowProds w/ expSumLog | 5.071614| 4.909122| 4.168070| 4.788047| 4.855936| 0.3163344|
|4  |apply+product         | 5.950341| 5.772443| 5.170576| 5.628763| 5.787228| 1.2617888|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowProds w/ direct | 150.767| 158.3560| 192.5366| 165.560| 168.6925| 2935.232|
|1  |colProds w/ direct | 177.163| 181.2085| 188.7032| 185.692| 194.7770|  218.771|


|   |expr               |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.175078| 1.144311| 0.98009| 1.121599| 1.154627| 0.0745328|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.095064| 0.0972265| 0.1165258| 0.0982900| 0.1022390| 1.734563|
|3  |apply+prod            | 0.140114| 0.1443625| 0.1661949| 0.1477285| 0.1531255| 1.715783|
|2  |colProds w/ expSumLog | 0.492260| 0.5054710| 0.5346005| 0.5091555| 0.5348230| 2.080339|
|4  |apply+product         | 0.541847| 0.5573080| 0.6093923| 0.5649285| 0.6076645| 2.275945|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.473891| 1.484806| 1.426251| 1.502986| 1.497721| 0.9891731|
|2  |colProds w/ expSumLog | 5.178196| 5.198901| 4.587831| 5.180135| 5.231105| 1.1993447|
|4  |apply+product         | 5.699813| 5.732059| 5.229679| 5.747568| 5.943568| 1.3121143|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowProds w/ direct    | 0.061957| 0.0652505| 0.0840227| 0.0676955| 0.0699365|  1.620863|
|3  |apply+prod            | 0.139694| 0.1442950| 0.1989408| 0.1522470| 0.1553290|  1.767870|
|2  |rowProds w/ expSumLog | 0.462692| 0.4697300| 0.4912162| 0.4919030| 0.5076915|  0.538214|
|4  |apply+product         | 0.541767| 0.5467145| 1.1627605| 0.5785820| 0.5941720| 59.425665|


|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 2.254693| 2.211401|  2.367703| 2.248997| 2.221001|  1.090697|
|2  |rowProds w/ expSumLog | 7.467954| 7.198872|  5.846234| 7.266406| 7.259321|  0.332054|
|4  |apply+product         | 8.744242| 8.378702| 13.838651| 8.546831| 8.495878| 36.662978|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|      mean|  median|       uq|      max|
|:--|:------------------|------:|-------:|---------:|-------:|--------:|--------:|
|2  |rowProds w/ direct | 61.957| 65.2505|  84.02268| 67.6955|  69.9365| 1620.863|
|1  |colProds w/ direct | 95.064| 97.2265| 116.52575| 98.2900| 102.2390| 1734.563|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.534355| 1.49005| 1.386837| 1.451943| 1.461883| 1.070148|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 0.904740| 0.9939205| 1.067990| 1.028989| 1.066919| 2.435579|
|3  |apply+prod            | 1.114215| 1.1595400| 1.211982| 1.193645| 1.235547| 2.579288|
|2  |colProds w/ expSumLog | 3.526841| 3.6034970| 3.738831| 3.648360| 3.826910| 5.015349|
|4  |apply+product         | 4.136101| 4.2342645| 4.421842| 4.270580| 4.378890| 6.380247|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.231531| 1.166632| 1.134826| 1.160018| 1.158051| 1.059004|
|2  |colProds w/ expSumLog | 3.898182| 3.625539| 3.500812| 3.545578| 3.586879| 2.059202|
|4  |apply+product         | 4.571591| 4.260164| 4.140341| 4.150269| 4.104239| 2.619602|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 0.925854| 0.9873165| 1.036611| 1.008068| 1.057613| 2.549236|
|3  |apply+prod            | 1.135740| 1.1757175| 1.261641| 1.203524| 1.256250| 2.784313|
|2  |rowProds w/ expSumLog | 3.490022| 3.5977780| 3.734583| 3.637685| 3.782130| 5.190190|
|4  |apply+product         | 4.145083| 4.2443590| 4.440445| 4.324249| 4.521168| 6.113881|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.226695| 1.190821| 1.217083| 1.193892| 1.187817| 1.092215|
|2  |rowProds w/ expSumLog | 3.769517| 3.643997| 3.602686| 3.608571| 3.576102| 2.035979|
|4  |apply+product         | 4.477037| 4.298884| 4.283618| 4.289640| 4.274881| 2.398319|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 925.854| 987.3165| 1036.611| 1008.068| 1057.612| 2549.236|
|1  |colProds w/ direct | 904.740| 993.9205| 1067.990| 1028.988| 1066.919| 2435.579|


|   |expr               |       min|       lq|     mean|   median|     uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|------:|---------:|
|2  |rowProds w/ direct | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.0000000|
|1  |colProds w/ direct | 0.9771951| 1.006689| 1.030271| 1.020753| 1.0088| 0.9554153|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|        uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colProds w/ direct    | 1.721066| 1.783875| 2.143504| 1.826417|  1.893428|  4.771374|
|3  |apply+prod            | 2.149019| 2.232417| 3.399608| 2.280590|  2.438726| 60.860527|
|2  |colProds w/ expSumLog | 7.900623| 7.956849| 8.358581| 8.026269|  8.248107| 11.557556|
|4  |apply+product         | 8.776193| 8.924056| 9.714642| 9.054066| 10.411905| 14.475227|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.248656| 1.251443| 1.586005| 1.248669| 1.287995| 12.755346|
|2  |colProds w/ expSumLog | 4.590540| 4.460431| 3.899495| 4.394544| 4.356178|  2.422270|
|4  |apply+product         | 5.099277| 5.002625| 4.532133| 4.957283| 5.498972|  3.033765|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.545987| 1.636458| 2.188054| 1.694284| 1.821363|  6.878871|
|3  |apply+prod            | 2.216890| 2.293621| 3.495674| 2.388112| 2.601445| 61.935105|
|2  |rowProds w/ expSumLog | 7.721726| 7.847884| 8.432413| 7.948299| 8.391846| 11.150914|
|4  |apply+product         | 8.864247| 8.994244| 9.665164| 9.174863| 9.671094| 14.890989|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.433964| 1.401577| 1.597618| 1.409512| 1.428296| 9.003673|
|2  |rowProds w/ expSumLog | 4.994690| 4.795653| 3.853842| 4.691245| 4.607454| 1.621038|
|4  |apply+product         | 5.733714| 5.496166| 4.417242| 5.415188| 5.309811| 2.164743|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.545987| 1.636458| 2.188054| 1.694284| 1.821363| 6.878871|
|1  |colProds w/ direct | 1.721066| 1.783875| 2.143504| 1.826417| 1.893428| 4.771374|


|   |expr               |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.113247| 1.090083| 0.9796393| 1.077988| 1.039566| 0.6936275|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 0.881312| 0.899284| 1.160390| 0.915850| 0.974954|  2.610367|
|3  |apply+prod            | 1.184209| 1.214392| 1.612539| 1.238846| 1.342732|  5.330308|
|2  |colProds w/ expSumLog | 4.872783| 4.903271| 5.223448| 4.936560| 5.319208|  7.009073|
|4  |apply+product         | 5.239547| 5.269980| 6.296698| 5.393526| 5.746631| 63.795643|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.343689| 1.350398| 1.389652| 1.352674| 1.377226|  2.041977|
|2  |colProds w/ expSumLog | 5.529010| 5.452417| 4.501458| 5.390141| 5.455855|  2.685091|
|4  |apply+product         | 5.945167| 5.860195| 5.426363| 5.889093| 5.894259| 24.439339|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowProds w/ direct    | 0.597402| 0.6221865| 0.8153829| 0.6513895| 0.7100485|  2.511079|
|3  |apply+prod            | 1.231527| 1.2520395| 2.2521563| 1.2858220| 1.5852590| 59.611971|
|2  |rowProds w/ expSumLog | 4.640334| 4.7012235| 5.1237015| 4.8276955| 5.0880840|  6.896648|
|4  |apply+product         | 5.271750| 5.3133115| 5.7472334| 5.4370625| 5.8749655|  9.247744|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 2.061471| 2.012322| 2.762084| 1.973968| 2.232607| 23.739584|
|2  |rowProds w/ expSumLog | 7.767523| 7.555972| 6.283798| 7.411381| 7.165826|  2.746488|
|4  |apply+product         | 8.824460| 8.539741| 7.048509| 8.346868| 8.274034|  3.682777|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 597.402| 622.1865|  815.3829| 651.3895| 710.0485| 2511.079|
|1  |colProds w/ direct | 881.312| 899.2840| 1160.3901| 915.8500| 974.9540| 2610.367|


|   |expr               |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colProds w/ direct | 1.475241| 1.445361| 1.423123| 1.405994| 1.373081| 1.03954|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.6         magrittr_1.5        BiocGenerics_0.14.0
 [4] MASS_7.3-40         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.10.0      stringr_1.0.0       highr_0.5          
[10] plyr_1.8.2          tools_3.2.1         parallel_3.2.1     
[13] grid_3.2.1          Biobase_2.28.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-2     mime_0.3.1          labeling_0.3       
[22] stringi_0.4-1       scales_0.2.4        proto_0.3-10       
```
Total processing time was 14.81 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colProds')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:48:59 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



