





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
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.005337| 0.0056045| 0.0059253| 0.0057465| 0.0058785| 0.021788|   100|
|1  |colCounts-X-subsetted   | 0.005807| 0.0060405| 0.0077950| 0.0061885| 0.0063190| 0.163404|   100|
|3  |colCounts(X[rows,cols]) | 0.006919| 0.0072950| 0.0074896| 0.0074385| 0.0075975| 0.010775|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.088064| 1.077795| 1.315534| 1.076916| 1.074934| 7.4997246|   100|
|3  |colCounts(X[rows,cols]) | 1.296421| 1.301633| 1.264003| 1.294440| 1.292421| 0.4945383|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.005318| 0.0055555| 0.0057567| 0.0057510| 0.0058935| 0.007366|   100|
|1  |rowCounts-X-subsetted   | 0.005828| 0.0060995| 0.0078049| 0.0062245| 0.0063675| 0.163605|   100|
|3  |rowCounts(X[cols,rows]) | 0.006975| 0.0072730| 0.0074702| 0.0073935| 0.0075855| 0.012271|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.095901| 1.097921| 1.355787| 1.082334| 1.080428| 22.210834|   100|
|3  |rowCounts(X[cols,rows]) | 1.311583| 1.309153| 1.297656| 1.285602| 1.287096|  1.665897|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+10x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,10x10,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |   min|     lq|    mean| median|     uq|     max| neval|
|:---------------------|-----:|------:|-------:|------:|------:|-------:|-----:|
|colCounts-X-subsetted | 5.807| 6.0405| 7.79496| 6.1885| 6.3190| 163.404|   100|
|rowCounts-X-subsetted | 5.828| 6.0995| 7.80487| 6.2245| 6.3675| 163.605|   100|


|expr                  |      min|       lq|     mean|   median|       uq|     max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|
|rowCounts-X-subsetted | 1.003616| 1.009767| 1.001271| 1.005817| 1.007675| 1.00123|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.014180| 0.0147955| 0.0159690| 0.0151415| 0.0158855| 0.049493|   100|
|1  |colCounts-X-subsetted   | 0.022099| 0.0233340| 0.0243801| 0.0238625| 0.0245830| 0.034903|   100|
|3  |colCounts(X[rows,cols]) | 0.030423| 0.0310575| 0.0320026| 0.0314210| 0.0318980| 0.045347|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.558463| 1.577101| 1.526711| 1.575967| 1.547512| 0.7052108|   100|
|3  |colCounts(X[rows,cols]) | 2.145487| 2.099118| 2.004038| 2.075158| 2.007995| 0.9162306|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.018538| 0.020136| 0.0209443| 0.0206435| 0.0213730| 0.026788|   100|
|1  |rowCounts-X-subsetted   | 0.027937| 0.029065| 0.0299732| 0.0295075| 0.0303345| 0.041669|   100|
|3  |rowCounts(X[cols,rows]) | 0.034796| 0.036736| 0.0380366| 0.0374630| 0.0381975| 0.075797|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.507013| 1.443435| 1.431092| 1.429385| 1.419291| 1.555510|   100|
|3  |rowCounts(X[cols,rows]) | 1.877009| 1.824394| 1.816081| 1.814760| 1.787185| 2.829513|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+100x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,100x100,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|     lq|     mean|  median|      uq|    max| neval|
|:---------------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|colCounts-X-subsetted | 22.099| 23.334| 24.38013| 23.8625| 24.5830| 34.903|   100|
|rowCounts-X-subsetted | 27.937| 29.065| 29.97324| 29.5075| 30.3345| 41.669|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.264175| 1.245607| 1.229413| 1.236564| 1.233963| 1.193852|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.013882| 0.0143265| 0.0148767| 0.0145990| 0.0151290| 0.024006|   100|
|1  |colCounts-X-subsetted   | 0.022304| 0.0233450| 0.0247899| 0.0239755| 0.0252925| 0.036013|   100|
|3  |colCounts(X[rows,cols]) | 0.033022| 0.0336870| 0.0348260| 0.0340325| 0.0347555| 0.074673|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.606685| 1.629498| 1.666356| 1.642270| 1.671789| 1.500167|   100|
|3  |colCounts(X[rows,cols]) | 2.378764| 2.351377| 2.340975| 2.331153| 2.297277| 3.110597|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.019922| 0.0212305| 0.0218849| 0.0217965| 0.0224770| 0.024877|   100|
|1  |rowCounts-X-subsetted   | 0.032222| 0.0330170| 0.0340899| 0.0335110| 0.0340620| 0.068379|   100|
|3  |rowCounts(X[cols,rows]) | 0.037692| 0.0388385| 0.0397327| 0.0393550| 0.0399465| 0.047995|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.617408| 1.555168| 1.557689| 1.537449| 1.515416| 2.748683|   100|
|3  |rowCounts(X[cols,rows]) | 1.891979| 1.829373| 1.815527| 1.805565| 1.777217| 1.929292|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+1000x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,1000x10,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|     lq|     mean|  median|      uq|    max| neval|
|:---------------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|colCounts-X-subsetted | 22.304| 23.345| 24.78988| 23.9755| 25.2925| 36.013|   100|
|rowCounts-X-subsetted | 32.222| 33.017| 34.08989| 33.5110| 34.0620| 68.379|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.444674| 1.414307| 1.375153| 1.397719| 1.346723| 1.898731|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.017863| 0.0183875| 0.0189253| 0.0187675| 0.0192365| 0.023319|   100|
|1  |colCounts-X-subsetted   | 0.024552| 0.0255220| 0.0267936| 0.0261540| 0.0272395| 0.039072|   100|
|3  |colCounts(X[rows,cols]) | 0.034921| 0.0355415| 0.0367696| 0.0360060| 0.0366265| 0.076720|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.374461| 1.388008| 1.415760| 1.393579| 1.416032| 1.675544|   100|
|3  |colCounts(X[rows,cols]) | 1.954935| 1.932916| 1.942886| 1.918529| 1.904011| 3.290021|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.018933| 0.0204830| 0.0216387| 0.0215150| 0.0223310| 0.028523|   100|
|1  |rowCounts-X-subsetted   | 0.029168| 0.0305565| 0.0316653| 0.0309920| 0.0317915| 0.063238|   100|
|3  |rowCounts(X[cols,rows]) | 0.038477| 0.0398300| 0.0410398| 0.0407175| 0.0417385| 0.057598|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.540590| 1.491798| 1.463362| 1.440483| 1.423649| 2.217088|   100|
|3  |rowCounts(X[cols,rows]) | 2.032272| 1.944539| 1.896589| 1.892517| 1.869083| 2.019353|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+10x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,10x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean| median|      uq|    max| neval|
|:---------------------|------:|-------:|--------:|------:|-------:|------:|-----:|
|colCounts-X-subsetted | 24.552| 25.5220| 26.79364| 26.154| 27.2395| 39.072|   100|
|rowCounts-X-subsetted | 29.168| 30.5565| 31.66532| 30.992| 31.7915| 63.238|   100|


