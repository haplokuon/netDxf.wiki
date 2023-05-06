# PolygonalVertexes Method
netDxf 3.0.0 Library

Converts the polyline in a list of vertexes.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public List<Vector3> PolygonalVertexes(
	int precision
)
```
**VB**
``` VB
Public Function PolygonalVertexes ( 
	precision As Integer
) As List(Of Vector3)
```
**C++**
``` C++
public:
List<Vector3>^ PolygonalVertexes(
	int precision
)
```
**F#**
``` F#
member PolygonalVertexes : 
        precision : int -> List<Vector3> 
```



#### Parameters
<dl><dt>  Int32</dt><dd>Number of vertexes generated, only applicable for smoothed polylines.</dd></dl>

#### Return Value
List(<a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a>)  
A list vertexes that represents the polyline.

## See Also


#### Reference
<a href="60a1df02-33d8-f62d-2412-1d8501ff227a">Polyline3D Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
