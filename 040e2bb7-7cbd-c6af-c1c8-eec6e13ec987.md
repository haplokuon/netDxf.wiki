# Ellipse(Vector3, Double, Double) Constructor
netDxf 3.0.0 Library

Initializes a new instance of the `Ellipse` class.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public Ellipse(
	Vector3 center,
	double majorAxis,
	double minorAxis
)
```
**VB**
``` VB
Public Sub New ( 
	center As Vector3,
	majorAxis As Double,
	minorAxis As Double
)
```
**C++**
``` C++
public:
Ellipse(
	Vector3 center, 
	double majorAxis, 
	double minorAxis
)
```
**F#**
``` F#
new : 
        center : Vector3 * 
        majorAxis : float * 
        minorAxis : float -> Ellipse
```



#### Parameters
<dl><dt>  <a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a></dt><dd>Ellipse <a href="df59ebd3-b519-c753-5a72-604077cb2f9a">center</a> in object coordinates.</dd><dt>  Double</dt><dd>Ellipse major axis.</dd><dt>  Double</dt><dd>Ellipse minor axis.</dd></dl>

## Remarks
The center Z coordinate represents the elevation of the ellipse along the normal. The major axis is always measured along the ellipse local X axis, while the minor axis is along the local Y axis.

## See Also


#### Reference
<a href="b667b028-0587-ffd3-e5d9-3a0b8d028de9">Ellipse Class</a>  
<a href="cfd0162d-88c3-6194-3b39-f39654450a0d">Ellipse Overload</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