|expr                  |      min|       lq|     mean|   median|      uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|
|rowCounts-X-subsetted | 1.188009| 1.197261| 1.181822| 1.184981| 1.16711| 1.618499|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.173050| 0.1761925| 0.1786099| 0.1781475| 0.1794760| 0.209412|   100|
|1  |colCounts-X-subsetted   | 0.271299| 0.2759655| 0.2780892| 0.2776750| 0.2789705| 0.307397|   100|
|3  |colCounts(X[rows,cols]) | 0.341327| 0.3443300| 0.3708610| 0.3459315| 0.3477835| 1.168714|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.567749| 1.566273| 1.556964| 1.558680| 1.554361| 1.467905|   100|
|3  |colCounts(X[rows,cols]) | 1.972418| 1.954283| 2.076374| 1.941826| 1.937772| 5.580931|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.201453| 0.2099150| 0.2273111| 0.2204145| 0.2291175| 1.027386|   100|
|1  |rowCounts-X-subsetted   | 0.259988| 0.2683655| 0.2785695| 0.2706055| 0.2921560| 0.306684|   100|
|3  |rowCounts(X[cols,rows]) | 0.366782| 0.3783750| 0.4096288| 0.3818015| 0.4133025| 1.169152|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.290564| 1.278448| 1.225499| 1.227712| 1.275136| 0.298509|   100|
|3  |rowCounts(X[cols,rows]) | 1.820683| 1.802515| 1.802063| 1.732198| 1.803889| 1.137987|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+100x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,100x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |     min|       lq|     mean|   median|       uq|     max| neval|
|:--|:---------------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|2  |rowCounts-X-subsetted | 259.988| 268.3655| 278.5695| 270.6055| 292.1560| 306.684|   100|
|1  |colCounts-X-subsetted | 271.299| 275.9655| 278.0892| 277.6750| 278.9705| 307.397|   100|


