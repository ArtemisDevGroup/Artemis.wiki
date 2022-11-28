Checks if a value is in the range of two other values.

## Syntax
```cpp
#define IN_RANGE(n, lo, hi) ((n >= lo) && (n <= hi))
```
```cpp
BOOL IN_RANGE(T n, T lo, T hi) // T = Comparable type.
```

## Parameters
`n`  
The value to check.
***
`lo`  
The lowest value in the range.
***
`hi`  
The highest value in the range.

## Returns
A BOOL that determines whether the value is in the specified range or not.

## Remarks
The values specified as `n`, `lo` and `hi` must be comparable types with each other, otherwise this macro will error.

## Example
```cpp
#include "Definitions.h"

int main() {
    IN_RANGE(5, 0, 10); // Resolves to true. 0 < 5 < 10
    IN_RANGE(0, 0, 10); // Resolves to true. 0 == 0
    IN_RANGE(11, 0, 10); // Resolves to false. 11 > 10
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