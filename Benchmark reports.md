# Benchmark reports

List of benchmark reports for matrixStats functions:

* [anyMissing()](anyMissing)
* [binCounts()](binCounts)
* [binMeans()](binMeans)
* [colAlls() and rowAlls()](colRowAlls)
* [colAnyMissings() and rowAnyMissings()](colRowAnyMissings)
* [colAnys() and rowAnys()](colRowAnys)
* [colCounts() and rowCounts()](colRowCounts)
* [colCummins() and rowCummins()](colRowCummins)
* [colCumprods() and rowCumprods()](colRowCumprods)
* [colCumsums() and rowCumsums()](colRowCumsums)
* [colDiffs() and rowDiffs()](colRowDiffs)
* [colLogSumExps() and rowLogSumExps()](colRowLogSumExps)
* [colMads() and rowMads()](colRowMads)
* [colMeans() and rowMeans()](colRowMeans)
* [colMedians() and rowMedians()](colRowMedians)
* [colMins() and rowMins()](colRowMins)
* [colOrderStats() and rowOrderStats()](colRowOrderStats)
* [colProds() and rowProds()](colRowProds)
* [colQuantiles() and rowQuantiles()](colRowQuantiles)
* [colRanges() and rowRanges()](colRowRanges)
* [colRanks() and rowRanks()](colRowRanks)
* [colSums() and rowSums()](colRowSums)
* [colTabulates() and rowTabulates()](colRowTabulates)
* [colVars() and rowVars()](colRowVars)
* [colWeightedMeans() and rowWeightedMeans()](colRowWeightedMeans)
* [colWeightedMedians() and rowWeightedMedians()](colRowWeightedMedians)
* [count()](count)
* [indexByRow()](indexByRow)
* [logSumExp()](logSumExp)
* [madDiff()](madDiff)
* [product()](product)
* [varDiff()](varDiff)
* [weightedMean()](weightedMean)
* [weightedMedian()](weightedMedian)


## Appendix
To reproduce this page and all of its reports, do:
```r
path <- system.file("benchmarking", package="matrixStats")
R.rsp::rfile("index.md.rsp", path=path)
```
_Note: Each of the above reports takes up to several minutes to complete._


[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats
