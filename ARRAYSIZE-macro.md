# ARRAYSIZE
```cpp
#define ARRAYSIZE(a) (sizeof(a) / sizeof(a[0]))
```
```cpp
int ARRAYSIZE(T a[]);
```
Gets the number of elements in an array.

## Parameters
`a`  
The array to get the size of.

## Remarks
This macro can only get the size of arrays that are allocated on the stack in the same context that the size is fetched in. See [examples](#examples).

## Examples
```cpp
#include "Definitions.h"

int foo(int* lpArray /* Remotely allocated array on the stack or heap. */) {
    int nszArray[12]; // Locally allocated array on the stack.
    int* pArray = new int[12]; // Locally allocated array on the heap.

    int nSize1 = ARRAYSIZE(nszArray); // Success: Returns 12.
    int nSize2 = ARRAYSIZE(lpArray); // Error: Cannot get size of array from getting sizeof its pointer.
    int nSize3 = ARRAYSIZE(pArray); // Error: Cannot get size of array from getting sizeof its pointer.

    delete[] lpArray;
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