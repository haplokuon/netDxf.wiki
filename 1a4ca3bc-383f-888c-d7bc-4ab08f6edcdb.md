# Load(String) Method
netDxf 3.0.0 Library

Creates a block from an external DXF file.



## Definition
**Namespace:** <a href="c7e206e7-c29c-c3c7-a52e-e886d4fb4323">netDxf.Blocks</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public static Block Load(
	string file
)
```
**VB**
``` VB
Public Shared Function Load ( 
	file As String
) As Block
```
**C++**
``` C++
public:
static Block^ Load(
	String^ file
)
```
**F#**
``` F#
static member Load : 
        file : string -> Block 
```



#### Parameters
<dl><dt>  String</dt><dd>DXF file name.</dd></dl>

#### Return Value
<a href="730dd7ab-325f-a34e-2694-cfe79d1ffde9">Block</a>  
The block build from the DXF file content. It will return null if the file has not been able to load.

## Remarks
The name of the block will be the file name without extension, and only the entities contained in ModelSpace will make part of the block.

## See Also


#### Reference
<a href="730dd7ab-325f-a34e-2694-cfe79d1ffde9">Block Class</a>  
<a href="bdbe2cea-529a-1ce7-0c82-6482a321b081">Load Overload</a>  
<a href="c7e206e7-c29c-c3c7-a52e-e886d4fb4323">netDxf.Blocks Namespace</a>  
