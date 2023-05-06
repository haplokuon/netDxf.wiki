# Contains Method
netDxf 3.0.0 Library

Determines whether an element is in the list.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Contains(
	string item
)
```
**VB**
``` VB
Public Function Contains ( 
	item As String
) As Boolean
```
**C++**
``` C++
public:
virtual bool Contains(
	String^ item
) sealed
```
**F#**
``` F#
abstract Contains : 
        item : string -> bool 
override Contains : 
        item : string -> bool 
```



#### Parameters
<dl><dt>  String</dt><dd>The object to locate in the list. The value cannot be null.</dd></dl>

#### Return Value
Boolean  
True if the item is found in the list; otherwise, false.

#### Implements
ICollection(T).Contains(T)  


## See Also


#### Reference
<a href="5e2187bc-1a78-e0c8-d08c-0b09fb5cb922">SupportFolders Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
