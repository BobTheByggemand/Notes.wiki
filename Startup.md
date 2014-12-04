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