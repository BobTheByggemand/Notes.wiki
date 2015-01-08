## Very important ##
**Remember to use ``export OMP_NUM_THREADS=1``**

### Start/stop gfx server from linux command line ###

```
$ th -lgfx.start
[gfx.js] server started on port 8000, graphics will be rendered into http://localhost:8000
$ th -lgfx.stop
[gfx.js] server stopped on port 8000
```

### Start/stop gfx server from LuaJIT prompt ##

```lua
th> gfx = require 'gfx.js'
th> gfx.listservers()
[gfx.js] no server running
{}
th> gfx.startserver()
[gfx.js] server started on port 8000, graphics will be rendered into http://localhost:8000
th> gfx.listservers()
[gfx.js] found 1 server(s): 
+ server running on port 8000, with pid = 7088
{
  1 : 
    {
      port : "8000"
      pid : "7088"
    }
}
```

### startup.lua ###

Use with ``th -i startup.lua``

```lua
gfx = require 'gfx.js'
gfx.startserver()
dofile 'setUtils.lua'
dofile 'plot.lua'
```

### setUtils.lua ###

(need to change the name...)

```lua
function setIsMember(tbl, elem)
  for _,v in pairs(tbl) do
    if v == elem then return true end
  end
  return false
end

function setSimplify(tbl)
  local values = {}
  for _,v in pairs(tbl) do values[v] = true end
  local ntbl = {}
  for k,_ in pairs(values) do
    table.insert(ntbl, k)
  end
  return ntbl
end

function setUnion(tbl1, tbl2)
  local values = {}
  for _,v in ipairs(tbl1) do values[v] = true end
  for _,v in ipairs(tbl2) do values[v] = true end
  local tbl = {}
  for k,_ in pairs(values) do
    table.insert(tbl, k)
  end
  return tbl
end

function setUnionS(tbl1, tbl2)
  local tbl = setUnion(tbl1, tbl2)
  table.sort(tbl)
  return tbl
end

function setIntersect(tbl1, tbl2)
  local values1 = {} -- Values in tbl1 as keys (duplicates removed)
  for _,v in pairs(tbl1) do values1[v] = true end
  local values2 = {} -- Values in both tbl1 and tbl2 as keys (duplicates removed)
  for _,v in pairs(tbl2) do
    if values1[v] then values2[v] = true end
  end
  local tbl = {} -- Keys back to balues
  for k,_ in pairs(values2) do
    table.insert(tbl, k)
  end
  return tbl
end

function setIntersectS(tbl1, tbl2)
  local tbl = setIntersect(tbl1, tbl2)
  table.sort(tbl)
  return tbl
end

function setDiff(tbl1, tbl2) -- Return set of what is in tbl1 but NOT in tbl2
  local values2 = {} -- Values in tbl2 as keys (duplicates removed)
  for _,v in pairs(tbl2) do values2[v] = true end
  local values1 = {} -- Values in tbl1 that are not in tbl2 as keys (duplicates removed)
  for _,v in pairs(tbl1) do
    if not values2[v] then values1[v] = true end
  end
  local tbl = {} -- Keys back to balues
  for k,_ in pairs(values1) do
    table.insert(tbl, k)
  end
  return tbl
end

function setDiffS(tbl1, tbl2) -- Return sorted set of what is in tbl1 but NOT in tbl2
  local tbl = setDiff(tbl1, tbl2)
  table.sort(tbl)
  return tbl
end

function listLocals()
  local stuff = { "_G", "_LAST", "_RESULTS", "_VERSION", "_preloaded_", "_protect_", "arg", "assert", "bit", "browse", "collectgarbage", "coroutine", "debug", "dofile", "dok", "error", "gcinfo", "getfenv", "getmetatable", "gfx", "help", "image", "import", "include", "io", "ipairs", "jit", "lfs", "listLocals", "load", "loadfile", "loadstring", "math", "module", "monitor_G", "newproxy", "next", "os", "package", "pairs", "paths", "pcall", "print", "print_new", "print_old", "rawequal", "rawget", "rawlen", "rawset", "repl_linenoise", "repl_readline", "require", "select", "setDiff", "setDiffS", "setIntersect", "setIntersectS", "setIsMember", "setSimplify", "setUnion", "setUnionS", "setfenv", "setmetatable", "setprintlevel", "smooth", "string", "stringx", "sys", "table", "text", "tonumber", "torch", "tostring", "type", "unpack", "utils", "who", "xerror", "xlua", "xpcall", "xprint", "xrequire" }
  
  local currentStuff = {}
  for k,_ in pairs(_G) do table.insert(currentStuff,k) end
  return setDiffS(currentStuff, stuff)
end

function smooth(tbl, width)
  if not torch.isTensor(tbl) then print('Can only smooth tensors') return end
  if type(width) ~= 'number' then print('Must supply an integer smoothing size') return end
  local width = tonumber(width)
  if math.floor(width) ~= width then print('Smoothing size must be an integer') return end
  if width <= 1 then print('Smoothing size must at least 2') return end
  
  local siz = tbl:size()[1]
  
  local tblOnes = torch.ones(siz)
  local tblDiv = torch.cat(tblOnes, torch.zeros(width - 1))
  tblDiv:add(torch.cat(torch.zeros(width - 1), tblOnes))
  for i = 1,width-2 do
    tblDiv:add(torch.cat(torch.cat(torch.zeros(i), tblOnes), torch.zeros(width - i - 1)))
  end
  tblDiv = tblDiv[{ {1,siz} }]
  
  local tblSum = torch.cat(tbl, torch.zeros(width - 1))
  tblSum:add(torch.cat(torch.zeros(width - 1), tbl))
  for i = 1,width-2 do
    tblSum:add(torch.cat(torch.cat(torch.zeros(i), tbl), torch.zeros(width - i - 1)))
  end
  return tblSum[{ {1,siz} }]:cdiv(tblDiv)
end
```

