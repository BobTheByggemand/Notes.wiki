### Test runs ###

**Remember to use ``export OMP_NUM_THREADS=1``**

Gender 64x64

``th doall.lua -data gender -type cuda -save results-G-J05-E20-F50-BS03 -batchSize 3``

``th doall.lua -data gender -type cuda -dataDir G-J05-E20-F50 -batchSize 5``

| Jit | IOD | FR | BS | Max     | Epochs | Time to max     |
|----:|----:|---:|---:|--------:|-------:|----------------:|
|   0 |  20 | 40 |  5 | 87.010% |     31 | 11 mins 15 secs |
|   0 |  20 | 50 |  5 | 87.140% |     43 | 15 mins 36 secs |
|   0 |  30 | 40 |  5 | 86.854% |     39 | 14 mins 05 secs |
|   0 |  30 | 40 | 10 | 86.672% |     68 | 24 mins 24 secs |
|   0 |  30 | 40 | 15 | 86.646% |    122 | 43 mins 44 secs |
|   0 |  30 | 50 |  5 | 86.542% |     35 | 12 mins 39 secs |
|   2 |  20 | 50 |  1 | 88.177% |     10 | 07 mins 56 secs |
|   2 |  20 | 50 |  5 | 88.531% |     31 | 22 mins 32 secs |
|   2 |  20 | 50 | 10 | 88.340% |     36 | 26 mins 02 secs |
|   5 |  20 | 50 |  3 | 88.680% |     13 | 24 mins 34 secs |
|   5 |  20 | 50 |  5 | **88.784%** |     13 | 23 mins 36 secs |
|   5 |  20 | 50 |  7 | 88.587% |     14 | 25 mins 55 secs |
|   5 |  20 | 50 | 10 | 88.631% |     30 | 54 mins 20 secs |
|  10 |  20 | 50 |  1 | 87.589% |      3 | 11 mins 31 secs |
|  10 |  20 | 50 |  5 | 87.893% |      7 | 25 mins 20 secs |
|  10 |  20 | 50 | 10 | 88.085% |      9 | 32 mins 37 secs |
|  10 |  20 | 50 | 25 | 87.961% |     37 | 2 hours 13 mins 15 secs |

Raw (stopped after 30 mins):

| Jit                        | Max     | Epochs | Time to max     |
|----------------------------|--------:|-------:|----------------:|
| results-G-J00-E15-F50-BS01 | **94.267%** |     58 | 27 mins 11 secs |
| results-G-J00-E15-F50-BS03 | 93.936% |     62 | 27 mins 14 secs |
| results-G-J00-E15-F50-BS05 | 93.881% |     57 | 24 mins 36 secs |
| results-G-J00-E15-F50-BS07 | 93.743% |     69 | 29 mins 33 secs |
| results-G-J00-E15-F50-BS09 | 93.743% |     69 | 29 mins 47 secs |
| results-G-J05-E15-F50-BS01 | **94.311%** |      6 | 14 mins 1 secs |
| results-G-J05-E15-F50-BS03 | 93.622% |     12 | 26 mins 17 secs |
| results-G-J05-E15-F50-BS05 | 93.693% |     14 | 30 mins 23 secs |
| results-G-J05-E15-F50-BS07 | 93.567% |     14 | 29 mins 56 secs |
| results-G-J05-E15-F50-BS09 | 93.462% |     14 | 30 mins 8 secs |
| results-G-J05-E20-F50-BS01 | 93.842% |      5 | 11 mins 39 secs |
| results-G-J05-E20-F50-BS03 | 93.991% |     12 | 26 mins 20 secs |
| results-G-J05-E20-F50-BS05 | 93.787% |     14 | 30 mins 13 secs |
| results-G-J05-E20-F50-BS07 | 93.258% |     11 | 23 mins 31 secs |
| results-G-J05-E20-F50-BS09 | 93.153% |     13 | 27 mins 55 secs |


| Result | Command |
|--------|---------|
| results-BS01   | th -i doall.lua -threads 1 -save results-BS01   -size small -batchSize  1 |
| results-BS05   | th -i doall.lua -threads 1 -save results-BS05   -size small -batchSize  5 |
| results-BS10   | th -i doall.lua -threads 1 -save results-BS10   -size small -batchSize 10 |
| results-F-BS01 | th -i doall.lua -threads 1 -save results-F-BS01 -size full  -batchSize  1 |


| Result | Max | Epochs | Time to max | Time per Epoch |
|--------|-----|--------|-------------|----------------|
| results-BS01   | 87.6%   | 11 | 34 mins 59 secs         | 3 mins 12.5 secs |
| results-BS05   | 87.9%   | 50 | 2 hours 33 mins 46 secs | 3 mins  6.3 secs |
| results-BS10   | 87.75%  | 97 |                         |                  |
| results-F-BS01 | 92.302% |  5 |                         |                  |
