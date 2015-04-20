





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
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.005151| 0.0054110| 0.0071769| 0.0055870| 0.0057245| 0.163036|   100|
|colCounts(X,rows,cols)  | 0.005645| 0.0058735| 0.0060490| 0.0060195| 0.0061945| 0.007521|   100|
|colCounts(X[rows,cols]) | 0.006828| 0.0070790| 0.0072844| 0.0072295| 0.0074340| 0.010806|   100|


|expr                    |      min|       lq|      mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|
|colCounts(X,rows,cols)  | 1.095904| 1.085474| 0.8428424| 1.077412| 1.082103| 0.0461309|   100|
|colCounts(X[rows,cols]) | 1.325568| 1.308261| 1.0149801| 1.293986| 1.298629| 0.0662798|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.005232| 0.0054485| 0.0072680| 0.0056490| 0.0057990| 0.167596|   100|
|rowCounts(X,cols,rows)  | 0.005634| 0.0059370| 0.0061584| 0.0060825| 0.0062915| 0.009949|   100|
|rowCounts(X[cols,rows]) | 0.006782| 0.0070650| 0.0072977| 0.0072470| 0.0073715| 0.013007|   100|


|expr                    |      min|       lq|      mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.076835| 1.089658| 0.8473386| 1.076739| 1.084928| 0.0593630|   100|
|rowCounts(X[cols,rows]) | 1.296254| 1.296687| 1.0040905| 1.282882| 1.271167| 0.0776093|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x10,benchmark.png)
![](figures/rowCounts_X_S,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |   min|     lq|    mean| median|     uq|     max| neval|
|:-------------|-----:|------:|-------:|------:|------:|-------:|-----:|
|colCounts_X_S | 5.151| 5.4110| 7.17687|  5.587| 5.7245| 163.036|   100|
|rowCounts_X_S | 5.232| 5.4485| 7.26798|  5.649| 5.7990| 167.596|   100|


|expr          |      min|      lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.015725| 1.00693| 1.012695| 1.011097| 1.013014| 1.027969|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|   median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.014114| 0.0146505| 0.0155182| 0.014957| 0.0156590| 0.025555|   100|
|colCounts(X,rows,cols)  | 0.021108| 0.0225320| 0.0238440| 0.022997| 0.0237560| 0.065886|   100|
|colCounts(X[rows,cols]) | 0.030115| 0.0307490| 0.0317964| 0.031042| 0.0318155| 0.047909|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.495536| 1.537968| 1.536525| 1.537541| 1.517083| 2.578204|   100|
|colCounts(X[rows,cols]) | 2.133697| 2.098836| 2.048980| 2.075416| 2.031771| 1.874741|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.019369| 0.0203860| 0.0211382| 0.0209775| 0.0217295| 0.025644|   100|
|rowCounts(X,cols,rows)  | 0.027982| 0.0289950| 0.0299848| 0.0296150| 0.0302350| 0.050010|   100|
|rowCounts(X[cols,rows]) | 0.035462| 0.0366885| 0.0378476| 0.0372945| 0.0380245| 0.076894|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.444680| 1.422300| 1.418510| 1.411751| 1.391426| 1.950164|   100|
|rowCounts(X[cols,rows]) | 1.830864| 1.799691| 1.790483| 1.777833| 1.749902| 2.998518|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x100,benchmark.png)
![](figures/rowCounts_X_S,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S | 14.114| 14.6505| 15.51817| 14.9570| 15.6590| 25.555|   100|
|rowCounts_X_S | 19.369| 20.3860| 21.13822| 20.9775| 21.7295| 25.644|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.372325| 1.391488| 1.362159| 1.402521| 1.387668| 1.003483|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.013805| 0.0143240| 0.0149723| 0.0144895| 0.0151595| 0.023481|   100|
|colCounts(X,rows,cols)  | 0.021426| 0.0227705| 0.0240776| 0.0236115| 0.0247580| 0.035889|   100|
|colCounts(X[rows,cols]) | 0.033014| 0.0336645| 0.0346185| 0.0339270| 0.0343375| 0.074100|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.552046| 1.589675| 1.608137| 1.629559| 1.633167| 1.528427|   100|
|colCounts(X[rows,cols]) | 2.391452| 2.350216| 2.312169| 2.341489| 2.265081| 3.155743|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.019105| 0.0209110| 0.0220044| 0.0216845| 0.0222775| 0.054318|   100|
|rowCounts(X,cols,rows)  | 0.031388| 0.0326515| 0.0337971| 0.0333950| 0.0340545| 0.049402|   100|
|rowCounts(X[cols,rows]) | 0.036836| 0.0381655| 0.0390942| 0.0389185| 0.0395335| 0.047493|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.642921| 1.561451| 1.535924| 1.540040| 1.528650| 0.9094959|   100|
|rowCounts(X[cols,rows]) | 1.928082| 1.825140| 1.776654| 1.794761| 1.774593| 0.8743510|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x10,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S | 13.805| 14.324| 14.97232| 14.4895| 15.1595| 23.481|   100|
|rowCounts_X_S | 19.105| 20.911| 22.00440| 21.6845| 22.2775| 54.318|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.383919| 1.459858| 1.469672| 1.496566| 1.469541| 2.313275|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.017287| 0.0179505| 0.0184657| 0.0182490| 0.0185900| 0.025490|   100|
|colCounts(X,rows,cols)  | 0.024782| 0.0259015| 0.0270963| 0.0264015| 0.0273635| 0.041212|   100|
|colCounts(X[rows,cols]) | 0.034189| 0.0348855| 0.0358392| 0.0352340| 0.0356855| 0.075645|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.433563| 1.442940| 1.467389| 1.446737| 1.471947| 1.616791|   100|
|colCounts(X[rows,cols]) | 1.977729| 1.943428| 1.940858| 1.930736| 1.919607| 2.967634|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.020551| 0.0221190| 0.0236401| 0.0227240| 0.0240095| 0.040121|   100|
|rowCounts(X,cols,rows)  | 0.030777| 0.0319595| 0.0344881| 0.0340510| 0.0353155| 0.064190|   100|
|rowCounts(X[cols,rows]) | 0.039206| 0.0429865| 0.0453653| 0.0441985| 0.0457410| 0.077972|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.497591| 1.444889| 1.458883| 1.498460| 1.470897| 1.599910|   100|
|rowCounts(X[cols,rows]) | 1.907742| 1.943420| 1.918999| 1.945014| 1.905121| 1.943421|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean| median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|------:|-------:|------:|-----:|
|colCounts_X_S | 17.287| 17.9505| 18.46566| 18.249| 18.5900| 25.490|   100|
|rowCounts_X_S | 20.551| 22.1190| 23.64008| 22.724| 24.0095| 40.121|   100|


|expr          |      min|       lq|     mean|   median|       uq|     max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|
|rowCounts_X_S | 1.188812| 1.232222| 1.280218| 1.245219| 1.291528| 1.57399|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.173921| 0.1775430| 0.1838309| 0.1799830| 0.1854540| 0.229514|   100|
|colCounts(X,rows,cols)  | 0.272872| 0.2772310| 0.2856923| 0.2795995| 0.2821935| 0.383907|   100|
|colCounts(X[rows,cols]) | 0.348731| 0.3550385| 0.3874146| 0.3573690| 0.3664275| 1.245607|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.568942| 1.561486| 1.554104| 1.553477| 1.521636| 1.672695|   100|
|colCounts(X[rows,cols]) | 2.005111| 1.999732| 2.107451| 1.985571| 1.975840| 5.427150|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|       lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.200894| 0.203097| 0.2051897| 0.2043320| 0.2053860| 0.234865|   100|
|rowCounts(X,cols,rows)  | 0.258105| 0.259982| 0.2614346| 0.2605990| 0.2612720| 0.288704|   100|
|rowCounts(X[cols,rows]) | 0.360960| 0.362528| 0.3898556| 0.3634115| 0.3644035| 1.169279|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.284782| 1.280088| 1.274112| 1.275370| 1.272102| 1.229234|   100|
|rowCounts(X[cols,rows]) | 1.796768| 1.784999| 1.899976| 1.778534| 1.774237| 4.978515|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|  median|      uq|     max| neval|
|:-------------|-------:|-------:|--------:|-------:|-------:|-------:|-----:|
|colCounts_X_S | 173.921| 177.543| 183.8309| 179.983| 185.454| 229.514|   100|
|rowCounts_X_S | 200.894| 203.097| 205.1897| 204.332| 205.386| 234.865|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.155088| 1.143931| 1.116188| 1.135285| 1.107477| 1.023314|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.170517| 0.1723010| 0.1763501| 0.1740115| 0.1763485| 0.226788|   100|
|colCounts(X,rows,cols)  | 0.264565| 0.2678675| 0.2741821| 0.2693675| 0.2740490| 0.347724|   100|
|colCounts(X[rows,cols]) | 0.331274| 0.3339290| 0.3656291| 0.3358630| 0.3462835| 1.148685|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.551546| 1.554649| 1.554760| 1.547987| 1.554020| 1.533256|   100|
|colCounts(X[rows,cols]) | 1.942762| 1.938056| 2.073314| 1.930120| 1.963632| 5.065017|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|       max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|---------:|-----:|
|rowCounts_X_S           | 0.204037| 0.2068175| 0.2117510| 0.2088915| 0.2105895|  0.248562|   100|
|rowCounts(X,cols,rows)  | 0.266575| 0.2686150| 0.2736695| 0.2694455| 0.2705605|  0.371551|   100|
|rowCounts(X[cols,rows]) | 0.380005| 0.3831335| 0.8100740| 0.3848765| 0.3868775| 41.032258|   100|


|expr                    |      min|       lq|     mean|   median|       uq|        max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|   100|
|rowCounts(X,cols,rows)  | 1.306503| 1.298802| 1.292412| 1.289883| 1.284777|   1.494802|   100|
|rowCounts(X[cols,rows]) | 1.862432| 1.852520| 3.825598| 1.842471| 1.837117| 165.078564|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on logical+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x100,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|       uq|     max| neval|
|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 170.517| 172.3010| 176.3501| 174.0115| 176.3485| 226.788|   100|
|rowCounts_X_S | 204.037| 206.8175| 211.7510| 208.8915| 210.5895| 248.562|   100|


|expr          |      min|       lq|     mean|   median|       uq|     max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|
|rowCounts_X_S | 1.196579| 1.200327| 1.200742| 1.200446| 1.194167| 1.09601|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x100,benchmark.png)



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
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.005110| 0.0054330| 0.0059288| 0.0056185| 0.0057815| 0.034444|   100|
|colCounts(X,rows,cols)  | 0.005625| 0.0058675| 0.0060656| 0.0060575| 0.0061810| 0.008335|   100|
|colCounts(X[rows,cols]) | 0.006883| 0.0071900| 0.0073610| 0.0073010| 0.0074810| 0.010560|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|colCounts(X,rows,cols)  | 1.100783| 1.079974| 1.023074| 1.078135| 1.069100| 0.2419870|   100|
|colCounts(X[rows,cols]) | 1.346967| 1.323394| 1.241561| 1.299457| 1.293955| 0.3065846|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|       uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|
|rowCounts_X_S           | 0.005262| 0.0054900| 0.0059182| 0.0056275| 0.005802| 0.032302|   100|
|rowCounts(X,cols,rows)  | 0.005674| 0.0059495| 0.0062065| 0.0061200| 0.006311| 0.012821|   100|
|rowCounts(X[cols,rows]) | 0.006879| 0.0071780| 0.0074410| 0.0073945| 0.007513| 0.013493|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.078297| 1.083698| 1.048723| 1.087517| 1.087728| 0.3969104|   100|
|rowCounts(X[cols,rows]) | 1.307298| 1.307468| 1.257317| 1.313994| 1.294898| 0.4177141|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x10,benchmark.png)
![](figures/rowCounts_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |   min|    lq|    mean| median|     uq|    max| neval|
|:-------------|-----:|-----:|-------:|------:|------:|------:|-----:|
|colCounts_X_S | 5.110| 5.433| 5.92882| 5.6185| 5.7815| 34.444|   100|
|rowCounts_X_S | 5.262| 5.490| 5.91819| 5.6275| 5.8020| 32.302|   100|


|expr          |      min|       lq|      mean|   median|       uq|       max| neval|
|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts_X_S | 1.029746| 1.010491| 0.9982071| 1.001602| 1.003546| 0.9378121|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|       uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|-----:|
|colCounts_X_S           | 0.010243| 0.0105535| 0.0108187| 0.0107200| 0.010865| 0.019149|   100|
|colCounts(X,rows,cols)  | 0.011352| 0.0116655| 0.0123444| 0.0118145| 0.011998| 0.043353|   100|
|colCounts(X[rows,cols]) | 0.026302| 0.0266055| 0.0273035| 0.0267975| 0.027087| 0.039302|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.108269| 1.105368| 1.141023| 1.102099| 1.104280| 2.263983|   100|
|colCounts(X[rows,cols]) | 2.567802| 2.521012| 2.523722| 2.499767| 2.493051| 2.052431|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.011679| 0.0120855| 0.0126011| 0.0123325| 0.0127520| 0.021524|   100|
|rowCounts(X,cols,rows)  | 0.012727| 0.0129980| 0.0137284| 0.0132505| 0.0137065| 0.030475|   100|
|rowCounts(X[cols,rows]) | 0.027815| 0.0282470| 0.0297931| 0.0284990| 0.0290855| 0.063428|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.089734| 1.075504| 1.089468| 1.074437| 1.074851| 1.415861|   100|
|rowCounts(X[cols,rows]) | 2.381625| 2.337264| 2.364335| 2.310886| 2.280858| 2.946850|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x100,benchmark.png)
![](figures/rowCounts_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean|  median|     uq|    max| neval|
|:-------------|------:|-------:|--------:|-------:|------:|------:|-----:|
|colCounts_X_S | 10.243| 10.5535| 10.81873| 10.7200| 10.865| 19.149|   100|
|rowCounts_X_S | 11.679| 12.0855| 12.60106| 12.3325| 12.752| 21.524|   100|


|expr          |      min|       lq|     mean|  median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.140193| 1.145165| 1.164745| 1.15042| 1.173677| 1.124027|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.009468| 0.0098450| 0.0099828| 0.0099535| 0.0101075| 0.012270|   100|
|colCounts(X,rows,cols)  | 0.011276| 0.0115545| 0.0118888| 0.0116990| 0.0118140| 0.027403|   100|
|colCounts(X[rows,cols]) | 0.028648| 0.0290050| 0.0297675| 0.0291670| 0.0293930| 0.060750|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.190959| 1.173641| 1.190926| 1.175365| 1.168835| 2.233333|   100|
|colCounts(X[rows,cols]) | 3.025771| 2.946166| 2.981873| 2.930326| 2.908039| 4.951100|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.011567| 0.0118820| 0.0123540| 0.0120610| 0.0122345| 0.038913|   100|
|rowCounts(X,cols,rows)  | 0.013238| 0.0135800| 0.0139069| 0.0137355| 0.0139470| 0.025879|   100|
|rowCounts(X[cols,rows]) | 0.028554| 0.0290785| 0.0295702| 0.0292670| 0.0295515| 0.047774|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.144463| 1.142905| 1.125699| 1.138836| 1.139973| 0.6650477|   100|
|rowCounts(X[cols,rows]) | 2.468574| 2.447273| 2.393570| 2.426582| 2.415424| 1.2277131|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x10,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S |  9.468|  9.845|  9.98281|  9.9535| 10.1075| 12.270|   100|
|rowCounts_X_S | 11.567| 11.882| 12.35400| 12.0610| 12.2345| 38.913|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.221694| 1.206907| 1.237527| 1.211735| 1.210438| 3.171394|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.010655| 0.0109925| 0.0111490| 0.0111095| 0.0112335| 0.013867|   100|
|colCounts(X,rows,cols)  | 0.013111| 0.0134995| 0.0136487| 0.0136555| 0.0137740| 0.014958|   100|
|colCounts(X[rows,cols]) | 0.027540| 0.0279820| 0.0285447| 0.0281720| 0.0283560| 0.062612|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.230502| 1.228065| 1.224211| 1.229173| 1.226154| 1.078676|   100|
|colCounts(X[rows,cols]) | 2.584702| 2.545554| 2.560298| 2.535848| 2.524236| 4.515180|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.011483| 0.0118510| 0.0122629| 0.0120155| 0.0122350| 0.027961|   100|
|rowCounts(X,cols,rows)  | 0.012959| 0.0134505| 0.0138622| 0.0135955| 0.0137945| 0.033618|   100|
|rowCounts(X[cols,rows]) | 0.030677| 0.0311950| 0.0318090| 0.0313240| 0.0315745| 0.068354|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.128538| 1.134967| 1.130412| 1.131497| 1.127462| 1.202317|   100|
|rowCounts(X[cols,rows]) | 2.671514| 2.632267| 2.593920| 2.606966| 2.580670| 2.444619|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S | 10.655| 10.9925| 11.14899| 11.1095| 11.2335| 13.867|   100|
|rowCounts_X_S | 11.483| 11.8510| 12.26292| 12.0155| 12.2350| 27.961|   100|


|expr          |     min|       lq|     mean|   median|       uq|     max| neval|
|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|   100|
|rowCounts_X_S | 1.07771| 1.078099| 1.099913| 1.081552| 1.089153| 2.01637|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|       lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.054689| 0.055109| 0.0556412| 0.0552870| 0.0555505| 0.069612|   100|
|colCounts(X,rows,cols)  | 0.063097| 0.063514| 0.0651283| 0.0636735| 0.0639375| 0.147247|   100|
|colCounts(X[rows,cols]) | 0.229479| 0.230683| 0.2569398| 0.2312960| 0.2322285| 1.060178|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|colCounts(X,rows,cols)  | 1.153742| 1.152516| 1.170505| 1.151690| 1.150980|  2.115253|   100|
|colCounts(X[rows,cols]) | 4.196072| 4.185941| 4.617800| 4.183551| 4.180493| 15.229817|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.063942| 0.0645265| 0.0660343| 0.0647230| 0.0649855| 0.098771|   100|
|rowCounts(X,cols,rows)  | 0.068872| 0.0692720| 0.0696606| 0.0694455| 0.0696705| 0.085055|   100|
|rowCounts(X[cols,rows]) | 0.222443| 0.2234710| 0.2487922| 0.2239285| 0.2244100| 1.016827|   100|


|expr                    |      min|       lq|     mean|   median|       uq|        max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|----------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.077101| 1.073543| 1.054915| 1.072965| 1.072093|  0.8611333|   100|
|rowCounts(X[cols,rows]) | 3.478825| 3.463244| 3.767621| 3.459798| 3.453232| 10.2947930|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean| median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|------:|-------:|------:|-----:|
|colCounts_X_S | 54.689| 55.1090| 55.64117| 55.287| 55.5505| 69.612|   100|
|rowCounts_X_S | 63.942| 64.5265| 66.03430| 64.723| 64.9855| 98.771|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.169193| 1.170889| 1.186789| 1.170673| 1.169846| 1.418879|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.050435| 0.0507930| 0.0516153| 0.0509800| 0.0511920| 0.081217|   100|
|colCounts(X,rows,cols)  | 0.056071| 0.0566645| 0.0580735| 0.0568580| 0.0570750| 0.088978|   100|
|colCounts(X[rows,cols]) | 0.209548| 0.2104005| 0.2355512| 0.2109595| 0.2115295| 1.002297|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|colCounts(X,rows,cols)  | 1.111748| 1.115597| 1.125123| 1.115300| 1.114920|  1.095559|   100|
|colCounts(X[rows,cols]) | 4.154813| 4.142313| 4.563592| 4.138084| 4.132081| 12.340975|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.068200| 0.0686930| 0.0696407| 0.0689085| 0.0692125| 0.084637|   100|
|rowCounts(X,cols,rows)  | 0.075690| 0.0761440| 0.0776089| 0.0763320| 0.0766245| 0.166867|   100|
|rowCounts(X[cols,rows]) | 0.240893| 0.2434745| 0.2696133| 0.2442615| 0.2461885| 1.043815|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|   100|
|rowCounts(X,cols,rows)  | 1.109824| 1.108468| 1.114419| 1.107730| 1.107090|  1.971561|   100|
|rowCounts(X[cols,rows]) | 3.532155| 3.544386| 3.871491| 3.544722| 3.556995| 12.332845|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on integer+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x100,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S | 50.435| 50.793| 51.61530| 50.9800| 51.1920| 81.217|   100|
|rowCounts_X_S | 68.200| 68.693| 69.64069| 68.9085| 69.2125| 84.637|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.352236| 1.352411| 1.349226| 1.351677| 1.352018| 1.042109|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x100,benchmark.png)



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
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|       lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.005789| 0.006041| 0.0065810| 0.0061830| 0.0063970| 0.038238|   100|
|colCounts(X,rows,cols)  | 0.006302| 0.006541| 0.0066913| 0.0066745| 0.0068175| 0.007919|   100|
|colCounts(X[rows,cols]) | 0.007634| 0.007934| 0.0081786| 0.0080880| 0.0083030| 0.011861|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|colCounts(X,rows,cols)  | 1.088616| 1.082768| 1.016751| 1.079492| 1.065734| 0.2070977|   100|
|colCounts(X[rows,cols]) | 1.318708| 1.313359| 1.242754| 1.308103| 1.297952| 0.3101888|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.005295| 0.0055345| 0.0059844| 0.0056905| 0.0058500| 0.032985|   100|
|rowCounts(X,cols,rows)  | 0.005771| 0.0060345| 0.0063098| 0.0061820| 0.0064315| 0.012418|   100|
|rowCounts(X[cols,rows]) | 0.007005| 0.0073525| 0.0075629| 0.0074970| 0.0076155| 0.013649|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.089896| 1.090342| 1.054361| 1.086372| 1.099402| 0.3764742|   100|
|rowCounts(X[cols,rows]) | 1.322946| 1.328485| 1.263765| 1.317459| 1.301795| 0.4137941|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x10,benchmark.png)
![](figures/rowCounts_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|    uq|    max| neval|
|:--|:-------------|-----:|------:|-------:|------:|-----:|------:|-----:|
|2  |rowCounts_X_S | 5.295| 5.5345| 5.98445| 5.6905| 5.850| 32.985|   100|
|1  |colCounts_X_S | 5.789| 6.0410| 6.58103| 6.1830| 6.397| 38.238|   100|


|   |expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|1  |colCounts_X_S | 1.093296| 1.091517| 1.099688| 1.086548| 1.093504| 1.159254|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|   median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.019948| 0.0203960| 0.0208241| 0.020762| 0.0210215| 0.028686|   100|
|colCounts(X,rows,cols)  | 0.021860| 0.0223050| 0.0235859| 0.022756| 0.0232180| 0.060290|   100|
|colCounts(X[rows,cols]) | 0.036958| 0.0376575| 0.0387087| 0.038186| 0.0388825| 0.047869|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.095849| 1.093597| 1.132627| 1.096041| 1.104488| 2.101722|   100|
|colCounts(X[rows,cols]) | 1.852717| 1.846318| 1.858839| 1.839225| 1.849654| 1.668723|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.024049| 0.0243060| 0.0245768| 0.0245140| 0.0246290| 0.029281|   100|
|rowCounts(X,cols,rows)  | 0.027393| 0.0277365| 0.0280012| 0.0279175| 0.0280615| 0.033752|   100|
|rowCounts(X[cols,rows]) | 0.040993| 0.0415400| 0.0423866| 0.0418110| 0.0420930| 0.082958|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.139049| 1.141138| 1.139336| 1.138839| 1.139368| 1.152693|   100|
|rowCounts(X[cols,rows]) | 1.704562| 1.709043| 1.724659| 1.705597| 1.709083| 2.833168|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x100,benchmark.png)
![](figures/rowCounts_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|     mean| median|      uq|    max| neval|
|:-------------|------:|------:|--------:|------:|-------:|------:|-----:|
|colCounts_X_S | 19.948| 20.396| 20.82410| 20.762| 21.0215| 28.686|   100|
|rowCounts_X_S | 24.049| 24.306| 24.57679| 24.514| 24.6290| 29.281|   100|


|expr          |      min|       lq|     mean|   median|      uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|   100|
|rowCounts_X_S | 1.205585| 1.191704| 1.180209| 1.180715| 1.17161| 1.020742|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.019243| 0.0194760| 0.0196175| 0.0195850| 0.0197335| 0.021462|   100|
|colCounts(X,rows,cols)  | 0.021984| 0.0223035| 0.0225733| 0.0224330| 0.0226105| 0.029518|   100|
|colCounts(X[rows,cols]) | 0.039421| 0.0398705| 0.0405546| 0.0400435| 0.0402505| 0.075938|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.142441| 1.145179| 1.150673| 1.145417| 1.145793| 1.375361|   100|
|colCounts(X[rows,cols]) | 2.048589| 2.047161| 2.067266| 2.044601| 2.039704| 3.538254|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.024944| 0.0252295| 0.0256739| 0.0253700| 0.0255550| 0.052544|   100|
|rowCounts(X,cols,rows)  | 0.029005| 0.0294195| 0.0299558| 0.0295335| 0.0296775| 0.050727|   100|
|rowCounts(X[cols,rows]) | 0.044428| 0.0452465| 0.0457847| 0.0456940| 0.0460580| 0.055361|   100|


|expr                    |      min|       lq|     mean|   median|       uq|       max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|   100|
|rowCounts(X,cols,rows)  | 1.162805| 1.166075| 1.166780| 1.164111| 1.161319| 0.9654195|   100|
|rowCounts(X[cols,rows]) | 1.781110| 1.793397| 1.783318| 1.801104| 1.802309| 1.0536122|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x10 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x10,benchmark.png)
![](figures/rowCounts_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean| median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|------:|-------:|------:|-----:|
|colCounts_X_S | 19.243| 19.4760| 19.61751| 19.585| 19.7335| 21.462|   100|
|rowCounts_X_S | 24.944| 25.2295| 25.67390| 25.370| 25.5550| 52.544|   100|


|expr          |      min|       lq|     mean|   median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.296264| 1.295415| 1.308724| 1.295379| 1.295006| 2.448234|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.021300| 0.0218265| 0.0236859| 0.0220365| 0.0242695| 0.042969|   100|
|colCounts(X,rows,cols)  | 0.024016| 0.0244060| 0.0266239| 0.0246505| 0.0271105| 0.052060|   100|
|colCounts(X[rows,cols]) | 0.040878| 0.0418165| 0.0455568| 0.0422810| 0.0466465| 0.081787|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.127512| 1.118182| 1.124041| 1.118621| 1.117061| 1.211571|   100|
|colCounts(X[rows,cols]) | 1.919155| 1.915859| 1.923372| 1.918680| 1.922022| 1.903396|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|   median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.023728| 0.0240580| 0.0244583| 0.024220| 0.0243855| 0.034104|   100|
|rowCounts(X,cols,rows)  | 0.027781| 0.0281945| 0.0285754| 0.028367| 0.0285445| 0.037429|   100|
|rowCounts(X[cols,rows]) | 0.043809| 0.0443705| 0.0449939| 0.044591| 0.0447910| 0.082549|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.170811| 1.171939| 1.168332| 1.171222| 1.170552| 1.097496|   100|
|rowCounts(X[cols,rows]) | 1.846300| 1.844314| 1.839614| 1.841082| 1.836788| 2.420508|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+10x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x1000,benchmark.png)
![](figures/rowCounts_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean|  median|      uq|    max| neval|
|:-------------|------:|-------:|--------:|-------:|-------:|------:|-----:|
|colCounts_X_S | 21.300| 21.8265| 23.68588| 22.0365| 24.2695| 42.969|   100|
|rowCounts_X_S | 23.728| 24.0580| 24.45832| 24.2200| 24.3855| 34.104|   100|


|expr          |      min|       lq|     mean|   median|      uq|       max| neval|
|:-------------|--------:|--------:|--------:|--------:|-------:|---------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|   100|
|rowCounts_X_S | 1.113991| 1.102238| 1.032612| 1.099086| 1.00478| 0.7936885|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.149847| 0.1503175| 0.1513094| 0.1505885| 0.1508785| 0.168956|   100|
|colCounts(X,rows,cols)  | 0.167190| 0.1676380| 0.1698577| 0.1678220| 0.1680230| 0.313457|   100|
|colCounts(X[rows,cols]) | 0.333709| 0.3370170| 0.4037717| 0.3381380| 0.3400640| 1.154603|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.115738| 1.115226| 1.122585| 1.114441| 1.113631| 1.855258|   100|
|colCounts(X[rows,cols]) | 2.226998| 2.242034| 2.668517| 2.245444| 2.253893| 6.833750|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.185788| 0.1863875| 0.1932179| 0.1904960| 0.2029760| 0.217626|   100|
|rowCounts(X,cols,rows)  | 0.214766| 0.2154805| 0.2256725| 0.2213330| 0.2351340| 0.251605|   100|
|rowCounts(X[cols,rows]) | 0.366124| 0.3758660| 0.4531384| 0.3865795| 0.4203875| 1.268562|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.155973| 1.156089| 1.167969| 1.161877| 1.158432| 1.156135|   100|
|rowCounts(X[cols,rows]) | 1.970655| 2.016584| 2.345220| 2.029331| 2.071119| 5.829092|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+100x1000 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x1000,benchmark.png)
![](figures/rowCounts_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|       uq|     max| neval|
|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 149.847| 150.3175| 151.3094| 150.5885| 150.8785| 168.956|   100|
|rowCounts_X_S | 185.788| 186.3875| 193.2179| 190.4960| 202.9760| 217.626|   100|


|expr          |      min|       lq|     mean|  median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.239851| 1.239959| 1.276972| 1.26501| 1.345294| 1.288063|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(dim(X)[1], size = dim(X)[1] * 0.7)
> cols <- sample.int(dim(X)[2], size = dim(X)[2] * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X,rows,cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows,cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X,cols,rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols,rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|colCounts_X_S           | 0.144734| 0.1451300| 0.1467412| 0.1453475| 0.1455785| 0.172569|   100|
|colCounts(X,rows,cols)  | 0.162815| 0.1631435| 0.1680144| 0.1633400| 0.1643120| 0.245317|   100|
|colCounts(X[rows,cols]) | 0.333318| 0.3344950| 0.3805640| 0.3351110| 0.3388570| 1.155639|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|colCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|colCounts(X,rows,cols)  | 1.124926| 1.124120| 1.144971| 1.123789| 1.128683| 1.421559|   100|
|colCounts(X[rows,cols]) | 2.302970| 2.304796| 2.593437| 2.305585| 2.327658| 6.696678|   100|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                    |      min|        lq|      mean|    median|        uq|      max| neval|
|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|-----:|
|rowCounts_X_S           | 0.190187| 0.1906360| 0.1914955| 0.1908050| 0.1910710| 0.204745|   100|
|rowCounts(X,cols,rows)  | 0.218614| 0.2189560| 0.2216239| 0.2191460| 0.2193835| 0.394768|   100|
|rowCounts(X[cols,rows]) | 0.376392| 0.3780805| 0.4280096| 0.3793085| 0.3807045| 1.188211|   100|


|expr                    |      min|       lq|     mean|   median|       uq|      max| neval|
|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|-----:|
|rowCounts_X_S           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   100|
|rowCounts(X,cols,rows)  | 1.149469| 1.148555| 1.157332| 1.148534| 1.148178| 1.928096|   100|
|rowCounts(X[cols,rows]) | 1.979063| 1.983259| 2.235090| 1.987938| 1.992477| 5.803370|   100|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X,rows,cols)() and colCounts(X[rows,cols])() on double+1000x100 data  as well as rowCounts_X_S(), rowCounts(X,cols,rows)() and rowCounts(X[cols,rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x100,benchmark.png)
![](figures/rowCounts_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|   median|       uq|     max| neval|
|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|-----:|
|colCounts_X_S | 144.734| 145.130| 146.7412| 145.3475| 145.5785| 172.569|   100|
|rowCounts_X_S | 190.187| 190.636| 191.4955| 190.8050| 191.0710| 204.745|   100|


|expr          |      min|       lq|     mean|  median|       uq|      max| neval|
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|-----:|
|colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|   100|
|rowCounts_X_S | 1.314045| 1.313553| 1.304988| 1.31275| 1.312495| 1.186453|   100|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x100,benchmark.png)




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
Total processing time was 15.33 secs.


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
Copyright Dongcan Jiang. Last updated on 2015-04-20 17:15:12 (+0000 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABHVBMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEgIN8kJNslJdomJtkoKNc+PsE/P8BAQL9BQb5tbZJvb5BwcI9yco1zc4yVlWqWlmmYmGeZmWaammXm5hnn5xjo6Bfq6hX29gn39wj4+Af//wDuRpPZAAAAX3RSTlMAAQIDCAoLDA0ODyMkJSYnPT4/QEFdX2JjZmdoamtsbnBxcqiqrq+xsrO0tbq8vcvMzc7h4uXn6Ovs+Pn6+////////////////////////////////////////////yKADR0AAAEeSURBVDiNvZNXV8JAEIUXCAEVK/aOXQQ7okQvSFPECvbg/v+f4eScELITiE94n7Jzv5xJZu4K8c/SYuNjQ1ovd3AtbYBkpBMDXezQ6gUcna8EuR9NWkahUqtV8tbTdoT5x1QsNT8l6aNRpMOhQgR3qPTSkrbMJzpuurssUuFVutSgwlzH18/ofanoEciEHWAJKP+ogFkCFhxgH3iXTE0g1fYjV7j+5sBXAZftHqPALfelrALDNhAH6l7gDpiwgUng3gvUgbhvixtgxAbCxh8fKVLAm99vWpMut1TfLLoHpWeBZxV4UEYtlrsta961zdCud91bSqiiRzwwByxS+oYauXVdMAWmTzuhPZkKcJ+kze7lLDeXnOl5NfwvTr/0C8BllPKPvS4yAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