|   |expr                  |      min|      lq|      mean|   median|        uq|      max| neval|
|:--|:---------------------|--------:|-------:|---------:|--------:|---------:|--------:|-----:|
|2  |rowCounts-X-subsetted | 1.000000| 1.00000| 1.0000000| 1.000000| 1.0000000| 1.000000|   100|
|1  |colCounts-X-subsetted | 1.043506| 1.02832| 0.9982759| 1.026125| 0.9548683| 1.002325|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.169470| 0.1733875| 0.1752151| 0.1747140| 0.175910| 0.191000|   100|
|1  |colCounts-X-subsetted   | 0.264634| 0.2679805| 0.2706106| 0.2697935| 0.271133| 0.316781|   100|
|3  |colCounts(X[rows,cols]) | 0.334320| 0.3369485| 0.3621098| 0.3385735| 0.339755| 1.125396|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.561539| 1.545558| 1.544447| 1.544201| 1.541317| 1.658539|   100|
|3  |colCounts(X[rows,cols]) | 1.972738| 1.943326| 2.066658| 1.937873| 1.931414| 5.892126|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.204574| 0.2118090| 0.2187817| 0.2168295| 0.2258255| 0.258043|   100|
|1  |rowCounts-X-subsetted   | 0.267200| 0.2748425| 0.2824001| 0.2774665| 0.2930145| 0.322698|   100|
|3  |rowCounts(X[cols,rows]) | 0.382186| 0.3942005| 0.4315564| 0.4171070| 0.4202650| 1.199835|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.306129| 1.297596| 1.290785| 1.279653| 1.297526| 1.250559|   100|
|3  |rowCounts(X[cols,rows]) | 1.868204| 1.861113| 1.972543| 1.923663| 1.861017| 4.649748|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on logical+1000x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,logical,1000x100,benchmark.png)
![](figures/rowCounts-X-subsetted,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |     min|       lq|     mean|   median|       uq|     max| neval|
|:---------------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts-X-subsetted | 264.634| 267.9805| 270.6105| 269.7935| 271.1330| 316.781|   100|
|rowCounts-X-subsetted | 267.200| 274.8425| 282.4001| 277.4665| 293.0145| 322.698|   100|


|expr                  |      min|       lq|     mean|  median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.009696| 1.025606| 1.043566| 1.02844| 1.080704| 1.018679|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,logical,1000x100,benchmark.png)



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
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.005313| 0.0056690| 0.0058238| 0.0058065| 0.0059645| 0.006722|   100|
|1  |colCounts-X-subsetted   | 0.005602| 0.0061280| 0.0065985| 0.0062385| 0.0063485| 0.039384|   100|
|3  |colCounts(X[rows,cols]) | 0.007122| 0.0074205| 0.0075792| 0.0075380| 0.0076290| 0.010699|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.054395| 1.080967| 1.133025| 1.074399| 1.064381| 5.858970|   100|
|3  |colCounts(X[rows,cols]) | 1.340486| 1.308961| 1.301416| 1.298200| 1.279068| 1.591639|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.005347| 0.0056965| 0.0058490| 0.0058050| 0.0059690| 0.007604|   100|
|1  |rowCounts-X-subsetted   | 0.005842| 0.0060995| 0.0065705| 0.0062650| 0.0064075| 0.037584|   100|
|3  |rowCounts(X[cols,rows]) | 0.007123| 0.0074400| 0.0076186| 0.0075665| 0.0077560| 0.011589|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.092575| 1.070745| 1.123352| 1.079242| 1.073463| 4.942662|   100|
|3  |rowCounts(X[cols,rows]) | 1.332149| 1.306065| 1.302536| 1.303445| 1.299380| 1.524066|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+10x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,10x10,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |   min|     lq|    mean| median|     uq|    max| neval|
|:---------------------|-----:|------:|-------:|------:|------:|------:|-----:|
|colCounts-X-subsetted | 5.602| 6.1280| 6.59849| 6.2385| 6.3485| 39.384|   100|
|rowCounts-X-subsetted | 5.842| 6.0995| 6.57054| 6.2650| 6.4075| 37.584|   100|


