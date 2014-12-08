Plot to a png file using `gnuplot`. Display using `gfx.js`

```lua
require 'image'
require 'gnuplot'
sys = require 'sys'
gfx = require 'gfx.js'

gnuplot.setterm('png')
gnuplot.pngfigure("test.png")
x=torch.linspace(-2*math.pi,2*math.pi)
gnuplot.plot(torch.sin(x))
gnuplot.plotflush()
sys.ls()
imTest = image.load('test.png')
gfx.image(imTest)
```

```lua
require 'image'
require 'gnuplot'
sys = require 'sys'
gfx = require 'gfx.js'

gnuplot.setterm('png')
gnuplot.pngfigure("tt.png")

fpTest = io.open('test.log')
datTest = {}
if fpTest then
    for line in fpTest:lines() do
        table.insert(datTest, tonumber(line))
    end
end
dttTest = torch.Tensor(datTest)

fpTrain = io.open('train.log')
datTrain = {}
if fpTrain then
    for line in fpTrain:lines() do
        table.insert(datTrain, tonumber(line))
    end
end
dttTrain = torch.Tensor(datTrain)

gnuplot.axis({0, 200, 70, 100})
gnuplot.plot({dttTest, '.'}, {dttTrain, '.'})
gnuplot.plotflush()
gnuplot.closeall()
sys.ls()
imTest = image.load('tt.png')
gfx.image(imTest)

```