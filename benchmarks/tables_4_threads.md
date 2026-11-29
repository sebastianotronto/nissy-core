<!-- The following details block can be found in benchmarks/tables_4_threads.md -->
<details><summary>Results: Single solution, 4 threads</summary>

Time per cube (in seconds, lower is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|egg h11   |58.0 GiB|    0.00|    0.02|    0.06|    0.55|     0.03|
|H48 h11   |56.5 GiB|    0.03|    0.12|    0.48|    3.15|     4.15|
|egg h10   |29.0 GiB|    0.00|    0.02|    0.12|    1.02|     0.09|
|H48 h10   |28.3 GiB|    0.04|    0.17|    0.89|    6.14|     9.81|
|egg h9    |14.5 GiB|    0.01|    0.05|    0.23|        |         |
|H48 h9    |14.1 GiB|    0.07|    0.39|    1.71|   12.55|    18.81|
|egg h8    | 7.2 GiB|    0.02|    0.09|    0.43|        |         |
|H48 h8    | 7.1 GiB|    0.13|    0.90|    3.72|        |         |
|egg h7    | 3.6 GiB|    0.03|    0.19|    1.09|        |         |
|H48 h7    | 3.5 GiB|    0.17|    1.28|    6.13|        |         |
|egg h6    | 1.8 GiB|    0.05|    0.36|    2.01|        |         |
|H48 h6    | 1.8 GiB|    0.34|    2.48|   12.25|        |         |

Speed-up factor (higher is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|egg h11   |58.0 GiB|    3.47|    3.78|    3.90|    3.88|     5.40|
|H48 h11   |56.5 GiB|    2.44|    3.40|    3.72|    3.79|     3.69|
|egg h10   |29.0 GiB|    3.68|    4.04|    3.78|    3.90|     2.72|
|H48 h10   |28.3 GiB|    2.80|    4.00|    3.72|    4.05|     3.89|
|egg h9    |14.5 GiB|    3.78|    3.95|    3.75|        |         |
|H48 h9    |14.1 GiB|    3.17|    3.70|    3.82|        |         |
|egg h8    | 7.2 GiB|    3.66|    3.97|    3.78|        |         |
|H48 h8    | 7.1 GiB|    3.52|    3.80|    3.83|        |         |
|egg h7    | 3.6 GiB|    3.78|    3.86|    3.68|        |         |
|H48 h7    | 3.5 GiB|    3.61|    3.82|    3.82|        |         |
|egg h6    | 1.8 GiB|    3.83|    3.92|    3.82|        |         |
|H48 h6    | 1.8 GiB|    3.74|    3.82|    3.82|        |         |

<img src="img/H48_4_threads_speedup_factor.png">
<img src="img/egg_4_threads_speedup_factor.png">

</details>
