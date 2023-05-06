# Clone(String) Method
netDxf 3.0.0 Library

Creates a new TextStyle that is a copy of the current instance.



## Definition
**Namespace:** <a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override TableObject Clone(
	string newName
)
```
**VB**
``` VB
Public Overrides Function Clone ( 
	newName As String
) As TableObject
```
**C++**
``` C++
public:
virtual TableObject^ Clone(
	String^ newName
) override
```
**F#**
``` F#
abstract Clone : 
        newName : string -> TableObject 
override Clone : 
        newName : string -> TableObject 
```



#### Parameters
<dl><dt>  String</dt><dd>TextStyle name of the copy.</dd></dl>

#### Return Value
<a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>  
A new TextStyle that is a copy of this instance.

## See Also


#### Reference
<a href="5b81c3eb-6323-e54a-33c4-72d944e58aee">TextStyle Class</a>  
<a href="477bdbde-05f7-93bf-3bb0-c50668ab2353">Clone Overload</a>  
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
