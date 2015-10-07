#TDateTime

There are three available classes: `TDateTime`, `TDate`, and `TTime`. The first one inherits from PHP's `\DateTime` and is the parent class of `TDate` and `TTime`. Thus, `TDateTime` is compatible with `DateTime` and can replace it. Its child classes just change the formatting methods, such as `toString()` and `toDatabaseFormat()` in order to facilitate the conversion to string or their storage into databases.

## Main methods

The following methods are the main methods in `TDateTime`. Please check the class for all available methods.

### Year

* `int year()` gets the year;
* `void setYear( int $year )` sets the year;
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

* `month()` gets the month;
* `setMonth( int $month )` sets the month;
* `daysInMonth()` returns the number of the days in the date's month;
* `addMonths( int $months )` adds `$month` times `30` days;
* `addOneMonth()` adds `30` days;
* `plusMonths( int $months )` same as `addMonths()`;
* `plusOneMonth()` same as `plusMonths()`;
* `subMonths( int $months )` substracts `$month` times `30` days;
* `subOneMonth()` subtracts `30` days;
* `minusMonths( int $months )` same as `subMonths()`;
* `minusOneMonth()` same as `subOneMonth()`;

### Day

* `day()` returns the day (`int`);
* `setDay( int $day )` sets the day;
* `dayOfYear()` returns the day of the year (`int`, from `1` to `356`);
* `dayOfWeek()` returns the day of the week (`int`, from `0` to `6` where `0` is Sunday);
* `weekOfYear()` returns the week of the year. According to ISO-8601, weeks start on Monday;
* `age( \DateTime $currentDate = null )` returns the age of a person. By default, it considers today as the current date. You can specify the current date for the calculus;
* `isSunday()` returns `true`/`false` if the date is a sunday;
* `isSaturday()`  returns `true`/`false` if the date is a saturday;
* `isWeekend()` returns `true`/`false` if the date is a sunday or a saturday;	
* `addDays( $days )`
* `addOneDay()`
* `plusDays( $days )`
* `plusOneDay()`
* `subDays( $days )`
* `subOneDay()`
* `minusDays( $days )`
* `minusOneDay()`

### Hour

* `hour()`;
* `setHour( $hour )`;
* `isAm()`;
* `isPm()`;
* `isDaylightSavingTime()` returns `true`/`false` if the time is in daylight saving;
* `utcOffset()` returns the UTF offset considering day light saving;
* `timezoneName()` returns the timezone name;	
* `addHours( $hours ) { $this->add( $this->createHourInterval( $hours ) ); return $this; }
* `addOneHour()`;
* `plusHours( $hours )`;
* `plusOneHour()`;
* `subHours( $hours )`;
* `subOneHour()`;
* `minusHours( $hours )`;
* `minusOneHour()`;

### Minute

* `minute()`;
* `setMinute( $minute )`;
* `addMinutes( $minutes )`;
* `addOneMinute()`;
* `plusMinutes( $minutes )`;
* `plusOneMinute()`;
* `subMinutes( $minutes )`;
* `subOneMinute()`;
* `minusMinutes( $minutes )`;
* `minusOneMinute()`;

### Second

* `second()`;
* `setSecond( $second )`;
* `addSeconds( $seconds )`;
* `addOneSecond()`;
* `plusSeconds( $seconds )`;
* `plusOneSecond()`;
* `subSeconds( $seconds )`;
* `subOneSecond()`;
* `minusSeconds( $seconds )`;
* `minusOneSecond()`;

### Micro

* `micro()` returns the microtime (`int`);

### Diff

* `diffInYears( \DateTime $dateTime, $absolute = true )`;
* `diffInMonths( \DateTime $dateTime, $absolute = true )`;
* `diffInDays( \DateTime $dateTime, $absolute = true )`;
* `diffInWeeks( \DateTime $dateTime, $absolute = true )`;
* `diffInHours( \DateTime $dateTime, $absolute = true )`;
* `diffInMinutes( \DateTime $dateTime, $absolute = true )`;
* `diffInSeconds( \DateTime $dateTime, $absolute = true )`;

### Value handling utilities

* `clearDate()`;
* `clearTime()`;
* `clear()`;	
* `copyDate( \DateTime $dateTime )`;
* `copyTime( \DateTime $dateTime )`;
* `copyDateTime( \DateTime $dateTime )`;
* `copy( \DateTime $dateTime )`;
* `newCopy()` returns a new copy;

### Comparison

* `after( \DateTime $dateTime )`;
* `before( \DateTime $dateTime )`;
* `between( \DateTime $min, \DateTime $max )`;
* `greaterThan( \DateTime $dateTime )`;
* `greaterThanOrEqualTo( \DateTime $dateTime )`;
* `lessThan( \DateTime $dateTime )`;
* `lessThanOrEqualTo( \DateTime $dateTime )`;
* `equalTo( \DateTime $dateTime )`;
* `notEqualTo( \DateTime $dateTime )`;

### Conversion

* `toString()`;
* `dateString()`;
* `timeString()`;
* `simpleTimeString()`;
* `fromString( $text, \DateTimeZone $timezone = null )`;
* `fromDateString( $text, \DateTimeZone $timezone = null )`;
* `fromTimeString( $text, \DateTimeZone $timezone = null )`;
* `fromSimpleTimeString( $text, \DateTimeZone $timezone = null )`;
* `fromDateTime( \DateTime $dateTime )`;
* `parse( $format , $time, \DateTimeZone $timezone = null )`;
* `after( \DateTime $dateTime )`;
* `before( \DateTime $dateTime )`;
* `between( \DateTime $min, \DateTime $max )`;
* `greaterThan( \DateTime $dateTime )`;
* `greaterThanOrEqualTo( \DateTime $dateTime )`;
* `lessThan( \DateTime $dateTime )`;
* `lessThanOrEqualTo( \DateTime $dateTime )`;
* `equalTo( \DateTime $dateTime )`;
* `notEqualTo( \DateTime $dateTime )`;

### Format-specific conversions

* `toDatabaseString()`;
* `toDatabaseDateString()`;
* `toDatabaseTimeString()`;
* `toDatabaseSimpleTimeString()`;
* `fromDatabaseString( $text, \DateTimeZone $timezone = null )`;
* `fromDatabaseDateString( $text, \DateTimeZone $timezone = null )`;
* `fromDatabaseTimeString( $text, \DateTimeZone $timezone = null )`;
* `toBrazilianString()`;
* `toBrazilianDateString()`;
* `toBrazilianTimeString()`;
* `toBrazilianSimpleTimeString()`;
* `fromBrazilianString( $text, \DateTimeZone $timezone = null )`;
* `fromBrazilianDateString( $text, \DateTimeZone $timezone = null )`;
* `fromBrazilianTimeString( $text, \DateTimeZone $timezone = null )`;
* `fromBrazilianSimpleTimeString( $text, \DateTimeZone $timezone = null )`;
* `toAmericanString()`;
* `toAmericanDateString()`;
* `toAmericanTimeString()`;
* `toAmericanSimpleTimeString()`;
* `fromAmericanString( $text, \DateTimeZone $timezone = null )`;
* `fromAmericanDateString( $text, \DateTimeZone $timezone = null )`;
* `fromAmericanTimeString( $text, \DateTimeZone $timezone = null )`;
* `fromAmericanSimpleTimeString( $text, \DateTimeZone $timezone = null )`;
