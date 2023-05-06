# Annotation Property
netDxf 3.0.0 Library

Gets or sets the leader annotation entity.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public EntityObject Annotation { get; set; }
```
**VB**
``` VB
Public Property Annotation As EntityObject
	Get
	Set
```
**C++**
``` C++
public:
property EntityObject^ Annotation {
	EntityObject^ get ();
	void set (EntityObject^ value);
}
```
**F#**
``` F#
member Annotation : EntityObject with get, set
```



#### Property Value
<a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>

## Remarks
Only MText, Text, Tolerance, and Insert entities are supported as a leader annotation. Even if AutoCad allows a Text entity to be part of a Leader it is not recommended, always use a MText entity instead.   
 Set the annotation property to null to create a Leader without annotation.

## See Also


#### Reference
<a href="04395efe-d0b7-f7e2-e7d1-b9e0058a0abf">Leader Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
