# Hatch.HatchBoundaryPathRemovedEventHandler Delegate
netDxf 3.0.0 Library

\[Missing &lt;summary&gt; documentation for "T:netDxf.Entities.Hatch.HatchBoundaryPathRemovedEventHandler"\]



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public delegate void HatchBoundaryPathRemovedEventHandler(
	Hatch sender,
	ObservableCollectionEventArgs<HatchBoundaryPath> e
)
```
**VB**
``` VB
Public Delegate Sub HatchBoundaryPathRemovedEventHandler ( 
	sender As Hatch,
	e As ObservableCollectionEventArgs(Of HatchBoundaryPath)
)
```
**C++**
``` C++
public delegate void HatchBoundaryPathRemovedEventHandler(
	Hatch^ sender, 
	ObservableCollectionEventArgs<HatchBoundaryPath^>^ e
)
```
**F#**
``` F#
type HatchBoundaryPathRemovedEventHandler = 
    delegate of 
        sender : Hatch * 
        e : ObservableCollectionEventArgs<HatchBoundaryPath> -> unit
```



#### Parameters
<dl><dt>  <a href="00e3b2be-249f-c6c3-016d-73f10350af0a">Hatch</a></dt><dd> </dd><dt>  <a href="2ab2f2e1-ed62-a66c-27a0-00470192c760">ObservableCollectionEventArgs</a>(<a href="385eeccd-e917-c2d4-fdb2-4c3b4003d726">HatchBoundaryPath</a>)</dt><dd> </dd></dl>

## See Also


#### Reference
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
