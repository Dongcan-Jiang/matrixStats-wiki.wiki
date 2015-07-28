





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks on subsetted computation

This report benchmark the performance of colOrderStats() and rowOrderStats() on subsetted computation.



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
Ncells  773424 41.4    1442291 77.1  1442291  77.1
Vcells 1104344  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772512 41.3    1442291 77.1  1442291  77.1
Vcells 1102195  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.004881| 0.0050635| 0.0055644| 0.0052400| 0.0054395| 0.033910|
|2  |colOrderStats(X,rows,cols)  | 0.005213| 0.0054385| 0.0056732| 0.0056495| 0.0058280| 0.007298|
|3  |colOrderStats(X[rows,cols]) | 0.006318| 0.0067360| 0.0069355| 0.0068955| 0.0070360| 0.010059|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.068019| 1.074059| 1.019535| 1.078149| 1.071422| 0.2152168|
|3  |colOrderStats(X[rows,cols]) | 1.294407| 1.330305| 1.246389| 1.315935| 1.293501| 0.2966382|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.004837| 0.0050895| 0.0055481| 0.005245| 0.0055020| 0.030052|
|2  |rowOrderStats(X,cols,rows)  | 0.005195| 0.0054380| 0.0056704| 0.005608| 0.0057560| 0.008304|
|3  |rowOrderStats(X[cols,rows]) | 0.006514| 0.0068065| 0.0070609| 0.006965| 0.0071635| 0.013813|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.074013| 1.068474| 1.022040| 1.069209| 1.046165| 0.2763210|
|3  |rowOrderStats(X[cols,rows]) | 1.346702| 1.337361| 1.272671| 1.327931| 1.301981| 0.4596366|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|------:|-------:|------:|------:|------:|
|1  |colOrderStats_X_S | 4.881| 5.0635| 5.56445|  5.240| 5.4395| 33.910|
|2  |rowOrderStats_X_S | 4.837| 5.0895| 5.54808|  5.245| 5.5020| 30.052|


|   |expr              |       min|       lq|      mean|   median|      uq|       max|
|:--|:-----------------|---------:|--------:|---------:|--------:|-------:|---------:|
|1  |colOrderStats_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowOrderStats_X_S | 0.9909855| 1.005135| 0.9970581| 1.000954| 1.01149| 0.8862283|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772580 41.3    1442291 77.1  1442291  77.1
Vcells 1105836  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772573 41.3    1442291 77.1  1442291  77.1
Vcells 1110918  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.071467| 0.0724270| 0.0729758| 0.0726675| 0.0730980| 0.080975|
|2  |colOrderStats(X,rows,cols)  | 0.075689| 0.0762965| 0.0771867| 0.0765405| 0.0770915| 0.107447|
|3  |colOrderStats(X[rows,cols]) | 0.087682| 0.0884380| 0.0897398| 0.0887560| 0.0894680| 0.120775|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.059076| 1.053426| 1.057702| 1.053298| 1.054632| 1.326916|
|3  |colOrderStats(X[rows,cols]) | 1.226888| 1.221064| 1.229720| 1.221399| 1.223946| 1.491510|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.072670| 0.0732205| 0.0738728| 0.0735365| 0.0739620| 0.083382|
|2  |rowOrderStats(X,cols,rows)  | 0.076391| 0.0769145| 0.0777613| 0.0771640| 0.0779125| 0.089373|
|3  |rowOrderStats(X[cols,rows]) | 0.088745| 0.0896070| 0.0910293| 0.0902320| 0.0908705| 0.131467|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.051204| 1.050450| 1.052638| 1.049329| 1.053413| 1.071850|
|3  |rowOrderStats(X[cols,rows]) | 1.221205| 1.223797| 1.232245| 1.227037| 1.228611| 1.576683|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colOrderStats_X_S | 71.467| 72.4270| 72.97583| 72.6675| 73.098| 80.975|
|2  |rowOrderStats_X_S | 72.670| 73.2205| 73.87275| 73.5365| 73.962| 83.382|


