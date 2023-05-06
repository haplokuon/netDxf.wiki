# Remove(String) Method
netDxf 3.0.0 Library

Removes a table object.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public abstract bool Remove(
	string name
)
```
**VB**
``` VB
Public MustOverride Function Remove ( 
	name As String
) As Boolean
```
**C++**
``` C++
public:
virtual bool Remove(
	String^ name
) abstract
```
**F#**
``` F#
abstract Remove : 
        name : string -> bool 
```



#### Parameters
<dl><dt>  String</dt><dd>Table object name to remove from the document.</dd></dl>

#### Return Value
Boolean  
True is the table object has been successfully removed, or false otherwise.

## Remarks
Reserved table objects or any other referenced by objects cannot be removed.

## See Also


#### Reference
<a href="7be6d915-cad3-e39e-e228-85b537ff6baf">TableObjects(T) Class</a>  
<a href="4e4283fd-6b0b-c8df-52db-b53c4dcd3673">Remove Overload</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
