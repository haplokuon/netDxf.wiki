# Cancel Property
netDxf 3.0.0 Library

Gets or sets if the operation must be canceled.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Cancel { get; set; }
```
**VB**
``` VB
Public Property Cancel As Boolean
	Get
	Set
```
**C++**
``` C++
public:
property bool Cancel {
	bool get ();
	void set (bool value);
}
```
**F#**
``` F#
member Cancel : bool with get, set
```



#### Property Value
Boolean

## Remarks
This property is used by the OnBeforeAdd and OnBeforeRemove events to cancel the add or remove operation.

## See Also


#### Reference
<a href="2ab2f2e1-ed62-a66c-27a0-00470192c760">ObservableCollectionEventArgs(T) Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
