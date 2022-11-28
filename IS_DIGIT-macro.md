Checks if a character is a base-10 digit.

## Syntax
```cpp
#define IS_DIGIT(c) IN_RANGE(c, '0', '9')
```
```cpp
BOOL IS_DIGIT(char | wchar_t c);
```

## Parameters
`c`  
A `char` or `wchar_t` character.

## Returns
A BOOL that determines whether the character is a base-10 digit or not.

## Remarks
This macro only compares single characters and not entire strings. Passing a pointer to a string will not work.

## Example
```cpp
#include "Definitions.h"

int main() {
    IS_DIGIT('2'); // Resolves to true.
    IS_DIGIT(L'6'); // Resolves to true.
    IS_DIGIT('A'); // Non digit, always resolves to false.
    IS_DIGIT("123"); // Error: Cannot compare entire string.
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