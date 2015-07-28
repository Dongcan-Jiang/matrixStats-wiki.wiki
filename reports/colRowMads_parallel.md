





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks on multicore processing

This report benchmark the performance of colMads() and rowMads() on multicore processing.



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
Ncells 619543 33.1    1168576 62.5  1168576  62.5
Vcells 951839  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618211 33.1    1168576 62.5  1168576  62.5
Vcells 948272  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads              | 0.006447| 0.006584| 0.0067114| 0.0066555| 0.0067835| 0.007350|
|2  |colMads(mc.cores=2L) | 0.006594| 0.006732| 0.0071822| 0.0067975| 0.0069430| 0.036718|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(mc.cores=2L) | 1.022801| 1.022479| 1.070157| 1.021336| 1.023513| 4.995646|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.006400| 0.0064915| 0.0066289| 0.0065565| 0.0066420| 0.009398|
|2  |rowMads(mc.cores=2L) | 0.006517| 0.0066665| 0.0070332| 0.0067570| 0.0068685| 0.030642|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowMads              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 1.018281| 1.026958| 1.060992| 1.03058| 1.034101| 3.260481|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|   max|
|:--|:-------|-----:|------:|-------:|------:|------:|-----:|
|2  |rowMads | 6.400| 6.4915| 6.62889| 6.5565| 6.6420| 9.398|
|1  |colMads | 6.447| 6.5840| 6.71139| 6.6555| 6.7835| 7.350|


|   |expr    |      min|       lq|     mean| median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|------:|--------:|---------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000|
|1  |colMads | 1.007344| 1.014249| 1.012446| 1.0151| 1.021304| 0.7820813|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618271 33.1    1168576 62.5  1168576  62.5
Vcells 949295  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618265 33.1    1168576 62.5  1168576  62.5
Vcells 954338  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads              | 0.505401| 0.506635| 0.5079967| 0.5070950| 0.5077815| 0.534517|
|2  |colMads(mc.cores=2L) | 0.505771| 0.506880| 0.5091238| 0.5073345| 0.5084140| 0.551537|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(mc.cores=2L) | 1.000732| 1.000484| 1.002219| 1.000472| 1.001246| 1.031842|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.505708| 0.5066115| 0.5099498| 0.5070550| 0.5082425| 0.575094|
|2  |rowMads(mc.cores=2L) | 0.506168| 0.5069825| 0.5104342| 0.5074855| 0.5084820| 0.571312|


|   |expr                 |     min|       lq|    mean|   median|       uq|       max|
|:--|:--------------------|-------:|--------:|-------:|--------:|--------:|---------:|
|1  |rowMads              | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(mc.cores=2L) | 1.00091| 1.000732| 1.00095| 1.000849| 1.000471| 0.9934237|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowMads | 505.708| 506.6115| 509.9498| 507.055| 508.2425| 575.094|
|1  |colMads | 505.401| 506.6350| 507.9967| 507.095| 507.7815| 534.517|


|   |expr    |       min|       lq|      mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowMads | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads | 0.9993929| 1.000046| 0.9961701| 1.000079| 0.999093| 0.9294428|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618306 33.1    1168576 62.5  1168576  62.5
Vcells 949531  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618300 33.1    1168576 62.5  1168576  62.5
Vcells 954574  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads              | 0.338533| 0.3594080| 0.3651714| 0.3695575| 0.3703965| 0.429889|
|2  |colMads(mc.cores=2L) | 0.339345| 0.3595645| 0.3652630| 0.3696605| 0.3704910| 0.402729|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(mc.cores=2L) | 1.002399| 1.000435| 1.000251| 1.000279| 1.000255| 0.9368209|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.339617| 0.3406535| 0.3425490| 0.3410095| 0.3417135| 0.386213|
|2  |rowMads(mc.cores=2L) | 0.340157| 0.3408230| 0.3415232| 0.3412110| 0.3418515| 0.347859|


