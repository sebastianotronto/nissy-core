<!-- The following details block can be found in benchmarks/tables_16_threads.md -->
<details><summary>Results: Single solution, 16 threads</summary>

Time per cube (in seconds, lower is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|egg h11   |58.0 GiB|    0.00|    0.01|    0.03|    0.26|     0.02|
|H48 h11   |56.5 GiB|    0.02|    0.05|    0.19|    1.13|     1.87|
|egg h10   |29.0 GiB|    0.00|    0.01|    0.06|    0.48|     0.05|
|H48 h10   |28.3 GiB|    0.02|    0.07|    0.33|    2.21|     4.17|
|egg h9    |14.5 GiB|    0.00|    0.02|    0.11|        |         |
|H48 h9    |14.1 GiB|    0.03|    0.14|    0.63|    4.39|     8.01|
|egg h8    | 7.2 GiB|    0.01|    0.04|    0.20|        |         |
|H48 h8    | 7.1 GiB|    0.06|    0.29|    1.36|        |         |
|egg h7    | 3.6 GiB|    0.01|    0.09|    0.52|        |         |
|H48 h7    | 3.5 GiB|    0.07|    0.40|    2.18|        |         |
|egg h6    | 1.8 GiB|    0.02|    0.16|    0.94|        |         |
|H48 h6    | 1.8 GiB|    0.13|    0.76|    4.33|        |         |

Speed-up factor (higher is better).

|Solver|Size|17 moves|18 moves|19 moves|20 moves|Superflip|
|:-----|:---|-------:|-------:|-------:|-------:|--------:|
|egg h11   |58.0 GiB|    6.70|    7.77|    8.08|    8.10|     9.07|
|H48 h11   |56.5 GiB|    3.72|    7.58|    9.52|   10.55|     8.19|
|egg h10   |29.0 GiB|    7.33|    8.53|    8.04|    8.27|     5.14|
|H48 h10   |28.3 GiB|    5.01|    9.25|   10.09|   11.22|     9.15|
|egg h9    |14.5 GiB|    7.65|    8.33|    7.96|        |         |
|H48 h9    |14.1 GiB|    6.48|   10.56|   10.37|        |         |
|egg h8    | 7.2 GiB|    7.78|    8.48|    8.04|        |         |
|H48 h8    | 7.1 GiB|    8.02|   11.69|   10.49|        |         |
|egg h7    | 3.6 GiB|    7.90|    8.22|    7.70|        |         |
|H48 h7    | 3.5 GiB|    8.78|   12.24|   10.73|        |         |
|egg h6    | 1.8 GiB|    8.16|    8.55|    8.21|        |         |
|H48 h6    | 1.8 GiB|    9.75|   12.48|   10.80|        |         |

<img src="img/H48_16_threads_speedup_factor.png">
<img src="img/egg_16_threads_speedup_factor.png">

</details>
