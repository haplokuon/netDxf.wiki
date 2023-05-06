# Layer Class
netDxf 3.0.0 Library

Represents a layer.



## Definition
**Namespace:** <a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public class Layer : TableObject
```
**VB**
``` VB
Public Class Layer
	Inherits TableObject
```
**C++**
``` C++
public ref class Layer : public TableObject
```
**F#**
``` F#
type Layer = 
    class
        inherit TableObject
    end
```

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>  →  <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>  →  Layer</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="f31800bd-181c-a424-4ab4-bae53c057a59">Layer</a></td>
<td>Initializes a new instance of the <code>Layer</code> class.</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="9a47e229-ee96-61c6-e110-1121be27263c">CodeName</a></td>
<td>Gets the <a href="c20570e4-3256-036f-70b8-dfd1700f20e6">DXF object name</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="7b87ada5-be1c-6f81-d2fe-24b1cb442400">Color</a></td>
<td>Gets or sets the layer <a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">color</a>.</td></tr>
<tr>
<td><a href="f44a28d7-49a5-78fa-40bb-bc18b256b10a">Default</a></td>
<td>Gets the default Layer 0.</td></tr>
<tr>
<td><a href="66180077-05de-0d1f-4789-6e30c5e35769">Description</a></td>
<td>Gets or sets the layer description.</td></tr>
<tr>
<td><a href="461bea5a-d538-408b-a00c-fad72a7b507b">Handle</a></td>
<td>Gets the handle assigned to the DXF object.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="910dfac3-f896-4436-20d4-f7d092e0a765">IsFrozen</a></td>
<td>Gets or sets if the layer is frozen; otherwise layer is thawed.</td></tr>
<tr>
<td><a href="49bfd298-b7c2-bb04-1a87-5dfece3e491a">IsLocked</a></td>
<td>Gets or sets if the layer is locked.</td></tr>
<tr>
<td><a href="24640856-b2ca-c008-08a5-2f16e17e1713">IsReserved</a></td>
<td>Gets if the table object is reserved and cannot be deleted.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="c15997ff-234d-d416-2598-61e402172773">IsVisible</a></td>
<td>Gets or sets the layer visibility.</td></tr>
<tr>
<td><a href="9e7b1af1-fc0f-d8aa-c1ad-434f2af1c2ff">Linetype</a></td>
<td>Gets or sets the layer <a href="9e7b1af1-fc0f-d8aa-c1ad-434f2af1c2ff">line type</a>.</td></tr>
<tr>
<td><a href="d8677c71-e28b-36a9-50b9-c607925c73fa">Lineweight</a></td>
<td>Gets or sets the layer line weight, one unit is always 1/100 mm (default = Default).</td></tr>
<tr>
<td><a href="083f0a17-3b68-e98f-f879-8ab9131f00ca">Name</a></td>
<td>Gets the name of the table object.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="0f702ecd-a55c-9f14-d5ee-7a8c04003469">Owner</a></td>
<td>Gets the owner of the actual layer.</td></tr>
<tr>
<td><a href="5b1980da-e70f-33b1-17df-5130ad42213f">Plot</a></td>
<td>Gets or sets if the plotting flag.</td></tr>
<tr>
<td><a href="0cb50a19-d288-7f9e-4ad4-a529e39c0c4d">Transparency</a></td>
<td>Gets or sets layer transparency (default: 0, opaque).</td></tr>
<tr>
<td><a href="91499d9b-8aba-f0a2-6dfa-1a7e62872aac">XData</a></td>
<td>Gets the entity <a href="f450ade2-a4a2-343a-7f00-7bae4c14ffed">extended data</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="32e0df81-f928-575a-f739-dce961536e67">Clone()</a></td>
<td>Creates a new Layer that is a copy of the current instance.<br />(Overrides <a href="210830e7-044a-c76c-a630-722c7470d376">TableObject.Clone()</a>)</td></tr>
<tr>
<td><a href="fed45fe0-37fa-2bda-3efc-e549c42bdd95">Clone(String)</a></td>
<td>Creates a new Layer that is a copy of the current instance.<br />(Overrides <a href="3c142a00-8412-4400-faa0-9295de52bc81">TableObject.Clone(String)</a>)</td></tr>
<tr>
<td><a href="12414fe3-28fd-20de-0f95-90d38df05330">CompareTo(Object)</a></td>
<td>Compares the current TableObject with another TableObject of the same type.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="da138e22-78ea-a1e0-17cc-4fc3dfc0de26">CompareTo(TableObject)</a></td>
<td>Compares the current TableObject with another TableObject of the same type.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="b4a5577f-2117-dcd2-dddd-ba493434009d">Equals(Object)</a></td>
<td>Check if two TableObject are equal.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="3e009533-e7fe-d682-f98b-938e2dbf0a48">Equals(TableObject)</a></td>
<td>Check if two TableObject are equal.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="34775ab6-d8d5-ceec-5c1c-473a355babf5">GetHashCode</a></td>
<td>Returns the hash code for this instance.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="cce196da-bf96-eae7-b647-b91a003a7ef1">GetReferences</a></td>
<td>Gets the list of DxfObjects referenced by this instance.<br />(Overrides <a href="f4c7fef4-ff50-37a2-feb6-f5c3e9fbb4ed">TableObject.GetReferences()</a>)</td></tr>
<tr>
<td>GetType</td>
<td>Gets the Type of the current instance.<br />(Inherited from Object)</td></tr>
<tr>
<td><a href="22b7a831-b76c-53c1-2ff2-1787fa5484d5">HasReferences</a></td>
<td>Checks if this instance has been referenced by other DxfObjects.<br />(Overrides <a href="768e56e1-7ae7-778f-efbf-b6e35725f7f0">TableObject.HasReferences()</a>)</td></tr>
<tr>
<td><a href="7306c751-4a2f-6d8c-6f19-488e42535ab6">ToString</a></td>
<td>Converts the value of this instance to its equivalent string representation.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
</table>

## Events
<table>
<tr>
<td><a href="8afa1fd4-3cce-31d5-99f1-a17ebcb6bc0b">LinetypeChanged</a></td>
<td> </td></tr>
<tr>
<td><a href="06c57cd2-ea5e-6109-0184-39205fe40ab5">NameChanged</a></td>
<td><br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="b4108de6-06da-9a1f-bd70-8b2c30ab29de">XDataAddAppReg</a></td>
<td><br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="6fb87301-74ee-9e21-8eea-45c6b7862f50">XDataRemoveAppReg</a></td>
<td><br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="7751d440-43e4-7aed-8817-c14a1425876b">DefaultName</a></td>
<td>Default layer name.</td></tr>
</table>

## See Also


#### Reference
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
