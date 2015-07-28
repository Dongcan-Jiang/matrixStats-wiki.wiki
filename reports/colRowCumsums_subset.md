





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks on subsetted computation

This report benchmark the performance of colCumsums() and rowCumsums() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614562 32.9    1168576 62.5  1168576  62.5
Vcells 946766  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613905 32.8    1168576 62.5  1168576  62.5
Vcells 945383  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.002463| 0.0027335| 0.0031240| 0.0028715| 0.0030395| 0.025395|
|2  |colCumsums(X,rows,cols)  | 0.002779| 0.0031075| 0.0033063| 0.0032585| 0.0034530| 0.004709|
|3  |colCummins(X[rows,cols]) | 0.003594| 0.0038925| 0.0041025| 0.0040325| 0.0042375| 0.007027|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.128299| 1.136821| 1.058345| 1.134773| 1.136042| 0.1854302|
|3  |colCummins(X[rows,cols]) | 1.459196| 1.423998| 1.313233| 1.404318| 1.394144| 0.2767080|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.002759| 0.003009| 0.0033798| 0.0031925| 0.0033845| 0.021777|
|2  |rowCumsums(X,cols,rows)  | 0.003167| 0.003418| 0.0036387| 0.0035590| 0.0037930| 0.005304|
|3  |rowCumsums(X[cols,rows]) | 0.004052| 0.004225| 0.0044813| 0.0044215| 0.0046360| 0.007831|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.147880| 1.135926| 1.076609| 1.114800| 1.120697| 0.2435597|
|3  |rowCumsums(X[cols,rows]) | 1.468648| 1.404121| 1.325921| 1.384965| 1.369774| 0.3595996|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums_X_S | 2.463| 2.7335| 3.12400| 2.8715| 3.0395| 25.395|
|2  |rowCumsums_X_S | 2.759| 3.0090| 3.37978| 3.1925| 3.3845| 21.777|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.120179| 1.100786| 1.081876| 1.111788| 1.113506| 0.857531|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613972 32.8    1168576 62.5  1168576  62.5
Vcells 949017  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613966 32.8    1168576 62.5  1168576  62.5
Vcells 954100  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.015079| 0.0157690| 0.0170432| 0.0163345| 0.0182170| 0.025982|
|2  |colCumsums(X,rows,cols)  | 0.020316| 0.0208440| 0.0223823| 0.0225450| 0.0232755| 0.047472|
|3  |colCummins(X[rows,cols]) | 0.033085| 0.0336915| 0.0356606| 0.0341720| 0.0385190| 0.039953|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.347304| 1.321834| 1.313271| 1.380208| 1.277680| 1.827111|
|3  |colCummins(X[rows,cols]) | 2.194111| 2.136565| 2.092365| 2.092014| 2.114454| 1.537718|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.015362| 0.0159490| 0.0163674| 0.0160960| 0.0162665| 0.024797|
|2  |rowCumsums(X,cols,rows)  | 0.018979| 0.0194475| 0.0198229| 0.0196475| 0.0198415| 0.022726|
|3  |rowCumsums(X[cols,rows]) | 0.031878| 0.0323195| 0.0332481| 0.0325360| 0.0328860| 0.058339|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.235451| 1.219355| 1.211118| 1.220645| 1.219777| 0.9164818|
|3  |rowCumsums(X[cols,rows]) | 2.075120| 2.026428| 2.031357| 2.021372| 2.021701| 2.3526636|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCumsums_X_S | 15.362| 15.949| 16.36742| 16.0960| 16.2665| 24.797|
|1  |colCumsums_X_S | 15.079| 15.769| 17.04320| 16.3345| 18.2170| 25.982|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 0.9815779| 0.988714| 1.041288| 1.014817| 1.119909| 1.047788|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614006 32.8    1168576 62.5  1168576  62.5
Vcells 949787  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614000 32.8    1168576 62.5  1168576  62.5
Vcells 954870  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums_X_S           | 0.012933| 0.0134325| 0.0136203| 0.0135785| 0.013773| 0.014962|
|2  |colCumsums(X,rows,cols)  | 0.018110| 0.0184195| 0.0186770| 0.0185755| 0.018783| 0.021147|
|3  |colCummins(X[rows,cols]) | 0.032874| 0.0335560| 0.0341206| 0.0337485| 0.033931| 0.058544|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.400294| 1.371264| 1.371258| 1.368008| 1.363755| 1.413381|
|3  |colCummins(X[rows,cols]) | 2.541870| 2.498120| 2.505124| 2.485437| 2.463588| 3.912846|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.017219| 0.0175310| 0.0180134| 0.0177225| 0.0179875| 0.038429|
|2  |rowCumsums(X,cols,rows)  | 0.022139| 0.0225535| 0.0229210| 0.0227090| 0.0229285| 0.036358|
|3  |rowCumsums(X[cols,rows]) | 0.032968| 0.0335630| 0.0339193| 0.0337560| 0.0340165| 0.038911|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.285731| 1.286493| 1.272446| 1.281365| 1.274691| 0.9461084|
|3  |rowCumsums(X[cols,rows]) | 1.914629| 1.914494| 1.883007| 1.904697| 1.891119| 1.0125426|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumsums_X_S | 12.933| 13.4325| 13.62032| 13.5785| 13.7730| 14.962|
|2  |rowCumsums_X_S | 17.219| 17.5310| 18.01336| 17.7225| 17.9875| 38.429|


