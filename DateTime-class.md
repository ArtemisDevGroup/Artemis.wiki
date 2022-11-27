# DateTime
Used for retrieving the current date and time from the system.

## Methods
```cpp
static DateTime Now();
```  
Gets the local date and time.  
***
```cpp
static DateTime NowUTC();
```  
Gets the system date and time.  

## Fields
```cpp
WORD wMilliseconds;
```  
The current millisecond.
***
```cpp
WORD wSeconds;
```  
The current second.
***
```cpp
WORD wMinutes;
```  
The current minute.
***
```cpp
WORD wHours;
```  
The current hour.
***
```cpp
WORD wDays;
```  
The current day of the month.
***
```cpp
WORD wDayOfWeek;
```
The current weekday. For example: 1 would be monday, 2 would be tuesday and so on.
***
```cpp
CHAR szDayOfWeek[MAX_NAME];
```
A string representation of the current weekday.
***
```cpp
WORD wMonth;
```
The current month.
***
```cpp
WORD wYear;
```
The current year.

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