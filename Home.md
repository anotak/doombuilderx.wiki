Welcome to the Doom Builder X wiki!

The Lua plugin API is WIP, check the doomworld thread if you want a copy of the alpha version. Keep in mind that the API might change at this point.

# Lua Plugin API
Lua scripts are written in the Lua 5.2 language. so you may be interested in the [lua-users wiki](http://lua-users.org/) or the [lua reference manual](http://www.lua.org/manual/5.2/). technically, since the plugin is implemented with MoonSharp, there may be [some minor differences from standard Lua 5.2](http://www.moonsharp.org/moonluadifferences.html).

### classes:
[[Data|Lua:Data]] - texture-related stuff mainly

[[Linedef|Lua:Linedef]]

[[Line2D|Lua:Line2D]] - for dealing with just line segments, the geometric shape, not the linedefs on the map

[[Map|Lua:Map]]

[[MapFormat|Lua:MapFormat]] - retrieving stuff like map format limits

[[Pen|Lua:Pen]] - for drawing new linedefs/sectors/vertices on the map, using all the fancy geometry merging/stitching stuff doom builder provides.

[[Sector|Lua:Sector]]

[[Sidedef|Lua:Sidedef]]

[[Thing|Lua:Thing]]

[[UI|Lua:UI]] - for logging, for example

[[Vector2D|Lua:Vector2D]]

[[Vector3D|Lua:Vector3D]]

[[Vertex|Lua:Vertex]]