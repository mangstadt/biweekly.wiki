# How do I create an all-day event?

Set the `DTSTART` property to a date value and do not specify an end date (see: [RFC 5546 Section 4.1.5](http://tools.ietf.org/html/rfc5546#section-4.1.5)).

```java
VEvent event = new VEvent();
Date start = ...
event.setDateStart(start, false);
```

# How do I cancel an existing event?

(see: [RFC 5546 Section 4.1.3](http://tools.ietf.org/html/rfc5546#section-4.1.3))

```java
ICalendar ical = new ICalendar();
ical.setMethod("CANCEL");
VEvent event = new VEvent();
event.setOrganizer("jdoe@example.com"); //the organizer of the existing event
event.setUid(...); //the UID of the existing event
event.setSequence(2); //increment the sequence number of the existing event
event.addComment(...); //optional: describe why it was cancelled
ical.addEvent(event);
```