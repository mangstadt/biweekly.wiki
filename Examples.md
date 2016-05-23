**Contents**  
[Parsing an iCalendar file](#parsing-an-icalendar-file)  
[Creating an iCalendar file](#creating-an-icalendar-file)  
[Creating an all-day event](#creating-an-all-day-event)  
[Cancelling an event](#cancelling-an-event)  
[Formatting dates under a Timezone](#formatting-dates-under-a-timezone)  
[Using Outlook-friendly Timezone definitions](#using-outlook-friendly-timezone-definitions)

# Parsing an iCalendar file

```java
//using Biweekly
File file = ...
List<ICalendar> icals = Biweekly.parse(file).all();

//using ICalReader
File file = ...
ICalReader reader = null;
try {
	reader = new ICalReader(file);
	ICalendar ical;
	while ((ical = reader.readNext()) != null){
		...
	}
} finally {
	if (reader != null) reader.close();
}
```

# Creating an iCalendar file

```java
ICalendar ical = new ICalendar();
VEvent event = new VEvent();
event.setSummary("the summary");
...
ical.addEvent(event);

//using Biweekly
File file = ...
Biweekly.write(ical).go(file);

//using ICalWriter
File file = ...
ICalWriter writer = null;
try {
	writer = new ICalWriter(file);
	writer.write(ical);
} finally {
	if (writer != null) writer.close();
}
```

# Creating an all-day event

The iCalendar specification does not provide a way to explicitly flag an event as an "all-day" event.  So, it all depends on how the consuming application interprets the iCalendar data.  One way that probably works across many implementations is to (1) set the start date to a date value (without a time component) and (2) set the duration to "1 day".

```java
VEvent event = new VEvent();
Date start = ...
event.setDateStart(start, false);
event.setDuration(new Duration.Builder().days(1).build());
```

# Cancelling an event

```java
ICalendar ical = new ICalendar();
ical.setMethod("CANCEL");
VEvent event = new VEvent();
event.setStatus(Status.cancelled());
event.setUid(...);    //the UID of the existing event
event.setSequence(2); //increment the sequence number of the existing event
ical.addEvent(event);
```

# Formatting dates under a Timezone

By default, biweekly writes all date/time values in UTC time, but this can be changed.  See [[Timezones]] for more information on how to work with timezones.

```java
ICalendar ical = ...
java.util.TimeZone tz = ...
File file = ...
ICalWriter writer = null;
try {
	writer = new ICalWriter(file);
	writer.getTimezoneInfo().setDefaultTimezone(tz);
	writer.write(ical);
} finally {
	if (writer != null) writer.close();
}
```

# Using Outlook-friendly Timezone definitions

See [[Timezones]] for more information on how to work with timezones.

```java
ICalendar ical = ...
ICalWriter writer = null;
try {
	writer = new ICalWriter(...);
	writer.getTimezoneInfo().setGenerator(new TzUrlDotOrgGenerator(true));
	writer.write(ical);
} finally {
	if (writer != null) writer.close();
}
```