|   |expr              |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowOrderStats_X_S | 1.016833| 1.010956| 1.012291| 1.011959| 1.01182| 1.029725|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772614 41.3    1442291 77.1  1442291  77.1
Vcells 1106905  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772607 41.3    1442291 77.1  1442291  77.1
Vcells 1111987  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.072447| 0.0729745| 0.0733878| 0.0731775| 0.0734540| 0.079279|
|2  |colOrderStats(X,rows,cols)  | 0.077219| 0.0776730| 0.0780405| 0.0779095| 0.0781255| 0.084019|
|3  |colOrderStats(X[rows,cols]) | 0.092493| 0.0934090| 0.0941499| 0.0937825| 0.0940880| 0.127505|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.065869| 1.064385| 1.063400| 1.064665| 1.063598| 1.059789|
|3  |colOrderStats(X[rows,cols]) | 1.276699| 1.280023| 1.282911| 1.281576| 1.280911| 1.608307|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.082327| 0.0829660| 0.0837230| 0.0832325| 0.0835995| 0.113611|
|2  |rowOrderStats(X,cols,rows)  | 0.088214| 0.0888995| 0.0894638| 0.0892590| 0.0897180| 0.097227|
|3  |rowOrderStats(X[cols,rows]) | 0.099569| 0.1008830| 0.1015555| 0.1013430| 0.1017520| 0.109515|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.071508| 1.071517| 1.068570| 1.072406| 1.073188| 0.8557886|
|3  |rowOrderStats(X[cols,rows]) | 1.209433| 1.215956| 1.212995| 1.217589| 1.217137| 0.9639472|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|     max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colOrderStats_X_S | 72.447| 72.9745| 73.38777| 73.1775| 73.4540|  79.279|
|2  |rowOrderStats_X_S | 82.327| 82.9660| 83.72297| 83.2325| 83.5995| 113.611|


|   |expr              |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.136376| 1.136918| 1.14083| 1.137406| 1.138121| 1.433053|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772649 41.3    1442291 77.1  1442291  77.1
Vcells 1107287  8.5    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772642 41.3    1442291 77.1  1442291  77.1
Vcells 1112369  8.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.063914| 0.065017| 0.0658935| 0.0655375| 0.0664355| 0.071424|
|2  |colOrderStats(X,rows,cols)  | 0.071944| 0.073376| 0.0740696| 0.0739170| 0.0746905| 0.078371|
|3  |colOrderStats(X[rows,cols]) | 0.080046| 0.080987| 0.0820299| 0.0815130| 0.0822090| 0.120376|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.125638| 1.128566| 1.124081| 1.127858| 1.124256| 1.097264|
|3  |colOrderStats(X[rows,cols]) | 1.252402| 1.245628| 1.244885| 1.243761| 1.237426| 1.685372|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.065183| 0.0658610| 0.0668747| 0.0663330| 0.0671295| 0.092768|
|2  |rowOrderStats(X,cols,rows)  | 0.071076| 0.0730690| 0.0738178| 0.0737315| 0.0742845| 0.078890|
|3  |rowOrderStats(X[cols,rows]) | 0.085505| 0.0866185| 0.0880082| 0.0870260| 0.0875820| 0.142878|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.090407| 1.109443| 1.103823| 1.111536| 1.106585| 0.850401|
|3  |rowOrderStats(X[cols,rows]) | 1.311768| 1.315171| 1.316017| 1.311956| 1.304672| 1.540165|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colOrderStats_X_S | 63.914| 65.017| 65.89353| 65.5375| 66.4355| 71.424|
|2  |rowOrderStats_X_S | 65.183| 65.861| 66.87469| 66.3330| 67.1295| 92.768|