|   |expr           |    min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums_X_S | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumsums_X_S | 1.3314| 1.305118| 1.322536| 1.305188| 1.305997| 2.56844|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614032 32.8    1168576 62.5  1168576  62.5
Vcells 950464  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614035 32.8    1168576 62.5  1168576  62.5
Vcells 955562  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.013940| 0.0143805| 0.0145921| 0.0144995| 0.0147485| 0.017802|
|2  |colCumsums(X,rows,cols)  | 0.020214| 0.0206850| 0.0209553| 0.0208820| 0.0210590| 0.026088|
|3  |colCummins(X[rows,cols]) | 0.029595| 0.0299745| 0.0305093| 0.0302275| 0.0305000| 0.055010|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.450072| 1.438406| 1.436065| 1.440188| 1.427874| 1.465453|
|3  |colCummins(X[rows,cols]) | 2.123027| 2.084385| 2.090804| 2.084727| 2.068007| 3.090102|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums_X_S           | 0.014053| 0.0143970| 0.0154042| 0.0147470| 0.016002| 0.024755|
|2  |rowCumsums(X,cols,rows)  | 0.017701| 0.0182370| 0.0198553| 0.0186160| 0.020270| 0.036716|
|3  |rowCumsums(X[cols,rows]) | 0.034315| 0.0348595| 0.0373854| 0.0353365| 0.038888| 0.059895|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.259589| 1.266722| 1.288958| 1.262358| 1.266717| 1.483175|
|3  |rowCumsums(X[cols,rows]) | 2.441827| 2.421303| 2.426968| 2.396182| 2.430196| 2.419511|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumsums_X_S | 13.940| 14.3805| 14.59214| 14.4995| 14.7485| 17.802|
|2  |rowCumsums_X_S | 14.053| 14.3970| 15.40417| 14.7470| 16.0020| 24.755|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.008106| 1.001147| 1.055648| 1.01707| 1.084992| 1.390574|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614078 32.8    1168576 62.5  1168576  62.5
Vcells 973027  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614072 32.8    1168576 62.5  1168576  62.5
Vcells 1023110  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.112862| 0.1163465| 0.1457101| 0.1173670| 0.1231655| 1.417521|
|2  |colCumsums(X,rows,cols)  | 0.157331| 0.1624435| 0.1807354| 0.1632215| 0.1726600| 1.453028|
|3  |colCummins(X[rows,cols]) | 0.283158| 0.2918630| 0.3265864| 0.2940215| 0.3103055| 1.553488|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.394012| 1.396204| 1.240377| 1.390693| 1.401854| 1.025049|
|3  |colCummins(X[rows,cols]) | 2.508887| 2.508567| 2.241344| 2.505146| 2.519419| 1.095919|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.121871| 0.1224530| 0.1357533| 0.1227045| 0.1231355| 1.346299|
|2  |rowCumsums(X,cols,rows)  | 0.151535| 0.1519970| 0.1658696| 0.1522335| 0.1540865| 1.384769|
|3  |rowCumsums(X[cols,rows]) | 0.280678| 0.2816875| 0.3211887| 0.2820675| 0.2824935| 1.560505|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.243405| 1.241268| 1.221846| 1.240651| 1.251357| 1.028575|
|3  |rowCumsums(X[cols,rows]) | 2.303075| 2.300372| 2.365974| 2.298754| 2.294168| 1.159107|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 112.862| 116.3465| 145.7101| 117.3670| 123.1655| 1417.521|
|2  |rowCumsums_X_S | 121.871| 122.4530| 135.7533| 122.7045| 123.1355| 1346.299|


