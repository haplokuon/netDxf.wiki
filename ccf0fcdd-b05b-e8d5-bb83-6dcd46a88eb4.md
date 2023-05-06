# Item Property
netDxf 3.0.0 Library

Gets or sets the <a href="46625200-0572-9b11-5bcd-e1ae43200c3e">DimensionStyleOverride</a> with the specified type.



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public DimensionStyleOverride this[
	DimensionStyleOverrideType type
] { get; set; }
```
**VB**
``` VB
Public Default Property Item ( 
	type As DimensionStyleOverrideType
) As DimensionStyleOverride
	Get
	Set
```
**C++**
``` C++
public:
virtual property DimensionStyleOverride^ default[DimensionStyleOverrideType type] {
	DimensionStyleOverride^ get (DimensionStyleOverrideType type) sealed;
	void set (DimensionStyleOverrideType type, DimensionStyleOverride^ value) sealed;
}
```
**F#**
``` F#
abstract Item : DimensionStyleOverride with get, set
override Item : DimensionStyleOverride with get, set
```



#### Parameters
<dl><dt>  <a href="df669d38-bb9d-1581-57a8-462707843120">DimensionStyleOverrideType</a></dt><dd>The type of the DimensionStyleOverride to get or set.</dd></dl>

#### Return Value
<a href="46625200-0572-9b11-5bcd-e1ae43200c3e">DimensionStyleOverride</a>  
The <a href="46625200-0572-9b11-5bcd-e1ae43200c3e">DimensionStyleOverride</a> with the specified type.

#### Implements
IDictionary(TKey, TValue).Item(TKey)  


## See Also


#### Reference
<a href="3dbdb11f-d9fd-3c49-db45-92143e7bbee0">DimensionStyleOverrideDictionary Class</a>  
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
