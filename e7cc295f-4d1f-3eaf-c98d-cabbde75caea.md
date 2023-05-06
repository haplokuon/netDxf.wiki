# CalculateTangent Method
netDxf 3.0.0 Library

Calculates the tangent vector at parameter t.



## Definition
**Namespace:** <a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override Vector3 CalculateTangent(
	double t
)
```
**VB**
``` VB
Public Overrides Function CalculateTangent ( 
	t As Double
) As Vector3
```
**C++**
``` C++
public:
virtual Vector3 CalculateTangent(
	double t
) override
```
**F#**
``` F#
abstract CalculateTangent : 
        t : float -> Vector3 
override CalculateTangent : 
        t : float -> Vector3 
```



#### Parameters
<dl><dt>  Double</dt><dd>Parameter t, between 0.0 and 1.0.</dd></dl>

#### Return Value
<a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a>  
A normalized tangent vector.

## See Also


#### Reference
<a href="5eeda22e-80b7-4a1c-dbec-30d37df44769">BezierCurveQuadratic Class</a>  
<a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf Namespace</a>  