|   |expr           |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCumsums_X_S | 1.079823| 1.052485| 0.9316672| 1.045477| 0.9997564| 0.9497559|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614113 32.8    1168576 62.5  1168576  62.5
Vcells 973677  7.5    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614107 32.8    1168576 62.5  1168576  62.5
Vcells 1023760  7.9    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.107734| 0.1088540| 0.1278913| 0.1116895| 0.1185165| 1.373763|
|2  |colCumsums(X,rows,cols)  | 0.148631| 0.1492810| 0.1832235| 0.1534520| 0.1640685| 1.485653|
|3  |colCummins(X[rows,cols]) | 0.265828| 0.2686635| 0.3082983| 0.2759950| 0.2944845| 1.590799|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.379611| 1.371387| 1.432651| 1.373916| 1.384351| 1.081448|
|3  |colCummins(X[rows,cols]) | 2.467448| 2.468109| 2.410628| 2.471092| 2.484755| 1.157987|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums_X_S           | 0.127192| 0.1278575| 0.1534850| 0.1281815| 0.128482| 1.390229|
|2  |rowCumsums(X,cols,rows)  | 0.164387| 0.1649330| 0.1689311| 0.1653300| 0.166810| 0.287158|
|3  |rowCumsums(X[cols,rows]) | 0.297761| 0.2996345| 0.3380806| 0.3001765| 0.300711| 1.553673|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.292432| 1.289975| 1.100636| 1.289812| 1.298314| 0.2065545|
|3  |rowCumsums(X[cols,rows]) | 2.341036| 2.343504| 2.202694| 2.341808| 2.340491| 1.1175662|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on integer+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 107.734| 108.8540| 127.8913| 111.6895| 118.5165| 1373.763|
|2  |rowCumsums_X_S | 127.192| 127.8575| 153.4850| 128.1815| 128.4820| 1390.229|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.180611| 1.174578| 1.200121| 1.147659| 1.084085| 1.011986|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614163 32.8    1168576 62.5  1168576  62.5
Vcells 1064666  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614148 32.8    1168576 62.5  1168576  62.5
Vcells 1064834  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.002459| 0.0026565| 0.0030022| 0.0027675| 0.0029650| 0.021307|
|2  |colCumsums(X,rows,cols)  | 0.002914| 0.0031125| 0.0032850| 0.0032540| 0.0034040| 0.004321|
|3  |colCummins(X[rows,cols]) | 0.003647| 0.0039395| 0.0041231| 0.0040800| 0.0042375| 0.007223|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.185035| 1.171654| 1.094202| 1.175790| 1.148061| 0.2027972|
|3  |colCummins(X[rows,cols]) | 1.483123| 1.482966| 1.373379| 1.474255| 1.429174| 0.3389966|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.002410| 0.0026975| 0.0030245| 0.0028220| 0.0029825| 0.021605|
|2  |rowCumsums(X,cols,rows)  | 0.002839| 0.0030420| 0.0031855| 0.0031385| 0.0032665| 0.004722|
|3  |rowCumsums(X[cols,rows]) | 0.003598| 0.0038640| 0.0040374| 0.0040080| 0.0041505| 0.007910|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.178008| 1.127711| 1.053228| 1.112154| 1.095222| 0.2185605|
|3  |rowCumsums(X[cols,rows]) | 1.492946| 1.432437| 1.334882| 1.420269| 1.391618| 0.3661190|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x10,benchmark.png)
![](figures/rowCumsums_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums_X_S | 2.459| 2.6565| 3.00215| 2.7675| 2.9650| 21.307|
|2  |rowCumsums_X_S | 2.410| 2.6975| 3.02453| 2.8220| 2.9825| 21.605|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 0.9800732| 1.015434| 1.007455| 1.019693| 1.005902| 1.013986|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614188 32.9    1168576 62.5  1168576  62.5
Vcells 1070493  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614182 32.9    1168576 62.5  1168576  62.5
Vcells 1080576  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.007107| 0.0075675| 0.0082024| 0.0077300| 0.0080895| 0.017125|
|2  |colCumsums(X,rows,cols)  | 0.011110| 0.0115780| 0.0124051| 0.0117445| 0.0120615| 0.038066|
|3  |colCummins(X[rows,cols]) | 0.023606| 0.0239940| 0.0373868| 0.0242350| 0.0246810| 1.301431|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumsums(X,rows,cols)  | 1.563247| 1.529964| 1.512379| 1.519340| 1.491007|  2.222832|
|3  |colCummins(X[rows,cols]) | 3.321514| 3.170664| 4.558048| 3.135188| 3.050992| 75.995971|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.007081| 0.0077905| 0.0079886| 0.007935| 0.0081275| 0.010648|
|2  |rowCumsums(X,cols,rows)  | 0.011337| 0.0117145| 0.0119888| 0.011888| 0.0120750| 0.014571|
|3  |rowCumsums(X[cols,rows]) | 0.023508| 0.0241495| 0.0375728| 0.024508| 0.0248195| 1.295347|


|   |expr                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.601045| 1.503690| 1.500748| 1.498173| 1.485697|   1.368426|
|3  |rowCumsums(X[cols,rows]) | 3.319870| 3.099865| 4.703315| 3.088595| 3.053768| 121.651672|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x100,benchmark.png)
![](figures/rowCumsums_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumsums_X_S | 7.107| 7.5675| 8.20236|  7.730| 8.0895| 17.125|
|2  |rowCumsums_X_S | 7.081| 7.7905| 7.98857|  7.935| 8.1275| 10.648|


|   |expr           |       min|       lq|      mean|  median|       uq|      max|
|:--|:--------------|---------:|--------:|---------:|-------:|--------:|--------:|
|1  |colCumsums_X_S | 1.0000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 0.9963416| 1.029468| 0.9739356| 1.02652| 1.004697| 0.621781|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614222 32.9    1168576 62.5  1168576  62.5
Vcells 1071778  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614216 32.9    1168576 62.5  1168576  62.5
Vcells 1081861  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.007384| 0.0076690| 0.0080214| 0.0078370| 0.0080370| 0.017747|
|2  |colCumsums(X,rows,cols)  | 0.011834| 0.0121175| 0.0127001| 0.0122760| 0.0124980| 0.022410|
|3  |colCummins(X[rows,cols]) | 0.029508| 0.0298315| 0.0446646| 0.0300435| 0.0305175| 1.303638|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumsums(X,rows,cols)  | 1.602654| 1.580063| 1.583279| 1.566416| 1.555058|  1.262749|
|3  |colCummins(X[rows,cols]) | 3.996208| 3.889881| 5.568193| 3.833546| 3.797126| 73.456810|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.009527| 0.0100210| 0.0231268| 0.0101735| 0.0105365| 1.265842|
|2  |rowCumsums(X,cols,rows)  | 0.014157| 0.0144890| 0.0148949| 0.0146180| 0.0148545| 0.030316|
|3  |rowCumsums(X[cols,rows]) | 0.027582| 0.0285345| 0.0289997| 0.0290355| 0.0294795| 0.031550|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X,cols,rows)  | 1.485987| 1.445864| 0.6440549| 1.436870| 1.409814| 0.0239493|
|3  |rowCumsums(X[cols,rows]) | 2.895140| 2.847470| 1.2539430| 2.854033| 2.797846| 0.0249241|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|     mean|  median|      uq|      max|
|:--|:--------------|-----:|------:|--------:|-------:|-------:|--------:|
|1  |colCumsums_X_S | 7.384|  7.669|  8.02139|  7.8370|  8.0370|   17.747|
|2  |rowCumsums_X_S | 9.527| 10.021| 23.12680| 10.1735| 10.5365| 1265.842|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |rowCumsums_X_S | 1.290222| 1.306689| 2.883141| 1.298137| 1.310999| 71.3271|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614257 32.9    1168576 62.5  1168576  62.5
Vcells 1071801  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614251 32.9    1168576 62.5  1168576  62.5
Vcells 1081884  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.008694| 0.0091130| 0.0218249| 0.0092555| 0.0094330| 1.259758|
|2  |colCumsums(X,rows,cols)  | 0.012902| 0.0132635| 0.0135344| 0.0134695| 0.0137455| 0.014944|
|3  |colCummins(X[rows,cols]) | 0.026810| 0.0276235| 0.0285521| 0.0281865| 0.0285400| 0.057244|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.484012| 1.455448| 0.6201361| 1.455297| 1.457172| 0.0118626|
|3  |colCummins(X[rows,cols]) | 3.083736| 3.031219| 1.3082325| 3.045378| 3.025549| 0.0454405|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.006939| 0.0075155| 0.0078176| 0.0077210| 0.0079695| 0.011206|
|2  |rowCumsums(X,cols,rows)  | 0.012157| 0.0125920| 0.0261632| 0.0128550| 0.0130365| 1.327566|
|3  |rowCumsums(X[cols,rows]) | 0.030578| 0.0308605| 0.0316806| 0.0310135| 0.0313930| 0.060310|


