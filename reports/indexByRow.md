





[matrixStats]: Benchmark report

---------------------------------------



# indexByRow() benchmarks

This report benchmark the performance of `indexByRow()` against alternative methods:

* `indexByRow_R1()` based in `matrix(..., byrow=TRUE)`
* `indexByRow_R2()` is a modified version of `indexByRow_R1()`

where `indexByRow_R1()` and `indexByRow_R2()` are defined as in the Appendix.



## Data

```r
> data <- rmatrices(mode = "index")
```
where `rmatrices()` is defined in the Appendix.


## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|---------:|--------:|-----:|:---|
|indexByRow    | 0.010779| 0.012705| 0.0146100| 0.013860| 0.0155920| 0.065443|   100|a   |
|indexByRow_R1 | 0.012705| 0.014052| 0.0157109| 0.015014| 0.0157845| 0.082381|   100|a   |
|indexByRow_R2 | 0.013089| 0.014244| 0.0152413| 0.015014| 0.0161690| 0.025408|   100|a   |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|indexByRow_R1 | 1.178681| 1.106021| 1.075354| 1.083261| 1.012346| 1.2588207|   100|a   |
|indexByRow_R2 | 1.214306| 1.121133| 1.043209| 1.083261| 1.037006| 0.3882463|   100|a   |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|indexByRow    | 0.012319| 0.0146295| 0.0176318| 0.016939| 0.018479| 0.100089|   100|a   |
|indexByRow_R1 | 0.015399| 0.0173230| 0.0189022| 0.018864| 0.019634| 0.054280|   100|ab  |
|indexByRow_R2 | 0.017708| 0.0190560| 0.0202496| 0.020403| 0.020789| 0.040806|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|a   |
|indexByRow_R1 | 1.250020| 1.184114| 1.072052| 1.113643| 1.062503| 0.5423173|   100|ab  |
|indexByRow_R2 | 1.437454| 1.302574| 1.148470| 1.204498| 1.125007| 0.4076971|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|3  |indexByRow_R2 | 0.013089| 0.0142440| 0.0154530| 0.0153990| 0.016554| 0.034647|   100|a   |
|1  |indexByRow    | 0.012705| 0.0146295| 0.0171198| 0.0165540| 0.017901| 0.098164|   100|a   |
|2  |indexByRow_R1 | 0.015784| 0.0177090| 0.0193026| 0.0190565| 0.020018| 0.057744|   100| b  |


|   |expr          |       min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|3  |indexByRow_R2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|1  |indexByRow    | 0.9706624| 1.027064| 1.107862| 1.075005| 1.081370| 2.833261|   100|a   |
|2  |indexByRow_R1 | 1.2058981| 1.243260| 1.249113| 1.237515| 1.209255| 1.666638|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,odd,benchmark.png)


### 100x100 matrix