|   |expr              |      min|       lq|    mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.019855| 1.012981| 1.01489| 1.012138| 1.010446| 1.298835|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772686 41.3    1442291 77.1  1442291  77.1
Vcells 1130552  8.7    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772679 41.3    1442291 77.1  1442291  77.1
Vcells 1180634  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.744554| 0.7465205| 0.7578335| 0.7480080| 0.7675965| 0.841012|
|2  |colOrderStats(X,rows,cols)  | 0.780445| 0.7831850| 0.7990692| 0.7851915| 0.8063310| 0.909107|
|3  |colOrderStats(X[rows,cols]) | 0.914816| 0.9169605| 0.9504332| 0.9196505| 0.9431455| 2.373296|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.048205| 1.049114| 1.054413| 1.049710| 1.050462| 1.080968|
|3  |colOrderStats(X[rows,cols]) | 1.228676| 1.228313| 1.254145| 1.229466| 1.228700| 2.821953|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.752780| 0.7548020| 0.7582675| 0.7557030| 0.7573445| 0.795278|
|2  |rowOrderStats(X,cols,rows)  | 0.794884| 0.7968755| 0.7991236| 0.7980580| 0.7993075| 0.837809|
|3  |rowOrderStats(X[cols,rows]) | 0.909741| 0.9137555| 0.9322462| 0.9147075| 0.9167380| 2.385291|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.055931| 1.055741| 1.053881| 1.056047| 1.055408| 1.053479|
|3  |rowOrderStats(X[cols,rows]) | 1.208508| 1.210590| 1.229442| 1.210406| 1.210464| 2.999317|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats_X_S | 744.554| 746.5205| 757.8335| 748.008| 767.5965| 841.012|
|2  |rowOrderStats_X_S | 752.780| 754.8020| 758.2675| 755.703| 757.3445| 795.278|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.011048| 1.011094| 1.000573| 1.010287| 0.986644| 0.9456203|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772721 41.3    1442291 77.1  1442291  77.1
Vcells 1131239  8.7    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772714 41.3    1442291 77.1  1442291  77.1
Vcells 1181321  9.1    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.695563| 0.6979970| 0.7019491| 0.6988775| 0.7003890| 0.781506|
|2  |colOrderStats(X,rows,cols)  | 0.729526| 0.7320000| 0.7393326| 0.7327715| 0.7350360| 0.804006|
|3  |colOrderStats(X[rows,cols]) | 0.852803| 0.8559405| 0.8788626| 0.8572625| 0.8588565| 2.322303|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.048828| 1.048715| 1.053257| 1.048498| 1.049468| 1.028791|
|3  |colOrderStats(X[rows,cols]) | 1.226061| 1.226281| 1.252032| 1.226628| 1.226256| 2.971574|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.719638| 0.7216925| 0.7442859| 0.7231995| 0.7625955| 0.816994|
|2  |rowOrderStats(X,cols,rows)  | 0.754047| 0.7560130| 0.7786369| 0.7578085| 0.8009825| 0.901244|
|3  |rowOrderStats(X[cols,rows]) | 0.890323| 0.8938505| 0.9336041| 0.8953285| 0.9218780| 2.551216|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.047814| 1.047556| 1.046153| 1.047855| 1.050337| 1.103122|
|3  |rowOrderStats(X[cols,rows]) | 1.237182| 1.238548| 1.254362| 1.238010| 1.208869| 3.122686|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on integer+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 695.563| 697.9970| 701.9491| 698.8775| 700.3890| 781.506|
|2  |rowOrderStats_X_S | 719.638| 721.6925| 744.2859| 723.1995| 762.5955| 816.994|


|   |expr              |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats_X_S | 1.034612| 1.033948| 1.060313| 1.034801| 1.088817| 1.04541|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x100,benchmark.png)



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
Ncells  772771 41.3    1442291 77.1  1442291  77.1
Vcells 1222311  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772755 41.3    1442291 77.1  1442291  77.1
Vcells 1222478  9.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats_X_S           | 0.005815| 0.0061385| 0.0066544| 0.0062995| 0.006576| 0.031607|
|2  |colOrderStats(X,rows,cols)  | 0.006310| 0.0065720| 0.0068801| 0.0067395| 0.006974| 0.014637|
|3  |colOrderStats(X[rows,cols]) | 0.007486| 0.0077965| 0.0081013| 0.0079690| 0.008147| 0.016051|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.085125| 1.070620| 1.033916| 1.069847| 1.060523| 0.4630936|
|3  |colOrderStats(X[rows,cols]) | 1.287360| 1.270099| 1.217443| 1.265021| 1.238899| 0.5078305|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 0.005866| 0.0061075| 0.0065884| 0.0062885| 0.006446| 0.031164|
|2  |rowOrderStats(X,cols,rows)  | 0.006315| 0.0065405| 0.0067686| 0.0067080| 0.006946| 0.009119|
|3  |rowOrderStats(X[cols,rows]) | 0.007444| 0.0077665| 0.0081745| 0.0079775| 0.008151| 0.016092|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X,cols,rows)  | 1.076543| 1.070896| 1.027356| 1.066709| 1.077568| 0.2926133|
|3  |rowOrderStats(X[cols,rows]) | 1.269008| 1.271633| 1.240735| 1.268585| 1.264505| 0.5163650|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowOrderStats_X_S | 5.866| 6.1075| 6.58841| 6.2885| 6.446| 31.164|
|1  |colOrderStats_X_S | 5.815| 6.1385| 6.65438| 6.2995| 6.576| 31.607|


