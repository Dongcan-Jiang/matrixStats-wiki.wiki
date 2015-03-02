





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



|expr                  |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|colProds w/ direct    | 0.017324| 0.0204040| 0.0253271| 0.0229060| 0.0269475| 0.041960|   100|a    |
|colProds w/ expSumLog | 0.038496| 0.0419610| 0.0509266| 0.0446560| 0.0504300| 0.179004|   100| b   |
|apply+prod            | 0.056205| 0.0604390| 0.0717409| 0.0623630| 0.0721795| 0.214035|   100|  c  |
|apply+product         | 0.081227| 0.0846905| 0.1014632| 0.0870005| 0.1254960| 0.211725|   100|   d |


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a    |
|colProds w/ expSumLog | 2.222120| 2.056509| 2.010756| 1.949533| 1.871417| 4.266063|   100| b   |
|apply+prod            | 3.244343| 2.962115| 2.832578| 2.722562| 2.678523| 5.100930|   100|  c  |
|apply+product         | 4.688698| 4.150681| 4.006116| 3.798153| 4.657055| 5.045877|   100|   d |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |      min|        lq|      mean|    median|        uq|      max| neval|cld  |
|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:----|
|rowProds w/ direct    | 0.017324| 0.0215580| 0.0308704| 0.0302195| 0.0350320| 0.260615|   100|a    |
|rowProds w/ expSumLog | 0.037727| 0.0440785| 0.0582522| 0.0639030| 0.0700625| 0.138969|   100| b   |
|apply+prod            | 0.056974| 0.0608235| 0.0787856| 0.0802635| 0.0956615| 0.115487|   100|  c  |
|apply+product         | 0.080841| 0.0848835| 0.1114451| 0.1222240| 0.1335800| 0.182854|   100|   d |


|expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a    |
|rowProds w/ expSumLog | 2.177730| 2.044647| 1.886991| 2.114628| 1.999957| 0.5332348|   100| b   |
|apply+prod            | 3.288732| 2.821389| 2.552138| 2.656017| 2.730689| 0.4431326|   100|  c  |
|apply+product         | 4.666417| 3.937448| 3.610092| 4.044541| 3.813085| 0.7016250|   100|   d |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:------------------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|colProds w/ direct | 17.324| 20.404| 25.32707| 22.9060| 26.9475|  41.960|   100|a   |
|rowProds w/ direct | 17.324| 21.558| 30.87042| 30.2195| 35.0320| 260.615|   100| b  |


|expr               | min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|---:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colProds w/ direct |   1| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowProds w/ direct |   1| 1.056558| 1.218871| 1.319283| 1.300009| 6.211034|   100| b  |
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



|   |expr                  |      min|        lq|      mean|   median|        uq|       max| neval|cld  |
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|---------:|-----:|:----|
|1  |colProds w/ direct    | 0.249836| 0.4311495| 0.4450500| 0.441928| 0.4615605|  1.010505|   100|a    |
|3  |apply+prod            | 0.398044| 0.6886835| 0.8967355| 0.749314| 0.7974325|  6.866037|   100| b   |
|2  |colProds w/ expSumLog | 0.781842| 1.1883535| 1.3363451| 1.212606| 1.2578375| 10.642435|   100|  c  |
|4  |apply+product         | 1.041302| 1.4955470| 1.7582469| 1.560989| 1.6229665|  8.532503|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a    |
|3  |apply+prod            | 1.593221| 1.597320| 2.014910| 1.695557| 1.727688|  6.794659|   100| b   |
|2  |colProds w/ expSumLog | 3.129421| 2.756245| 3.002686| 2.743898| 2.725185| 10.531799|   100|  c  |
|4  |apply+product         | 4.167942| 3.468743| 3.950673| 3.532225| 3.516259|  8.443801|   100|   d |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max| neval|cld  |
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:----|
|1  |rowProds w/ direct    | 0.220580| 0.2856370| 0.4157974| 0.3903445| 0.445777| 3.281732|   100|a    |
|3  |apply+prod            | 0.404203| 0.6551925| 0.8913693| 0.7764530| 0.868457| 7.607074|   100| b   |
|2  |rowProds w/ expSumLog | 0.755665| 1.1259910| 1.2218098| 1.1791145| 1.253796| 3.139300|   100|  c  |
|4  |apply+product         | 0.929280| 1.1920110| 1.7874649| 1.5684955| 1.653377| 9.848660|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a    |
|3  |apply+prod            | 1.832455| 2.293794| 2.143759| 1.989148| 1.948187| 2.3180059|   100| b   |
|2  |rowProds w/ expSumLog | 3.425809| 3.942035| 2.938474| 3.020702| 2.812608| 0.9565985|   100|  c  |
|4  |apply+product         | 4.212893| 4.173167| 4.298885| 4.018234| 3.708979| 3.0010555|   100|   d |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowProds w/ direct | 220.580| 285.6370| 415.7974| 390.3445| 445.7770| 3281.732|   100|a   |
|1  |colProds w/ direct | 249.836| 431.1495| 445.0500| 441.9280| 461.5605| 1010.505|   100|a   |


