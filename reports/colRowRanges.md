





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks

This report benchmark the performance of colRanges() and rowRanges() against alternative methods.

## Alternative methods

* apply() + range()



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
Ncells  803579 43.0    1442291 77.1  1442291  77.1
Vcells 1166177  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801641 42.9    1442291 77.1  1442291  77.1
Vcells 1160317  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colRanges   | 0.002695| 0.003851| 0.0067299| 0.005968| 0.0073150| 0.117412|   100|a   |
|apply+range | 0.095854| 0.102976| 0.1078265| 0.105286| 0.1075955| 0.274473|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+range | 35.56735| 26.74007| 16.02192| 17.64176| 14.70889| 2.337691|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowRanges   | 0.003465| 0.0042355| 0.0071111| 0.0053905| 0.0073150| 0.123956|   100|a   |
|apply+range | 0.096239| 0.1020140| 0.1065870| 0.1045160| 0.1072105| 0.268314|   100| b  |


|expr        |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+range | 27.7746| 24.08547| 14.98884| 19.38893| 14.65625| 2.164591|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+10x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x10,benchmark.png)
![](figures/rowRanges,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|    uq|     max| neval|cld |
|:--|:---------|-----:|------:|-------:|------:|-----:|-------:|-----:|:---|
|2  |rowRanges | 3.465| 4.2355| 7.11109| 5.3905| 7.315| 123.956|   100|a   |
|1  |colRanges | 2.695| 3.8510| 6.72994| 5.9680| 7.315| 117.412|   100|a   |


|   |expr      |       min|        lq|      mean|   median| uq|       max| neval|cld |
|:--|:---------|---------:|---------:|---------:|--------:|--:|---------:|-----:|:---|
|2  |rowRanges | 1.0000000| 1.0000000| 1.0000000| 1.000000|  1| 1.0000000|   100|a   |
|1  |colRanges | 0.7777778| 0.9092197| 0.9464006| 1.107133|  1| 0.9472071|   100|a   |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801747 42.9    1442291 77.1  1442291  77.1
Vcells 1161418  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801741 42.9    1442291 77.1  1442291  77.1
Vcells 1166461  8.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colRanges   | 0.034262| 0.0390735| 0.0499756| 0.046580| 0.057359| 0.110867|   100|a   |
|apply+range | 0.720249| 0.7966625| 1.1440107| 1.101354| 1.358888| 7.647494|   100| b  |


|expr        |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 21.0218| 20.38882| 22.89138| 23.64435| 23.69094| 68.97899|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   | 0.037342| 0.0492750| 0.0644885| 0.058899| 0.070063| 0.473879|   100|a   |
|apply+range | 0.717170| 0.8305395| 1.2448185| 1.284784| 1.376019| 8.887046|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 19.20545| 16.85519| 19.30296| 21.81335| 19.63973| 18.75383|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+100x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x100,benchmark.png)
![](figures/rowRanges,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean| median|     uq|     max| neval|cld |
|:---------|------:|-------:|--------:|------:|------:|-------:|-----:|:---|
|colRanges | 34.262| 39.0735| 49.97562| 46.580| 57.359| 110.867|   100|a   |
|rowRanges | 37.342| 49.2750| 64.48847| 58.899| 70.063| 473.879|   100| b  |


|expr      |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:---------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|colRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowRanges | 1.089895| 1.261085| 1.290399| 1.26447| 1.221482| 4.274302|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801785 42.9    1442291 77.1  1442291  77.1
Vcells 1161652  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801776 42.9    1442291 77.1  1442291  77.1
Vcells 1166690  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colRanges   | 0.021558| 0.026563| 0.0372606| 0.033877| 0.0404215| 0.233283|   100|a   |
|apply+range | 0.312584| 0.402470| 0.5405801| 0.482733| 0.5583765| 4.777663|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 14.49968| 15.15153| 14.50807| 14.24958| 13.81385| 20.48012|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|rowRanges   | 0.039267| 0.040806| 0.0451021| 0.0442710| 0.0461955| 0.093929|   100|a   |
|apply+range | 0.310658| 0.324517| 0.4039830| 0.3920765| 0.4028555| 3.471130|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|apply+range | 7.911427| 7.952679| 8.957074| 8.856283| 8.720665| 36.95483|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+1000x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x10,benchmark.png)
![](figures/rowRanges,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|     mean| median|      uq|     max| neval|cld |
|:---------|------:|------:|--------:|------:|-------:|-------:|-----:|:---|
|colRanges | 21.558| 26.563| 37.26064| 33.877| 40.4215| 233.283|   100|a   |
|rowRanges | 39.267| 40.806| 45.10212| 44.271| 46.1955|  93.929|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowRanges | 1.821458| 1.536197| 1.210449| 1.306816| 1.142845| 0.4026397|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801820 42.9    1442291 77.1  1442291  77.1
Vcells 1162230  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801814 42.9    1442291 77.1  1442291  77.1
Vcells 1167273  9.0    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|colRanges   | 0.071602| 0.085076| 0.0949998| 0.096432| 0.106248|  0.13589|   100|a   |
|apply+range | 4.886990| 5.559311| 7.4171685| 7.770679| 8.458977| 13.16927|   100| b  |


|expr        |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|   100|a   |
|apply+range | 68.25214| 65.34524| 78.07559| 80.58196| 79.6154| 96.91127|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:-----------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|rowRanges   | 0.066213| 0.0785315| 0.0918317| 0.0927745| 0.102591|  0.153598|   100|a   |
|apply+range | 4.969755| 6.0639865| 7.6903164| 8.1336905| 8.670125| 11.991313|   100| b  |


|expr        |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 75.05709| 77.21725| 83.7436| 87.67162| 84.51155| 78.06946|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+10x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x1000,benchmark.png)
![](figures/rowRanges,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max| neval|cld |
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|-----:|:---|
|2  |rowRanges | 66.213| 78.5315| 91.83169| 92.7745| 102.591| 153.598|   100|a   |
|1  |colRanges | 71.602| 85.0760| 94.99984| 96.4320| 106.248| 135.890|   100|a   |


|   |expr      |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colRanges | 1.081389| 1.083336| 1.034499| 1.039424| 1.035646| 0.884712|   100|a   |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801855 42.9    1442291 77.1  1442291  77.1
Vcells 1162616  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801849 42.9    1442291 77.1  1442291  77.1
Vcells 1212659  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|       mean|    median|        uq|       max| neval|cld |
|:-----------|--------:|---------:|----------:|---------:|---------:|---------:|-----:|:---|
|colRanges   | 0.320668|  0.396696|  0.4686283|  0.428647|  0.472917|  4.135945|   100|a   |
|apply+range | 7.829578| 11.296087| 13.9475141| 12.805683| 15.272082| 32.107847|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+range | 24.41646| 28.47542| 29.76242| 29.87466| 32.29337| 7.763122|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|       mean|    median|         uq|       max| neval|cld |
|:-----------|--------:|---------:|----------:|---------:|----------:|---------:|-----:|:---|
|rowRanges   | 0.350309|  0.396311|  0.4643246|  0.450589|  0.5152615|  0.861143|   100|a   |
|apply+range | 7.560494| 11.511854| 13.7805788| 13.153297| 14.5824370| 25.176368|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 21.58236| 29.04752| 29.67876| 29.19134| 28.30104| 29.23599|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+100x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x1000,benchmark.png)
![](figures/rowRanges,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|  median|       uq|      max| neval|cld |
|:---------|-------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|colRanges | 320.668| 396.696| 468.6283| 428.647| 472.9170| 4135.945|   100|a   |
|rowRanges | 350.309| 396.311| 464.3246| 450.589| 515.2615|  861.143|   100|a   |


|expr      |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:---------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|colRanges | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowRanges | 1.092435| 0.9990295| 0.9908163| 1.051189| 1.089539| 0.2082095|   100|a   |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801892 42.9    1442291 77.1  1442291  77.1
Vcells 1163148  8.9    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801886 42.9    1442291 77.1  1442291  77.1
Vcells 1213191  9.3    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|    median|       uq|        max| neval|cld |
|:-----------|--------:|--------:|---------:|---------:|--------:|----------:|-----:|:---|
|colRanges   | 0.198637| 0.266967| 0.3104855| 0.3079635| 0.335296|   0.811868|   100|a   |
|apply+range | 3.487297| 4.551695| 6.9005374| 4.9774545| 5.414185| 142.306275|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|   100|a   |
|apply+range | 17.55613| 17.04965| 22.22499| 16.16248| 16.14748| 175.2825|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|       max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:---|
|rowRanges   | 0.263309| 0.2993025| 0.3661614| 0.372059| 0.4324965|  0.517379|   100|a   |
|apply+range | 3.599704| 4.1297860| 5.5382704| 5.459802| 5.9061550| 10.350255|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 13.67103| 13.79803| 15.12522| 14.67456| 13.65596| 20.00517|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on integer+1000x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x100,benchmark.png)
![](figures/rowRanges,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colRanges | 198.637| 266.9670| 310.4855| 307.9635| 335.2960| 811.868|   100|a   |
|rowRanges | 263.309| 299.3025| 366.1614| 372.0590| 432.4965| 517.379|   100| b  |


|expr      |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowRanges | 1.325579| 1.121122| 1.179319| 1.208127| 1.289895| 0.6372699|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x100,benchmark.png)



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
Ncells  801935 42.9    1442291 77.1  1442291  77.1
Vcells 1279491  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801920 42.9    1442291 77.1  1442291  77.1
Vcells 1279619  9.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|colRanges   | 0.003465| 0.0042360| 0.0061833| 0.006160| 0.007700| 0.023868|   100|a   |
|apply+range | 0.099319| 0.1043235| 0.1081691| 0.105671| 0.108173| 0.268699|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 28.66349| 24.62783| 17.49375| 17.15438| 14.04844| 11.25771|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   | 0.003851| 0.0050060| 0.0074152| 0.007315| 0.008085| 0.023868|   100|a   |
|apply+range | 0.100089| 0.1050935| 0.1209458| 0.107403| 0.116834| 0.267159|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 25.99039| 20.99351| 16.31052| 14.68257| 14.45071| 11.19319|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+10x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x10,benchmark.png)
![](figures/rowRanges,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|    lq|   mean| median|    uq|    max| neval|cld |
|:---------|-----:|-----:|------:|------:|-----:|------:|-----:|:---|
|colRanges | 3.465| 4.236| 6.1833|  6.160| 7.700| 23.868|   100|a   |
|rowRanges | 3.851| 5.006| 7.4152|  7.315| 8.085| 23.868|   100| b  |


|expr      |    min|       lq|    mean| median|   uq| max| neval|cld |
|:---------|------:|--------:|-------:|------:|----:|---:|-----:|:---|
|colRanges | 1.0000| 1.000000| 1.00000| 1.0000| 1.00|   1|   100|a   |
|rowRanges | 1.1114| 1.181775| 1.19923| 1.1875| 1.05|   1|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801963 42.9    1442291 77.1  1442291  77.1
Vcells 1279502  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801957 42.9    1442291 77.1  1442291  77.1
Vcells 1289545  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|colRanges   | 0.061209| 0.076992| 0.0969593| 0.085846| 0.1045155| 0.885780|   100|a   |
|apply+range | 0.796471| 1.287864| 1.4097404| 1.378905| 1.4714875| 7.909647|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|   100|a   |
|apply+range | 13.01232| 16.72724| 14.53951| 16.06255| 14.07913| 8.929584|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowRanges   | 0.055049| 0.0565900| 0.0777155| 0.070448| 0.0925825| 0.150903|   100|a   |
|apply+range | 0.796855| 0.9177305| 1.3088864| 1.336945| 1.4177860| 7.466566|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 14.47538| 16.21719| 16.84203| 18.97776| 15.31376| 49.47924|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+100x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x100,benchmark.png)
![](figures/rowRanges,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|       uq|     max| neval|cld |
|:--|:---------|------:|------:|--------:|------:|--------:|-------:|-----:|:---|
|2  |rowRanges | 55.049| 56.590| 77.71549| 70.448|  92.5825| 150.903|   100|a   |
|1  |colRanges | 61.209| 76.992| 96.95931| 85.846| 104.5155| 885.780|   100| b  |


|   |expr      |    min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:---------|------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|2  |rowRanges | 1.0000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|1  |colRanges | 1.1119| 1.360523| 1.247619| 1.218573| 1.12889| 5.869863|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801998 42.9    1442291 77.1  1442291  77.1
Vcells 1280315  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  801992 42.9    1442291 77.1  1442291  77.1
Vcells 1290358  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|colRanges   | 0.053509| 0.0565890| 0.0705476| 0.072372| 0.0808415| 0.112793|   100|a   |
|apply+range | 0.346460| 0.3699415| 0.6085436| 0.611115| 0.6786745| 3.300211|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|apply+range | 6.474799| 6.537339| 8.625996| 8.444081| 8.395125| 29.25901|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|rowRanges   | 0.049275| 0.0504300| 0.0626138| 0.054664| 0.0598615| 0.298341|   100|a   |
|apply+range | 0.351079| 0.3633975| 0.5063771| 0.438463| 0.4519370| 3.579687|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   100|a   |
|apply+range | 7.124891| 7.205979| 8.087312| 8.021056| 7.549711| 11.99864|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+1000x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x10,benchmark.png)
![](figures/rowRanges,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|     max| neval|cld |
|:--|:---------|------:|------:|--------:|------:|-------:|-------:|-----:|:---|
|2  |rowRanges | 49.275| 50.430| 62.61377| 54.664| 59.8615| 298.341|   100|a   |
|1  |colRanges | 53.509| 56.589| 70.54764| 72.372| 80.8415| 112.793|   100| b  |


|   |expr      |      min|      lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|--------:|-------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanges | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colRanges | 1.085926| 1.12213| 1.126711| 1.323943| 1.350476| 0.3780674|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802036 42.9    1442291 77.1  1442291  77.1
Vcells 1281286  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802030 42.9    1442291 77.1  1442291  77.1
Vcells 1291329  9.9    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|     mean|    median|       uq|       max| neval|cld |
|:-----------|--------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|colRanges   | 0.116642| 0.1326175| 0.146499| 0.1403165| 0.161874|  0.165916|   100|a   |
|apply+range | 8.270349| 8.5723455| 9.018707| 8.7374905| 8.896477| 13.117688|   100| b  |


|expr        |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 70.9037| 64.63963| 61.56157| 62.26987| 54.95927| 79.06222|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|rowRanges   | 0.088156| 0.1195285| 0.1281405| 0.1272285| 0.1480155|  0.163991|   100|a   |
|apply+range | 5.065609| 7.1757335| 8.1062436| 8.4597470| 8.8616390| 12.291192|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   100|a   |
|apply+range | 57.46187| 60.03366| 63.26058| 66.49255| 59.86967| 74.95041|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+10x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x1000,benchmark.png)
![](figures/rowRanges,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|2  |rowRanges |  88.156| 119.5285| 128.1405| 127.2285| 148.0155| 163.991|   100|a   |
|1  |colRanges | 116.642| 132.6175| 146.4990| 140.3165| 161.8740| 165.916|   100| b  |


|   |expr      |      min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|1  |colRanges | 1.323132| 1.109505| 1.143268| 1.10287| 1.093629| 1.011738|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802071 42.9    1442291 77.1  1442291  77.1
Vcells 1281309  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802065 42.9    1442291 77.1  1442291  77.1
Vcells 1381352 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|       mean|    median|         uq|        max| neval|cld |
|:-----------|--------:|--------:|----------:|---------:|----------:|----------:|-----:|:---|
|colRanges   | 0.603224| 0.611500|  0.6735047|  0.650958|  0.7150525|   0.858449|   100|a   |
|apply+range | 7.787232| 8.691296| 12.2656622| 10.122170| 13.0445470| 142.730109|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|   100|a   |
|apply+range | 12.90935| 14.21308| 18.21169| 15.54965| 18.24278| 166.2651|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|       mean|    median|        uq|        max| neval|cld |
|:-----------|--------:|--------:|----------:|---------:|---------:|----------:|-----:|:---|
|rowRanges   | 0.524693| 0.533162|  0.5771969|  0.568963|  0.580704|   0.910032|   100|a   |
|apply+range | 7.991258| 9.128412| 13.3065004| 11.710297| 14.098935| 141.756560|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.000|   100|a   |
|apply+range | 15.23035| 17.12127| 23.05366| 20.58183| 24.27904| 155.771|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+100x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x1000,benchmark.png)
![](figures/rowRanges,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|  median|       uq|     max| neval|cld |
|:--|:---------|-------:|-------:|--------:|-------:|--------:|-------:|-----:|:---|
|2  |rowRanges | 524.693| 533.162| 577.1969| 568.963| 580.7040| 910.032|   100|a   |
|1  |colRanges | 603.224| 611.500| 673.5047| 650.958| 715.0525| 858.449|   100| b  |


|   |expr      |     min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------|-------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowRanges | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colRanges | 1.14967| 1.146931| 1.166854| 1.144113| 1.231354| 0.9433174|   100| b  |
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802108 42.9    1442291 77.1  1442291  77.1
Vcells 1282467  9.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colRanges = colRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  802102 42.9    1442291 77.1  1442291  77.1
Vcells 1382510 10.6    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowRanges = rowRanges(X, na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1L, 
+     FUN = range, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|       max| neval|cld |
|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|:---|
|colRanges   | 0.516224| 0.6282455| 0.6771541| 0.699462| 0.733723|  0.834581|   100|a   |
|apply+range | 3.202817| 5.0885140| 6.5316629| 5.828779| 9.150739| 10.391445|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|   100|a   |
|apply+range | 6.204316| 8.099563| 9.645756| 8.333232| 12.47165| 12.45109|   100| b  |
_Table: Benchmarking of rowRanges() and apply+range() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:-----------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|rowRanges   | 0.453477| 0.5060225| 0.6891992| 0.7781845| 0.8074415|   0.908877|   100|a   |
|apply+range | 3.275188| 5.5571945| 8.5334037| 7.0000015| 8.6258545| 139.236268|   100| b  |


|expr        |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|rowRanges   | 1.000000|  1.00000|  1.00000| 1.000000|  1.00000|   1.0000|   100|a   |
|apply+range | 7.222391| 10.98211| 12.38162| 8.995298| 10.68295| 153.1959|   100| b  |
_Figure: Benchmarking of colRanges() and apply+range() on double+1000x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x100,benchmark.png)
![](figures/rowRanges,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colRanges | 516.224| 628.2455| 677.1541| 699.4620| 733.7230| 834.581|   100|a   |
|rowRanges | 453.477| 506.0225| 689.1992| 778.1845| 807.4415| 908.877|   100|a   |


|expr      |       min|        lq|     mean|   median|       uq|      max| neval|cld |
|:---------|---------:|---------:|--------:|--------:|--------:|--------:|-----:|:---|
|colRanges | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowRanges | 0.8784501| 0.8054534| 1.017788| 1.112547| 1.100472| 1.089022|   100|a   |
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.4         BiocGenerics_0.13.6 splines_3.2.0      
 [4] MASS_7.3-39         munsell_0.4.2       lattice_0.20-30    
 [7] colorspace_1.2-4    R.cache_0.11.1-9000 multcomp_1.3-9     
[10] stringr_0.6.2       plyr_1.8.1          tools_3.2.0        
[13] parallel_3.2.0      grid_3.2.0          Biobase_2.27.2     
[16] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[19] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[22] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[25] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[28] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[31] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 44.7 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRanges')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:29:22 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



