





[matrixStats]: Benchmark report

---------------------------------------



# colMeans() and rowMeans() benchmarks

This report benchmark the performance of colMeans() and rowMeans() against alternative methods.

## Alternative methods

* .colMeans() and .rowMeans()
* apply() + mean()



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
Ncells 621100 33.2    1168576 62.5  1168576  62.5
Vcells 954558  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619764 33.1    1168576 62.5  1168576  62.5
Vcells 951133  7.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.001836| 0.0023830| 0.0029175| 0.0027205| 0.0032755| 0.015250|
|1  |colMeans   | 0.004255| 0.0047770| 0.0058160| 0.0056290| 0.0065510| 0.015713|
|3  |apply+mean | 0.061300| 0.0628735| 0.0650453| 0.0635840| 0.0641310| 0.113302|


|   |expr       |       min|        lq|      mean|    median|     uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|------:|--------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000| 1.000000|
|1  |colMeans   |  2.317538|  2.004616|  1.993484|  2.069105|  2.000| 1.030361|
|3  |apply+mean | 33.387800| 26.384180| 22.294733| 23.372174| 19.579| 7.429639|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.001804| 0.0022790| 0.0025428| 0.0024680| 0.0027230| 0.008126|
|1  |rowMeans   | 0.003788| 0.0045815| 0.0052530| 0.0051270| 0.0058575| 0.011616|
|3  |apply+mean | 0.061251| 0.0624790| 0.0638602| 0.0632025| 0.0637790| 0.114825|


