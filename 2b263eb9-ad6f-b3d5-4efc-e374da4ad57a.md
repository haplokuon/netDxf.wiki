# DimensionStyleTolerancesDisplayMethod Enumeration
netDxf 3.0.0 Library

Defines the method for calculating the tolerance.



## Definition
**Namespace:** <a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables</a>  
**Assembly:** netDxf (in netDxf.dll) Version: 3.0.0

**C#**
``` C#
public enum DimensionStyleTolerancesDisplayMethod
```
**VB**
``` VB
Public Enumeration DimensionStyleTolerancesDisplayMethod
```
**C++**
``` C++
public enum class DimensionStyleTolerancesDisplayMethod
```
**F#**
``` F#
type DimensionStyleTolerancesDisplayMethod
```



## Remarks
The Basic method for displaying tolerances in dimensions is not available, use a negative number for the `TextOffset` of the dimension style. The result is exactly the same.

## Members
<table>
<tr>
<td>None</td>
<td>0</td>
<td>Does not add a tolerance.</td></tr>
<tr>
<td>Symmetrical</td>
<td>1</td>
<td>Adds a plus/minus expression of tolerance in which a single value of variation is applied to the dimension measurement.</td></tr>
<tr>
<td>Deviation</td>
<td>2</td>
<td>Adds a plus/minus tolerance expression. Different plus and minus values of variation are applied to the dimension measurement.</td></tr>
<tr>
<td>Limits</td>
<td>3</td>
<td>Creates a limit dimension. A maximum and a minimum value are displayed, one over the other.</td></tr>
</table>

## See Also


#### Reference
<a href="50c387f8-367a-5f44-368d-b4096ccb6de6">netDxf.Tables Namespace</a>  
