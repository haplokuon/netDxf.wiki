# Clone(String) Method
netDxf 3.0.0 Library

Creates a new Layer that is a copy of the current instance.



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
<dl><dt>  String</dt><dd>Layer name of the copy.</dd></dl>

#### Return Value
<a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>  
A new Layer that is a copy of this instance.

## See Also


#### Reference
<a href="2fd4c0ea-ddd3-e438-59ee-5c1d4a5d9fd6">Layer Class</a>  
<a href="45d5aa94-5b69-73a9-8327-94f51fbb5631">Clone Overload</a>  
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
