# nn Package #

[Official doc](https://github.com/torch/nn)

The function `nn.SpatialConvolutionMM()` does the same as `nn.SpatialConvolution()`. It is just faster. In the torch7 forum, smth chntla [says](https://groups.google.com/d/msg/torch7/VKU7FwvxVJQ/xfAx7rCutTsJ): "It is just a difference in implementation. MM constructs the Toeplitz matrix and does matrix multiplication." So the "MM" part probably means "Matrix Multiplication".