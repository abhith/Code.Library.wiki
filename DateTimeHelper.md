## Extension Methods
### DaysInMonth
Returns the number of days in the month of specified date
### FirstDayOfMonth
Returns the first day in the month of specified date 
`public static DateTime FirstDayOfMonth(this DateTime value)
{
   return new DateTime(value.Year, value.Month, 1);
}`
### FirstDayOfYear
Returns the first day in the year of the given date.
### FromUnixTime
Converts unix time to datetime
### GetArabianStandardTime
Returns the Arabian Standard Time
### GetEachDay
// TODO : poor naming  
Gives list of days between start and end date
### Iso8601ToDateTime
Converts ISO 8601 time to datetime
### LastDayOfMonth
Returns the last day in the month of specified date
### NameOfMonth
Returns the name of month of the specified date
### ToIso8601
Returns the Iso 8601 format of the specified date
### ToUnixTime
Converts datetime value to unix time