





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
|1  |colCounts_X_S           | 0.004517| 0.0048095| 0.0053310| 0.0049975| 0.0051850| 0.034931|
|2  |colCounts(X,rows,cols)  | 0.004872| 0.0052235| 0.0054690| 0.0054020| 0.0056725| 0.006966|
|3  |colCounts(X[rows,cols]) | 0.006149| 0.0064070| 0.0066484| 0.0066080| 0.0067510| 0.009446|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.078592| 1.086080| 1.025900| 1.080941| 1.094021| 0.1994217|
|3  |colCounts(X[rows,cols]) | 1.361302| 1.332155| 1.247138| 1.322261| 1.302025| 0.2704188|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.004546| 0.0048635| 0.0053192| 0.0050205| 0.0052365| 0.029512|
|2  |rowCounts(X,cols,rows)  | 0.005045| 0.0054240| 0.0056192| 0.0055605| 0.0057515| 0.007410|
|3  |rowCounts(X[cols,rows]) | 0.006068| 0.0065020| 0.0067447| 0.0066750| 0.0068870| 0.010800|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.109767| 1.115246| 1.056397| 1.107559| 1.098348| 0.2510843|
|3  |rowCounts(X[cols,rows]) | 1.334800| 1.336897| 1.267981| 1.329549| 1.315191| 0.3659528|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x10,benchmark.png)
![](figures/rowCounts_X_S,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 4.517| 4.8095| 5.33096| 4.9975| 5.1850| 34.931|
|2  |rowCounts_X_S | 4.546| 4.8635| 5.31922| 5.0205| 5.2365| 29.512|


|   |expr          |     min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.00642| 1.011228| 0.9977978| 1.004602| 1.009932| 0.8448656|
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
|1  |colCounts_X_S           | 0.017126| 0.0179955| 0.0187883| 0.0184545| 0.0191485| 0.028062|
|2  |colCounts(X,rows,cols)  | 0.020162| 0.0216300| 0.0230530| 0.0221360| 0.0230260| 0.061738|
|3  |colCounts(X[rows,cols]) | 0.033395| 0.0343125| 0.0349683| 0.0347050| 0.0353960| 0.040521|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.177274| 1.201967| 1.226988| 1.199491| 1.202496| 2.200057|
|3  |colCounts(X[rows,cols]) | 1.949959| 1.906727| 1.861176| 1.880571| 1.848500| 1.443981|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.016759| 0.0187800| 0.0196940| 0.0195195| 0.0203980| 0.024567|
|2  |rowCounts(X,cols,rows)  | 0.028245| 0.0302480| 0.0310302| 0.0309830| 0.0316115| 0.037045|
|3  |rowCounts(X[cols,rows]) | 0.033085| 0.0355055| 0.0367968| 0.0363345| 0.0373370| 0.072794|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.685363| 1.610650| 1.575614| 1.587284| 1.549735| 1.507917|
|3  |rowCounts(X[cols,rows]) | 1.974163| 1.890602| 1.868423| 1.861446| 1.830425| 2.963081|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x100,benchmark.png)
![](figures/rowCounts_X_S,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 17.126| 17.9955| 18.78827| 18.4545| 19.1485| 28.062|
|2  |rowCounts_X_S | 16.759| 18.7800| 19.69403| 19.5195| 20.3980| 24.567|


|   |expr          |       min|       lq|     mean|  median|       uq|       max|
|:--|:-------------|---------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCounts_X_S | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 0.9785706| 1.043594| 1.048209| 1.05771| 1.065253| 0.8754544|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.019575| 0.0202720| 0.0209113| 0.0206050| 0.0209165| 0.035033|
|2  |colCounts(X,rows,cols)  | 0.021277| 0.0223085| 0.0237880| 0.0232755| 0.0243635| 0.036654|
|3  |colCounts(X[rows,cols]) | 0.040976| 0.0415740| 0.0424424| 0.0418795| 0.0424155| 0.077328|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.086948| 1.100459| 1.137564| 1.129604| 1.164798| 1.046271|
|3  |colCounts(X[rows,cols]) | 2.093282| 2.050809| 2.029640| 2.032492| 2.027849| 2.207290|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.016444| 0.018022| 0.0194188| 0.0189880| 0.0198795| 0.051921|
|2  |rowCounts(X,cols,rows)  | 0.030279| 0.032161| 0.0331738| 0.0330680| 0.0337175| 0.050809|
|3  |rowCounts(X[cols,rows]) | 0.032869| 0.034800| 0.0361714| 0.0356015| 0.0366560| 0.054069|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.841340| 1.784541| 1.708332| 1.741521| 1.696094| 0.9785828|
|3  |rowCounts(X[cols,rows]) | 1.998845| 1.930973| 1.862695| 1.874947| 1.843910| 1.0413705|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x10,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean| median|      uq|    max|
|:--|:-------------|------:|------:|--------:|------:|-------:|------:|
|2  |rowCounts_X_S | 16.444| 18.022| 19.41884| 18.988| 19.8795| 51.921|
|1  |colCounts_X_S | 19.575| 20.272| 20.91132| 20.605| 20.9165| 35.033|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts_X_S | 1.190404| 1.124847| 1.076857| 1.085159| 1.052164| 0.6747366|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.017309| 0.0186715| 0.0192551| 0.0189780| 0.0195025| 0.027728|
|2  |colCounts(X,rows,cols)  | 0.025497| 0.0268355| 0.0280694| 0.0275880| 0.0287075| 0.039607|
|3  |colCounts(X[rows,cols]) | 0.033766| 0.0351405| 0.0361774| 0.0355145| 0.0362445| 0.077148|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.473049| 1.437244| 1.457768| 1.453683| 1.471991| 1.428412|
|3  |colCounts(X[rows,cols]) | 1.950777| 1.882040| 1.878850| 1.871351| 1.858454| 2.782314|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.017664| 0.0190205| 0.0201765| 0.0198460| 0.0211635| 0.026182|
|2  |rowCounts(X,cols,rows)  | 0.029216| 0.0311110| 0.0319552| 0.0319295| 0.0326790| 0.036942|
|3  |rowCounts(X[cols,rows]) | 0.038418| 0.0398835| 0.0412102| 0.0405230| 0.0418150| 0.074803|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.653986| 1.635656| 1.583782| 1.608863| 1.544121| 1.410969|
|3  |rowCounts(X[cols,rows]) | 2.174932| 2.096869| 2.042484| 2.041872| 1.975807| 2.857039|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 17.309| 18.6715| 19.25506| 18.978| 19.5025| 27.728|
|2  |rowCounts_X_S | 17.664| 19.0205| 20.17651| 19.846| 21.1635| 26.182|


|   |expr          |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.02051| 1.018692| 1.047855| 1.045737| 1.085169| 0.9442441|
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



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.202652| 0.205388| 0.2196946| 0.2068435| 0.2092720| 1.404040|
|2  |colCounts(X,rows,cols)  | 0.275898| 0.278541| 0.2817047| 0.2795670| 0.2803535| 0.375732|
|3  |colCounts(X[rows,cols]) | 0.374018| 0.377428| 0.3849089| 0.3798495| 0.3962745| 0.419889|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.361437| 1.356170| 1.282256| 1.351587| 1.339661| 0.2676078|
|3  |colCounts(X[rows,cols]) | 1.845617| 1.837634| 1.752018| 1.836410| 1.893586| 0.2990577|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.199590| 0.2015610| 0.2042754| 0.2036555| 0.2053585| 0.252624|
|2  |rowCounts(X,cols,rows)  | 0.277396| 0.2801290| 0.2827216| 0.2812180| 0.2857425| 0.322269|
|3  |rowCounts(X[cols,rows]) | 0.357921| 0.3625155| 0.3773690| 0.3642075| 0.3651695| 1.568671|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.389829| 1.389798| 1.384022| 1.380851| 1.391433| 1.275686|
|3  |rowCounts(X[cols,rows]) | 1.793281| 1.798540| 1.847354| 1.788351| 1.778205| 6.209509|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 199.590| 201.561| 204.2754| 203.6555| 205.3585|  252.624|
|1  |colCounts_X_S | 202.652| 205.388| 219.6946| 206.8435| 209.2720| 1404.040|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts_X_S | 1.015341| 1.018987| 1.075482| 1.015654| 1.019057| 5.557825|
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
|1  |colCounts_X_S           | 0.198694| 0.2037175| 0.2125266| 0.2141000| 0.2189500| 0.248458|
|2  |colCounts(X,rows,cols)  | 0.267395| 0.2771665| 0.2858374| 0.2867375| 0.2940975| 0.330436|
|3  |colCounts(X[rows,cols]) | 0.359418| 0.3719780| 0.3963168| 0.3857425| 0.3951325| 1.646412|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.345763| 1.360543| 1.344949| 1.339269| 1.343218| 1.329947|
|3  |colCounts(X[rows,cols]) | 1.808902| 1.825950| 1.864787| 1.801693| 1.804670| 6.626520|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.203179| 0.2091520| 0.2134157| 0.2123030| 0.215377| 0.240327|
|2  |rowCounts(X,cols,rows)  | 0.285610| 0.2949525| 0.3013579| 0.2977060| 0.300131| 0.397062|
|3  |rowCounts(X[cols,rows]) | 0.376174| 0.3816005| 0.4007587| 0.3894155| 0.391953| 1.584180|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.405706| 1.410230| 1.412070| 1.402269| 1.393515| 1.652174|
|3  |rowCounts(X[cols,rows]) | 1.851441| 1.824513| 1.877832| 1.834244| 1.819846| 6.591769|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x100,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowCounts_X_S | 203.179| 209.1520| 213.4157| 212.303| 215.377| 240.327|
|1  |colCounts_X_S | 198.694| 203.7175| 212.5266| 214.100| 218.950| 248.458|


|   |expr          |       min|        lq|     mean|   median|      uq|      max|
|:--|:-------------|---------:|---------:|--------:|--------:|-------:|--------:|
|2  |rowCounts_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colCounts_X_S | 0.9779259| 0.9740165| 0.995834| 1.008464| 1.01659| 1.033833|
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



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts_X_S           | 0.004446| 0.0047565| 0.0052294| 0.0049445| 0.005153| 0.028976|
|2  |colCounts(X,rows,cols)  | 0.004886| 0.0051785| 0.0054224| 0.0053780| 0.005587| 0.006464|
|3  |colCounts(X[rows,cols]) | 0.006085| 0.0064375| 0.0066079| 0.0065460| 0.006707| 0.009394|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.098965| 1.088721| 1.036912| 1.087673| 1.084223| 0.2230812|
|3  |colCounts(X[rows,cols]) | 1.368646| 1.353411| 1.263613| 1.323895| 1.301572| 0.3241993|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.004556| 0.0048640| 0.0052940| 0.0050360| 0.0052330| 0.028645|
|2  |rowCounts(X,cols,rows)  | 0.004954| 0.0053165| 0.0054996| 0.0054875| 0.0056285| 0.007303|
|3  |rowCounts(X[cols,rows]) | 0.006130| 0.0064865| 0.0067315| 0.0065990| 0.0068780| 0.010429|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.087357| 1.093030| 1.038829| 1.089654| 1.075578| 0.2549485|
|3  |rowCounts(X[cols,rows]) | 1.345479| 1.333573| 1.271538| 1.310365| 1.314351| 0.3640775|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x10,benchmark.png)
![](figures/rowCounts_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|   mean| median|    uq|    max|
|:--|:-------------|-----:|------:|------:|------:|-----:|------:|
|1  |colCounts_X_S | 4.446| 4.7565| 5.2294| 4.9445| 5.153| 28.976|
|2  |rowCounts_X_S | 4.556| 4.8640| 5.2940| 5.0360| 5.233| 28.645|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.024741| 1.022601| 1.012353| 1.018505| 1.015525| 0.9885768|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.010989| 0.0113640| 0.0115520| 0.0114710| 0.0116765| 0.013703|
|2  |colCounts(X,rows,cols)  | 0.015990| 0.0163550| 0.0170904| 0.0164800| 0.0166515| 0.045495|
|3  |colCounts(X[rows,cols]) | 0.027179| 0.0276795| 0.0282218| 0.0279075| 0.0281725| 0.044656|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.455091| 1.439194| 1.479439| 1.436666| 1.426070| 3.320076|
|3  |colCounts(X[rows,cols]) | 2.473292| 2.435718| 2.443024| 2.432874| 2.412752| 3.258848|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012529| 0.0127985| 0.0129929| 0.0129550| 0.0131105| 0.013774|
|2  |rowCounts(X,cols,rows)  | 0.017474| 0.0178765| 0.0181441| 0.0180515| 0.0182290| 0.023812|
|3  |rowCounts(X[cols,rows]) | 0.028478| 0.0290830| 0.0296596| 0.0292385| 0.0295285| 0.060181|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.394684| 1.396765| 1.396462| 1.393400| 1.390412| 1.728764|
|3  |rowCounts(X[cols,rows]) | 2.272967| 2.272376| 2.282748| 2.256928| 2.252279| 4.369174|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x100,benchmark.png)
![](figures/rowCounts_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 10.989| 11.3640| 11.55198| 11.471| 11.6765| 13.703|
|2  |rowCounts_X_S | 12.529| 12.7985| 12.99293| 12.955| 13.1105| 13.774|


|   |expr          |     min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.14014| 1.126232| 1.124736| 1.12937| 1.122811| 1.005181|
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
|1  |colCounts_X_S           | 0.010391| 0.0106780| 0.0108925| 0.0108090| 0.0109940| 0.014337|
|2  |colCounts(X,rows,cols)  | 0.015888| 0.0162455| 0.0164921| 0.0164030| 0.0166115| 0.019416|
|3  |colCounts(X[rows,cols]) | 0.030886| 0.0312260| 0.0317820| 0.0314415| 0.0317495| 0.060684|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.529016| 1.521399| 1.514081| 1.517532| 1.510960| 1.354258|
|3  |colCounts(X[rows,cols]) | 2.972380| 2.924330| 2.917787| 2.908826| 2.887893| 4.232685|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012490| 0.0130105| 0.0134368| 0.0131820| 0.0133715| 0.037166|
|2  |rowCounts(X,cols,rows)  | 0.018971| 0.0195170| 0.0199582| 0.0198055| 0.0200525| 0.033892|
|3  |rowCounts(X[cols,rows]) | 0.028876| 0.0297845| 0.0303560| 0.0303445| 0.0306475| 0.038463|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.518895| 1.500096| 1.485337| 1.502466| 1.499645| 0.9119087|
|3  |rowCounts(X[cols,rows]) | 2.311930| 2.289266| 2.259164| 2.301965| 2.292002| 1.0348975|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x10,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 10.391| 10.6780| 10.89251| 10.809| 10.9940| 14.337|
|2  |rowCounts_X_S | 12.490| 13.0105| 13.43684| 13.182| 13.3715| 37.166|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.202002| 1.21844| 1.233585| 1.219539| 1.216254| 2.592314|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.011294| 0.0115790| 0.0118286| 0.0117510| 0.0120080| 0.013980|
|2  |colCounts(X,rows,cols)  | 0.017574| 0.0179495| 0.0181765| 0.0180845| 0.0183765| 0.020331|
|3  |colCounts(X[rows,cols]) | 0.027237| 0.0276935| 0.0283608| 0.0279900| 0.0282500| 0.059963|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.556048| 1.550177| 1.536652| 1.538975| 1.530355| 1.454292|
|3  |colCounts(X[rows,cols]) | 2.411634| 2.391700| 2.397639| 2.381925| 2.352598| 4.289199|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.012395| 0.0127465| 0.0129443| 0.012905| 0.0131015| 0.014796|
|2  |rowCounts(X,cols,rows)  | 0.018033| 0.0182875| 0.0185412| 0.018467| 0.0186820| 0.020129|
|3  |rowCounts(X[cols,rows]) | 0.032879| 0.0332120| 0.0338958| 0.033437| 0.0337440| 0.064457|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.454861| 1.434708| 1.432392| 1.430996| 1.425944| 1.360435|
|3  |rowCounts(X[cols,rows]) | 2.652602| 2.605578| 2.618597| 2.591011| 2.575583| 4.356380|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts_X_S | 11.294| 11.5790| 11.82863| 11.751| 12.0080| 13.980|
|2  |rowCounts_X_S | 12.395| 12.7465| 12.94426| 12.905| 13.1015| 14.796|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.097485| 1.100829| 1.094316| 1.098204| 1.091064| 1.058369|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.066794| 0.0674485| 0.0678397| 0.0676745| 0.0679460| 0.072556|
|2  |colCounts(X,rows,cols)  | 0.114224| 0.1148010| 0.1160117| 0.1149490| 0.1152535| 0.207822|
|3  |colCounts(X[rows,cols]) | 0.237390| 0.2388105| 0.2531723| 0.2393740| 0.2400490| 1.462055|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCounts(X,rows,cols)  | 1.710094| 1.702054| 1.710085| 1.698557| 1.696251|  2.864298|
|3  |colCounts(X[rows,cols]) | 3.554062| 3.540635| 3.731919| 3.537137| 3.532938| 20.150711|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.076662| 0.0772815| 0.0778698| 0.0774375| 0.0776740| 0.102603|
|2  |rowCounts(X,cols,rows)  | 0.122129| 0.1232330| 0.1237695| 0.1236725| 0.1241590| 0.129669|
|3  |rowCounts(X[cols,rows]) | 0.234163| 0.2375850| 0.2512396| 0.2379715| 0.2385485| 1.451397|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCounts(X,cols,rows)  | 1.593084| 1.594599| 1.589441| 1.597062| 1.598463|  1.263794|
|3  |rowCounts(X[cols,rows]) | 3.054486| 3.074280| 3.226405| 3.073078| 3.071150| 14.145756|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colCounts_X_S | 66.794| 67.4485| 67.83972| 67.6745| 67.946|  72.556|
|2  |rowCounts_X_S | 76.662| 77.2815| 77.86985| 77.4375| 77.674| 102.603|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.147738| 1.145785| 1.14785| 1.144264| 1.143172| 1.414122|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.063051| 0.0634330| 0.0639802| 0.0636095| 0.0638460| 0.090324|
|2  |colCounts(X,rows,cols)  | 0.106794| 0.1072235| 0.1079691| 0.1073345| 0.1075415| 0.151547|
|3  |colCounts(X[rows,cols]) | 0.221118| 0.2244655| 0.2374537| 0.2248960| 0.2255065| 1.442439|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCounts(X,rows,cols)  | 1.693772| 1.690343| 1.687538| 1.687397| 1.684389|  1.677815|
|3  |colCounts(X[rows,cols]) | 3.506970| 3.538623| 3.711361| 3.535572| 3.532038| 15.969609|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.080528| 0.0814055| 0.0829493| 0.0830795| 0.0836225| 0.103605|
|2  |rowCounts(X,cols,rows)  | 0.129246| 0.1301755| 0.1333357| 0.1331605| 0.1340350| 0.229375|
|3  |rowCounts(X[cols,rows]) | 0.251864| 0.2538650| 0.2704100| 0.2595620| 0.2605110| 1.457422|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCounts(X,cols,rows)  | 1.604982| 1.599100| 1.607437| 1.602808| 1.602858|  2.213938|
|3  |rowCounts(X[cols,rows]) | 3.127658| 3.118524| 3.259943| 3.124261| 3.115322| 14.067101|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x100,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colCounts_X_S | 63.051| 63.4330| 63.98022| 63.6095| 63.8460|  90.324|
|2  |rowCounts_X_S | 80.528| 81.4055| 82.94930| 83.0795| 83.6225| 103.605|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.277188| 1.28333| 1.296483| 1.306086| 1.309753| 1.147037|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.004482| 0.0048220| 0.0052496| 0.0049780| 0.0051320| 0.028813|
|2  |colCounts(X,rows,cols)  | 0.004997| 0.0052565| 0.0054988| 0.0054840| 0.0056995| 0.006878|
|3  |colCounts(X[rows,cols]) | 0.006153| 0.0065035| 0.0067679| 0.0066735| 0.0068670| 0.011013|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X,rows,cols)  | 1.114904| 1.090108| 1.047469| 1.101647| 1.110581| 0.2387117|
|3  |colCounts(X[rows,cols]) | 1.372825| 1.348714| 1.289232| 1.340599| 1.338075| 0.3822233|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.004565| 0.0049440| 0.0054164| 0.0051420| 0.005409| 0.029849|
|2  |rowCounts(X,cols,rows)  | 0.004944| 0.0053480| 0.0055622| 0.0055085| 0.005717| 0.007071|
|3  |rowCounts(X[cols,rows]) | 0.006314| 0.0066115| 0.0069171| 0.0067740| 0.007032| 0.010996|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.083023| 1.081715| 1.026922| 1.071276| 1.056942| 0.2368924|
|3  |rowCounts(X[cols,rows]) | 1.383133| 1.337277| 1.277071| 1.317386| 1.300056| 0.3683876|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x10,benchmark.png)
![](figures/rowCounts_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colCounts_X_S | 4.482| 4.822| 5.24956|  4.978| 5.132| 28.813|
|2  |rowCounts_X_S | 4.565| 4.944| 5.41640|  5.142| 5.409| 29.849|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.018519| 1.025301| 1.031782| 1.032945| 1.053975| 1.035956|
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



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 0.024462| 0.0247495| 0.0249624| 0.024864| 0.025054| 0.028180|
|2  |colCounts(X,rows,cols)  | 0.029206| 0.0295605| 0.0302544| 0.029747| 0.029930| 0.063399|
|3  |colCounts(X[rows,cols]) | 0.041312| 0.0417605| 0.0431898| 0.042083| 0.043433| 0.051669|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.193933| 1.194388| 1.211995| 1.196388| 1.194620| 2.249787|
|3  |colCounts(X[rows,cols]) | 1.688824| 1.687327| 1.730192| 1.692527| 1.733575| 1.833534|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.027330| 0.0276940| 0.0279470| 0.0278770| 0.0279910| 0.032054|
|2  |rowCounts(X,cols,rows)  | 0.030691| 0.0311060| 0.0313746| 0.0312540| 0.0313935| 0.039780|
|3  |rowCounts(X[cols,rows]) | 0.043956| 0.0448255| 0.0457842| 0.0450855| 0.0454870| 0.079138|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.122978| 1.123204| 1.122647| 1.121139| 1.121557| 1.241031|
|3  |rowCounts(X[cols,rows]) | 1.608343| 1.618600| 1.638251| 1.617301| 1.625058| 2.468896|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x100,benchmark.png)
![](figures/rowCounts_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|------:|------:|
|1  |colCounts_X_S | 24.462| 24.7495| 24.96245| 24.864| 25.054| 28.180|
|2  |rowCounts_X_S | 27.330| 27.6940| 27.94697| 27.877| 27.991| 32.054|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.117243| 1.118972| 1.11956| 1.121179| 1.117227| 1.137473|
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
|1  |colCounts_X_S           | 0.023645| 0.0240310| 0.0242072| 0.024167| 0.0242970| 0.025666|
|2  |colCounts(X,rows,cols)  | 0.029209| 0.0295730| 0.0297442| 0.029682| 0.0298435| 0.032623|
|3  |colCounts(X[rows,cols]) | 0.046051| 0.0463965| 0.0469868| 0.046580| 0.0467490| 0.080061|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.235314| 1.230619| 1.228736| 1.228204| 1.228279| 1.271059|
|3  |colCounts(X[rows,cols]) | 1.947600| 1.930694| 1.941029| 1.927422| 1.924065| 3.119341|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.030441| 0.0307445| 0.0311876| 0.0308915| 0.0310035| 0.056227|
|2  |rowCounts(X,cols,rows)  | 0.035155| 0.0354650| 0.0359202| 0.0356295| 0.0358235| 0.057621|
|3  |rowCounts(X[cols,rows]) | 0.050321| 0.0511495| 0.0517368| 0.0517720| 0.0521830| 0.053735|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X,cols,rows)  | 1.154857| 1.153540| 1.151746| 1.153376| 1.155466| 1.0247924|
|3  |rowCounts(X[cols,rows]) | 1.653067| 1.663696| 1.658888| 1.675930| 1.683132| 0.9556797|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x10,benchmark.png)
![](figures/rowCounts_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 23.645| 24.0310| 24.20718| 24.1670| 24.2970| 25.666|
|2  |rowCounts_X_S | 30.441| 30.7445| 31.18760| 30.8915| 31.0035| 56.227|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.287418| 1.279368| 1.288362| 1.278251| 1.276022| 2.190719|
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
|1  |colCounts_X_S           | 0.025314| 0.0256885| 0.0258580| 0.0258255| 0.0259780| 0.028745|
|2  |colCounts(X,rows,cols)  | 0.032309| 0.0326730| 0.0328423| 0.0328250| 0.0329470| 0.034459|
|3  |colCounts(X[rows,cols]) | 0.043766| 0.0445860| 0.0454669| 0.0451815| 0.0454315| 0.080968|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.276329| 1.271892| 1.270102| 1.271031| 1.268266| 1.198782|
|3  |colCounts(X[rows,cols]) | 1.728925| 1.735640| 1.758332| 1.749492| 1.748845| 2.816768|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.027219| 0.0276125| 0.0278708| 0.0277285| 0.027873| 0.037917|
|2  |rowCounts(X,cols,rows)  | 0.031434| 0.0316755| 0.0321051| 0.0317855| 0.031954| 0.042810|
|3  |rowCounts(X[cols,rows]) | 0.049251| 0.0498170| 0.0506394| 0.0501290| 0.050428| 0.083241|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.154855| 1.147144| 1.151922| 1.146312| 1.146414| 1.129045|
|3  |rowCounts(X[cols,rows]) | 1.809435| 1.804147| 1.816930| 1.807851| 1.809206| 2.195348|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x1000,benchmark.png)
![](figures/rowCounts_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts_X_S | 25.314| 25.6885| 25.85798| 25.8255| 25.978| 28.745|
|2  |rowCounts_X_S | 27.219| 27.6125| 27.87085| 27.7285| 27.873| 37.917|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.075255| 1.074897| 1.077843| 1.073687| 1.072946| 1.319082|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.202356| 0.2027435| 0.2034996| 0.2029365| 0.2031100| 0.243738|
|2  |colCounts(X,rows,cols)  | 0.245876| 0.2461900| 0.2480997| 0.2463625| 0.2466000| 0.391538|
|3  |colCounts(X[rows,cols]) | 0.387419| 0.3889725| 0.4149839| 0.3897175| 0.3903345| 1.616531|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.215067| 1.214293| 1.219166| 1.213988| 1.214120| 1.606389|
|3  |colCounts(X[rows,cols]) | 1.914542| 1.918545| 2.039237| 1.920391| 1.921789| 6.632249|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 0.226014| 0.2263465| 0.2271848| 0.226513| 0.226816| 0.250367|
|2  |rowCounts(X,cols,rows)  | 0.254939| 0.2553810| 0.2563163| 0.255557| 0.255776| 0.278454|
|3  |rowCounts(X[cols,rows]) | 0.411999| 0.4128760| 0.4527424| 0.413294| 0.414426| 1.658480|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.127979| 1.128275| 1.128228| 1.128222| 1.127681| 1.112183|
|3  |rowCounts(X[cols,rows]) | 1.822892| 1.824088| 1.992838| 1.824593| 1.827146| 6.624196|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x1000,benchmark.png)
![](figures/rowCounts_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCounts_X_S | 202.356| 202.7435| 203.4996| 202.9365| 203.110| 243.738|
|2  |rowCounts_X_S | 226.014| 226.3465| 227.1848| 226.5130| 226.816| 250.367|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.116913| 1.116418| 1.116389| 1.116177| 1.116715| 1.027197|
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



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S           | 0.198191| 0.1988970| 0.2087715| 0.2101700| 0.2167175| 0.268733|
|2  |colCounts(X,rows,cols)  | 0.241034| 0.2417040| 0.2533459| 0.2487775| 0.2631615| 0.341877|
|3  |colCounts(X[rows,cols]) | 0.384252| 0.3861565| 0.4293317| 0.4075070| 0.4196750| 1.670345|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X,rows,cols)  | 1.216170| 1.215222| 1.213508| 1.183696| 1.214307| 1.272181|
|3  |colCounts(X[rows,cols]) | 1.938796| 1.941490| 2.056467| 1.938940| 1.936507| 6.215630|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S           | 0.229939| 0.2303785| 0.2315012| 0.2306150| 0.2309655| 0.279466|
|2  |rowCounts(X,cols,rows)  | 0.259494| 0.2600310| 0.2626401| 0.2602290| 0.2604185| 0.443777|
|3  |rowCounts(X[cols,rows]) | 0.417509| 0.4189495| 0.4604637| 0.4195505| 0.4220050| 1.636479|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X,cols,rows)  | 1.128534| 1.128712| 1.134509| 1.128413| 1.127521| 1.587946|
|3  |rowCounts(X[cols,rows]) | 1.815738| 1.818527| 1.989034| 1.819268| 1.827134| 5.855736|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x100,benchmark.png)
![](figures/rowCounts_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colCounts_X_S | 198.191| 198.8970| 208.7715| 210.170| 216.7175| 268.733|
|2  |rowCounts_X_S | 229.939| 230.3785| 231.5012| 230.615| 230.9655| 279.466|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.160189| 1.15828| 1.108874| 1.097278| 1.065745| 1.039939|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x100,benchmark.png)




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
Total processing time was 12.42 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:39:29 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



