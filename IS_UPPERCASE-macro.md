# IS_UPPERCASE
```cpp
#define IS_UPPERCASE(c) IN_RANGE(c, 'A', 'Z')
```
```cpp
BOOL IS_UPPERCASE(char | wchar_t c);
```
Checks if a character is an uppercase character.

## Parameters
`c`  
A `char` or `wchar_t` character.

## Returns
A BOOL that determines whether the character is uppercase or not.

## Remarks
This macro only compares single characters and not entire strings. Passing a pointer to a string will not work.

## Example
```cpp
#include "Definitions.h"

int main() {
    IS_UPPERCASE('A'); // Resolves to true.
    IS_UPPERCASE(L'A'); // Resolves to true.
    IS_UPPERCASE('a'); // Resolves to false.
    IS_UPPERCASE('2'); // Non letter, always resolves to false.

    CHAR szBuffer[MAX_MESSAGE];
    IS_UPPERCASE(szBuffer); // Error: Cannot compare entire string.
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