|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|1  |colProds w/ direct | 1.132632| 1.509432| 1.070353| 1.132149| 1.035407| 0.3079182|   100|a   |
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



|   |expr                  |      min|        lq|      mean|   median|        uq|      max| neval|cld  |
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:----|
|1  |colProds w/ direct    | 0.137044| 0.1503250| 0.1939522| 0.207106| 0.2155755| 0.333371|   100|a    |
|3  |apply+prod            | 0.245601| 0.2642715| 0.3630702| 0.370327| 0.4359615| 0.574737|   100| b   |
|2  |colProds w/ expSumLog | 0.491202| 0.5112195| 0.6280878| 0.636714| 0.7214045| 1.168721|   100|  c  |
|4  |apply+product         | 0.604764| 0.6532675| 0.9592482| 0.832078| 0.9171535| 4.805765|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a    |
|3  |apply+prod            | 1.792132| 1.758001| 1.871957| 1.788104| 2.022315|  1.724016|   100| b   |
|2  |colProds w/ expSumLog | 3.584265| 3.400762| 3.238364| 3.074339| 3.346412|  3.505767|   100|  c  |
|4  |apply+product         | 4.412918| 4.345701| 4.945798| 4.017643| 4.254442| 14.415666|   100|   d |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |rowProds w/ direct    | 0.099319| 0.1075955| 0.1949416| 0.1253030| 0.1632215| 3.296361|   100|a   |
|3  |apply+prod            | 0.242137| 0.2694690| 0.4719389| 0.3582005| 0.4134410| 4.443908|   100| b  |
|2  |rowProds w/ expSumLog | 0.450782| 0.4673350| 0.5505157| 0.4833110| 0.6578870| 0.721405|   100| b  |
|4  |apply+product         | 0.609383| 0.6403715| 0.7838517| 0.7404600| 0.9233135| 1.088266|   100|  c |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|3  |apply+prod            | 2.437973| 2.504463| 2.420925| 2.858675| 2.533006| 1.3481254|   100| b  |
|2  |rowProds w/ expSumLog | 4.538729| 4.343444| 2.824003| 3.857138| 4.030639| 0.2188489|   100| b  |
|4  |apply+product         | 6.135613| 5.951657| 4.020957| 5.909356| 5.656813| 0.3301416|   100|  c |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max| neval|cld |
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|-----:|:---|
|2  |rowProds w/ direct |  99.319| 107.5955| 194.9416| 125.303| 163.2215| 3296.361|   100|a   |
|1  |colProds w/ direct | 137.044| 150.3250| 193.9522| 207.106| 215.5755|  333.371|   100|a   |


|   |expr               |      min|       lq|      mean|   median|       uq|      max| neval|cld |
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|-----:|:---|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colProds w/ direct | 1.379837| 1.397131| 0.9949246| 1.652842| 1.320754| 0.101133|   100|a   |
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