|expr                  |      min|        lq|      mean|   median|       uq|       max| neval|
|:---------------------|--------:|---------:|---------:|--------:|--------:|---------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts-X-subsetted | 1.042842| 0.9953492| 0.9957642| 1.004248| 1.009294| 0.9542962|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.010433| 0.0106985| 0.0111698| 0.0108815| 0.0110065| 0.037364|   100|
|1  |colCounts-X-subsetted   | 0.011490| 0.0118035| 0.0119918| 0.0119405| 0.0120715| 0.016028|   100|
|3  |colCounts(X[rows,cols]) | 0.026524| 0.0269005| 0.0271515| 0.0270515| 0.0272255| 0.035855|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.101313| 1.103285| 1.073589| 1.097321| 1.096761| 0.4289691|   100|
|3  |colCounts(X[rows,cols]) | 2.542318| 2.514418| 2.430783| 2.486008| 2.473584| 0.9596135|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.011773| 0.0121035| 0.0122671| 0.0122295| 0.0124015| 0.014467|   100|
|1  |rowCounts-X-subsetted   | 0.012708| 0.0130895| 0.0132530| 0.0132445| 0.0133990| 0.014646|   100|
|3  |rowCounts(X[cols,rows]) | 0.027747| 0.0282690| 0.0288958| 0.0284380| 0.0286455| 0.060668|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.079419| 1.081464| 1.080365| 1.082996| 1.080434| 1.012373|   100|
|3  |rowCounts(X[cols,rows]) | 2.356833| 2.335605| 2.355549| 2.325361| 2.309842| 4.193544|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+100x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,100x100,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean|  median|      uq|    max| neval|
|:---------------------|------:|-------:|--------:|-------:|-------:|------:|-----:|
|colCounts-X-subsetted | 11.490| 11.8035| 11.99182| 11.9405| 12.0715| 16.028|   100|
|rowCounts-X-subsetted | 12.708| 13.0895| 13.25298| 13.2445| 13.3990| 14.646|   100|


|expr                  |      min|       lq|     mean|   median|      uq|       max| neval|
|:---------------------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|
|rowCounts-X-subsetted | 1.106005| 1.108951| 1.105168| 1.109208| 1.10997| 0.9137759|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.009825| 0.0100570| 0.0104376| 0.0102075| 0.0103530| 0.019266|   100|
|1  |colCounts-X-subsetted   | 0.011517| 0.0117805| 0.0119307| 0.0119135| 0.0120270| 0.013197|   100|
|3  |colCounts(X[rows,cols]) | 0.029084| 0.0293395| 0.0299513| 0.0295315| 0.0296845| 0.062293|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.172214| 1.171373| 1.143053| 1.167132| 1.161692| 0.6849891|   100|
|3  |colCounts(X[rows,cols]) | 2.960204| 2.917321| 2.869562| 2.893118| 2.867237| 3.2333126|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.012222| 0.0126810| 0.0135197| 0.0131335| 0.0133585| 0.021896|   100|
|1  |rowCounts-X-subsetted   | 0.013992| 0.0143845| 0.0158553| 0.0150095| 0.0152140| 0.051987|   100|
|3  |rowCounts(X[cols,rows]) | 0.029613| 0.0305305| 0.0320296| 0.0319270| 0.0322380| 0.047208|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.144821| 1.134335| 1.172757| 1.142841| 1.138900| 2.374269|   100|
|3  |rowCounts(X[cols,rows]) | 2.422926| 2.407578| 2.369106| 2.430959| 2.413295| 2.156010|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+1000x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,1000x10,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean|  median|     uq|    max| neval|
|:---------------------|------:|-------:|--------:|-------:|------:|------:|-----:|
|colCounts-X-subsetted | 11.517| 11.7805| 11.93072| 11.9135| 12.027| 13.197|   100|
|rowCounts-X-subsetted | 13.992| 14.3845| 15.85530| 15.0095| 15.214| 51.987|   100|


