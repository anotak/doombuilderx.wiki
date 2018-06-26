see [the doomwiki article on Sector](https://doomwiki.org/wiki/Sector)
# Properties
### selected
is the sector selected? true/false. changing this affects all the connected [[linedefs|Lua:Linedef]]/[[vertices|Lua:Vertex]]
### floorheight
### ceilheight
### floortex
the name of the flat used for the ceiling
### ceiltex
the name of the flat used for the floor
### effect
sector special effect
[the doomwiki article on sector types](https://doomwiki.org/wiki/Sector#Sector_types)
### tag
integer number, tag
[the doomwiki article on tags](https://doomwiki.org/wiki/Tag)
### brightness
integer. doom only accepts 0-255 but you can set this to other values
# Methods
### IsDisposed()
returns true if the sector has been deleted or disposed
### GetIndex()
### GetUDMFField(key)
### SetUDMFField(key,value)
### GetSidedefs()
gets a table of the [[sidedefs|Lua:Sidedef]]. if you are looking for [[linedefs|Lua:Linedef]], you have to go through the sidedefs.
### Intersect(point)
`point` must be a Vector2D
returns true if point is inside the sector
### ToString()