|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |colProds w/ direct    | 1.317313| 1.517489| 2.067253| 1.832189| 2.539350|  6.963046|   100|a    |
|3  |apply+prod            | 2.025244| 2.267957| 3.064330| 2.881958| 3.716537|  7.465411|   100| b   |
|2  |colProds w/ expSumLog | 3.390674| 3.671306| 4.809641| 4.726464| 5.917127|  8.895899|   100|  c  |
|4  |apply+product         | 4.105148| 4.545151| 5.902718| 5.811458| 6.997115| 10.410693|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a    |
|3  |apply+prod            | 1.537405| 1.494546| 1.482320| 1.572959| 1.463579| 1.072147|   100| b   |
|2  |colProds w/ expSumLog | 2.573932| 2.419330| 2.326586| 2.579682| 2.330174| 1.277587|   100|  c  |
|4  |apply+product         | 3.116304| 2.995179| 2.855343| 3.171866| 2.755475| 1.495135|   100|   d |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |rowProds w/ direct    | 1.470910| 1.821988| 2.340978| 2.397109| 2.728553|  4.619062|   100|a    |
|3  |apply+prod            | 1.982128| 2.425210| 3.340330| 3.368155| 3.960791|  8.624122|   100| b   |
|2  |rowProds w/ expSumLog | 3.561209| 4.509158| 5.479842| 5.491945| 6.091896| 20.702434|   100|  c  |
|4  |apply+product         | 4.124012| 5.063107| 6.271249| 6.362326| 7.323556| 10.403379|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|      max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:----|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a    |
|3  |apply+prod            | 1.347552| 1.331080| 1.426895| 1.405090| 1.451608| 1.867072|   100| b   |
|2  |rowProds w/ expSumLog | 2.421092| 2.474857| 2.340834| 2.291070| 2.232647| 4.481956|   100|  c  |
|4  |apply+product         | 2.803715| 2.778892| 2.678901| 2.654166| 2.684043| 2.252271|   100|   d |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colProds w/ direct | 1.317313| 1.517489| 2.067253| 1.832189| 2.539350| 6.963046|   100|a   |
|rowProds w/ direct | 1.470910| 1.821988| 2.340978| 2.397109| 2.728553| 4.619062|   100| b  |


|expr               |      min|       lq|    mean|   median|       uq|      max| neval|cld |
|:------------------|--------:|--------:|-------:|--------:|--------:|--------:|-----:|:---|
|colProds w/ direct | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowProds w/ direct | 1.116599| 1.200659| 1.13241| 1.308331| 1.074509| 0.663368|   100| b  |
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



|   |expr                  |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|1  |colProds w/ direct    | 2.407502|  3.602592|  5.024850|  4.233724|  4.890647|  15.43781|   100|a   |
|3  |apply+prod            | 3.772163|  6.271477|  7.684203|  6.907612|  7.539321|  14.75682|   100|a   |
|2  |colProds w/ expSumLog | 7.816104| 10.809313| 12.512102| 11.651784| 12.905387|  20.65162|   100| b  |
|4  |apply+product         | 9.212717| 12.729655| 16.241277| 14.277939| 15.969041| 156.57228|   100|  c |


