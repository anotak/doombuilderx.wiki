# Properties
### selected
### position
# Methods
### LuaVertex(v)
### GetIndex()
### IsDisposed()
### GetUDMFField(key)
### SetUDMFField(key,value)
### GetLines()
### TryToMove(v) or TryToMove(x,y)
either takes some Vector2D 'v' or just 2 numbers.
TryToMove is a nice function that tries to move our vertex but only succeeds if we aren't going to run into another vertex or create overlapping linedefs or other bad geometry. It returns true on success, false if it did not move.

### SharesLine(other)
### SnapToGrid()
### SnapToAccuracy()
### Join(other)
### Dispose()
### ToString()