|   |expr                 |     min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|-------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMads              | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(mc.cores=2L) | 1.00159| 1.000498| 0.9970055| 1.000591| 1.000404| 0.9006921|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 339.617| 340.6535| 342.5490| 341.0095| 341.7135| 386.213|
|1  |colMads | 338.533| 359.4080| 365.1714| 369.5575| 370.3965| 429.889|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9968082| 1.055055| 1.066041| 1.083716| 1.083939| 1.113088|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618341 33.1    1168576 62.5  1168576  62.5
Vcells 950109  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618335 33.1    1168576 62.5  1168576  62.5
Vcells 955152  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMads              | 0.463492| 0.4651310| 0.4669873| 0.465997| 0.4671080| 0.523403|
|2  |colMads(mc.cores=2L) | 0.462831| 0.4655635| 0.4669726| 0.466388| 0.4672355| 0.488526|


|   |expr                 |       min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|---------:|-------:|---------:|--------:|--------:|---------:|
|1  |colMads              | 1.0000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(mc.cores=2L) | 0.9985739| 1.00093| 0.9999686| 1.000839| 1.000273| 0.9333649|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowMads              | 0.477752| 0.480155| 0.4965982| 0.4953340| 0.509276| 0.550933|
|2  |rowMads(mc.cores=2L) | 0.477716| 0.480565| 0.4979305| 0.5072975| 0.509083| 0.567934|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 0.9999246| 1.000854| 1.002683| 1.024152| 0.999621| 1.030859|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+10x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|-------:|-------:|
|1  |colMads | 463.492| 465.131| 466.9873| 465.997| 467.108| 523.403|
|2  |rowMads | 477.752| 480.155| 496.5982| 495.334| 509.276| 550.933|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.030766| 1.032301| 1.063408| 1.062955| 1.090275| 1.052598|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618378 33.1    1168576 62.5  1168576  62.5
Vcells 950495  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618372 33.1    1168576 62.5  1168576  62.5
Vcells 1000538  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 4.982186| 4.985836| 5.046083| 4.989001| 5.013540| 5.880577|
|1  |colMads              | 4.982380| 4.986179| 5.091632| 4.992467| 5.128632| 5.740467|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads              | 1.000039| 1.000069| 1.009027| 1.000695| 1.022956| 0.9761741|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 4.989437| 4.993404| 5.073279| 4.997643| 5.029509| 5.675614|
|2  |rowMads(mc.cores=2L) | 4.989731| 4.992770| 5.089125| 4.997740| 5.033495| 5.691860|


|   |expr                 |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 1.000059| 0.9998729| 1.003123| 1.000019| 1.000793| 1.002862|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+100x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 4.982380| 4.986179| 5.091632| 4.992467| 5.128632| 5.740467|
|2  |rowMads | 4.989437| 4.993404| 5.073279| 4.997643| 5.029509| 5.675614|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colMads | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads | 1.001416| 1.001449| 0.9963954| 1.001037| 0.9806726| 0.9887025|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 618416 33.1    1168576 62.5  1168576  62.5
Vcells 950988  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618410 33.1    1168576 62.5  1168576  62.5
Vcells 1001031  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 3.814982| 3.819692| 3.894761| 3.821973| 3.927943| 4.316284|
|2  |colMads(mc.cores=2L) | 3.814564| 3.819497| 3.890227| 3.822568| 3.908000| 4.319950|


|   |expr                 |       min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMads              | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |colMads(mc.cores=2L) | 0.9998904| 0.9999488| 0.9988358| 1.000156| 0.9949228| 1.000849|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 3.845708| 3.848171| 3.889566| 3.850208| 3.930489| 4.364864|
|2  |rowMads(mc.cores=2L) | 3.841759| 3.848088| 3.899992| 3.850549| 3.957251| 4.509890|


