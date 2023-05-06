# Degree Property
netDxf 3.0.0 Library

Gets or sets the polynomial degree of the resulting spline.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public short Degree { get; }
```
**VB**
``` VB
Public ReadOnly Property Degree As Short
	Get
```
**C++**
``` C++
public:
property short Degree {
	short get ();
}
```
**F#**
``` F#
member Degree : int16 with get
```



#### Property Value
Int16

## Remarks
Valid values are 1 (linear), degree 2 (quadratic), degree 3 (cubic), and so on up to degree 10.

## See Also


#### Reference
<a href="6f430f5a-aa4a-fd92-739e-71610a5c2a10">Spline Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