|   |expr       |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |rowMeans   |  2.099778|  2.010311|  2.065866|  2.077391|  2.15112|  1.429486|
|3  |apply+mean | 33.952883| 27.415094| 25.114612| 25.608792| 23.42233| 14.130569|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x10,benchmark.png)
![](figures/rowMeans,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMeans | 3.788| 4.5815| 5.25298|  5.127| 5.8575| 11.616|
|1  |colMeans | 4.255| 4.7770| 5.81603|  5.629| 6.5510| 15.713|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.123284| 1.042672| 1.107187| 1.097913| 1.118395| 1.352703|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619826 33.2    1168576 62.5  1168576  62.5
Vcells 952313  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619820 33.2    1168576 62.5  1168576  62.5
Vcells 957356  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.010617| 0.011132| 0.0119094| 0.0116280| 0.0122530| 0.033258|
|1  |colMeans   | 0.012870| 0.013803| 0.0152318| 0.0151255| 0.0158905| 0.033748|
|3  |apply+mean | 0.563667| 0.587023| 0.6359659| 0.6106520| 0.6203170| 3.524969|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colMeans   |  1.212207|  1.239939|  1.278972|  1.300783|  1.296866|   1.014733|
|3  |apply+mean | 53.090986| 52.732932| 53.400152| 52.515652| 50.625724| 105.988604|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.028067| 0.028672| 0.0290567| 0.028977| 0.0293055| 0.034080|
|1  |rowMeans   | 0.030538| 0.031003| 0.0320194| 0.031983| 0.0327210| 0.037809|
|3  |apply+mean | 0.568807| 0.582797| 0.6296338| 0.608789| 0.6137880| 3.507946|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |rowMeans   |  1.088039|  1.081299|  1.101965|  1.103737|  1.116548|   1.109419|
|3  |apply+mean | 20.266042| 20.326346| 21.669164| 21.009387| 20.944464| 102.932688|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x100,benchmark.png)
![](figures/rowMeans,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMeans | 12.870| 13.803| 15.23184| 15.1255| 15.8905| 33.748|
|2  |rowMeans | 30.538| 31.003| 32.01944| 31.9830| 32.7210| 37.809|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.372805| 2.246106| 2.102139| 2.114509| 2.059155| 1.120333|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619853 33.2    1168576 62.5  1168576  62.5
Vcells 952782  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619856 33.2    1168576 62.5  1168576  62.5
Vcells 957840  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.010168| 0.010658| 0.0113352| 0.0109685| 0.0118575| 0.021643|
|1  |colMeans   | 0.012848| 0.013296| 0.0142432| 0.0137950| 0.0153980| 0.018771|
|3  |apply+mean | 0.159785| 0.162105| 0.1639853| 0.1628830| 0.1645500| 0.210664|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|1  |colMeans   |  1.263572|  1.247514|  1.256555|  1.257693|  1.298587| 0.8673012|
|3  |apply+mean | 15.714496| 15.209702| 14.466961| 14.850071| 13.877293| 9.7335859|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.rowMeans  | 0.028043| 0.0287515| 0.0293566| 0.0289990| 0.029339| 0.046874|
|1  |rowMeans   | 0.030357| 0.0310445| 0.0323597| 0.0322240| 0.032744| 0.065432|
|3  |apply+mean | 0.160203| 0.1619955| 0.1641255| 0.1631925| 0.164106| 0.206073|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowMeans   | 1.082516| 1.079752| 1.102299| 1.111211| 1.116057| 1.395912|
|3  |apply+mean | 5.712763| 5.634332| 5.590763| 5.627522| 5.593442| 4.396318|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x10,benchmark.png)
![](figures/rowMeans,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|     uq|    max|
|:--|:--------|------:|-------:|--------:|------:|------:|------:|
|1  |colMeans | 12.848| 13.2960| 14.24325| 13.795| 15.398| 18.771|
|2  |rowMeans | 30.357| 31.0445| 32.35969| 32.224| 32.744| 65.432|


|   |expr     |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMeans | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMeans | 2.36278| 2.334875| 2.271932| 2.335919| 2.12651| 3.485803|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619900 33.2    1168576 62.5  1168576  62.5
Vcells 953130  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619894 33.2    1168576 62.5  1168576  62.5
Vcells 958173  7.4    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.012976| 0.013606| 0.0151743| 0.0146835| 0.0161180| 0.023129|
|1  |colMeans   | 0.015715| 0.016677| 0.0192427| 0.0185670| 0.0206055| 0.048161|
|3  |apply+mean | 4.353869| 4.494527| 4.7439835| 4.6045225| 4.7875075| 6.339421|


|   |expr       |        min|         lq|       mean|    median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|---------:|----------:|----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|
|1  |colMeans   |   1.211082|   1.225709|   1.268109|   1.26448|   1.278415|   2.082278|
|3  |apply+mean | 335.532444| 330.334191| 312.632566| 313.58481| 297.028633| 274.089714|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.033239| 0.0341185| 0.0356193| 0.0351645| 0.0358195| 0.053635|
|1  |rowMeans   | 0.035886| 0.0366165| 0.0389192| 0.0391005| 0.0402325| 0.050256|
|3  |apply+mean | 4.375209| 4.4659230| 4.7127034| 4.5552225| 4.6969535| 6.165734|


|   |expr       |        min|         lq|       mean|     median|         uq|         max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|-----------:|
|2  |.rowMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|
|1  |rowMeans   |   1.079635|   1.073215|   1.092645|   1.111931|   1.123201|   0.9370001|
|3  |apply+mean | 131.628779| 130.894471| 132.307728| 129.540375| 131.128394| 114.9572854|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x1000,benchmark.png)
![](figures/rowMeans,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans | 15.715| 16.6770| 19.24268| 18.5670| 20.6055| 48.161|
|2  |rowMeans | 35.886| 36.6165| 38.91921| 39.1005| 40.2325| 50.256|


|   |expr     |      min|       lq|     mean|   median|       uq|    max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowMeans | 2.283551| 2.195629| 2.022546| 2.105914| 1.952513| 1.0435|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619933 33.2    1168576 62.5  1168576  62.5
Vcells 954043  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619927 33.2    1168576 62.5  1168576  62.5
Vcells 1004086  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.087573| 0.0883490| 0.0920653| 0.0893185| 0.0946505| 0.118576|
|1  |colMeans   | 0.091835| 0.0924865| 0.0961095| 0.0932760| 0.0986605| 0.108522|
|3  |apply+mean | 5.583125| 5.7118790| 6.1154205| 5.7927020| 5.9498015| 8.859805|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colMeans   |  1.048668|  1.046831|  1.043928|  1.044308|  1.042366|  0.9152105|
|3  |apply+mean | 63.753954| 64.651315| 66.424843| 64.854448| 62.860751| 74.7183663|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |.rowMeans  | 0.259938| 0.2607170| 0.2638086| 0.2620695| 0.264273|  0.300597|
|1  |rowMeans   | 0.263579| 0.2645145| 0.2683426| 0.2663255| 0.269462|  0.305581|
|3  |apply+mean | 5.646766| 5.7621540| 6.2178674| 5.8582725| 5.987582| 13.077202|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|
|1  |rowMeans   |  1.014007|  1.014566|  1.017187|  1.01624|  1.019635|  1.01658|
|3  |apply+mean | 21.723511| 22.101183| 23.569620| 22.35389| 22.656804| 43.50410|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x1000,benchmark.png)
![](figures/rowMeans,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colMeans |  91.835|  92.4865|  96.10947|  93.2760|  98.6605| 108.522|
|2  |rowMeans | 263.579| 264.5145| 268.34263| 266.3255| 269.4620| 305.581|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.870137| 2.860034| 2.792052| 2.855241| 2.731205| 2.815844|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 619970 33.2    1168576 62.5  1168576  62.5
Vcells 954605  7.3    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  619964 33.2    1168576 62.5  1168576  62.5
Vcells 1004648  7.7    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.086616| 0.0871915| 0.0881432| 0.0875165| 0.0882045| 0.101402|
|1  |colMeans   | 0.090606| 0.0910910| 0.0924417| 0.0917600| 0.0923810| 0.113274|
|3  |apply+mean | 1.421666| 1.4343605| 1.5651521| 1.4407945| 1.4546490| 2.970718|


|   |expr       |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |colMeans   |  1.046065|  1.044723|  1.048767|  1.048488|  1.04735|  1.117079|
|3  |apply+mean | 16.413434| 16.450692| 17.756920| 16.463118| 16.49178| 29.296444|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.260717| 0.261320| 0.2628170| 0.2617555| 0.2622620| 0.280915|
|1  |rowMeans   | 0.264258| 0.264875| 0.2668116| 0.2655285| 0.2672185| 0.284818|
|3  |apply+mean | 1.437592| 1.451688| 1.6038910| 1.4575655| 1.4758560| 3.131430|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowMeans   | 1.013582| 1.013604| 1.015199| 1.014414| 1.018899|  1.013894|
|3  |apply+mean | 5.513994| 5.555210| 6.102691| 5.568424| 5.627411| 11.147251|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x100,benchmark.png)
![](figures/rowMeans,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colMeans |  90.606|  91.091|  92.44169|  91.7600|  92.3810| 113.274|
|2  |rowMeans | 264.258| 264.875| 266.81160| 265.5285| 267.2185| 284.818|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMeans | 2.916562| 2.907806| 2.886269| 2.893728| 2.89257| 2.514416|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x100,benchmark.png)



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
Ncells  620015 33.2    1168576 62.5  1168576  62.5
Vcells 1070342  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620000 33.2    1168576 62.5  1168576  62.5
Vcells 1070470  8.2    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.001971| 0.0023445| 0.0028406| 0.0026885| 0.0032170| 0.009132|
|1  |colMeans   | 0.004256| 0.0047815| 0.0056478| 0.0054625| 0.0063760| 0.009753|
|3  |apply+mean | 0.061842| 0.0634850| 0.0647070| 0.0642005| 0.0647745| 0.111326|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  2.15931|  2.039454|  1.988235|  2.031802|  1.981971|  1.068003|
|3  |apply+mean | 31.37595| 27.078268| 22.779262| 23.879673| 20.135064| 12.190758|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.001797| 0.0022045| 0.0025200| 0.0024960| 0.0027865| 0.005390|
|1  |rowMeans   | 0.003830| 0.0045485| 0.0051915| 0.0049185| 0.0057795| 0.009640|
|3  |apply+mean | 0.061803| 0.0627830| 0.0641409| 0.0634535| 0.0641865| 0.111941|


