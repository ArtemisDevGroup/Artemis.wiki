# HI_NIBBLE
```cpp
#define HI_NIBBLE(b) (((b) >> 4) & 0x0F)
```
```cpp
BYTE HI_NIBBLE(BYTE b);
```
Gets the upper 4 bits of a byte.

## Parameters
`b`  
The byte to get bits from.

## Returns
The upper 4 bits of the input byte.

## Examples
```cpp
#include "Definitions.h"

int main() {
    BYTE b = HI_NIBBLE(0xAB); // Returns: 0xA.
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