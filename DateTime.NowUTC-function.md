# DateTime.NowUTC
```cpp
static DateTime NowUTC();
```
Gets the current system/UTC date and time.

## Returns
A [DateTime](DateTime-class) object with it's fields set to the current system date and time.

## Remarks
Since this function returns the system time, it will be identical regardless of timezone. Use this function if the time needs to be correct relative to each other over multiple timezones.

## Example
```cpp
#include "DateTime.h"

int main() {
    DateTime time = DateTime::NowUTC();
    printf("[%00hu:%00hu:%00hu]", time.wHours, time.wMinutes, time.wSeconds); // Will print the system time as following: [hh:mm:ss]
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