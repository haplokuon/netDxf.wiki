# XDataDictionary.AddAppRegEventHandler Delegate
netDxf 3.0.0 Library

\[Missing &lt;summary&gt; documentation for "T:netDxf.Collections.XDataDictionary.AddAppRegEventHandler"\]



## Definition
**Namespace:** <a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public delegate void AddAppRegEventHandler(
	XDataDictionary sender,
	ObservableCollectionEventArgs<ApplicationRegistry> e
)
```
**VB**
``` VB
Public Delegate Sub AddAppRegEventHandler ( 
	sender As XDataDictionary,
	e As ObservableCollectionEventArgs(Of ApplicationRegistry)
)
```
**C++**
``` C++
public delegate void AddAppRegEventHandler(
	XDataDictionary^ sender, 
	ObservableCollectionEventArgs<ApplicationRegistry^>^ e
)
```
**F#**
``` F#
type AddAppRegEventHandler = 
    delegate of 
        sender : XDataDictionary * 
        e : ObservableCollectionEventArgs<ApplicationRegistry> -> unit
```



#### Parameters
<dl><dt>  <a href="f450ade2-a4a2-343a-7f00-7bae4c14ffed">XDataDictionary</a></dt><dd> </dd><dt>  <a href="2ab2f2e1-ed62-a66c-27a0-00470192c760">ObservableCollectionEventArgs</a>(<a href="ef53f607-c07d-b006-38cf-79ce1ec5fbd1">ApplicationRegistry</a>)</dt><dd> </dd></dl>

## See Also


#### Reference
<a href="88bcbf7d-ed5d-0eb8-26b2-0a26e01531eb">netDxf.Collections Namespace</a>  