|   |expr              |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats_X_S | 0.9913058| 1.005076| 1.010013| 1.001749| 1.020167| 1.014215|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772796 41.3    1442291 77.1  1442291  77.1
Vcells 1228197  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772789 41.3    1442291 77.1  1442291  77.1
Vcells 1238279  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.186674| 0.1872555| 0.1898192| 0.1874445| 0.1879375| 0.229202|
|2  |colOrderStats(X,rows,cols)  | 0.201619| 0.2023070| 0.2055949| 0.2025440| 0.2029880| 0.266077|
|3  |colOrderStats(X[rows,cols]) | 0.203515| 0.2041270| 0.2069472| 0.2044475| 0.2054545| 0.246761|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.080059| 1.080380| 1.083109| 1.080555| 1.080083| 1.160884|
|3  |colOrderStats(X[rows,cols]) | 1.090216| 1.090099| 1.090234| 1.090709| 1.093206| 1.076609|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 0.187150| 0.1878905| 0.1884279| 0.1881515| 0.188493| 0.199479|
|2  |rowOrderStats(X,cols,rows)  | 0.202370| 0.2031950| 0.2039867| 0.2033480| 0.203547| 0.223623|
|3  |rowOrderStats(X[cols,rows]) | 0.203883| 0.2047900| 0.2061232| 0.2052250| 0.205983| 0.242053|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.081325| 1.081454| 1.082572| 1.080767| 1.079865| 1.121035|
|3  |rowOrderStats(X[cols,rows]) | 1.089410| 1.089943| 1.093911| 1.090743| 1.092789| 1.213426|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 186.674| 187.2555| 189.8192| 187.4445| 187.9375| 229.202|
|2  |rowOrderStats_X_S | 187.150| 187.8905| 188.4279| 188.1515| 188.4930| 199.479|


|   |expr              |     min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.00255| 1.003391| 0.9926705| 1.003772| 1.002956| 0.8703196|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772830 41.3    1442291 77.1  1442291  77.1
Vcells 1228503  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772823 41.3    1442291 77.1  1442291  77.1
Vcells 1238585  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|     mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.190553| 0.1914915| 0.192002| 0.1917190| 0.1919395| 0.208728|
|2  |colOrderStats(X,rows,cols)  | 0.207162| 0.2078595| 0.208570| 0.2080975| 0.2083975| 0.219506|
|3  |colOrderStats(X[rows,cols]) | 0.212847| 0.2136330| 0.215324| 0.2139745| 0.2145250| 0.249907|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.087162| 1.085476| 1.086291| 1.085430| 1.085746| 1.051637|
|3  |colOrderStats(X[rows,cols]) | 1.116996| 1.115627| 1.121468| 1.116084| 1.117670| 1.197286|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.198824| 0.1994735| 0.2024532| 0.1998925| 0.2007230| 0.226357|
|2  |rowOrderStats(X,cols,rows)  | 0.216085| 0.2168535| 0.2218606| 0.2173460| 0.2300975| 0.239660|
|3  |rowOrderStats(X[cols,rows]) | 0.217879| 0.2197745| 0.2238123| 0.2207555| 0.2292260| 0.245724|


