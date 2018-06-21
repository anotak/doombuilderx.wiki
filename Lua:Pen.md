# Overview
the Pen class is how you draw new geometry onto the level similar to how the user does. you need to call `FinishPlacingVertices()` when you are done to actually create the geometry and merge it with the level.
note: lines drawn clockwise will default to their lines facing inward, whereas counterclockwise are outward. occasionally  complex shapes can confuse doom builder's geometry algorithms, so i recommend drawing new shapes in the void as clockwise.
see the example at the end.

# Properties
### position
[[Vector2D|Lua:Vector2D]] where we will place the next vertex.
### angle
if we call MoveForward or MoveDiagonal, what is our angle. stored in radians.
### snaptogrid
if `true`, snap new vertices to the grid
### stitchrange
how far away to merge with existing geometry when placing vertices. measured in map units **squared**. default is 20. i do not recommend you go lower or you might make bad geometry. higher can be useful.
# Static Methods
### FromClick(snaptogrid, snaptonearest)
returns a new Pen!
places first vertex based on where the mouse was when the script was activated.
`snaptogrid` defaults to the user's DBX settings, so if the user is holding the Shift key, it will be off by default.
`snaptonearest` defaults to the user's DBX settings, so if the user is holding the Ctrl key, it will be off by default.
### From(v) or From(x,y)
returns a new Pen!
places first vertex at [[Vector2D|Lua:Vector2D]] `v` or just simple x and y. if none are specified, defaults to 0,0.
# Methods
### MoveForward(distance)
moves in direction of the angle
### MoveDiagonal(v) or MoveDiagonal(dx,dy)
### TurnRight()
turns angle 90 degrees to the right
### TurnLeft()
turns angle 90 degrees to the left
### TurnRight(radians)
### TurnLeft(radians)
### TurnRightDegrees(degrees)
**warning! this is bugged in alpha 1 to be in the wrong direction, will be fixed soon, sorry**
### TurnLeftDegrees(degrees)
**warning! this is bugged in alpha 1 to be in the wrong direction, will be fixed soon, sorry**
### SetAngleDegrees(degrees)
### MoveToFirst()
return to our first vertex
### DrawVertex()
### DrawVertex(snaptonearest)
### DrawVertex(snaptonearest,snaptogrid)
### DrawVertexAt(newVec)
### DrawVertexAt(newVec,snaptonearest)
### DrawVertexAt(newVec,snaptonearest,snaptogrid)
### FinishPlacingVertices()
you MUST call this for new geometry to be placed

# Example

example to draw a 32 x 32 square:
```lua

-- let's draw a little simple 32x32 square

-- first we need to get some pen
p = Pen.FromClick()
-- let's turn off snap to grid after the fact, even though our initial first position in the FromClick was snapped
p.snaptogrid = false
-- draw our first vertex
p.DrawVertex()

p.MoveForward(32)
-- finish up the first side
p.DrawVertex()

-- now to do the 2nd side
p.TurnRight()
p.MoveForward(32)
p.DrawVertex()

-- 3rd
p.TurnRight()
p.MoveForward(32)
p.DrawVertex()

-- and 4th!
-- we can also turn with an angle in radians
p.TurnRight(math.pi/2)
p.MoveForward(32)
p.DrawVertex()

-- most importantly, we have to do this, to draw anything
p.FinishPlacingVertices()
```