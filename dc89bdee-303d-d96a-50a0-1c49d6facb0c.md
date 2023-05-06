# Clone Method
netDxf 3.0.0 Library

Creates a new Hatch that is a copy of the current instance.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override Object Clone()
```
**VB**
``` VB
Public Overrides Function Clone As Object
```
**C++**
``` C++
public:
virtual Object^ Clone() override
```
**F#**
``` F#
abstract Clone : unit -> Object 
override Clone : unit -> Object 
```



#### Return Value
Object  
A new Hatch that is a copy of this instance.

#### Implements
ICloneable.Clone()  


## Remarks
If the hatch is associative the referenced boundary entities will not be automatically cloned, its associative property will be set to false. Use CreateBoundary if required after cloning.

## See Also


#### Reference
<a href="00e3b2be-249f-c6c3-016d-73f10350af0a">Hatch Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
