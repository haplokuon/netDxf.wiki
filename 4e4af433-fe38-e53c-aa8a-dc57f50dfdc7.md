# TransformBy(Matrix3, Vector3) Method
netDxf 3.0.0 Library

Moves, scales, and/or rotates the current entity given a 3x3 transformation matrix and a translation vector.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override void TransformBy(
	Matrix3 transformation,
	Vector3 translation
)
```
**VB**
``` VB
Public Overrides Sub TransformBy ( 
	transformation As Matrix3,
	translation As Vector3
)
```
**C++**
``` C++
public:
virtual void TransformBy(
	Matrix3 transformation, 
	Vector3 translation
) override
```
**F#**
``` F#
abstract TransformBy : 
        transformation : Matrix3 * 
        translation : Vector3 -> unit 
override TransformBy : 
        transformation : Matrix3 * 
        translation : Vector3 -> unit 
```



#### Parameters
<dl><dt>  <a href="490f2e51-e5d9-c7a2-4b5c-e30d7fd61b77">Matrix3</a></dt><dd>Transformation matrix.</dd><dt>  <a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a></dt><dd>Translation vector.</dd></dl>

## Remarks
Matrix3 adopts the convention of using column vectors to represent a transformation matrix.  
 The transformation will also be applied to the insert attributes.

## See Also


#### Reference
<a href="8ead2083-3b75-10dd-6534-c3d0524a7faf">Insert Class</a>  
<a href="6df21c92-48b4-2aca-c96f-1e434c991ed6">TransformBy Overload</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
