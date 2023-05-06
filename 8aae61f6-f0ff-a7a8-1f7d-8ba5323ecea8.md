# Superscript Property
netDxf 3.0.0 Library

Get or set if the text is superscript.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public bool Superscript { get; set; }
```
**VB**
``` VB
Public Property Superscript As Boolean
	Get
	Set
```
**C++**
``` C++
public:
property bool Superscript {
	bool get ();
	void set (bool value);
}
```
**F#**
``` F#
member Superscript : bool with get, set
```



#### Property Value
Boolean

## Remarks
The Superscript and subscript properties are mutually exclusive, if it is set to true the Subscript property will be set to false automatically.  
 Internally, superscripts and subscripts are written as stacking text (like fractions); therefore the characters '/' and '#' are reserved if you need to write them you must write '\/' and '\#' respectively.

## See Also


#### Reference
<a href="168a050c-57bc-4262-576a-bef0f68445d3">MTextFormattingOptions Class</a>  
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
