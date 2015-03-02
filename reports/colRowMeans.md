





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
Ncells  653291 34.9    1168576 62.5  1168576  62.5
Vcells 1017292  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651775 34.9    1168576 62.5  1168576  62.5
Vcells 1013040  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.colMeans  | 0.002310| 0.003465| 0.0042662| 0.0040430| 0.005005| 0.014244|   100|a   |
|1  |colMeans   | 0.005005| 0.006545| 0.0083313| 0.0082775| 0.009625| 0.021943|   100|a   |
|3  |apply+mean | 0.129346| 0.133580| 0.1419027| 0.1358900| 0.137815| 0.294106|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colMeans   |  2.166667|  1.888889|  1.952869|  2.047366|  1.923077|  1.540508|   100|a   |
|3  |apply+mean | 55.993939| 38.551227| 33.262086| 33.611180| 27.535464| 20.647711|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.003080| 0.0050055| 0.0063027| 0.0057755| 0.0078925| 0.015399|   100|a   |
|1  |rowMeans   | 0.005775| 0.0098170| 0.0125812| 0.0115500| 0.0150140| 0.041961|   100|a   |
|3  |apply+mean | 0.127805| 0.1364670| 0.1940985| 0.2082610| 0.2330905| 0.297570|   100| b  |


|   |expr       |      min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowMeans   |  1.87500|  1.961243|  1.996173|  1.999827|  1.902312|  2.724917|   100|a   |
|3  |apply+mean | 41.49513| 27.263410| 30.796232| 36.059389| 29.533164| 19.323982|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x10,benchmark.png)
![](figures/rowMeans,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|    lq|     mean|  median|     uq|    max| neval|cld |
|:--------|-----:|-----:|--------:|-------:|------:|------:|-----:|:---|
|colMeans | 5.005| 6.545|  8.33133|  8.2775|  9.625| 21.943|   100|a   |
|rowMeans | 5.775| 9.817| 12.58122| 11.5500| 15.014| 41.961|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMeans | 1.153846| 1.499924| 1.510109| 1.395349| 1.559896| 1.912273|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651839 34.9    1168576 62.5  1168576  62.5
Vcells 1014222  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651833 34.9    1168576 62.5  1168576  62.5
Vcells 1019265  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.012704| 0.0190565| 0.0276714| 0.0267555| 0.0361865| 0.047735|   100|a   |
|1  |colMeans   | 0.016169| 0.0238680| 0.0382307| 0.0354170| 0.0533175| 0.077761|   100|a   |
|3  |apply+mean | 1.097119| 1.3325190| 1.8286472| 1.9166860| 2.0002215| 6.674716|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|1  |colMeans   |  1.272749|  1.252486|  1.381596|  1.323728|  1.473409|   1.629014|   100|a   |
|3  |apply+mean | 86.360123| 69.924645| 66.084353| 71.637084| 55.275351| 139.828553|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.035031| 0.0423460| 0.0522161| 0.051200| 0.0573590| 0.196713|   100|a   |
|1  |rowMeans   | 0.038111| 0.0485055| 0.0600422| 0.057552| 0.0767995| 0.107018|   100|a   |
|3  |apply+mean | 1.140234| 1.2503310| 1.8015811| 1.899941| 2.0021460| 7.074683|   100| b  |


|   |expr       |       min|        lq|     mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|--------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.0000000|   100|a   |
|1  |rowMeans   |  1.087922|  1.145457|  1.14988|  1.124062|  1.338927|  0.5440312|   100|a   |
|3  |apply+mean | 32.549285| 29.526543| 34.50240| 37.108213| 34.905525| 35.9644914|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x100,benchmark.png)
![](figures/rowMeans,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean| median|      uq|     max| neval|cld |
|:--------|------:|-------:|--------:|------:|-------:|-------:|-----:|:---|
|colMeans | 16.169| 23.8680| 38.23072| 35.417| 53.3175|  77.761|   100|a   |
|rowMeans | 38.111| 48.5055| 60.04224| 57.552| 76.7995| 107.018|   100| b  |


|expr     |      min|      lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMeans | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMeans | 2.357041| 2.03224| 1.570523| 1.624982| 1.440418| 1.376243|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651879 34.9    1168576 62.5  1168576  62.5
Vcells 1014721  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651873 34.9    1168576 62.5  1168576  62.5
Vcells 1019764  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.012319| 0.0165540| 0.0239412| 0.0254080| 0.0292575| 0.037726|   100|a   |
|1  |colMeans   | 0.016169| 0.0263705| 0.0329530| 0.0346470| 0.0381110| 0.105093|   100|a   |
|3  |apply+mean | 0.308349| 0.3874570| 0.4928342| 0.5119895| 0.5833980| 0.681369|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colMeans   |  1.312525|  1.592999|  1.376409|  1.363626|  1.302606|  2.785692|   100|a   |
|3  |apply+mean | 25.030360| 23.405642| 20.585148| 20.150720| 19.940118| 18.060992|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.042731| 0.052739| 0.0555112| 0.0538940| 0.0558190| 0.189398|   100|a   |
|1  |rowMeans   | 0.051584| 0.059668| 0.0623558| 0.0615935| 0.0639030| 0.099319|   100|a   |
|3  |apply+mean | 0.488892| 0.529120| 0.5604091| 0.5518325| 0.5910975| 0.780688|   100| b  |


|   |expr       |      min|        lq|     mean|    median|        uq|       max| neval|cld |
|:--|:----------|--------:|---------:|--------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  |  1.00000|  1.000000|  1.00000|  1.000000|  1.000000| 1.0000000|   100|a   |
|1  |rowMeans   |  1.20718|  1.131383|  1.12330|  1.142864|  1.144825| 0.5243931|   100|a   |
|3  |apply+mean | 11.44116| 10.032803| 10.09542| 10.239220| 10.589539| 4.1219443|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x10,benchmark.png)
![](figures/rowMeans,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean|  median|     uq|     max| neval|cld |
|:--------|------:|-------:|--------:|-------:|------:|-------:|-----:|:---|
|colMeans | 16.169| 26.3705| 32.95296| 34.6470| 38.111| 105.093|   100|a   |
|rowMeans | 51.584| 59.6680| 62.35579| 61.5935| 63.903|  99.319|   100| b  |


|expr     |      min|      lq|     mean|   median|      uq|       max| neval|cld |
|:--------|--------:|-------:|--------:|--------:|-------:|---------:|-----:|:---|
|colMeans | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|a   |
|rowMeans | 3.190302| 2.26268| 1.892267| 1.777744| 1.67676| 0.9450582|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651909 34.9    1168576 62.5  1168576  62.5
Vcells 1015417  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651903 34.9    1168576 62.5  1168576  62.5
Vcells 1020460  7.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|       mean|     median|         uq|       max| neval|cld |
|:--|:----------|--------:|---------:|----------:|----------:|----------:|---------:|-----:|:---|
|2  |.colMeans  | 0.015784|  0.031182|  0.0376494|  0.0342620|  0.0469655|  0.135504|   100|a   |
|1  |colMeans   | 0.018479|  0.037726|  0.0465958|  0.0400365|  0.0592840|  0.183624|   100|a   |
|3  |apply+mean | 9.120328| 14.292182| 15.2678557| 15.5486720| 16.5774615| 26.805492|   100| b  |


|   |expr       |        min|         lq|       mean|    median|         uq|        max| neval|cld |
|:--|:----------|----------:|----------:|----------:|---------:|----------:|----------:|-----:|:---|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   100|a   |
|1  |colMeans   |   1.170743|   1.209865|   1.237623|   1.16854|   1.262288|   1.355119|   100|a   |
|3  |apply+mean | 577.821085| 458.347188| 405.527198| 453.81682| 352.971043| 197.820670|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|         lq|       mean|     median|         uq|       max| neval|cld |
|:--|:----------|--------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|2  |.rowMeans  | 0.043886|  0.0506225|  0.0599767|  0.0592835|  0.0646730|  0.180544|   100|a   |
|1  |rowMeans   | 0.048890|  0.0639040|  0.0733848|  0.0706400|  0.0843055|  0.148208|   100|a   |
|3  |apply+mean | 9.229654| 10.4509205| 13.2407195| 13.2516520| 15.3113475| 18.957438|   100| b  |


|   |expr       |        min|         lq|       mean|     median|         uq|         max| neval|cld |
|:--|:----------|----------:|----------:|----------:|----------:|----------:|-----------:|-----:|:---|
|2  |.rowMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|   100|a   |
|1  |rowMeans   |   1.114023|   1.262364|   1.223555|   1.191563|   1.303566|   0.8208968|   100|a   |
|3  |apply+mean | 210.309757| 206.448131| 220.764426| 223.530190| 236.750228| 105.0017613|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x1000,benchmark.png)
![](figures/rowMeans,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|     lq|     mean|  median|      uq|     max| neval|cld |
|:--------|------:|------:|--------:|-------:|-------:|-------:|-----:|:---|
|colMeans | 18.479| 37.726| 46.59577| 40.0365| 59.2840| 183.624|   100|a   |
|rowMeans | 48.890| 63.904| 73.38476| 70.6400| 84.3055| 148.208|   100| b  |


|expr     |      min|       lq|     mean|  median|       uq|       max| neval|cld |
|:--------|--------:|--------:|--------:|-------:|--------:|---------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|   100|a   |
|rowMeans | 2.645706| 1.693898| 1.574923| 1.76439| 1.422062| 0.8071276|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651953 34.9    1168576 62.5  1168576  62.5
Vcells 1015896  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651947 34.9    1168576 62.5  1168576  62.5
Vcells 1065939  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|     median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|----------:|----------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  0.113947|  0.118567|  0.1773261|  0.1547525|  0.224622|  0.412287|   100|a   |
|1  |colMeans   |  0.119337|  0.141279|  0.1976055|  0.2011395|  0.235208|  0.336835|   100|a   |
|3  |apply+mean | 10.899970| 12.062530| 15.7445555| 16.4625520| 18.314950| 25.487025|   100| b  |


|   |expr       |       min|         lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|----------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.colMeans  |  1.000000|   1.000000|  1.000000|   1.00000|  1.000000|  1.0000000|   100|a   |
|1  |colMeans   |  1.047303|   1.191554|  1.114362|   1.29975|  1.047128|  0.8169916|   100|a   |
|3  |apply+mean | 95.658245| 101.735976| 88.788689| 106.37988| 81.536762| 61.8186482|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|        uq|       max| neval|cld |
|:--|:----------|---------:|----------:|----------:|----------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  |  0.326827|  0.3291360|  0.3712119|  0.3508860|  0.417291|  0.511220|   100|a   |
|1  |rowMeans   |  0.332601|  0.3368355|  0.3927887|  0.3701345|  0.449820|  0.516994|   100|a   |
|3  |apply+mean | 10.976960| 12.3481650| 15.0865848| 13.3700255| 17.857048| 24.865710|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |rowMeans   |  1.017667|  1.023393|  1.058125|  1.054857|  1.077953|  1.011295|   100|a   |
|3  |apply+mean | 33.586454| 37.516908| 40.641433| 38.103616| 42.792794| 48.639940|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x1000,benchmark.png)
![](figures/rowMeans,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|      uq|     max| neval|cld |
|:--------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colMeans | 119.337| 141.2790| 197.6055| 201.1395| 235.208| 336.835|   100|a   |
|rowMeans | 332.601| 336.8355| 392.7887| 370.1345| 449.820| 516.994|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMeans | 2.787074| 2.384187| 1.987742| 1.840188| 1.912435| 1.534858|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651984 34.9    1168576 62.5  1168576  62.5
Vcells 1016448  7.8    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  651978 34.9    1168576 62.5  1168576  62.5
Vcells 1066491  8.2    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.105478| 0.110868| 0.1751935| 0.176310| 0.2226965| 0.279862|   100|a   |
|1  |colMeans   | 0.110868| 0.127420| 0.1925895| 0.197867| 0.2536850| 0.339145|   100|a   |
|3  |apply+mean | 2.754346| 3.493457| 4.5096853| 4.431975| 5.2602025| 9.047956|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colMeans   |  1.051101|  1.149295|  1.099296|  1.122268|  1.139151|  1.211829|   100|a   |
|3  |apply+mean | 26.112990| 31.510057| 25.741174| 25.137400| 23.620499| 32.330063|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  | 0.323747| 0.328366| 0.3880036| 0.3512710| 0.4469320|   0.486197|   100|a   |
|1  |rowMeans   | 0.329906| 0.348384| 0.4069048| 0.3755235| 0.4648325|   0.518149|   100|a   |
|3  |apply+mean | 2.804775| 3.676696| 5.6129359| 4.0062155| 5.5277455| 100.683140|   100| b  |


|   |expr       |      min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  | 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|1  |rowMeans   | 1.019024|  1.060963|  1.048714|  1.069042|  1.040052|   1.065718|   100|a   |
|3  |apply+mean | 8.663478| 11.196943| 14.466194| 11.404914| 12.368203| 207.083014|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x100,benchmark.png)
![](figures/rowMeans,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|      lq|     mean|   median|       uq|     max| neval|cld |
|:--------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMeans | 110.868| 127.420| 192.5895| 197.8670| 253.6850| 339.145|   100|a   |
|rowMeans | 329.906| 348.384| 406.9048| 375.5235| 464.8325| 518.149|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|a   |
|rowMeans | 2.975665| 2.734139| 2.112809| 1.897858| 1.832322| 1.52781|   100| b  |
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
Ncells  652030 34.9    1168576 62.5  1168576  62.5
Vcells 1132168  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652015 34.9    1168576 62.5  1168576  62.5
Vcells 1132296  8.7    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.002695| 0.0046205| 0.0057444| 0.005583| 0.0069300| 0.013474|   100|a   |
|1  |colMeans   | 0.005776| 0.0096250| 0.0118691| 0.010780| 0.0142445| 0.026178|   100|a   |
|3  |apply+mean | 0.129731| 0.1697655| 0.1921854| 0.201717| 0.2049885| 0.381490|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colMeans   |  2.143228|  2.083108|  2.066198|  1.930862|  2.055483|  1.942853|   100|a   |
|3  |apply+mean | 48.137662| 36.741803| 33.456011| 36.130575| 29.579870| 28.313047|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.003081| 0.005390| 0.0069648| 0.0061605| 0.007315| 0.064289|   100|a   |
|1  |rowMeans   | 0.005775| 0.010395| 0.0124966| 0.0117420| 0.015014| 0.026948|   100|a   |
|3  |apply+mean | 0.130885| 0.200369| 0.1996072| 0.2105710| 0.214613| 0.381105|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|   100|a   |
|1  |rowMeans   |  1.874391|  1.928571|  1.794262|  1.906014|  2.052495| 0.4191697|   100|a   |
|3  |apply+mean | 42.481337| 37.174211| 28.659555| 34.180830| 29.338756| 5.9279970|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x10,benchmark.png)
![](figures/rowMeans,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |   min|     lq|     mean| median|      uq|    max| neval|cld |
|:--------|-----:|------:|--------:|------:|-------:|------:|-----:|:---|
|colMeans | 5.776|  9.625| 11.86911| 10.780| 14.2445| 26.178|   100|a   |
|rowMeans | 5.775| 10.395| 12.49662| 11.742| 15.0140| 26.948|   100|a   |


|expr     |       min|   lq|     mean|   median|       uq|      max| neval|cld |
|:--------|---------:|----:|--------:|--------:|--------:|--------:|-----:|:---|
|colMeans | 1.0000000| 1.00| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMeans | 0.9998269| 1.08| 1.052869| 1.089239| 1.054021| 1.029414|   100|a   |
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652055 34.9    1168576 62.5  1168576  62.5
Vcells 1133031  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652049 34.9    1168576 62.5  1168576  62.5
Vcells 1143074  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.011550| 0.0165540| 0.0202341| 0.018479| 0.0240605| 0.037726|   100|a   |
|1  |colMeans   | 0.015014| 0.0213655| 0.0288109| 0.025023| 0.0381110| 0.058899|   100|a   |
|3  |apply+mean | 1.141774| 1.2709260| 1.7573114| 1.879153| 1.9461345| 7.621317|   100| b  |


|   |expr       |       min|        lq|     mean|     median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|--------:|----------:|---------:|----------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.00000|   1.000000|  1.000000|   1.000000|   100|a   |
|1  |colMeans   |  1.299913|  1.290655|  1.42388|   1.354132|  1.583965|   1.561231|   100|a   |
|3  |apply+mean | 98.854892| 76.774556| 86.84900| 101.691298| 80.885040| 202.017627|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.027332| 0.0284875| 0.0361019| 0.032722| 0.0400365| 0.085845|   100|a   |
|1  |rowMeans   | 0.031182| 0.0327220| 0.0425114| 0.039074| 0.0461955| 0.076992|   100|a   |
|3  |apply+mean | 1.136384| 1.2430165| 1.7250523| 1.789651| 1.9649975| 7.594371|   100| b  |


|   |expr       |       min|        lq|      mean|   median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|--------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.0000000|   100|a   |
|1  |rowMeans   |  1.140861|  1.148644|  1.177538|  1.19412|  1.153835|  0.8968723|   100|a   |
|3  |apply+mean | 41.577053| 43.633752| 47.782814| 54.69261| 49.080152| 88.4660842|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x100,benchmark.png)
![](figures/rowMeans,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean| median|      uq|    max| neval|cld |
|:--------|------:|-------:|--------:|------:|-------:|------:|-----:|:---|
|colMeans | 15.014| 21.3655| 28.81093| 25.023| 38.1110| 58.899|   100|a   |
|rowMeans | 31.182| 32.7220| 42.51141| 39.074| 46.1955| 76.992|   100| b  |


|expr     |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|rowMeans | 2.076862| 1.531535| 1.475531| 1.561523| 1.21213| 1.307187|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652095 34.9    1168576 62.5  1168576  62.5
Vcells 1133998  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652089 34.9    1168576 62.5  1168576  62.5
Vcells 1144041  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.012319| 0.014629| 0.0163692| 0.0153990| 0.0184785| 0.024638|   100|a   |
|1  |colMeans   | 0.015014| 0.018864| 0.0239258| 0.0223280| 0.0269475| 0.099319|   100|a   |
|3  |apply+mean | 0.323362| 0.409207| 0.5366497| 0.5183415| 0.5785870| 4.112848|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|1  |colMeans   |  1.218768|  1.289494|  1.461639|  1.449964|  1.458316|   4.031131|   100|a   |
|3  |apply+mean | 26.249046| 27.972315| 32.784135| 33.660725| 31.311362| 166.931082|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  | 0.034262| 0.0404215| 0.0425846| 0.0419610| 0.0438850| 0.087386|   100|a   |
|1  |rowMeans   | 0.043501| 0.0483125| 0.0518927| 0.0513915| 0.0535095| 0.088155|   100|a   |
|3  |apply+mean | 0.506985| 0.5526025| 0.6217938| 0.5943690| 0.6155420| 4.182910|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   100|a   |
|1  |rowMeans   |  1.269657|  1.195218|  1.218581|  1.224744|  1.219312|  1.00880|   100|a   |
|3  |apply+mean | 14.797297| 13.671004| 14.601394| 14.164796| 14.026250| 47.86705|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x10,benchmark.png)
![](figures/rowMeans,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean|  median|      uq|    max| neval|cld |
|:--------|------:|-------:|--------:|-------:|-------:|------:|-----:|:---|
|colMeans | 15.014| 18.8640| 23.92585| 22.3280| 26.9475| 99.319|   100|a   |
|rowMeans | 43.501| 48.3125| 51.89274| 51.3915| 53.5095| 88.155|   100| b  |


|expr     |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|rowMeans | 2.897362| 2.561095| 2.168899| 2.301662| 1.985694| 0.8875945|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652125 34.9    1168576 62.5  1168576  62.5
Vcells 1134016  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652119 34.9    1168576 62.5  1168576  62.5
Vcells 1144059  8.8    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|         lq|       mean|     median|         uq|       max| neval|cld |
|:--|:----------|--------:|----------:|----------:|----------:|----------:|---------:|-----:|:---|
|2  |.colMeans  | 0.013474|  0.0200185|  0.0286261|  0.0277180|  0.0394585|  0.048505|   100|a   |
|1  |colMeans   | 0.017324|  0.0281025|  0.0389237|  0.0317605|  0.0521625|  0.073527|   100|a   |
|3  |apply+mean | 9.174606| 12.4028290| 14.9094060| 15.2857485| 15.9315080| 34.406406|   100| b  |


|   |expr       |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   100|a   |
|1  |colMeans   |   1.285735|   1.403827|   1.359728|   1.145844|   1.321959|   1.515864|   100|a   |
|3  |apply+mean | 680.911830| 619.568349| 520.832778| 551.473717| 403.753513| 709.337305|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|       mean|     median|        uq|       max| neval|cld |
|:--|:----------|--------:|---------:|----------:|----------:|---------:|---------:|-----:|:---|
|2  |.rowMeans  | 0.035801|  0.043116|  0.0533093|  0.0500450|  0.057359|  0.278322|   100|a   |
|1  |rowMeans   | 0.039651|  0.043116|  0.0635568|  0.0602465|  0.078531|  0.096240|   100|a   |
|3  |apply+mean | 9.345911| 10.114278| 13.3887881| 13.5671220| 15.714009| 20.630832|   100| b  |


|   |expr       |        min|      lq|       mean|     median|         uq|        max| neval|cld |
|:--|:----------|----------:|-------:|----------:|----------:|----------:|----------:|-----:|:---|
|2  |.rowMeans  |   1.000000|   1.000|   1.000000|   1.000000|   1.000000|  1.0000000|   100|a   |
|1  |rowMeans   |   1.107539|   1.000|   1.192228|   1.203847|   1.369114|  0.3457865|   100|a   |
|3  |apply+mean | 261.051674| 234.583| 251.152953| 271.098451| 273.958917| 74.1257680|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x1000,benchmark.png)
![](figures/rowMeans,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean|  median|      uq|    max| neval|cld |
|:--------|------:|-------:|--------:|-------:|-------:|------:|-----:|:---|
|colMeans | 17.324| 28.1025| 38.92369| 31.7605| 52.1625| 73.527|   100|a   |
|rowMeans | 39.651| 43.1160| 63.55685| 60.2465| 78.5310| 96.240|   100| b  |


|expr     |     min|       lq|     mean| median|       uq|      max| neval|cld |
|:--------|-------:|--------:|--------:|------:|--------:|--------:|-----:|:---|
|colMeans | 1.00000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|   100|a   |
|rowMeans | 2.28879| 1.534241| 1.632858| 1.8969| 1.505507| 1.308907|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652169 34.9    1168576 62.5  1168576  62.5
Vcells 1135178  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652163 34.9    1168576 62.5  1168576  62.5
Vcells 1235221  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|        uq|       max| neval|cld |
|:--|:----------|---------:|----------:|----------:|----------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  0.091620|  0.1041305|  0.1545445|  0.1314625|  0.191323|  0.949682|   100|a   |
|1  |colMeans   |  0.097394|  0.1185670|  0.1593064|  0.1453215|  0.209416|  0.297571|   100|a   |
|3  |apply+mean | 11.414652| 14.0469665| 17.6354527| 17.6861280| 19.614939| 27.557693|   100| b  |


|   |expr       |        min|         lq|       mean|     median|         uq|        max| neval|cld |
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|-----:|:---|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.0000000|   100|a   |
|1  |colMeans   |   1.063021|   1.138639|   1.030813|   1.105422|   1.094568|  0.3133375|   100|a   |
|3  |apply+mean | 124.586902| 134.897715| 114.112465| 134.533635| 102.522642| 29.0178112|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|        uq|        max| neval|cld |
|:--|:----------|---------:|----------:|----------:|----------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  |  0.245986|  0.2475260|  0.2766672|  0.2521455|  0.292566|   0.383030|   100|a   |
|1  |rowMeans   |  0.250991|  0.2573425|  0.3008153|  0.3058465|  0.328944|   0.406127|   100|a   |
|3  |apply+mean | 11.351520| 12.5317885| 16.2290623| 14.4790775| 17.568524| 110.776245|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|   100|a   |
|1  |rowMeans   |  1.020347|  1.039659|  1.087282|  1.212976|  1.124341|   1.060301|   100|a   |
|3  |apply+mean | 46.147016| 50.628170| 58.659142| 57.423502| 60.049782| 289.210362|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x1000,benchmark.png)
![](figures/rowMeans,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|      uq|     max| neval|cld |
|:--------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|:---|
|colMeans |  97.394| 118.5670| 159.3064| 145.3215| 209.416| 297.571|   100|a   |
|rowMeans | 250.991| 257.3425| 300.8153| 305.8465| 328.944| 406.127|   100| b  |


|expr     |      min|      lq|     mean|  median|       uq|      max| neval|cld |
|:--------|--------:|-------:|--------:|-------:|--------:|--------:|-----:|:---|
|colMeans | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|   100|a   |
|rowMeans | 2.577068| 2.17044| 1.888281| 2.10462| 1.570768| 1.364807|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652200 34.9    1168576 62.5  1168576  62.5
Vcells 1135197  8.7    2742208 21.0 42431529 323.8
> colStats <- microbenchmark(colMeans = colMeans(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  652194 34.9    1168576 62.5  1168576  62.5
Vcells 1235240  9.5    2742208 21.0 42431529 323.8
> rowStats <- microbenchmark(rowMeans = rowMeans(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, FUN = mean, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max| neval|cld |
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|:---|
|2  |.colMeans  | 0.101629| 0.113755| 0.1432076| 0.1214535| 0.1838165| 0.243291|   100|a   |
|1  |colMeans   | 0.107403| 0.126651| 0.1658237| 0.1455140| 0.2088385| 0.300650|   100|a   |
|3  |apply+mean | 2.950672| 3.809119| 5.1446127| 4.8646625| 5.7387005| 9.382481|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|       max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|-----:|:---|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   100|a   |
|1  |colMeans   |  1.056814|  1.113366|  1.157925|  1.198105|  1.136125|  1.235763|   100|a   |
|3  |apply+mean | 29.033760| 33.485289| 35.924170| 40.053704| 31.219725| 38.564850|   100| b  |
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:----------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|2  |.rowMeans  | 0.243291| 0.2461790| 0.2929970| 0.2916035| 0.318935|  0.506985|   100|a   |
|1  |rowMeans   | 0.249451| 0.2550325| 0.3088109| 0.3073865| 0.332409|  0.483118|   100|a   |
|3  |apply+mean | 3.047681| 4.3085970| 5.6808727| 5.1266235| 6.934559| 10.211672|   100| b  |


|   |expr       |       min|        lq|      mean|    median|        uq|        max| neval|cld |
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|-----:|:---|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|   100|a   |
|1  |rowMeans   |  1.025319|  1.035964|  1.053973|  1.054125|  1.042247|  0.9529237|   100|a   |
|3  |apply+mean | 12.526896| 17.501887| 19.388842| 17.580802| 21.742861| 20.1419608|   100| b  |
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x100,benchmark.png)
![](figures/rowMeans,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|       uq|     max| neval|cld |
|:--------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|:---|
|colMeans | 107.403| 126.6510| 165.8237| 145.5140| 208.8385| 300.650|   100|a   |
|rowMeans | 249.451| 255.0325| 308.8109| 307.3865| 332.4090| 483.118|   100| b  |


|expr     |     min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--------|-------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|colMeans | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|rowMeans | 2.32257| 2.013663| 1.862284| 2.112419| 1.591704| 1.606912|   100| b  |
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x100,benchmark.png)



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
 [1] Rcpp_0.11.4         splines_3.2.0       MASS_7.3-39        
 [4] munsell_0.4.2       lattice_0.20-30     colorspace_1.2-4   
 [7] R.cache_0.11.1-9000 multcomp_1.3-9      stringr_0.6.2      
[10] plyr_1.8.1          tools_3.2.0         grid_3.2.0         
[13] gtable_0.1.2        TH.data_1.0-6       survival_2.38-1    
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] formatR_1.0.3       base64enc_0.1-3     mime_0.2.1         
[22] evaluate_0.5.7      labeling_0.3        sandwich_2.3-2     
[25] scales_0.2.4        mvtnorm_1.0-2       zoo_1.7-12         
[28] Cairo_1.5-6         proto_0.3-10       
```
Total processing time was 47.19 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:17:31 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