|   |expr                 |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 0.9989731| 0.9999786| 1.002681| 1.000088| 1.006809| 1.033226|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on integer+1000x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.814982| 3.819692| 3.894761| 3.821973| 3.927943| 4.316284|
|2  |rowMads | 3.845708| 3.848171| 3.889566| 3.850208| 3.930489| 4.364864|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.008054| 1.007456| 0.998666| 1.007388| 1.000648| 1.011255|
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
Ncells  618460 33.1    1168576 62.5  1168576  62.5
Vcells 1067308  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618445 33.1    1168576 62.5  1168576  62.5
Vcells 1067436  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads              | 0.010350| 0.0105715| 0.0107489| 0.0106860| 0.010822| 0.013421|
|2  |colMads(mc.cores=2L) | 0.010613| 0.0107390| 0.0111513| 0.0108075| 0.010963| 0.034494|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colMads(mc.cores=2L) | 1.025411| 1.015845| 1.037436| 1.01137| 1.013029| 2.570151|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads              | 0.010304| 0.0104685| 0.0106103| 0.010539| 0.0106255| 0.013403|
|2  |rowMads(mc.cores=2L) | 0.010456| 0.0106045| 0.0109722| 0.010688| 0.0108215| 0.035476|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads(mc.cores=2L) | 1.014752| 1.012991| 1.034114| 1.014138| 1.018446| 2.64687|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowMads | 10.304| 10.4685| 10.61028| 10.539| 10.6255| 13.403|
|1  |colMads | 10.350| 10.5715| 10.74891| 10.686| 10.8220| 13.421|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 1.004464| 1.009839| 1.013066| 1.013948| 1.018493| 1.001343|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618487 33.1    1168576 62.5  1168576  62.5
Vcells 1067318  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618481 33.1    1168576 62.5  1168576  62.5
Vcells 1077361  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|     mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|--------:|---------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.916853| 0.9436360| 0.959431| 0.9451325| 0.9743355| 1.069141|
|1  |colMads              | 0.917407| 0.9438795| 0.963337| 0.9460515| 1.0008520| 1.024217|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colMads(mc.cores=2L) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads              | 1.000604| 1.000258| 1.004071| 1.000972| 1.027215| 0.9579812|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads              | 0.915752| 0.9174080| 0.9195722| 0.917997| 0.9192390| 0.967319|
|2  |rowMads(mc.cores=2L) | 0.916825| 0.9175155| 0.9200545| 0.918164| 0.9194035| 0.963620|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 1.001172| 1.000117| 1.000525| 1.000182| 1.000179| 0.996176|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 915.752| 917.4080| 919.5722| 917.9970|  919.239|  967.319|
|1  |colMads | 917.407| 943.8795| 963.3370| 946.0515| 1000.852| 1024.217|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colMads | 1.001807| 1.028855| 1.047592| 1.030561| 1.088783| 1.05882|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618522 33.1    1168576 62.5  1168576  62.5
Vcells 1068124  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618516 33.1    1168576 62.5  1168576  62.5
Vcells 1078167  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colMads(mc.cores=2L) | 0.882990| 0.8841695| 0.8957129| 0.885188| 0.9043440| 0.993671|
|1  |colMads              | 0.882964| 0.8838860| 0.8969335| 0.885225| 0.9083475| 0.991155|


|   |expr                 |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |colMads(mc.cores=2L) | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads              | 0.9999706| 0.9996794| 1.001363| 1.000042| 1.004427| 0.997468|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.882737| 0.8837360| 0.8891652| 0.8844975| 0.8859595| 1.006992|
|2  |rowMads(mc.cores=2L) | 0.882607| 0.8838255| 0.8892565| 0.8848490| 0.8859315| 1.015469|


|   |expr                 |       min|       lq|     mean|   median|        uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowMads              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 0.9998527| 1.000101| 1.000103| 1.000397| 0.9999684| 1.008418|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x10 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 882.737| 883.736| 889.1652| 884.4975| 885.9595| 1006.992|
|1  |colMads | 882.964| 883.886| 896.9335| 885.2250| 908.3475|  991.155|


|   |expr    |      min|      lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|-------:|--------:|
|2  |rowMads | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMads | 1.000257| 1.00017| 1.008737| 1.000822| 1.02527| 0.984273|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618557 33.1    1168576 62.5  1168576  62.5
Vcells 1069078  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618551 33.1    1168576 62.5  1168576  62.5
Vcells 1079121  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads              | 0.838396| 0.8396365| 0.8708108| 0.8435890| 0.9157080| 0.924379|
|2  |colMads(mc.cores=2L) | 0.838290| 0.8397930| 0.8736269| 0.8581385| 0.9153345| 1.015577|


