





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
+ }
```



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732475 92.6    2637877 140.9  2164898 115.7
Vcells 1722321 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732584 92.6    2637877 140.9  2164898 115.7
Vcells 1722807 13.2    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.004398| 0.0060280| 0.0085884| 0.0072430| 0.0078085| 0.174195|
|2  |colVarColMeans            | 0.013591| 0.0159805| 0.0176289| 0.0172660| 0.0189590| 0.029481|
|4  |genefilter::rowVars(t(.)) | 0.026705| 0.0291425| 0.0317799| 0.0312460| 0.0329930| 0.063823|
|3  |apply+var                 | 0.190915| 0.1965915| 0.2076158| 0.2025585| 0.2137455| 0.293757|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colVarColMeans            |  3.090268|  2.651045|  2.052642|  2.383819|  2.427995| 0.1692414|
|4  |genefilter::rowVars(t(.)) |  6.072078|  4.834522|  3.700337|  4.313958|  4.225267| 0.3663882|
|3  |apply+var                 | 43.409504| 32.613056| 24.174004| 27.966105| 27.373439| 1.6863687|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.003929| 0.0045215| 0.0076322| 0.0060935| 0.0071815| 0.170928|
|2  |rowVarRowMeans      | 0.012031| 0.0142825| 0.0157308| 0.0154220| 0.0172300| 0.022920|
|4  |genefilter::rowVars | 0.021179| 0.0225585| 0.0242972| 0.0237460| 0.0254455| 0.053526|
|3  |apply+var           | 0.188015| 0.1935490| 0.1989199| 0.1964765| 0.2000925| 0.259176|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowVarRowMeans      |  3.062102|  3.158797|  2.061103|  2.530894|  2.399220| 0.1340915|
|4  |genefilter::rowVars |  5.390430|  4.989163|  3.183497|  3.896939|  3.543201| 0.3131494|
|3  |apply+var           | 47.853143| 42.806370| 26.063176| 32.243620| 27.862215| 1.5162876|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|     max|
|:--|:-------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowVars | 3.929| 4.5215| 7.63222| 6.0935| 7.1815| 170.928|
|1  |colVars | 4.398| 6.0280| 8.58839| 7.2430| 7.8085| 174.195|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.119369| 1.333186| 1.125281| 1.188644| 1.087308| 1.019113|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733044 92.6    2637877 140.9  2637877 140.9
Vcells 1724415 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733038 92.6    2637877 140.9  2637877 140.9
Vcells 1729458 13.2    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.057961| 0.0606345| 0.0632529| 0.0623585| 0.0644615| 0.077300|
|2  |colVarColMeans            | 0.067474| 0.0700305| 0.0736420| 0.0714545| 0.0743150| 0.137578|
|4  |genefilter::rowVars(t(.)) | 0.170142| 0.1757855| 0.2328526| 0.1805535| 0.2209040| 2.185651|
|3  |apply+var                 | 1.869275| 1.9022865| 1.9764155| 1.9181570| 1.9516725| 4.338178|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  1.164128|  1.154961|  1.164247|  1.145866|  1.152859|  1.779793|
|4  |genefilter::rowVars(t(.)) |  2.935457|  2.899100|  3.681297|  2.895411|  3.426914| 28.274916|
|3  |apply+var                 | 32.250565| 31.373006| 31.246263| 30.760153| 30.276560| 56.121319|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowVars             | 0.057877| 0.0608755| 0.0641326| 0.063421| 0.066727| 0.094767|
|2  |rowVarRowMeans      | 0.101210| 0.1042570| 0.1083253| 0.105768| 0.111114| 0.161979|
|4  |genefilter::rowVars | 0.153069| 0.1557720| 0.2113904| 0.160023| 0.167514| 2.731152|
|3  |apply+var           | 1.879462| 1.9135360| 2.0263430| 1.954115| 2.039614| 4.449997|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  1.748708|  1.712627|  1.689081|  1.667713|  1.665203|  1.709234|
|4  |genefilter::rowVars |  2.644729|  2.558862|  3.296143|  2.523186|  2.510438| 28.819652|
|3  |apply+var           | 32.473383| 31.433598| 31.596122| 30.811797| 30.566555| 46.957242|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 57.961| 60.6345| 63.25286| 62.3585| 64.4615| 77.300|
|2  |rowVars | 57.877| 60.8755| 64.13265| 63.4210| 66.7270| 94.767|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 0.9985507| 1.003975| 1.013909| 1.017039| 1.035145| 1.225964|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733081 92.6    2637877 140.9  2637877 140.9
Vcells 1725198 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733075 92.6    2637877 140.9  2637877 140.9
Vcells 1730241 13.3    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.057885| 0.0608085| 0.0632938| 0.0630920| 0.0644400| 0.081197|
|2  |colVarColMeans            | 0.066227| 0.0689175| 0.0898066| 0.0703995| 0.0725290| 1.956982|
|4  |genefilter::rowVars(t(.)) | 0.170549| 0.1735535| 0.2172659| 0.1774590| 0.1822915| 2.110376|
|3  |apply+var                 | 0.346272| 0.3527250| 0.3812334| 0.3583785| 0.3757160| 2.155757|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colVarColMeans            | 1.144113| 1.133353| 1.418883| 1.115823| 1.125528| 24.10165|
|4  |genefilter::rowVars(t(.)) | 2.946342| 2.854099| 3.432655| 2.812702| 2.828856| 25.99081|
|3  |apply+var                 | 5.982068| 5.800587| 6.023231| 5.680253| 5.830478| 26.54971|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.059336| 0.0622430| 0.0636667| 0.0637415| 0.0648145| 0.079759|
|2  |rowVarRowMeans      | 0.100433| 0.1028725| 0.1057229| 0.1040535| 0.1055995| 0.170182|
|4  |genefilter::rowVars | 0.152335| 0.1543600| 0.2298926| 0.1556080| 0.1583060| 1.980445|
|3  |apply+var           | 0.344535| 0.3496280| 0.3556638| 0.3531550| 0.3585565| 0.422085|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.692615| 1.652756| 1.660568| 1.632429| 1.629257|  2.133703|
|4  |genefilter::rowVars | 2.567328| 2.479958| 3.610876| 2.441235| 2.442447| 24.830364|
|3  |apply+var           | 5.806509| 5.617146| 5.586338| 5.540425| 5.532041|  5.292005|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 57.885| 60.8085| 63.29384| 63.0920| 64.4400| 81.197|
|2  |rowVars | 59.336| 62.2430| 63.66672| 63.7415| 64.8145| 79.759|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowVars | 1.025067| 1.023591| 1.005891| 1.010295| 1.005812| 0.98229|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733120 92.6    2637877 140.9  2637877 140.9
Vcells 1726017 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733114 92.6    2637877 140.9  2637877 140.9
Vcells 1731060 13.3    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |  0.060835|  0.0660065|  0.0745105|  0.0774745|  0.0809300|   0.103220|
|2  |colVarColMeans            |  0.079696|  0.0843940|  0.0931860|  0.0916795|  0.0988435|   0.152198|
|4  |genefilter::rowVars(t(.)) |  0.192042|  0.2033205|  0.2197129|  0.2203140|  0.2316850|   0.286984|
|3  |apply+var                 | 16.830574| 17.1108760| 19.1913332| 17.4255055| 18.7154050| 137.053382|


|   |expr                      |        min|         lq|       mean|     median|         uq|         max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.000000|
|2  |colVarColMeans            |   1.310035|   1.278571|   1.250642|   1.183351|   1.221346|    1.474501|
|4  |genefilter::rowVars(t(.)) |   3.156768|   3.080310|   2.948749|   2.843697|   2.862783|    2.780314|
|3  |apply+var                 | 276.659390| 259.230167| 257.565383| 224.919238| 231.254232| 1327.779326|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowVars             |  0.061353|  0.0656265|  0.0740306|  0.0762775|  0.0824680|  0.091189|
|2  |rowVarRowMeans      |  0.115044|  0.1171515|  0.1242622|  0.1222710|  0.1307535|  0.143528|
|4  |genefilter::rowVars |  0.172951|  0.1787090|  0.1893723|  0.1874625|  0.1983535|  0.222831|
|3  |apply+var           | 16.822393| 17.2385320| 18.1764932| 17.3855740| 19.0501525| 21.908385|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   1.875116|   1.785125|   1.678526|   1.602976|   1.585506|   1.573962|
|4  |genefilter::rowVars |   2.818949|   2.723123|   2.558028|   2.457638|   2.405218|   2.443617|
|3  |apply+var           | 274.190227| 262.676388| 245.526791| 227.925325| 231.000540| 240.252498|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|2  |rowVars | 61.353| 65.6265| 74.03059| 76.2775| 82.468|  91.189|
|1  |colVars | 60.835| 66.0065| 74.51053| 77.4745| 80.930| 103.220|


|   |expr    |       min|      lq|     mean|   median|        uq|      max|
|:--|:-------|---------:|-------:|--------:|--------:|---------:|--------:|
|2  |rowVars | 1.0000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colVars | 0.9915571| 1.00579| 1.006483| 1.015693| 0.9813503| 1.131935|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733153 92.6    2637877 140.9  2637877 140.9
Vcells 1726566 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733147 92.6    2637877 140.9  2637877 140.9
Vcells 1776609 13.6    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|2  |colVarColMeans            |  0.536835|  0.5500985|  1.8899318|  0.5625965|  0.5765405| 117.45718|
|1  |colVars                   |  0.542246|  0.5529450|  0.5698914|  0.5644375|  0.5760295|   0.75348|
|4  |genefilter::rowVars(t(.)) |  1.444324|  1.5067465|  3.4131941|  1.5934740|  3.4428690| 117.62835|
|3  |apply+var                 | 18.985895| 19.1601045| 20.0530288| 19.3588255| 21.0612665|  23.32650|


|   |expr                      |       min|        lq|       mean|    median|         uq|       max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|----------:|---------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.0000000| 1.0000000|
|1  |colVars                   |  1.010079|  1.005175|  0.3015407|  1.003272|  0.9991137| 0.0064149|
|4  |genefilter::rowVars(t(.)) |  2.690443|  2.739049|  1.8059880|  2.832357|  5.9715996| 1.0014573|
|3  |apply+var                 | 35.366351| 34.830316| 10.6104513| 34.409787| 36.5304198| 0.1985957|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|    median|         uq|        max|
|:--|:-------------------|---------:|----------:|----------:|---------:|----------:|----------:|
|1  |rowVars             |  0.550682|  0.5677260|  0.5952739|  0.585046|  0.6197905|   0.695632|
|2  |rowVarRowMeans      |  0.874728|  0.8850875|  0.9718077|  0.897220|  0.9208900|   3.238745|
|4  |genefilter::rowVars |  1.307382|  1.3485650|  2.0612069|  1.388604|  3.4197210|   4.198175|
|3  |apply+var           | 18.934061| 19.2409995| 21.4868416| 19.687874| 21.5970960| 137.290572|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.588445|  1.559005|  1.632539|  1.533589|  1.485809|   4.655831|
|4  |genefilter::rowVars |  2.374114|  2.375380|  3.462620|  2.373495|  5.517543|   6.035052|
|3  |apply+var           | 34.382931| 33.891348| 36.095724| 33.651840| 34.845800| 197.360921|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars | 542.246| 552.945| 569.8914| 564.4375| 576.0295| 753.480|
|2  |rowVars | 550.682| 567.726| 595.2739| 585.0460| 619.7905| 695.632|


|   |expr    |      min|       lq|     mean|   median|      uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowVars | 1.015557| 1.026731| 1.044539| 1.036512| 1.07597| 0.9232256|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733188 92.6    2637877 140.9  2637877 140.9
Vcells 1727214 13.2    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733182 92.6    2637877 140.9  2637877 140.9
Vcells 1777257 13.6    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|     mean|    median|        uq|        max|
|:--|:-------------------------|--------:|---------:|--------:|---------:|---------:|----------:|
|2  |colVarColMeans            | 0.526483| 0.5320305| 0.645583| 0.5414470| 0.5544910|   2.320300|
|1  |colVars                   | 0.536700| 0.5500400| 0.565150| 0.5587555| 0.5724665|   0.668249|
|4  |genefilter::rowVars(t(.)) | 1.439857| 1.4788740| 4.434125| 1.5422840| 3.1236845| 117.413534|
|3  |apply+var                 | 3.272813| 3.3322505| 3.702707| 3.3984950| 3.5441045|   5.354881|


|   |expr                      |      min|       lq|      mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|----------:|
|2  |colVarColMeans            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000|  1.0000000|
|1  |colVars                   | 1.019406| 1.033851| 0.8754103| 1.031967| 1.032418|  0.2880011|
|4  |genefilter::rowVars(t(.)) | 2.734859| 2.779679| 6.8684048| 2.848449| 5.633427| 50.6027384|
|3  |apply+var                 | 6.216370| 6.263270| 5.7354471| 6.276690| 6.391636|  2.3078399|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|        max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |rowVars             | 0.561016| 0.5732375| 0.5886588| 0.5822395| 0.596282|   0.669740|
|2  |rowVarRowMeans      | 0.874322| 0.8793730| 0.9269859| 0.8872905| 0.901373|   2.666113|
|4  |genefilter::rowVars | 1.299311| 1.3189945| 1.8699134| 1.3564345| 2.979369|   3.326149|
|3  |apply+var           | 3.293240| 3.3644335| 4.9960998| 3.4318345| 4.990912| 118.005560|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowVarRowMeans      | 1.558462| 1.534047| 1.574742| 1.523927| 1.511656|   3.980818|
|4  |genefilter::rowVars | 2.315996| 2.300956| 3.176566| 2.329685| 4.996577|   4.966329|
|3  |apply+var           | 5.870136| 5.869179| 8.487259| 5.894197| 8.370052| 176.196076|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 536.700| 550.0400| 565.1500| 558.7555| 572.4665| 668.249|
|2  |rowVars | 561.016| 573.2375| 588.6588| 582.2395| 596.2820| 669.740|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.045306| 1.042174| 1.041598| 1.042029| 1.041602| 1.002231|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733232 92.6    2637877 140.9  2637877 140.9
Vcells 1843053 14.1    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733217 92.6    2637877 140.9  2637877 140.9
Vcells 1843181 14.1    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.004136| 0.0059525| 0.0067989| 0.0070450| 0.0074330| 0.023617|
|2  |colVarColMeans            | 0.013702| 0.0153250| 0.0165658| 0.0161645| 0.0181350| 0.027502|
|4  |genefilter::rowVars(t(.)) | 0.026886| 0.0285135| 0.0305648| 0.0302005| 0.0317750| 0.060522|
|3  |apply+var                 | 0.188766| 0.1915920| 0.1952137| 0.1929890| 0.1961895| 0.258056|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  3.312863|  2.574549|  2.436558|  2.294464|  2.439795|  1.164500|
|4  |genefilter::rowVars(t(.)) |  6.500484|  4.790172|  4.495579|  4.286799|  4.274855|  2.562646|
|3  |apply+var                 | 45.639749| 32.186812| 28.712705| 27.393754| 26.394390| 10.926705|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.003830| 0.0044720| 0.0062740| 0.0061215| 0.0071335| 0.024053|
|2  |rowVarRowMeans      | 0.012233| 0.0136145| 0.0152842| 0.0153025| 0.0164690| 0.026277|
|4  |genefilter::rowVars | 0.021330| 0.0225385| 0.0245780| 0.0238125| 0.0255140| 0.055211|
|3  |apply+var           | 0.188841| 0.1914805| 0.1962882| 0.1938410| 0.1963845| 0.257887|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  3.193995|  3.044387|  2.436121|  2.499796|  2.308684|  1.092462|
|4  |genefilter::rowVars |  5.569191|  5.039915|  3.917451|  3.889978|  3.576645|  2.295389|
|3  |apply+var           | 49.305744| 42.817643| 31.286030| 31.665605| 27.529894| 10.721615|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowVars | 3.830| 4.4720| 6.27399| 6.1215| 7.1335| 24.053|
|1  |colVars | 4.136| 5.9525| 6.79886| 7.0450| 7.4330| 23.617|


|   |expr    |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 1.079896| 1.33106| 1.083658| 1.150862| 1.041985| 0.9818734|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733260 92.6    2637877 140.9  2637877 140.9
Vcells 1843960 14.1    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733254 92.6    2637877 140.9  2637877 140.9
Vcells 1854003 14.2    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVarColMeans            | 0.040324| 0.0431220| 0.0454475| 0.0447805| 0.0461785| 0.073736|
|1  |colVars                   | 0.047062| 0.0492225| 0.0522657| 0.0515425| 0.0535725| 0.065877|
|4  |genefilter::rowVars(t(.)) | 0.187988| 0.1919345| 0.2388762| 0.1953620| 0.2022335| 2.322476|
|3  |apply+var                 | 1.893963| 1.9203815| 2.0415386| 1.9395005| 1.9843450| 4.255640|


|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.167096|  1.141471|  1.150024|  1.151003|  1.160118|  0.8934171|
|4  |genefilter::rowVars(t(.)) |  4.661938|  4.450965|  5.256094|  4.362658|  4.379386| 31.4971791|
|3  |apply+var                 | 46.968629| 44.533684| 44.920842| 43.311274| 42.971188| 57.7145492|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.046773| 0.0492155| 0.0520025| 0.0512565| 0.0535870| 0.076309|
|2  |rowVarRowMeans      | 0.076261| 0.0784665| 0.1242825| 0.0801225| 0.0812115| 2.267684|
|4  |genefilter::rowVars | 0.169454| 0.1722650| 0.2006408| 0.1744995| 0.1795835| 2.421187|
|3  |apply+var           | 1.886603| 1.9185080| 2.0122788| 1.9560260| 1.9945625| 4.497269|


|   |expr                |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowVarRowMeans      |  1.630449|  1.594345|  2.389932|  1.563168|  1.515508| 29.71712|
|4  |genefilter::rowVars |  3.622902|  3.500218|  3.858291|  3.404437|  3.351251| 31.72872|
|3  |apply+var           | 40.335300| 38.981784| 38.695809| 38.161521| 37.221014| 58.93497|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 46.773| 49.2155| 52.00250| 51.2565| 53.5870| 76.309|
|1  |colVars | 47.062| 49.2225| 52.26566| 51.5425| 53.5725| 65.877|


|   |expr    |      min|       lq|    mean|  median|        uq|       max|
|:--|:-------|--------:|--------:|-------:|-------:|---------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.00000| 1.00000| 1.0000000| 1.0000000|
|1  |colVars | 1.006179| 1.000142| 1.00506| 1.00558| 0.9997294| 0.8632927|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733297 92.6    2637877 140.9  2637877 140.9
Vcells 1845067 14.1    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733291 92.6    2637877 140.9  2637877 140.9
Vcells 1855110 14.2    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colVarColMeans            | 0.040743| 0.0431130| 0.0448772| 0.0441635| 0.0452315| 0.065680|
|1  |colVars                   | 0.048098| 0.0506110| 0.0524027| 0.0516285| 0.0530895| 0.072421|
|4  |genefilter::rowVars(t(.)) | 0.187596| 0.1917615| 0.2316612| 0.1944455| 0.2020570| 1.952189|
|3  |apply+var                 | 0.344195| 0.3493930| 0.4097479| 0.3558095| 0.3680585| 2.031875|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colVarColMeans            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colVars                   | 1.180522| 1.173915| 1.167690| 1.169031| 1.173728|  1.102634|
|4  |genefilter::rowVars(t(.)) | 4.604374| 4.447881| 5.162109| 4.402855| 4.467174| 29.722731|
|3  |apply+var                 | 8.447954| 8.104122| 9.130419| 8.056642| 8.137216| 30.935977|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.047301| 0.0507125| 0.0536767| 0.0520570| 0.0552020| 0.074755|
|2  |rowVarRowMeans      | 0.074788| 0.0774040| 0.0818837| 0.0789825| 0.0843420| 0.127311|
|4  |genefilter::rowVars | 0.167329| 0.1702290| 0.2289489| 0.1740950| 0.1866135| 1.905756|
|3  |apply+var           | 0.345798| 0.3509120| 0.4012414| 0.3573855| 0.3814205| 2.047197|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.581108| 1.526330| 1.525498| 1.517231| 1.527879|  1.703043|
|4  |genefilter::rowVars | 3.537536| 3.356746| 4.265333| 3.344315| 3.380557| 25.493358|
|3  |apply+var           | 7.310585| 6.919635| 7.475153| 6.865273| 6.909541| 27.385419|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars | 48.098| 50.6110| 52.40270| 51.6285| 53.0895| 72.421|
|2  |rowVars | 47.301| 50.7125| 53.67668| 52.0570| 55.2020| 74.755|


|   |expr    |       min|       lq|     mean| median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|------:|--------:|--------:|
|1  |colVars | 1.0000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowVars | 0.9834297| 1.002006| 1.024311| 1.0083| 1.039791| 1.032228|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733336 92.6    2637877 140.9  2637877 140.9
Vcells 1845094 14.1    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733330 92.6    2637877 140.9  2637877 140.9
Vcells 1855137 14.2    3184032  24.3 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|----------:|
|2  |colVarColMeans            |  0.049656|  0.0533035|  0.0644781|  0.0619765|  0.0728970|   0.133260|
|1  |colVars                   |  0.049554|  0.0544665|  0.0633979|  0.0668235|  0.0696245|   0.082130|
|4  |genefilter::rowVars(t(.)) |  0.209885|  0.2209350|  0.2372572|  0.2354120|  0.2495955|   0.343603|
|3  |apply+var                 | 16.998477| 17.2085850| 19.2660703| 17.4385615| 19.0583635| 136.735459|


|   |expr                      |         min|         lq|        mean|     median|          uq|         max|
|:--|:-------------------------|-----------:|----------:|-----------:|----------:|-----------:|-----------:|
|2  |colVarColMeans            |   1.0000000|   1.000000|   1.0000000|   1.000000|   1.0000000|    1.000000|
|1  |colVars                   |   0.9979459|   1.021818|   0.9832466|   1.078207|   0.9551079|    0.616314|
|4  |genefilter::rowVars(t(.)) |   4.2267802|   4.144850|   3.6796539|   3.798408|   3.4239475|    2.578441|
|3  |apply+var                 | 342.3247342| 322.841558| 298.8000781| 281.373771| 261.4423570| 1026.080287|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowVars             |  0.049927|  0.0542685|  0.0630768|  0.0646725|  0.0703145|  0.092205|
|2  |rowVarRowMeans      |  0.089374|  0.0927095|  0.1008426|  0.0980675|  0.1066730|  0.132098|
|4  |genefilter::rowVars |  0.189853|  0.1955395|  0.2069365|  0.2061300|  0.2143100|  0.293068|
|3  |apply+var           | 17.070705| 17.3443940| 18.3901012| 17.5474765| 19.5346955| 22.386357|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   1.790094|   1.708348|   1.598726|   1.516371|   1.517084|   1.432656|
|4  |genefilter::rowVars |   3.802612|   3.603186|   3.280706|   3.187290|   3.047878|   3.178439|
|3  |apply+var           | 341.913293| 319.603343| 291.550907| 271.328254| 277.818878| 242.788970|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars | 49.927| 54.2685| 63.07681| 64.6725| 70.3145| 92.205|
|1  |colVars | 49.554| 54.4665| 63.39790| 66.8235| 69.6245| 82.130|


|   |expr    |       min|       lq|     mean|  median|        uq|       max|
|:--|:-------|---------:|--------:|--------:|-------:|---------:|---------:|
|2  |rowVars | 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|1  |colVars | 0.9925291| 1.003648| 1.005091| 1.03326| 0.9901869| 0.8907326|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733369 92.6    2637877 140.9  2637877 140.9
Vcells 1846408 14.1    3184032  24.3 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733363 92.6    2637877 140.9  2637877 140.9
Vcells 1946451 14.9    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|        uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|---------:|----------:|
|2  |colVarColMeans            |  0.255796|  0.2677305|  0.5227864|  0.2919130|  0.344206|   2.505846|
|1  |colVars                   |  0.429845|  0.4414070|  0.4556793|  0.4501335|  0.465503|   0.526729|
|4  |genefilter::rowVars(t(.)) |  1.619461|  1.6644180|  3.4025476|  1.7395565|  3.478786| 117.168642|
|3  |apply+var                 | 18.957240| 19.2032495| 20.0588092| 19.6801120| 21.105459|  22.672771|


|   |expr                      |       min|        lq|       mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.680421|  1.648699|  0.8716358|  1.542013|  1.352397|  0.2102001|
|4  |genefilter::rowVars(t(.)) |  6.331065|  6.216767|  6.5084853|  5.959161| 10.106698| 46.7581176|
|3  |apply+var                 | 74.110776| 71.726044| 38.3690341| 67.417731| 61.316358|  9.0479507|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|       mean|     median|         uq|        max|
|:--|:-------------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |  0.440938|  0.455072|  0.5019153|  0.4714435|  0.5744035|   0.605470|
|2  |rowVarRowMeans      |  0.615194|  0.628930|  0.7274898|  0.6388655|  0.6534090|   3.050337|
|4  |genefilter::rowVars |  1.466217|  1.485149|  3.1640918|  1.5216025|  1.6666730| 117.900390|
|3  |apply+var           | 19.109743| 19.328298| 21.2057676| 19.5585175| 20.3843935| 134.306805|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.395194|  1.382045|  1.449427|  1.355126|  1.137544|   5.037966|
|4  |genefilter::rowVars |  3.325223|  3.263548|  6.304035|  3.227539|  2.901572| 194.725403|
|3  |apply+var           | 43.338844| 42.473056| 42.249691| 41.486451| 35.487934| 221.822394|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars | 429.845| 441.407| 455.6793| 450.1335| 465.5030| 526.729|
|2  |rowVars | 440.938| 455.072| 501.9153| 471.4435| 574.4035| 605.470|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowVars | 1.025807| 1.030958| 1.101466| 1.047341| 1.233942| 1.14949|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733404 92.6    2637877 140.9  2637877 140.9
Vcells 1846431 14.1    3900838  29.8 46932326 358.1
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1733398 92.6    2637877 140.9  2637877 140.9
Vcells 1946474 14.9    3900838  29.8 46932326 358.1
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|        max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|2  |colVarColMeans            | 0.264820| 0.2752145| 0.4076688| 0.2878575| 0.302754|   1.995285|
|1  |colVars                   | 0.425619| 0.4363190| 0.4509336| 0.4449610| 0.455871|   0.626966|
|4  |genefilter::rowVars(t(.)) | 1.609589| 1.6534435| 3.3192138| 1.7021770| 3.271549| 117.020025|
|3  |apply+var                 | 3.259872| 3.3265830| 3.6738944| 3.3950135| 3.523543|   5.324828|


|   |expr                      |       min|        lq|     mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|--------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.607201|  1.585378| 1.106127|  1.545768|  1.505747|  0.3142238|
|4  |genefilter::rowVars(t(.)) |  6.078049|  6.007836| 8.141937|  5.913263| 10.805965| 58.6482758|
|3  |apply+var                 | 12.309765| 12.087237| 9.011958| 11.794077| 11.638304|  2.6687055|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             | 0.431887| 0.4495780| 0.4717812| 0.4637300| 0.4875135|   0.584690|
|2  |rowVarRowMeans      | 0.615788| 0.6260615| 0.7428423| 0.6349245| 0.6693265|   2.398203|
|4  |genefilter::rowVars | 1.454785| 1.4761410| 3.1187081| 1.5107440| 3.1165525| 116.880995|
|3  |apply+var           | 3.296770| 3.3549985| 3.6397251| 3.4040745| 3.5174640|   5.222148|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowVarRowMeans      | 1.425808| 1.392554| 1.574548| 1.369169| 1.372939|   4.101666|
|4  |genefilter::rowVars | 3.368439| 3.283392| 6.610497| 3.257810| 6.392751| 199.902504|
|3  |apply+var           | 7.633409| 7.462550| 7.714858| 7.340639| 7.215111|   8.931482|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colVars | 425.619| 436.319| 450.9336| 444.961| 455.8710| 626.966|
|2  |rowVars | 431.887| 449.578| 471.7812| 463.730| 487.5135| 584.690|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars | 1.014727| 1.030388| 1.046232| 1.042181| 1.069411| 0.9325705|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.11.6          plyr_1.8.2           highr_0.5           
 [4] GenomeInfoDb_1.4.0   base64enc_0.1-2      tools_3.2.1         
 [7] digest_0.6.8         annotate_1.46.0      RSQLite_1.0.0       
[10] gtable_0.1.2         R.cache_0.10.0       DBI_0.3.1           
[13] parallel_3.2.1       proto_0.3-10         R.rsp_0.20.0        
[16] genefilter_1.50.0    stringr_1.0.0        IRanges_2.2.3       
[19] S4Vectors_0.6.0      stats4_3.2.1         grid_3.2.1          
[22] Biobase_2.28.0       AnnotationDbi_1.30.1 survival_2.38-1     
[25] XML_3.98-1.2         reshape2_1.4.1       magrittr_1.5        
[28] splines_3.2.1        scales_0.2.4         MASS_7.3-40         
[31] BiocGenerics_0.14.0  mime_0.3.1           colorspace_1.2-6    
[34] xtable_1.7-4         labeling_0.3         stringi_0.4-1       
[37] munsell_0.4.2       
```
Total processing time was 36.18 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:23:25 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



