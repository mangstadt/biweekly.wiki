# ACTION

Defines the type of action to invoke when an alarm is triggered.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-132">RFC 5545 p.132-3</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Action.html"><code>Action</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new ACTION property
Action action = Action.audio();

if (action.isAudio()) {
  //it's an "AUDIO" alarm
}
```

---

# ATTACH

Represents a binary resource that is associated with an event, to-do task, journal entry, or alarm.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-80">RFC 5545 p.80-1</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Attachment.html"><code>Attachment</code></a>

</td></tr>
</table>

**Examples:**

```java
//from a byte array
byte[] data = ...
Attachment attach = new Attachment("image/png", data);

//reading from a file
Attachment attach = new Attachment("image/png", new File("image.png"));

//referencing a URL
Attachment attach = new Attachment("image/png", "http://example.com/image.png");
```

---

# ATTENDEE

Defines an attendee (such as a person attending an event). This property has different meanings depending on the component that it belongs to:

 * VALARM (with "EMAIL" action) - An email address that is to receive the alarm.
 * All others - An attendee of the event.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-107">RFC 5545 p.107-9</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Attendee.html"><code>Attendee</code></a>

</td></tr>
</table>

**Examples:**

```java
Attendee attendee = Attendee.email("johndoe@example.com");
attendee.setCommonName("John Doe");
attendee.setRsvp(true);
attendee.setRole(Role.CHAIR);
attendee.setParticipationStatus(ParticipationStatus.ACCEPTED);
```

---

# CALSCALE

Specifies the calendar system that this iCalendar object uses. If none is specified, then the calendar is assumed to be in "gregorian" format.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-76">RFC 5545 p.76-7</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/CalendarScale.html"><code>CalendarScale</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
CalendarScale calscale = CalendarScale.gregorian();

if (calscale.isGregorian()) {
  //its value is "GREGORIAN"
}
```

---

# CATEGORIES

Defines a list of "tags" or "keywords" that describe the component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-81">RFC 5545 p.81-2</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Categories.html"><code>Categories</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property (multi-valued)
Categories categories = new Categories("conference", "meeting");
```

---

# CLASS

Defines the level of sensitivity of the iCalendar data. If not specified, the data should be considered "public".

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-82">RFC 5545 p.82-3</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Classification.html"><code> Classification </code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
Classification classification = Classification.public_();

if (classification.isPublic()) {
  //its value is "PUBLIC"
}
```

---

# COMMENT

Defines a free-text comment.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-83">RFC 5545 p.83-4</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Comment.html"><code>Comment</code></a>

</td></tr>
</table>

**Examples:**

```java
Comment comment = new Comment("Free text");
```

---

# COMPLETED

Defines the date and time that a to-do task was completed.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-94">RFC 5545 p.94-5</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Completed.html"><code>Completed</code></a>

</td></tr>
</table>

**Examples:**

```java
Date datetime = ...
Completed completed = new Completed(datetime);
```

---

# CONTACT

Defines contact information for a person or other entity (for example, the name of a business and its phone number).

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-109">RFC 5545 p.109-11</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Contact.html"><code>Contact</code></a>

</td></tr>
</table>

**Examples:**

```java
Contact contact = new Contact("Acme Co: (212) 555-1234");
```

---

# CREATED

Defines the date and time that the calendar information was initially created.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-136">RFC 5545 p.136</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Created.html"><code>Created</code></a>

</td></tr>
</table>

**Examples:**

```java
Date datetime = ...
Created created = new Created(datetime);
```

---

# DTEND

Defines the date that an event or free/busy component ends.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-95">RFC 5545 p.95-6</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/DateEnd.html"><code>DateEnd</code></a>

</td></tr>
</table>

**Examples:**

```java
//date and time
Date datetime = ...
DateEnd dtend = new DateEnd(datetime);

//date
Date date = ...
DateEnd dtend = new DateEnd(date, false);

//with timezone
Date datetime = ...
DateEnd dtend = new DateEnd(datetime);
dtend.setTimezoneId("America/New_York");
```

---

# DTSTART

Defines the date that an event, free/busy component, or timezone component starts.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-97">RFC 5545 p.97-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/DateStart.html"><code>DateStart</code></a>

</td></tr>
</table>

