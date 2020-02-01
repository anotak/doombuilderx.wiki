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
gets the editor index of the map element.

note: the value returned will be 0-indexed, like the map format, whereas the tables in Lua start at 1.

note 2: this number can change any time you add or remove map elements. sometimes elements are added at the beginning  or middle instead of the end. the manner in which it changes is unpredictable and subject to change between doom builder versions.
### IsFlagSet(flagname)
Returns true/false, see below for explanation of flagnames.
### SetFlag(flagname,  value)
flagname is a string, val is true/false.

flagnames are not hardcoded, but depend on game configuration. For standard Doom/Boom mapping, the full list of flags can be found in Configurations/Includes/Doom_misc.cfg:

    "1":   Impassable
    "2":   Block Monster
    "4":   Double Sided
    "8":   Upper Unpegged
    "16":  Lower Unpegged
    "32":  Secret
    "64":  Block Sound
    "128": Hidden
    "256": Shown

### ClearFlags()
sets all flags to false
### GetUDMFField(key)
### SetUDMFField(key, value)
### GetFront()
gets the front [[sidedef|Lua:Sidedef]]
### GetBack()
gets the back [[sidedef|Lua:Sidedef]]
### GetLength()
gets the length. if you are comparing lengths and don't need specific values, `GetLengthSq()` may be faster, though Doom Builder caches the results.
### GetLengthInv()
### GetLengthSq()
length squared.
### GetLengthSqInv()
### GetAngle()
returns the angle of the line in radians
### GetAngleDegrees()
returns the angle of the line in degrees
### Flip()
flips vertices and sidedefs. the same as the "flip" button that is bound to the "f" key by default.
### FlipVertices()
flips only vertices. you may want Flip() instead.
### FlipSidedefs()
flips only sidedefs. you may want Flip() instead.
### GetSidePoint(front)
This returns a [[Vector2D|Lua:Vector2D]] point for testing on one side. `front` should be true or false.
### GetCenterPoint()
returns a [[Vector2D|Lua:Vector2D]] at the center of the line
### GetGridIntersections()
returns a table of [[Vector2Ds|Lua:Vector2D]] at grid intersections
### NearestOnLine(pos)
### SafeDistanceToSq(p, bounded)
### SafeDistanceTo(p, bounded)
### DistanceToSq(p, bounded)
### DistanceTo(p, bounded)
### GetNormal()
returns a unit-length [[Vector2d|Lua:Vector2D]] aimed in the direction of the front sidedef (perpendicular to the line)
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