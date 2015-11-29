# How do I create an all-day event?

The iCalendar specification does not provide a way to explicitly flag an event as an "all-day" event.  So, it all depends on how the consuming application interprets the iCalendar data.  One way that probably works across many implementations is to (1) set the start date to a date value (without a time component) and (2) set the duration to "1 day".

```java
VEvent event = new VEvent();
Date start = ...
event.setDateStart(start, false);
event.setDuration(new Duration.Builder().days(1).build());
```

# How do I cancel an existing event?

```java
ICalendar ical = new ICalendar();
VEvent event = new VEvent();
event.setStatus(Status.cancelled());
event.setUid(...);    //the UID of the existing event
event.setSequence(2); //increment the sequence number of the existing event
ical.addEvent(event);
```