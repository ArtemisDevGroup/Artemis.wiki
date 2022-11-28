# IS_LOWERCASE
```cpp
#define IS_LOWERCASE(c) IN_RANGE(c, 'a', 'z')
```
```cpp
BOOL IS_LOWERCASE(char | wchar_t c);
```
Checks if a character is a lowercase character.

## Parameters
`c`  
A `char` or `wchar_t` character.

## Returns
A BOOL that determines whether the character is lowercase or not.

## Remarks
This macro only compares single characters and not entire strings. Passing a pointer to a string will not work.

## Example
```cpp
#include "Definitions.h"

int main() {
    IS_LOWERCASE('a'); // Resolves to true.
    IS_LOWERCASE(L'a'); // Resolves to true.
    IS_LOWERCASE('A'); // Resolves to false.
    IS_LOWERCASE('2'); // Non letter, always resolves to false.

    CHAR szBuffer[MAX_MESSAGE];
    IS_LOWERCASE(szBuffer); // Error: Cannot compare entire string.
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