```r
> X <- data[["100x100"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|1  |indexByRow    | 0.026177| 0.0381110| 0.0483319| 0.0446555| 0.0510075| 0.121262|   100|a   |
|3  |indexByRow_R2 | 0.138970| 0.1770795| 0.2333369| 0.2098010| 0.2269315| 3.321383|   100| b  |
|2  |indexByRow_R1 | 0.140509| 0.1901680| 0.2105245| 0.2142275| 0.2278935| 0.315663|   100| b  |


|   |expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|3  |indexByRow_R2 | 5.308859| 4.646414| 4.827802| 4.698212| 4.448983| 27.390139|   100| b  |
|2  |indexByRow_R1 | 5.367651| 4.989846| 4.355806| 4.797337| 4.467843|  2.603149|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|indexByRow    | 0.112407| 0.1955580| 0.2085458| 0.2059510| 0.2346295| 0.280247|   100|a   |
|indexByRow_R1 | 0.171691| 0.2777450| 0.3107126| 0.3227845| 0.3506940| 0.642489|   100| b  |
|indexByRow_R2 | 0.582051| 0.7108185| 0.9180042| 0.9204260| 0.9854825| 5.490212|   100|  c |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 1.527405| 1.420269| 1.489901| 1.567288| 1.494671|  2.292581|   100| b  |
|indexByRow_R2 | 5.178067| 3.634822| 4.401931| 4.469150| 4.200164| 19.590618|   100|  c |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|indexByRow    | 0.079302| 0.1272285| 0.1408132| 0.1451290| 0.156870| 0.219424|   100|a   |
|indexByRow_R1 | 0.175155| 0.2939130| 0.3482071| 0.3227850| 0.337221| 4.474704|   100| b  |
|indexByRow_R2 | 0.289487| 0.3851475| 0.4222183| 0.4296095| 0.481386| 0.585900|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 2.208709| 2.310119| 2.472829| 2.224125| 2.149685| 20.392956|   100| b  |
|indexByRow_R2 | 3.650438| 3.027211| 2.998428| 2.960191| 3.068694|  2.670173|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,odd,benchmark.png)


### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|indexByRow    | 0.023099| 0.0342615| 0.0472540| 0.0473505| 0.0537020| 0.107788|   100|a   |
|indexByRow_R1 | 0.116257| 0.1395465| 0.1736575| 0.1816995| 0.2080685| 0.277938|   100| b  |
|indexByRow_R2 | 0.118181| 0.1432035| 0.1843746| 0.2055660| 0.2088380| 0.278708|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|indexByRow_R1 | 5.032988| 4.072983| 3.674980| 3.837330| 3.874502| 2.578562|   100| b  |
|indexByRow_R2 | 5.116282| 4.179721| 3.901778| 4.341369| 3.888831| 2.585705|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|indexByRow    | 0.112408| 0.156485| 0.1870232| 0.1947880| 0.219232| 0.255995|   100|a   |
|indexByRow_R1 | 0.177849| 0.219810| 0.3181923| 0.3000725| 0.324517| 3.709032|   100| b  |
|indexByRow_R2 | 0.559723| 0.630555| 0.8026605| 0.8823150| 0.897521| 1.045921|   100|  c |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 1.582174| 1.404671| 1.701353| 1.540508| 1.480245| 14.488689|   100| b  |
|indexByRow_R2 | 4.979388| 4.029492| 4.291771| 4.529617| 4.093933|  4.085709|   100|  c |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|:---|
|indexByRow    | 0.120107| 0.1455135| 0.1588907| 0.151672| 0.1747700| 0.263694|   100|a   |
|indexByRow_R1 | 0.260229| 0.3008425| 0.3278739| 0.332024| 0.3481915| 0.458866|   100| b  |
|indexByRow_R2 | 0.360702| 0.4363460| 0.5037669| 0.472532| 0.4788830| 5.133745|   100|  c |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 2.166643| 2.067454| 2.063519| 2.189092| 1.992284|  1.740146|   100| b  |
|indexByRow_R2 | 3.003172| 2.998663| 3.170526| 3.115486| 2.740076| 19.468570|   100|  c |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,odd,benchmark.png)


### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |indexByRow    | 0.018094| 0.0263700| 0.0337383| 0.0307970| 0.036379| 0.104708|   100|a   |
|3  |indexByRow_R2 | 0.118182| 0.1393540| 0.1453403| 0.1418560| 0.145898| 0.252916|   100| b  |
|2  |indexByRow_R1 | 0.117412| 0.1333875| 0.1436003| 0.1426265| 0.145514| 0.237902|   100| b  |


|   |expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |indexByRow_R2 | 6.531557| 5.284566| 4.307868| 4.606163| 4.010501| 2.415441|   100| b  |
|2  |indexByRow_R1 | 6.489002| 5.058305| 4.256295| 4.631182| 3.999945| 2.272052|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|:---|
|indexByRow    | 0.123186| 0.1938250| 0.2193630| 0.217115| 0.235978| 0.483503|   100|a   |
|indexByRow_R1 | 0.239057| 0.3200900| 0.3414319| 0.334141| 0.358585| 0.751816|   100|a   |
|indexByRow_R2 | 0.669051| 0.8199525| 0.9395232| 0.869611| 0.908877| 7.587056|   100| b  |


|expr          |      min|       lq|    mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|-------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 1.940618| 1.651438| 1.55647| 1.539005| 1.519570|  1.554936|   100|a   |
|indexByRow_R2 | 5.431226| 4.230375| 4.28296| 4.005301| 3.851533| 15.691849|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max| neval|cld |
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|:---|
|indexByRow    | 0.075451| 0.0921970| 0.1263698| 0.1272285| 0.1491710| 0.243292|   100|a   |
|indexByRow_R1 | 0.177465| 0.2121105| 0.3592052| 0.2894860| 0.3260570| 8.407008|   100| b  |
|indexByRow_R2 | 0.278323| 0.3095040| 0.3747613| 0.3755230| 0.4242205| 0.523923|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 2.352056| 2.300623| 2.842493| 2.275323| 2.185793| 34.555218|   100| b  |
|indexByRow_R2 | 3.688791| 3.356986| 2.965592| 2.951563| 2.843854|  2.153474|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,odd,benchmark.png)


### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|       uq|      max| neval|cld |
|:--|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|:---|
|1  |indexByRow    | 0.187474| 0.254648| 0.5224295| 0.3089265| 0.361280| 7.819953|   100|a   |
|3  |indexByRow_R2 | 1.306534| 1.464751| 2.0393517| 1.9732745| 2.190773| 9.273539|   100| b  |
|2  |indexByRow_R1 | 1.303840| 1.459939| 2.1211082| 1.9821285| 2.179610| 9.419822|   100| b  |


|   |expr          |      min|       lq|     mean|   median|      uq|      max| neval|cld |
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|:---|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|a   |
|3  |indexByRow_R2 | 6.969148| 5.752060| 3.903592| 6.387521| 6.06392| 1.185882|   100| b  |
|2  |indexByRow_R1 | 6.954778| 5.733163| 4.060085| 6.416182| 6.03302| 1.204588|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|        uq|       max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|-----:|:---|
|indexByRow    | 1.130225| 1.403158|  1.963631| 1.776948|  1.964228|  11.63254|   100|a   |
|indexByRow_R1 | 1.882425| 2.254099|  3.316097| 3.221872|  3.406073|  10.63204|   100|a   |
|indexByRow_R2 | 6.523429| 8.654533| 13.034507| 9.434834| 10.296361| 312.87086|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|        max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|   100|a   |
|indexByRow_R1 | 1.665531| 1.606447| 1.688757| 1.813150| 1.734051|  0.9139917|   100|a   |
|indexByRow_R2 | 5.771797| 6.167897| 6.637960| 5.309573| 5.241937| 26.8961864|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|     mean|    median|       uq|       max| neval|cld |
|:-------------|--------:|---------:|--------:|---------:|--------:|---------:|-----:|:---|
|indexByRow    | 0.698692| 0.8189905| 1.169799| 0.9625785| 1.253026|  8.594866|   100|a   |
|indexByRow_R1 | 1.816213| 2.1278335| 2.856693| 2.2598725| 3.172405| 13.297847|   100| b  |
|indexByRow_R2 | 2.950287| 3.3159935| 4.304632| 3.9207555| 4.589036| 11.669877|   100|  c |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|indexByRow_R1 | 2.599447| 2.598117| 2.442038| 2.347728| 2.531795| 1.547185|   100| b  |
|indexByRow_R2 | 4.222586| 4.048879| 3.679806| 4.073180| 3.662363| 1.357773|   100|  c |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,odd,benchmark.png)


### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), odd = seq(from = 1, to = prod(dim), 
+     by = 2L))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|       max| neval|cld |
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|---------:|-----:|:---|
|1  |indexByRow    | 0.152443| 0.2504135| 0.4232192| 0.3100815| 0.356853|  6.445283|   100|a   |
|3  |indexByRow_R2 | 1.141389| 1.7105435| 2.1707634| 1.9904050| 2.125138|  9.232349|   100| b  |
|2  |indexByRow_R1 | 1.142544| 1.7494235| 2.4620118| 2.0044560| 2.190196| 12.761221|   100| b  |


|   |expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|3  |indexByRow_R2 | 7.487317| 6.830876| 5.129170| 6.418974| 5.955221| 1.432419|   100| b  |
|2  |indexByRow_R1 | 7.494893| 6.986139| 5.817344| 6.464288| 6.137530| 1.979932|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|        max| neval|cld |
|:-------------|--------:|--------:|---------:|--------:|--------:|----------:|-----:|:---|
|indexByRow    | 1.064399| 1.491313|  1.883699| 1.748269| 1.899941|   8.621427|   100|a   |
|indexByRow_R1 | 1.744611| 2.579576|  3.297650| 2.983393| 3.271724|  10.069239|   100|a   |
|indexByRow_R2 | 6.026838| 7.496015| 12.178936| 8.354655| 9.880804| 315.514334|   100| b  |


|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|a   |
|indexByRow_R1 | 1.639057| 1.729736| 1.750624| 1.706484| 1.722014|  1.167932|   100|a   |
|indexByRow_R2 | 5.662198| 5.026454| 6.465435| 4.778817| 5.200586| 36.596533|   100| b  |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, 
+     idxs = idxs), indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|       max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|:---|
|indexByRow    | 0.692918| 1.098660| 1.188350| 1.180462| 1.278433|  4.542841|   100|a   |
|indexByRow_R1 | 1.811978| 2.740680| 3.190306| 2.972806| 3.224952|  8.927465|   100| b  |
|indexByRow_R2 | 2.858668| 3.818744| 4.596489| 4.287039| 4.617714| 10.496153|   100|  c |


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|cld |
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|:---|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|a   |
|indexByRow_R1 | 2.614996| 2.494566| 2.684653| 2.518343| 2.522583| 1.965172|   100| b  |
|indexByRow_R2 | 4.125550| 3.475819| 3.867960| 3.631664| 3.612013| 2.310482|   100|  c |
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,odd,benchmark.png)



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
 [1] Rcpp_0.11.4           GenomeInfoDb_1.3.13   formatR_1.0.3        
 [4] plyr_1.8.1            base64enc_0.1-3       tools_3.2.0          
 [7] digest_0.6.8          RSQLite_1.0.0         annotate_1.45.2      
[10] evaluate_0.5.7        gtable_0.1.2          R.cache_0.11.1-9000  
[13] lattice_0.20-30       DBI_0.3.1             parallel_3.2.0       
[16] mvtnorm_1.0-2         proto_0.3-10          R.rsp_0.20.0         
[19] genefilter_1.49.2     stringr_0.6.2         IRanges_2.1.41       
[22] S4Vectors_0.5.21      stats4_3.2.0          grid_3.2.0           
[25] Biobase_2.27.2        AnnotationDbi_1.29.17 XML_3.98-1.1         
[28] survival_2.38-1       multcomp_1.3-9        TH.data_1.0-6        
[31] reshape2_1.4.1        scales_0.2.4          MASS_7.3-39          
[34] splines_3.2.0         BiocGenerics_0.13.6   xtable_1.8-0         
[37] mime_0.2.1            colorspace_1.2-4      labeling_0.3         
[40] sandwich_2.3-2        munsell_0.4.2         Cairo_1.5-6          
[43] zoo_1.7-12           
```
Total processing time was 32.97 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('indexByRow')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-03-02 15:37:52 (-0800 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAADFBMVEX9/v0AAP/9/v3//wBEQjoBAAAABHRSTlP//wD//gy7CwAAAGJJREFUOI3N0rESwCAIA9Ag///PXdoiBk0HhmbNO49DMETQCexNCSyFgdlGoO5DYOr9ThLgPosA7osIQP0sHuDOog8UI/ALa988wzdwXJRctf4s+d36YPTJ6aMd8ux3+QO4ABTtB85yDAh9AAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>


### Local functions
```r
> indexByRow_R1 <- function(dim, idxs = NULL, ...) {
+     n <- prod(dim)
+     x <- matrix(seq_len(n), nrow = dim[2L], ncol = dim[1L], byrow = TRUE)
+     if (!is.null(idxs)) 
+         x <- x[idxs]
+     as.vector(x)
+ }
```
```r
> indexByRow_R2 <- function(dim, idxs = NULL, ...) {
+     n <- prod(dim)
+     if (is.null(idxs)) {
+         x <- matrix(seq_len(n), nrow = dim[2L], ncol = dim[1L], byrow = TRUE)
+         as.vector(x)
+     }     else {
+         idxs <- idxs - 1
+         cols <- idxs%/%dim[2L]
+         rows <- idxs%%dim[2L]
+         cols + dim[1L] * rows + 1L
+     }
+ }
```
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
```


