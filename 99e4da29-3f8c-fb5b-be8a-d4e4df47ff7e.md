# InsUnits Property
netDxf 3.0.0 Library

Specifies a drawing units value for automatic scaling of blocks, images, or xRefs when inserted or attached to a drawing.



## Definition
**Namespace:** <a href="c85e2a71-db49-f19f-517f-49c273978829">netDxf.Header</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public DrawingUnits InsUnits { get; set; }
```
**VB**
``` VB
Public Property InsUnits As DrawingUnits
	Get
	Set
```
**C++**
``` C++
public:
property DrawingUnits InsUnits {
	DrawingUnits get ();
	void set (DrawingUnits value);
}
```
**F#**
``` F#
member InsUnits : DrawingUnits with get, set
```



#### Property Value
<a href="ad60dbda-b4b4-a7b0-dbf9-e6c844d09b20">DrawingUnits</a>

## Remarks
Default value: Unitless.  
 It is not recommend to change this value, if the LUnits variable has been set to Architectural or Engineering, they require the InsUnits to be set at Inches.

## See Also


#### Reference
<a href="f1013f44-0aa4-c33c-32a6-e06cf7a3fe0a">HeaderVariables Class</a>  
<a href="c85e2a71-db49-f19f-517f-49c273978829">netDxf.Header Namespace</a>  
