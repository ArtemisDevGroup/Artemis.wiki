# DateTime.Now
```cpp
static DateTime Now();
```
Gets the current local date and time.

## Returns
A [DateTime](DateTime-class) object with it's fields set to the current local date and time.

## Example
```cpp
#include "DateTime.h"

int main() {
    DateTime time = DateTime::Now();
    printf("[%00hu:%00hu:%00hu]", time.wHours, time.wMinutes, time.wSeconds); // Will print the local time as following: [hh:mm:ss]
}
```

## Requirements
<table>
    <tr><th></th><th></th></tr>
    <tr>
        <th>Header</th>
        <th>DateTime.h</th>
    </tr>
    <tr>
        <th>Assembly</th>
        <th>Artemis-API.lib</th>
    </tr>
</table>