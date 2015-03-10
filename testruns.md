### Test runs ###

**Remember to use ``export OMP_NUM_THREADS=1``**

Gender 64x64

``th doall.lua -data gender -type cuda -save results-G-J05-E20-F50-BS03 -batchSize 3``

``th doall.lua -data gender -type cuda -dataDir G-J00-E20-F50 -batchSize 1``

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
