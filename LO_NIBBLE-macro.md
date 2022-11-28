# LO_NIBBLE
```cpp
#define LO_NIBBLE(b) (b & 0x0F)
```
```cpp
BYTE LO_NIBBLE(BYTE b);
```
Gets the lower 4 bits of a byte.

## Parameters
`b`  
The byte to get bits from.

## Returns
The lower 4 bits of the input byte.

## Examples
```cpp
#include "Definitions.h"

int main() {
    BYTE b = LO_NIBBLE(0xAB); // Returns: 0xB.
}
```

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