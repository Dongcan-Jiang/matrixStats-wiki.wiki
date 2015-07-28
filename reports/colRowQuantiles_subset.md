





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks on subsetted computation

This report benchmark the performance of colQuantiles() and rowQuantiles() on subsetted computation.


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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  776767 41.5    1442291 77.1  1442291  77.1
Vcells 1223872  9.4    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775641 41.5    1442291 77.1  1442291  77.1
Vcells 1221124  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles_X_S           | 0.264257| 0.272133| 0.2965634| 0.2762515| 0.2798340| 2.076768|
|2  |colQuantiles(X,rows,cols)  | 0.268679| 0.273759| 0.2778717| 0.2773850| 0.2806090| 0.303293|
|3  |colQuantiles(X[rows,cols]) | 0.268178| 0.273699| 0.2793318| 0.2783870| 0.2818115| 0.324737|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colQuantiles(X,rows,cols)  | 1.016734| 1.005975| 0.9369720| 1.004103| 1.002770| 0.1460409|
|3  |colQuantiles(X[rows,cols]) | 1.014838| 1.005755| 0.9418955| 1.007730| 1.007067| 0.1563665|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 0.266319| 0.271377| 0.2979204| 0.2755955| 0.278330| 2.289773|
|2  |rowQuantiles(X,cols,rows)  | 0.267293| 0.273273| 0.2787713| 0.2780055| 0.281777| 0.306948|
|3  |rowQuantiles(X[cols,rows]) | 0.269558| 0.274253| 0.2790684| 0.2780630| 0.281051| 0.324596|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles(X,cols,rows)  | 1.003657| 1.006987| 0.9357242| 1.008745| 1.012385| 0.1340517|
|3  |rowQuantiles(X[cols,rows]) | 1.012162| 1.010598| 0.9367215| 1.008953| 1.009776| 0.1417590|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x10,benchmark.png)
![](figures/rowQuantiles_X_S,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|      lq|     mean|   median|      uq|      max|
|:--|:----------------|-------:|-------:|--------:|--------:|-------:|--------:|
|2  |rowQuantiles_X_S | 266.319| 271.377| 297.9203| 275.5955| 278.330| 2289.773|
|1  |colQuantiles_X_S | 264.257| 272.133| 296.5634| 276.2515| 279.834| 2076.768|


|   |expr             |       min|       lq|      mean|  median|       uq|       max|
|:--|:----------------|---------:|--------:|---------:|-------:|--------:|---------:|
|2  |rowQuantiles_X_S | 1.0000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|1  |colQuantiles_X_S | 0.9922574| 1.002786| 0.9954454| 1.00238| 1.005404| 0.9069755|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775709 41.5    1442291 77.1  1442291  77.1
Vcells 1227135  9.4    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775703 41.5    1442291 77.1  1442291  77.1
Vcells 1237218  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 1.714869| 1.732913| 1.915511| 1.744366| 1.766430| 4.452316|
|3  |colQuantiles(X[rows,cols]) | 1.734027| 1.752698| 1.879908| 1.759050| 1.775127| 4.627340|
|2  |colQuantiles(X,rows,cols)  | 1.737639| 1.754913| 1.840792| 1.763041| 1.789298| 4.437875|


|   |expr                       |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows,cols]) | 1.011172| 1.011417| 0.9814129| 1.008418| 1.004923| 1.0393108|
|2  |colQuantiles(X,rows,cols)  | 1.013278| 1.012695| 0.9609926| 1.010706| 1.012946| 0.9967565|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S           | 1.718717| 1.737140| 1.870270| 1.749049| 1.781157|  4.360678|
|2  |rowQuantiles(X,cols,rows)  | 1.733905| 1.754173| 1.900654| 1.767114| 1.811013|  4.641295|
|3  |rowQuantiles(X[cols,rows]) | 1.740639| 1.754137| 2.503589| 1.768733| 1.814949| 62.030670|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowQuantiles(X,cols,rows)  | 1.008837| 1.009805| 1.016246| 1.010328| 1.016762|  1.064352|
|3  |rowQuantiles(X[cols,rows]) | 1.012755| 1.009785| 1.338625| 1.011254| 1.018972| 14.225006|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x100,benchmark.png)
![](figures/rowQuantiles_X_S,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.714869| 1.732913| 1.915511| 1.744366| 1.766430| 4.452316|
|2  |rowQuantiles_X_S | 1.718717| 1.737140| 1.870270| 1.749049| 1.781157| 4.360678|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.002244| 1.002439| 0.9763814| 1.002685| 1.008337| 0.9794179|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775743 41.5    1442291 77.1  1442291  77.1
Vcells 1227902  9.4    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775737 41.5    1442291 77.1  1442291  77.1
Vcells 1237985  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles_X_S           | 0.873732| 0.8820015| 1.0037996| 0.8893005| 0.9089440| 5.141348|
|3  |colQuantiles(X[rows,cols]) | 0.897524| 0.9041350| 0.9722045| 0.9114525| 0.9241075| 2.721227|
|2  |colQuantiles(X,rows,cols)  | 0.897594| 0.9076360| 0.9905592| 0.9126855| 0.9239635| 2.731530|


|   |expr                       |     min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows,cols]) | 1.02723| 1.025095| 0.9685245| 1.024909| 1.016682| 0.5292828|
|2  |colQuantiles(X,rows,cols)  | 1.02731| 1.029064| 0.9868097| 1.026296| 1.016524| 0.5312867|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowQuantiles_X_S           | 0.878146| 0.8860725| 0.9111360| 0.889919| 0.8961160| 2.566323|
|2  |rowQuantiles(X,cols,rows)  | 0.899485| 0.9067240| 0.9994468| 0.910814| 0.9182525| 2.642836|
|3  |rowQuantiles(X[cols,rows]) | 0.897341| 0.9067685| 0.9981640| 0.911562| 0.9192255| 2.630549|


