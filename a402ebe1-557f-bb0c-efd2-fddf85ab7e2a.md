# HatchPattern Class
netDxf 3.0.0 Library

Represents a <a href="00e3b2be-249f-c6c3-016d-73f10350af0a">hatch</a> pattern style.



## Definition
**Namespace:** <a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public class HatchPattern : ICloneable
```
**VB**
``` VB
Public Class HatchPattern
	Implements ICloneable
```
**C++**
``` C++
public ref class HatchPattern : ICloneable
```
**F#**
``` F#
type HatchPattern = 
    class
        interface ICloneable
    end
```

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  HatchPattern</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="b4332628-923f-dcd9-41d6-cf942c7b81bb">netDxf.Entities.HatchGradientPattern</a></td></tr>
<tr><td><strong>Implements</strong></td><td>ICloneable</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="76eb3171-da8b-4611-f0ad-f52be504308f">HatchPattern(String)</a></td>
<td>Initializes a new instance of the <code>HatchPattern</code> class.</td></tr>
<tr>
<td><a href="a0c1cf47-cf7b-2186-be30-4bfde7498b86">HatchPattern(String, IEnumerable(HatchPatternLineDefinition))</a></td>
<td>Initializes a new instance of the <code>HatchPattern</code> class.</td></tr>
<tr>
<td><a href="bc56b3f0-3933-85c9-2a92-7053448b80e3">HatchPattern(String, String)</a></td>
<td>Initializes a new instance of the <code>HatchPattern</code> class.</td></tr>
<tr>
<td><a href="e1984270-38a4-0251-0d3b-c21329803fe9">HatchPattern(String, IEnumerable(HatchPatternLineDefinition), String)</a></td>
<td>Initializes a new instance of the <code>HatchPattern</code> class.</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="98b90617-3600-610b-97e2-a6e39a31664c">Angle</a></td>
<td>Gets or sets the pattern angle in degrees.</td></tr>
<tr>
<td><a href="cae9aa90-a0bd-4065-4a69-ccd69a506d70">Description</a></td>
<td>Gets or sets the hatch description (optional, this information is not saved in the DXF file).</td></tr>
<tr>
<td><a href="8d03dfc8-5cf5-9ddc-121e-ae25b59416a4">Dots</a></td>
<td>Dots hatch pattern.</td></tr>
<tr>
<td><a href="08339594-65be-df15-1851-b18941d20d59">Fill</a></td>
<td>Gets the solid fill flag.</td></tr>
<tr>
<td><a href="35eb0a53-03be-0678-b1de-8064e9c06f52">Line</a></td>
<td>Lines hatch pattern.</td></tr>
<tr>
<td><a href="d703118a-4080-bd04-5b4c-3e72e020b569">LineDefinitions</a></td>
<td>Gets the definition of the lines that make up the pattern (not applicable in Solid fills).</td></tr>
<tr>
<td><a href="40e7f942-1d23-79c4-8f94-b9424dae84a7">Name</a></td>
<td>Gets or sets the hatch pattern name.</td></tr>
<tr>
<td><a href="b28be912-805a-b362-4a7a-f30102b5732a">Net</a></td>
<td>Net or squares hatch pattern.</td></tr>
<tr>
<td><a href="e7c2754a-d079-80ea-d7ca-b09fb28ae431">Origin</a></td>
<td>Gets or sets the pattern origin.</td></tr>
<tr>
<td><a href="82080cc7-7635-2c35-9b7f-57801d0a833b">Scale</a></td>
<td>Gets or sets the pattern scale (not applicable in Solid fills).</td></tr>
<tr>
<td><a href="0bf58391-7e84-0df2-4d3c-b055997a73a1">Solid</a></td>
<td>Solid hatch pattern.</td></tr>
<tr>
<td><a href="dd50c126-89b7-234b-cac1-a5a4cc62ce49">Style</a></td>
<td>Gets the hatch style.</td></tr>
<tr>
<td><a href="5423bdf6-9e37-1fbc-768a-a9792e45586b">Type</a></td>
<td>Gets or sets the hatch pattern type.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="e4187863-0343-ae91-95b7-a8ef63e7e506">Clone</a></td>
<td> </td></tr>
<tr>
<td>Equals</td>
<td>Determines whether the specified object is equal to the current object.<br />(Inherited from Object)</td></tr>
<tr>
<td>GetHashCode</td>
<td>Serves as the default hash function.<br />(Inherited from Object)</td></tr>
<tr>
<td>GetType</td>
<td>Gets the Type of the current instance.<br />(Inherited from Object)</td></tr>
<tr>
<td><a href="c7e568af-261e-30e2-c6b7-703195bd6587">Load</a></td>
<td>Creates a new hatch pattern from the definition in a PAT file.</td></tr>
<tr>
<td><a href="57937221-ca46-5802-99b5-ef220e299a2d">NamesFromFile</a></td>
<td>Gets the list of hatch pattern names defined in a PAT file.</td></tr>
<tr>
<td><a href="9da1e328-2616-96fc-c2a4-57e85cb67f9d">Save</a></td>
<td>Saves the current linetype to the specified file, if the file does not exist it creates a new one.</td></tr>
<tr>
<td>ToString</td>
<td>Returns a string that represents the current object.<br />(Inherited from Object)</td></tr>
</table>

## See Also


#### Reference
<a href="c4f0695f-b61f-055f-3160-ad1945b96e34">netDxf.Entities Namespace</a>  
