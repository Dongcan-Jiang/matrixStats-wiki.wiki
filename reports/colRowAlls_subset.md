





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks on subsetted computation

This report benchmark the performance of colAlls() and rowAlls() on subsetted computation.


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603696 32.3    1168576 62.5  1168576  62.5
Vcells 935845  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603264 32.3    1168576 62.5  1168576  62.5
Vcells 935126  7.2    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAlls_X_S           | 0.002815| 0.0030485| 0.0035570| 0.0031710| 0.003409| 0.026820|
|2  |colAlls(X,rows,cols)  | 0.003176| 0.0034195| 0.0037215| 0.0035895| 0.003781| 0.012789|
|3  |colAlls(X[rows,cols]) | 0.004343| 0.0044835| 0.0047910| 0.0046255| 0.004806| 0.012930|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAlls(X,rows,cols)  | 1.128242| 1.121699| 1.046264| 1.131977| 1.109123| 0.4768456|
|3  |colAlls(X[rows,cols]) | 1.542806| 1.470723| 1.346921| 1.458688| 1.409798| 0.4821029|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S           | 0.003181| 0.0033785| 0.0037619| 0.0035285| 0.0036730| 0.024357|
|2  |rowAlls(X,cols,rows)  | 0.003634| 0.0038350| 0.0040629| 0.0039985| 0.0041660| 0.006479|
|3  |rowAlls(X[cols,rows]) | 0.004712| 0.0049665| 0.0052476| 0.0051520| 0.0054525| 0.010067|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls(X,cols,rows)  | 1.142408| 1.135119| 1.080012| 1.133201| 1.134223| 0.2660016|
|3  |rowAlls(X[cols,rows]) | 1.481295| 1.470031| 1.394917| 1.460111| 1.484481| 0.4133103|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x10 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x10,benchmark.png)
![](figures/rowAlls_X_S,10x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAlls_X_S | 2.815| 3.0485| 3.55698| 3.1710| 3.409| 26.820|
|2  |rowAlls_X_S | 3.181| 3.3785| 3.76193| 3.5285| 3.673| 24.357|


|   |expr        |      min|      lq|     mean|  median|       uq|       max|
|:--|:-----------|--------:|-------:|--------:|-------:|--------:|---------:|
|1  |colAlls_X_S | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAlls_X_S | 1.130018| 1.10825| 1.057619| 1.11274| 1.077442| 0.9081655|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603331 32.3    1168576 62.5  1168576  62.5
Vcells 938760  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603325 32.3    1168576 62.5  1168576  62.5
Vcells 943843  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.003597| 0.0038960| 0.0041053| 0.0040660| 0.0042185| 0.007074|
|2  |colAlls(X,rows,cols)  | 0.004207| 0.0045055| 0.0049280| 0.0046825| 0.0048985| 0.026928|
|3  |colAlls(X[rows,cols]) | 0.019320| 0.0196190| 0.0198523| 0.0198155| 0.0200035| 0.023946|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X,rows,cols)  | 1.169586| 1.156443| 1.200381| 1.151623| 1.161195| 3.806616|
|3  |colAlls(X[rows,cols]) | 5.371143| 5.035678| 4.835740| 4.873463| 4.741851| 3.385072|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S           | 0.006799| 0.0073505| 0.0079576| 0.0074920| 0.0077725| 0.024632|
|2  |rowAlls(X,cols,rows)  | 0.008561| 0.0090195| 0.0099576| 0.0092645| 0.0095080| 0.018018|
|3  |rowAlls(X[cols,rows]) | 0.023253| 0.0252030| 0.0276242| 0.0256790| 0.0266555| 0.053548|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls(X,cols,rows)  | 1.259156| 1.227059| 1.251324| 1.236586| 1.223287| 0.7314875|
|3  |rowAlls(X[cols,rows]) | 3.420062| 3.428746| 3.471414| 3.427523| 3.429463| 2.1739201|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x100 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x100,benchmark.png)
![](figures/rowAlls_X_S,100x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 3.597| 3.8960| 4.10532|  4.066| 4.2185|  7.074|
|2  |rowAlls_X_S | 6.799| 7.3505| 7.95762|  7.492| 7.7725| 24.632|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAlls_X_S | 1.890186| 1.886679| 1.938368| 1.842597| 1.84248| 3.482047|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603366 32.3    1168576 62.5  1168576  62.5
Vcells 939535  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603360 32.3    1168576 62.5  1168576  62.5
Vcells 944618  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.002892| 0.0031895| 0.0033943| 0.0033815| 0.0035255| 0.004442|
|2  |colAlls(X,rows,cols)  | 0.004389| 0.0046965| 0.0049011| 0.0048400| 0.0050085| 0.008190|
|3  |colAlls(X[rows,cols]) | 0.023598| 0.0242620| 0.0248932| 0.0244485| 0.0248220| 0.050471|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAlls(X,rows,cols)  | 1.517635| 1.472488| 1.443921| 1.431318| 1.420650|  1.843764|
|3  |colAlls(X[rows,cols]) | 8.159751| 7.606835| 7.333781| 7.230075| 7.040703| 11.362224|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S           | 0.006181| 0.0065645| 0.0070897| 0.0067050| 0.0068665| 0.027208|
|2  |rowAlls(X,cols,rows)  | 0.010039| 0.0104760| 0.0112683| 0.0106965| 0.0109865| 0.020709|
|3  |rowAlls(X[cols,rows]) | 0.022133| 0.0226490| 0.0235040| 0.0229355| 0.0233820| 0.034008|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls(X,cols,rows)  | 1.624171| 1.595857| 1.589376| 1.595302| 1.600015| 0.7611364|
|3  |rowAlls(X[cols,rows]) | 3.580812| 3.450225| 3.315210| 3.420656| 3.405228| 1.2499265|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x10 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x10,benchmark.png)
![](figures/rowAlls_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 2.892| 3.1895| 3.39432| 3.3815| 3.5255|  4.442|
|2  |rowAlls_X_S | 6.181| 6.5645| 7.08974| 6.7050| 6.8665| 27.208|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 2.137275| 2.05816| 2.088707| 1.982848| 1.947667| 6.125169|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603401 32.3    1168576 62.5  1168576  62.5
Vcells 940225  7.2    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603395 32.3    1168576 62.5  1168576  62.5
Vcells 945308  7.3    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.008466| 0.0087985| 0.0092730| 0.0089850| 0.0092765| 0.017147|
|2  |colAlls(X,rows,cols)  | 0.009118| 0.0096420| 0.0101875| 0.0100065| 0.0101930| 0.018784|
|3  |colAlls(X[rows,cols]) | 0.023753| 0.0247490| 0.0256636| 0.0252490| 0.0257560| 0.058052|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X,rows,cols)  | 1.077014| 1.095869| 1.098618| 1.113689| 1.098798| 1.095469|
|3  |colAlls(X[rows,cols]) | 2.805693| 2.812866| 2.767563| 2.810128| 2.776478| 3.385549|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.011682| 0.0122465| 0.0128320| 0.0124675| 0.0127615| 0.025166|
|1  |rowAlls_X_S           | 0.014715| 0.0153560| 0.0160237| 0.0156040| 0.0158555| 0.025642|
|3  |rowAlls(X[cols,rows]) | 0.035160| 0.0360400| 0.0372809| 0.0365225| 0.0368625| 0.070516|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAlls_X_S           | 1.259630| 1.253909| 1.248722| 1.251574| 1.242448| 1.018914|
|3  |rowAlls(X[cols,rows]) | 3.009759| 2.942882| 2.905293| 2.929416| 2.888571| 2.802034|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 10x1000 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x1000,benchmark.png)
![](figures/rowAlls_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAlls_X_S |  8.466|  8.7985|  9.27301|  8.985|  9.2765| 17.147|
|2  |rowAlls_X_S | 14.715| 15.3560| 16.02366| 15.604| 15.8555| 25.642|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 1.738129| 1.745297| 1.727989| 1.736672| 1.709211| 1.495422|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603438 32.3    1168576 62.5  1168576  62.5
Vcells 962770  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  603432 32.3    1168576 62.5  1168576  62.5
Vcells 1012853  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls_X_S           | 0.009868| 0.0103895| 0.0110052| 0.010807| 0.0112340| 0.019626|
|2  |colAlls(X,rows,cols)  | 0.009812| 0.0110825| 0.0124418| 0.011660| 0.0122505| 0.057342|
|3  |colAlls(X[rows,cols]) | 0.180954| 0.1825400| 0.2004203| 0.184032| 0.1883665| 1.317051|


|   |expr                  |        min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------|----------:|---------:|---------:|--------:|---------:|---------:|
|1  |colAlls_X_S           |  1.0000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|2  |colAlls(X,rows,cols)  |  0.9943251|  1.066702|  1.130535|  1.07893|  1.090484|  2.921737|
|3  |colAlls(X[rows,cols]) | 18.3374544| 17.569662| 18.211420| 17.02896| 16.767536| 67.107460|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X,cols,rows)  | 0.037710| 0.0382690| 0.0393710| 0.0388390| 0.0394775| 0.056941|
|1  |rowAlls_X_S           | 0.038879| 0.0394770| 0.0406046| 0.0399200| 0.0403830| 0.063162|
|3  |rowAlls(X[cols,rows]) | 0.195129| 0.1965425| 0.2138363| 0.1993015| 0.2017055| 1.319553|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAlls(X,cols,rows)  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowAlls_X_S           | 1.031000| 1.031566| 1.031334| 1.027833| 1.022937|  1.109253|
|3  |rowAlls(X[cols,rows]) | 5.174463| 5.135815| 5.431316| 5.131479| 5.109379| 23.174040|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 100x1000 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x1000,benchmark.png)
![](figures/rowAlls_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|------:|------:|
|1  |colAlls_X_S |  9.868| 10.3895| 11.00520| 10.807| 11.234| 19.626|
|2  |rowAlls_X_S | 38.879| 39.4770| 40.60465| 39.920| 40.383| 63.162|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 3.939907| 3.799702| 3.689588| 3.693902| 3.594712| 3.218282|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 603473 32.3    1168576 62.5  1168576  62.5
Vcells 963318  7.4    2840284 21.7 46932326 358.1
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X,rows,cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows,cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  603467 32.3    1168576 62.5  1168576  62.5
Vcells 1013401  7.8    2840284 21.7 46932326 358.1
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X,cols,rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols,rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S           | 0.003592| 0.0039750| 0.0043709| 0.0041960| 0.0043505| 0.023701|
|2  |colAlls(X,rows,cols)  | 0.005256| 0.0055785| 0.0059776| 0.0058225| 0.0061040| 0.014496|
|3  |colAlls(X[rows,cols]) | 0.154672| 0.1554765| 0.1695451| 0.1559450| 0.1596055| 1.260765|


|   |expr                  |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAlls_X_S           |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |colAlls(X,rows,cols)  |  1.463252|  1.403396|  1.367587|  1.387631|  1.403057|  0.6116198|
|3  |colAlls(X[rows,cols]) | 43.060134| 39.113585| 38.789167| 37.165157| 36.686703| 53.1945909|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S           | 0.035258| 0.0356950| 0.0364614| 0.0359995| 0.0365545| 0.044827|
|2  |rowAlls(X,cols,rows)  | 0.042616| 0.0431415| 0.0444294| 0.0435065| 0.0443425| 0.072062|
|3  |rowAlls(X[cols,rows]) | 0.198897| 0.2005990| 0.2178168| 0.2028720| 0.2067740| 1.365245|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAlls(X,cols,rows)  | 1.208690| 1.208615| 1.218535| 1.208531| 1.213052|  1.607558|
|3  |rowAlls(X[cols,rows]) | 5.641188| 5.619807| 5.973905| 5.635412| 5.656595| 30.455864|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X,rows,cols)() and colAlls(X[rows,cols])() on 1000x100 data  as well as rowAlls_X_S(), rowAlls(X,cols,rows)() and rowAlls(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x100,benchmark.png)
![](figures/rowAlls_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAlls_X_S |  3.592|  3.975|  4.37094|  4.1960|  4.3505| 23.701|
|2  |rowAlls_X_S | 35.258| 35.695| 36.46138| 35.9995| 36.5545| 44.827|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 9.815702| 8.979874| 8.341771| 8.579481| 8.402368| 1.891355|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x100,benchmark.png)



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
Total processing time was 3.84 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAlls_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:07:14 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