**Examples:**

```java
//date and time
Date datetime = ...
DateStart dtstart = new DateStart(datetime);

//date
Date date = ...
DateStart dtstart = new DateStart(date, false);

//with timezone
Date datetime = ...
DateStart dtstart = new DateStart(datetime);
dtstart.setTimezoneId("America/New_York");

//local date and time (no timezone)
Date datetime = ...
DateStart dtstart = new DateStart(datetime);
dtstart.setLocalTime(true);
```

---

# DTSTAMP

The meaning of this property varies depending on the state of the iCalendar object:

 * **If a METHOD property exists**: Defines the creation date of the iCalendar object (not the creation date of the actual calendar data). Use the CREATED property to define the date that the calendar data was last created.
 * **Otherwise** - Defines the date that the calendar data was last modified (the LAST-MODIFIED property also holds this information).

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-137">RFC 5545 p.137-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/DateTimeStamp.html"><code>DateTimeStamp</code></a>

</td></tr>
</table>

**Examples:**

```java
Date datetime = ...
DateTimeStamp created = new DateTimeStamp(datetime);
```

---

# DESCRIPTION

A detailed description of the component that this property belongs to. The description should be a more detailed version of the text provided by the SUMMARY property.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-84">RFC 5545 p.84-5</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Description.html"><code>Description</code></a>

</td></tr>
</table>

**Examples:**

```java
Description description = new Description("description text");
```

---

# DUE

Defines the date that a to-do task is due by.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-96">RFC 5545 p.96-7</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/DateDue.html"><code>DateDue</code></a>

</td></tr>
</table>

**Examples:**

```java
//date and time
Date datetime = ...
DateDue due = new DateDue(datetime);

//date
Date date = ...
DateDue due = new DateDue(date, false);

//with timezone
Date datetime = ...
DateStart due = new DateStart(datetime);
due.setTimezoneId("America/New_York");
```

---

# DURATION

Defines a duration of time (for example, "2 hours and 30 minutes"). It has different meanings depending on the component it belongs to:

 * VEVENT - The duration of the event (used in place of a DTEND property).
 * VTODO - The duration of the to-do task (used in place of a DTEND property).
 * VALARM - The pause between alarm repetitions.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-99">RFC 5545 p.99</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/DurationProperty.html"><code>DurationProperty</code></a>

</td></tr>
</table>

**Examples:**

```java
Duration duration = new Duration.Builder().hours(2).minutes(30).build();
DurationProperty prop = new DurationProperty(duration);
```

---

# EXDATE

Defines a list of exceptions to the recurrence rule defined in a component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-118">RFC 5545 p.118-20</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/ExceptionDates.html"><code>ExceptionDates</code></a>

</td></tr>
</table>

**Examples:**

```java
//date and times
ExceptionDates exdate = new ExceptionDates(true);
Date datetime1 = ...;
exdate.addValue(datetime1);
Date datetime2 = ...;
exdate.addValue(datetime2);

//dates
ExceptionDates exdate = new ExceptionDates(false);
Date date1 = ...;
exdate.addValue(date1);
Date date2 = ...;
exdate.addValue(date2);
```

---

# EXRULE

Defines an exception to the `RRULE` property.  Note that `EXRULE` has been removed from latest iCal specification.  Its use should be avoided. 

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc2445#page-114">RFC 2445 p.114-5</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/ExceptionRule.html"><code>ExceptionRule</code></a>

</td></tr>
</table>

**Examples:**

```java
Recurrence recur = new Recurrence.Builder(Frequency.DAILY).count(1).build();
ExceptionRule exrule = new ExceptionRule(recur);
```

---

# FREEBUSY

Defines a person's availability over certain time periods (for example, "busy" between 1pm-3pm and 4pm-5pm). Note that this property can contain multiple time periods, but only one availability type may be defined (e.g. "busy" or "free").

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-100">RFC 5545 p.100-1</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/FreeBusy.html"><code>FreeBusy</code></a>

</td></tr>
</table>

**Examples:**

```java
FreeBusy freebusy = new FreeBusy();
freebusy.setType(FreeBusyType.BUSY);

Date onePM = ...
Date threePM = ...
freebusy.addValue(onePM, threePM);

Date fourPM = ...
Duration oneHour = new Duration.Builder().hours(1).build();
freeBusy.addValue(fourPM, oneHour);
```

