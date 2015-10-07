#TDateTime

There are three available classes: `TDateTime`, `TDate`, and `TTime`. The first one inherits from PHP's `\DateTime` and is the parent class of `TDate` and `TTime`. Thus, `TDateTime` is compatible with `DateTime` and can replace it. Its child classes just change the formatting methods, such as `toString()` and `toDatabaseFormat()` in order to facilitate the conversion to string or their storage into databases.

## Main methods

The following methods are the main methods in `TDateTime`. Please check the class for all available methods.

### Year

* `int year()` gets the year;
* `TDateTime& setYear( int $year )` sets the year. This method is chainnable;
* `bool isLeapYear()` returns `true`/`false` if the year is a leap year;
* `TDateTime& addYears( int $years )` adds years to the current date. This method is chainnable;
* `TDateTime& addOneYear()` adds one year to the current date. This method is chainnable;
* `TDateTime& plusYears( int $years )` same as `addYears()`;
* `TDateTime& plusOneYear()` same as `addOneYear()`;
* `TDateTime& subYears( int $years )` subtracts years from the current date. This method is chainnable;
* `TDateTime& subOneYear()` subtracts one year from the current date. This method is chainnable;
* `TDateTime& minusYears( int $years )` same as `subYears()`;
* `TDateTime& minusOneYear()` same as `subOneYear()`;

### Month

* `int month()` gets the month;
* `void setMonth( int $month )` sets the month. This method is chainnable;
* `int daysInMonth()` returns the number of the days in the date's month;
* `TDateTime& addMonths( int $months )` adds `$month` times `30` days. This method is chainnable;
* `TDateTime& addOneMonth()` adds `30` days. This method is chainnable;
* `TDateTime& plusMonths( int $months )` same as `addMonths()`;
* `TDateTime& plusOneMonth()` same as `plusMonths()`;
* `TDateTime& subMonths( int $months )` substracts `$month` times `30` days. This method is chainnable;
* `TDateTime& subOneMonth()` subtracts `30` days. This method is chainnable;
* `TDateTime& minusMonths( int $months )` same as `subMonths()`;
* `TDateTime& minusOneMonth()` same as `subOneMonth()`;

### Day

* `int day()` returns the day (`int`);
* `TDateTime& setDay( int $day )` sets the day. This method is chainnable;
* `int dayOfYear()` returns the day of the year (`int`, from `1` to `356`);
* `int dayOfWeek()` returns the day of the week (`int`, from `0` to `6` where `0` is Sunday);
* `int weekOfYear()` returns the week of the year. According to ISO-8601, weeks start on Monday;
* `double age( \DateTime $currentDate = null )` returns the age of a person. By default, it considers today as the current date. You can specify the current date for the calculus;
* `bool isSunday()` returns `true` if the date is a sunday;
* `bool isSaturday()`  returns `true` if the date is a saturday;
* `bool isWeekend()` returns `true` if the date is a sunday or a saturday;	
* `TDateTime& addDays( $days )` adds the given number of days. This method is chainnable;
* `TDateTime& addOneDay()` adds one day. This method is chainnable;
* `TDateTime& plusDays( $days )` same as `addDays()`;
* `TDateTime& plusOneDay()` same as `addOneDay()`;
* `TDateTime& subDays( $days )` subtracts the given number of days. This method is chainnable;
* `TDateTime& subOneDay()` subtracts one day. This method is chainnable;
* `TDateTime& minusDays( $days )` same as `subDays()`;
* `TDateTime& minusOneDay()` same as `subOneDay()`;

### Hour

* `int hour()` gets the hour;
* `TDateTime& setHour( int $hour )` sets the hour. This method is chainnable;
* `bool isAm()` returns `true` if the hour is _ante meridiem_;
* `bool isPm()` returns `true` if the hour is _post meridiem_;
* `bool isDaylightSavingTime()` returns `true` if the time is in daylight saving;
* `int utcOffset()` returns the UTF offset considering day light saving;
* `string timezoneName()` returns the timezone name;	
* `TDateTime& addHours( int $hours )` adds the given number of hours. This method is chainnable;
* `TDateTime& addOneHour()` adds one hours. This method is chainnable;
* `TDateTime& plusHours( int $hours )` same as `addHours()`;
* `TDateTime& plusOneHour()` same as `addOneHour()`;
* `TDateTime& subHours( int $hours )` subtracts the given number of hours. This method is chainnable;
* `TDateTime& subOneHour()` subtracts one hours. This method is chainnable;
* `TDateTime& minusHours( int $hours )` same as `subHours()`;
* `TDateTime& minusOneHour()` same as `subOneHour()`;

