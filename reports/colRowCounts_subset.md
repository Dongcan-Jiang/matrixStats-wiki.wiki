





[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks on subsetted computation

This report benchmark the performance of colCounts() and rowCounts() on subsetted computation.



## Data type "logical"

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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.004555| 0.0048845| 0.0054013| 0.0050585| 0.0052455| 0.035489|
|2  |colCounts(X,rows,cols)  | 0.005081| 0.0053450| 0.0056095| 0.0055685| 0.0057285| 0.010394|
|3  |colCounts(X[rows,cols]) | 0.006127| 0.0065740| 0.0067929| 0.0067535| 0.0069150| 0.010737|


|   |expr                    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.115477| 1.094278| 1.038548| 1.10082| 1.092079| 0.2928795|
|3  |colCounts(X[rows,cols]) | 1.345115| 1.345890| 1.257636| 1.33508| 1.318273| 0.3025445|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.005310| 0.0056260| 0.0061586| 0.0057885| 0.005987| 0.041684|
|2  |rowCounts(X,cols,rows)  | 0.005676| 0.0060845| 0.0065142| 0.0063130| 0.006469| 0.016925|
|3  |rowCounts(X[cols,rows]) | 0.006975| 0.0073570| 0.0076280| 0.0075345| 0.007692| 0.016584|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.068927| 1.081497| 1.057735| 1.090611| 1.080508| 0.4060311|
|3  |rowCounts(X[cols,rows]) | 1.313559| 1.307679| 1.238595| 1.301632| 1.284784| 0.3978505|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x10,benchmark.png)
![](figures/rowCounts_X_S,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|   mean| median|     uq|    max|
|:--|:-------------|-----:|------:|------:|------:|------:|------:|
|1  |colCounts_X_S | 4.555| 4.8845| 5.4013| 5.0585| 5.2455| 35.489|
|2  |rowCounts_X_S | 5.310| 5.6260| 6.1586| 5.7885| 5.9870| 41.684|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.165752| 1.151807| 1.140207| 1.144312| 1.141359| 1.174561|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.016337| 0.0173500| 0.0186786| 0.0181165| 0.0191835| 0.027822|
|2  |colCounts(X,rows,cols)  | 0.026804| 0.0291410| 0.0303206| 0.0299545| 0.0305465| 0.061315|
|3  |colCounts(X[rows,cols]) | 0.033011| 0.0341105| 0.0353063| 0.0345565| 0.0356335| 0.055922|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.640693| 1.679596| 1.623278| 1.653437| 1.592332| 2.203832|
|3  |colCounts(X[rows,cols]) | 2.020628| 1.966023| 1.890195| 1.907460| 1.857508| 2.009992|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.015942| 0.0164085| 0.0173343| 0.0167740| 0.0178325| 0.025179|
|2  |rowCounts(X,cols,rows)  | 0.023640| 0.0247750| 0.0265426| 0.0253100| 0.0271000| 0.040422|
|3  |rowCounts(X[cols,rows]) | 0.032865| 0.0337605| 0.0355250| 0.0343265| 0.0356845| 0.079039|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.482875| 1.509888| 1.531216| 1.508883| 1.519697| 1.605385|
|3  |rowCounts(X[cols,rows]) | 2.061536| 2.057501| 2.049404| 2.046411| 2.001094| 3.139084|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x100,benchmark.png)
![](figures/rowCounts_X_S,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCounts_X_S | 15.942| 16.4085| 17.33432| 16.7740| 17.8325| 25.179|
|1  |colCounts_X_S | 16.337| 17.3500| 18.67864| 18.1165| 19.1835| 27.822|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCounts_X_S | 1.024777| 1.057379| 1.077552| 1.080035| 1.07576| 1.104968|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.015750| 0.016527| 0.0176138| 0.0174395| 0.0183400| 0.025150|
|2  |colCounts(X,rows,cols)  | 0.028626| 0.030174| 0.0312356| 0.0306960| 0.0312200| 0.060257|
|3  |colCounts(X[rows,cols]) | 0.036115| 0.037100| 0.0388707| 0.0379375| 0.0392765| 0.074126|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.817524| 1.825740| 1.773362| 1.760142| 1.702290| 2.395905|
|3  |colCounts(X[rows,cols]) | 2.293016| 2.244811| 2.206835| 2.175378| 2.141576| 2.947356|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.015830| 0.0164915| 0.0175547| 0.0168775| 0.0173185| 0.051478|
|2  |rowCounts(X,cols,rows)  | 0.026543| 0.0281340| 0.0294446| 0.0289800| 0.0298950| 0.051015|
|3  |rowCounts(X[cols,rows]) | 0.031833| 0.0330615| 0.0342323| 0.0335240| 0.0341665| 0.050828|


|   |expr                    |      min|      lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.676753| 1.70597| 1.677309| 1.717079| 1.726189| 0.9910059|
|3  |rowCounts(X[cols,rows]) | 2.010929| 2.00476| 1.950041| 1.986313| 1.972832| 0.9873732|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x10,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|-----:|-------:|--------:|-------:|-------:|------:|
|2  |rowCounts_X_S | 15.83| 16.4915| 17.55466| 16.8775| 17.3185| 51.478|
|1  |colCounts_X_S | 15.75| 16.5270| 17.61376| 17.4395| 18.3400| 25.150|


|   |expr          |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts_X_S | 0.9949463| 1.002153| 1.003367| 1.033299| 1.058983| 0.4885582|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts_X_S           | 0.017717| 0.0192445| 0.0201838| 0.0198625| 0.021024| 0.028389|
|2  |colCounts(X,rows,cols)  | 0.029713| 0.0315790| 0.0325971| 0.0323440| 0.033107| 0.040910|
|3  |colCounts(X[rows,cols]) | 0.033469| 0.0352045| 0.0364614| 0.0360050| 0.036742| 0.074954|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.67709| 1.640936| 1.615017| 1.628395| 1.574724| 1.441051|
|3  |colCounts(X[rows,cols]) | 1.88909| 1.829328| 1.806471| 1.812712| 1.747622| 2.640248|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.015752| 0.016336| 0.0170080| 0.0165995| 0.0169760| 0.025899|
|2  |rowCounts(X,cols,rows)  | 0.023210| 0.024635| 0.0258672| 0.0254725| 0.0262435| 0.036284|
|3  |rowCounts(X[cols,rows]) | 0.036332| 0.036933| 0.0381025| 0.0372155| 0.0377065| 0.074917|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.473464| 1.508019| 1.520886| 1.534534| 1.545918| 1.400981|
|3  |rowCounts(X[cols,rows]) | 2.306501| 2.260835| 2.240269| 2.241965| 2.221165| 2.892660|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowCounts_X_S | 15.752| 16.3360| 17.00801| 16.5995| 16.976| 25.899|
|1  |colCounts_X_S | 17.717| 19.2445| 20.18378| 19.8625| 21.024| 28.389|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts_X_S | 1.124746| 1.178042| 1.186722| 1.196572| 1.238454| 1.096143|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S           | 0.202513| 0.2097760| 0.2326108| 0.214300| 0.2355065| 1.413736|
|2  |colCounts(X,rows,cols)  | 0.267982| 0.2716110| 0.2879883| 0.279207| 0.3050725| 0.385829|
|3  |colCounts(X[rows,cols]) | 0.367360| 0.3737395| 0.3958071| 0.384819| 0.4179775| 0.526267|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.323283| 1.294767| 1.238069| 1.302879| 1.295389| 0.2729145|
|3  |colCounts(X[rows,cols]) | 1.814007| 1.781612| 1.701585| 1.795702| 1.774802| 0.3722527|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.201335| 0.2052705| 0.2122186| 0.2085505| 0.2197555| 0.257849|
|2  |rowCounts(X,cols,rows)  | 0.281938| 0.2850085| 0.2945650| 0.2920235| 0.2974875| 0.343829|
|3  |rowCounts(X[cols,rows]) | 0.351913| 0.3545115| 0.3777363| 0.3621290| 0.3702365| 1.493736|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.400343| 1.388453| 1.388026| 1.400253| 1.353720| 1.333451|
|3  |rowCounts(X[cols,rows]) | 1.747898| 1.727046| 1.779940| 1.736409| 1.684766| 5.793065|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 201.335| 205.2705| 212.2186| 208.5505| 219.7555|  257.849|
|1  |colCounts_X_S | 202.513| 209.7760| 232.6108| 214.3000| 235.5065| 1413.736|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts_X_S | 1.005851| 1.021949| 1.096091| 1.027569| 1.071675| 5.482806|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.200493| 0.2044880| 0.2094248| 0.2074545| 0.2104785| 0.257102|
|2  |colCounts(X,rows,cols)  | 0.259229| 0.2609695| 0.2672804| 0.2619400| 0.2689915| 0.328812|
|3  |colCounts(X[rows,cols]) | 0.352174| 0.3568415| 0.3746827| 0.3590630| 0.3675020| 1.510638|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.292958| 1.276209| 1.276259| 1.262638| 1.278000| 1.278917|
|3  |colCounts(X[rows,cols]) | 1.756540| 1.745049| 1.789104| 1.730804| 1.746031| 5.875637|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|     max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|-------:|
|1  |rowCounts_X_S           | 0.204566| 0.2088600| 0.2129338| 0.2115045| 0.2153050| 0.24748|
|2  |rowCounts(X,cols,rows)  | 0.291102| 0.2940780| 0.3043864| 0.3005215| 0.3034115| 0.40221|
|3  |rowCounts(X[cols,rows]) | 0.368859| 0.3739395| 0.3940598| 0.3808280| 0.3847810| 1.52627|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.423022| 1.408015| 1.429488| 1.420875| 1.409217| 1.625222|
|3  |rowCounts(X[cols,rows]) | 1.803130| 1.790383| 1.850621| 1.800567| 1.787144| 6.167246|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x100,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 200.493| 204.488| 209.4248| 207.4545| 210.4785| 257.102|
|2  |rowCounts_X_S | 204.566| 208.860| 212.9338| 211.5045| 215.3050| 247.480|


|   |expr          |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.020315| 1.02138| 1.016755| 1.019522| 1.022931| 0.9625752|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.004559| 0.0048685| 0.0052914| 0.0050285| 0.0052145| 0.028872|
|2  |colCounts(X,rows,cols)  | 0.005079| 0.0052535| 0.0054608| 0.0054345| 0.0056105| 0.006790|
|3  |colCounts(X[rows,cols]) | 0.006051| 0.0064635| 0.0066578| 0.0066425| 0.0067625| 0.009174|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.114060| 1.079080| 1.032022| 1.080740| 1.075942| 0.2351759|
|3  |colCounts(X[rows,cols]) | 1.327265| 1.327616| 1.258238| 1.320971| 1.296865| 0.3177473|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.004709| 0.005005| 0.0054104| 0.0051330| 0.0052655| 0.029034|
|2  |rowCounts(X,cols,rows)  | 0.005092| 0.005411| 0.0055899| 0.0055705| 0.0057105| 0.007460|
|3  |rowCounts(X[cols,rows]) | 0.006214| 0.006583| 0.0068187| 0.0067750| 0.0069255| 0.010419|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.081334| 1.081119| 1.033171| 1.085233| 1.084512| 0.2569401|
|3  |rowCounts(X[cols,rows]) | 1.319601| 1.315285| 1.260276| 1.319891| 1.315260| 0.3588551|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x10,benchmark.png)
![](figures/rowCounts_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 4.559| 4.8685| 5.29135| 5.0285| 5.2145| 28.872|
|2  |rowCounts_X_S | 4.709| 5.0050| 5.41045| 5.1330| 5.2655| 29.034|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts_X_S | 1.032902| 1.028037| 1.022508| 1.020782| 1.00978| 1.005611|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts_X_S           | 0.011057| 0.0113645| 0.0115426| 0.0115035| 0.011679| 0.013145|
|2  |colCounts(X,rows,cols)  | 0.016076| 0.0164030| 0.0168501| 0.0165735| 0.016684| 0.045136|
|3  |colCounts(X[rows,cols]) | 0.027037| 0.0275115| 0.0278147| 0.0276785| 0.028040| 0.030364|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.453921| 1.443354| 1.459814| 1.440735| 1.428547| 3.433701|
|3  |colCounts(X[rows,cols]) | 2.445238| 2.420828| 2.409735| 2.406094| 2.400891| 2.309928|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012435| 0.0128350| 0.0131119| 0.0129830| 0.0131995| 0.021236|
|2  |rowCounts(X,cols,rows)  | 0.017563| 0.0179365| 0.0181079| 0.0180470| 0.0181660| 0.021969|
|3  |rowCounts(X[cols,rows]) | 0.028579| 0.0290820| 0.0297666| 0.0292655| 0.0295170| 0.058546|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.412384| 1.397468| 1.381029| 1.390049| 1.376264| 1.034517|
|3  |rowCounts(X[cols,rows]) | 2.298271| 2.265836| 2.270199| 2.254140| 2.236221| 2.756922|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x100,benchmark.png)
![](figures/rowCounts_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 11.057| 11.3645| 11.54265| 11.5035| 11.6790| 13.145|
|2  |rowCounts_X_S | 12.435| 12.8350| 13.11190| 12.9830| 13.1995| 21.236|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.124627| 1.129394| 1.135952| 1.128613| 1.130191| 1.615519|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.010346| 0.0107020| 0.0109757| 0.0108675| 0.0110660| 0.019161|
|2  |colCounts(X,rows,cols)  | 0.015888| 0.0162240| 0.0164366| 0.0163750| 0.0165175| 0.019557|
|3  |colCounts(X[rows,cols]) | 0.030855| 0.0312885| 0.0319661| 0.0315045| 0.0318640| 0.061419|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.535666| 1.515978| 1.497550| 1.506786| 1.492635| 1.020667|
|3  |colCounts(X[rows,cols]) | 2.982312| 2.923612| 2.912449| 2.898965| 2.879451| 3.205417|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012099| 0.0124695| 0.0129331| 0.0126240| 0.0127560| 0.036128|
|2  |rowCounts(X,cols,rows)  | 0.018319| 0.0186855| 0.0189482| 0.0188290| 0.0189560| 0.031185|
|3  |rowCounts(X[cols,rows]) | 0.028316| 0.0286590| 0.0290270| 0.0287795| 0.0290295| 0.042632|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.514092| 1.498496| 1.465088| 1.491524| 1.486046| 0.8631809|
|3  |rowCounts(X[cols,rows]) | 2.340359| 2.298328| 2.244388| 2.279745| 2.275753| 1.1800266|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x10,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts_X_S | 10.346| 10.7020| 10.97569| 10.8675| 11.066| 19.161|
|2  |rowCounts_X_S | 12.099| 12.4695| 12.93315| 12.6240| 12.756| 36.128|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts_X_S | 1.169437| 1.165156| 1.178345| 1.161629| 1.15272| 1.885497|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S           | 0.011301| 0.0116690| 0.0119044| 0.011785| 0.0119315| 0.020369|
|2  |colCounts(X,rows,cols)  | 0.017695| 0.0180185| 0.0183497| 0.018150| 0.0182630| 0.026802|
|3  |colCounts(X[rows,cols]) | 0.026994| 0.0276460| 0.0284754| 0.027794| 0.0280220| 0.059139|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.565791| 1.544134| 1.541418| 1.540093| 1.530654| 1.315823|
|3  |colCounts(X[rows,cols]) | 2.388638| 2.369183| 2.392008| 2.358422| 2.348573| 2.903383|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012476| 0.0127760| 0.0129593| 0.012908| 0.0130750| 0.014940|
|2  |rowCounts(X,cols,rows)  | 0.018135| 0.0183575| 0.0185064| 0.018439| 0.0186290| 0.020021|
|3  |rowCounts(X[cols,rows]) | 0.032896| 0.0332795| 0.0338594| 0.033473| 0.0336925| 0.062838|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.453591| 1.436874| 1.428034| 1.428494| 1.424780| 1.340094|
|3  |rowCounts(X[cols,rows]) | 2.636742| 2.604845| 2.612739| 2.593198| 2.576864| 4.206024|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean| median|      uq|    max|
|:--|:-------------|------:|------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 11.301| 11.669| 11.90441| 11.785| 11.9315| 20.369|
|2  |rowCounts_X_S | 12.476| 12.776| 12.95933| 12.908| 13.0750| 14.940|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.103973| 1.094867| 1.088616| 1.095291| 1.095839| 0.7334675|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S           | 0.066854| 0.0673355| 0.0681925| 0.067631| 0.0686350| 0.078411|
|2  |colCounts(X,rows,cols)  | 0.114653| 0.1149125| 0.1176716| 0.115087| 0.1178325| 0.210587|
|3  |colCounts(X[rows,cols]) | 0.229337| 0.2306560| 0.2456397| 0.231110| 0.2359950| 1.367884|


|   |expr                    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.000000|
|2  |colCounts(X,rows,cols)  | 1.714976| 1.706566| 1.725579| 1.70169| 1.716799|  2.685682|
|3  |colCounts(X[rows,cols]) | 3.430416| 3.425474| 3.602149| 3.41722| 3.438406| 17.445052|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.077098| 0.0775360| 0.0785520| 0.0777465| 0.078461| 0.102847|
|2  |rowCounts(X,cols,rows)  | 0.121000| 0.1213115| 0.1229855| 0.1215300| 0.122898| 0.169682|
|3  |rowCounts(X[cols,rows]) | 0.226944| 0.2275200| 0.2435627| 0.2278045| 0.230009| 1.442529|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCounts(X,cols,rows)  | 1.569431| 1.564583| 1.565657| 1.563157| 1.566358|  1.649849|
|3  |rowCounts(X[cols,rows]) | 2.943578| 2.934379| 3.100654| 2.930093| 2.931507| 14.025971|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colCounts_X_S | 66.854| 67.3355| 68.19253| 67.6310| 68.635|  78.411|
|2  |rowCounts_X_S | 77.098| 77.5360| 78.55204| 77.7465| 78.461| 102.847|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCounts_X_S | 1.153229| 1.151488| 1.151916| 1.149569| 1.143163| 1.31164|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.063133| 0.063516| 0.0643806| 0.0637210| 0.0640060| 0.088487|
|2  |colCounts(X,rows,cols)  | 0.107037| 0.107306| 0.1086308| 0.1075195| 0.1080505| 0.144647|
|3  |colCounts(X[rows,cols]) | 0.213793| 0.214123| 0.2292584| 0.2144350| 0.2188570| 1.366428|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCounts(X,rows,cols)  | 1.695421| 1.689433| 1.687322| 1.687348| 1.688131|  1.634669|
|3  |colCounts(X[rows,cols]) | 3.386391| 3.371166| 3.560988| 3.365217| 3.419320| 15.442133|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.080511| 0.0810900| 0.0830652| 0.0814030| 0.0833665| 0.130790|
|2  |rowCounts(X,cols,rows)  | 0.128612| 0.1289380| 0.1317993| 0.1292475| 0.1326580| 0.221160|
|3  |rowCounts(X[cols,rows]) | 0.243284| 0.2448545| 0.2603596| 0.2455840| 0.2515250| 1.374478|


|   |expr                    |      min|      lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCounts(X,cols,rows)  | 1.597446| 1.59006| 1.586698| 1.587749| 1.591263|  1.690955|
|3  |rowCounts(X[cols,rows]) | 3.021749| 3.01954| 3.134402| 3.016891| 3.017099| 10.509045|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x100,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean| median|      uq|     max|
|:--|:-------------|------:|------:|--------:|------:|-------:|-------:|
|1  |colCounts_X_S | 63.133| 63.516| 64.38057| 63.721| 64.0060|  88.487|
|2  |rowCounts_X_S | 80.511| 81.090| 83.06518| 81.403| 83.3665| 130.790|


|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowCounts_X_S | 1.27526| 1.276686| 1.290221| 1.277491| 1.30248| 1.47807|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S           | 0.004634| 0.0048710| 0.0053099| 0.005087| 0.0052470| 0.028861|
|2  |colCounts(X,rows,cols)  | 0.005092| 0.0053700| 0.0055633| 0.005587| 0.0057345| 0.006747|
|3  |colCounts(X[rows,cols]) | 0.006230| 0.0065975| 0.0067916| 0.006750| 0.0069510| 0.009245|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.098835| 1.102443| 1.047736| 1.098290| 1.092910| 0.2337757|
|3  |colCounts(X[rows,cols]) | 1.344411| 1.354445| 1.279056| 1.326912| 1.324757| 0.3203285|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.005292| 0.0055540| 0.0061959| 0.0057390| 0.0059195| 0.040962|
|2  |rowCounts(X,cols,rows)  | 0.005599| 0.0059700| 0.0061552| 0.0061345| 0.0063095| 0.007712|
|3  |rowCounts(X[cols,rows]) | 0.007048| 0.0073915| 0.0076442| 0.0075590| 0.0077560| 0.014032|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.058012| 1.074901| 0.9934343| 1.068914| 1.065884| 0.1882721|
|3  |rowCounts(X[cols,rows]) | 1.331822| 1.330843| 1.2337573| 1.317128| 1.310246| 0.3425614|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x10,benchmark.png)
![](figures/rowCounts_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 4.634| 4.871| 5.30986|  5.087| 5.2470| 28.861|
|2  |rowCounts_X_S | 5.292| 5.554| 6.19587|  5.739| 5.9195| 40.962|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.141994| 1.140218| 1.166861| 1.12817| 1.128168| 1.419285|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.025241| 0.0256665| 0.0270212| 0.0258930| 0.0271335| 0.046710|
|2  |colCounts(X,rows,cols)  | 0.030286| 0.0306975| 0.0321351| 0.0309835| 0.0324435| 0.063264|
|3  |colCounts(X[rows,cols]) | 0.042615| 0.0432560| 0.0458487| 0.0440315| 0.0457690| 0.063521|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.199873| 1.196014| 1.189255| 1.196597| 1.195699| 1.354399|
|3  |colCounts(X[rows,cols]) | 1.688325| 1.685310| 1.696768| 1.700517| 1.686808| 1.359902|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.026726| 0.0269610| 0.0272585| 0.0270940| 0.0272410| 0.036539|
|2  |rowCounts(X,cols,rows)  | 0.030036| 0.0304225| 0.0308634| 0.0305530| 0.0306905| 0.049661|
|3  |rowCounts(X[cols,rows]) | 0.044021| 0.0444475| 0.0451066| 0.0446695| 0.0449990| 0.076878|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.123849| 1.128389| 1.132248| 1.127667| 1.126629| 1.359123|
|3  |rowCounts(X[cols,rows]) | 1.647123| 1.648585| 1.654775| 1.648686| 1.651885| 2.103998|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x100,benchmark.png)
![](figures/rowCounts_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 25.241| 25.6665| 27.02118| 25.893| 27.1335| 46.710|
|2  |rowCounts_X_S | 26.726| 26.9610| 27.25847| 27.094| 27.2410| 36.539|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.058833| 1.050435| 1.008782| 1.046383| 1.003962| 0.7822522|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S           | 0.023866| 0.0242150| 0.0251787| 0.024424| 0.0249015| 0.043674|
|2  |colCounts(X,rows,cols)  | 0.029407| 0.0297055| 0.0303417| 0.029902| 0.0305980| 0.038887|
|3  |colCounts(X[rows,cols]) | 0.046004| 0.0465785| 0.0481106| 0.047388| 0.0482575| 0.077555|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.232171| 1.226740| 1.205053| 1.224288| 1.228761| 0.8903925|
|3  |colCounts(X[rows,cols]) | 1.927596| 1.923539| 1.910766| 1.940223| 1.937936| 1.7757705|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.026655| 0.0269390| 0.0279366| 0.027054| 0.0273750| 0.052865|
|2  |rowCounts(X,cols,rows)  | 0.030736| 0.0310590| 0.0321252| 0.031201| 0.0319125| 0.053138|
|3  |rowCounts(X[cols,rows]) | 0.044748| 0.0460305| 0.0471351| 0.046524| 0.0471580| 0.064752|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.153104| 1.152938| 1.149932| 1.153286| 1.165753| 1.005164|
|3  |rowCounts(X[cols,rows]) | 1.678784| 1.708694| 1.687219| 1.719672| 1.722667| 1.224856|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x10,benchmark.png)
![](figures/rowCounts_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean| median|      uq|    max|
|:--|:-------------|------:|------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 23.866| 24.215| 25.17871| 24.424| 24.9015| 43.674|
|2  |rowCounts_X_S | 26.655| 26.939| 27.93657| 27.054| 27.3750| 52.865|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.116861| 1.112492| 1.109531| 1.107681| 1.099331| 1.210446|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.025651| 0.0259250| 0.0265045| 0.0261630| 0.0267230| 0.037215|
|2  |colCounts(X,rows,cols)  | 0.032439| 0.0327505| 0.0339281| 0.0333440| 0.0338795| 0.070783|
|3  |colCounts(X[rows,cols]) | 0.043741| 0.0451005| 0.0462038| 0.0454715| 0.0462855| 0.079414|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.264629| 1.263279| 1.280087| 1.274472| 1.267803| 1.902002|
|3  |colCounts(X[rows,cols]) | 1.705236| 1.739653| 1.743243| 1.738008| 1.732047| 2.133925|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.025852| 0.0262425| 0.0267723| 0.0263750| 0.0267195| 0.038530|
|2  |rowCounts(X,cols,rows)  | 0.029933| 0.0303375| 0.0309107| 0.0305405| 0.0308855| 0.044788|
|3  |rowCounts(X[cols,rows]) | 0.048005| 0.0484665| 0.0494161| 0.0486975| 0.0491915| 0.080138|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.157860| 1.156045| 1.154577| 1.157934| 1.155916| 1.162419|
|3  |rowCounts(X[cols,rows]) | 1.856916| 1.846871| 1.845790| 1.846351| 1.841034| 2.079886|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x1000,benchmark.png)
![](figures/rowCounts_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 25.651| 25.9250| 26.50452| 26.163| 26.7230| 37.215|
|2  |rowCounts_X_S | 25.852| 26.2425| 26.77231| 26.375| 26.7195| 38.530|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.007836| 1.012247| 1.010104| 1.008103| 0.999869| 1.035335|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.202519| 0.202961| 0.2114253| 0.2084180| 0.2197375| 0.283354|
|2  |colCounts(X,rows,cols)  | 0.246207| 0.246736| 0.2602113| 0.2534315| 0.2617295| 0.378768|
|3  |colCounts(X[rows,cols]) | 0.374805| 0.377092| 0.4147525| 0.3863580| 0.4091210| 1.511596|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.215723| 1.215682| 1.230748| 1.215977| 1.191101| 1.336731|
|3  |colCounts(X[rows,cols]) | 1.850715| 1.857953| 1.961697| 1.853765| 1.861862| 5.334656|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.212293| 0.2128115| 0.2194866| 0.2186475| 0.2190205| 0.272756|
|2  |rowCounts(X,cols,rows)  | 0.241059| 0.2416410| 0.2492022| 0.2482780| 0.2487000| 0.315285|
|3  |rowCounts(X[cols,rows]) | 0.388768| 0.3896760| 0.4392026| 0.4002855| 0.4226050| 1.584145|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.135501| 1.135470| 1.135387| 1.135517| 1.135510| 1.155923|
|3  |rowCounts(X[cols,rows]) | 1.831280| 1.831085| 2.001045| 1.830734| 1.929523| 5.807920|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x1000,benchmark.png)
![](figures/rowCounts_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 202.519| 202.9610| 211.4253| 208.4180| 219.7375| 283.354|
|2  |rowCounts_X_S | 212.293| 212.8115| 219.4866| 218.6475| 219.0205| 272.756|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.048262| 1.048534| 1.038128| 1.049082| 0.996737| 0.962598|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.198469| 0.198726| 0.2027264| 0.1992105| 0.2044165| 0.250306|
|2  |colCounts(X,rows,cols)  | 0.240973| 0.241347| 0.2485958| 0.2417060| 0.2483430| 0.328943|
|3  |colCounts(X[rows,cols]) | 0.374743| 0.375581| 0.4035150| 0.3761210| 0.3862735| 1.508326|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.214159| 1.214471| 1.226263| 1.213320| 1.214887| 1.314164|
|3  |colCounts(X[rows,cols]) | 1.888169| 1.889944| 1.990442| 1.888058| 1.889639| 6.025928|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.215944| 0.2163025| 0.2205421| 0.2165075| 0.2224875| 0.285162|
|2  |rowCounts(X,cols,rows)  | 0.245065| 0.2454345| 0.2516561| 0.2456770| 0.2523945| 0.439191|
|3  |rowCounts(X[cols,rows]) | 0.391146| 0.3927945| 0.4355689| 0.3939905| 0.4049730| 1.538444|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.134854| 1.134682| 1.141080| 1.134727| 1.134421| 1.540146|
|3  |rowCounts(X[cols,rows]) | 1.811331| 1.815950| 1.974992| 1.819754| 1.820206| 5.394983|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x100,benchmark.png)
![](figures/rowCounts_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 198.469| 198.7260| 202.7264| 199.2105| 204.4165| 250.306|
|2  |rowCounts_X_S | 215.944| 216.3025| 220.5421| 216.5075| 222.4875| 285.162|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.088049| 1.088446| 1.087881| 1.086828| 1.088403| 1.139254|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x100,benchmark.png)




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
Total processing time was 12.13 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCounts_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-08-18 15:08:48 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



