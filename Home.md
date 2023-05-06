# netDxf Namespace
netDxf 3.0.0 Library

netDxf Library base namespace.



## Classes
<table>
<tr>
<td><a href="7c3be0f7-3023-5d01-0e7d-4126c235bc99">AciColor</a></td>
<td>Represents an ACI color (AutoCAD Color Index) that also supports true color.</td></tr>
<tr>
<td><a href="9bce4713-0468-9e8a-f6c7-80e58ac92079">BezierCurve</a></td>
<td>Represent a bezier curve.</td></tr>
<tr>
<td><a href="c4fceab0-f937-046d-ff69-c65b22c60161">BezierCurveCubic</a></td>
<td>Represent a cubic bezier curve.</td></tr>
<tr>
<td><a href="5eeda22e-80b7-4a1c-dbec-30d37df44769">BezierCurveQuadratic</a></td>
<td>Represent a quadratic bezier curve.</td></tr>
<tr>
<td><a href="c8c9bec6-6a01-f86a-9f6a-78745eec133b">BoundingRectangle</a></td>
<td>Represents an axis aligned bounding rectangle.</td></tr>
<tr>
<td><a href="63e4d3eb-8fdf-a9d0-ee05-ea205222c0a2">ClippingBoundary</a></td>
<td>Represent a clipping boundary to display specific portions of an <a href="f08c388c-4b60-f837-6f58-0a2d39c0d320">Image</a>, an <a href="23666d2f-0c87-3263-33d0-5d04097034b9">Underlay</a>, or a <a href="e4ce7b18-9912-db2a-4b25-f502fd817d74">Wipeout</a>.</td></tr>
<tr>
<td><a href="b974d3cc-6ffa-5e86-3e68-15c67bfe679d">DxfDocument</a></td>
<td>Represents a document to read and write DXF files.</td></tr>
<tr>
<td><a href="21f87228-0b11-1ee7-b6cf-8edbcab34b19">DxfObject</a></td>
<td>Represents the base class for all DXF objects.</td></tr>
<tr>
<td><a href="c20570e4-3256-036f-70b8-dfd1700f20e6">DxfObjectCode</a></td>
<td>DXF string codes.</td></tr>
<tr>
<td><a href="913f02c6-ed8f-4a3a-246f-7d633edd8d56">DxfObjectReference</a></td>
<td>Represent a reference to a TableObject.</td></tr>
<tr>
<td><a href="505226cf-f479-bb9e-9266-7c0fbc7c55ce">MathHelper</a></td>
<td>Utility math functions and constants.</td></tr>
<tr>
<td><a href="cf5585a3-5484-9f7e-aec4-2f0ba900a010">StringEnum(T)</a></td>
<td>Helper class for working with 'extended' enums using <a href="0563a1f0-cf3b-a2d5-da17-33666c65f1c7">StringValueAttribute</a> attributes.</td></tr>
<tr>
<td><a href="0563a1f0-cf3b-a2d5-da17-33666c65f1c7">StringValueAttribute</a></td>
<td>Simple attribute class for storing String Values</td></tr>
<tr>
<td><a href="9d09b62a-8148-3ba9-6098-897a59e3cbdf">Symbols</a></td>
<td>Symbols for dxf text strings.</td></tr>
<tr>
<td><a href="883d93b0-5716-4db1-aeb2-d7f53dfb6de4">Transparency</a></td>
<td>Represents the transparency of a layer or an entity.</td></tr>
<tr>
<td><a href="73703f81-caef-e7bd-3aaf-a870fc3b5f84">XData</a></td>
<td>Represents the extended data information.</td></tr>
<tr>
<td><a href="cee24174-c1ec-b316-39fa-4d475dc48669">XDataRecord</a></td>
<td>Represents an entry in the extended data of an entity.</td></tr>
</table>

## Structures
<table>
<tr>
<td><a href="b4cdac7b-dda8-e0e0-120b-140f08ba9d50">Matrix2</a></td>
<td>Represents a 2x2 double precision matrix.</td></tr>
<tr>
<td><a href="490f2e51-e5d9-c7a2-4b5c-e30d7fd61b77">Matrix3</a></td>
<td>Represents a 3x3 double precision matrix.</td></tr>
<tr>
<td><a href="1928e92b-78d6-732c-eaba-f8c4079cdb41">Matrix4</a></td>
<td>Represents a 4x4 double precision matrix.</td></tr>
<tr>
<td><a href="a491711f-154b-02cd-a305-075bf07adab8">Vector2</a></td>
<td>Represent a two component vector of double precision.</td></tr>
<tr>
<td><a href="df59ebd3-b519-c753-5a72-604077cb2f9a">Vector3</a></td>
<td>Represent a three component vector of double precision.</td></tr>
<tr>
<td><a href="46a43ee1-ecaa-77f4-0bf2-494929b74b29">Vector4</a></td>
<td>Represent a four component vector of double precision.</td></tr>
</table>

## Delegates
<table>
<tr>
<td><a href="8c6d7708-57e3-4d79-17ef-1cec3976aa71">DxfObject.XDataAddAppRegEventHandler</a></td>
<td> </td></tr>
<tr>
<td><a href="596b3dec-ad71-2f8e-4f1c-da0f038cf4ee">DxfObject.XDataRemoveAppRegEventHandler</a></td>
<td> </td></tr>
</table>

## Enumerations
<table>
<tr>
<td><a href="b823e537-6cf8-edf8-7bb4-bad2bf8efb8f">ClippingBoundaryType</a></td>
<td>Image clipping boundary type.</td></tr>
<tr>
<td><a href="cb63bf94-4714-04dc-68ca-1f0d08314ed3">CoordinateSystem</a></td>
<td>Defines the coordinate system reference.</td></tr>
<tr>
<td><a href="34885a7f-7b05-0a49-c395-d766deb10f89">Lineweight</a></td>
<td>Represents the line weight of a layer or an entity.</td></tr>
<tr>
<td><a href="e77d2d25-2abe-6ae9-7d96-9295565e0b5b">XDataCode</a></td>
<td>Defines the extended data code.</td></tr>
</table>