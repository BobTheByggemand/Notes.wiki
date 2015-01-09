### Test runs ###

**Remember to use ``export OMP_NUM_THREADS=1``**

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
