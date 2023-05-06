# PolygonalVertexes Method
netDxf 3.0.0 Library

Converts the arc in a list of vertexes.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public List<Vector2> PolygonalVertexes(
	int precision
)
```
**VB**
``` VB
Public Function PolygonalVertexes ( 
	precision As Integer
) As List(Of Vector2)
```
**C++**
``` C++
public:
List<Vector2>^ PolygonalVertexes(
	int precision
)
```
**F#**
``` F#
member PolygonalVertexes : 
        precision : int -> List<Vector2> 
```



#### Parameters
<dl><dt>  Int32</dt><dd>Number of vertexes generated.</dd></dl>

#### Return Value
List(<a href="a491711f-154b-02cd-a305-075bf07adab8">Vector2</a>)  
A list vertexes that represents the arc expressed in object coordinate system.

## See Also


#### Reference
<a href="4ef30066-8517-ce6e-d8c1-7249aadd05bc">Arc Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
