# DatumIdentifier Property
netDxf 3.0.0 Library

Gets or sets the datum identifying symbol.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public string DatumIdentifier { get; set; }
```
**VB**
``` VB
Public Property DatumIdentifier As String
	Get
	Set
```
**C++**
``` C++
public:
property String^ DatumIdentifier {
	String^ get ();
	void set (String^ value);
}
```
**F#**
``` F#
member DatumIdentifier : string with get, set
```



#### Property Value
String

## Remarks
A datum is a theoretically exact geometric reference from which you can establish the location and tolerance zones of other features. A point, line, plane, cylinder, or other geometry can serve as a datum.

## See Also


#### Reference
<a href="49eddaf8-e9fd-ba87-bd23-cc5b875032e9">Tolerance Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
