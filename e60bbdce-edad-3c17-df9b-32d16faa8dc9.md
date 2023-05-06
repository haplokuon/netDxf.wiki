# ConversionFactor(DrawingUnits, ImageUnits) Method
netDxf 3.0.0 Library

Gets the conversion factor between units.



## Definition
**Namespace:** <a href="eb7fab23-c11c-b7dd-0441-6168f341208c">netDxf.Units</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public static double ConversionFactor(
	DrawingUnits from,
	ImageUnits to
)
```
**VB**
``` VB
Public Shared Function ConversionFactor ( 
	from As DrawingUnits,
	to As ImageUnits
) As Double
```
**C++**
``` C++
public:
static double ConversionFactor(
	DrawingUnits from, 
	ImageUnits to
)
```
**F#**
``` F#
static member ConversionFactor : 
        from : DrawingUnits * 
        to : ImageUnits -> float 
```



#### Parameters
<dl><dt>  <a href="ad60dbda-b4b4-a7b0-dbf9-e6c844d09b20">DrawingUnits</a></dt><dd>Original value units.</dd><dt>  <a href="4383f42a-35ee-7321-e94d-c0859527bd6d">ImageUnits</a></dt><dd>Destination value units.</dd></dl>

#### Return Value
Double  
The conversion factor between the passed units.

## See Also


#### Reference
<a href="fe1a9193-b096-7d9f-1208-51ae209d6d39">UnitHelper Class</a>  
<a href="e6560196-7673-5f2f-7699-1b5c7a81299b">ConversionFactor Overload</a>  
<a href="eb7fab23-c11c-b7dd-0441-6168f341208c">netDxf.Units Namespace</a>  
