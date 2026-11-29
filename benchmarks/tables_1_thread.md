<!-- The following details block can be found in benchmarks/tables_1_thread.md -->
<details><summary>Results: Single solution, single thread</summary>

Time per cube (in seconds, lower is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|vcube 212 |58.2 GiB|    0.11|    0.75|    3.43|   27.28|    19.30|
|egg h11   |58.0 GiB|    0.01|    0.06|    0.24|    2.13|     0.14|
|H48 h11   |56.5 GiB|    0.08|    0.41|    1.80|   11.96|    15.28|
|vcube 404 |31.8 GiB|    0.23|    1.24|    6.10|   59.33|   268.26|
|egg h10   |29.0 GiB|    0.02|    0.10|    0.45|    3.96|     0.24|
|H48 h10   |28.3 GiB|    0.12|    0.69|    3.31|   24.85|    38.18|
|vcube 308 |21.2 GiB|    0.17|    1.02|    6.20|   58.70|   604.35|
|egg h9    |14.5 GiB|    0.03|    0.18|    0.87|        |         |
|H48 h9    |14.1 GiB|    0.22|    1.43|    6.53|        |         |
|vcube 208 | 7.3 GiB|    0.56|    4.36|   20.58|        |         |
|egg h8    | 7.2 GiB|    0.06|    0.36|    1.64|        |         |
|H48 h8    | 7.1 GiB|    0.46|    3.41|   14.23|        |         |
|egg h7    | 3.6 GiB|    0.10|    0.74|    4.00|        |         |
|H48 h7    | 3.5 GiB|    0.63|    4.87|   23.39|        |         |
|vcube 112 | 2.4 GiB|    0.96|    9.29|   40.52|        |         |
|egg h6    | 1.8 GiB|    0.18|    1.40|    7.69|        |         |
|H48 h6    | 1.8 GiB|    1.26|    9.47|   46.81|        |         |

Time per cube adjusted for table size (in seconds \* GiB, lower is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|vcube 212 |58.2 GiB|    6.43|   43.80|  199.38| 1587.43|  1122.73|
|egg h11   |58.0 GiB|    0.55|    3.30|   14.11|  123.79|     7.94|
|H48 h11   |56.5 GiB|    4.31|   23.34|  101.61|  675.65|   863.48|
|vcube 404 |31.8 GiB|    7.40|   39.47|  194.01| 1887.94|  8535.87|
|egg h10   |29.0 GiB|    0.49|    2.84|   12.91|  114.83|     6.92|
|H48 h10   |28.3 GiB|    3.50|   19.36|   93.65|  702.04|  1078.64|
|vcube 308 |21.2 GiB|    3.51|   21.71|  131.50| 1245.26| 12819.94|
|egg h9    |14.5 GiB|    0.46|    2.64|   12.61|        |         |
|H48 h9    |14.1 GiB|    3.10|   20.21|   92.31|        |         |
|vcube 208 | 7.3 GiB|    4.08|   31.74|  149.68|        |         |
|egg h8    | 7.2 GiB|    0.44|    2.62|   11.88|        |         |
|H48 h8    | 7.1 GiB|    3.22|   24.11|  100.55|        |         |
|egg h7    | 3.6 GiB|    0.36|    2.69|   14.48|        |         |
|H48 h7    | 3.5 GiB|    2.23|   17.22|   82.63|        |         |
|vcube 112 | 2.4 GiB|    2.33|   22.53|   98.23|        |         |
|egg h6    | 1.8 GiB|    0.33|    2.54|   13.94|        |         |
|H48 h6    | 1.8 GiB|    2.23|   16.75|   82.75|        |         |

<img src="img/17moves1thread.png">
<img src="img/18moves1thread.png">
<img src="img/19moves1thread.png">
<img src="img/20moves1thread.png">
</details>
