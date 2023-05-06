# DxfObject.XDataRemoveAppRegEventHandler Delegate
netDxf 3.0.0 Library

\[Missing &lt;summary&gt; documentation for "T:netDxf.DxfObject.XDataRemoveAppRegEventHandler"\]



## Definition
**Namespace:** <a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public delegate void XDataRemoveAppRegEventHandler(
	DxfObject sender,
	ObservableCollectionEventArgs<ApplicationRegistry> e
)
```
**VB**
``` VB
Public Delegate Sub XDataRemoveAppRegEventHandler ( 
	sender As DxfObject,
	e As ObservableCollectionEventArgs(Of ApplicationRegistry)
)
```
**C++**
``` C++
public delegate void XDataRemoveAppRegEventHandler(
	DxfObject^ sender, 
	ObservableCollectionEventArgs<ApplicationRegistry^>^ e
)
```
**F#**
``` F#
type XDataRemoveAppRegEventHandler = 
    delegate of 
        sender : DxfObject * 
        e : ObservableCollectionEventArgs<ApplicationRegistry> -> unit
```



#### Parameters
<dl><dt>  <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a></dt><dd> </dd><dt>  <a href="2ab2f2e1-ed62-a66c-27a0-00470192c760">ObservableCollectionEventArgs</a>(<a href="ef53f607-c07d-b006-38cf-79ce1ec5fbd1">ApplicationRegistry</a>)</dt><dd> </dd></dl>

## See Also


#### Reference
<a href="caff26cf-8838-6dcc-d535-3a9e5e554346">netDxf Namespace</a>  