|   |expr                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.751982| 1.675471| 3.346712| 1.664940| 1.635799| 118.469213|
|3  |rowCumsums(X[cols,rows]) | 4.406687| 4.106247| 4.052471| 4.016772| 3.939143|   5.381938|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|     mean| median|     uq|      max|
|:--|:--------------|-----:|------:|--------:|------:|------:|--------:|
|2  |rowCumsums_X_S | 6.939| 7.5155|  7.81759| 7.7210| 7.9695|   11.206|
|1  |colCumsums_X_S | 8.694| 9.1130| 21.82492| 9.2555| 9.4330| 1259.758|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|1  |colCumsums_X_S | 1.252918| 1.212561| 2.791771| 1.198744| 1.183638| 112.4182|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614294 32.9    1168576 62.5  1168576  62.5
Vcells 1117127  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614288 32.9    1168576 62.5  1168576  62.5
Vcells 1217210  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.047253| 0.0489220| 0.0647577| 0.0502225| 0.0518895| 1.289817|
|2  |colCumsums(X,rows,cols)  | 0.087916| 0.0896450| 0.1592952| 0.0918405| 0.0947535| 1.412734|
|3  |colCummins(X[rows,cols]) | 0.230324| 0.2378925| 0.3229140| 0.2411275| 0.2467765| 1.557779|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X,rows,cols)  | 1.860538| 1.832407| 2.459865| 1.828672| 1.826063| 1.095298|
|3  |colCummins(X[rows,cols]) | 4.874273| 4.862690| 4.986497| 4.801185| 4.755808| 1.207752|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.039792| 0.0439005| 0.0583684| 0.0445765| 0.0458245| 1.276259|
|2  |rowCumsums(X,cols,rows)  | 0.081566| 0.0824345| 0.1597745| 0.0829040| 0.0837835| 1.391638|
|3  |rowCumsums(X[cols,rows]) | 0.228845| 0.2318240| 0.3044188| 0.2394575| 0.2429575| 1.592788|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 2.049809| 1.877758| 2.737344| 1.859814| 1.828356| 1.090404|
|3  |rowCumsums(X[cols,rows]) | 5.751030| 5.280669| 5.215472| 5.371833| 5.301913| 1.248013|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|      max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumsums_X_S | 39.792| 43.9005| 58.36842| 44.5765| 45.8245| 1276.259|
|1  |colCumsums_X_S | 47.253| 48.9220| 64.75769| 50.2225| 51.8895| 1289.817|


