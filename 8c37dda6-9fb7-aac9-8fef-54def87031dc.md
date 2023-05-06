# Build(Angular3PointDimension, String) Method
netDxf 3.0.0 Library

Creates a block that represents the drawing of the specified dimension.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public static Block Build(
	Angular3PointDimension dim,
	string name
)
```
**VB**
``` VB
Public Shared Function Build ( 
	dim As Angular3PointDimension,
	name As String
) As Block
```
**C++**
``` C++
public:
static Block^ Build(
	Angular3PointDimension^ dim, 
	String^ name
)
```
**F#**
``` F#
static member Build : 
        dim : Angular3PointDimension * 
        name : string -> Block 
```



#### Parameters
<dl><dt>  <a href="247a9adf-90b1-efa8-2b01-51c5ce01a71c">Angular3PointDimension</a></dt><dd><a href="247a9adf-90b1-efa8-2b01-51c5ce01a71c">Angular3PointDimension</a> from which the block will be created.</dd><dt>  String</dt><dd>The blocks name.</dd></dl>

#### Return Value
<a href="730dd7ab-325f-a34e-2694-cfe79d1ffde9">Block</a>  
A block that represents the specified dimension.

## Remarks
The block's name is irrelevant when the dimension belongs to a document, it will be automatically renamed to accommodate to the nomenclature of the DXF.  
 The dimension block creation only supports a limited number of <a href="663458d7-a61c-4b1a-21b7-0bc853b1afd3">dimension style</a> properties. Also the list of <a href="46625200-0572-9b11-5bcd-e1ae43200c3e">dimension style overrides</a> associated with the specified dimension will be applied where necessary.

## See Also


#### Reference
<a href="0c000d3d-8845-d32d-7f8c-bb2ece0170d9">DimensionBlock Class</a>  
<a href="9ca00af7-cf9a-8fe9-1a1f-d170a1b26730">Build Overload</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