---

# GEO

Defines a set of geographical coordinates.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-85">RFC 5545 p.85-7</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Geo.html"><code>Geo</code></a>

</td></tr>
</table>

**Examples:**

```java
Geo geo = new Geo(40.714623, -74.006605);
```

---

# LAST-MODIFIED

Defines the date and time that the calendar data in a component was last changed.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-138">RFC 5545 p.138</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/LastModified.html"><code>LastModified</code></a>

</td></tr>
</table>

**Examples:**

```java
Date datetime = ...
LastModified lastModified = new LastModified(datetime);
```

---

# LOCATION

Defines the physical location of an event.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-87">RFC 5545 p.87-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Location.html"><code>Location</code></a>

</td></tr>
</table>

**Examples:**

```java
Location location = new Location("Room 32B");
```

---

# METHOD

Specifies the value of the Content-Type "method" parameter if the iCalendar object is defined as a MIME message entity.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-77">RFC 5545 p.77-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Method.html"><code>Method</code></a>

</td></tr>
</table>

**Examples:**

```java
Method method = new Method("value");
```

---

# ORGANIZER

Defines an organizer. This property has different meanings depending on the component it belongs to:

 * VEVENT - The organizer of the event
 * VTODO - The creator of the to-do task.
 * VJOURNAL - The owner of the journal entry.
 * VFREEBUSY - The person requesting the free/busy time

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-111">RFC 5545 p.111-2</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Organizer.html"><code>Organizer</code></a>

</td></tr>
</table>

**Examples:**

```java
Organizer organizer = Organizer.email("johndoe@example.com");
organizer.setCommonName("John Doe");
```

---

# PERCENT-COMPLETE

Defines a to-do task's level of completion.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-88">RFC 5545 p.88-9</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/PercentComplete.html"><code>PercentComplete</code></a>

</td></tr>
</table>

**Examples:**

```java
PercentComplete percentComplete = new PercentComplete(50); //50%

VTodo todo = new VTodo();
todo.setPercentComplete(50);
```

---

# PRIORITY

Defines the priority of an event or to-do task.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-89">RFC 5545 p.89-90</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Priority.html"><code>Priority</code></a>

</td></tr>
</table>

**Examples:**

```java
//highest
Priority priority = new Priority(1);

//lowest
Priority priority = new Priority(9);

VTodo todo = new VTodo();
todo.setPriority(1);
```

---

# PRODID

Identifies the application that created the iCalendar object.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-78">RFC 5545 p.78-9</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/ProductId.html"><code>ProductId</code></a>

</td></tr>
</table>

**Examples:**

```java
ProductId prodid = new ProductId("-//Company//Application Name//EN");

ICalendar ical = new ICalendar();
ical.setProductId("-//Company//Application Name//EN");
```

---

# RDATE

Defines a list of dates or periods that help define a recurrence rule. It must contain either dates or time periods. It cannot contain a combination of both.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-120">RFC 5545 p.120-2</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/RecurrenceDates.html"><code>RecurrenceDates</code></a>

</td></tr>
</table>

**Examples:**

```java
//date-time values
Date datetime1 = ...
Date datetime2 = ...
List<Date> datetimes = Arrays.asList(datetime1, datetime2);
RecurrenceDates prop = new RecurrenceDates(datetimes, true);

//date values
Date date1 = ...
Date date2 = ...
List<Date> dates = Arrays.asList(date1, date2);
RecurrenceDates prop = new RecurrenceDates(dates, false);

//periods
Period period1 = ...
Period period2 = ...
List<Period> periods = Arrays.asList(period1, period2);
RecurrenceDates prop = new RecurrenceDates(periods, true);
```

---

# RECURRENCE-ID

Records the original value of the DTSTART property if a recurrence instance has been modified. Used in conjunction with the UID and SEQUENCE properties to uniquely identify a recurrence instance.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-112">RFC 5545 p.112-4</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/RecurrenceId.html"><code>RecurrenceId</code></a>

</td></tr>
</table>

**Examples:**

