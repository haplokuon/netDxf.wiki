# GetReferences(String) Method
netDxf 3.0.0 Library

Gets the <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">dxf objects</a> referenced by a T.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public List<DxfObjectReference> GetReferences(
	string name
)
```
**VB**
``` VB
Public Function GetReferences ( 
	name As String
) As List(Of DxfObjectReference)
```
**C++**
``` C++
public:
List<DxfObjectReference^>^ GetReferences(
	String^ name
)
```
**F#**
``` F#
member GetReferences : 
        name : string -> List<DxfObjectReference> 
```



#### Parameters
<dl><dt>  String</dt><dd>Table object name.</dd></dl>

#### Return Value
List(<a href="913f02c6-ed8f-4a3a-246f-7d633edd8d56">DxfObjectReference</a>)  
The list of DxfObjects that reference the specified table object.

## Remarks
If there is no table object with the specified name in the list the method an empty list.  
 The Groups collection method GetReferences will always return an empty list since there are no DxfObjects that references them.

## See Also


#### Reference
<a href="7be6d915-cad3-e39e-e228-85b537ff6baf">TableObjects(T) Class</a>  
<a href="ff354048-4e1a-d671-a9d8-7f4f68520021">GetReferences Overload</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