|   |expr                        |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats(X,cols,rows)  | 1.086815| 1.087129| 1.095861| 1.087314| 1.146343| 1.05877|
|3  |rowOrderStats(X[cols,rows]) | 1.095838| 1.101773| 1.105501| 1.104371| 1.142002| 1.08556|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 190.553| 191.4915| 192.0020| 191.7190| 191.9395| 208.728|
|2  |rowOrderStats_X_S | 198.824| 199.4735| 202.4532| 199.8925| 200.7230| 226.357|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.043405| 1.041683| 1.054433| 1.042633| 1.045762| 1.084459|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772865 41.3    1442291 77.1  1442291  77.1
Vcells 1229677  9.4    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772858 41.3    1442291 77.1  1442291  77.1
Vcells 1239759  9.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S           | 0.172413| 0.1779785| 0.1783564| 0.1788030| 0.1800765| 0.181884|
|2  |colOrderStats(X,rows,cols)  | 0.192164| 0.1973680| 0.1979886| 0.1988515| 0.1996725| 0.206533|
|3  |colOrderStats(X[rows,cols]) | 0.193770| 0.1996120| 0.2004164| 0.2005335| 0.2014450| 0.244437|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.114556| 1.108943| 1.110073| 1.112126| 1.108820| 1.135520|
|3  |colOrderStats(X[rows,cols]) | 1.123871| 1.121551| 1.123685| 1.121533| 1.118664| 1.343917|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S           | 0.159068| 0.1599795| 0.1638304| 0.1614260| 0.1655175| 0.202070|
|2  |rowOrderStats(X,cols,rows)  | 0.175468| 0.1772390| 0.1814299| 0.1784060| 0.1828450| 0.238965|
|3  |rowOrderStats(X[cols,rows]) | 0.181059| 0.1826010| 0.1872381| 0.1850265| 0.1884650| 0.226146|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.103101| 1.107886| 1.107425| 1.105187| 1.104687| 1.182585|
|3  |rowOrderStats(X[cols,rows]) | 1.138249| 1.141403| 1.142878| 1.146200| 1.138641| 1.119147|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|       uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowOrderStats_X_S | 159.068| 159.9795| 163.8304| 161.426| 165.5175| 202.070|
|1  |colOrderStats_X_S | 172.413| 177.9785| 178.3564| 178.803| 180.0765| 181.884|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats_X_S | 1.083895| 1.112508| 1.088665| 1.107647| 1.087961| 0.9001039|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772902 41.3    1442291 77.1  1442291  77.1
Vcells 1273833  9.8    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772895 41.3    1442291 77.1  1442291  77.1
Vcells 1373915 10.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.899139| 1.901649| 1.971803| 1.935324| 2.013600| 2.353930|
|2  |colOrderStats(X,rows,cols)  | 2.049892| 2.052145| 2.111036| 2.070549| 2.144674| 2.328096|
|3  |colOrderStats(X[rows,cols]) | 2.081621| 2.087662| 2.199597| 2.106453| 2.186653| 4.095954|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X,rows,cols)  | 1.079380| 1.079140| 1.070612| 1.069872| 1.065095| 0.9890252|
|3  |colOrderStats(X[rows,cols]) | 1.096087| 1.097817| 1.115526| 1.088424| 1.085943| 1.7400492|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.906809| 1.909021| 1.956000| 1.910519| 1.964730| 2.157841|
|2  |rowOrderStats(X,cols,rows)  | 2.069847| 2.071769| 2.123826| 2.073415| 2.122657| 2.333900|
|3  |rowOrderStats(X[cols,rows]) | 2.091631| 2.096004| 2.192296| 2.099066| 2.165358| 4.093444|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.085503| 1.085252| 1.085801| 1.085263| 1.080382| 1.081590|
|3  |rowOrderStats(X[cols,rows]) | 1.096927| 1.097946| 1.120806| 1.098688| 1.102115| 1.897009|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowOrderStats_X_S | 1.906809| 1.909021| 1.956000| 1.910519| 1.96473| 2.157841|
|1  |colOrderStats_X_S | 1.899139| 1.901649| 1.971803| 1.935324| 2.01360| 2.353930|


|   |expr              |       min|        lq|     mean|   median|       uq|      max|
|:--|:-----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats_X_S | 0.9959776| 0.9961378| 1.008079| 1.012983| 1.024874| 1.090873|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772937 41.3    1442291 77.1  1442291  77.1
Vcells 1275374  9.8    2840179 21.7 46931553 358.1
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X,rows,cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows,cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772930 41.3    1442291 77.1  1442291  77.1
Vcells 1375456 10.5    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X,cols,rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols,rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.869950| 1.873133| 1.918543| 1.874918| 1.927925| 2.231078|
|2  |colOrderStats(X,rows,cols)  | 2.020924| 2.023121| 2.064571| 2.024875| 2.081337| 2.495846|
|3  |colOrderStats(X[rows,cols]) | 2.055448| 2.060398| 2.168078| 2.075704| 2.207260| 3.508265|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X,rows,cols)  | 1.080737| 1.080073| 1.076114| 1.079981| 1.079574| 1.118673|
|3  |colOrderStats(X[rows,cols]) | 1.099199| 1.099974| 1.130065| 1.107091| 1.144889| 1.572453|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.893119| 1.895006| 1.919653| 1.896797| 1.914241| 2.133778|
|2  |rowOrderStats(X,cols,rows)  | 2.052429| 2.055309| 2.095076| 2.057120| 2.094892| 2.315628|
|3  |rowOrderStats(X[cols,rows]) | 2.076347| 2.082247| 2.163185| 2.084585| 2.117112| 3.611477|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X,cols,rows)  | 1.084152| 1.084592| 1.091383| 1.084523| 1.094372| 1.085224|
|3  |rowOrderStats(X[cols,rows]) | 1.096786| 1.098808| 1.126863| 1.099002| 1.105980| 1.692527|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X,rows,cols)() and colOrderStats(X[rows,cols])() on double+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X,cols,rows)() and rowOrderStats(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.869950| 1.873133| 1.918543| 1.874918| 1.927925| 2.231078|
|2  |rowOrderStats_X_S | 1.893119| 1.895006| 1.919653| 1.896797| 1.914241| 2.133778|


|   |expr              |     min|       lq|     mean|  median|        uq|       max|
|:--|:-----------------|-------:|--------:|--------:|-------:|---------:|---------:|
|1  |colOrderStats_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.01239| 1.011677| 1.000579| 1.01167| 0.9929025| 0.9563888|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x100,benchmark.png)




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
Total processing time was 12.3 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowOrderStats_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:48:43 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



