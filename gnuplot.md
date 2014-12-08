Plot to a png file using `gnuplot`. Display using `gfx.js`

```lua
require 'image'
require 'gnuplot'
require 'sys'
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