```java
//date-time value
Date datetime = ...
RecurrenceId recurrenceId = new RecurrenceId(datetime);

//date value
Date date = ...
RecurrenceId recurrenceId = new RecurrenceId(date, false);
```

---

# RELATED-TO

Defines a relationship between the component that this property belongs to and another component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-115">RFC 5545 p.115-6</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/RelatedTo.html"><code>RelatedTo</code></a>

</td></tr>
</table>

**Examples:**

```java
RelatedTo relatedTo = new RelatedTo("uid-value");
```

---

# REPEAT

Defines the number of times an alarm should be repeated after its initial trigger. Used in conjunction with DURATION, which defines the length of the pause between repeats.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-133">RFC 5545 p.133</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Repeat.html"><code>Repeat</code></a>

</td></tr>
</table>

**Examples:**

```java
//repeat 5 more times after the first time
Repeat relatedTo = new Repeat(5);

VAlarm alarm = ...;
alarm.setRepeat(5);
```

---

# REQUEST-STATUS

Represents a response to a scheduling request, describing whether the request was successfully processed or not.

Each property instance has a status code. The following status code families are defined:

 * **1.x** - The request has been received, but is still being processed.
 * **2.x** - The request was processed successfully.
 * **3.x** - There is a client-side problem with the request (such as some incorrect syntax).
 * **4.x** - A server-side error occurred.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-141">RFC 5545 p.141-3</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/RequestStatus.html"><code>RequestStatus</code></a>

</td></tr>
</table>

**Examples:**

```java
RequestStatus requestStatus = new RequestStatus("2.0");
requestStatus.setDescription("Success");
```

---

# RESOURCES

Defines a list of resources that are needed for an event or to-do task (for example a projector or DVD player).

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-91">RFC 5545 p.91</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Resources.html"><code>Resources</code></a>

</td></tr>
</table>

**Examples:**

```java
Resources resources = new Resources("projector", "DVD player");
```

---

# RRULE

Defines how often a component repeats.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-122">RFC 5545 p.122-32</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/RecurrenceRule.html"><code>RecurrenceRule</code></a>

</td></tr>
</table>

**Examples:**

```java
//"bi-weekly"
Recurrence recur = new Recurrence.Builder(Frequency.WEEKLY).interval(2).build();
RecurrenceRule rrule = new RecurrenceRule(recur);
```

---

# SEQUENCE

Defines a revision number for an event, to-do task, or journal entry. This number can be incremented every time a significant change is made to the component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-138">RFC 5545 p.138-9</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Sequence.html"><code>Sequence</code></a>

</td></tr>
</table>

**Examples:**

```java
Sequence sequence = new Sequence(2);

VEvent event = ...
event.setSequence(2);
```

---

# STATUS

Defines the status of the component that this property belongs to, such as a to-do task being in a "completed" state.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-92">RFC 5545 p.92-3</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Status.html"><code>Status</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
Status status = Status.completed();

if (status.isCompleted()) {
  //its value is "COMPLETED"
}
```

---

# SUMMARY

Defines a short, one line summary of the component that this property belongs to. The summary should be a more concise version of the text provided by the DESCRIPTION property.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-93">RFC 5545 p.93-4</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Summary.html"><code>Summary</code></a>

</td></tr>
</table>

**Examples:**

```java
Summary summary = new Summary("summary text");

VEvent event = ...;
event.setSummary("summary text");
```

---

# TRANSP

Defines whether an event is visible to free/busy time searches. If an event does not have this property, the event should be considered visible ("opaque").

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-101">RFC 5545 p.101-2</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Transparency.html"><code>Transparency</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
Transparency transp = Transparency.opaque();

if (transp.isOpaque()) {
  //its value is "OPAQUE"
}

//usage in a VEVENT component
VEvent event = ...
event.setTransparency(true); //hidden from searches ("TRANSPARENT")
event.setTransparency(false); //visible to searches ("OPAQUE")
```

---

# TRIGGER

Defines when an alarm will be triggered.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-133">RFC 5545 p.133-6</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Trigger.html"><code>Trigger</code></a>

</td></tr>
</table>

**Examples:**

```java
//15 minutes before the start time
Duration duration = new Duration.Builder().prior(true).minutes(15).build();
Trigger trigger = new Trigger(duration, Related.START);
VAlarm alarm = VAlarm.display(trigger, "Meeting in 15 minutes");
```