|expr                  |    min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.2149| 1.221043| 1.328947| 1.259873| 1.264987| 3.939304|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.011193| 0.0114710| 0.0117199| 0.0116195| 0.0118065| 0.019095|   100|
|1  |colCounts-X-subsetted   | 0.013800| 0.0141620| 0.0142840| 0.0142630| 0.0143925| 0.015734|   100|
|3  |colCounts(X[rows,cols]) | 0.028608| 0.0290275| 0.0296723| 0.0292845| 0.0294810| 0.063863|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.232913| 1.234592| 1.218785| 1.227505| 1.219032| 0.8239853|   100|
|3  |colCounts(X[rows,cols]) | 2.555883| 2.530512| 2.531793| 2.520289| 2.497014| 3.3444881|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.011748| 0.0120205| 0.0123265| 0.0121805| 0.0122920| 0.025476|   100|
|1  |rowCounts-X-subsetted   | 0.013254| 0.0136770| 0.0141328| 0.0138135| 0.0139475| 0.044096|   100|
|3  |rowCounts(X[cols,rows]) | 0.030857| 0.0312585| 0.0315062| 0.0314235| 0.0315545| 0.035787|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.128192| 1.137806| 1.146538| 1.134067| 1.134681| 1.730884|   100|
|3  |rowCounts(X[cols,rows]) | 2.626575| 2.600433| 2.555974| 2.579820| 2.567076| 1.404734|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+10x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,10x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |    min|     lq|     mean|  median|      uq|    max| neval|
|:--|:---------------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|2  |rowCounts-X-subsetted | 13.254| 13.677| 14.13279| 13.8135| 13.9475| 44.096|   100|
|1  |colCounts-X-subsetted | 13.800| 14.162| 14.28400| 14.2630| 14.3925| 15.734|   100|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |rowCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted | 1.041195| 1.035461| 1.010699| 1.032541| 1.031905| 0.3568124|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.054786| 0.0553015| 0.0567954| 0.0556180| 0.0558755| 0.085518|   100|
|1  |colCounts-X-subsetted   | 0.062994| 0.0633655| 0.0652111| 0.0635600| 0.0639300| 0.100547|   100|
|3  |colCounts(X[rows,cols]) | 0.230806| 0.2324690| 0.2540931| 0.2329625| 0.2381290| 1.096937|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|1  |colCounts-X-subsetted   | 1.149819| 1.145819| 1.148177| 1.142796| 1.144151|  1.175741|   100|
|3  |colCounts(X[rows,cols]) | 4.212865| 4.203665| 4.473835| 4.188617| 4.261778| 12.826972|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.064337| 0.0651705| 0.0700317| 0.0689800| 0.0720945| 0.097299|   100|
|1  |rowCounts-X-subsetted   | 0.069216| 0.0697470| 0.0744410| 0.0714430| 0.0765120| 0.105050|   100|
|3  |rowCounts(X[cols,rows]) | 0.223859| 0.2277200| 0.2715560| 0.2447235| 0.2549440| 1.096553|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.075835| 1.070223| 1.062962| 1.035706| 1.061274|  1.079662|   100|
|3  |rowCounts(X[cols,rows]) | 3.479475| 3.494219| 3.877614| 3.547746| 3.536248| 11.269931|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+100x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,100x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean| median|     uq|     max| neval|
|:---------------------|------:|-------:|--------:|------:|------:|-------:|-----:|
|colCounts-X-subsetted | 62.994| 63.3655| 65.21113| 63.560| 63.930| 100.547|   100|
|rowCounts-X-subsetted | 69.216| 69.7470| 74.44105| 71.443| 76.512| 105.050|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.098771| 1.100709| 1.141539| 1.124024| 1.196809| 1.044785|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.050310| 0.0508270| 0.0515616| 0.0509560| 0.0512225| 0.073286|   100|
|1  |colCounts-X-subsetted   | 0.056375| 0.0567835| 0.0590715| 0.0569745| 0.0573285| 0.112303|   100|
|3  |colCounts(X[rows,cols]) | 0.209100| 0.2121025| 0.2297387| 0.2126370| 0.2135585| 1.016733|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|1  |colCounts-X-subsetted   | 1.120553| 1.117192| 1.145649| 1.118112| 1.119205|  1.532394|   100|
|3  |colCounts(X[rows,cols]) | 4.156231| 4.173028| 4.455616| 4.172953| 4.169232| 13.873496|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.068237| 0.0686295| 0.0705548| 0.0688185| 0.0692295| 0.100041|   100|
|1  |rowCounts-X-subsetted   | 0.075627| 0.0760595| 0.0780865| 0.0764060| 0.0770745| 0.093789|   100|
|3  |rowCounts(X[cols,rows]) | 0.247390| 0.2488500| 0.2766399| 0.2498620| 0.2697980| 1.338820|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|        max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|   100|
|1  |rowCounts-X-subsetted   | 1.108299| 1.108262| 1.106750| 1.110254| 1.113319|  0.9375056|   100|
|3  |rowCounts(X[cols,rows]) | 3.625453| 3.625992| 3.920924| 3.630739| 3.897154| 13.3827131|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on integer+1000x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,integer,1000x100,benchmark.png)
![](figures/rowCounts-X-subsetted,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean|  median|      uq|     max| neval|
|:---------------------|------:|-------:|--------:|-------:|-------:|-------:|-----:|
|colCounts-X-subsetted | 56.375| 56.7835| 59.07149| 56.9745| 57.3285| 112.303|   100|
|rowCounts-X-subsetted | 75.627| 76.0595| 78.08650| 76.4060| 77.0745|  93.789|   100|


|expr                  |      min|       lq|     mean|   median|       uq|       max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts-X-subsetted | 1.341499| 1.339465| 1.321898| 1.341056| 1.344436| 0.8351424|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,integer,1000x100,benchmark.png)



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
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.005402| 0.0058175| 0.0059464| 0.0059450| 0.006059| 0.006942|   100|
|1  |colCounts-X-subsetted   | 0.006039| 0.0062450| 0.0067303| 0.0063845| 0.006506| 0.039168|   100|
|3  |colCounts(X[rows,cols]) | 0.007296| 0.0075630| 0.0077819| 0.0077345| 0.007926| 0.010915|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.117919| 1.073485| 1.131838| 1.073928| 1.073775| 5.642178|   100|
|3  |colCounts(X[rows,cols]) | 1.350611| 1.300043| 1.308675| 1.301009| 1.308137| 1.572313|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.005446| 0.0057915| 0.0059405| 0.0059360| 0.0060835| 0.007236|   100|
|1  |rowCounts-X-subsetted   | 0.006054| 0.0062790| 0.0067328| 0.0064085| 0.0065435| 0.038433|   100|
|3  |rowCounts(X[cols,rows]) | 0.007271| 0.0075935| 0.0078079| 0.0077120| 0.0078495| 0.012568|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.111642| 1.084175| 1.133368| 1.079599| 1.075614| 5.311360|   100|
|3  |rowCounts(X[cols,rows]) | 1.335108| 1.311146| 1.314344| 1.299191| 1.290293| 1.736871|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+10x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,10x10,benchmark.png)
![](figures/rowCounts-X-subsetted,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |   min|    lq|    mean| median|     uq|    max| neval|
|:---------------------|-----:|-----:|-------:|------:|------:|------:|-----:|
|colCounts-X-subsetted | 6.039| 6.245| 6.73034| 6.3845| 6.5060| 39.168|   100|
|rowCounts-X-subsetted | 6.054| 6.279| 6.73282| 6.4085| 6.5435| 38.433|   100|


|expr                  |      min|       lq|     mean|   median|       uq|       max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts-X-subsetted | 1.002484| 1.005444| 1.000368| 1.003759| 1.005764| 0.9812347|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.020176| 0.0204740| 0.0209134| 0.0206220| 0.020770| 0.046860|   100|
|1  |colCounts-X-subsetted   | 0.022238| 0.0225445| 0.0227164| 0.0226585| 0.022807| 0.025656|   100|
|3  |colCounts(X[rows,cols]) | 0.037046| 0.0375130| 0.0379427| 0.0377970| 0.037933| 0.050151|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.102201| 1.101128| 1.086212| 1.098754| 1.098074| 0.5475032|   100|
|3  |colCounts(X[rows,cols]) | 1.836142| 1.832226| 1.814280| 1.832848| 1.826336| 1.0702305|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.024099| 0.0244680| 0.0255103| 0.024652| 0.024840| 0.068626|   100|
|1  |rowCounts-X-subsetted   | 0.027519| 0.0278080| 0.0279792| 0.027921| 0.028087| 0.031320|   100|
|3  |rowCounts(X[cols,rows]) | 0.041083| 0.0414585| 0.0421676| 0.041804| 0.042153| 0.077630|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |rowCounts-X-subsetted   | 1.141915| 1.136505| 1.096778| 1.132606| 1.130717| 0.4563868|   100|
|3  |rowCounts(X[cols,rows]) | 1.704759| 1.694397| 1.652964| 1.695765| 1.696981| 1.1312039|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+100x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,100x100,benchmark.png)
![](figures/rowCounts-X-subsetted,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean|  median|     uq|    max| neval|
|:---------------------|------:|-------:|--------:|-------:|------:|------:|-----:|
|colCounts-X-subsetted | 22.238| 22.5445| 22.71638| 22.6585| 22.807| 25.656|   100|
|rowCounts-X-subsetted | 27.519| 27.8080| 27.97917| 27.9210| 28.087| 31.320|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.237476| 1.233472| 1.231674| 1.232253| 1.231508| 1.220767|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|---------:|---------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.019322| 0.019620| 0.0198923| 0.0198060| 0.019959| 0.025937|   100|
|1  |colCounts-X-subsetted   | 0.022316| 0.022617| 0.0227730| 0.0227355| 0.022892| 0.023842|   100|
|3  |colCounts(X[rows,cols]) | 0.039575| 0.040010| 0.0406371| 0.0402100| 0.040515| 0.076181|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|1  |colCounts-X-subsetted   | 1.154953| 1.152752| 1.144815| 1.147910| 1.146951| 0.9192274|   100|
|3  |colCounts(X[rows,cols]) | 2.048183| 2.039246| 2.042861| 2.030193| 2.029911| 2.9371554|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.025107| 0.0254140| 0.0256748| 0.0255615| 0.0257040| 0.035418|   100|
|1  |rowCounts-X-subsetted   | 0.029334| 0.0296465| 0.0302558| 0.0297840| 0.0299120| 0.067056|   100|
|3  |rowCounts(X[cols,rows]) | 0.044677| 0.0456175| 0.0462924| 0.0460460| 0.0463225| 0.058293|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.168359| 1.166542| 1.178422| 1.165190| 1.163710| 1.893275|   100|
|3  |rowCounts(X[cols,rows]) | 1.779464| 1.794975| 1.803028| 1.801381| 1.802151| 1.645858|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+1000x10 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,1000x10,benchmark.png)
![](figures/rowCounts-X-subsetted,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean|  median|     uq|    max| neval|
|:---------------------|------:|-------:|--------:|-------:|------:|------:|-----:|
|colCounts-X-subsetted | 22.316| 22.6170| 22.77296| 22.7355| 22.892| 23.842|   100|
|rowCounts-X-subsetted | 29.334| 29.6465| 30.25578| 29.7840| 29.912| 67.056|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.314483| 1.310806| 1.328583| 1.310022| 1.306657| 2.812516|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.021520| 0.0218995| 0.0221031| 0.0220545| 0.0222450| 0.024093|   100|
|1  |colCounts-X-subsetted   | 0.024350| 0.0246580| 0.0248202| 0.0247820| 0.0249900| 0.025932|   100|
|3  |colCounts(X[rows,cols]) | 0.041038| 0.0415425| 0.0426999| 0.0422860| 0.0425885| 0.078794|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.131506| 1.125962| 1.122928| 1.123671| 1.123398| 1.076329|   100|
|3  |colCounts(X[rows,cols]) | 1.906970| 1.896961| 1.931850| 1.917341| 1.914520| 3.270411|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.023725| 0.0241320| 0.0244798| 0.0243035| 0.0244165| 0.041085|   100|
|1  |rowCounts-X-subsetted   | 0.028118| 0.0283805| 0.0289177| 0.0284880| 0.0286305| 0.066306|   100|
|3  |rowCounts(X[cols,rows]) | 0.044021| 0.0444700| 0.0448863| 0.0447800| 0.0450330| 0.054877|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.185163| 1.176052| 1.181286| 1.172177| 1.172588| 1.613874|   100|
|3  |rowCounts(X[cols,rows]) | 1.855469| 1.842781| 1.833603| 1.842533| 1.844367| 1.335694|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+10x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,10x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |    min|      lq|     mean| median|      uq|    max| neval|
|:---------------------|------:|-------:|--------:|------:|-------:|------:|-----:|
|colCounts-X-subsetted | 24.350| 24.6580| 24.82018| 24.782| 24.9900| 25.932|   100|
|rowCounts-X-subsetted | 28.118| 28.3805| 28.91767| 28.488| 28.6305| 66.306|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.154743| 1.150965| 1.165087| 1.149544| 1.145678| 2.556918|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.150182| 0.1506175| 0.1524880| 0.1508270| 0.1514815| 0.178172|   100|
|1  |colCounts-X-subsetted   | 0.168236| 0.1687775| 0.1721257| 0.1690135| 0.1694220| 0.229271|   100|
|3  |colCounts(X[rows,cols]) | 0.337721| 0.3391040| 0.4002217| 0.3398850| 0.3444460| 1.147673|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.120214| 1.120570| 1.128782| 1.120578| 1.118434| 1.286796|   100|
|3  |colCounts(X[rows,cols]) | 2.248745| 2.251425| 2.624611| 2.253476| 2.273849| 6.441377|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.185881| 0.1864660| 0.1911756| 0.191685| 0.1920960| 0.215463|   100|
|1  |rowCounts-X-subsetted   | 0.215129| 0.2155995| 0.2190519| 0.216076| 0.2218600| 0.235175|   100|
|3  |rowCounts(X[cols,rows]) | 0.371791| 0.3739290| 0.4369134| 0.381357| 0.3870065| 1.196886|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.157348| 1.156240| 1.145815| 1.127245| 1.154943| 1.091487|   100|
|3  |rowCounts(X[cols,rows]) | 2.000156| 2.005347| 2.285404| 1.989498| 2.014651| 5.554949|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+100x1000 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,100x1000,benchmark.png)
![](figures/rowCounts-X-subsetted,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |     min|       lq|     mean|   median|      uq|     max| neval|
|:---------------------|-------:|--------:|--------:|--------:|-------:|-------:|-----:|
|colCounts-X-subsetted | 168.236| 168.7775| 172.1257| 169.0135| 169.422| 229.271|   100|
|rowCounts-X-subsetted | 215.129| 215.5995| 219.0519| 216.0760| 221.860| 235.175|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.278733| 1.277419| 1.272628| 1.278454| 1.309511| 1.025751|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(`colCounts-X-subsetted` = colCounts(X, value = value, na.rm = FALSE, rows = rows, 
+     cols = cols), `colCounts(X_S)` = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(`rowCounts-X-subsetted` = rowCounts(X, value = value, na.rm = FALSE, rows = cols, 
+     cols = rows), `rowCounts(X_S)` = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |colCounts(X_S)          | 0.144964| 0.1454135| 0.1474052| 0.1455675| 0.1459730| 0.160465|   100|
|1  |colCounts-X-subsetted   | 0.163174| 0.1634585| 0.1667904| 0.1636940| 0.1641325| 0.261669|   100|
|3  |colCounts(X[rows,cols]) | 0.333870| 0.3352330| 0.3811035| 0.3360215| 0.3449110| 1.142816|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |colCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts-X-subsetted   | 1.125617| 1.124094| 1.131509| 1.124523| 1.124403| 1.630692|   100|
|3  |colCounts(X[rows,cols]) | 2.303123| 2.305377| 2.585414| 2.308355| 2.362841| 7.121902|   100|
_Table: Benchmarking of rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|2  |rowCounts(X_S)          | 0.190451| 0.1911870| 0.2014111| 0.1964065| 0.2081945| 0.255181|   100|
|1  |rowCounts-X-subsetted   | 0.218853| 0.2197975| 0.2299576| 0.2256675| 0.2391060| 0.264535|   100|
|3  |rowCounts(X[cols,rows]) | 0.381419| 0.3832400| 0.4497348| 0.3932595| 0.4158535| 1.253708|   100|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts(X_S)          | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |rowCounts-X-subsetted   | 1.149130| 1.149647| 1.141733| 1.148982| 1.148474| 1.036656|   100|
|3  |rowCounts(X[cols,rows]) | 2.002715| 2.004530| 2.232919| 2.002273| 1.997428| 4.913015|   100|
_Figure: Benchmarking of colCounts-X-subsetted(), colCounts(X_S)() and colCounts(X[rows,cols])() on double+1000x100 data  as well as rowCounts-X-subsetted(), rowCounts(X_S)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts-X-subsetted,double,1000x100,benchmark.png)
![](figures/rowCounts-X-subsetted,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                  |     min|       lq|     mean|   median|       uq|     max| neval|
|:---------------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts-X-subsetted | 163.174| 163.4585| 166.7904| 163.6940| 164.1325| 261.669|   100|
|rowCounts-X-subsetted | 218.853| 219.7975| 229.9576| 225.6675| 239.1060| 264.535|   100|


|expr                  |      min|       lq|     mean|   median|       uq|      max| neval|
|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts-X-subsetted | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts-X-subsetted | 1.341225| 1.344669| 1.378722| 1.378594| 1.456786| 1.010953|   100|
_Figure: Benchmarking of colCounts-X-subsetted() and rowCounts-X-subsetted() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts-X-subsetted_vs_rowCounts-X-subsetted,double,1000x100,benchmark.png)




## Appendix

### Session information
```r
R version 3.0.2 (2013-09-25)
Platform: x86_64-pc-linux-gnu (64-bit)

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
[1] microbenchmark_1.4-2 matrixStats_0.14.0   ggplot2_1.0.1       
[4] knitr_1.9            R.devices_2.13.0     R.utils_2.0.0       
[7] R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] base64enc_0.1-2  colorspace_1.2-6 digest_0.6.8     evaluate_0.5.5  
 [5] formatR_1.1      grid_3.0.2       gtable_0.1.2     labeling_0.3    
 [9] MASS_7.3-29      munsell_0.4.2    plyr_1.8.1       proto_0.3-10    
[13] R.cache_0.10.0   Rcpp_0.11.5      reshape2_1.4.1   R.rsp_0.20.0    
[17] scales_0.2.4     stringr_0.6.2    tools_3.0.2     
```
Total processing time was 15.2 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-04-18 21:39:09 (+0000 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