|   |expr           |    min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.1875| 1.114384| 1.109465| 1.126659| 1.132353| 1.010623|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614329 32.9    1168576 62.5  1168576  62.5
Vcells 1117150  8.6    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X,rows,cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows,cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614323 32.9    1168576 62.5  1168576  62.5
Vcells 1217233  9.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X,cols,rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols,rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S           | 0.046692| 0.047698| 0.0872694| 0.0483320| 0.0493140| 1.339055|
|2  |colCumsums(X,rows,cols)  | 0.081296| 0.082237| 0.1212606| 0.0827560| 0.0834105| 1.310661|
|3  |colCummins(X[rows,cols]) | 0.233498| 0.234789| 0.3138571| 0.2356175| 0.2403980| 1.571234|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X,rows,cols)  | 1.741112| 1.724118| 1.389497| 1.712240| 1.691416| 0.9787955|
|3  |colCummins(X[rows,cols]) | 5.000814| 4.922408| 3.596416| 4.874979| 4.874843| 1.1733902|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S           | 0.047350| 0.0506025| 0.0928501| 0.0521230| 0.0548970| 1.411318|
|2  |rowCumsums(X,cols,rows)  | 0.089800| 0.0911935| 0.1224144| 0.0943630| 0.0988770| 1.447430|
|3  |rowCumsums(X[cols,rows]) | 0.235115| 0.2397845| 0.3534519| 0.2477345| 0.2582775| 1.613801|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X,cols,rows)  | 1.896515| 1.802154| 1.318410| 1.810391| 1.801137| 1.025587|
|3  |rowCumsums(X[cols,rows]) | 4.965470| 4.738590| 3.806694| 4.752883| 4.704765| 1.143471|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X,rows,cols)() and colCummins(X[rows,cols])() on double+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X,cols,rows)() and rowCumsums(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|     uq|      max|
|:--|:--------------|------:|-------:|--------:|------:|------:|--------:|
|1  |colCumsums_X_S | 46.692| 47.6980| 87.26942| 48.332| 49.314| 1339.055|
|2  |rowCumsums_X_S | 47.350| 50.6025| 92.85008| 52.123| 54.897| 1411.318|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.014092| 1.060893| 1.063948| 1.078437| 1.113213| 1.053966|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6      magrittr_1.5     MASS_7.3-40      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.10.0   stringr_1.0.0    highr_0.5       
 [9] plyr_1.8.2       tools_3.2.1      grid_3.2.1       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-2 
[17] mime_0.3.1       labeling_0.3     stringi_0.4-1    scales_0.2.4    
[21] proto_0.3-10    
```
Total processing time was 8.22 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumsums_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:41:05 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



