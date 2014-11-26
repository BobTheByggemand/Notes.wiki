# Torch Package #

<a name="torch.cumsum"/>
### [Tensor] cumsum(tensor) ###

See also [sum()](#torch.sum).

<a name="torch.sum"/>
### [Tensor] sum(tensor [,dim]) ###

Returns the sum of the elements of `tensor` over the dimension `dim`. If the `dim` argument is omitted, the sum is over the first dimension. The result is a Tensor of the same dimension as the input Tensor - with the summation dimension reduced to size 1.

See also [cumsum()](#torch.cumsum).

Example:
```lua
> x = torch.Tensor(4,5):zero()
> print(x)

0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
[torch.DoubleTensor of dimension 4x5]

> return  x:size(2) -- gets the number of columns
5
```