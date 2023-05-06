# Remove(String) Method
netDxf 3.0.0 Library

Removes a text style.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public override bool Remove(
	string name
)
```
**VB**
``` VB
Public Overrides Function Remove ( 
	name As String
) As Boolean
```
**C++**
``` C++
public:
virtual bool Remove(
	String^ name
) override
```
**F#**
``` F#
abstract Remove : 
        name : string -> bool 
override Remove : 
        name : string -> bool 
```



#### Parameters
<dl><dt>  String</dt><dd><a href="5b81c3eb-6323-e54a-33c4-72d944e58aee">TextStyle</a> name to remove from the document.</dd></dl>

#### Return Value
Boolean  
True if the text style has been successfully removed, or false otherwise.

## Remarks
Reserved text styles or any other referenced by objects cannot be removed.

## See Also


#### Reference
<a href="e18966ee-0b6b-871d-f133-294d65d1bb15">TextStyles Class</a>  
<a href="77b48fe9-028b-03cc-828e-e9816fa95007">Remove Overload</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
