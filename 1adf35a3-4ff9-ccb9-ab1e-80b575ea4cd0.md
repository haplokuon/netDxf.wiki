# Offset Property
netDxf 3.0.0 Library

Gets or sets the distance between the center point and the dimension line.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public double Offset { get; set; }
```
**VB**
``` VB
Public Property Offset As Double
	Get
	Set
```
**C++**
``` C++
public:
property double Offset {
	double get ();
	void set (double value);
}
```
**F#**
``` F#
member Offset : float with get, set
```



#### Property Value
Double

## Remarks
Offset values cannot be negative and, even thought, zero values are allowed, they are not recommended.

## See Also


#### Reference
<a href="7439a093-84c6-7a30-9941-a6bc05d49384">Angular2LineDimension Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
