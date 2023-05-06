# Index Property
netDxf 3.0.0 Library

Gets or sets the color index.



## Definition
**Namespace:** <a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public short Index { get; set; }
```
**VB**
``` VB
Public Property Index As Short
	Get
	Set
```
**C++**
``` C++
public:
property short Index {
	short get ();
	void set (short value);
}
```
**F#**
``` F#
member Index : int16 with get, set
```



#### Property Value
Int16

## Remarks
Accepted color index values range from 1 to 255. Indexes from 1 to 255 represents a color, the index 0 and 256 are reserved for ByLayer and ByBlock colors.

## See Also


#### Reference
<a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor Class</a>  
<a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf Namespace</a>  
