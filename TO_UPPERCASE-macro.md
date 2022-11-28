Converts an upper case character to its upper case counterpart.

## Syntax
```cpp
#define TO_UPPERCASE(c) (c - '\x20')
```
```cpp
char | wchar_t TO_UPPERCASE(char | wchar_t c);
```

## Parameters
`c`  
A `char` or `wchar_t` character.

## Returns
The converted `char` or `wchar_t` character.

## Remarks
This macro does not have any checks for if the character input is a letter or not, thus it is able to convert non-letter characters, which could lead to odd behaviour.

## Example
```cpp
int main() {
    TO_UPPERCASE('a'); // Returns 'A'.
    TO_UPPERCASE('A'); // Error: Undefined behaviour.
    TO_UPPERCASE('?'); // Error: Undefined behaviour.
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