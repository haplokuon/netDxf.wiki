# Distances Property
netDxf 3.0.0 Library

Gets the <a href="a8897f37-0564-8d42-9264-bbc4351dc06e">multiline</a> vertex distances lists.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public List<double>[] Distances { get; }
```
**VB**
``` VB
Public ReadOnly Property Distances As List(Of Double)()
	Get
```
**C++**
``` C++
public:
property array<List<double>^>^ Distances {
	array<List<double>^>^ get ();
}
```
**F#**
``` F#
member Distances : List<float>[] with get
```



#### Property Value
List(Double)[]

## Remarks

There is a list for every MLineStyle element, and every list contains an array of real values that parametrize the start and end point of every element of the style.

The first value (index 0) represents the distance from the segment vertex along the miter vector to the point where the line element's path intersects the miter vector.  
 The second value (index 1) is the distance along the line element's direction from the point, defined by the first value, to the actual start of the line element.  
 The successive values list the start and stop points of the line element breaks or cuts in this segment of the multiline.


## See Also


#### Reference
<a href="fce037fe-bc53-8bb2-5547-56885f5299d0">MLineVertex Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
