# Block(String, String, Boolean) Constructor
netDxf 3.0.0 Library

Initializes a new instance of the `Block` class as an external reference drawing.



## Definition
**Namespace:** <a href="c7e206e7-c29c-c3c7-a52e-e886d4fb4323">netDxf.Blocks</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public Block(
	string name,
	string xrefFile,
	bool overlay
)
```
**VB**
``` VB
Public Sub New ( 
	name As String,
	xrefFile As String,
	overlay As Boolean
)
```
**C++**
``` C++
public:
Block(
	String^ name, 
	String^ xrefFile, 
	bool overlay
)
```
**F#**
``` F#
new : 
        name : string * 
        xrefFile : string * 
        overlay : bool -> Block
```



#### Parameters
<dl><dt>  String</dt><dd>Block name.</dd><dt>  String</dt><dd>External reference path name.</dd><dt>  Boolean</dt><dd>Specifies if the external reference is an overlay, by default it is set to false.</dd></dl>

## Remarks
Only DWG files can be used as externally referenced blocks.

## See Also


#### Reference
<a href="730dd7ab-325f-a34e-2694-cfe79d1ffde9">Block Class</a>  
<a href="eae24b5c-708c-15ed-e4b0-a58fa8ae1591">Block Overload</a>  
<a href="c7e206e7-c29c-c3c7-a52e-e886d4fb4323">netDxf.Blocks Namespace</a>  
