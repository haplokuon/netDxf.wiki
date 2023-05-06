# Group(IEnumerable&lt;EntityObject&gt;) Constructor
netDxf 3.0.0 Library

Initialized a new group with the specified entities.



## Definition
**Namespace:** <a href="9c79d038-70cf-303d-982c-697afa060491">netDxf.Objects</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public Group(
	IEnumerable<EntityObject> entities
)
```
**VB**
``` VB
Public Sub New ( 
	entities As IEnumerable(Of EntityObject)
)
```
**C++**
``` C++
public:
Group(
	IEnumerable<EntityObject^>^ entities
)
```
**F#**
``` F#
new : 
        entities : IEnumerable<EntityObject> -> Group
```



#### Parameters
<dl><dt>  IEnumerable(<a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</dt><dd>The list of entities contained in the group.</dd></dl>

## Remarks
A unique name will be generated when the group is added to the document.

## See Also


#### Reference
<a href="62fd06b4-050a-cdcc-497c-27adf67a1ea2">Group Class</a>  
<a href="67f6d098-f100-941e-11c6-18fd8d372acc">Group Overload</a>  
<a href="9c79d038-70cf-303d-982c-697afa060491">netDxf.Objects Namespace</a>  
