# MAX_INVOKE
```cpp
#define MAX_INVOKE 64
```
Defines the maximum number of invocable objects within an event handler. An example of an event handler is the WindowManager class, and the invocable objects being the IWindow instances registered.  
If only having 64 invocable objects per handler is insufficient for the application they are being used in, you may change this constant to a larger value.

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