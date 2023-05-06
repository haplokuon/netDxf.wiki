# GetReferences Method
netDxf 3.0.0 Library

Gets the list of DxfObjects referenced by this instance.



## Definition
**Namespace:** <a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public abstract List<DxfObjectReference> GetReferences()
```
**VB**
``` VB
Public MustOverride Function GetReferences As List(Of DxfObjectReference)
```
**C++**
``` C++
public:
virtual List<DxfObjectReference^>^ GetReferences() abstract
```
**F#**
``` F#
abstract GetReferences : unit -> List<DxfObjectReference> 
```



#### Return Value
List(<a href="913f02c6-ed8f-4a3a-246f-7d633edd8d56">DxfObjectReference</a>)  
A list of DxfObjectReference that contains the DxfObject referenced by this instance and the number of times it does. It will return null if this instance does not belong to a document.

## Remarks
This method returns the same list as the GetReferences method that can be found in the TableObjects class.

## See Also


#### Reference
<a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject Class</a>  
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
