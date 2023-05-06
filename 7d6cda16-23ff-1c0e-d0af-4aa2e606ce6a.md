# Contains Method
netDxf 3.0.0 Library

Determines whether an object is in the collection.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Contains(
	T item
)
```
**VB**
``` VB
Public Function Contains ( 
	item As T
) As Boolean
```
**C++**
``` C++
public:
virtual bool Contains(
	T item
) sealed
```
**F#**
``` F#
abstract Contains : 
        item : 'T -> bool 
override Contains : 
        item : 'T -> bool 
```



#### Parameters
<dl><dt>  <a href="77207f3a-8283-8354-3742-3b976fcbedb4">T</a></dt><dd>The object to locate in the collection.</dd></dl>

#### Return Value
Boolean  
True if item is found in the collection; otherwise, false.

#### Implements
ICollection(T).Contains(T)  


## See Also


#### Reference
<a href="77207f3a-8283-8354-3742-3b976fcbedb4">ObservableCollection(T) Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
