This is for just dealing with math / storing line segments, if you want the actual linedef objects on the map, see [[Linedef|Lua:Linedef]].

Made up of 2 [[Vector2Ds|Lua:Vector2D]]
# Static Methods
### From(x1,y1,x2,y2)
### From(v,x2,y2)
### From(x1,y1,v)
### From(v1,v2)
### From(linedef)
### From(sidedef)
### From(v)
these From() functions make a new Line2D from some other form of data.
### GetIntersectionPoint(a,b)

# Methods
### GetV1()
### GetV2()
### SetV1(v)
### SetV2(v)
### GetX1()
### GetX2()
### GetY1()
### GetY2()

### WithX1(f)
### WithX2(f)
### WithY1(f)
### WithY2(f)
### WithV1(x,y)
### WithV1(v1)
### WithV2(x,y)
### WithV2(v2)

### GetPerpendicular()
### GetAngle()
### GetDelta()
### GetLength()
### GetLengthSq()
### GetSlope()
### ToString()
### GetIntersection(x3,y3,x4,y4)
### GetIntersection(ray)
### GetIntersection(v1,v2)
### GetSideOfLine(p)
### GetDistanceToLine(p,bounded)
### GetDistanceToLineSq(p,bounded)
### GetNearestOnLine(p)
### GetCoordinatesAt(u)
### GetFlipped()