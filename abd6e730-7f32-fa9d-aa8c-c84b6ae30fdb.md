# HasReferences Method
netDxf 3.0.0 Library

Checks if this instance has been referenced by other DxfObjects.



## Definition
**Namespace:** <a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override bool HasReferences()
```
**VB**
``` VB
Public Overrides Function HasReferences As Boolean
```
**C++**
``` C++
public:
virtual bool HasReferences() override
```
**F#**
``` F#
abstract HasReferences : unit -> bool 
override HasReferences : unit -> bool 
```



#### Return Value
Boolean  
Returns true if this instance has been referenced by other DxfObjects, false otherwise. It will always return false if this instance does not belong to a document.

## Remarks
This method returns the same value as the HasReferences method that can be found in the TableObjects class.

## See Also


#### Reference
<a href="2febac6c-68d0-8d89-ffff-5b565886e790">ShapeStyle Class</a>  
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