### plot.lua ###

```lua
--[[
diffTest = { 0 }
for i = 2,#datTest do
  table.insert(diffTest, datTest[i] - datTest[i-1])
end
diffTTest = torch.Tensor(diffTest)
gnuplot.axis({0, 200, -1, 1})
gnuplot.plot({diffTTest, '-'}, {0, '-'})
--]]
require 'gnuplot'


function fall(tbl)
  if not torch.isTensor(tbl) then print('This function only works on tensors') return end
    
  local sz = tbl:size()[1]
  if sz < 2 then print('Tensor must have at least two elements') return end
  
  for i = 2,sz do
    if tbl[i] < tbl[i-1] then
      print('Value at ', i, ' is lower than value at ', i-1)
      print('Value at ', i, ' is ', tbl[i])
      print('Value at ', i-1, ' is ', tbl[i-1])
      break
    end
  end
  
  maxV = tbl[1]
  maxI = 1
  for i = 2,sz do
    if tbl[i] > maxV then
      maxV = tbl[i]
      maxI = i
    end
  end

  print('Max value ' .. maxV .. ' first seen at index ' .. maxI)
end

function plot(sResName)
  if type(sResName) ~= 'string' then  print('Must supply name of result to plot') return end
  local resDir = '/home/robert/torch-tutorials/2_supervised/results-' .. sResName .. '/'
  print('Plotting test results from directory \"' .. resDir .. '\"')
--  local resDir = '/home/robert/torch-tutorials/2_supervised/results-BS10/'
  
  sFileName = resDir .. 'test.log'
  fpTest = io.open(sFileName)
  if not fpTest then print('Unable to open file \"' .. sFileName .. '\"') return end
  
  datTest = {}
  for line in fpTest:lines() do
    table.insert(datTest, tonumber(line))
  end
  dttTest = torch.Tensor(datTest)
  
  --[[
  fpTrain = io.open(resDir .. 'train.log')
  datTrain = {}
  if fpTrain then
    for line in fpTrain:lines() do
      table.insert(datTrain, tonumber(line))
    end
  end
  dttTrain = torch.Tensor(datTrain)
  --]]
  
  dttTestSmooth08 = smooth(dttTest,  8)
  dttTestSmooth16 = smooth(dttTest, 16)
  dttTestSmooth24 = smooth(dttTest, 24)
  dttTestSmooth32 = smooth(dttTest, 32)
  gnuplot.axis({0, 200, 84, 88})
  gnuplot.plot({'1', dttTest, '-'}, {'8', dttTestSmooth08, '-'}, {'16', dttTestSmooth16, '-'}, {'24', dttTestSmooth24, '-'}, {'32', dttTestSmooth32, '-'})
  
  gnuplot.raw('set title "' .. sResName .. '" offset 30,-20')
  gnuplot.plotflush()
  gnuplot.closeall()
  
  print('No smooth')
  fall(dttTest)
  print('Smooth 8')
  fall(dttTestSmooth08)
  print('Smooth 16')
  fall(dttTestSmooth16)
  print('Smooth 24')
  fall(dttTestSmooth24)
  print('Smooth 32')
  fall(dttTestSmooth32)
end
```

```lua
```