|   |expr                 |       min|       lq|     mean|   median|        uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMads              | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |colMads(mc.cores=2L) | 0.9998736| 1.000186| 1.003234| 1.017247| 0.9995921| 1.098659|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads              | 0.838274| 0.839069| 0.8403162| 0.8396195| 0.8405640| 0.859987|
|2  |rowMads(mc.cores=2L) | 0.837915| 0.839111| 0.8406665| 0.8396780| 0.8407655| 0.877927|


|   |expr                 |       min|      lq|     mean|  median|      uq|      max|
|:--|:--------------------|---------:|-------:|--------:|-------:|-------:|--------:|
|1  |rowMads              | 1.0000000| 1.00000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowMads(mc.cores=2L) | 0.9995717| 1.00005| 1.000417| 1.00007| 1.00024| 1.020861|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+10x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMads | 838.274| 839.0690| 840.3162| 839.6195| 840.564| 859.987|
|1  |colMads | 838.396| 839.6365| 870.8108| 843.5890| 915.708| 924.379|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 1.000145| 1.000676| 1.036289| 1.004728| 1.089397| 1.074876|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618585 33.1    1168576 62.5  1168576  62.5
Vcells 1069088  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618588 33.1    1168576 62.5  1168576  62.5
Vcells 1169146  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 9.295689| 9.299810| 9.429703| 9.308915| 9.348987| 10.47422|
|2  |colMads(mc.cores=2L) | 9.296143| 9.300773| 9.484730| 9.317099| 9.384961| 10.61604|


|   |expr                 |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads              | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |colMads(mc.cores=2L) | 1.000049| 1.000104| 1.005836| 1.000879| 1.003848| 1.01354|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads              | 9.30298| 9.307237| 9.444142| 9.321929| 9.353708| 10.48184|
|2  |rowMads(mc.cores=2L) | 9.30263| 9.308193| 9.432398| 9.324371| 9.346185| 10.77673|


|   |expr                 |       min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|---------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads(mc.cores=2L) | 0.9999624| 1.000103| 0.9987564| 1.000262| 0.9991957| 1.028133|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+100x1000 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.295689| 9.299810| 9.429703| 9.308915| 9.348987| 10.47422|
|2  |rowMads | 9.302980| 9.307237| 9.444142| 9.321929| 9.353708| 10.48184|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.000784| 1.000799| 1.001531| 1.001398| 1.000505| 1.000728|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618632 33.1    1168576 62.5  1168576  62.5
Vcells 1070243  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), `colMads(mc.cores=2L)` = colMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  618626 33.1    1168576 62.5  1168576  62.5
Vcells 1170286  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), `rowMads(mc.cores=2L)` = rowMads(X, 
+     na.rm = FALSE, mc.cores = 2L), unit = "ms")
```

_Table: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads              | 9.207932| 9.212148| 9.439729| 9.229808| 9.382305| 10.47565|
|2  |colMads(mc.cores=2L) | 9.206685| 9.212220| 9.377579| 9.232694| 9.270247| 10.51839|


|   |expr                 |       min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|---------:|--------:|---------:|--------:|---------:|--------:|
|1  |colMads              | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |colMads(mc.cores=2L) | 0.9998646| 1.000008| 0.9934161| 1.000313| 0.9880564| 1.004081|
_Table: Benchmarking of rowMads() and rowMads(mc.cores=2L)() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 9.210275| 9.214649| 9.376016| 9.234960| 9.291332| 10.27336|
|1  |rowMads              | 9.209915| 9.214909| 9.435725| 9.250063| 9.489418| 10.64675|


|   |expr                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads(mc.cores=2L) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMads              | 0.9999609| 1.000028| 1.006368| 1.001635| 1.021319| 1.036345|
_Figure: Benchmarking of colMads() and colMads(mc.cores=2L)() on double+1000x100 data  as well as rowMads() and rowMads(mc.cores=2L)() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 9.207932| 9.212148| 9.439729| 9.229808| 9.382305| 10.47565|
|2  |rowMads | 9.209915| 9.214909| 9.435725| 9.250063| 9.489418| 10.64675|


|   |expr    |      min|     lq|      mean|   median|       uq|      max|
|:--|:-------|--------:|------:|---------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.0000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.000215| 1.0003| 0.9995758| 1.002195| 1.011416| 1.016334|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 20.26 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMads_parallel')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2015-07-27 23:44:00 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



