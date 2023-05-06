# ToHsl(AciColor) Method
netDxf 3.0.0 Library

Converts the RGB (red, green, blue) components of an <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor</a> to HSL (hue, saturation, lightness) values.



## Definition
**Namespace:** <a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public static Vector3 ToHsl(
	AciColor color
)
```
**VB**
``` VB
Public Shared Function ToHsl ( 
	color As AciColor
) As Vector3
```
**C++**
``` C++
public:
static Vector3 ToHsl(
	AciColor^ color
)
```
**F#**
``` F#
static member ToHsl : 
        color : AciColor -> Vector3 
```



#### Parameters
<dl><dt>  <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor</a></dt><dd>A <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">color</a>.</dd></dl>

#### Return Value
<a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a>  
A Vector3 where the three coordinates x, y, z represents the hue, saturation, and lightness components (output values range from 0 to 1).

## See Also


#### Reference
<a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor Class</a>  
<a href="e5e1e29c-f3d1-d9ed-ba38-c38932cc807b">ToHsl Overload</a>  
<a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf Namespace</a>  
