# RadialDimension(Vector2, Vector2, DimensionStyle) Constructor
netDxf 3.0.0 Library

Initializes a new instance of the `RadialDimension` class.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public RadialDimension(
	Vector2 centerPoint,
	Vector2 referencePoint,
	DimensionStyle style
)
```
**VB**
``` VB
Public Sub New ( 
	centerPoint As Vector2,
	referencePoint As Vector2,
	style As DimensionStyle
)
```
**C++**
``` C++
public:
RadialDimension(
	Vector2 centerPoint, 
	Vector2 referencePoint, 
	DimensionStyle^ style
)
```
**F#**
``` F#
new : 
        centerPoint : Vector2 * 
        referencePoint : Vector2 * 
        style : DimensionStyle -> RadialDimension
```



#### Parameters
<dl><dt>  <a href="a491711f-154b-02cd-a305-075bf07adab8">Vector2</a></dt><dd>Center <a href="a491711f-154b-02cd-a305-075bf07adab8">point</a> of the circumference.</dd><dt>  <a href="a491711f-154b-02cd-a305-075bf07adab8">Vector2</a></dt><dd><a href="a491711f-154b-02cd-a305-075bf07adab8">Point</a> on circle or arc.</dd><dt>  <a href="663458d7-a61c-4b1a-21b7-0bc853b1afd3">DimensionStyle</a></dt><dd>The <a href="663458d7-a61c-4b1a-21b7-0bc853b1afd3">style</a> to use with the dimension.</dd></dl>

## Remarks
The center point and the definition point define the distance to be measure.

## See Also


#### Reference
<a href="69433a3d-8ed0-9219-fbd0-7dd6adbd93b2">RadialDimension Class</a>  
<a href="6392fbbe-df5a-a020-674f-b0d2104283a7">RadialDimension Overload</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
