### Test runs ###

| Command | Max test result | Max at iteration |
|---------|-----------------|------------------|
| th -i doall.lua -size small -batchSize 10 -save results-BS10 | 87.75% | 97 |
| th -i doall.lua -size small -batchSize 1 -save results-BS01 | 87.6% | 11|
| th -i doall.lua -size full -batchSize 1 -save results-F-BS01 | 92.302% | 5|
