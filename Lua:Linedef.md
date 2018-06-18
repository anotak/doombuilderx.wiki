see [the doomwiki article on Linedef](https://doomwiki.org/wiki/Linedef)
# Properties
### selected
is the linedef selected? true/false
### start_vertex
start [[vertex|Lua:Vertex]] of the line
### end_vertex
end [[vertex|Lua:Vertex]] of the line
### action
integer number, the action special of the line
sometimes known as "linedef type"
maybe check out [the doomwiki article on Linedef types](https://doomwiki.org/wiki/Linedef_type)
### tag
integer number, tag
[the doomwiki article on tags](https://doomwiki.org/wiki/Tag)
### arg0
### arg1
### arg2
### arg3
### arg4
# Methods
### IsDisposed()
returns true if the linedef has been deleted or disposed
### GetIndex()
### IsFlagSet(flagname)
### SetFlag(flagname,  value)
### ClearFlags()
### GetUDMFField(key)
### SetUDMFField(key, value)
### GetFront()
gets the front [[sidedef|Lua:Sidedef]]
### GetBack()
gets the back [[sidedef|Lua:Sidedef]]
### GetLength()
### GetLengthInv()
### GetLengthSq()
### GetLengthSqInv()
### GetAngle()
### GetAngleDegrees()
### FlipVertices()
### FlipSidedefs()
### Flip()
### GetSidePoint(front)
### GetCenterPoint()
### GetGridIntersections()
### NearestOnLine(pos)
### SafeDistanceToSq(p, bounded)
### SafeDistanceTo(p, bounded)
### DistanceToSq(p, bounded)
### DistanceTo(p, bounded)
### LuaVector2D GetNormal()
### SideOfLine(position)
`position` is a [[Vector2d|Lua:Vector2D]]
tests on which side of the line the given coordinates are
returns < 0 for front (right) side, > 0 for back (left) side and 0 if on the line
### Split(v)
Splits at [[vertex|Lua:Vertex]] v. if v isn't specified, splits at the middle of the line instead. Returns splitting vertex, and the two resulting lines.

example:
``split_vertex, line_a, line_b = some_linedef.Split()``

### GetOverlappingLinedefs()
### ToString()