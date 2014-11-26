# Torch Package #

<a name="torch.cumsum"/>
### [Tensor] cumsum(tensor) ###

See also [sum()](#torch.sum).

<a name="torch.sum"/>
### [number] sum(tensor) ###

Returns the sum of all the elements of `tensor` as a single number.

Example:
```lua
> t1 = torch.range(1,18):resize(2,3,3)
> print(t1)
(1,.,.) = 
   1   2   3
   4   5   6
   7   8   9

(2,.,.) = 
  10  11  12
  13  14  15
  16  17  18
[torch.DoubleTensor of dimension 2x3x3]

> t2 = torch.sum(t1)
> print(t2)
171
```

See also [cumsum()](#torch.cumsum).

<a name="torch.sum"/>
### [Tensor] sum(tensor, dim) ###

Returns the sum of the elements of `tensor` over the dimension `dim` as a Tensor of the same _dimension_ as the input `tensor` - with the summation dimension reduced to size 1.

Example:
```lua
> t1 = torch.range(1,50):resize(2,5,5)
> print(t1)
(1,.,.) = 
   1   2   3   4   5
   6   7   8   9  10
  11  12  13  14  15
  16  17  18  19  20
  21  22  23  24  25

(2,.,.) = 
  26  27  28  29  30
  31  32  33  34  35
  36  37  38  39  40
  41  42  43  44  45
  46  47  48  49  50
[torch.DoubleTensor of dimension 2x5x5]

> t2 = torch.sum(t1, 1) -- Sum over first dimension.
> print(t2)             -- Result has first dimension reduced to size 1
(1,.,.) = 
  27  29  31  33  35
  37  39  41  43  45
  47  49  51  53  55
  57  59  61  63  65
  67  69  71  73  75
[torch.DoubleTensor of dimension 1x5x5]

> t3 = torch.sum(t1, 2) -- Sum over second dimension.
> print(t3)             -- Result has second dimension reduced to size 1
(1,.,.) = 
   55   60   65   70   75

(2,.,.) = 
  180  185  190  195  200
[torch.DoubleTensor of dimension 2x1x5]
```

See also [cumsum()](#torch.cumsum).
