# DateTime.Now
```cpp
static DateTime DateTime::Now();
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