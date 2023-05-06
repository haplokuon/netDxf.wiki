# UnderlayDefinition Class
netDxf 3.0.0 Library

Represents an underlay definition.



## Definition
**Namespace:** <a href="9c79d038-70cf-303d-982c-697afa060491">netDxf.Objects</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public abstract class UnderlayDefinition : TableObject
```
**VB**
``` VB
Public MustInherit Class UnderlayDefinition
	Inherits TableObject
```
**C++**
``` C++
public ref class UnderlayDefinition abstract : public TableObject
```
**F#**
``` F#
[<AbstractClassAttribute>]
type UnderlayDefinition = 
    class
        inherit TableObject
    end
```

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>  →  <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>  →  UnderlayDefinition</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="59e0c151-bc59-a214-c862-44c0456727ab">netDxf.Objects.UnderlayDgnDefinition</a><br /><a href="521a7628-2ae8-287b-51b6-b5da373becec">netDxf.Objects.UnderlayDwfDefinition</a><br /><a href="6753df70-0d60-c15d-97d0-d721c7e5c1a4">netDxf.Objects.UnderlayPdfDefinition</a></td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="9a47e229-ee96-61c6-e110-1121be27263c">CodeName</a></td>
<td>Gets the <a href="c20570e4-3256-036f-70b8-dfd1700f20e6">DXF object name</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="6385b91b-20af-1b81-471e-ce8bd7321e6d">File</a></td>
<td>Gets or sets the underlay file.</td></tr>
<tr>
<td><a href="461bea5a-d538-408b-a00c-fad72a7b507b">Handle</a></td>
<td>Gets the handle assigned to the DXF object.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="24640856-b2ca-c008-08a5-2f16e17e1713">IsReserved</a></td>
<td>Gets if the table object is reserved and cannot be deleted.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="083f0a17-3b68-e98f-f879-8ab9131f00ca">Name</a></td>
<td>Gets the name of the table object.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="200c64f5-d4cb-37cb-9251-bd53f4334638">Owner</a></td>
<td>Gets the owner of the actual <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
<tr>
<td><a href="7a1a9744-bc63-3cda-966e-19f029a87619">Type</a></td>
<td>Get the underlay type.</td></tr>
<tr>
<td><a href="91499d9b-8aba-f0a2-6dfa-1a7e62872aac">XData</a></td>
<td>Gets the entity <a href="f450ade2-a4a2-343a-7f00-7bae4c14ffed">extended data</a>.<br />(Inherited from <a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="210830e7-044a-c76c-a630-722c7470d376">Clone()</a></td>
<td>Creates a new table object that is a copy of the current instance.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="3c142a00-8412-4400-faa0-9295de52bc81">Clone(String)</a></td>
<td>Creates a new table object that is a copy of the current instance.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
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
<td><a href="f4c7fef4-ff50-37a2-feb6-f5c3e9fbb4ed">GetReferences</a></td>
<td>Gets the list of DxfObjects referenced by this instance.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td>GetType</td>
<td>Gets the Type of the current instance.<br />(Inherited from Object)</td></tr>
<tr>
<td><a href="768e56e1-7ae7-778f-efbf-b6e35725f7f0">HasReferences</a></td>
<td>Checks if this instance has been referenced by other DxfObjects.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
<tr>
<td><a href="7306c751-4a2f-6d8c-6f19-488e42535ab6">ToString</a></td>
<td>Converts the value of this instance to its equivalent string representation.<br />(Inherited from <a href="7d5e80da-f730-c7d7-8935-b0ad16b482c0">TableObject</a>)</td></tr>
</table>

## Events
<table>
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

## See Also


#### Reference
<a href="9c79d038-70cf-303d-982c-697afa060491">netDxf.Objects Namespace</a>  