|   |expr                  |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|   100|a   |
|3  |apply+prod            | 1.566837| 1.740823| 1.529240| 1.631569| 1.541580|  0.9558886|   100|a   |
|2  |colProds w/ expSumLog | 3.246562| 3.000427| 2.490045| 2.752136| 2.638789|  1.3377303|   100| b  |
|4  |apply+product         | 3.826671| 3.533471| 3.232192| 3.372430| 3.265220| 10.1421335|   100|  c |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|        max| neval|cld  |
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:----|
|1  |rowProds w/ direct    | 2.618842|  2.791879|  4.226117|  3.471322|  4.631766|   9.539158|   100|a    |
|3  |apply+prod            | 4.430820|  6.028378|  7.815788|  7.192671|  8.943634|  14.606690|   100| b   |
|2  |rowProds w/ expSumLog | 7.914652|  8.402966| 11.014424| 10.264988| 12.247115|  18.335353|   100|  c  |
|4  |apply+product         | 9.911793| 11.968023| 15.376116| 13.522659| 15.841814| 139.400259|   100|   d |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld  |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:----|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a    |
|3  |apply+prod            | 1.691901| 2.159255| 1.849402| 2.072026| 1.930934|  1.531235|   100| b   |
|2  |rowProds w/ expSumLog | 3.022195| 3.009789| 2.606275| 2.957083| 2.644157|  1.922114|   100|  c  |
|4  |apply+product         | 3.784800| 4.286728| 3.638356| 3.895535| 3.420254| 14.613476|   100|   d |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|2  |rowProds w/ direct | 2.618842| 2.791879| 4.226117| 3.471322| 4.631766|  9.539158|   100|a   |
|1  |colProds w/ direct | 2.407502| 3.602592| 5.024850| 4.233724| 4.890647| 15.437805|   100| b  |


|   |expr               |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|2  |rowProds w/ direct | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |colProds w/ direct | 0.9193002| 1.290383| 1.188999| 1.219629| 1.055893| 1.618361|   100| b  |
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



|   |expr                  |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|1  |colProds w/ direct    | 1.376596| 1.446273| 3.659126| 1.986171| 2.180572| 128.719329|   100|a   |
|3  |apply+prod            | 2.186154| 3.212056| 4.207385| 3.635505| 4.661407|   8.251487|   100|ab  |
|2  |colProds w/ expSumLog | 4.968215| 5.306205| 6.470051| 6.405055| 6.945916|  11.704523|   100| bc |
|4  |apply+product         | 5.915587| 7.056975| 8.530621| 8.028791| 9.092226|  15.539048|   100|  c |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|3  |apply+prod            | 1.588087| 2.220920| 1.149833| 1.830409| 2.137699| 0.0641045|   100|ab  |
|2  |colProds w/ expSumLog | 3.609058| 3.668883| 1.768196| 3.224827| 3.185364| 0.0909306|   100| bc |
|4  |apply+product         | 4.297257| 4.879423| 2.331327| 4.042347| 4.169652| 0.1207204|   100|  c |
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|   median|        uq|        max| neval|cld |
|:--|:---------------------|--------:|--------:|---------:|--------:|---------:|----------:|-----:|:---|
|1  |rowProds w/ direct    | 1.349649| 1.644139|  2.353655| 2.075672|  2.496234|   7.516225|   100|a   |
|3  |apply+prod            | 2.611528| 3.906705|  5.087813| 4.561511|  5.977180|   9.645020|   100| b  |
|2  |rowProds w/ expSumLog | 5.162617| 5.445750|  6.734422| 6.386963|  7.360126|  13.697429|   100| b  |
|4  |apply+product         | 6.447593| 8.052850| 10.745137| 9.177300| 10.551587| 135.570737|   100|  c |


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |apply+prod            | 1.934968| 2.376140| 2.161665| 2.197607| 2.394479|  1.283227|   100| b  |
|2  |rowProds w/ expSumLog | 3.825155| 3.312220| 2.861261| 3.077058| 2.948492|  1.822381|   100| b  |
|4  |apply+product         | 4.777237| 4.897913| 4.565298| 4.421364| 4.227002| 18.037078|   100|  c |
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|colProds w/ direct | 1.376596| 1.446273| 3.659126| 1.986171| 2.180572| 128.719329|   100|a   |
|rowProds w/ direct | 1.349649| 1.644139| 2.353655| 2.075672| 2.496234|   7.516225|   100|a   |


|expr               |       min|       lq|      mean|   median|       uq|       max| neval|cld |
|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|-----:|:---|
|colProds w/ direct | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowProds w/ direct | 0.9804249| 1.136811| 0.6432288| 1.045062| 1.144761| 0.0583924|   100|a   |
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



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
Total processing time was 39.78 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:25:42 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



