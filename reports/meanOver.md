





[matrixStats]: Benchmark report

---------------------------------------



# meanOver() benchmarks

This report benchmark the performance of meanOver() against alternative methods.

## Alternative methods

* mean() + [()
* mean.default() + [() - avoids method dispatching

as below

```r
> meanOver_R_v1 <- function(x, na.rm = FALSE, idxs) {
+     mean(x[idxs], na.rm = na.rm)
+ }
```
and
```r
> meanOver_R_v2 <- function(x, na.rm = FALSE, idxs) {
+     mean.default(x[idxs], na.rm = na.rm)
+ }
```


## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739261 92.9    2637877 140.9  2637877 140.9
Vcells 7166965 54.7   36632327 279.5 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.001806| 0.002072| 0.0022105| 0.0022060| 0.0023605| 0.003397|
|2  |meanOver_no_refine | 0.003064| 0.003316| 0.0035572| 0.0035275| 0.0037200| 0.004690|
|1  |meanOver           | 0.003075| 0.003363| 0.0045264| 0.0035610| 0.0037840| 0.097306|
|3  |mean               | 0.003693| 0.004125| 0.0045175| 0.0043945| 0.0045525| 0.020397|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |meanOver_no_refine | 1.696567| 1.600386| 1.609241| 1.599048| 1.575937|  1.380630|
|1  |meanOver           | 1.702658| 1.623069| 2.047723| 1.614234| 1.603050| 28.644686|
|3  |mean               | 2.044850| 1.990830| 2.043674| 1.992067| 1.928617|  6.004416|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739446 92.9    2637877 140.9  2637877 140.9
Vcells 7168608 54.7   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.002673| 0.0030595| 0.0033467| 0.003280| 0.0036515| 0.004867|
|1  |meanOver           | 0.002699| 0.0031305| 0.0036004| 0.003400| 0.0036115| 0.022736|
|4  |mean.default+[()   | 0.003648| 0.0041015| 0.0043438| 0.004277| 0.0045495| 0.007462|
|3  |mean+[()           | 0.005940| 0.0065455| 0.0071978| 0.007067| 0.0073010| 0.027204|


|   |expr               |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 1.009727| 1.023206| 1.075800| 1.036585| 0.9890456| 4.671461|
|4  |mean.default+[()   | 1.364759| 1.340578| 1.297940| 1.303963| 1.2459263| 1.533183|
|3  |mean+[()           | 2.222222| 2.139402| 2.150732| 2.154573| 1.9994523| 5.589480|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739461 92.9    2637877 140.9  2637877 140.9
Vcells 7169236 54.7   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.003229| 0.0036100| 0.0039272| 0.0038290| 0.0042225| 0.007272|
|2  |meanOver_no_refine | 0.003184| 0.0035940| 0.0040704| 0.0038305| 0.0041665| 0.021598|
|4  |mean.default+[()   | 0.004571| 0.0051145| 0.0054486| 0.0053675| 0.0055935| 0.014753|
|3  |mean+[()           | 0.007015| 0.0078410| 0.0083312| 0.0082035| 0.0084765| 0.023797|


|   |expr               |       min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|---------:|--------:|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |meanOver_no_refine | 0.9860638| 0.9955679| 1.036469| 1.000392| 0.9867377| 2.970022|
|4  |mean.default+[()   | 1.4156085| 1.4167590| 1.387409| 1.401802| 1.3246892| 2.028740|
|3  |mean+[()           | 2.1724992| 2.1720222| 2.121423| 2.142465| 2.0074600| 3.272415|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739473 92.9    2637877 140.9  2637877 140.9
Vcells 7169444 54.7   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.004239| 0.0045825| 0.0051714| 0.0047885| 0.0053055| 0.022136|
|2  |meanOver_no_refine | 0.004256| 0.0046145| 0.0049415| 0.0049105| 0.0052095| 0.006133|
|4  |mean.default+[()   | 0.006684| 0.0072155| 0.0075954| 0.0074560| 0.0077115| 0.017359|
|3  |mean+[()           | 0.009077| 0.0098405| 0.0105059| 0.0103105| 0.0107135| 0.026551|


|   |expr               |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |meanOver_no_refine | 1.004010| 1.006983| 0.9555442| 1.025478| 0.9819056| 0.2770600|
|4  |mean.default+[()   | 1.576787| 1.574577| 1.4687234| 1.557064| 1.4534917| 0.7841977|
|3  |mean+[()           | 2.141307| 2.147409| 2.0315251| 2.153179| 2.0193196| 1.1994489|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739420 92.9    2637877 140.9  2637877 140.9
Vcells 7169183 54.7   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|4  |mean.default       | 0.009398| 0.0097170| 0.0099185| 0.009919| 0.0100715| 0.010639|
|3  |mean               | 0.011377| 0.0120095| 0.0125291| 0.012397| 0.0126755| 0.029982|
|1  |meanOver           | 0.013273| 0.0136780| 0.0140213| 0.013978| 0.0142475| 0.017768|
|2  |meanOver_no_refine | 0.013348| 0.0137515| 0.0142729| 0.013999| 0.0141670| 0.034100|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean               | 1.210577| 1.235927| 1.263206| 1.249824| 1.258551| 2.818122|
|1  |meanOver           | 1.412322| 1.407636| 1.413655| 1.409215| 1.414635| 1.670082|
|2  |meanOver_no_refine | 1.420302| 1.415200| 1.439020| 1.411332| 1.406643| 3.205189|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739497 92.9    2637877 140.9  2637877 140.9
Vcells 7170541 54.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.007293| 0.0076335| 0.0081829| 0.0080060| 0.0087285| 0.011294|
|1  |meanOver           | 0.007274| 0.0077775| 0.0084389| 0.0081820| 0.0087130| 0.030004|
|4  |mean.default+[()   | 0.012820| 0.0131690| 0.0136105| 0.0135545| 0.0138675| 0.015726|
|3  |mean+[()           | 0.015483| 0.0164130| 0.0172188| 0.0169670| 0.0173215| 0.036943|


|   |expr               |       min|       lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 0.9973948| 1.018864| 1.031283| 1.021983| 0.9982242| 2.656632|
|4  |mean.default+[()   | 1.7578500| 1.725159| 1.663280| 1.693043| 1.5887610| 1.392421|
|3  |mean+[()           | 2.1229947| 2.150128| 2.104240| 2.119286| 1.9844761| 3.271029|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739509 92.9    2637877 140.9  2637877 140.9
Vcells 7171856 54.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |meanOver           | 0.012364| 0.0127270| 0.0133010| 0.0131680| 0.013776| 0.014679|
|2  |meanOver_no_refine | 0.012346| 0.0127325| 0.0136857| 0.0136575| 0.014124| 0.033748|
|4  |mean.default+[()   | 0.022656| 0.0234775| 0.0250046| 0.0238935| 0.027122| 0.032252|
|3  |mean+[()           | 0.025980| 0.0269285| 0.0283862| 0.0274070| 0.030181| 0.041184|


|   |expr               |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9985442| 1.000432| 1.028922| 1.037173| 1.025261| 2.299067|
|4  |mean.default+[()   | 1.8324167| 1.844700| 1.879900| 1.814512| 1.968786| 2.197152|
|3  |mean+[()           | 2.1012617| 2.115856| 2.134135| 2.081333| 2.190839| 2.805641|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739521 93.0    2637877 140.9  2637877 140.9
Vcells 7174238 54.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.022269| 0.0229535| 0.0239428| 0.0237655| 0.0243850| 0.032453|
|1  |meanOver           | 0.022332| 0.0228570| 0.0240952| 0.0239290| 0.0245925| 0.044912|
|4  |mean.default+[()   | 0.043297| 0.0441745| 0.0480954| 0.0474815| 0.0513815| 0.067584|
|3  |mean+[()           | 0.046765| 0.0479295| 0.0518470| 0.0488175| 0.0553885| 0.077902|


|   |expr               |      min|        lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.002829| 0.9957958| 1.006365| 1.006880| 1.008509| 1.383909|
|4  |mean.default+[()   | 1.944272| 1.9245213| 2.008763| 1.997917| 2.107095| 2.082519|
|3  |mean+[()           | 2.100004| 2.0881129| 2.165452| 2.054133| 2.271417| 2.400456|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739468 92.9    2637877 140.9  2637877 140.9
Vcells 7174216 54.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.085161| 0.0856070| 0.0869861| 0.0859340| 0.0861230| 0.123761|
|3  |mean               | 0.088281| 0.0888505| 0.0904396| 0.0892780| 0.0900645| 0.120635|
|2  |meanOver_no_refine | 0.114695| 0.1150865| 0.1165170| 0.1153610| 0.1166500| 0.127093|
|1  |meanOver           | 0.114650| 0.1150430| 0.1165200| 0.1154725| 0.1176980| 0.134955|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |mean               | 1.036636| 1.037888| 1.039702| 1.038914| 1.045766| 0.9747416|
|2  |meanOver_no_refine | 1.346802| 1.344359| 1.339490| 1.342437| 1.354458| 1.0269229|
|1  |meanOver           | 1.346273| 1.343850| 1.339525| 1.343735| 1.366627| 1.0904485|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739545 93.0    2637877 140.9  2637877 140.9
Vcells 7180700 54.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.054189| 0.0547360| 0.0562137| 0.0552460| 0.0559690| 0.094882|
|2  |meanOver_no_refine | 0.054174| 0.0548475| 0.0562682| 0.0554075| 0.0564135| 0.081251|
|4  |mean.default+[()   | 0.105003| 0.1062615| 0.1080356| 0.1068875| 0.1090450| 0.119035|
|3  |mean+[()           | 0.109291| 0.1111340| 0.1135293| 0.1119435| 0.1141270| 0.153860|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 0.9997232| 1.002037| 1.000968| 1.002923| 1.007942| 0.8563373|
|4  |mean.default+[()   | 1.9377180| 1.941346| 1.921873| 1.934756| 1.948311| 1.2545583|
|3  |mean+[()           | 2.0168484| 2.030364| 2.019601| 2.026273| 2.039111| 1.6215931|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739557 93.0    2637877 140.9  2637877 140.9
Vcells 7191242 54.9   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.104035| 0.1044195| 0.1068511| 0.1051115| 0.1071755| 0.161557|
|2  |meanOver_no_refine | 0.103711| 0.1044590| 0.1066299| 0.1051800| 0.1072320| 0.160892|
|4  |mean.default+[()   | 0.206880| 0.2081415| 0.2285790| 0.2103285| 0.2617910| 0.286297|
|3  |mean+[()           | 0.211516| 0.2138940| 0.2399933| 0.2196040| 0.2688620| 0.339774|


|   |expr               |       min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 0.9968857| 1.000378| 0.9979297| 1.000652| 1.000527| 0.9958838|
|4  |mean.default+[()   | 1.9885615| 1.993320| 2.1392293| 2.001004| 2.442639| 1.7721114|
|3  |mean+[()           | 2.0331235| 2.048411| 2.2460530| 2.089248| 2.508614| 2.1031215|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739569 93.0    2637877 140.9  2637877 140.9
Vcells 7211250 55.1   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.204137| 0.2048805| 0.2106400| 0.2059470| 0.2120775| 0.272601|
|2  |meanOver_no_refine | 0.204131| 0.2053630| 0.2114099| 0.2071325| 0.2118885| 0.248653|
|3  |mean+[()           | 0.416624| 0.4221960| 0.4814381| 0.5093905| 0.5265045| 0.599280|
|4  |mean.default+[()   | 0.410511| 0.4155060| 0.4762729| 0.5095665| 0.5233940| 0.576936|


|   |expr               |       min|       lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |meanOver_no_refine | 0.9999706| 1.002355| 1.003655| 1.005756| 0.9991088| 0.912150|
|3  |mean+[()           | 2.0409039| 2.060694| 2.285597| 2.473406| 2.4826042| 2.198378|
|4  |mean.default+[()   | 2.0109583| 2.028041| 2.261075| 2.474260| 2.4679374| 2.116412|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739516 93.0    2637877 140.9  2637877 140.9
Vcells 7211427 55.1   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.841572| 0.8425645| 0.8580378| 0.8454960| 0.8665890| 0.954535|
|3  |mean               | 0.846546| 0.8485330| 0.8682702| 0.8506905| 0.8744795| 1.152538|
|1  |meanOver           | 1.118317| 1.1199995| 1.1380306| 1.1231100| 1.1518510| 1.257466|
|2  |meanOver_no_refine | 1.118582| 1.1201730| 1.1395996| 1.1236255| 1.1523555| 1.276755|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean               | 1.005910| 1.007084| 1.011925| 1.006144| 1.009105| 1.207434|
|1  |meanOver           | 1.328843| 1.329274| 1.326318| 1.328345| 1.329178| 1.317360|
|2  |meanOver_no_refine | 1.329158| 1.329480| 1.328146| 1.328954| 1.329760| 1.337568|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739593 93.0    2637877 140.9  2637877 140.9
Vcells 7271911 55.5   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.544911| 0.553590| 0.5683421| 0.562881| 0.5729765| 0.645332|
|1  |meanOver           | 0.544068| 0.556862| 0.5700870| 0.565522| 0.5762430| 0.649386|
|4  |mean.default+[()   | 1.063287| 1.072610| 1.1773627| 1.094218| 1.3432245| 1.444726|
|3  |mean+[()           | 1.089079| 1.099924| 1.2530215| 1.122793| 1.3729320| 3.185566|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 0.998453| 1.005910| 1.003070| 1.004692| 1.005701| 1.006282|
|4  |mean.default+[()   | 1.951304| 1.937553| 2.071574| 1.943961| 2.344292| 2.238733|
|3  |mean+[()           | 1.998636| 1.986894| 2.204696| 1.994725| 2.396140| 4.936321|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739605 93.0    2637877 140.9  2637877 140.9
Vcells 7371919 56.3   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.015780| 1.032592| 1.052455| 1.046685| 1.061289| 1.145794|
|2  |meanOver_no_refine | 1.016547| 1.037417| 1.066798| 1.054544| 1.086597| 1.184543|
|4  |mean.default+[()   | 2.089454| 2.143180| 2.528765| 2.608991| 2.653191| 8.483086|
|3  |mean+[()           | 2.121759| 2.211580| 2.604349| 2.659898| 2.718907| 9.064564|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 1.000755| 1.004673| 1.013629| 1.007508| 1.023847| 1.033818|
|4  |mean.default+[()   | 2.056995| 2.075535| 2.402730| 2.492623| 2.499972| 7.403675|
|3  |mean+[()           | 2.088798| 2.141776| 2.474547| 2.541259| 2.561892| 7.911164|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739617 93.0    2637877 140.9  2637877 140.9
Vcells 7572701 57.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |meanOver           | 2.033593| 2.046165| 2.089707| 2.059493| 2.112010|   2.377084|
|2  |meanOver_no_refine | 2.034559| 2.047362| 2.087535| 2.059833| 2.109666|   2.453588|
|4  |mean.default+[()   | 4.172662| 4.258733| 5.615347| 4.292222| 4.414442| 121.253027|
|3  |mean+[()           | 4.219356| 4.303961| 4.590620| 4.344024| 4.487421|   6.409862|


|   |expr               |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000|  1.000000|
|2  |meanOver_no_refine | 1.000475| 1.000585| 0.9989606| 1.000165| 0.9988906|  1.032184|
|4  |mean.default+[()   | 2.051867| 2.081324| 2.6871450| 2.084116| 2.0901620| 51.009147|
|3  |mean+[()           | 2.074828| 2.103428| 2.1967767| 2.109269| 2.1247163|  2.696523|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739564 93.0    2637877 140.9  2637877 140.9
Vcells 7572233 57.8   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|4  |mean.default       |  8.567327|  8.621846|  8.726332|  8.680662|  8.758605|  9.376769|
|3  |mean               |  8.588603|  8.670601|  8.756249|  8.713438|  8.782269|  9.835715|
|2  |meanOver_no_refine | 11.219175| 11.321397| 11.443995| 11.395566| 11.432810| 12.765031|
|1  |meanOver           | 11.223585| 11.323026| 11.471473| 11.398735| 11.459889| 12.730368|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean               | 1.002483| 1.005655| 1.003428| 1.003776| 1.002702| 1.048945|
|2  |meanOver_no_refine | 1.309530| 1.313106| 1.311432| 1.312753| 1.305323| 1.361346|
|1  |meanOver           | 1.310045| 1.313295| 1.314581| 1.313118| 1.308415| 1.357650|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739641 93.0    2637877 140.9  2637877 140.9
Vcells 8172717 62.4   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|        max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |meanOver_no_refine |  5.681080|  5.718945|  5.807181|  5.788771|  5.857638|   6.414817|
|1  |meanOver           |  5.681675|  5.733422|  5.839904|  5.811339|  5.865477|   6.540484|
|4  |mean.default+[()   | 10.945385| 11.112562| 11.753286| 11.176209| 12.711201|  13.900492|
|3  |mean+[()           | 11.062368| 11.213269| 12.776887| 11.277919| 11.717341| 129.666003|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.000105| 1.002531| 1.005635| 1.003899| 1.001338|  1.019590|
|4  |mean.default+[()   | 1.926638| 1.943114| 2.023923| 1.930671| 2.170022|  2.166935|
|3  |mean+[()           | 1.947230| 1.960723| 2.200188| 1.948241| 2.000353| 20.213515|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1739653   93    2637877 140.9  2637877 140.9
Vcells 9173644   70   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 10.24528| 10.35768| 10.51136| 10.43648| 10.60586|  11.68601|
|2  |meanOver_no_refine | 10.23973| 10.38190| 10.52211| 10.44490| 10.57205|  11.59669|
|4  |mean.default+[()   | 21.42034| 21.94145| 26.58131| 23.29433| 23.63541| 145.83005|
|3  |mean+[()           | 21.60860| 22.01863| 25.49299| 23.42316| 23.87569| 138.87613|


|   |expr               |       min|       lq|     mean|   median|        uq|        max|
|:--|:------------------|---------:|--------:|--------:|--------:|---------:|----------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|  1.0000000|
|2  |meanOver_no_refine | 0.9994581| 1.002339| 1.001023| 1.000807| 0.9968119|  0.9923568|
|4  |mean.default+[()   | 2.0907513| 2.118375| 2.528817| 2.232010| 2.2285232| 12.4790283|
|3  |mean+[()           | 2.1091264| 2.125826| 2.425280| 2.244353| 2.2511781| 11.8839650|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739656 93.0    2637877 140.9  2637877 140.9
Vcells 11173637 85.3   23444688 178.9 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 20.38485| 20.50519| 20.77871| 20.56720| 20.76595|  22.44963|
|2  |meanOver_no_refine | 20.39219| 20.51877| 20.72888| 20.60829| 20.70366|  22.85786|
|4  |mean.default+[()   | 43.23666| 45.58771| 50.16852| 46.51865| 47.60936| 164.63174|
|3  |mean+[()           | 43.75687| 45.92675| 53.81140| 47.62960| 47.90304| 163.16822|


|   |expr               |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |meanOver_no_refine | 1.000360| 1.000662| 0.9976018| 1.001998| 0.9970002| 1.018185|
|4  |mean.default+[()   | 2.121020| 2.223228| 2.4144187| 2.261788| 2.2926642| 7.333384|
|3  |mean+[()           | 2.146539| 2.239762| 2.5897366| 2.315804| 2.3068070| 7.268193|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.8,benchmark.png)




## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739612  93.0    2637877 140.9  2637877 140.9
Vcells 16728684 127.7   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.002587| 0.0028635| 0.0030241| 0.0030215| 0.0031675| 0.003656|
|2  |meanOver_no_refine | 0.002867| 0.0031590| 0.0033628| 0.0033425| 0.0035675| 0.004209|
|1  |meanOver           | 0.003693| 0.0040050| 0.0044360| 0.0042090| 0.0044780| 0.023418|
|3  |mean               | 0.004517| 0.0050155| 0.0054746| 0.0052880| 0.0055200| 0.023269|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 1.108234| 1.103195| 1.111976| 1.106239| 1.126283| 1.151258|
|1  |meanOver           | 1.427522| 1.398638| 1.466865| 1.393017| 1.413733| 6.405361|
|3  |mean               | 1.746038| 1.751528| 1.810299| 1.750124| 1.742699| 6.364606|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739689 93.0    2637877 140.9  2637877 140.9
Vcells 12730373 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.002669| 0.003135| 0.0034819| 0.0035110| 0.0038310| 0.004533|
|1  |meanOver           | 0.002939| 0.003389| 0.0038526| 0.0036645| 0.0039930| 0.020497|
|4  |mean.default+[()   | 0.003905| 0.004269| 0.0045659| 0.0045010| 0.0047335| 0.009162|
|3  |mean+[()           | 0.006036| 0.006850| 0.0075176| 0.0074140| 0.0076500| 0.030129|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.101161| 1.081021| 1.106476| 1.043720| 1.042287| 4.521730|
|4  |mean.default+[()   | 1.463095| 1.361722| 1.311320| 1.281971| 1.235578| 2.021178|
|3  |mean+[()           | 2.261521| 2.185008| 2.159039| 2.111649| 1.996868| 6.646592|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739701 93.0    2637877 140.9  2637877 140.9
Vcells 12730481 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |meanOver_no_refine | 0.003276| 0.003633| 0.0041277| 0.0039435| 0.004239| 0.020590|
|1  |meanOver           | 0.003747| 0.004161| 0.0044356| 0.0043600| 0.004743| 0.005725|
|4  |mean.default+[()   | 0.005111| 0.005505| 0.0057944| 0.0056870| 0.005931| 0.014783|
|3  |mean+[()           | 0.007466| 0.008059| 0.0088269| 0.0086320| 0.008946| 0.025044|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.143773| 1.145334| 1.074614| 1.105617| 1.118896| 0.2780476|
|4  |mean.default+[()   | 1.560134| 1.515277| 1.403785| 1.442120| 1.399151| 0.7179699|
|3  |mean+[()           | 2.278999| 2.218277| 2.138463| 2.188919| 2.110403| 1.2163186|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739713 93.0    2637877 140.9  2637877 140.9
Vcells 12730689 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.004265| 0.0047925| 0.0052822| 0.0050270| 0.0054835| 0.021799|
|1  |meanOver           | 0.005370| 0.0057010| 0.0061000| 0.0060485| 0.0064785| 0.007337|
|4  |mean.default+[()   | 0.007628| 0.0080560| 0.0084881| 0.0083995| 0.0087120| 0.019542|
|3  |mean+[()           | 0.009769| 0.0107390| 0.0115267| 0.0113420| 0.0116955| 0.027532|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.259086| 1.189567| 1.154835| 1.203203| 1.181453| 0.3365751|
|4  |mean.default+[()   | 1.788511| 1.680960| 1.606933| 1.670877| 1.588766| 0.8964631|
|3  |mean+[()           | 2.290504| 2.240793| 2.182191| 2.256216| 2.132853| 1.2629937|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739660 93.0    2637877 140.9  2637877 140.9
Vcells 12730221 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.010522| 0.0109190| 0.0114078| 0.0111715| 0.0115030| 0.028527|
|4  |mean.default       | 0.017750| 0.0180245| 0.0184690| 0.0182690| 0.0186040| 0.026742|
|1  |meanOver           | 0.018992| 0.0193490| 0.0198988| 0.0197490| 0.0200630| 0.028171|
|3  |mean               | 0.019717| 0.0205500| 0.0213347| 0.0209135| 0.0213735| 0.041585|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |mean.default       | 1.686942| 1.650746| 1.618991| 1.635322| 1.617317| 0.9374277|
|1  |meanOver           | 1.804980| 1.772049| 1.744323| 1.767802| 1.744154| 0.9875206|
|3  |mean               | 1.873883| 1.882041| 1.870194| 1.872040| 1.858081| 1.4577418|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739737 93.0    2637877 140.9  2637877 140.9
Vcells 12732632 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.007242| 0.0077640| 0.0085696| 0.0086265| 0.0091725| 0.016216|
|1  |meanOver           | 0.009709| 0.0100270| 0.0110907| 0.0108200| 0.0114095| 0.029426|
|4  |mean.default+[()   | 0.014484| 0.0154065| 0.0157437| 0.0156975| 0.0160485| 0.018746|
|3  |mean+[()           | 0.018089| 0.0189920| 0.0197591| 0.0193765| 0.0196680| 0.048197|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.340652| 1.291473| 1.294190| 1.254275| 1.243881| 1.814628|
|4  |mean.default+[()   | 2.000000| 1.984351| 1.837152| 1.819684| 1.749632| 1.156019|
|3  |mean+[()           | 2.497791| 2.446162| 2.305711| 2.246160| 2.144236| 2.972188|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739749 93.0    2637877 140.9  2637877 140.9
Vcells 12733640 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.012342| 0.0128515| 0.0136107| 0.0137100| 0.0143205| 0.016225|
|1  |meanOver           | 0.016946| 0.0173225| 0.0183273| 0.0182800| 0.0187650| 0.040656|
|4  |mean.default+[()   | 0.026565| 0.0272975| 0.0283556| 0.0275420| 0.0279400| 0.055824|
|3  |mean+[()           | 0.030129| 0.0308900| 0.0319254| 0.0313545| 0.0317495| 0.053150|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.373035| 1.347897| 1.346537| 1.333333| 1.310359| 2.505763|
|4  |mean.default+[()   | 2.152406| 2.124071| 2.083332| 2.008899| 1.951049| 3.440616|
|3  |mean+[()           | 2.441177| 2.403611| 2.345614| 2.286980| 2.217066| 3.275809|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739761 93.0    2637877 140.9  2637877 140.9
Vcells 12735648 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.022843| 0.0233270| 0.0247486| 0.0243745| 0.0248565| 0.045451|
|1  |meanOver           | 0.031537| 0.0320895| 0.0332284| 0.0329815| 0.0336800| 0.042399|
|4  |mean.default+[()   | 0.050632| 0.0517175| 0.0593249| 0.0527695| 0.0704905| 0.076250|
|3  |mean+[()           | 0.054511| 0.0560775| 0.0658722| 0.0639750| 0.0754975| 0.080361|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.380598| 1.375638| 1.342635| 1.353115| 1.354978| 0.9328508|
|4  |mean.default+[()   | 2.216521| 2.217066| 2.397102| 2.164947| 2.835898| 1.6776309|
|3  |mean+[()           | 2.386333| 2.403974| 2.661653| 2.624669| 3.037334| 1.7680799|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739708 93.0    2637877 140.9  2637877 140.9
Vcells 12735180 97.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.087071| 0.0875180| 0.0891851| 0.0879705| 0.0895395| 0.127159|
|4  |mean.default       | 0.168457| 0.1689590| 0.1715144| 0.1692345| 0.1738225| 0.219641|
|1  |meanOver           | 0.170608| 0.1710575| 0.1749084| 0.1715815| 0.1758815| 0.247906|
|3  |mean               | 0.171719| 0.1724320| 0.1749281| 0.1728640| 0.1751755| 0.221569|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default       | 1.934708| 1.930563| 1.923129| 1.923764| 1.941294| 1.727294|
|1  |meanOver           | 1.959412| 1.954541| 1.961185| 1.950444| 1.964290| 1.949575|
|3  |mean               | 1.972172| 1.970246| 1.961406| 1.965022| 1.956405| 1.742456|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739785 93.0    2637877 140.9  2637877 140.9
Vcells 12741664 97.3   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.058077| 0.0586020| 0.0599724| 0.0594915| 0.0599690| 0.085601|
|1  |meanOver           | 0.084916| 0.0856130| 0.0874509| 0.0864990| 0.0879360| 0.106571|
|4  |mean.default+[()   | 0.125262| 0.1292425| 0.1568390| 0.1673400| 0.1719485| 0.233824|
|3  |mean+[()           | 0.130116| 0.1324285| 0.1587912| 0.1718075| 0.1767615| 0.187610|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.462128| 1.460923| 1.458185| 1.453972| 1.466358| 1.244974|
|4  |mean.default+[()   | 2.156826| 2.205428| 2.615185| 2.812839| 2.867290| 2.731557|
|3  |mean+[()           | 2.240405| 2.259795| 2.647737| 2.887934| 2.947548| 2.191680|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739797 93.0    2637877 140.9  2637877 140.9
Vcells 12753261 97.3   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.103814| 0.1054720| 0.1086568| 0.1075410| 0.1085370| 0.139344|
|1  |meanOver           | 0.148637| 0.1498815| 0.1549459| 0.1536455| 0.1546830| 0.206533|
|4  |mean.default+[()   | 0.242409| 0.2442875| 0.2910124| 0.3205385| 0.3320335| 0.350733|
|3  |mean+[()           | 0.246762| 0.2565705| 0.3011111| 0.3257930| 0.3380280| 0.403414|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.431763| 1.421055| 1.426012| 1.428716| 1.425164| 1.482181|
|4  |mean.default+[()   | 2.335032| 2.316136| 2.678270| 2.980617| 3.059173| 2.517030|
|3  |mean+[()           | 2.376963| 2.432593| 2.771212| 3.029477| 3.114403| 2.895094|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739809 93.0    2637877 140.9  2637877 140.9
Vcells 12773269 97.5   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.204410| 0.2057360| 0.2190688| 0.211752| 0.2303650| 0.317721|
|1  |meanOver           | 0.293495| 0.2953845| 0.3096188| 0.303034| 0.3205190| 0.364007|
|4  |mean.default+[()   | 0.478468| 0.4944110| 0.5342715| 0.522053| 0.5438515| 0.659358|
|3  |mean+[()           | 0.485844| 0.4962445| 0.5583165| 0.530741| 0.5505245| 2.253499|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.435815| 1.435745| 1.413341| 1.431080| 1.391353| 1.145681|
|4  |mean.default+[()   | 2.340727| 2.403133| 2.438830| 2.465398| 2.360825| 2.075274|
|3  |mean+[()           | 2.376811| 2.412045| 2.548590| 2.506427| 2.389792| 7.092698|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739756 93.0    2637877 140.9  2637877 140.9
Vcells 12772801 97.5   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 0.876743| 0.882837| 0.9031054| 0.890852| 0.910068| 0.995150|
|4  |mean.default       | 1.696483| 1.718228| 1.7515735| 1.732658| 1.767769| 1.956187|
|3  |mean               | 1.730376| 1.736894| 1.7752382| 1.752466| 1.793456| 1.996344|
|1  |meanOver           | 1.734466| 1.753429| 1.7896933| 1.773263| 1.802432| 2.179584|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default       | 1.934983| 1.946258| 1.939501| 1.944945| 1.942458| 1.965721|
|3  |mean               | 1.973641| 1.967401| 1.965704| 1.967179| 1.970683| 2.006073|
|1  |meanOver           | 1.978306| 1.986131| 1.981710| 1.990525| 1.980546| 2.190206|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739833   93    2637877 140.9  2637877 140.9
Vcells 12833285   98   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 0.687598| 0.7175945| 0.7490901| 0.748800| 0.765240| 0.993953|
|1  |meanOver           | 1.091369| 1.1408730| 1.1780326| 1.169844| 1.200098| 1.356704|
|4  |mean.default+[()   | 1.401744| 1.4559600| 1.7136396| 1.592677| 1.836769| 6.638480|
|3  |mean+[()           | 1.425500| 1.4806945| 1.7414169| 1.824604| 1.859514| 6.513299|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.587220| 1.589857| 1.572618| 1.562291| 1.568264| 1.364958|
|4  |mean.default+[()   | 2.038610| 2.028945| 2.287628| 2.126973| 2.400252| 6.678867|
|3  |mean+[()           | 2.073159| 2.063414| 2.324710| 2.436703| 2.429974| 6.552924|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739845 93.0    2637877 140.9  2637877 140.9
Vcells 12933293 98.7   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |meanOver_no_refine | 1.087863| 1.126065| 1.162058| 1.150554| 1.179377|   1.644910|
|1  |meanOver           | 1.620690| 1.664319| 1.704415| 1.684971| 1.746779|   1.846725|
|4  |mean.default+[()   | 2.512195| 2.552060| 2.728152| 2.588020| 2.658640|   5.105258|
|3  |mean+[()           | 2.528069| 2.587966| 3.915622| 2.626961| 2.694198| 120.338262|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.489792| 1.477997| 1.466722| 1.464487| 1.481103|  1.122691|
|4  |mean.default+[()   | 2.309293| 2.266353| 2.347691| 2.249369| 2.254275|  3.103670|
|3  |mean+[()           | 2.323885| 2.298239| 3.369559| 2.283214| 2.284424| 73.157961|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739857  93.0    2637877 140.9  2637877 140.9
Vcells 13133301 100.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 2.042875| 2.063029| 2.100138| 2.079124| 2.114832| 2.506613|
|1  |meanOver           | 2.953118| 2.976797| 3.028025| 2.999468| 3.058477| 3.334360|
|4  |mean.default+[()   | 4.872142| 4.964670| 5.360949| 5.045221| 5.408273| 7.917209|
|3  |mean+[()           | 4.915256| 4.993224| 5.286048| 5.065582| 5.173517| 7.036632|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.445570| 1.442925| 1.441822| 1.442660| 1.446204| 1.330225|
|4  |mean.default+[()   | 2.384944| 2.406495| 2.552665| 2.426609| 2.557307| 3.158529|
|3  |mean+[()           | 2.406048| 2.420336| 2.517000| 2.436403| 2.446302| 2.807227|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739804  93.0    2637877 140.9  2637877 140.9
Vcells 13132833 100.2   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), meanOver_no_refine = meanOver(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|     mean|   median|        uq|       max|
|:--|:------------------|---------:|---------:|--------:|--------:|---------:|---------:|
|2  |meanOver_no_refine |  8.465091|  8.546097|  8.65143|  8.63014|  8.680169|  9.387023|
|4  |mean.default       | 16.938630| 17.044010| 17.25863| 17.06800| 17.155879| 18.938897|
|3  |mean               | 16.920805| 17.072246| 17.21600| 17.09583| 17.162333| 18.388733|
|1  |meanOver           | 17.009664| 17.098135| 17.22612| 17.12234| 17.205614| 18.326675|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default       | 2.000998| 1.994362| 1.994887| 1.977720| 1.976445| 2.017562|
|3  |mean               | 1.998892| 1.997666| 1.989960| 1.980944| 1.977189| 1.958953|
|1  |meanOver           | 2.009389| 2.000695| 1.991130| 1.984017| 1.982175| 1.952341|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739881  93.0    2637877 140.9  2637877 140.9
Vcells 13735251 104.8   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|        max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |meanOver_no_refine |  7.49208|  7.583549|  7.679198|  7.644405|  7.692559|   8.640287|
|1  |meanOver           | 12.18379| 12.320939| 12.418767| 12.359842| 12.400842|  14.766168|
|4  |mean.default+[()   | 14.69018| 14.811730| 16.607677| 14.907077| 16.452560| 131.785736|
|3  |mean+[()           | 14.76291| 14.884707| 19.103426| 15.026471| 16.573946| 131.770198|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.626222| 1.624693| 1.617196| 1.616848| 1.612057|  1.708991|
|4  |mean.default+[()   | 1.960762| 1.953140| 2.162684| 1.950064| 2.138763| 15.252472|
|3  |mean+[()           | 1.970468| 1.962763| 2.487685| 1.965682| 2.154543| 15.250674|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739893  93.0    2637877 140.9  2637877 140.9
Vcells 14735259 112.5   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 11.09264| 11.23443| 11.34078| 11.27880| 11.35369|  12.16899|
|1  |meanOver           | 16.66586| 16.82102| 17.00356| 16.85858| 16.99701|  18.35340|
|4  |mean.default+[()   | 25.76256| 27.36813| 48.19587| 27.68448| 28.55692| 144.75435|
|3  |mean+[()           | 25.91715| 26.95047| 40.32566| 27.82790| 28.64269| 145.09016|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |meanOver           | 1.502425| 1.497274| 1.499328| 1.494714| 1.497047|  1.50821|
|4  |mean.default+[()   | 2.322491| 2.436094| 4.249783| 2.454560| 2.515210| 11.89534|
|3  |mean+[()           | 2.336428| 2.398918| 3.555810| 2.467276| 2.522765| 11.92294|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1739896  93.0    2637877 140.9  2637877 140.9
Vcells 16735252 127.7   28213625 215.3 86222577 657.9
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, refine = TRUE), meanOver_no_refine = meanOver(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), `mean.default+[()` = meanOver_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 20.40149| 20.55005| 20.76130| 20.63002| 20.69814|  22.53283|
|1  |meanOver           | 29.58075| 29.74648| 29.96237| 29.80843| 29.97539|  32.48131|
|3  |mean+[()           | 53.75385| 54.65874| 75.68952| 56.65498| 58.03802| 175.42329|
|4  |mean.default+[()   | 53.43978| 55.58408| 75.70932| 57.05475| 58.19149| 174.96910|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.449931| 1.447514| 1.443184| 1.444906| 1.448217| 1.441510|
|3  |mean+[()           | 2.634800| 2.659786| 3.645702| 2.746240| 2.804021| 7.785231|
|4  |mean.default+[()   | 2.619406| 2.704814| 3.646657| 2.765618| 2.811436| 7.765074|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.8,benchmark.png)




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
Total processing time was 1.72 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('meanOver')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-08-18 15:36:24 (+0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



