# Torch Package #

Example:
```lua
> t2 = torch.range(1,9):resize(3,3)
> t2
 1  2  3
 4  5  6
 7  8  9
[torch.DoubleTensor of dimension 3x3]

> t2:__    -- <TAB> <TAB>
__add         __div         __gc          __len         __mul         __pow         __tostring__  
__add__       __div__       __index       __len__       __mul__       __sub         __unm         
__call        __eq          __index__     __lt          __newindex    __sub__       __unm__       
__concat      __factory     __le          __mod         __newindex__  __tostring    

> t3 = torch.Tensor({{1,-1,2},{2,0,0},{0,1,-1}})
> t3
 1 -1  2
 2  0  0
 0  1 -1
[torch.DoubleTensor of dimension 3x3]

> t2 - t3
  0   3   1
  2   5   6
  7   7  10
[torch.DoubleTensor of dimension 3x3]

> t3:repeatTensor(2,1,1)
(1,.,.) = 
  1 -1  2
  2  0  0
  0  1 -1

(2,.,.) = 
  1 -1  2
  2  0  0
  0  1 -1
[torch.DoubleTensor of dimension 2x3x3]

> t3m = torch.mean(t3,1) -- Compute column-wise mean of elements
> t3m
 1.0000  0.0000  0.3333
[torch.DoubleTensor of dimension 1x3]


> t3m:repeatTensor(3,1)
 1.0000  0.0000  0.3333
 1.0000  0.0000  0.3333
 1.0000  0.0000  0.3333
[torch.DoubleTensor of dimension 3x3]

> t3mavg = t3 - t3m:repeatTensor(3,1)
> t3mavg
 0.0000 -1.0000  1.6667
 1.0000  0.0000 -0.3333
-1.0000  1.0000 -1.3333
[torch.DoubleTensor of dimension 3x3]

> t3std = torch.std(t3mavg, 1, true) -- Column-wise standard deviation
> t3std
 0.8165  0.8165  1.2472
[torch.DoubleTensor of dimension 1x3]

> torch.std(t3, 1, true)   -- Same as std() on t3 minus average vector. (As it should be).
 0.8165  0.8165  1.2472
[torch.DoubleTensor of dimension 1x3]

> t3norm = torch.cdiv(t3mavg, t3std:repeatTensor(3,1)) -- Element-wise division by column-wise std-dev
> t3norm
 0.0000 -1.2247  1.3363
 1.2247  0.0000 -0.2673
-1.2247  1.2247 -1.0690
[torch.DoubleTensor of dimension 3x3]

> t3norm:mean(1) -- Compute mean along dimension 1. I.e. column-wise
0 0 0
[torch.DoubleTensor of dimension 1x3]

> t3norm:std(1, true) -- Compute atandard deviation along dimension 1. I.e. column-wise
 1.0000  1.0000  1.0000
[torch.DoubleTensor of dimension 1x3]
```

<a name="torch.cumsum"/>
### [Tensor] cumsum(tensor) ###

Example:
```lua
```

<a name="torch.mean"/>
### [] mean() ###

Example:
```lua
```

<a name="torch.norm"/>
### [] norm() ###

Example:
```lua
```

<a name="torch.std"/>
### [] std() ###

Example:
```lua
```

<a name="torch.cdiv"/>
### [] cdiv() ###

Example:
```lua
```

<a name="torch.repeatTensor"/>
### [] repeatTensor() ###

Example:
```lua
```

<a name="torch.renorm"/>
### [] renorm() ###

Example:
```lua
```

<a name="torch.range"/>
### [] range() ###

Example:
```lua
> t2 = torch.range(1,9):resize(3,3)
> t2
 1  2  3
 4  5  6
 7  8  9
[torch.DoubleTensor of dimension 3x3]
```

<a name="torch.resize"/>
### [] resize() ###

Example:
```lua
> t2 = torch.range(1,9):resize(3,3)
> t2
 1  2  3
 4  5  6
 7  8  9
[torch.DoubleTensor of dimension 3x3]
```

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
