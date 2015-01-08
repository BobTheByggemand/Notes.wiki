### Test runs ###

**Remember to use ``export OMP_NUM_THREADS=1``**

| Command | Max test result | Max at iteration |
|---------|-----------------|------------------|
| th -i doall.lua -threads 1 -save results-BS10   -size small -batchSize 10 | 87.75%  | 97 |
| th -i doall.lua -threads 1 -save results-BS01   -size small -batchSize  1 | 87.6%   | 11 |
| th -i doall.lua -threads 1 -save results-F-BS01 -size full  -batchSize  1 | 92.302% |  5 |
| th -i doall.lua -threads 1 -save results-BS05   -size small -batchSize  5 |          |    |