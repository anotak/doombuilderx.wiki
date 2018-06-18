# Properties
### selected
### start
### end
### action
### tag
### arg0
### arg1
### arg2
### arg3
### arg4
# Methods
### IsDisposed()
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
### SideOfLine(p)
### Split(v)
Splits at [[vertex|Lua:Vertex]] v. if v isn't specified, splits at the middle of the line instead. Returns splitting vertex, and the two resulting lines.

example:
``split_vertex, line_a, line_b = some_linedef.Split()``

### GetOverlappingLinedefs()
### ToString()