---

# TZID

Defines a unique identifier for a VTIMEZONE component. The identifier must be unique within the scope of the iCalendar object.

Date-time properties that support timezones (such as DTSTART) can format their date-time values according to the rules defined in the VTIMEZONE component, and then use this ID to reference the component by assigning the ID to a TZID parameter.

All properties that support timezones will have `get/setTimezoneId()` methods. If a property has no timezone assigned to it, it is written in UTC.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-102">RFC 5545 p.102-3</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/TimezoneId.html"><code>TimezoneId</code></a>

</td></tr>
</table>

**Examples:**

```java
VTimezone timezone = new VTimezone("Eastern");

Date start = ...;
DateStart dtstart = new DateStart(start);
dtStart.setTimezoneId("Eastern");
```

---

# TZNAME

Defines a traditional, non-standard name for a timezone observance (for example, "Eastern Standard Time" for standard time on the US east coast).

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-103">RFC 5545 p.103-4</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/TimezoneName.html"><code>TimezoneName</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
TimezoneName tzname = new TimezoneName("Eastern Standard Time");

//usage in a VTIMEZONE component
VTimezone timezone = new VTimezone("East Coast");

StandardTime standard = new StandardTime();
standard.setTimezoneName("Eastern Standard Time");
...
timezone.addStandardTime(standard);
```

---

# TZOFFSETFROM

Defines the timezone offset that was in use before a timezone observance.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-104">RFC 5545 p.104-5</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/TimezoneOffsetFrom.html"><code>TimezoneOffsetFrom</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
TimezoneOffsetFrom tzname = new TimezoneOffsetFrom(-5, 0);

//usage in a VTIMEZONE component
VTimezone timezone = ...
StandardTime standard = new StandardTime();
standard.setTimezoneOffsetFrom(-5, 0);
...
timezone.addStandardTime(standard);
```

---

# TZOFFSETTO

Defines the timezone offset that is currently in use in a timezone observance.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-105">RFC 5545 p.105-6</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/TimezoneOffsetTo.html"><code>TimezoneOffsetTo</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
TimezoneOffsetTo tzname = new TimezoneOffsetTo(-4, 0);

//usage in a VTIMEZONE component
VTimezone timezone = ...
StandardTime standard = new StandardTime();
standard.setTimezoneOffsetTo(-4, 0);
...
timezone.addStandardTime(standard);
```

---

# TZURL

Defines a URL that points to an iCalendar object that contains further information on a timezone.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-106">RFC 5545 p.106</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/TimezoneUrl.html"><code>TimezoneUrl</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
TimezoneUrl tzurl = new TimezoneUrl("http://example.com/tz.ics");

//usage in a VTIMEZONE component
VTimezone timezone = ...
timezone.getTimezoneUrl("http://example.com/tz.ics");
```

---

# UID

Defines a unique identifier for a component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-117">RFC 5545 p.117-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Uid.html"><code>Uid</code></a>

</td></tr>
</table>

**Examples:**

```java
Uid uid = new Uid("....");

//random UID
Uid uid = Uid.random();
```

---

# URL

Points to a resource that contains additional information about a component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-116">RFC 5545 p.116-7</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Url.html"><code>Url</code></a>

</td></tr>
</table>

**Examples:**

```java
Url url = new Url("http://example.com");
```

---

# VERSION

Specifies the min/max versions a consumer must support in order to successfully parse the iCalendar object.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-79">RFC 5545 p.79-80</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Version.html"><code>Version</code></a>

</td></tr>
</table>

**Examples:**

```java
//the default iCal version
Version version = Version.v2_0();

if (verison.isV2_0()) {
  //version is "2.0"
}
```

---

# XML

Used for storing properties parsed from xCal documents whose XML namespaces are not part of the xCal XML namespace.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc6321#page-17">RFC 6321 p.17-8</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/property/Xml.html"><code>Xml</code></a>

</td></tr>
</table>

**Examples:**

```java
//creating a new property
Xml xml = new Xml("<company xmlns=\"http://example.com\"><ceo>John Doe</ceo><name>Acme Co</name></company>");

//getting the parsed DOM
org.w3c.dom.Document document = xml.getValue();
```