|   |expr                       |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowQuantiles(X,cols,rows)  | 1.024300| 1.023307| 1.096924| 1.02348| 1.024703| 1.029814|
|3  |rowQuantiles(X[cols,rows]) | 1.021859| 1.023357| 1.095516| 1.02432| 1.025788| 1.025027|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x10,benchmark.png)
![](figures/rowQuantiles_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colQuantiles_X_S | 873.732| 882.0015| 1003.800| 889.3005| 908.944| 5141.348|
|2  |rowQuantiles_X_S | 878.146| 886.0725|  911.136| 889.9190| 896.116| 2566.323|


|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.005052| 1.004616| 0.9076871| 1.000695| 0.9858869| 0.4991537|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775778 41.5    1442291 77.1  1442291  77.1
Vcells 1228752  9.4    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775772 41.5    1442291 77.1  1442291  77.1
Vcells 1238835  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colQuantiles_X_S           | 9.107137| 9.257627| 9.624769| 9.342989|  9.689867| 11.30630|
|3  |colQuantiles(X[rows,cols]) | 9.148321| 9.265394| 9.626562| 9.389851|  9.664945| 11.97484|
|2  |colQuantiles(X,rows,cols)  | 9.157097| 9.292162| 9.833086| 9.509357| 10.174694| 17.00464|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colQuantiles(X[rows,cols]) | 1.004522| 1.000839| 1.000186| 1.005016| 0.997428| 1.059129|
|2  |colQuantiles(X,rows,cols)  | 1.005486| 1.003730| 1.021644| 1.017807| 1.050034| 1.503996|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 8.677213| 9.243732|  9.577973| 9.370919| 9.686296| 12.92862|
|2  |rowQuantiles(X,cols,rows)  | 8.774362| 9.292250| 10.281763| 9.453117| 9.923856| 68.71213|
|3  |rowQuantiles(X[cols,rows]) | 8.754216| 9.275550|  9.798586| 9.521024| 9.977887| 17.80448|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles(X,cols,rows)  | 1.011196| 1.005249| 1.073480| 1.008772| 1.024525| 5.314730|
|3  |rowQuantiles(X[cols,rows]) | 1.008874| 1.003442| 1.023033| 1.016018| 1.030104| 1.377137|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 10x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x1000,benchmark.png)
![](figures/rowQuantiles_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 9.107137| 9.257627| 9.624769| 9.342989| 9.689867| 11.30630|
|2  |rowQuantiles_X_S | 8.677213| 9.243732| 9.577973| 9.370919| 9.686296| 12.92862|


|   |expr             |       min|       lq|      mean|   median|        uq|      max|
|:--|:----------------|---------:|--------:|---------:|--------:|---------:|--------:|
|1  |colQuantiles_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowQuantiles_X_S | 0.9527926| 0.998499| 0.9951379| 1.002989| 0.9996316| 1.143488|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775815 41.5    1442291 77.1  1442291  77.1
Vcells 1273376  9.8    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775809 41.5    1442291 77.1  1442291  77.1
Vcells 1373459 10.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 15.53688| 15.74043| 19.39346| 17.97270| 18.41351| 74.81164|
|3  |colQuantiles(X[rows,cols]) | 15.86141| 15.98425| 18.12186| 18.08318| 18.45269| 73.79255|
|2  |colQuantiles(X,rows,cols)  | 15.90706| 16.33605| 18.65502| 18.21010| 18.66079| 73.90975|


|   |expr                       |      min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S           | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows,cols]) | 1.020888| 1.01549| 0.9344318| 1.006147| 1.002128| 0.9863779|
|2  |colQuantiles(X,rows,cols)  | 1.023826| 1.03784| 0.9619235| 1.013209| 1.013429| 0.9879444|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 15.57572| 15.95959| 18.77100| 17.97419| 18.38941| 73.14416|
|3  |rowQuantiles(X[cols,rows]) | 15.90265| 17.16464| 19.74044| 18.23861| 18.69375| 75.11391|
|2  |rowQuantiles(X,cols,rows)  | 15.90594| 16.20884| 18.59660| 18.28392| 18.55080| 74.87496|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQuantiles(X[cols,rows]) | 1.020990| 1.075506| 1.051646| 1.014711| 1.016550| 1.026930|
|2  |rowQuantiles(X,cols,rows)  | 1.021201| 1.015618| 0.990709| 1.017232| 1.008776| 1.023663|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 100x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x1000,benchmark.png)
![](figures/rowQuantiles_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 15.53688| 15.74043| 19.39346| 17.97270| 18.41351| 74.81164|
|2  |rowQuantiles_X_S | 15.57572| 15.95959| 18.77100| 17.97419| 18.38941| 73.14416|


|   |expr             |    min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|------:|--------:|---------:|--------:|---------:|---------:|
|1  |colQuantiles_X_S | 1.0000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.0025| 1.013923| 0.9679037| 1.000083| 0.9986912| 0.9777109|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775850 41.5    1442291 77.1  1442291  77.1
Vcells 1274073  9.8    2840179 21.7 46931553 358.1
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X,rows,cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows,cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  775844 41.5    1442291 77.1  1442291  77.1
Vcells 1374156 10.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X,cols,rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols,rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 7.279667| 7.383034| 9.581218| 8.823267| 9.058692| 63.44672|
|2  |colQuantiles(X,rows,cols)  | 7.597480| 7.711110| 9.430132| 9.146766| 9.254744| 63.85763|
|3  |colQuantiles(X[rows,cols]) | 7.582860| 7.688733| 9.953217| 9.185332| 9.387526| 65.74561|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colQuantiles(X,rows,cols)  | 1.043658| 1.044436| 0.984231| 1.036664| 1.021642| 1.006476|
|3  |colQuantiles(X[rows,cols]) | 1.041649| 1.041406| 1.038826| 1.041035| 1.036300| 1.036233|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 7.338042| 7.408385|  9.033274| 8.899980| 9.042506| 63.85430|
|3  |rowQuantiles(X[cols,rows]) | 7.659238| 7.841117| 10.128927| 9.246401| 9.555171| 64.70450|
|2  |rowQuantiles(X,cols,rows)  | 7.656410| 7.822997| 10.114143| 9.263597| 9.544056| 65.31768|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQuantiles(X[cols,rows]) | 1.043771| 1.058411| 1.121291| 1.038924| 1.056695| 1.013315|
|2  |rowQuantiles(X,cols,rows)  | 1.043386| 1.055965| 1.119654| 1.040856| 1.055466| 1.022917|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X,rows,cols)() and colQuantiles(X[rows,cols])() on 1000x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X,cols,rows)() and rowQuantiles(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x100,benchmark.png)
![](figures/rowQuantiles_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 7.279667| 7.383034| 9.581218| 8.823267| 9.058692| 63.44672|
|2  |rowQuantiles_X_S | 7.338042| 7.408385| 9.033274| 8.899980| 9.042506| 63.85430|


|   |expr             |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowQuantiles_X_S | 1.008019| 1.003434| 0.9428106| 1.008695| 0.9982133| 1.006424|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x100,benchmark.png)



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
Total processing time was 29.2 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowQuantiles_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:51:01 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