### Minute

* `int minute()`;
* `TDateTime& setMinute( int $minute )`;
* `TDateTime& addMinutes( int $minutes )`;
* `TDateTime& addOneMinute()`;
* `TDateTime& plusMinutes( int $minutes )`;
* `TDateTime& plusOneMinute()`;
* `TDateTime& subMinutes( int $minutes )`;
* `TDateTime& subOneMinute()`;
* `TDateTime& minusMinutes( int $minutes )`;
* `TDateTime& minusOneMinute()`;

### Second

* `int second()`;
* `TDateTime& setSecond( int $second )`;
* `TDateTime& addSeconds( int $seconds )`;
* `TDateTime& addOneSecond()`;
* `TDateTime& plusSeconds( int $seconds )`;
* `TDateTime& plusOneSecond()`;
* `TDateTime& subSeconds( int $seconds )`;
* `TDateTime& subOneSecond()`;
* `TDateTime& minusSeconds( int $seconds )`;
* `TDateTime& minusOneSecond()`;

### Micro

* `int micro()` gets the microtime;

### Diff

* `int|double diffInYears( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInMonths( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInDays( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInWeeks( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInHours( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInMinutes( \DateTime $dateTime, $absolute = true )`;
* `int|double diffInSeconds( \DateTime $dateTime, $absolute = true )`;

### Value handling utilities

* `TDateTime& clearDate()`;
* `TDateTime& clearTime()`;
* `TDateTime& clear()`;	
* `TDateTime& copyDate( \DateTime $dateTime )`;
* `TDateTime& copyTime( \DateTime $dateTime )`;
* `TDateTime& copyDateTime( \DateTime $dateTime )`;
* `TDateTime& copy( \DateTime $dateTime )`;
* `TDateTime newCopy()` returns a new copy;

### Comparison

* `bool after( \DateTime $dateTime )`;
* `bool before( \DateTime $dateTime )`;
* `bool between( \DateTime $min, \DateTime $max )`;
* `bool greaterThan( \DateTime $dateTime )`;
* `bool greaterThanOrEqualTo( \DateTime $dateTime )`;
* `bool lessThan( \DateTime $dateTime )`;
* `bool lessThanOrEqualTo( \DateTime $dateTime )`;
* `bool equalTo( \DateTime $dateTime )`;
* `bool notEqualTo( \DateTime $dateTime )`;

### Conversion

* `string toString()`;
* `string dateString()`;
* `string timeString()`;
* `string simpleTimeString()`;
* `TDateTime& fromString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromDateString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromTimeString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromSimpleTimeString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromDateTime( \DateTime $dateTime )`;
* `TDateTime& parse( $format , $time, \DateTimeZone $timezone = null )`;

### Format-specific conversions

* `string toDatabaseString()`;
* `string toDatabaseDateString()`;
* `string toDatabaseTimeString()`;
* `string toDatabaseSimpleTimeString()`;
* `TDateTime& fromDatabaseString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromDatabaseDateString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromDatabaseTimeString( $text, \DateTimeZone $timezone = null )`;
* `string toBrazilianString()`;
* `string toBrazilianDateString()`;
* `string toBrazilianTimeString()`;
* `string toBrazilianSimpleTimeString()`;
* `TDateTime& fromBrazilianString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromBrazilianDateString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromBrazilianTimeString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromBrazilianSimpleTimeString( $text, \DateTimeZone $timezone = null )`;
* `string toAmericanString()`;
* `string toAmericanDateString()`;
* `string toAmericanTimeString()`;
* `string toAmericanSimpleTimeString()`;
* `TDateTime& fromAmericanString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromAmericanDateString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromAmericanTimeString( $text, \DateTimeZone $timezone = null )`;
* `TDateTime& fromAmericanSimpleTimeString( $text, \DateTimeZone $timezone = null )`;