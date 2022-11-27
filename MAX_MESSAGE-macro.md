# MAX_MESSAGE
```cpp
#define MAX_MESSAGE 256
```
Defines the maximum buffer size of a character buffer intended for storing a message used and/or stored by the api.    
If having internal messages be above 255 + null terminator characters long is absolutely necessary, you may change this constant to a larger value.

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