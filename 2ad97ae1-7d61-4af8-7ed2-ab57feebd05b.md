# PolygonMesh Class
netDxf 3.0.0 Library

Represents a mesh grid <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">entity</a>.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public class PolygonMesh : EntityObject
```
**VB**
``` VB
Public Class PolygonMesh
	Inherits EntityObject
```
**C++**
``` C++
public ref class PolygonMesh : public EntityObject
```
**F#**
``` F#
type PolygonMesh = 
    class
        inherit EntityObject
    end
```

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>  →  <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>  →  PolygonMesh</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="9d6eba5b-0f1b-c037-9a5c-64052bb4c1df">PolygonMesh</a></td>
<td>Initializes a new instance of the <code>PolygonMesh</code> class.</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="9a47e229-ee96-61c6-e110-1121be27263c">CodeName</a></td>
<td>Gets the <a href="c20570e4-3256-036f-70b8-dfd1700f20e6">DXF object name</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="9733f677-eb2c-ce5a-42ec-cb814cb7361b">Color</a></td>
<td>Gets or sets the entity <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">color</a>.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="9d02b007-6b6a-c11a-ef62-6b56acb124d5">DefaultSurfU</a></td>
<td>Gets or sets if the default SurfU value.</td></tr>
<tr>
<td><a href="4e87252e-aae0-bbca-ed53-150d606b38ee">DefaultSurfV</a></td>
<td>Gets or sets if the default SurfV value.</td></tr>
<tr>
<td><a href="c43ab6c6-7833-56de-eca6-d79f872173ae">DensityU</a></td>
<td>Smooth surface U density.</td></tr>
<tr>
<td><a href="9e41ead1-4a58-6b60-86f9-4ff74e64a257">DensityV</a></td>
<td>Smooth surface V density</td></tr>
<tr>
<td><a href="461bea5a-d538-408b-a00c-fad72a7b507b">Handle</a></td>
<td>Gets the handle assigned to the DXF object.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="14c25432-9fa4-38df-d6d8-224aee876e9e">IsClosedInU</a></td>
<td>Gets or sets if the polygon mesh is closed along the U direction (local X axis).</td></tr>
<tr>
<td><a href="62de63d2-bcd5-719d-1a37-f488a845cd91">IsClosedInV</a></td>
<td>Gets or sets if the polygon mesh is closed along the V direction (local Y axis).</td></tr>
<tr>
<td><a href="cc3514d7-e481-b577-3cf1-7245aa022ca5">IsVisible</a></td>
<td>Gets or set the entity visibility.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="daa13bd4-6db4-35d2-3610-d06e459faaa7">Layer</a></td>
<td>Gets or sets the entity <a href="daa13bd4-6db4-35d2-3610-d06e459faaa7">layer</a>.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="5286cc41-73fb-ea7b-9f3a-6039570231a7">Linetype</a></td>
<td>Gets or sets the entity <a href="5286cc41-73fb-ea7b-9f3a-6039570231a7">line type</a>.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="70281248-71cc-cc69-d09c-3de1a30bb147">LinetypeScale</a></td>
<td>Gets or sets the entity line type scale.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="e7f1ec70-2dd9-0a95-4963-5bd262330671">Lineweight</a></td>
<td>Gets or sets the entity <a href="e7f1ec70-2dd9-0a95-4963-5bd262330671">line weight</a>, one unit is always 1/100 mm (default = ByLayer).<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="8fcc7e65-8fd1-5ad5-d4c9-ee4c1c060c7b">Normal</a></td>
<td>Gets or sets the entity <a href="df59ebd3-b519-c753-5a72-604077cb2f9a">normal</a>.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="dbe54ad9-8df0-5dc1-d16c-2f99429e041c">Owner</a></td>
<td>Gets the owner of the actual DXF object.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="7d1f805e-3375-65b5-df41-284e758098d7">Reactors</a></td>
<td>Gets the list of DXF objects that has been attached to this entity.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="de03df8f-1048-b8f3-c71d-cd13e312f866">SmoothType</a></td>
<td>Gets or sets the polyline smooth type.</td></tr>
<tr>
<td><a href="4255100b-d559-808d-5b15-f55d174a7afc">Transparency</a></td>
<td>Gets or sets layer <a href="4255100b-d559-808d-5b15-f55d174a7afc">transparency</a> (default: ByLayer).<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="68991a0b-8d13-3e5c-a39e-a6c307411623">Type</a></td>
<td>Gets the entity <a href="b9aef5bf-6de0-1311-dab4-fb5d6aee49a5">type</a>.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="9f975124-9995-1bf4-76a6-67cfa785170f">U</a></td>
<td>Gets the number of vertexes along the U direction (local X axis).</td></tr>
<tr>
<td><a href="ac01b1a2-5b3a-0a4e-46ec-345274762e5b">V</a></td>
<td>Gets the number of vertexes along the V direction (local Y axis).</td></tr>
<tr>
<td><a href="e964ef32-50f5-2703-387c-70490bc98c40">Vertexes</a></td>
<td>Gets the mesh vertexes.</td></tr>
<tr>
<td><a href="91499d9b-8aba-f0a2-6dfa-1a7e62872aac">XData</a></td>
<td>Gets the entity <a href="f450ade2-a4a2-343a-7f00-7bae4c14ffed">extended data</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="81e8fe63-eb92-274d-5993-9bbea3ef95c6">Clone</a></td>
<td>Creates a new PolygonMesh that is a copy of the current instance.<br />(Overrides <a href="ac8fe5fd-07ba-82c0-aa92-ea4ad9702e58">EntityObject.Clone()</a>)</td></tr>
<tr>
<td>Equals</td>
<td>Determines whether the specified object is equal to the current object.<br />(Inherited from Object)</td></tr>
<tr>
<td><a href="d7a1ad04-526f-37dc-9b66-9f0794b7c0ea">Explode</a></td>
<td>Decompose the actual polygon mesh into <a href="caeddade-c275-900b-5013-879207782a24">faces 3D</a>.</td></tr>
<tr>
<td>GetHashCode</td>
<td>Serves as the default hash function.<br />(Inherited from Object)</td></tr>
<tr>
<td>GetType</td>
<td>Gets the Type of the current instance.<br />(Inherited from Object)</td></tr>
<tr>
<td><a href="422df97d-c5bf-4140-0870-2694b41e12c2">GetVertex</a></td>
<td>Gets a PolygonMesh vertex by its indexes.</td></tr>
<tr>
<td><a href="e30a4e16-1395-9be2-3671-53b4d2be32a6">MeshVertexes()</a></td>
<td>Obtains a list of vertexes that represent the polygon mesh approximating the surface faces as necessary.</td></tr>
<tr>
<td><a href="654a5ea6-c12d-ba39-8f8d-3cd05c95aab1">MeshVertexes(Int32, Int32)</a></td>
<td>Obtains a list of vertexes that represent the polygon mesh approximating the surface faces as necessary.</td></tr>
<tr>
<td><a href="9d77b2dd-18de-51d0-9111-ef02710b6c01">SetVertex</a></td>
<td>Set a PolygonMesh vertex by its indexes.</td></tr>
<tr>
<td><a href="68b03755-98f7-5b55-a1a3-de88ebe16920">ToMesh()</a></td>
<td>Converts the actual polygon mesh into a mesh entity approximating the surface faces as necessary.</td></tr>
<tr>
<td><a href="56bf8b09-37f9-0ca2-66db-c94a634c9867">ToMesh(Int32, Int32)</a></td>
<td>Converts the actual polygon mesh into a mesh entity approximating the surface faces as necessary.</td></tr>
<tr>
<td><a href="f9e6ac06-6e52-375b-3f44-66c95d3c0d2e">ToString</a></td>
<td>Converts the value of this instance to its equivalent string representation.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="bc6c8283-16a7-e0ab-ecc7-9a1089d9079e">TransformBy(Matrix4)</a></td>
<td>Moves, scales, and/or rotates the current entity given a 4x4 transformation matrix.<br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="f82bb224-7a8f-98a0-1ba8-32d66cd9f962">TransformBy(Matrix3, Vector3)</a></td>
<td>Moves, scales, and/or rotates the current entity given a 3x3 transformation matrix and a translation vector.<br />(Overrides <a href="52117b2d-25e6-4ed3-efe3-71b320089f98">EntityObject.TransformBy(Matrix3, Vector3)</a>)</td></tr>
</table>

## Events
<table>
<tr>
<td><a href="99660c05-2a6e-e7e6-6964-3d832ec0e9e7">LayerChanged</a></td>
<td><br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="ba9f5f65-2a95-3cf4-1d52-d7efd021f10c">LinetypeChanged</a></td>
<td><br />(Inherited from <a href="562d26b0-7fb5-a4f8-a09e-007a938144e3">EntityObject</a>)</td></tr>
<tr>
<td><a href="b4108de6-06da-9a1f-bd70-8b2c30ab29de">XDataAddAppReg</a></td>
<td><br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="6fb87301-74ee-9e21-8eea-45c6b7862f50">XDataRemoveAppReg</a></td>
<td><br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