|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans   |  2.13133|  2.06328|  2.060119|  1.970553|  2.074107|  1.788497|
|3  |apply+mean | 34.39232| 28.47947| 25.452843| 25.422075| 23.034811| 20.768275|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x10,benchmark.png)
![](figures/rowMeans,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|   max|
|:--|:--------|-----:|------:|-------:|------:|------:|-----:|
|2  |rowMeans | 3.830| 4.5485| 5.19148| 4.9185| 5.7795| 9.640|
|1  |colMeans | 4.256| 4.7815| 5.64780| 5.4625| 6.3760| 9.753|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMeans | 1.111227| 1.051226| 1.087898| 1.110603| 1.10321| 1.011722|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620042 33.2    1168576 62.5  1168576  62.5
Vcells 1071128  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620036 33.2    1168576 62.5  1168576  62.5
Vcells 1081171  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.009456| 0.0100500| 0.0107653| 0.0106310| 0.0110610| 0.020439|
|1  |colMeans   | 0.012284| 0.0132075| 0.0142987| 0.0144305| 0.0147860| 0.031274|
|3  |apply+mean | 0.592378| 0.6058430| 0.6440504| 0.6119685| 0.6319765| 3.191337|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colMeans   |  1.299069|  1.314179|  1.328222|  1.357398|  1.336769|   1.530114|
|3  |apply+mean | 62.645728| 60.282886| 59.826738| 57.564528| 57.135566| 156.139586|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.028027| 0.0285590| 0.0289482| 0.0288615| 0.0292325| 0.035044|
|1  |rowMeans   | 0.030461| 0.0310905| 0.0320072| 0.0318435| 0.0326915| 0.041609|
|3  |apply+mean | 0.591956| 0.6023150| 0.6472358| 0.6075715| 0.6209590| 3.950914|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |rowMeans   |  1.086845|  1.088641|  1.105669|  1.103321|  1.118327|   1.187336|
|3  |apply+mean | 21.120919| 21.090199| 22.358374| 21.051279| 21.242076| 112.741525|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x100,benchmark.png)
![](figures/rowMeans,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans | 12.284| 13.2075| 14.29866| 14.4305| 14.7860| 31.274|
|2  |rowMeans | 30.461| 31.0905| 32.00719| 31.8435| 32.6915| 41.609|


|   |expr     |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMeans | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMeans | 2.47973| 2.354003| 2.238475| 2.20668| 2.210977| 1.330466|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620078 33.2    1168576 62.5  1168576  62.5
Vcells 1071152  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620072 33.2    1168576 62.5  1168576  62.5
Vcells 1081195  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |.colMeans  | 0.010131| 0.010574| 0.0112247| 0.010832| 0.011786| 0.020989|
|1  |colMeans   | 0.012767| 0.013450| 0.0143500| 0.013907| 0.015303| 0.019709|
|3  |apply+mean | 0.176591| 0.179230| 0.1978794| 0.180343| 0.183005| 1.735620|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colMeans   |  1.260191|  1.271988|  1.278433|  1.283881|  1.298405|  0.9390157|
|3  |apply+mean | 17.430757| 16.950066| 17.628987| 16.649095| 15.527321| 82.6918862|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |.rowMeans  | 0.025855| 0.0286435| 0.0297743| 0.029084| 0.030750| 0.047053|
|1  |rowMeans   | 0.030182| 0.0313910| 0.0337442| 0.032285| 0.034385| 0.054579|
|3  |apply+mean | 0.177438| 0.1815785| 0.2056103| 0.186539| 0.196030| 1.658259|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowMeans   | 1.167356| 1.095921| 1.133330| 1.110060| 1.118211|  1.159947|
|3  |apply+mean | 6.862812| 6.339257| 6.905619| 6.413801| 6.374959| 35.242365|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x10,benchmark.png)
![](figures/rowMeans,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean| median|     uq|    max|
|:--|:--------|------:|------:|--------:|------:|------:|------:|
|1  |colMeans | 12.767| 13.450| 14.34998| 13.907| 15.303| 19.709|
|2  |rowMeans | 30.182| 31.391| 33.74415| 32.285| 34.385| 54.579|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.364064| 2.333903| 2.351512| 2.321493| 2.246945| 2.769242|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620116 33.2    1168576 62.5  1168576  62.5
Vcells 1072123  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620110 33.2    1168576 62.5  1168576  62.5
Vcells 1082166  8.3    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |.colMeans  | 0.010111| 0.0109020| 0.0129692| 0.011830| 0.014294| 0.022000|
|1  |colMeans   | 0.013235| 0.0140975| 0.0171479| 0.015802| 0.019234| 0.028440|
|3  |apply+mean | 4.411931| 4.5900210| 4.8626699| 4.731923| 5.034338| 6.355584|


|   |expr       |       min|         lq|       mean|     median|       uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|--------:|----------:|
|2  |.colMeans  |   1.00000|   1.000000|   1.000000|   1.000000|   1.0000|   1.000000|
|1  |colMeans   |   1.30897|   1.293111|   1.322205|   1.335757|   1.3456|   1.292727|
|3  |apply+mean | 436.34962| 421.025592| 374.939853| 399.993491| 352.1993| 288.890182|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.033452| 0.0341065| 0.0351590| 0.035063| 0.0357140| 0.044045|
|1  |rowMeans   | 0.036397| 0.0375295| 0.0392815| 0.038965| 0.0404245| 0.053025|
|3  |apply+mean | 4.429013| 4.5686445| 4.7788017| 4.642230| 4.7649970| 6.085031|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.rowMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |rowMeans   |   1.088037|   1.100362|   1.117252|   1.111285|   1.131895|   1.203882|
|3  |apply+mean | 132.399049| 133.952311| 135.919651| 132.396829| 133.420983| 138.154864|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x1000,benchmark.png)
![](figures/rowMeans,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMeans | 13.235| 14.0975| 17.14794| 15.802| 19.2340| 28.440|
|2  |rowMeans | 36.397| 37.5295| 39.28150| 38.965| 40.4245| 53.025|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.750057| 2.662139| 2.290742| 2.465827| 2.101721| 1.864451|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620149 33.2    1168576 62.5  1168576  62.5
Vcells 1073271  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620143 33.2    1168576 62.5  1168576  62.5
Vcells 1173314  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.077198| 0.0786615| 0.0811424| 0.0802525| 0.0818975|  0.109928|
|1  |colMeans   | 0.081548| 0.0826740| 0.0861312| 0.0846345| 0.0877275|  0.109949|
|3  |apply+mean | 5.826257| 5.8914970| 6.9265779| 5.9328875| 6.1449215| 54.728275|


|   |expr       |       min|       lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colMeans   |  1.056349|  1.05101|  1.061483|  1.054603|  1.071187|   1.000191|
|3  |apply+mean | 75.471605| 74.89683| 85.363268| 73.927759| 75.031857| 497.855642|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.260065| 0.261065| 0.2678557| 0.2628040| 0.2661810|  0.306588|
|1  |rowMeans   | 0.264034| 0.265019| 0.2720146| 0.2671775| 0.2716745|  0.305125|
|3  |apply+mean | 5.865577| 5.944185| 6.6000675| 6.0013075| 6.6427415| 10.362976|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |rowMeans   |  1.015262|  1.015146|  1.015527|  1.016642|  1.020638|  0.9952281|
|3  |apply+mean | 22.554273| 22.768983| 24.640387| 22.835678| 24.955731| 33.8009837|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x1000,benchmark.png)
![](figures/rowMeans,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|-------:|---------:|--------:|--------:|-------:|
|1  |colMeans |  81.548|  82.674|  86.13121|  84.6345|  87.7275| 109.949|
|2  |rowMeans | 264.034| 265.019| 272.01459| 267.1775| 271.6745| 305.125|


|   |expr     |      min|       lq|     mean|   median|     uq|     max|
|:--|:--------|--------:|--------:|--------:|--------:|------:|-------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.00000|
|2  |rowMeans | 3.237774| 3.205591| 3.158142| 3.156839| 3.0968| 2.77515|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620186 33.2    1168576 62.5  1168576  62.5
Vcells 1073296  8.2    2840179 21.7 46931553 358.1
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  620180 33.2    1168576 62.5  1168576  62.5
Vcells 1173339  9.0    2840179 21.7 46931553 358.1
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colMeans  | 0.085366| 0.0859690| 0.0873266| 0.086480| 0.0880065| 0.095396|
|1  |colMeans   | 0.089140| 0.0899935| 0.0916758| 0.091315| 0.0925550| 0.101066|
|3  |apply+mean | 1.601198| 1.6126780| 1.9014044| 1.622327| 1.6460635| 3.192821|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.04421|  1.046813|  1.049803|  1.055909|  1.051684|  1.059436|
|3  |apply+mean | 18.75686| 18.758832| 21.773480| 18.759557| 18.703885| 33.469129|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.260461| 0.2612375| 0.2646013| 0.2619925| 0.2631335|  0.328798|
|1  |rowMeans   | 0.264245| 0.2649720| 0.2707664| 0.2662560| 0.2700400|  0.358823|
|3  |apply+mean | 1.628311| 1.6449270| 2.4130656| 1.6662675| 1.7524950| 48.376075|


|   |expr       |      min|       lq|    mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|----------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   1.000000|
|1  |rowMeans   | 1.014528| 1.014295| 1.02330| 1.016273| 1.026247|   1.091317|
|3  |apply+mean | 6.251650| 6.296673| 9.11963| 6.359982| 6.660098| 147.130077|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x100,benchmark.png)
![](figures/rowMeans,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|      mean|  median|      uq|     max|
|:--|:--------|-------:|--------:|---------:|-------:|-------:|-------:|
|1  |colMeans |  89.140|  89.9935|  91.67575|  91.315|  92.555| 101.066|
|2  |rowMeans | 264.245| 264.9720| 270.76642| 266.256| 270.040| 358.823|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans | 2.964382| 2.944346| 2.953523| 2.915797| 2.917617| 3.550383|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x100,benchmark.png)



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
Total processing time was 13.77 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-07-27 23:44:33 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



