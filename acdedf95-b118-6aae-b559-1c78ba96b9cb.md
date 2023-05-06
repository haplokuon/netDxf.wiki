# Equals(AciColor) Method
netDxf 3.0.0 Library

Check if the components of two colors are equal.



## Definition
**Namespace:** <a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Equals(
	AciColor other
)
```
**VB**
``` VB
Public Function Equals ( 
	other As AciColor
) As Boolean
```
**C++**
``` C++
public:
virtual bool Equals(
	AciColor^ other
) sealed
```
**F#**
``` F#
abstract Equals : 
        other : AciColor -> bool 
override Equals : 
        other : AciColor -> bool 
```



#### Parameters
<dl><dt>  <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor</a></dt><dd>Another color to compare to.</dd></dl>

#### Return Value
Boolean  
True if the three components are equal or false in any other case.

#### Implements
IEquatable(T).Equals(T)  


## See Also


#### Reference
<a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor Class</a>  
<a href="83f99e3b-e350-516c-11ed-9e4db74e258c">Equals Overload</a>  
<a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf Namespace</a>  
