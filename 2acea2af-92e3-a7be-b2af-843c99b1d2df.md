# TryGetValue Method
netDxf 3.0.0 Library

Gets the <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> associated with the specified tag.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool TryGetValue(
	string tag,
	out AttributeDefinition value
)
```
**VB**
``` VB
Public Function TryGetValue ( 
	tag As String,
	<OutAttribute> ByRef value As AttributeDefinition
) As Boolean
```
**C++**
``` C++
public:
virtual bool TryGetValue(
	String^ tag, 
	[OutAttribute] AttributeDefinition^% value
) sealed
```
**F#**
``` F#
abstract TryGetValue : 
        tag : string * 
        value : AttributeDefinition byref -> bool 
override TryGetValue : 
        tag : string * 
        value : AttributeDefinition byref -> bool 
```



#### Parameters
<dl><dt>  String</dt><dd>The tag whose value to get.</dd><dt>  <a href="766b92d0-ce16-477a-ddf7-930983b95def">AttributeDefinition</a></dt><dd>When this method returns, the <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> associated with the specified tag, if the tag is found; otherwise, null. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Boolean  
True if the current dictionary contains an <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> with the specified tag; otherwise, false.

#### Implements
IDictionary(TKey, TValue).TryGetValue(TKey, TValue)  


## See Also


#### Reference
<a href="8a5d17eb-6175-c407-d7ff-52c64eb1b6c3">AttributeDefinitionDictionary Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
