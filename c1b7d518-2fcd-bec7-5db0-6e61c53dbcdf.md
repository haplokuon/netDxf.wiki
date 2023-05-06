# Remove Method
netDxf 3.0.0 Library

Removes an <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> with the specified tag from the current dictionary.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Remove(
	string tag
)
```
**VB**
``` VB
Public Function Remove ( 
	tag As String
) As Boolean
```
**C++**
``` C++
public:
virtual bool Remove(
	String^ tag
) sealed
```
**F#**
``` F#
abstract Remove : 
        tag : string -> bool 
override Remove : 
        tag : string -> bool 
```



#### Parameters
<dl><dt>  String</dt><dd>The tag of the <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> to remove.</dd></dl>

#### Return Value
Boolean  
True if the <a href="766b92d0-ce16-477a-ddf7-930983b95def">attribute definition</a> is successfully removed; otherwise, false.

#### Implements
IDictionary(TKey, TValue).Remove(TKey)  


## See Also


#### Reference
<a href="8a5d17eb-6175-c407-d7ff-52c64eb1b6c3">AttributeDefinitionDictionary Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
