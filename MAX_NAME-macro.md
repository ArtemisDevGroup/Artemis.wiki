# MAX_NAME macro
```cpp
#define MAX_NAME 64
```
Defines the maximum buffer size of a character buffer intended for storing a name of an internal component, like for example a function or class name.  
If having internal names be above 63 + null terminator characters log is absolutely necessary, you may change this constant to a larger value.

## Remarks
Note that changing this constant will **not** effect any previously compiled assemblies. To have the change sync over you must recompile the assembly.

## Requirements
<table>
    <tr><th></th><th></th></tr>
    <tr>
        <th>Header</th>
        <th>Definitions.h</th>
    </tr>
    <tr>
        <th>Assembly</th>
        <th>None</th>
    </tr>
</table>